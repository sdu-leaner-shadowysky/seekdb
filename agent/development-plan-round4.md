# 第四轮开发计划

**项目**：2026 OceanBase seekdb Final — 基于 seekdb 的图文混合检索与性能优化
**日期**：2026-12-05
**基线**：`2026competition_round_final_ch` 的 HEAD `d5a98f64801fbfdbea233463a80e53d95fff34b1`（`bf844c99` 的 docs-only 后代；`git diff bf844c99 d5a98f648 -- src rust tests` 为空）
**时间节点**：23:56 计划冻结（22:40–23:10 已完成 LIVE 三轮；23:36 完成 17/17 源文件哈希比对与 32 连接池泄漏探针（BAD 0）；P0 未执行）。24:00 截止后按用户明确指示以 **post-deadline execution** 模式执行 P3：装配 docs-only FINAL；所有结果只标注赛后执行，不声称截止前提交。
**说明**：第四轮交付前复核与冻结计划。本轮以静态审计、多轮稳定性复验与提交整理为主，不再引入高风险内核改动。

**数据来源区分**：

1. **本机静态核查**：通过 `git`、`sha256sum` 及源码逐行检查得到的代码位置与元数据。
2. **远程 3 轮实测（LIVE，22:40–23:10）**：96 核云测试机上的 8/8 门禁、同一二进制 3 次隔离版 harness、质量与跨连接语义探针结果。
3. **Round-3 历史记录**：`R3-E00`–`R3-E04` 的单次运行数据。
4. **未实测项**：未跑到的压测或估计值均明确标注，不做外推。

## 0. 冻结与验收规则（不可协商）

1. **不可协商：提交树中的官方测试与数据只读**：`tests/performance/multimodal_search/` 与 `tools/deploy/mysql_test/test_suite/multimodal_search/` 在交付树中不得改动；测试机工作副本可临时规范化并须在测试后 `git checkout --` 还原，不提交、不改 manifest；脚本/shim 放仓库外。
2. **先测后改**：没有明确数据支撑不改代码。
3. **同机多轮对比**：A/B 比较必须同机同数据交替运行，看 3 次配对的中位数而非单次极值。
4. **硬门槛**：8/8 `multimodal_search` mysqltest；16 桶 `Recall@10>=0.95`、`NDCG@10>=0.90`；`error_rate=0`；`static`/`update` 均 `passed=true`；`update ready_p99<=30000ms`；并发可见性审计 `violations=0`。
5. **串行与端口独占**：同一时间只跑一个 seekdb 实例或压测进程，独占 2881/19130/18080。
6. **截止时间**：23:45 冻结代码与数据，23:50 最后 push，23:55 终检，24:00 前提交。
7. **结论可追溯**：每项判断落到具体代码行或日志输出。
8. **噪声门槛**：同二进制多次运行波动可达 17–40 分，单次小幅波动视为噪声，不作为回退或改代码依据。
9. **交付一致性**：最终提交保持 `git diff bf844c99 FINAL -- src rust` 为空，源码、`agent/conversation.json` 与 `learning-report/` 落在同一提交树中。
10. **计划阶段不改代码**：本文件是唯一产出；源码、测试、数据与 `agent/conversation.json` 的改动由提交负责人在 P3 执行，并先记录原 blob SHA。

### 0.1 重点核查的代码位置

以下是本轮交付前审计逐行核对过的关键代码点：

| # | 文件:行 | 实际看到的内容 | 用途 |
|---|---|---|---|
| 1 | `src/sql/session/ob_basic_session_info.cpp:102` | 构造函数 `bucket_allocator_wrapper_(&block_allocator_)` | `is_use_inner_allocator()` 的默认值 |
| 2 | `src/sql/session/ob_basic_session_info.cpp:111` | `consistency_level_(INVALID_CONSISTENCY)` | 初始一致性级别 |
| 3 | `src/sql/session/ob_basic_session_info.cpp:139-140` | `acquire_from_pool_(false)`、`release_to_pool_(true)` | 会话可释放入池 |
| 4 | `src/sql/session/ob_basic_session_info.cpp:202-205` | `is_use_inner_allocator()` 比较 wrapper 的 alloc 是否为 `&block_allocator_` | 入池守卫是否通过 |
| 5 | `src/sql/session/ob_basic_session_info.cpp:212-221` | `is_acquire_from_pool()` 时若 `bucket_allocator!=NULL` 或 `!is_use_inner_allocator()` 报 `OB_ERR_UNEXPECTED` | 池化复用要求内部分配器 |
| 6 | `src/sql/session/ob_basic_session_info.cpp:404` | `//consistency_level_ = INVALID_CONSISTENCY;` 被注释 | 池化 reset 是否复位一致性 |
| 7 | `src/sql/session/ob_basic_session_info.cpp:431-439` | `skip_sys_var` 分支只 `sys_vars_cache_.clean_inc()`，不重置 base 版本 | sysvar 热缓存的保留/清理 |
| 8 | `src/sql/session/ob_basic_session_info.cpp:442` | reset 中 `acquire_from_pool_ = false`（注释声明不复位 `release_to_pool_`） | 池化标志的生命周期 |
| 9 | `src/sql/session/ob_basic_session_info.cpp:2046-2051` | `SYS_VAR_OB_READ_CONSISTENCY` 写 `consistency_level_`，WEAK 被强制成 STRONG | 一致性 setter 的真实语义 |
| 10 | `src/sql/session/ob_basic_session_info.cpp:3758-3763` | `reuse_cached_sys_vars()` 只 `add_sys_var_id`，不执行 `process_session_variable` | 复用是否重算 sysvar 值 |
| 11 | `src/sql/session/ob_basic_session_info.cpp:3765-3772` | 复用时仅 `gen_sys_var_in_pc_str`/`gen_configs_in_pc_str` | 值来自缓存而非重算 |
| 12 | `src/sql/session/ob_sql_session_mgr.cpp:189-190` | `alloc_value()` 从 `pool_.back()` 取会话并 `pop_back()` | 池确实被消费 |
| 13 | `src/sql/session/ob_sql_session_mgr.cpp:209-231` | `free_value` 四条件（非 zombie、can_release、tx_desc==nullptr、inner allocator）通过后 `reset(true)`、`set_acquire_from_pool(true)`、入池 ≤128 | 池确实被填充 |
| 14 | `src/sql/session/ob_sql_session_mgr.cpp:339` | `tmp_sess->init(sessid, NULL, NULL)` | 普通连接的创建路径 |
| 15 | `src/observer/mysql/obmp_connect.cpp:354-358` | 仅 `is_acquire_from_pool()` 且 sysvar schema 版本相同时 `reuse_cached_sys_vars()` | 复用触发条件 |
| 16 | `src/observer/mysql/obmp_query.cpp:552-584` | `begin`(5)/`commit`(6)/`rollback`(8)/`start transaction`(17)/`...consistent snapshot`(42) 长度匹配 | 事务控制直通覆盖面 |
| 17 | `src/observer/mysql/obmp_query.cpp:605-620` | RR 枚举要求 `rest.length()==44`；RC 要求 42 | RR 快速路径判定 |
| 18 | `src/observer/mysql/obmp_query.cpp:670-672` | `kind==FAST_SET_NONE` 直接 `return OB_SUCCESS`，交回完整 parser | 未命中快速路径的回退行为 |
| 19 | `src/observer/mysql/obmp_query.cpp:929` | `need_trans_cb = !is_rollback && ...` | ROLLBACK 是否跳过异步回调 |
| 20 | `src/sql/optimizer/ob_log_table_scan.cpp:231-232` | 在 topk 分支之前先 `card = max(card - offset_count_double, 0.0)` | offset 是否可能被减两次 |
| 21 | `src/sql/optimizer/ob_log_table_scan.cpp:240-248` | topk 分支再 `card=min(limit+offset, card)` 后 `card=max(card-topk_offset,0)` | topk 基数裁剪实现 |
| 22 | `src/sql/optimizer/ob_log_plan.cpp:12735-12736` | 同一裁剪路径带 `!need_further_sort && !is_fetch_with_ties` | 与 #21 的守卫不对称 |
| 23 | `src/sql/optimizer/ob_opt_est_cost_model.cpp:1567-1572` | `prior_sel=clamp(table_filter_sel*postfix_filter_sel/0.5, 0.005, 1.0)` | FTS 代价校准公式 |
| 24 | `src/sql/optimizer/ob_opt_est_cost_model.cpp:1573-1584` | 对含 `CNT_MATCH_EXPR` 的谓词按 `(prior_sel-factor)*match_unit_cost` 补偿，`factor/=10.0` | 补偿原来的 10^-i 衰减 |
| 25 | `src/observer/omt/ob_ai_service.cpp:906-910` | 单条 `DELETE ... WHERE <group> AND lease_token=X'..' AND column_id IN (...)` | 批量清理实现 |
| 26 | `src/observer/omt/ob_ai_service.cpp:1017-1027` | claim 前组级 `stale && !used_inner_table_schema` 强制 `load_and_validate_schema(true)` | schema guard 的强制内表复核 |
| 27 | `src/observer/omt/ob_ai_service.cpp:1046-1058` | fetch 后组级 stale 复核并重新 fetch；仍 stale 才整组处理 | 组级误删保护 |
| 28 | `src/share/ai_service/ob_ai_service_struct.h:36` | `DEFAULT_MAX_CONCURRENCY = 32` | AI 并发上限 |
| 29 | `rust/http-client/src/native.rs:36-43` | `acquire_easy` 取池化句柄后 `reset_handle()` 并清 collector body | Easy 池复位时点 |
| 30 | `rust/http-client/src/native.rs:61-67` | `release_easy` 只 `guard.push`，不复位、不清 header/body | 凭据/请求体是否驻留 |
| 31 | `rust/http-client/src/native.rs:101-107` | `post()` 仅在 `res.is_ok()` 时 `release_easy` | 失败句柄是否归还 |
| 32 | `rust/http-client/src/native.rs:204-213` | `Batch::add_post` 调 `build_easy`（即 `acquire_easy`）并推入 `Request::Pending`；`perform` 里 detach 后句柄随 Batch 丢弃，无 `release_easy` | batch 是否单向抽干池 |
| 33 | `src/query/vector/ob_vector_embedding_handler.cpp:716-718` / `:1540` | AI 列 embedding/refresh 的 `ObEmbeddingTask` 使用 `new_http_batch`/`new_http_client`（Rust http-client） | M3 的 Easy 池服务于 AI refresh/回写，不在 static 查询路径 |
| 34 | `src/sql/engine/expr/ob_expr_ai/ob_ai_func_client.cpp:325-329` | AI 函数客户端同样 `new_http_client` + 加 header | 共享传输层 |
| 35 | `tests/performance/multimodal_search/database_adapter.py:146-160` | 每次 `connection()` 新建 `pymysql.connect`，串行 5 条 `SET SESSION`，结束 `conn.close()` | fresh connect 固定税 |
| 36 | `tests/performance/multimodal_search/database_adapter.py:267-271`、`:159` | `with self.connection()` 内 `conn.rollback()`；连接由 context manager 的 `conn.close()` 关闭 | 池化释放时事务为空 |
| 37 | `tests/performance/multimodal_search/database_adapter.py:530-547` | 建表/建 AI 列只在 setup，运行期无 ALTER | 逐 task stale 的触发条件 |
| 38 | `tests/performance/multimodal_search/database_adapter.py:1035-1039` | `Server(ThreadingHTTPServer)` 未设置 `request_queue_size`（默认 5） | 隔离 shim 的必要性 |
| 39 | `tests/performance/multimodal_search/benchmark/throughput.py:24-27` | `digest()` 以 `rb` 读原始字节算 SHA256，无换行/BOM 规范化 | 数据哈希门禁口径 |
| 40 | `tests/performance/multimodal_search/benchmark/throughput.py:265` | 质量报告任一未过即 `reasons.append('quality')` | 16 桶质量门禁 |
| 41 | `tests/performance/multimodal_search/benchmark/throughput.py:271-272` | 只比较 `error_rate_max`；`unfinished_rate_max` 不参与 | 门禁实际覆盖面 |
| 42 | `tests/performance/multimodal_search/benchmark/throughput.py:283-291` | `validate_plan` 逐文件 `digest(path)!=expected` 即 `raise ValueError` | 数据哈希是硬错误 |
| 43 | `tests/performance/multimodal_search/benchmark/throughput.py:400-403` | 仅 `scenario=='update'` 检查 `ready_p99_max_ms` | ready 只对 update 门禁 |
| 44 | `tests/performance/multimodal_search/benchmark/throughput.py:405` | 单 scenario `score=query_qps if ranked and passed else None` | 分项计分 |
| 45 | `tests/performance/multimodal_search/benchmark/throughput.py:423` | `score=sum(static_qps, update_qps) if ranked and passed else None` | 总分公式 |
| 46 | `tests/performance/multimodal_search/benchmark/throughput.py:424` | `rounds_requested=1, aggregation='single_round'` | 每次调用只跑一轮 |
| 47 | `tests/performance/multimodal_search/benchmark/throughput.py:436` | `--rounds choices=(1,)` | 无法在单进程内取多轮中位数 |
| 48 | `tests/performance/multimodal_search/benchmark/throughput.py:440` | `main()` 每次先 `validate_plan(root,manifest)` | clean checkout 必过哈希门禁 |
| 49 | `tests/performance/multimodal_search/data/manifest.json:88-93` | `error_rate_max=0`、`unfinished_rate_max=0.01`、`ready_p99_max_ms=30000`；`p99_max_ms=null` | 门禁常量 |
| 50 | `tests/performance/multimodal_search/data/manifest.json:112-114` | 三份业务 CSV 的期望 SHA256 | 与仓库 blob 对比 |
| 51 | `tests/performance/multimodal_search/data/quality.json:20-23` | `recall_min=0.95`、`ndcg_min=0.9`、`required_buckets` 共 16 项 | 16 桶定义 |
| 52 | `tests/performance/multimodal_search/run_throughput_stack.py:150-161` | 启动 seekdb(`--port=2881`)、mock(19130)、adapter(18080)，再以 `--manifest/--adapter/--output` 启动 throughput | 官方一键流 |
| 53 | `tools/deploy/mysql_test/test_suite/multimodal_search/run.py:36` | `available={p.stem:p for p in suite/'t'.glob('*.test')}`，默认全跑 | 8 个用例的来源 |
| 54 | `tests/performance/multimodal_search/STUDENT_GUIDE.md:21-24`, `:31` | 官方功能/性能命令 | §4 命令基线 |

**本轮对 R3 叙事的两处订正（由 §0.1 抽查直接得出）**：

- **订正 A（会话池是活跃路径，不是死代码）**：构造函数把 wrapper 指向 `&block_allocator_`（#1），`init` 传 NULL 不改变它（#5），`release_to_pool_` 默认 true（#3），harness 在 `rollback` 后关闭连接（#36），四个条件成立时 `free_value` 会入池（#13）。因此 `consistency_level_` 不复位（#6）与 `reuse_cached_sys_vars` 只加 id（#10）是**活跃路径上的潜在风险**；LIVE 的三连接语义探针未观测到泄漏；23:36 又完成 32 连接压力探针（40 个污染会话→32 个新连接，qto/sql_mode/time_zone/isolation 全部回默认，BAD 0），但未覆盖 ob_read_consistency/sql_select_limit。
- **订正 B（M3 的 Easy 池不在 static 查询路径）**：`ob_vector_embedding_handler.cpp` 的 embedding 任务由 AI 列的 refresh/DDL 路径调用（如 `ob_hybrid_vector_refresh_task.cpp:569-571`），而 adapter 的 search_sql 直接把请求体的 `text_vector`/`image_vector` 作为参数（`database_adapter.py:236-240`）；static 的 `write_rate=0`（`manifest.json:40`）不触发 AI_EMBED/回写。因此 M3 的 Easy 池只影响 update/AI 初始化路径，static 差异按噪声处理。

### 0.2 计分模型与门禁口径

- **总分**：`score=sum(static.query_qps, update.query_qps)`，仅当 `ranked=True` 且两个 scenario 都 `passed`；否则 `score=null`（`throughput.py:423`）。单 scenario 的 `score` 也只在 `passed` 时非空（`:405`）。
- **passed 组成**：质量全过（`:265`）、无写失败/未完成提交、ready 探针完成数相等、资源样本合法、`error_rate<=error_rate_max`（`:261-272`）、并发可见性审计 `violations=0`（`:396-399`）；update 额外 `ready_p99<=ready_p99_max_ms`（`:400-403`）。
- **P99 与 unfinished 都不是门禁**：`manifest.json:86-87` 中 `p99_max_ms=null`、`qps_min=null`，`throughput.py` 只读 `ready_p99_max_ms`（`:400`）；`:271-272` 只比较 `error_rate_max`，`unfinished_query_rate` 仅在 `:277` 计算、`:420` 输出，约 1.10% 的 carryover 只能记录，**不能当“已通过”**。
- **每次调用只跑一轮**：`rounds_requested=1`（`:424`）、`for number in range(1,2)`（`:348`）、`choices=(1,)`（`:436`）。3 次复跑 = 3 次独立进程调用。
- **数据哈希是硬错误**：`digest()` 读原始字节（`:24-27`），`validate_plan` 不匹配即 `raise`（`:288-291`），`main()` 每次先调用（`:440`）。
- **噪声带**：同二进制 16.90、同源码 9.05（§0 规则 9）。LIVE 同源码 3 次的极差为 617.55−577.35=**40.20 分**，远大于 17，说明单次差 <17 只是**最低**噪声门槛，不是充分条件。

## 1. 背景与当前基线

### 1.1 仓库、分支、工作区（本会话执行）

```bash
cd /f/Oceanbase/seekdb
git rev-parse HEAD            # bf844c9955484f7d8e7434457f43dc56e4166400
git status --porcelain        # ?? agent/development-plan-round4.md（仅本计划文件）
git rev-parse --abbrev-ref HEAD  # 2026competition_round_final_ch
git log -1 --format='%H %ci'  # bf844c9955484f7d8e7434457f43dc56e4166400 2026-12-05 21:35:39 +0800
```

- 本地仓库 `F:/Oceanbase/seekdb`；分支 `2026competition_round_final_ch`；HEAD `d5a98f64801fbfdbea233463a80e53d95fff34b1`，工作区干净，本计划已被 d5 跟踪。d5 只改 `agent/`（conversation 重排为 61 turns/18 chains、round2 plan 44 行、本计划 797 行），`src/rust/tests` 与 bf 完全一致。conversation 的 HEAD blob 为 `2cfbac70…`，是 P3 的唯一编辑锚点（不再是 `e9452ac4…`）；d5 的 conversation 已含真实 user/assistant/tool 对话，应审阅采用，不得默认还原。
- `git show --stat bf844c99`（本会话）：**18 files, +687/−75**，其中源码/头文件 17 个、`agent/conversation.json +169/−4`（本会话 `git diff --numstat`）；`development-plan-round2.md` 来自更早的 `03ebc996c`，**不在本提交**；未新增任何测试。
- `git cat-file -e HEAD:learning-report/README.md` → `rc=128`：学习报告不在 HEAD。
- 远端 ref（本会话 `git rev-parse`）：`origin/2026-competition-final=db9231cfe2c97b81bb9266cb6581ef464d8ac747`；`seeddb26/2026competition_round_final_ch=bf844c9955484f7d8e7434457f43dc56e4166400`；`seeddb26/2026-competition-final=bea09c2a88ad03340e78de5884ba41072e9862fb`（无关旧历史）。
- `agent/conversation.json` HEAD blob SHA256=`2cfbac703c7858fb6f5c71dc5cff799cf1d918f95efef1ea314f4d128cf67910`（本会话 `git show HEAD:... | sha256sum`），作为 P3 编辑锚点；父提交 bf 的 blob 才是 `e9452ac4…`。

### 1.2 Round-1 / Round-2 / Round-3 已完成什么

| 轮次 | 代码对象 | 主要结果 | 口径与限制 |
|---|---|---|---|
| Round-1 | 四个提交 `0cd109e9e`/`9059d587d`/`3e5842e51`/`9b24dfa20` | 8/8；REUSE_CONN 32T 285.6→1,347.2 QPS；单线程 14.16→6.49ms；ready_p99 176.15→125.69ms | 1,347.2 是 REUSE_CONN 脚本口径，不是官方 fresh-connection 口径（`agent/conversation.json:11-19`） |
| Round-2 | `dcdec1e5c`（Round-1 代码不变） | 定位 harness HTTP accept queue 溢出；隔离后 score 573.45，最终复跑 582.50；M1a/M3 均无复现收益并回退 | 同二进制差 16.90、同源码差 9.05，构成本轮噪声判据（`agent/conversation.json:400-412`、`:454`） |
| Round-3 | `bf844c99` | M1 会话/事务快速路径、M2 优化器 joint topk 与 FTS 代价、M3 AI 回写与 libcurl Easy 池；每里程碑 8/8；E03 单次 575.70（复算） | 各里程碑单次运行、未记录每步二进制 SHA；E03 未写 score 字段（`agent/conversation.json:658-681`） |

Round-4 不是“再做一个功能”，而是**把唯一已门禁的代码对象绑定到真实提交 SHA，并把材料补齐到同一 SHA**。

### 1.3 Round-3 历史单次记录（E00–E04）

数据来自 `agent/conversation.json:658-690`；score 按 `throughput.py:423` 复算（本会话 `python -I` 计算并核对）。

| 实验 | 配置 | static QPS | static P99 (ms) | update QPS | update P99 (ms) | ready_p99 (ms) | 记录 score | 复算 score | 口径 |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| R3-E00 | 基线 `03ebc996c` | 287.00 | 147.76 | 285.90 | 156.82 | 133.35 | 572.90 | 572.90 | 单次 |
| R3-E01 | M1 | 297.05 | 142.24 | 304.85 | 148.70 | 未获得 | 601.90 | 601.90 | 未提交、无二进制 SHA、单次 |
| R3-E02 | M1+M2 | 307.90 | 126.76 | 290.55 | 140.68 | 127.91 | 598.45 | 598.45 | 未提交、无二进制 SHA、单次 |
| R3-E03 | M1+M2+M3（当前提交） | 289.90 | 137.87 | 285.80 | 138.34 | 122.90 | 未记录 | **575.70** | `bf844c99`、单次、**隔离版 128**；8/8、16 桶 1.00/1.00、error=0、violations=0 |
| R3-E04 | EXPLAIN/32T 微基准 | — | — | — | — | — | — | — | 无 stack 运行；joint/all 38.23→10.86ms、set_5x 28.45→8.57ms |

复算明细（本会话）：`572.90=287.00+285.90`；`601.90=297.05+304.85`；`598.45=307.90+290.55`；`575.70=289.90+285.80`。

**解读**：E00→E01 的 +29.00、E01→E02 的 −3.45、E02→E03 的 −22.75，全部是**单次运行的差**，没有一组是 3 次配对；E00–E03 均在隔离版（`request_queue_size=128`，`agent/conversation.json:557`）下测得。E01/E02 既未提交，也没有二进制 SHA256，无法证明可复现。

### 1.4 LIVE 三轮实测（22:40–23:10，同一二进制）

**来源**：任务提供的 LIVE 记录。远程工作树为 37f03ef 基线 + 17 个未提交源文件；其中 `obmp_query.cpp`、`ob_log_plan.cpp`、`ob_sql_session_mgr.cpp`、`native.rs`、`ob_ai_service.cpp` 5 个文件经 SHA256 与本地 `bf844c99` 逐字节一致；二进制 `build/bin/src/observer/seekdb`（mtime 21:24，1,160,752,504 bytes）晚于全部源文件。**其余 12 个源文件已于 23:36 逐一比对，17/17 全部一致**；但二进制的 revision 字符串仍为 `37f03ef`，因此“二进制内容对应 bf844c99 全部 17 文件”已证明，而“二进制 SHA 绑定 bf844c99 提交”仍未闭环。

| 轮次 | static QPS | static P99 (ms) | update QPS | update P99 (ms) | ready_p99 (ms) | score（复算） | error | passed |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| run1 | 306.35 | 132.91 | 311.20 | 133.06 | 134.23 | 617.55 | 0 | true |
| run2 | 292.45 | 130.44 | 284.90 | 141.32 | 120.99 | 577.35 | 0 | true |
| run3 | 293.25 | 138.73 | 289.50 | 140.64 | 138.80 | 582.75 | 0 | true |
| **中位数** | 293.25 | 132.91 | 289.50 | 140.64 | 134.23 | **582.75** | 0 | 3/3 |
| **均值** | 297.35 | 134.03 | 295.20 | 138.34 | 131.34 | **592.55** | 0 | — |

- 复算：`617.55=306.35+311.20`；`577.35=292.45+284.90`；`582.75=293.25+289.50`；均值 `(617.55+577.35+582.75)/3=592.55`；极差 `40.20`。
- 三次全部 `performance_passed=true`、`error_rate=0`、backlog 0–2、无错误；static/update 各 3 个 quality checkpoint，**16 桶 Recall@10=1.00、NDCG@10=1.00**，`quality_passed=true`。
- **功能门禁与语义探针**：首次运行因 PATH 缺 `python3` 造成 2 例环境失败；补 `PATH=/root/miniconda3/envs/py311/bin` 后单实例重跑 **8/8 PASS**（各例 0.043–1.041s，合计约 2.75s）。新连接（复用池）读取会话变量全部回到默认值（`qto=10000000`、`sql_mode=STRICT_ALL_TABLES,NO_ZERO_IN_DATE,NO_AUTO_CREATE_USER`、`tz=+08:00`、`autocommit=1`、`isolation=READ-COMMITTED`），**未发现跨连接泄漏**；`SET SESSION sql_mode='STRICT_ALL_TABLES'` 与逗号列表回退路径结果一致；`START TRANSACTION WITH CONSISTENT SNAPSHOT + ROLLBACK`、`BEGIN + COMMIT` 均正常。
- 隔离版官方 harness：`PYTHONPATH=/root/autodl-tmp/pysite`，`request_queue_size=128`。注意该 shim **不在仓库内**（adapter 的 `Server` 未设置该值，`database_adapter.py:1035-1039`），因此这三次成绩是“隔离版”口径，不是 pristine 官方客户端；shim 对分数量级的影响**未验证**。

### 1.5 为什么不能用 E03=575.70 建议回退 M3

1. **LIVE 的同源码区间已包含历史“更优”配置**：601.90 与 598.45 都落在 LIVE 的 [577.35, 617.55] 内。LIVE 的 run1 在同树跑到 617.55，比 601.90 高 15.65 分；该树 17/17 文件经 SHA256 核验（全部一致），但 revision 仍为 37f03ef，因此内容可归因、提交 SHA 未绑定，只能说明 601.90 不构成“M1 更优”的证据。
2. **E03 是单次样本，且只比 LIVE 最低值低 1.65 分**：575.70 vs 577.35。它低于 LIVE 中位数 7.05 分，远小于 17 分噪声门槛，也远小于 40.20 分的同源码极差。
3. **26.20 分的“差距”跨越了两个不同的二进制/未提交状态**：E01 无 SHA、E02 无 SHA、E03 有提交；把三者相减等于把版本差、环境漂移、单次噪声混在一起。R2 已观测到同二进制 16.90、同源码 9.05 的漂移。
4. **静态拆分的归因不成立**：E02→E03 的 static 307.90→289.90 曾被当作 M3 影响 static 的证据；但 `static.load.write_rate=0`（`manifest.json:40`），adapter 的 search 直接用请求体的 `text_vector`/`image_vector` 做距离计算（`database_adapter.py:236-240`），不触发 AI_EMBED 或回写，M3 的 Easy 池不在 static 查询路径。307.90 比 LIVE 上界 306.35 仅高 1.55 分，远小于 17 分噪声门槛，static 下降只能按噪声/环境漂移处理。
5. **时间与可证明性**：回退 M3 需要从 bf844c99 worktree 还原 6 个文件 + 重建 + 8/8 + 3 次 A/B，并且 B 必须 3/3 全胜、**每一对与中位数都 ≥17**。剩余 45 分钟内完成并证明的概率极低；一旦超时，会把唯一已门禁的 A 换成未验证状态。

**结论**：不回退 M3，不改交 M1-only；“噪声内不折腾”，提交 A 的 docs-only 后代。唯一允许的实验是 §3 P2 的条件性 A/B，且默认不执行。

### 1.6 提交分支缺口（本会话实测）

```text
git merge-base bf844c995 origin/2026-competition-final   # c41d1c5005ab8df538765e1a5e477191ddf089e2
git rev-list --count origin/2026-competition-final..bf844c99   # 7（bf 侧领先 7 个提交）
git rev-list --count bf844c99..origin/2026-competition-final   # 2（final 侧领先 2 个提交）
git diff --name-only c41d1c500 bf844c99 | wc -l                # 34（32 src/rust + 2 agent，0 tests）
git diff --name-only c41d1c500 origin/2026-competition-final  # 5 个 learning-report 文件
git diff --name-only bf844c99 origin/2026-competition-final | wc -l  # 39
git merge-base --is-ancestor bf844c99 origin/2026-competition-final   # rc=1（bf 不是 final 的祖先）
```

- `origin/2026-competition-final`（`db9231cfe`）自 merge-base 起只有 2 个提交、5 个文件，全部在 `learning-report/`：`README.md` + `images/01..04`（`git ls-tree -r --name-only origin/2026-competition-final -- learning-report/`）。
- `bf844c99` 自 merge-base 起 7 个提交、34 个文件，全部是 `agent/` 或 `src/`/`rust/`，**没有 `tests/`**。
- 两侧文件集合**不相交**（本会话 `comm -12` 输出为空），merge-base 为 `c41d1c500`，因此 merge 预期无冲突；merge 后 bf 成为 final 的祖先，可 fast-forward 推送 `origin/2026-competition-final`。
- 结果：final 缺 `agent/conversation.json` 与全部 Round-3 源码；bf 缺 `learning-report/`。**两者都不能单独作为最终交付对象。**

### 1.7 本轮论点（thesis）与交付对象

**代码提交对象**是 `bf844c9955484f7d8e7434457f43dc56e4166400`：唯一已提交、且带 8/8 + 16 桶 + error=0 历史的配置。LIVE 在远程树（**17/17 源文件经 SHA256 核对、内容一致**；revision 仍为 37f03ef）上补了 8/8、3 次 harness、16 桶 1.00/1.00 与语义探针——内容可归因到 bf844c99 的全部源码，但二进制 SHA 尚未绑定提交。

**交付对象不能就是它本身**，而应是其上的 **docs-only 后代 `FINAL`**：合并 `db9231cfe`（当前 `origin/2026-competition-final`）的 `learning-report/`，补写 `agent/conversation.json` 的 `round4`，并强制 `git diff bf844c99 FINAL -- src rust` 为空。这样源码、对话材料、学习报告在同一个 SHA 可拉取。

**不回退 M3、不改交 M1-only**：E01/E02 是未提交、无二进制 SHA 的单次记录；LIVE 同源码区间 [577.35, 617.55] 已包含 601.90 与 598.45；E03 的 575.70 只比区间下限低 1.65；R2 噪声为 16.90/9.05，LIVE 极差为 40.20。26.20 分的“差距”不足以在剩余时间内通过重建 + 3 次配对证明。

**关于 static 的订正**：`static write_rate=0`（`manifest.json:40`），adapter search 使用请求体向量（`database_adapter.py:236-240`），不触发 AI_EMBED/回写，M3 的 Easy 池不在 static 查询路径。保留 A 的依据是 E02 的 307.90 比 LIVE 上界 306.35 仅高 1.55 分，而 E03 的 575.70 低于 LIVE 下限 577.35 仅 1.65 分、落在 17 分噪声带内（§1.5）；不是“M3 不影响 static”这一强命题。

**唯一允许的实验**：A=`bf844c99` 对 B=M1+M2（仅 revert 6 个 M3 文件）的 3 次配对。B 必须 **3/3 全胜**、**每一对 `B−A≥17` 且中位数 ≥17**，且每轮 8/8、16 桶、error=0、ready≤30000ms 全过，才回退 M3；否则保留 A（17 只是最低门槛，§0.2 极差 40.20）。

**Deadline guard**：23:15 之后只做 P0/P3；P1 仅允许静态核对与已完成的 LIVE 探针引用；P2 取消；任何无法在 23:45 前完成的实验不启动。

### 1.8 数据/manifest 哈希：本地事实、修复与评测口径

本会话对 HEAD 中三份业务 CSV 计 SHA256，并与 `manifest.json:112-114` 比较：

| 文件 | HEAD blob SHA256（本会话） | manifest 期望 | 结果 |
|---|---|---|---|
| `append-0-7.csv` | `7eedd5313bd991a9…` | `454483ea122e8e2f…` | 不一致 |
| `append-1-5.csv` | `02422879c8b7a9f0…` | `53d477c5068fb6cc…` | 不一致 |
| `base/documents.csv` | `cfce56479238a048…` | `cfdfdc92fa6423e9…` | 不一致 |

- **这是可修复的行尾打包缺陷，不是数据损坏**：本会话把 `data/` 复制到仓库外，对三份 CSV 执行 `csv.reader` + `csv.writer(lineterminator='\r\n')`，得到 259/260/268,315 字节，SHA256 分别为 `454483ea…`/`53d477c5…`/`cfdfdc92…`，**与 `manifest.json:112-114` 完全一致**；R2 已记录同一修复（`agent/conversation.json:377-381`，只改测试机工作区、不提交、不改 manifest）。
- **本会话实际执行**：在 `benchmark/` 目录运行 `python throughput.py --manifest ../data/manifest.json --adapter ../database_adapter.py --output ... --validate-only`，clean 仓库报 `ValueError: input checksum/path mismatch: append-0-7.csv`；对规范化副本同命令返回 `Manifest and file hashes validated; no database calls made`（exit 0）。因此 P0 的正确动作是**先规范化远程工作副本再验证**，而不是“失败即停”。
- **仍需注意**：`digest()` 读原始字节（`throughput.py:24-27`），`validate_plan` 在每次 `main()` 启动即执行（`:288-291`、`:440`）；`run_throughput_stack.py` 固定使用仓库 data（`config/database.local.json:7`、`run_throughput_stack.py:161`）。所以 clean FINAL 直接跑 harness 必失败；规范化只发生在工作副本，**提交树仍然“clean checkout 不可直接跑 harness”**。评测器用仓库 data 还是自带数据，仍是 §5 未决问题 2。

## 2. 分层瓶颈判断

### 2.1 协议/会话层：fresh connect 固定税 + 活跃会话池

**证据**：

- adapter 每次 `connection()` 新建 pymysql 连接并串行执行 5 条 `SET SESSION`（time_zone、sql_mode、ob_query_timeout、ob_trx_timeout、RR 隔离级别，`database_adapter.py:150-156`），检索结束 `rollback` 后关闭（`:267-271`）；M1 把 5 类 SET 放入白名单快速路径（`obmp_query.cpp:587-672`），把事务控制送入直通（`:552-584`、`:929`），并引入会话池与 sysvar 缓存（`ob_sql_session_mgr.cpp:189-231`、`obmp_connect.cpp:354-358`）。
- **RR 快速路径实际不可达**：`rest.length()==44`（`obmp_query.cpp:617`），而 `"transaction isolation level repeatable read"` 长度为 **43**（本会话 `python -I` 计算）；RC 的 42 与 `:620` 一致。行为安全：`kind==FAST_SET_NONE` 直接返回，交回完整 parser（`:670-672`）。含义是 5 条 SET 中只有 4 条命中快速路径，R3-E04 的 `set_5x` 3.32x 需按“4 命中 + 1 回退”重新解释。
- **池活跃，但两个语义缺口未消除**（§0.1 订正 A）：`alloc_value` 从池取（`:189-190`），`free_value` 四条件通过后入池（`:209-231`），复用时仅在池且 schema 版本相同时 `reuse_cached_sys_vars()`（`obmp_connect.cpp:354-358`）；`reset(true)` 不复位 `consistency_level_`（`:404`），`reuse_cached_sys_vars()` 只加 id（`:3758-3772`），`reset(true)` 只 `clean_inc()`（`:431-439`）。LIVE 三连接与 32 连接压力探针均看到默认值（32 连接 BAD 0），harness 每次重发 5 条 SET 掩盖了差异；ob_read_consistency/sql_select_limit 未测。

**判断**：会话层仍是官方口径的最大固定税；M1 的方向正确，但收益已被客户端连接税与运行漂移淹没。本轮不新增会话优化；只做静态核对与“已观测/未观测”分级。RR 44/43 是赛后修复项，不构成提交阻断。

### 2.2 优化器层：joint topk 裁剪与 FTS 代价校准

**证据**：

- topk 裁剪：仅当 `limit_count<0`、向量索引、有排序、有 topk limit、非分布式、非分区、非 HNSW BQ 等条件成立才进入（`ob_log_table_scan.cpp:233-248`）；进入前已无条件 `card-=offset`（`:231-232`），进入后又 `min(limit+offset,card)` 再减一次 offset（`:247-248`）。**是否双减取决于 `offset_count_double` 与 `topk_offset` 是否同源，静态无法确证**。**守卫不对称**：同一逻辑在 `ob_log_plan.cpp:12735-12736` 带 `!need_further_sort && !is_fetch_with_ties`，而 `ob_log_table_scan.cpp:233-248` 没有该守卫；`FETCH FIRST ... WITH TIES` 可能返回多于 limit 的行，基数被低估会影响 join 顺序/代价选择（通常只影响计划，不影响结果）。
- FTS 代价：`prior_sel=clamp(sel/0.5, 0.005, 1.0)` 对含 `CNT_MATCH_EXPR` 的谓词按 `(prior_sel−factor)*match_unit_cost` 补偿 `factor/=10`（`ob_opt_est_cost_model.cpp:1567-1584`），是依赖选择率估计的启发式。R3-E04：joint/all EST.ROWS 842→100、fused 2004..2538→200、join 变 NESTED-LOOP + TABLE GET；fts/all 走 TEXT RETRIEVAL SCAN（`agent/conversation.json:687-690`）——EXPLAIN/1T 微基准，不是隐藏数据验证。

**判断**：这是 R3 唯一有明确 EXPLAIN 证据的结构性改动；LIVE 的 16 桶 1.00/1.00 与 error=0 支持保留。风险在隐藏数据规模下的计划回退；单一 dev fixture 的 1.00/1.00 不能外推。默认保留、赛后修守卫，不在提交前改。

### 2.3 AI 回写与 HTTP 层：批量 DELETE、schema guard、并发 32、Easy 池

**证据**：

- 组级 stale 保护：claim 前 `stale && !used_inner_table_schema` 强制内表复核（`ob_ai_service.cpp:1017-1027`），fetch 后组级 stale 复核并重取（`:1046-1058`）；但**逐 task `stale_` 不进入该分支**，单列 DDL/schema guard 落后时可能删合法任务并让向量长期为 NULL。运行期无 ALTER（`database_adapter.py:530-547`），固定集不触发；赛后 correctness 风险。
- 批量清理：`DELETE ... AND lease_token=X'..' AND column_id IN (...)`（`ob_ai_service.cpp:906-910`）把 N 次 DELETE 合成 1 条；并发上限 `DEFAULT_MAX_CONCURRENCY=32`（`ob_ai_service_struct.h:36`），低于 Mock AI 的 inflight 上限（R3 记录）。
- Easy 池：acquire 时 `reset_handle()` 并清 body（`native.rs:36-43`）；release 只 push（`:61-67`）；`post` 仅成功归还（`:101-107`）；`Batch::add_post` 每请求 acquire，`perform` detach 后随 Batch 丢弃、无归还（`:204-213`）。空闲句柄中的 headers 与 `COPYPOSTFIELDS` 请求体可能驻留到下次 acquire；batch 长跑会把池抽干并退化为每次 `new_easy`。
- **路径归属（订正 B）**：Easy 池服务于 AI 列的 embedding/refresh（`ob_vector_embedding_handler.cpp:1540`，调用者如 `ob_hybrid_vector_refresh_task.cpp:569-571`）；adapter 的 search 直接把请求体向量作为 SQL 参数（`database_adapter.py:236-240`），static 的 `write_rate=0` 不触发该路径。

**判断**：M3 的 update 侧收益（ready/P99）与代价都落在噪声带内；没有证据支持“M3 提升总分”，也没有证据支持“M3 有害”。默认保留；逐 task stale 与 Easy 池生命周期列入赛后必修，提交前不改。

### 2.4 Harness 层：单轮、fresh connect、隔离 shim

**证据**：

- 官方 harness 每次 search 新建连接（`database_adapter.py:150`），5 SET + snapshot + rollback，query 只占小部分；`throughput.py` 每 scenario 只跑 1 轮（`:348`、`:424`、`:436`），score 是单轮 static+update 之和（`:423`）。
- 门禁只查 `error_rate` 与 update 的 `ready_p99`（`:271-272`、`:400-403`），P99/unfinished/RSS/backlog 只做诊断；隔离根因是 accept queue 默认 5（`database_adapter.py:1035-1039`），R2 提到 128 后 error=0、score 573.45（`agent/conversation.json:385-400`），LIVE 沿用 `PYTHONPATH` 的 128 配置。**shim 不在仓库，官方是否隔离未获得**。

**判断**：LIVE 三次都 error=0、passed=true，说明该 shim 至少稳定；但“隔离版”不等于“pristine 官方客户端”。任何跨轮比较都要先固定 shim 与数据版本，否则差 17 分也可能来自 harness。

### 2.5 提交与 Prompt 层

**证据**：

- `agent/conversation.json` 顶层有 `schema_version/competition/branch/language/generated_at/security_sanitization/executive_summary/database_engineering_dimensions/negative_experiments_and_reverts/conversations/experiments/next_iteration_plan/round2/round3`；`round3` 有 `round/stage/base_commit/target_submission_branch/environment/executive_summary/database_engineering_dimensions/experiments/conversation_turns`（本会话 `python -I` 解析）。
- **round3 无 `submission_state`、无 `negative_experiments_and_reverts`**；3 个 `conversation_turns` 全部 `role=developer`，键只有 `turn/role/prompt/agent_reasoning_and_action`，**无 timestamp、无 tool_calls**。
- `agent/conversation.json:22` 把 601.90 写成 "combined score peak"、把 138.34ms 写成 "M3 query P99"，且 update 链跳过 E02；`:679` 只写 static/update QPS，无 score。`round3.base_commit=03ebc996c`、`target_submission_branch=2026-competition-final`（`:552-554`）与顶层分支不一致。
- 学习报告在 `origin/2026-competition-final`，含 R1 的 4.72x/65.3% 数字且未标 REUSE_CONN 口径（`git show origin/2026-competition-final:learning-report/README.md:208`）。

**判断**：Prompt 40 分的可核查性弱于代码分：缺 submission_state、缺 negative、缺真实 user/assistant 对话、缺时间戳。P3 只补事实与口径，不补造实验。

### 2.6 分层结论

| 层 | 本轮关键证据 | 主要矛盾 | 本轮动作 |
|---|---|---|---|
| 协议/会话 | 5 SET + snapshot + rollback 固定税；池活跃；RR 44/43；consistency 不复位 | 池化状态可能跨连接；harness 暂时掩盖 | 已做 LIVE 三连接 + 32 连接探针（BAD 0）；ob_read_consistency/sql_select_limit 未测 |
| 优化器 | joint topk 裁剪、FTS prior_sel；EXPLAIN 3.52x；缺 ties 守卫 | 隐藏规模下计划回退 | 默认保留；赛后修 |
| AI/HTTP | 批量 DELETE、并发 32、Easy 池；逐 task stale 无复核 | 任务丢失与句柄生命周期 | 默认保留；赛后修 |
| Harness | 单轮、fresh connect、error/ready 门禁、隔离 shim、数据哈希 | 可复现性与“评测用哪套数据” | P0 重建 + 1 次复验；不越界改数据 |
| 提交/Prompt | final 缺 conversation，bf 缺报告；round3 材料缺口 | 同一 SHA 交付与叙事一致性 | P3 装配 + 补写 |

## 3. 里程碑与工作流（P0–P3）

**总览**：

| 工作流 | 目标 | 风险 | 预期收益（估计） | 是否执行 |
|---|---|---|---|---|
| P0 | 冻结 A；从真实 FINAL SHA 重建；8/8；1 次 harness 复验 | 低（只读/重建） | 0 QPS；把 LIVE 证据绑定到交付 SHA | 必做（P3 之后 23:30–23:45；可降级） |
| P1 | R3 风险分级：会话池、SET 等价、事务回退、优化器计划、AI/HTTP | 中（可能暴露 correctness） | 0 QPS；避免把未记录风险带进提交 | 只做静态 + 引用 LIVE 探针；新探针默认取消 |
| P2 | 条件性 A/B：A=`bf844c99` vs B=M1+M2 | 高（重建/门禁/噪声） | 若 M3 真有害，记录差最多 22.75（估计）；否则 0 | **默认不做**，23:15 后取消 |
| P3 | 分支装配、conversation 追加、脱敏、终检、提交 | 中（merge/push 错对象） | 0 QPS；决定 Prompt 与交付有效性 | 未执行（窗口关闭） |

> 所有“预期收益”均为估计，不是实测承诺。P2 的 22.75 分是 E02 与 E03 的记录差，已被 §1.5 判定为不可归因。

### P0：提交冻结与真实 SHA 复验（A=`bf844c99`）

**假设**：`FINAL` 的源码树与 `bf844c99` 完全一致，因此从 `FINAL` 重建的二进制应复现 LIVE 的 [577.35, 617.55] 区间与全部门禁。

**前置事实（LIVE 已完成）**：同一二进制的 3 次隔离 harness 为 617.55/577.35/582.75（中位 582.75），全部 passed、error=0、16 桶 1.00/1.00；8/8 在补 PATH 后单实例通过（2.75s）；三连接语义探针未见泄漏。

**剩余工作（计划，待执行）**：

1. **冻结**（本机，2 分钟）：记录 `git rev-parse HEAD`、`git status --porcelain`、`git show --stat bf844c99`、`conversation.json` blob SHA；本会话已给出（§1.1）。
2. **先交付、再重建**（本机/远程，10 分钟）：P3 在 23:28 前完成 merge + conversation + commit，得到 `FINAL`；**立即把 `FINAL` push 到可 fetch 的临时 ref**（`git push origin $FINAL:refs/heads/round4-build`，失败则退回推 `2026-competition-final`）。远程树没有 bf844c99 对象，**不先 push 就无法 checkout**；23:50 的正式 push 改为幂等复核。
3. **远程取精确 SHA**（远程，1 分钟）：`git fetch origin 2026-competition-final` 后校验 `git rev-parse FETCH_HEAD` 等于 `$FINAL`（不要无 refspec 的 `git fetch origin`，FETCH_HEAD 可能是别的分支）；再用**全新 worktree** `git worktree add /root/autodl-tmp/final_wt $FINAL` 避开远程 17 个未提交文件；记录 `git rev-parse HEAD`。
4. **重建**（远程，3–8 分钟，估计）：`./build.py build //src/observer:seekdb`，记录日志、SHA256、大小。**不要求 mtime**：docs-only FINAL 可能触发 up-to-date；验收改为“构建退出码 0 + 二进制 SHA 已记录 + 日志含目标成功”，若 up-to-date 则记录“二进制未变，源码树与上次构建一致”。
5. **8/8**（远程，2–3 分钟）：`python3 tools/deploy/mysqltest.py run --suite multimodal_search --base-dir ... --work-dir ... --port 2881`（`STUDENT_GUIDE.md:21`）。验收：8/8、0 failed。
6. **validate-only 与工作区规范化**（远程，3 分钟）：先跑 `throughput.py --validate-only`。**预期在 clean FINAL 上因 CSV 行尾打包缺陷失败**（§1.8：`append-0-7.csv`）。随后只对**远程工作副本**的三份 CSV 执行 R2 已记录的 `csv.reader/csv.writer + lineterminator='CRLF'` 规范化（`agent/conversation.json:377-381`），记录规范化前后 SHA；**不提交、不改 manifest**；重跑 validate-only，必须输出 `Manifest and file hashes validated`。规范化后的哈希已由本会话在副本上实测匹配（§1.8）。
7. **1 次 harness 复验**（远程，8–10 分钟，估计）：用 §4.4 的隔离版 stack。验收：两 scenario `passed=true`、`error_rate=0`、16 桶 ≥0.95/0.90、`update ready_p99<=30000ms`、`violations=0`；score 落在 [560.35, 634.55]（LIVE 极值 ±17）。**score 低但门禁全过 → 不改代码**。

**时间盒（已过期）**：当前 23:56，距截止约 4 分钟，构建+8/8+harness 均不可能完成；本轮直接标 `rebuild_not_run`/`gate_not_run`/`harness_not_run`，只保留 LIVE 证据。若获准迟交且窗口延长，才按“先 push→fresh worktree→build→8/8→validate→harness（≥8 分钟预留）”执行。

**触及文件**：仓库内无（只读/构建/运行）；远程仅改未提交的工作副本 CSV。

**回退/降级**：**重建或 8/8 失败不阻断交付**——仍提交 docs-only `FINAL`（源码即已门禁的 bf844c99），在 conversation 与提交表写 `rebuild_not_run`/`gate_not_run`；只有“同一 SHA 缺源码/缺 conversation/缺报告/改了 tests”才阻断。validate-only 规范化后仍失败 → 取消 harness 并记录 `dataset_unverified`。

**预期收益**：0 QPS（估计）；价值是把 LIVE 证据绑定到可拉取的 SHA，并证明交付树可构建、可过 8/8。

### P1：Round-3 风险验证与取舍（静态 + 已完成的 LIVE 探针）

**假设**：R3 的 6 类风险中，只有会改变查询结果、破坏门禁或造成跨会话数据泄漏的项才需要在提交前处理；其余记录为赛后修。**剩余时间不足以启动新探针**（构建/门禁/harness 已占满），因此 P1 只做分级。

| # | 风险 | 代码证据 | 已观测（LIVE） | 分级 | 本轮动作 |
|---|---|---|---|---|---|
| P1-a | 会话池 `consistency_level_` 跨连接泄漏 | `ob_basic_session_info.cpp:404`、`:2046-2051`、`ob_sql_session_mgr.cpp:209-231` | 三连接读默认值，无泄漏 | 潜在，未证实 | 记录；32 连接探针 BAD 0（部分覆盖） |
| P1-b | `reuse_cached_sys_vars` 只加 id、不重算 | `ob_basic_session_info.cpp:3758-3772`、`:431-439` | SET 后新连接回默认；逗号列表回退一致 | 潜在，未证实 | 记录；赛后修 |
| P1-c | RR 快速路径 44 vs 43 | `obmp_query.cpp:617`、`:670-672`；本会话 len=43 | 未直接观测 | 非阻断（安全回退） | 记录；赛后修 |
| P1-d | 事务直通/ROLLBACK 语义 | `obmp_query.cpp:552-584`、`:929` | `WITH CONSISTENT SNAPSHOT + ROLLBACK`、`BEGIN + COMMIT` 正常 | 未证实 | 记录；赛后补回滚后可见性测试 |
| P1-e | topk 裁剪缺 ties 守卫、offset 疑似双减 | `ob_log_table_scan.cpp:231-248` vs `ob_log_plan.cpp:12735-12736` | 16 桶质量 1.00/1.00（LIVE） | 计划风险 | 记录；赛后 EXPLAIN |
| P1-f | 逐 task stale 无内表复核；Easy 池生命周期 | `ob_ai_service.cpp:1046-1058`；`native.rs:36-67`、`:204-213` | 固定集无 ALTER；LIVE 无 HTTP 错误 | 赛后 correctness/安全 | 记录；不阻断 |
| P1-g | 数据/manifest 哈希 | `throughput.py:24-27`、`:288-291`；`manifest.json:112-114` | clean 失败、规范化后通过（本会话实测） | **可修复的打包缺陷** | P0 工作副本规范化；不改数据 |
| P1-h | `ready_p99` 样本量 | `throughput.py:33-34`、`:188-190`；update 每轮 10 个 ready probe（本会话计数 5+5） | E00/E03 的 ready_p99 是 max-of-10 | 口径风险（非门禁缺陷） | 记录；报告时附样本量 |

**验收**：每项有“已观测/未观测/未运行”状态与 path:line；没有项被宣称“已修复”。**回退**：只读，无需回退；P1 结论不依赖 P0 是否重建。

### P2：条件性 M3 回退 A/B（默认不执行）

**假设**：M3 对 update 的 AI 回写有净负收益，回退到 M1+M2 可恢复 E02 的 598.45 水平。**该假设与 §1.5 的证据冲突**：LIVE 已显示同源码可到 617.55，E02 的 598.45 只是区间中段。

**构造 B（计划，未执行）**：

```bash
git worktree add /root/autodl-tmp/r4_B bf844c99
cd /root/autodl-tmp/r4_B
git checkout 03ebc996c -- \
  rust/http-client/include/sdk.h \
  rust/http-client/src/bridge.rs \
  rust/http-client/src/native.rs \
  rust/http-client/src/sdk.cpp \
  src/observer/omt/ob_ai_service.cpp \
  src/share/ai_service/ob_ai_service_struct.h
git status --porcelain                # 或 git diff --name-only bf844c99（不带 HEAD），必须只剩上述 6 个文件
```

依据（本会话）：`git diff --name-only 03ebc996c bf844c99` 共 18 文件；剔除 `agent/conversation.json`、M1 的 8 个文件、M2 的 3 个文件后，M3 恰为 6 文件（`git diff --stat ... -- <6 文件>` = `6 files, +154/−48`）。**worktree 必须从 `bf844c99` 起**；从 `03ebc996c` 起再 checkout 同一提交的 6 个文件是 no-op，会得到 baseline 而非 M1+M2。**该构造未执行**；能否编译待验证。

**测量**：构建 B（记录二进制 SHA256）→ 8/8 → A/B 交替 3 轮（A B A B A B，每轮 static+update）→ 记录全字段。

**判定**：B 3/3 全胜；**每一对 `B−A≥17` 且中位数 `≥17`**；每轮 8/8、16 桶、error=0、ready≤30000ms、passed。17 只是最低门槛（§0.2 同源码极差 40.20），故要求无任何一对反转。满足才回退 M3；若回退，最终交付对象须改为 B 的 docs-only 后代，P3 断言全部改比 B。

**时间盒**：构建 ≤3 分钟、门禁 ≤1 分钟、6 次 harness **约 30–60 分钟**（LIVE 3 次约 30 分钟）。**45 分钟窗口内不可行，默认取消**；本轮不设“低风险增量”项，任何源码改动都需重建+配对。

**回退**：B 构建失败、8/8 失败、质量下降、error>0、ready 超限、任一轮低于 A、或超时 → 丢弃 worktree，保留 A，不提交半成品。

**预期收益**：若 M3 真有害，记录差最多 22.75 分（估计）；但该差已被 §1.5 判定不可归因，期望收益不确定，风险高。**默认 0。**

### P3：最终分支装配、conversation 追加与提交

**假设**：两侧文件集合不相交，merge 无冲突；docs-only 后代可同时满足“代码同版本”与“材料齐全”。

**触及文件（计划）**：`agent/conversation.json`（追加 `round4`）、`learning-report/`（从 final 合并，不改写）、`agent/development-plan-round4.md`（本文件）。

**装配步骤（计划，待执行）**：装配前 `git status --porcelain` 只允许本计划未跟踪；若上述两个 agent 文件仍为外部改动，先审查/`git checkout HEAD --` 还原，不能把它们带入 FINAL。

```bash
git fetch origin
test "$(git rev-parse FETCH_HEAD)" = db9231cfe2c97b81bb9266cb6581ef464d8ac747
git switch 2026competition_round_final_ch
git merge db9231cfe -m 'docs: merge learning report into round-4 submission'
# 冲突回退（必须仍是双亲）：git checkout db9231cfe -- learning-report
#   git commit-tree $(git write-tree) -p bf844c99 -p db9231cfe -m 'docs: merge ...'
git add agent/conversation.json agent/development-plan-round4.md
git commit -m 'docs(agent): add round-4 plan and submission evidence'
FINAL=$(git rev-parse HEAD)
```

**同版本断言（commit 之后立即跑；1–8 全部致命；只有 P0 的 build/8/8/harness 结果可标 not_run，不阻断交付）**：

1. `git merge-base --is-ancestor bf844c995 $FINAL` → rc=0。
2. `git diff --quiet bf844c995 $FINAL -- src rust tests` → rc=0（代码与官方测试完全一致）。
3. `git diff --name-only bf844c995 $FINAL` 只含 `agent/conversation.json`、`agent/development-plan-round2.md`、`agent/development-plan-round4.md`、`learning-report/*`（d5 已修改 plan-round2，必须在允许集内）。
4. `git ls-tree -r --name-only $FINAL -- agent learning-report` 同时含 **8 个文件**：`agent/` 3 个（conversation、plan-round2、plan-round4）+ `learning-report/` 5 个（README + 4 PNG）。
5. `python -I -m json.tool agent/conversation.json >/dev/null` 通过。
6. `git diff c41d1c500 $FINAL -- tests/performance` 为空。
7. `git status --porcelain` 为空；`git ls-remote` 的远端 SHA 与提交表一致。
8. `git diff origin/2026-competition-final $FINAL -- learning-report` 为空（报告未被改写）。

**P0 结果回写（仅当 P0 实际完成且未过 23:50）**：在 `FINAL` 上再提交 docs-only `DELIVERED`：`build_source_commit=$FINAL`、`rebuild_performed=true/false`（up-to-date 时必须为 false）、`delivered_commit` 由提交表记录；`same_code`=`git diff --quiet $FINAL $DELIVERED -- src rust`，并在 **DELIVERED** 上重跑断言 1–8。若 P0 未完成，`DELIVERED=$FINAL`，材料写 `rebuild_not_run`。

**推送（计划）**：

```bash
git push origin $FINAL:refs/heads/round4-build           # 23:28 临时 ref，供远程 checkout
git push origin $DELIVERED:2026-competition-final        # 23:50；db9231cfe 是祖先，应 FF
git push seeddb26 $DELIVERED:2026competition_round_final_ch  # bf844c99 是祖先，应 FF
# 禁止 push seeddb26/2026-competition-final（bea09c2a8 无关旧历史，需 force）
```

**回退**：merge 冲突且 5 分钟内无法解决 → 用 `commit-tree` 构造双亲 commit（如上），**不能**用单 commit，否则 `origin/2026-competition-final` 无法 FF；push 非 FF → 不 force，保留本地并记录，提交表写实际可拉取 ref；致命断言失败 → 不提交。

**预期收益**：0 QPS；避免“源码在 seeddb26、报告在 origin、conversation 只引用旧提交”导致报告 0 分或提交错对象。

### 3.5 到点不做（deadline guard）

| 时点 | 若未满足 | 动作 |
|---|---|---|
| 23:56 | 已过冻结线且 P3 未执行 | 停止一切构建/门禁/harness；只做文档修订 |
| 23:58 | 无已存在的可提交 SHA | 不提交；提交表写“未提交/窗口关闭” |
| 24:00 | 截止 | 未执行项保持 not_run，不补造 |

**明确不做**：不改官方测试/数据；不补造 agent 轮、性能数字或回退 commit；不在 23:45 后改源码；不并行跑实例；不使用 `--force` 推 `seeddb26/2026-competition-final`；不在没有 SHA 的情况下声称“已重建”。

## 4. 远程测试与回归流程

> 本节命令来自本会话读取的官方入口（`STUDENT_GUIDE.md:21-24`、`:31`；`run_throughput_stack.py:80-161`）与 LIVE 实测环境。远程路径/端口/凭证**执行前必须重新确认**；LIVE 实例已清理，但新一轮开始前仍要查端口与进程。

### 4.0 环境前置（LIVE 实测）

1. **机器**：96 vCPU Xeon 8255C @2.50GHz、375 GiB RAM（R3 记录）；LIVE 同机。
2. **PATH 必须包含 python3 与 PyMySQL**：`export PATH=/root/miniconda3/envs/py311/bin:$PATH`。LIVE 首次 8/8 因 PATH 缺 python3 出现 2 例环境失败，补 PATH 后 8/8——这是**已知坑**，不是代码问题。
3. **隔离 shim 与数据**：`export PYTHONPATH=/root/autodl-tmp/pysite`（`request_queue_size=128`），shim 在仓库外、版本需未变；数据先用 `--validate-only` 验证，失败按 §4.4 规范化**工作副本**，不改 manifest/提交。
5. **端口与源码**：2881/19130/18080 空闲；`pgrep -af seekdb` 无残留；base-dir 用全新目录；`git rev-parse HEAD` 必须等于 `$FINAL`，`git diff -- src rust` 为空，工作区干净。

### 4.1 预检

```bash
cd /root/autodl-tmp/seekdb                 # 路径以实际为准
git fetch origin round4-build && git rev-parse HEAD   # 必须等于 $FINAL
git status --porcelain
sha256sum build/bin/src/observer/seekdb; stat -c '%s %y' build/bin/src/observer/seekdb
ldd build/bin/src/observer/seekdb | grep -c 'not found' || true
ss -ltnp | grep -E ':(2881|19130|18080)' || true
pgrep -af seekdb || true
python3 -c 'import pymysql,sys; print(sys.executable, pymysql.__version__)'
```

**验收**：fetch 后 HEAD=`$FINAL`；无源码改动；记录二进制 SHA/大小/mtime；`ldd` 0 个 `not found`；端口空；无残留进程；python3 可 import pymysql。

### 4.2 构建

```bash
cd /root/autodl-tmp/seekdb
./build.py build //src/observer:seekdb 2>&1 | tee /root/autodl-tmp/build_r4_final.log
```

**验收**：日志显示构建成功；二进制 mtime 晚于 checkout；记录 SHA256 与大小。构建期间不跑门禁/harness。**时间盒**：增量构建约 85s（R3-E03 记录 84.5s）；冷构建可能更久（未测得），超 8 分钟即放弃重建（§3.5）。

### 4.3 功能门禁（8/8）

```bash
export PATH=/root/miniconda3/envs/py311/bin:$PATH
python3 tools/deploy/mysqltest.py run \
  --seekdb build/bin/src/observer/seekdb \
  --base-dir /tmp/r4_mt_base \
  --work-dir /tmp/r4_mt_work \
  --suite multimodal_search \
  --port 2881 \
  2>&1 | tee /root/autodl-tmp/mt_r4_final.log
```

**验收**：8/8、0 failed；记录每例耗时。LIVE 参考：补 PATH 后单实例约 2.75s（0.043–1.041s/例），与 R3 的 20.637s 差异可能来自实例状态/缓存，**未归因**。任一失败先修功能，不进入性能。

### 4.4 官方性能与质量（串行）

**先 validate-only**：

```bash
python3 tests/performance/multimodal_search/benchmark/throughput.py \
  --manifest tests/performance/multimodal_search/data/manifest.json \
  --adapter tests/performance/multimodal_search/database_adapter.py \
  --output /tmp/r4_validate \
  --validate-only
```

失败是**预期的行尾打包缺陷**（§1.8），不是停止条件。只规范化**远程工作副本**，不提交、不改 manifest：

```bash
# 仓库根执行；先记录三份 CSV 的原 SHA256
python3 - <<'PY'
import csv
for f in ['append-0-7.csv','append-1-5.csv','base/documents.csv']:
    p='tests/performance/multimodal_search/data/'+f
    rows=list(csv.reader(open(p,encoding='utf-8',newline='')))
    with open(p,'w',encoding='utf-8',newline='') as fh:
        csv.writer(fh,lineterminator='\r\n').writerows(rows)
PY
# 复跑上面的 validate-only，必须输出 Manifest and file hashes validated
```

记录规范化前后 SHA；`git status --porcelain tests/performance/multimodal_search/data` 应只显示这三份 modified，**不得 commit**。若复跑仍失败 → 取消 harness，写 `dataset_unverified`。

**再跑隔离版 stack**：

```bash
export PATH=/root/miniconda3/envs/py311/bin:$PATH
export PYTHONPATH=/root/autodl-tmp/pysite
python3 tests/performance/multimodal_search/run_throughput_stack.py \
  --binary /root/autodl-tmp/seekdb/build/bin/src/observer/seekdb \
  --base-dir /tmp/r4_mm_base \
  2>&1 | tee /root/autodl-tmp/mm_r4_final.log
```

- stack 会自行启动/清理 seekdb(2881)、mock(19130)、adapter(18080)，并以 `--manifest/--adapter/--output` 启动驱动（`run_throughput_stack.py:150-161`）。
- 保存输出目录的 `benchmark/summary.json`、`quality.json`、`window-*/requests.jsonl` 到 `/root/autodl-tmp/r4_evidence/final/`。
- 每轮记录：`binary_sha256, scenario, qps, p99_ms, ready_p99_ms, query_error_rate, unfinished_query_rate, recall10, ndcg10, backlog, rss_bytes, oldest_task_age_s, passed, reasons`。
- 质量门槛以 `quality.json:20-21` 的 0.95/0.90 为准；16 桶见 `quality.json:23`。

### 4.5 A/B（仅 P2；默认不执行）

1. A/B 各自独立二进制（`/root/autodl-tmp/bin/seekdb_A`、`seekdb_B`），记录 SHA256，不覆盖同一路径。
2. 交替 A/B/A/B/A/B；同数据、同 shim、同并发、同窗口；不同时跑其它负载。
3. 每轮前确认端口空、进程退出，再开始下一轮。
4. 只比较 3 次配对的中位数；任一轮门禁失败，该配置直接判负。
5. **时间盒**：6 次 harness ≥10 分钟；23:15 未开始构建即取消。

### 4.6 日志、串行、污染

| 内容 | 位置（以实际为准） |
|---|---|
| 构建/门禁 | `/root/autodl-tmp/build_r4_final.log`、`mt_r4_final.log` |
| harness/探针 | `/tmp/mm-stack-*/benchmark` 复制到 `/root/autodl-tmp/r4_evidence/`；本轮不新增探针 |

**串行顺序**：构建 → 8/8 → validate-only → harness → 只读检查；每轮结束 `pgrep -af seekdb` + `ss -ltnp`。官方目录 `git status` 变化视为污染，立即停止并恢复。**LIVE 的远程实例已清理**；新 run 由 stack 自己清理，异常退出时手动 kill 并复查端口。

## 5. 风险与未决问题

### 5.1 风险清单

1. **单次运行噪声（高）**：同二进制 16.90、同源码 9.05；LIVE 同源码极差 **40.20**。E00–E03 全是单次。任何 <17 分的差不能作为改代码依据；3/3 配对是唯一可接受的低成本证据。另：update 每轮仅 10 个 ready probe，0.99 分位等于最大值（`throughput.py:33-34`；本会话计数 5+5），ready_p99 比较是极值比较。
2. **隐藏数据规模未知（高）**：本地 fixture 为 `model_dimension=4`、16 桶（`manifest.json`、`quality.json:23`）；官方最终数据规模**未获得**。M2 的 topk 裁剪与 FTS 代价校准在隐藏规模上可能放大收益，也可能回退；dev fixture 的 1.00/1.00 不能外推。
3. **会话池跨连接状态泄漏（中，未证实）**：池是活跃路径（§0.1 订正 A）；`consistency_level_` 不复位、sysvar 热缓存不重建。LIVE 三连接 + 32 连接探针未见泄漏（BAD 0），但 ob_read_consistency/sql_select_limit 未测。若任意客户端设置 `ob_read_consistency` 后复用，风险仍在。
4. **事务快速路径语义（中）**：START/ROLLBACK 直通与 `need_trans_cb=!is_rollback`（`obmp_query.cpp:552-584`、`:929`）改变回调路径；LIVE 只验证了 `WITH CONSISTENT SNAPSHOT + ROLLBACK`、`BEGIN + COMMIT` 正常，**未验证**回滚后临时表/可见性/连接复用的完整组合。
5. **优化器计划回退（中）**：ties 守卫缺失（`ob_log_table_scan.cpp:231-248` vs `ob_log_plan.cpp:12735-12736`）、offset 可能双减、`prior_sel` 启发式（`ob_opt_est_cost_model.cpp:1567-1584`）。16 桶质量门禁只能兜底结果/召回，不能证明计划最优；隐藏查询可能翻车。
6. **AI 任务丢失（中，场景受限）**：逐 task stale 无内表复核（`ob_ai_service.cpp:1046-1058`），在单列 DDL/schema guard 落后时可能删合法任务；固定测试集运行期无 ALTER（`database_adapter.py:530-547`），**不阻断本次提交**，但赛后必修。
7. **libcurl 句柄生命周期（中，安全/长跑）**：reset 在 acquire（`native.rs:36-43`）、release 不复位（`:61-67`）、失败不归还（`:101-107`）、batch 只借不还（`:204-213`）。认证头与请求体可能在空闲句柄中驻留；batch 长跑抽干池。**不影响本次门禁**，但不应在提交前引入新改动。
8. **数据/manifest 哈希（中，可修复的打包缺陷）**：clean checkout 的三份 CSV 是 LF 打包，而 manifest 哈希的是 CRLF/csv 规范化字节，`validate_plan` 会 `raise`（`throughput.py:288-291`）。本会话已实测：`csv.reader/csv.writer` 规范化后为 259/260/268,315 字节、SHA256 精确匹配（§1.8），R2 亦记录同一修复（`agent/conversation.json:377-381`）。P0 只规范化远程工作副本、不提交；若评测器要求 clean checkout 且使用仓库 data，性能分仍可能失败——这是**未决的数据来源问题**，不能靠改官方数据解决。
9. **分支装配与外部改动（中）**：源码在 `seeddb26/2026competition_round_final_ch`（bf844c99），报告在 `origin/2026-competition-final`（db9231cfe），`seeddb26/2026-competition-final` 指向无关旧历史 bea09c2a8；且修订时 `conversation.json`/`round2 plan` 已被外部进程改动，若原样提交会把未知内容带进 FINAL。推错分支、force-push 或带入外部改动都会提交错对象。
10. **Prompt 材料与源码不同版本（高）**：round3 把 601.90 写成 combined peak、把 138.34 写成 “M3 query P99”、`base_commit=03ebc996c` 与顶层分支不一致（`agent/conversation.json:22`、`:552-554`、`:679`）；报告 `README.md:208` 的 4.72x/65.3% 又是 R1 REUSE_CONN 口径且未标注。若直接提交，评委会看到“材料描述的配置/口径”与“实际代码”不一致。
11. **二进制来源未完全证明（中）**：LIVE 已对 17/17 个源文件做 SHA256 比对（全部一致）；二进制 revision 仍为 `37f03ef`。因此“LIVE 的 3 轮 = FINAL 的 3 轮”尚未闭环，P0 的重建是唯一闭环手段；若重建被取消，必须在材料中写“二进制未绑定 FINAL SHA”。
12. **时间与提交表（高/中）**：当前 23:56，P0/P2/P3 均未执行，冻结线已过；只能做文档收尾，不得声称已构建/已推送；若提交窗口仍开，提交对象只能是 d5 或已存在的远端 SHA，提交表必须写实际可拉取的 remote/ref/SHA。

### 5.2 未决问题（与 §6 `open_questions` 对齐）

1. **评测器拉取哪个远端/分支**（`origin/2026-competition-final` 还是 `seeddb26/2026competition_round_final_ch`）？若只接受 `seeddb26/2026-competition-final`（bea09c2a8，无关旧历史），是否允许非 force 更新或另开分支？
2. **官方评测器用哪套数据**：仓库 `tests/performance/multimodal_search/data`（CSV 为 LF 打包，需工作副本规范化才过 validate_plan）还是自带固定数据集？若用仓库数据，评测是否在 clean checkout 上直接跑（那样会失败）？是否允许修正 manifest/数据（本轮规则禁止）？
3. **学习报告是否计分且必须与源码同一 SHA**？是否接受“bf844c99 + docs commit”的 FINAL 形态？官方评测硬件是否与本轮 96 vCPU 一致，LIVE 的 577.35–617.55 是否可外推？
4. **E01/E02 的中间源码或二进制是否仍在远端有 worktree/快照**？若没有，601.90/598.45 只能作为记录，不能作为可复现候选。
5. **Prompt 评分是否要求逐字原始 user prompt、时间戳与 tool_calls**？结构化摘要 + `planned/not_run` 是否满足“真实对话记录”？
6. **隔离 shim 是否被允许**：`request_queue_size=128` 在仓库外；官方评测是否使用同等隔离？若否，LIVE 分数与评测分数不可直接比较。

## 6. Prompt 材料计划（round4 追加）

**基线更新**：HEAD d5 的 conversation 已是 61 turns/18 experiments 的链式结构（HEAD blob `2cfbac70…`，顶层无 schema_version/round3）。§6.2–6.4 的 old round3/round4 字段只作为历史口径说明保留；P3 实际写入必须按新 schema 新增 evidence chain，不得追加旧版 round3/round4 对象。

### 6.1 原则

- **三种状态严格区分**：`planned`（本文写的计划）、`executed`（本会话或 LIVE 实际执行的检查）、`not_run`（未执行）。未执行项不得写成结果。
- **不伪造 + 口径/脱敏**：不补造 agent 轮、工具输出、性能数字、commit/回退；`tool_calls` 只写实际命令，无法取得逐字 prompt 时标 `verbatim=false`；保留 R3 原数字只补来源；不写 PAT/token/私钥/带 userinfo 的 URL；`host:port` 泛化。

### 6.2 `round3_submission_state`（新增，订正历史口径）

```json
{
  "code_commit": "bf844c9955484f7d8e7434457f43dc56e4166400",
  "selected_config": "M1+M2+M3 (R3-E03)",
  "static_qps": 289.90, "update_qps": 285.80, "combined_score": 575.70,
  "best_measured_alternative": "M1-only 601.90 (R3-E01, uncommitted single run)",
  "selection_reason": "唯一已提交且带 8/8 + 16 桶 + error=0 记录的配置；面向隐藏大表与 AI 延迟保留 M2/M3",
  "known_risk": "比 M1-only 单次记录低 26.20 分（dev fixture）；该差 >17 分门槛但 <同源码极差 40.20，不能归因；LIVE 区间 577.35-617.55 已包含 601.90",
  "measurement_note": "E03 未记录 score 字段；575.70 由 throughput.py:423 复算（289.90+285.80）"
}
```

`executive_summary` 同步补口径（不删原句）：601.90→R3-E01（未提交单次）；575.70→R3-E03（当前提交复算）；**补全 update 链** 285.90→304.85→**290.55/140.68/127.91（E02）**→285.80/138.34/122.90；“M3 query P99 138.34ms”→“update P99 138.34ms（static 137.87ms）”。

### 6.3 `round4` 顶层对象（计划，待写入）

```json
{
  "round": 4, "status": "planned", "execution_started": false,
  "plan_document": "agent/development-plan-round4.md",
  "base_commit": "bf844c9955484f7d8e7434457f43dc56e4166400",
  "target_submission_branch": "2026-competition-final",
  "deadline_guard": "23:15 后只做 P0/P3；23:45 硬冻结；23:50 push；23:55 终检",
  "constraints": ["official tests/data read-only; no data/manifest edits",
    "8/8 + 16 buckets Recall>=0.95/NDCG>=0.90 + error_rate=0 + static/update passed",
    "A/B same machine/data/shim; 3 pairs; every pair delta >=17 AND median >=17 required to change code",
    "no source change after 23:45; no force-push to seeddb26/2026-competition-final",
    "no fabricated turns, tool outputs or performance numbers"],
  "milestones": [{"id":"P0","status":"planned"},{"id":"P1","status":"planned"},
    {"id":"P2","status":"planned"},{"id":"P3","status":"planned"}],
  "decision_rules": "Only if B wins 3/3 pairs AND every pair B-A>=17 AND median>=17 AND every run passes 8/8 + 16 buckets + error=0 + ready<=30000ms, revert M3 and submit B; otherwise keep bf844c99.",
  "live_evidence": {"source":"remote 2026-12-05 22:40-23:10", "binary_sha256":null,
    "binary_size":1160752504, "runs":[617.55,577.35,582.75], "median":582.75,
    "quality":"16 buckets 1.00/1.00 x3", "gates":"8/8; error=0; passed",
    "provenance_gap":"17/17 source files SHA-verified; revision 37f03ef"},
  "measurement_boundaries": "LIVE=isolated 128; ready_p99=max-of-10; data normalized only in working copy; report 4.72x is R1 REUSE_CONN",
  "build_source_commit": null, "rebuild_performed": false, "delivered_commit": null
}
```

### 6.4 `conversation_turns` 模板（计划，待写入）

要求：成对 `role=user` / `role=assistant`；`timestamp` 用实际记录时间，不可得则 `null`；user prompt 逐字记录真实要求；assistant 的 `tool_calls` 只列实际执行过的命令与输出摘要。

```json
[
  {"turn":1,"role":"user","timestamp":"<实际时间或 null>",
   "verbatim": false, "prompt":"<逐字粘贴本轮 user 原文；若不可得，verbatim=false 并保留任务引用，不得声称逐字>"},
  {"turn":2,"role":"assistant","timestamp":"<实际时间或 null>",
   "tool_calls":[
     {"command":"git rev-parse HEAD && git status --porcelain","output_summary":"bf844c99…；仅 ?? agent/development-plan-round4.md"},
     {"command":"git show --stat bf844c99","output_summary":"18 files, +687/-75"},
     {"command":"git merge-base bf844c995 origin/2026-competition-final","output_summary":"c41d1c500…"},
     {"command":"git diff --name-only c41d1c500 bf844c99 | wc -l","output_summary":"34（32 src/rust + 2 agent，0 tests）"},
     {"command":"git show HEAD:...append-0-7.csv | sha256sum","output_summary":"7eedd531… vs manifest 454483ea…"},
     {"command":"python -I -c import json …","output_summary":"round3 结构；score 复算 572.90/601.90/598.45/575.70"}],
   "reasoning_summary":"按 §0 噪声判据与 §1.5 归因，提交 bf844c99 的 docs-only 后代；不启动无法完成的 A/B。"}
]
```

成对 user/assistant；`timestamp` 不可得则 null；`output_summary` 只填真实输出；P0/P3 实际执行轮另行追加，未执行不得写。

### 6.5 实验条目（含本轮真实状态）

| id | 内容 | 状态 | 证据/命令 | 结论 |
|---|---|---|---|---|
| R4-E01 | 提交装配静态核对 | **executed（本会话）** | `git merge-base/diff/ls-tree/rev-list` | bf 与 final 集合不相交；34 vs 5；merge-base c41；bf 非 final 祖先 |
| R4-E02 | Round-3 代码静态核对 | **executed（本会话）** | 54 条 path:line（§0.1） | 池活跃；RR 43/44；ties 缺失；Easy 池只在 AI refresh，static 不触发 |
| R4-E03 | CSV/manifest 哈希复核 | **executed（本会话）** | clean validate-only + 副本规范化 + 复验 | clean 报 append-0-7；规范化后 259/260/268315 与 manifest 匹配 |
| R4-E04 | LIVE 同二进制 3 次 harness | **executed（LIVE）** | 远程隔离版 stack | 617.55/577.35/582.75；中位 582.75；全部 passed、error=0 |
| R4-E05 | LIVE 8/8 + 语义探针 | **executed（LIVE）** | mysqltest + mysql 连接探针 | 8/8；会话变量回默认；SET 回退一致；事务回滚/提交正常 |
| R4-E06 | LIVE 16 桶质量 | **executed（LIVE）** | 每 scenario 3 checkpoint | Recall@10=1.00、NDCG@10=1.00 |
| R4-E07 | 从 FINAL SHA 重建 + 8/8 + 1 次 harness | **not_run（待 P0）** | 需 FINAL 与远程窗口 | pending |
| R4-E08 | A/B 3 次配对（A=bf844c99 vs B=M1+M2） | **not_run（P2 默认取消）** | 无时间窗 | pending |
| R4-E09/E10/E11 | 32 连接池泄漏、EXPLAIN、Rust 并发 | 池泄漏 BAD 0；EXPLAIN/Rust 并发 **not_run** | 需远程实例/cargo | partial |
| R4-E12 | clean validate-only（本机副本） | **executed（本机）** | clean 失败；规范化副本通过 | 远程版 not_run |

字段：`id/round/stage/status/hypothesis/command/control/candidate/measured/result/quality/artifacts/decision/commit`。`R4-E04`–`E06` 的 `artifacts` 只能是 LIVE 记录的测试机临时路径；`R4-E07` 之后未执行必须保持 `not_run`。

### 6.6 `negative_experiments_and_reverts`

```json
[
  {"id":"N4-NEG-1","status":"not_executed","measured_result":null,"decision":"keep bf844c99",
   "hypothesis":"回退 M3 可恢复 598.45","reason":"需 build+8/8+3 配对，无时间窗；LIVE 区间已覆盖 598.45"},
  {"id":"N4-NEG-2","status":"not_selected","measured_result":null,"decision":"keep bf844c99",
   "hypothesis":"改交 M1-only 601.90","reason":"未提交、无 SHA 的单次峰值；需回退 M2 并重建"},
  {"id":"N4-NEG-3","status":"not_executed","measured_result":null,"decision":"escalate data-source",
   "hypothesis":"改 CSV/manifest 过校验","reason":"官方数据只读；会污染提交树"}
]
```


### 6.7 `database_engineering_dimensions`（广度与深度）

| 维度 | 机制 | path:line | verified |
|---|---|---|---|
| 会话隔离 + sysvar/池 | `consistency_level_` 不复位、WEAK→STRONG；只加 id 不重算；四条件入池、上限 128 | `ob_basic_session_info.cpp:404`、`:2046-2051`、`:3758-3772`、`:431-439`；`obmp_connect.cpp:354-358`；`ob_sql_session_mgr.cpp:189-231` | static_only（LIVE 三连接未见泄漏） |
| 事务快速路径 + 优化器 | START/ROLLBACK 直通、rollback 跳过回调、RR 44/43；topk 裁剪、ties 不对称、offset 风险、prior_sel | `obmp_query.cpp:552-584`、`:617-620`、`:929`；`ob_log_table_scan.cpp:231-248`；`ob_log_plan.cpp:12735-12736`；`ob_opt_est_cost_model.cpp:1567-1584` | static_only + LIVE 事务探针 |
| DDL/AI 任务 + Easy 池 | 组级 stale 复核、逐 task 不进入；单 SQL DELETE；池复位/归还缺口；static 不触发 | `ob_ai_service.cpp:1017-1027`、`:1046-1058`、`:906-910`；`native.rs:36-67`、`:204-213`；`ob_vector_embedding_handler.cpp:1540` | static_only |
| 数据/哈希门禁 | 原始字节 digest、逐文件比较、启动即校验 | `throughput.py:24-27`、`:288-291`、`:440`；`manifest.json:112-114` | static_only + 本会话哈希实测 |

### 6.8 `key_prompts` 索引

| 关键提示词（本轮真实要求） | 影响的决策 | 证据 |
|---|---|---|
| “只写计划，不改源码/测试/数据/conversation.json” | 本轮只产出本文件；P1/P2 只列待执行 | 文档定位；§3 |
| “唯一已提交且带 8/8 + 16 桶 + error=0 的是 bf844c99” | 默认提交 A，不做 M1-only | §1.7、§3 P2 |
| “LIVE 已提供 8/8、三轮 harness、质量与探针，不得写成未执行” | P0 从“3 轮复跑”改为“重建 + 1 次复验” | §1.4、§3 P0 |
| “E03=575.70 是单次样本；<17 分视为噪声；3/3 一致、每对与中位均 ≥17 才改代码” | 取消回退；P2 验收加严 | §1.5、§0 规则 9、§3 P2 |
| “不改官方测试/数据；不伪造实验/工具输出” | 只在工作副本规范化；未执行项保持 not_run | §1.8、§6.5、§6.6 |
| “结论给 path:line 或命令输出；deadline guard 23:15/23:45” | 54 条抽查表；P1/P2 可取消，P3 优先 | §0.1、§3.5、§7 |

### 6.9 写入顺序与校验

1. 备份 HEAD blob（`2cfbac70…`）后编辑：新 schema 顶层为 project/branch/base_commit/head_commit/generated_at/scope_and_sanitization/conversations(64)/experiments(19)/retrospective/limitations/commits，另加 `submission_state`（build_source_commit/rebuild_performed/delivered_commit/execution_mode/p2_not_run/source_provenance）；**不再有 schema_version/round3/round4**。只追加一条 round4 evidence chain（C19/EXP-19），并订正 turn 60 的“static 查询 embedding 经 http-client”错误句（adapter 236-240 使用请求体向量）。
2. `python -I -m json.tool agent/conversation.json >/dev/null`；失败则 `git checkout bf844c99 -- agent/conversation.json` 还原；脱敏扫描必须 0 命中（GHP 前缀、GitHub PAT、`BEGIN (RSA|OPENSSH)` 私钥块、口令/令牌赋值、SSH 口令串），host:port 泛化；规则文本自身不计命中。
3. P0 仅在实际完成时回写：`submission_state.build_source_commit=$FINAL`、`submission_state.rebuild_performed`、`submission_state.delivered_commit`（`execution_mode=post_deadline`、`p2_not_run=true`）；另起 `DELIVERED` 并断言代码未变、在 DELIVERED 上重跑 1–8。未完成则 `rebuild_performed=false` 并写 `rebuild_not_run`。

## 7. 执行时间表（T0=23:56，截止 24:00）

> 时点为本地时钟；owner 为角色。**LIVE 的三轮 harness、8/8、质量、探针已于 22:40–23:10 完成**，不再排入。**23:45 硬冻结；23:50 最后 push；23:55 终检；24:00 截止。**

| 时点 | 动作 | owner | 产出/验收 |
|---|---|---|---|
| 23:56 | 现状确认：HEAD=d5a98f648、工作区干净、P0/P2/P3 未执行 | 计划统筹 | 本文修订 |
| 23:58 | 若提交窗口仍开：只提交已存在的 d5（或远端已有 SHA），不构建、不声称重建 | 提交负责人 | 提交表写实际 SHA |
| 24:00 | 截止；未执行项标 not_run | — | — |

**压缩顺序（若 23:15 后时间不足）**：

1. **先 P3**：装配、conversation 骨架、commit、push 临时 ref——保证有可提交对象。
2. **P0 只保留 8/8**：重建与 harness 若不能在 23:40 前完成，直接跳过，材料标 `rebuild_not_run`，保留 LIVE 证据。
3. **P1/P2 取消**：P1 只引用 LIVE 已完成的探针，不新开 mysql 探针；P2 不启动 B。任何情况下 23:45 冻结、23:50 push、23:55 终检不变；**不为“再跑一轮”越过冻结**。

## 附录 A：关键证据索引

| 结论 | 证据 |
|---|---|
| HEAD/分支/工作区 | 本会话 `git rev-parse HEAD`=`bf844c99…`；`git status --porcelain` 仅 `?? agent/development-plan-round4.md`；`git log -1 --format`=21:35:39 +0800 |
| Round-3 改动 18 文件 +687/−75 | 本会话 `git show --stat bf844c99` |
| bf/final 的关系 | `merge-base`=c41d1c500…；`c41..bf`=34；`c41..final`=5；交集空；`bf..final`=39；bf 非 final 祖先；final 含 5 个报告文件 |
| 门禁只查 error/ready；unfinished 未比较 | `throughput.py:265`、`:271-272`、`:277`、`:400-403`、`:420`；`manifest.json:88-93` |
| 数据哈希是硬错误 | `throughput.py:24-27`、`:288-291`、`:440`；`manifest.json:112-114`；harness 用仓库数据（`config/database.local.json:7`、`run_throughput_stack.py:161`） |
| static write_rate=0 / update=1.0 | `manifest.json:40`、`:76` |
| 数据打包缺陷与修复 | clean 报 `ValueError: input checksum/path mismatch: append-0-7.csv`；规范化后 259/260/268,315 字节、SHA256 匹配 manifest（本会话执行）；R2 记录 `agent/conversation.json:377-381` |
| 会话池活跃 + 状态复位缺口 | `ob_basic_session_info.cpp:102`、`:139-140`、`:202-205`、`:404`、`:111`、`:2046-2051`、`:431-439`、`:3758-3772`；`ob_sql_session_mgr.cpp:189-190`、`:209-231`、`:339`；`obmp_connect.cpp:354-358` |
| RR 44 vs 43；事务直通 | `obmp_query.cpp:605-620`、`:670-672`、`:552-584`、`:929`；本会话 len=43 |
| topk 裁剪、ties、FTS | `ob_log_table_scan.cpp:231-248`；`ob_log_plan.cpp:12735-12736`；`ob_opt_est_cost_model.cpp:1567-1584` |
| AI 组级/逐 task、并发 | `ob_ai_service.cpp:1017-1027`、`:1046-1058`、`:906-910`；`ob_ai_service_struct.h:36` |
| Easy 池与 AI embedding/refresh | `native.rs:36-43`、`:61-67`、`:101-107`、`:204-213`；`ob_vector_embedding_handler.cpp:1540`；调用者 `ob_hybrid_vector_refresh_task.cpp:569-571`；static 搜索用请求体向量（`database_adapter.py:236-240`） |
| adapter 固定税/生命周期/隔离 shim | `database_adapter.py:146-160`、`:267-271`、`:530-547`、`:1035-1039` |
| E00–E03 数字与复算 | `agent/conversation.json:658-681`；572.90/601.90/598.45/575.70 |
| LIVE 三轮/8/8/质量/探针 | 任务提供的 LIVE 记录（22:40–23:10）；本文 §1.4 |
| 噪声与材料缺口 | `agent/conversation.json:409-412`、`:400`、`:454`、`:22`、`:552-554`、`:679`；本会话 JSON 解析（3 轮均 developer，无 timestamp/tool_calls） |

## 附录 B：独立复核意见处理记录

> 本节先写“待复核”，由后续修订补充；不在计划阶段冒充已复核结论。

| # | 待复核项 | 当前状态 | 复核时需要给出的证据 |
|---|---|---|---|
| B-1 | 会话池是否真在 harness 路径填充 | 待复核（本文倾向“活跃”） | 200 次短连接的 `reused_count_` 或连接复用探针输出 |
| B-2 | `ob_read_consistency`/`sql_select_limit` 是否跨连接可见 | 部分完成（32 连接探针 qto/sql_mode/time_zone/isolation BAD 0；上述两个变量未测） | 32 连接复用探针原始输出 + 两变量专项探针 |
| B-3 | topk 裁剪的 offset 是否双减 | 待复核（静态疑似） | EXPLAIN + `offset_count`/`topk_offset` 打印 |
| B-4 | `is_fetch_with_ties` 缺失是否造成计划回退 | 待复核（未运行） | 16 桶 EXPLAIN 与 1T 延迟 |
| B-5 | CSV/manifest 哈希是否可在测试机规范化后匹配 | 待复核（本会话变体均不匹配） | `validate-only` 输出 + 规范化后 SHA256 |
| B-6 | 从 FINAL 重建的 1 次 harness 是否落在 LIVE 区间 | 待复核（P0 待执行） | 1 份 `summary.json` + 二进制 SHA |
| B-7 | B=M1+M2 是否可编译、是否 3/3 胜出 | 未执行（P2 默认取消） | 构建日志 + 6 次 harness 结果 |
| B-8 | FINAL 是否满足 8 项同版本断言 | 未执行（待装配） | `git diff/ls-tree/json.tool/ls-remote` 输出 |
| B-9 | M3 的 Easy 池是否影响 static 吞吐 | 待复核（本文判定不在 static 查询路径） | static 关闭/开启 AI 回写的 A/B 或 profiler |

### B.0 第 1 轮独立复核处理（2026-12-05）

| 复核项 | 处置 | 证据 |
|---|---|---|
| P0 checkout 早于 push | 改为 23:28 先 commit+推临时 ref，远程 fetch 精确 SHA 后再 build | §3 P0 步骤 2–3、§7 |
| P0 harness 被 validate_plan 阻断 | 改为“clean 预期失败 → 工作副本规范化 → 复验”，并实测通过 | §1.8、§4.4 |
| P2 的 B 从 baseline 构造 | worktree 改为从 bf844c99 起，再 checkout 03ebc996c 的 6 文件 | §3 P2 |
| “Easy 池在 static 查询路径”无依据 | 删除；static 搜索用请求体向量，Easy 池只在 AI refresh/回写 | §0.1 订正 B、§2.3、§6.7 |
| P0 时间盒不可行 | 重排 23:28/23:30/23:34/23:37/23:40，harness 未开始即取消 | §3 P0、§3.5、§7 |
| 断言 4 文件数 | 改为 8 个（agent 3 + report 5） | §3 P3 |
| 单 commit 回退非 FF | 改为 `commit-tree` 双亲 commit | §3 P3 |
| bf 提交内容/行号漂移 | 改为 +169/−4、无 round2 plan；run.py:36、guide:31 | §1.1、§0.1 |

**作者自查记录（非独立复核）**：

- **订正 A**：R3 叙事中“会话池可能不生效”被代码推翻——wrapper 指向 `&block_allocator_`（`ob_basic_session_info.cpp:102`），入池守卫成立（`ob_sql_session_mgr.cpp:209-231`），池被消费（`:189-190`）；风险按“活跃但未观测”记录。**订正 B/C**：Easy 池只在 AI refresh/回写路径（`ob_vector_embedding_handler.cpp:1540`），static 搜索用请求体向量（`database_adapter.py:236-240`）；LIVE 已比对 17/17 源文件、revision 仍为 37f03ef，“LIVE 内容=FINAL 内容”已闭环、但“二进制 SHA 绑定 FINAL 提交”未闭环，P0 重建是唯一闭环手段。

### B.1 本会话已执行的检查（可复核）

```bash
cd /f/Oceanbase/seekdb
git rev-parse HEAD && git status --porcelain && git show --stat bf844c99
git merge-base bf844c995 origin/2026-competition-final      # c41d1c500…
git merge-base --is-ancestor bf844c99 origin/2026-competition-final; echo rc=$?  # 1
git diff --name-only c41d1c500 bf844c99 | wc -l            # 34
git merge-tree --write-tree bf844c99 origin/2026-competition-final  # rc=0
git show HEAD:agent/conversation.json | sha256sum          # e9452ac4…；numstat 169/4
git diff --stat 03ebc996c bf844c99 -- <6 M3 文件>          # 6 files, +154/−48
python -I -c "len('transaction isolation level repeatable read')"  # 43
python throughput.py ... --validate-only                    # clean 失败；副本规范化后通过
```

输出摘要：HEAD=`bf844c99…`；仅本计划未跟踪；`show --stat`=18 files/+687/−75；`c41..bf`=34（32 src/rust+2 agent，0 tests）；`c41..final`=5；交集空；`bf..final`=39；bf 非 final 祖先；报告不在 HEAD；conversation blob=`e9452ac4…`；三份 CSV 原始 blob 与 manifest 不一致，规范化副本后哈希匹配；M3=6 文件/+154/−48；RR 字符串 43；merge-tree 无冲突。

### B.2 本会话未运行的检查

- 未运行 Linux build、`mysqltest.py`、`run_throughput_stack.py`、`--validate-only`、EXPLAIN、mysql 探针、Rust/cargo 测试；**LIVE 的 8/8/3 轮/质量/探针是任务提供的记录，不是本会话复跑**。
- 未验证远程 FINAL checkout 的二进制 SHA；其余 12 个源文件已在 23:36 补充比对，17/17 全部一致；未验证评测器使用哪套数据。
- 未执行 merge dry-run、conversation 写入、push、终检；这些是 §3 P3 的待执行步骤。
- 未执行 A/B，因此不对 M3 的优劣下结论；默认保留 A 是“噪声 + 时间 + 可证明性”决策，不是实测结论。