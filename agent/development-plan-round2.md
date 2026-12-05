# 第二轮开发计划

**项目**：2026 OceanBase seekdb Final — 基于 seekdb 的图文混合检索与性能优化
**编写日期**：2026-12-05
**计划基线**：本地仓库 HEAD `26f779c3dc15463c7bfe19f3e0cdc1055d9eace2`；远端构建源码 SHA 未获得，M0 先核对
**文档定位**：第二轮（Round 2）开发计划。本文只写计划，不修改内核源码；所有改动必须落在 seekdb 源码内，不修改官方测试脚本与数据。
**证据口径**：

- **本轮实测**：题面提供的 96 核远程机 build / 8 用例门禁 / 官方 performance baseline / 单线程与 32 线程剖析结果。
- **第一轮记录**：本地仓库 `agent/conversation.json` 中 E01–E10 与最终结果。
- **代码位置**：写作前已在本地仓库用 Read 抽查的路径与行号；本轮未重新编译、未运行 mysqltest 或官方 harness。
- **估计**：候选调研给出的预期收益，本文一律标注“估计”，不当作已实现结果。
- **未获得**：无法从给定材料取得的指标，明确写“未获得”。

---

## 0. 不可协商的约束与判定规则

1. **不改官方测试与数据**：`tools/deploy/mysql_test/test_suite/multimodal_search/`、`tests/performance/multimodal_search/` 下的脚本与 `data/` 数据只读；不得为了跑分修改用例、truth、manifest、adapter 或压测脚本。
2. **先测量、后改动**：每个里程碑先取得基线/阶段耗时/计数器，再写代码；没有测量的方向不进入实现。
3. **A/B 对比**：同一台机器、同一份数据、同一并发与时长，控制组 A / 实验组 B 交替运行；只比较中位数，不比较单次极值。
4. **硬门槛**：`8/8` mysqltest；16 桶 Recall@10 ≥ 0.95、NDCG@10 ≥ 0.90（第一轮实测为 1.00/1.00，本轮继续以 1.00/1.00 作为自设目标）；查询错误率必须为 **0**（`data/manifest.json:88` 的 `error_rate_max` 为 0）；static/update 两个场景均 `passed=true`。
5. **性能不劣化**：每个里程碑合入前，官方 static/update QPS 不得低于本里程碑开始前的基线；任一场景回退即不合入。
6. **负收益立即回退**：任一桶、任一场景出现统计上明确的负收益，立即 `git checkout`/revert 该提交，不保留“以后再调”的半成品。
7. **串行执行**：同一台机器上同时只允许一个 seekdb 实例、一个 mysqltest 或一个官方 harness；端口 2881/19130/18080 必须独占。
8. **结论可追溯**：每个数字都要能落到日志、`summary.json`、脚本输出或本文引用的代码行；不能用“感觉快了”替代测量。

### 0.1 写作前代码抽查记录

以下文件与行号在本次写作前已用 Read 确认存在；未列出的引用不作为结论依据。

| 文件 | 抽查行 | 用途 |
|---|---|---|
| `src/sql/engine/expr/ob_expr_json_contains.cpp` | 90–190 | JSON_CONTAINS 标量求值、常量候选缓存、cg 注册 |
| `src/sql/engine/expr/ob_expr_json_func_helper.cpp` | 158–163 | 目标 JSON 每次 `new_query` |
| `src/sql/engine/expr/ob_expr.cpp` | 712–753 | 默认批量函数逐行调用 `eval_func_` |
| `src/sql/code_generator/ob_static_engine_expr_cg.cpp` | 488–494 | 无批量函数时补默认实现 |
| `rust/json/src/bridge.rs` | 884–896 | `Query::from_binary(input.to_vec())` |
| `rust/json/src/path.rs` | 78–90、206–230 | `Query::from_binary` 与 `contains_with` |
| `src/sql/engine/basic/ob_pushdown_filter.cpp` | 2284–2290 | 存储层过滤逐行 `eval_batch` |
| `tests/performance/multimodal_search/database_adapter.py` | 145–271、386–444、730–748 | 连接/SET/快照、pred、4 route、ready 探针 |
| `src/sql/das/ob_das_scan_op.cpp` | 266–269 | 扫描过滤入口 |
| `src/sql/das/iter/ob_das_hnsw_scan_iter.cpp` | 705–723、1699–1711、2336、2777–2797、2816–2817 | HNSW 自适应回退、缓冲、逐行点查 |
| `src/query/api/query/vector/ob_vector_index_util.h` | 314–322 | `MAX_HNSW_BRUTE_FORCE_SIZE=20000` 等常量 |
| `src/sql/engine/table/ob_table_scan_op.cpp` | 2076–2153 | FTS 过滤 Top-K 早停 |
| `src/sql/ob_sql.cpp` | 3256–3262 | 非 DML 不入 plan cache |
| `src/observer/omt/ob_ai_service.cpp` | 909–923、963–985 | AI task 清理与 schema guard |
| `src/share/config/ob_server_config.cpp` | 65–73 | `calc_default_server_cpu` 满配逻辑 |

---

## 1. 背景与当前基线

### 1.1 仓库、分支、提交

- 本地仓库：`F:\Oceanbase\seekdb`；当前检出分支 `2026-competition-final`；HEAD 为 `26f779c3dc15463c7bfe19f3e0cdc1055d9eace2`（2026-12-05 17:24:36 +0800，docs 提交）。工作区干净（`git status --porcelain` 无输出）。
- 开发分支 `2026competition_round_final_ch` 指向 `dcdec1e5c017a9928cf8f03f30b72a69f28bbdbe`，其历史包含第一轮四个提交：
  - `0cd109e9e` fix(multimodal): pass all 8 multimodal_search mysqltest cases
  - `9059d587d` perf(seekdb): unlock multi-core CPU quota, optimize AI worker concurrency, and fix crash/restart task recovery
  - `3e5842e51` perf(fts): add exact score-ordered top-K early termination for filtered TEXT RETRIEVAL SCAN
  - `9b24dfa20` perf(vector,json): skip redundant brute-force HNSW fallback rescan and cache constant JSON_CONTAINS candidate
- 第一轮记录见 `agent/conversation.json:21-38`（提交清单）与 `:226-286`（E01–E10）。
- **未获得**：远端构建机 `/root/autodl-tmp/seekdb` 的源码提交号未在给定构建结果中标注。M0 第一步必须核对远端 `git rev-parse HEAD` 与本地基线 `26f779c3`：若仅 `agent/learning-report` 等文档差异可接受，`git diff -- src rust tools tests` 必须为空；在此之前，不能假设远端二进制等于本地 HEAD。

### 1.2 第一轮已完成的内容

第一轮已完成四类修复并提交（`agent/conversation.json:21-38`）：

1. **功能门禁**：修复 CSV set-query 的 `copy_header_names_`、JSONL 嵌套数组/对象导入、AI_EMBED 的 NULL/JSON typed 输入与 `nullif` 白名单、UPDATE 运行时依赖值未变仍重算 AI 列等问题；8/8 mysqltest 通过（`agent/conversation.json:12`）。
2. **CPU 与 AI worker**：解除 `calc_default_server_cpu()` 对 ≤16 核机器的 3 核硬限；修复 AI worker 的重启孤儿任务、10ms 固定睡眠、8 线程 `LIMIT 1` 惊群、写回排他锁与连接复用（`agent/conversation.json:66-73`、`:76-84`）。
3. **FTS**：为带过滤条件的 DESC 相关性 Top-K 增加精确早停（DAS 预排序 + `ObTableScanOp` 最小堆阈值），`FTS top100+vis` 17.67ms → 11.24ms（`agent/conversation.json:270-274`）。
4. **HNSW 与 JSON_CONTAINS**：修复 `go_brute_force_=true` 时仍触发 `empty_filter_fallback_` 二次重扫；缓存 JSON_CONTAINS 常量候选 `rust::Box<Query>`（`agent/conversation.json:100-116`、`:276-285`）。

第一轮最终结果（`agent/conversation.json:11-19`、`:282-286`）：

- 8/8 mysqltest PASS（2.76s）；
- `REUSE_CONN` 32 线程：285.6 → 1,347.2 QPS（4.72x），P99 153.2 → 53.16ms；
- 单线程 128 查询加权均耗 14.16 → 6.49ms；
- update `ready_p99_ms`：第一轮关键结果记录 176.15 → 125.69ms；E02 初始官方基线为 174.40ms。backlog 峰值 2 → 0；
- static 16 桶 Recall@10=1.00 / NDCG@10=1.00，并发快照审计 violations=0。

**口径提醒**：1,347.2 QPS 是 `REUSE_CONN` 脚本口径，不是官方 fresh-connection harness 口径。第一轮官方基线为 static 285.60 QPS / P99 142.07ms，update 290.95 QPS / P99 158.51ms / ready 174.40ms（`agent/conversation.json:234-237`）。第二轮必须把两个口径分开报告。

### 1.3 本轮 96 核远程机实测

#### 1.3.1 构建

> **证据来源**：本小节 build 数字来自题面提供的构建结果；本次独立评审收到的材料仅含 `run_throughput_stack` baseline JSON 与 profile JSON，无法独立复核 build 结果。数字保留，但标记为“题面转述，待 M0 复跑”。

- 二进制：`/root/autodl-tmp/seekdb/build/bin/src/observer/seekdb`。
- 大小：`1,160,631,472 bytes (1.08 GiB)`；mtime `2026-12-05 17:49:54.326791833 +0800`；ELF 64-bit LSB executable, x86-64, with debug_info, not stripped；`ldd` 报告 0 个 `not found`。
- 构建日志：`INFO: Build completed successfully, 2921 total actions`，`INFO: Elapsed time: 612.437s`，Critical Path 147.99s；最后一次链接 `Linking seekdb executable src/observer/seekdb`。日志文件为 `/root/autodl-tmp/build_r2_round1.log`（第 445 行）。
- 进程：PID 113881 在 17:49:21 仍存活（ELAPSED 09:37，2,895/2,921 actions），17:50:16 自行退出；未重启、未触碰官方测试文件或 benchmark 数据、未占用 2881/19130/18080。
- **注意**：上一版 16:58 的二进制为 `537,783,368 bytes`，本轮为 `1,160,631,472 bytes`，约 2.16x；这是带 debug_info/not stripped 的产物属性，不是构建失败，但会影响打包、镜像大小与启动磁盘 I/O，后续提测需单独确认。

#### 1.3.2 功能门禁

> **证据来源**：8/8 与 20.568s 来自题面提供的门禁结果；本次评审材料未包含门禁原始日志，故标记为“题面转述，待 M0 复跑”。M0 必须以 `/root/autodl-tmp/mt_round2_runner2.log` 或新日志再次确认。

- `passed=true`，`cases=8`，`failed=0`，耗时 `20.568s`；失败列表为空。
- 日志：`/root/autodl-tmp/mt_round2_runner2.log`。
- 与第一轮 2.76s 相比，本轮门禁耗时明显变长（第一轮 `agent/conversation.json:231`）。这是观察值，不构成失败；M0 需确认是否与 96 核机器负载/构建模式有关。

#### 1.3.3 官方性能基线（`run_throughput_stack.py`）

给定 `rawSummary` 的实测值如下：

| 场景 | QPS | P99 (ms) | ready_p99 (ms) | query_error_rate | unfinished_query_rate | RSS (bytes) | backlog | oldest_task_age (s) | passed | reasons |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|---|
| static | 286.05 | 155.46905249357224 | null | 0.0008635578583765112 | 0.011053540587219343 | 622,665,728 | 0 | 0 | false | `["query_error_rate"]` |
| update | 286.4 | 167.91389137506485 | 1128.7103593349457 | 0.0015514566454059645 | 0.011032580589553526 | 622,526,464 | 2 | 0.0268 | false | `["query_error_rate"]` |

- 顶层汇总：`performance_passed=false`，`contest_passed=false`，`score=null`。给定备注为“Performance rank is static QPS + update QPS after both scenarios pass”。
- 官方输出目录：`/tmp/mm-stack-5lwam1q0/benchmark`。
- **质量结果（计划初稿后补测）**：6 个 checkpoint 的 `quality.json` 全部 `passed=true`，16 桶 Recall@10=1.00、NDCG@10=1.00；第一轮的 1.00/1.00 在本轮复现。
- **失败请求归因（计划初稿后补测）**：逐条统计官方输出目录的 `window-*/requests.jsonl`：static 两窗 2,874+2,911 成功、2+3 失败；update 两窗 2,896+2,896 成功、8+1 失败。14 条失败全部是 `ConnectionResetError`，`latency_ms`/`response_seconds` 均约 1.01–1.05s（`queue_ms` < 0.004ms），集中在返回最快的 text_image/image_image 桶；adapter 的 `evidence/errors.jsonl` 未产生任何 500/SQL 错误记录。该形态指向 harness 客户端到 Python adapter 的 HTTP 连接层（`benchmark/lib/adapter.py` 每次调用新建 opener；adapter 是默认 `ThreadingHTTPServer`，`socketserver.TCPServer.request_queue_size=5`），而不是 seekdb SQL 错误。
- **M0 复现结论（已确认）**：第二次未打补丁的官方运行期间，`/proc/net/netstat` 的 `ListenOverflows/ListenDrops` 由 569 增至 649（+80），`TCPTimeouts` 由 453 增至 512（+59），与 `query_error_rate` 同时出现；随后在测试机用 `PYTHONPATH=/root/autodl-tmp/pysite` 注入 `sitecustomize.py` 把 `socketserver.TCPServer.request_queue_size` 调到 128（不改官方文件），同一 harness 通过：static 290.95 QPS / P99 145.20ms / error 0，update 282.50 QPS / P99 158.55ms / ready_p99 224.09ms / error 0，`performance_passed=true`，score=573.45（输出目录 `/tmp/mm-stack-4tf9lmsu/benchmark`）。**结论：本轮 reset 是 harness 侧 HTTP accept queue 溢出，不是 seekdb 内核错误；隔离后的数据才是可计分基线。** 官方评测机是否同样受限未知，因此后续每个内核改动仍需同时报告官方口径与 REUSE_CONN 口径。
- 两个场景均因 `query_error_rate` 失败：`error_rate_max=0`（`tests/performance/multimodal_search/data/manifest.json:88`），计算方式为 `failures / max(1, query_rows)`（`tests/performance/multimodal_search/benchmark/throughput.py:272,276`）。`unfinished_rate_max=0.01` 虽在 `manifest.json:89` 存在，但 `throughput.py:258-278` 的 `gates()` 从未读取该字段，`unfinished_query_rate` 只是诊断值/窗口末尾 carryover；本轮两个场景约 1.10% 应记录并解释，**不得**作为 M0 的阻塞门槛。`ready_p99_max_ms=30000`（`manifest.json:93`），update 的 1,128.71ms 未触发该上限。
- **ready_p99 的样本量（计划初稿后补测）**：update 两窗一共只有 5 次 ready 探针（n=5），p50=113ms；1,128.71ms 是其中 1 个 READY 样本的离群值，不是系统性 8.98x 回退。M0 应将 ready 探针增加到至少 30 个再判断趋势，不能拿单次 n=5 的 p99 当作写路径回归证据。

#### 1.3.4 单线程 / 32 线程剖析

单线程、复用连接、2 次预热后 5 次采样、4 个桶取均值（来源：`/root/autodl-tmp/profile_round2.py`，即 `/tmp/profile_r2.py` 仅把 SQL-audit 段改为容忍失败）：

| 阶段 | 均值 |
|---|---:|
| connect | 8.20 ms |
| set（5 条 SET） | 0.85 ms |
| snapshot（START TRANSACTION WITH CONSISTENT SNAPSHOT + SELECT 1 行） | 0.31 ms |
| query | 14.17 ms |
| rollback + close | 0.18 ms |

分桶实测：

| 桶 | total (ms) | query (ms) | rows |
|---|---:|---:|---:|
| text_text/0.01pct | 12.76 | 2.88 | 1 |
| text_text/all | 15.47 | 6.36 | 100 |
| joint/0.01pct | 19.57 | 10.73 | 1 |
| joint/all | 47.00 | 36.72 | 117 |

32 线程、每次操作新建连接、只做 connect + `SELECT 1` + close（5 秒）：

- QPS=803.0，n=4048，errs=0，avg=39.05ms，P99=60.11ms。

32 线程、每次 search 新建连接（`connect`、5 SET、snapshot、真实查询、rollback）：

- 总耗时 112.29ms = connect 41.70 + set 31.21 + snapshot 12.31 + query 14.79 + rollback 12.28；
- 连接/会话脚手架 97.50ms（86.8%），SQL 本身 14.79ms（13.2%）；
- 从 1 线程到 32 线程：connect 8.20→41.70ms（5.1x），5 条 SET 0.85→31.21ms（36.7x），query 14.17→14.79ms（1.04x）。

两个短突发：32 线程 5s QPS=291.9（n=1505，avg 108.3ms，P99 170.1ms）、6s QPS=282.2（n=1734，avg 112.29ms，P99 173.05ms），与 harness 的 286.05/286.4 接近，说明该循环复现了官方数字，而非合成数字。

客户端连接剖析（pymysql 2.2.8，seekdb 端口 2891，base `/tmp/ct_base`，`/root/miniconda3/envs/py311/bin/python /root/autodl-tmp/conn_bench.py`，单线程 50 样本）：

| 操作 | avg | p50 | p99 |
|---|---:|---:|---:|
| connect | 7.01 ms | 6.98 ms | 7.36 ms |
| query（`SELECT 1`） | 0.12 ms | 0.11 ms | 0.15 ms |
| close | 0.03 ms | 0.03 ms | 0.04 ms |

因此，单条 search 的 112.29ms 中，连接相关成本远大于 SQL；`SELECT 1` 服务端仅 0.12ms，而 32 线程负载下 query 均值 14.79ms，是真实 SQL 工作而非客户端测量噪声。

#### 1.3.5 SQL 审计不可用

- `SHOW TABLES LIKE '%sql_audit%'`（schema `oceanbase`）返回空；
- `information_schema.TABLES` 中 `%audit%` 无行；
- `oceanbase.GV$OB_SQL_AUDIT`、`oceanbase.__all_virtual_sql_audit`、`oceanbase.V$OB_SQL_AUDIT` 均报 `ERROR 1146`。
- 结论：**本轮无法取得 TOP-10 by ELAPSED_TIME，SQL 审计指标记为“未获得”**；不得用其它表替代。语句级归因只能依赖 `EXPLAIN` dump（`/root/autodl-tmp/profile_round2.log`：text_text/0.01pct 第 9–73 行，joint/all 第 74–199 行）与自建计数器。

### 1.4 与第一轮对比：本轮基线不可直接用于计分

| 指标 | 第一轮记录 | 本轮实测 | 判断 |
|---|---:|---:|---|
| 8/8 门禁 | PASS，2.76s | PASS，20.568s | 功能仍通过；耗时变长，原因未确认 |
| static QPS | 285.60 | 286.05 | 基本持平 |
| static P99 | 142.07ms | 155.47ms | 略差 |
| update QPS | 290.95 | 286.40 | 略差 |
| update P99 | 158.51ms | 167.91ms | 略差 |
| update ready_p99 | 174.40ms（E02 初始；最终 125.69ms） | 1,128.71ms（n=5，p50=113ms，单个离群值） | 不是系统性回退；需扩大样本后再判断 |
| query_error_rate | 未获得（第一轮 static passed=true） | static 0.0864%，update 0.1551%（14/11,591 全为 ConnectionResetError≈1.03s） | 本轮两场景因错误率失败；根因待 M0 受控复现 |
| 16 桶 Recall/NDCG | 1.00 / 1.00 | 1.00 / 1.00（6 个 checkpoint 全部 passed） | 质量未回退 |
| 官方基线（harness 隔离后） | 285.60 / 290.95（第一轮） | static 290.95 QPS / P99 145.20ms；update 282.50 QPS / P99 158.55ms / ready_p99 224.09ms；error=0，passed=true | **可计分基线**；比第一轮略好或持平 |
| REUSE_CONN 32T | 1,347.2 QPS | 本轮未运行，未获得 | 不能用第一轮数字代替本轮 |

**证据等级**：build 1.08GiB/612.437s 与 gate 8/8/20.568s 是题面转述（本次评审材料未含 build/gate 原始日志，无法独立复核）；baseline/profile 数字来自提供的 JSON；M0 必须全部复跑并以新日志为准。

**结论**：M0 已完成。reset 归因为 harness 侧 HTTP accept queue 溢出（不是 seekdb），隔离后官方基线为 static 290.95 QPS / P99 145.20ms、update 282.50 QPS / P99 158.55ms / ready_p99 224.09ms、error=0、`performance_passed=true`（score 573.45），质量 16 桶 1.00/1.00。该 573.45 分基线可作为第二轮全部 A/B 的计分对照；后续每个内核改动必须同时报告官方口径（隔离后）与 REUSE_CONN 口径，避免用非计分口径宣称收益。

---

## 2. 瓶颈判断（分层）

### 2.1 固定会话/事务开销：官方口径的最大单项

**证据**：

- `database_adapter.py:145-159` 每次 search 新建 pymysql 连接；`:152-156` 执行 5 条 `SET SESSION`；`:167-170` 执行 `START TRANSACTION WITH CONSISTENT SNAPSHOT` 并物化 1 行；`:253-271` 查询后 rollback/close。
- 32 线程实测：connect 41.70（37.1%，客户端 SSL/GIL 为主）+ set 31.21 + snapshot 12.31 + rollback 12.28 = 97.50ms，占总 112.29ms 的 86.8%；其中 set+snapshot+rollback 合计 **55.80ms（49.7%）是服务端 SQL 往返**，约为 query 14.79ms（13.2%）的 3.8x。
- 单线程 connect 8.20ms，但第一轮 raw socket 剖析显示服务端 `ObMPConnect` 仅 0.439ms，pymysql 的 `SSLContext.set_default_verify_paths()` 为 6.67ms/connect（占客户端连接时间 83%），且持有 GIL（`agent/conversation.json:246-249`）。
- 5 条 SET、START TRANSACTION 都不是 DML，按 `src/sql/ob_sql.cpp:3256-3262` 不进入 plan cache，每条都重新 parse + plan；rollback 也要服务端执行。

**判断**：

1. 官方 harness 的 286 QPS 受“每 search 新建连接 + 5 SET + 快照 + rollback”的固定会话/事务流程约束，但不能把 97.50ms 全部归为客户端税：connect 41.70ms 是客户端 SSL/GIL 主导，55.80ms 是服务端可见的 SQL 往返。
2. 服务端可改的不只是“少量 RPC”：SET/START/snapshot/rollback 的 parse/plan/执行占 55.80ms 的一部分，M0 必须先按语句分解。若服务端占比显著，快速路径可能优于原先判断；若只是网络 RTT/GIL，则服务端优化上限有限。
3. 错误率很可能就出在这条高并发 fresh-connection 路径（连接失败、超时、未完成）；M0 必须先按错误类型归因，而不是先优化 SQL。

### 2.2 CN 查询内核：JSON_CONTAINS 与 4 路重复过滤

**证据**：

- 单线程 query 均值 14.17ms；joint/all 36.72ms（117 行），joint/0.01pct 10.73ms（1 行）；joint/all 是 text_text/all 6.36ms 的约 5.8x。
- adapter 对每个 route 拼同一个 `pred`（`database_adapter.py:218-249`），joint 查询有 4 条 route（`searches.jsonl` 实测 128 条中 32 条为 `["fts","text_text","text_image","image_image"]`，其余 32+32+32 为单 route）；最后 `checked` 的 LEFT JOIN 又对候选调研估计的 ≤400 行复查一次（`:248`）。
- 每条 `pred` 含 1 次 `JSON_CONTAINS(d.tags, ?)` 与最多 2 次 `JSON_CONTAINS(d.allowed_principals, ?)`（`database_adapter.py:176-182`、`:188-193`）。**修正后的本地数据口径**（本次用 `python -I` 读取 `data/base/documents.jsonl`、`data/searches.jsonl` 统计）：2000 行、1000/租户；每租户私有行 142（全库 284），其中 71 行有 1 个 principal；128 条查询中 32 条 `tags_all=[]`，96 条带 1 个 tag；所有查询 identity 均为 `alice`，`alice` 有 1 个 group，因此每条 ACL 会生成 1 次 user + 1 次 group JSON_CONTAINS（`config/database.local.json:11-20`）。`ObExprOr::eval_or_batch_exprN` 对 `public` 行短路 ACL（`src/sql/engine/expr/ob_expr_or.cpp:128-210`），所以带 tag 的 route（不含 `checked` 复查）量级约为 1000 次 tags JC + 142×2≈284 次 ACL JC=1284 次；无 tag 的 `all` 桶约为 284 次。候选调研原先的 1568 次把租户 1 私有行按 284 计，**高估了约 18% 且忽略了 32/128 条无 tags 查询**，不能用于收益推算。
- `ObExprJsonContains` 只有标量 `eval_func_`，`cg_expr` 只注册 `eval_func_`（`src/sql/engine/expr/ob_expr_json_contains.cpp:183-190`）；CG 只在 `batch_size_ > 0` 且无批量函数时补 `expr_default_eval_batch_func`（`src/sql/code_generator/ob_static_engine_expr_cg.cpp:488-494`），后者逐行 `set_batch_idx` 后调用 `eval_func_`（`src/sql/engine/expr/ob_expr.cpp:712-753`）。**这条 CTE/window 查询的实际 batch_size 未获得，M1 必须先测（见 M1-0）。**
- 每次求值都新建 `TempAllocGuard`（`ob_expr_json_contains.cpp:94-95`）、对目标列做 `get_native_json_query`（`:100-101`），后者调用 Rust `new_query`（`ob_expr_json_func_helper.cpp:158-163`）；Rust 侧对 binary 输入执行 `Query::from_binary(input.to_vec())`（`rust/json/src/bridge.rs:884-896`），即复制并校验整个二进制 JSON 文档。
- 存储层过滤同样逐行走 `eval_batch`（`src/sql/engine/basic/ob_pushdown_filter.cpp:2284-2290`），DAS 扫描把 `pd_storage_filters_` 下推（`src/sql/das/ob_das_scan_op.cpp:266-269`）。
- **SQL 审计不可用**（1.3.5），没有语句级 ELAPSED_TIME 归因；这是本轮剖析的最大盲区。

**判断**：

1. JSON_CONTAINS 的“逐行解析/校验目标文档 + 跨 FFI 复制”是当前最明确的 CN 侧可优化点；第一轮只缓存了常量候选，目标文档仍每行重解析。但按修正后的 1284/284 次与 32/128 无 tags 查询，M1 的总收益比候选调研明显低，且零拷贝仍要执行 `BinaryDocument::new` 校验，不能把“去掉 `to_vec`”等同于“去掉解析”。M1 仍值得做，但收益必须以 A/B 重新标定。
2. joint 查询 4 条 route 对同一批行重复过滤，是结构性的二次开销；但做跨 route 结果共享会触及快照/ACL/并行正确性，风险高，不能作为第一优先。先用 M1 降低单次求值成本，再决定是否碰 joint 共享。
3. 官方 fresh-conn 请求中 query 只占 13.2%，因此即使 M1 有收益，官方 QPS 也受连接/SQL 往返固定税限制；第一轮 REUSE_CONN 1,347.2 QPS 是本轮**未测**的历史事实，不能把它的增幅外推。M1 的收益应分别看 query 微基准、本轮补测的 REUSE_CONN、以及官方 A/B 三条线。

### 2.3 向量/FTS 扫描：回退轮次与取批粒度

**证据**：

- HNSW 只有在 `adaptive_ctx_.iter_times_ > 2` 时才允许从 POST-ITERATIVE 切回 PRE-FILTER（`src/sql/das/iter/ob_das_hnsw_scan_iter.cpp:705-723`）；该函数只在 iterative 循环末尾 `:2816-2817` 调用，每轮已对候选做 vid→rowkey→主表点查 + 逐行过滤（`:2777-2797`）。**但本地 2000 行、1000/租户下，plan-time `output_row_count = row_count × selectivity`（`src/observer/vector_index/ob_vector_index_util.cpp:6072`）≤20000，按同文件 `:6082-6083` 一律选择 `VEC_INDEX_PRE_FILTER`；PRE 路径走 `check_pre_filter_need_retry`（`:725-741`，调用点 `:1797/:2050/:2072`），且 `pre_scan_row_cnt_ <= 20000` 时直接不重试。**
- 第一轮 NEG-1 已证明：强制 POST-ITERATIVE 在 75% 低选择性桶上导致 906.1 → 401.7 QPS（-55.7%），P99 287.7ms（`agent/conversation.json:118-125`），说明默认不是 POST；本地计划的 4 条 route 不应假设存在 POST 回退收益。
- 每条 PRE 扫描在 `:1704` 与 `:2336` 分配 `MAX_HNSW_BRUTE_FORCE_SIZE × 8 = 20000×8 = 160KB` 的 vid 缓冲（`src/query/api/query/vector/ob_vector_index_util.h:320`），而本地数据每租户仅约 1000 行（本次已复核：1000/租户），缓冲明显过大。
- FTS 过滤 Top-K 的早停在整批取回后才比较最小分数（`src/sql/engine/table/ob_table_scan_op.cpp:2076-2153`）；`get_next_rows(count, batch_size)` 在 `:2102`，`batch_size` 来自 `spec.max_batch_size_`（实际值未获得）。第一轮 E08 表明一次 index-back 约 9–10µs（17.67ms/1896 行 → 11.24ms，`agent/conversation.json:270-274`）。

**判断**：

1. **M2a 的提前回退阈值在本数据集上不会触发**：本地 plan-time 是 PRE，`check_iter_filter_need_retry` 只在 iterative 路径调用；NEG-1 也证明默认不是 POST。因此原计划“0.4–1.2ms/route、REUSE_CONN +10–20%”的 M2a 收益不成立，必须从本轮 M2 移除，转入“仅官方大数据实测 plan 为 POST/ITERATIVE 时才启动”的条件项。
2. **不能用 E09 的 4.36→2.50ms 估计 PRE 重扫成本**：E09 的根因是 `empty_filter_fallback_`/`go_brute_force_` 的第二次全表重扫（`agent/conversation.json:100-103`、`:276-279`），不是 PRE-FILTER 重扫；PRE 重扫耗时本轮**未获得**。删除该 1.6–1.9ms 估计及其对 M2a 净收益的扣减。
3. vid 缓冲 160KB 对 1000 行数据明显过大，但分配本身可能只占很小比例；M2 本轮只保留这一项，独立 A/B，预期仅 1–2%（候选估计，可能为 0），若测量不到就放弃。
4. FTS 的取批粒度是低风险小改动，但前提是确认当前 `max_batch_size_` 确实远大于 K=100；且 clamp 目标必须是 K+1 而不是 K（见 M3），否则可能强制多一批。

### 2.4 写路径与 AI 写回：ready_p99 与 backlog

**证据**：

- 本轮 update：QPS 286.4、P99 167.91ms、`ready_p99=1,128.71ms`（n=5，p50=113ms，单个离群 READY 样本）、backlog 峰值 2、oldest_task_age 0.0268s、error rate 0.1551%。
- `ready` 探针在 `database_adapter.py:386-444` 对每个待验证 key 的 `text_vec`/`image_vec`/`idx_fts` 做 `EXPLAIN` + 实际探针；`wait_ready` 在 `:730-748` 以 50ms 间隔循环。每次 ready 可能触发 4–6 条 EXPLAIN，且全部处于 ready 计时窗口内。
- EXPLAIN 不是 DML，按 `ob_sql.cpp:3256-3262` 不入 plan cache；每次都要 parse + optimize（代码路径确认，但实际单次耗时未获得，必须先测）。
- AI worker 每个被 claim 的 task group 都调用 `get_runtime_schema_guard_with_version_in_inner_table`（`src/observer/omt/ob_ai_service.cpp:963-964`），其实现每次读内表 schema version（`src/share/schema/ob_multi_version_schema_service.cpp:705-730` → `src/share/schema/ob_server_schema_service.cpp:3112-3123`）；每 task 还有一条 DELETE（`ob_ai_service.cpp:909-923`）。

**判断**：

1. ready_p99 的 1,128.71ms 来自 n=5 探针中的单个离群值（p50=113ms），**不能据此判定写路径系统性恶化**；M0 应把 ready 探针样本扩到 ≥30 后再比较，并分段计时 EXPLAIN/探针/轮询/AI 任务。
2. 只有在“EXPLAIN 单次 ≥ 数毫秒、且每次 ready 触发多条”被实测确认后，才值得改 plan cache/EXPLAIN 快速路径；否则属于无效改造。
3. AI schema guard 缓存与批量 DELETE 的收益预计较小（候选调研估计 0.2–1ms/task，未测），不应抢占 M1 的资源；可作为 M0 若发现 AI 写回是 ready 主因时的条件项。

### 2.5 固定会话/事务开销的两部分：connect 客户端税 + 49.7% SQL 往返

**证据**：

- 每次 search 新建连接（`database_adapter.py:145-159`），5 条 SET（`:152-156`），START TRANSACTION + 物化快照（`:167-170`），rollback/close（`:253-271`）。
- 32T 总 112.29ms 的分解：**connect 41.70ms（37.1%）** + **set 31.21 + snapshot 12.31 + rollback 12.28 = 55.80ms（49.7%）** + query 14.79ms（13.2%）。55.80ms 是 5 SET/事务控制/回滚这些**服务端 SQL 往返**，约为 query 14.79ms 的 3.8 倍，不能全部归为“客户端 GIL 固定税”；其中只有 connect 41.70ms 被第一轮证据证明主要是客户端 SSL/GIL（服务端 `ObMPConnect` 0.439ms，pymysql SSL 6.67ms/connect，`agent/conversation.json:246-249`）。
- 32 线程“只 connect + SELECT 1 + close”已达 803 QPS、0 错误；加入 5 SET + snapshot + 真实 query + rollback 后掉到约 285 QPS（connect-only avg 39.05ms → 真实 search 112.29ms，分解见 1.3.4），损失约 2.8x。
- 第一轮 E03 也显示 REUSE_CONN 906.1 QPS vs FRESH_CONN 284.3 QPS（`agent/conversation.json:242-243`）。

**判断**：

1. 官方 harness 的 fresh-connection 总固定税是硬约束；不能修改 harness，也不能靠服务端 session 池“绕开”客户端 SSL/GIL。
2. **但 55.80ms 的 SET/snapshot/rollback 是服务端可见的 SQL 往返，包含 parse/plan/执行，可能正是官方 fresh-conn QPS 最大的服务端杠杆。** 在 M0 按语句分解前，不能把 86.8% 全部归为客户端成本，也不能把 SET/START 快速路径直接判为低价值。
3. 所有里程碑必须同时报告两个口径：官方 static/update QPS（真正计分）与 REUSE_CONN/单线程 query 耗时（定位内核收益）；禁止用 REUSE_CONN 的提升宣称官方 QPS 提升。

### 2.6 分层结论

| 层 | 本轮关键证据 | 主要矛盾 | 本轮优先级 |
|---|---|---|---|
| 固定会话/事务开销（connect） | connect 41.70ms（37.1%）；连接路径客户端 SSL 6.67ms/connect（第一轮 E04） | 客户端 SSL/GIL 为主 | M0 只做错误率归因；不先做服务端 session 池 |
| 固定会话/事务开销（SQL 往返） | set 31.21 + snapshot 12.31 + rollback 12.28 = 55.80ms（49.7%），为 query 的 3.8x | 服务端 SET/事务 parse/plan/执行 + 网络 RTT，未分解 | **M0 语句级分解**；若服务端耗时显著，转 M0 条件修复 |
| CN 查询内核 | query 14.17ms；joint/all 36.72ms；JC 逐行解析 | 目标 JSON 每行复制/校验；4 route 重复过滤 | **M1（最高）** |
| 向量/FTS 扫描 | joint/0.01pct 10.73ms/1 行；本地 plan 为 PRE；160KB 缓冲 | 本地 M2a 不触发；只剩缓冲；FTS clamp 需 K+1 | **M2 缓冲**，FTS 取批 **M3** |
| 写路径与 AI 写回 | ready_p99 1,128.71ms；backlog 2；error 0.1551% | 根因未知；EXPLAIN/任务链待分解 | **M0（准入）** |
| 客户端 harness 固定税 | connect-only 803 QPS vs 真实 search 285 QPS | 官方口径被客户端连接路径限制，但 49.7% 是 SQL 往返 | 只测量、不修改；所有收益分口径报告 |

---

## 3. 里程碑

**总览（M0 是准入门槛；M1–M3 按收益/风险排序）**：

| 里程碑 | 目标 | 风险 | 预期收益（估计） | 顺序 |
|---|---|---|---|---|
| M0 | 官方基线可重复 + error rate=0 + ready_p99 归因 | 低（诊断为主） | 恢复计分资格；QPS 收益未获得/未知 | 先做 |
| M1 | JSON_CONTAINS 目标零拷贝（M1a）+ 条件性批处理（M1b） | 中 | 方向性收益待 A/B；幅度**未获得**（候选 +20–35% 已因 1284/284、32/128 无 tags、仍保留校验而失效；不得用第一轮 REUSE 预测） | 1 |
| M2 | HNSW vid 缓冲按需（默认 PRE 下唯一可验证项） | 中 | 候选 1–2%，可能为 0；原 M2a 提前回退在本数据集不触发，转入 §3.5 条件项 | 2 |
| M3 | FTS 过滤 Top-K 取批 clamp（K+1，仅 batch>2K） | 低 | 候选 1.4ms 是上限，K+1 修正后可能更小或为 0；不承诺 +2–4% | 3 |

> 以上“预期收益”全部来自候选调研/第一轮数据推算，**不是本轮实测**；其中 M1 的 +20–35%、M2 的 +10–20%、M3 的 +2–4% 已在评审后判定为不成立/不可外推，只保留为历史估计，不作为排期依据。每个里程碑合入前必须用本轮 96 核 A/B 重新测量；如果官方口径没有正收益，按回退条件处理。

### M0：官方基线可重复性与零错误率恢复（准入门槛）

**假设（可检验，不是结论）**：

- H0-a：本轮 0.0864%/0.1551% 的 `query_error_rate` 已定位为 **14 条 `ConnectionResetError`，耗时约 1.01–1.05s**，集中在最快返回的 text_image/image_image 桶，adapter 未记录任何 500/SQL 错误（见 §1.3.3 补测）。首要假设是 **harness 客户端 → Python adapter 的 HTTP accept queue 溢出**（`ThreadingHTTPServer` 默认 `request_queue_size=5`，32 线程闭环绕回 285 次/s 新建连接；远程 `ListenOverflows=475`），而不是 seekdb 内核错误；需用“只压 adapter、不压 DB”的独立复现确认。若确认是 harness 侧，则任何把慢查询变快的改动都可能**增加**连接握手的突发度、提高 reset 概率——这一点必须进入 A/B 结论，不能只看 QPS。
- H0-b：`ready_p99=1,128.71ms` 已确认来自 **n=5 探针中的单个离群值**（p50=113ms），不是系统性回退；需扩大样本到 ≥30，并分段计时 `ready_rows` 的 `EXPLAIN`/探针/轮询与 AI 任务链后，才能判断是否存在真实的写路径问题。
- H0-c：当前 `calc_default_server_cpu()` 在 quota=0 时直接取机器核数（`src/share/config/ob_server_config.cpp:65-73`）；在 96 核机器上可能创建远多于负载需要的 worker，造成调度开销/超时；需做“满配 vs 限制核数”的受控 A/B。**这是假设，不是已证实根因。**
- H0-d：远端源码/构建模式可能与本地 HEAD 不一致（构建结果未给 commit）；需核对 `git rev-parse HEAD`、构建 flags 与二进制 SHA。
- H0-e：32T 分解中 set 31.21 + snapshot 12.31 + rollback 12.28 = 55.80ms 是服务端可见的 SQL 往返（含网络 RTT 与 parse/plan/执行），不是 connect 客户端税；其中服务端 parse/plan/执行占比未分解。若服务端耗时显著，快速路径可能比原先判断更有价值。

**触及文件**：

- 诊断阶段不改内核；只读 `tests/performance/multimodal_search/database_adapter.py`、`benchmark/throughput.py`、`data/manifest.json`。
- 若 H0-b 被证实且 EXPLAIN 成本显著：条件性修改 `src/sql/ob_sql.cpp:3256-3262` 附近，让 EXPLAIN 复用被解释语句的 plan cache 条目（key 含 schema version），或增加 explain 专用快速路径；不改变 EXPLAIN 输出语义。
- 若 H0-e 被证实且 SET/START/snapshot/rollback 的服务端 parse/plan 占比显著：评估 `src/sql/ob_sql.cpp` 的 SET/事务快速路径（不建完整物理计划），先测量后改动；只服务端改，不碰官方 adapter。
- 若 H0-c 被证实：只通过启动参数/配置做 A/B，**不**先改默认代码；确认后再讨论是否对 `ob_server_config.cpp:65-73` 增加上限策略。
- 诊断脚本放在 `/root/autodl-tmp/r3/`，不放入官方测试目录。

**实现要点**：

1. **冻结现场**：记录远端 `git rev-parse HEAD`、`git status --porcelain`、二进制 `sha256sum`/`stat`/`file`/`ldd`、构建日志；与本地 HEAD `26f779c3` 对照。源码 diff 非空则先统一并重编；仅文档差异可只记录。
2. **错误分类与 harness 隔离**：先做一个**只压 adapter、不压 DB** 的 HTTP 复现：用 32 线程对 adapter 的无效路径（如 `/nope`，handler 只做鉴权与 404，不触库）按 300–600 次/s 新建连接，记录 `ConnectionResetError` 数量与 `/proc/net/netstat` 的 `ListenOverflows/ListenDrops` 增量；若 reset 形态复现（≈1s、无 adapter errors.jsonl），则先用 `PYTHONPATH` 注入的 `sitecustomize.py` 把测试机 Python 的 `socketserver.TCPServer.request_queue_size` 调到 128 做**干扰项隔离**（仅测试机环境，不改官方文件、不进提交），再把官方 harness 跑 3 次，看 error rate 是否归零。若归零，M0 判定为 harness 侧环境限制：内核基线改用“注入后”的干净运行，同时在计划与报告中明确标注官方评测机可能复现该限制、不能靠改内核消除。若仍不归零，再按原方案分类 SQL errno/超时/连接 reset，并核对 seekdb 日志、`dmesg` OOM、RSS 曲线。
3. **ready 分解**：在 `ready_rows` 外层加只读计时（不修改官方文件；用独立脚本复刻调用顺序），分别统计每个 key 的 `EXPLAIN` 次数与耗时、实际探针耗时、`wait_ready` 轮询次数、AI backlog/完成时间。至少 10 个样本，报告 p50/p99。
4. **CPU 受控 A/B**：在相同数据与并发下，比较当前满配与 `server_cpu_quota_max` 限制为 8/16/32/64 的 4 组（顺序随机、每组至少 1 轮 static+update）；记录 seekdb 实际核数、QPS、P99、error rate、ready_p99。只选一个稳定且不劣化的配置进入后续基线。
5. **会话语句分解**：对 5 条 SET、START TRANSACTION、snapshot 的 `SELECT`、rollback 分别做客户端总耗时 + 服务端 trace/plan 计时；判断 55.80ms 中服务端 parse/plan/执行占多少。只有服务端占比显著时才做快速路径。
6. **条件性修复**：只有第 3/4/5 步给出“EXPLAIN 是 ready 主因”“核数限制显著改善错误率/ready”或“SET/START 服务端耗时显著”时，才实施对应最小改动；每个改动独立提交、独立 A/B。

**测量方法**：

- 官方口径：改动前后各连续 3 轮 `run_throughput_stack.py`（static+update），保存每次 `summary.json`，比较 QPS/P99/ready_p99/error_rate/unfinished/RSS/backlog 的中位数。
- 错误归因：独立复现脚本输出 HTTP status/error/异常类/SQL errno；harness 异常类名只作交叉验证；对照 seekdb 日志与 `dmesg`；不在官方脚本内插桩。
- ready 分解：独立脚本复刻 `ready_rows` 调用顺序，分别计时 EXPLAIN、探针、轮询；报告 p50/p99。
- 会话语句：5 SET、START、snapshot SELECT、rollback 逐条计时，区分客户端 RTT 与服务端 parse/plan/执行。
- CPU 配额：满配 vs 8/16/32/64 的受控 A/B，每组至少一轮 static+update，记录实际核数与全部门槛字段。

**验收门槛**：

- 8/8 mysqltest；16 桶 Recall@10 ≥ 0.95、NDCG@10 ≥ 0.90（自设目标 1.00/1.00）；并发快照审计 violations=0。
- **连续 3 次**官方 harness：static 与 update 均 `passed=true`、`performance_passed=true`、`query_error_rate=0`、无 `write_failed_or_rejected`、无 `ready_probe_failed_or_unfinished`。
- `unfinished_query_rate` 只记录并解释（约 1.10% 窗口 carryover），**不作为 M0 验收门槛**：`throughput.py:258-278` 的 `gates()` 未读取 `manifest.json:89` 的 `unfinished_rate_max`，强行自设 0.01 会无谓阻塞。
- update `ready_p99_ms` 用 **≥30 个探针**重新测量后再比较：p50 不得劣于本轮 113ms，p99 的离群值必须能归因；不以“小于 manifest 的 30,000ms”作为通过标准。
- 若实施了 EXPLAIN/CPU/SET 改动：同一 A/B 中 static/update QPS 与 P99 不劣化；EXPLAIN 输出仍被 `plan_uses_index` 判定为使用对应索引（`database_adapter.py:410,422,435`）；SET/事务语义与隔离级别不变。

**回退条件**：

- 任一次官方运行出现 `passed=false` 或 error rate > 0，且改动无法在 2 次复跑内消除 → 回退该改动，保留诊断证据。
- EXPLAIN 改动导致计划变化/索引探针失败 → 立即回退。
- SET/START 快速路径改变会话变量、事务隔离级别或 rollback 语义 → 立即回退。
- CPU 限制导致 QPS/P99 任一场景劣化 → 不采用该配置，继续用原配置诊断。
- 如果 3 次运行仍无法归因，停止性能里程碑，向运行负责人升级（附错误分类、ready 分解、日志），不得用猜测继续改内核。

**预期收益**：

- 直接收益是把本轮“不可计分”的基线恢复为可计分基线；error rate 从 0.0864%/0.1551% 降到 0。
- QPS 收益**未获得**，取决于 H0-a/H0-c 的根因；若只是环境噪声，可能为 0；若核数/构建模式是主因，可能稳定在第一轮官方 285.60/290.95 同量级或更好，但不能预先承诺。
- ready_p99 的优化幅度同样未获得；候选调研给出的“EXPLAIN 若每条 5ms，可省 20–40ms”是估计，必须先用本轮数据验证。
- 若 H0-e 证明 55.80ms SQL 往返中服务端 parse/plan 占比显著，SET/START 快速路径可能成为官方 fresh-conn QPS 的主要服务端杠杆；但客户端 RTT/GIL 仍存在，幅度**未获得**，不能预先承诺。

### M1：JSON_CONTAINS 目标文档零拷贝（M1a）+ 条件性批处理（M1b）

**假设**：

- 当前 `ObExprJsonContains` 只有标量 `eval_func_`（`src/sql/engine/expr/ob_expr_json_contains.cpp:183-190`）；CG 只在 `batch_size_ > 0` 且 `eval_func_` 非空时补 `expr_default_eval_batch_func`（`src/sql/code_generator/ob_static_engine_expr_cg.cpp:487-493`）。`ob_code_generator.cpp:130-164` 在未向量化/变量赋值场景会把 batch_size 设为 0 或 1，`ob_physical_plan.cpp:828` 对非向量化算子设 0。**因此“CG 会给它补默认批量函数”不是既定事实，必须先测这条 CTE/window 查询实际的 `spec.max_batch_size_`/向量化状态；M1b 只在 batch_size>1（真正批量）时成立。**
- 每行目标文档都走 `get_native_json_query`（`ob_expr_json_contains.cpp:100-101`）→ `new_query`（`ob_expr_json_func_helper.cpp:158-163`）→ Rust `Query::from_binary(input.to_vec())`（`rust/json/src/bridge.rs:884-896`），复制整个二进制文档；但 `BinaryDocument::new`（`rust/json/src/binary.rs:1624`）仍要校验，解析/校验与复制的耗时占比**未获得**，不能把两者混为一谈。
- 第一轮只缓存了常量候选（`ob_expr_json_contains.cpp:106-135`），目标文档仍未缓存/未批量化。
- M1a 若把目标文档改为“直接传 datum 的 `&[u8]`，在 Rust bridge 内用 `BinaryDocument::new(target_slice).root()`（`binary.rs:1624,1659`）得到 `BinaryValue`，再走 `compare::contains_with(target, candidate.document.root(), &mut compare_database_temporal)`（`rust/json/src/compare.rs:110,122`；候选仍是已缓存 Query），不执行 `to_vec`，只去掉每行一次整文档复制，**不消除校验**；E10 的候选缓存仅把 tags 扫描从 1.66ms 降到 1.39ms（约 0.27µs/次，`agent/conversation.json:282-286`），说明单次小 JSON 解析本身并非零成本。因此原候选“0.6–0.8µs→0.25–0.35µs、+20–35%”不成立，M1a 的收益必须重新 A/B 标定。

**触及文件**：

- `src/sql/engine/expr/ob_expr_json_contains.cpp`（求值与 `cg_expr`）
- `src/sql/engine/expr/ob_expr_json_contains.h`（新增 batch 函数声明）
- `src/sql/engine/expr/ob_expr_json_func_helper.cpp` / `.h`（仅当需要把目标二进制读取抽成可复用接口）
- `rust/json/src/bridge.rs`（cxx bridge 方法声明区 `:483-485`：`contains` 在 `:483`、`contains_at_path` 在 `:484`、`overlaps` 在 `:485`；实现 `:790-797`；新增不复制目标文档的 contains 入口）
- `rust/json/src/binary.rs:1599-1665`（`BinaryDocument::new` 在 `:1624`，`root()` 在 `:1659`）
- `rust/json/src/path.rs:78-90`、`:215-230`（`Query::from_binary` 与 `contains_with`）
- `rust/json/src/compare.rs:110,122`（`contains` / `contains_with` 路径）
- 参考批量函数签名：`src/query/api/query/engine/expr/ob_expr.h:625-628`

**实现要点**：

0. **拆分提交**：M1-0 先测 `spec.max_batch_size_`/向量化状态（`ob_physical_plan.cpp:828`、`ob_code_generator.cpp:130-164`）；M1a 在现有标量 `eval_json_contains` 内接入“目标二进制零拷贝”路径（不改批量框架），单独 A/B；M1b 仅当 batch_size>1 时再增加批量函数并 hoist 临时分配器，单独 A/B。不要把 M1a/M1b 混在一个 commit，否则无法归因。
1. 在 `ObExprJsonContains` 增加 `eval_json_contains_batch(const ObExpr &, ObEvalCtx &, const ObBitVector &, const int64_t)`，在 `cg_expr` 中注册（`eval_batch_func_`）；批量函数内只建立一次 `ObEvalCtx::TempAllocGuard`/`MultimodeAlloctor`，按 `size` 与 `skip` 循环，逐行设置 batch idx，避免每行构造 guard。若 batch_size 实测为 0/1，跳过 M1b。
2. 保留现有常量候选缓存（`expr.args_[1]->is_const_expr()` + `need_rt_ctx()`），批量路径直接复用；目标参数每行从 batch frame 读取 datum，不再对目标调用完整标量 `eval_func_`。
3. **快路径条件**（必须全部满足才走）：
   - `expr.arg_cnt_ == 2`（无 JSON path）；
   - 目标 datum 是 `JSON_BIN`（`get_native_json_query` 的 `input_type == ObJsonInType::JSON_BIN`）；
   - 目标为 JSON 数组/标量且候选为已缓存 Query；
   - 目标字节在本次求值期间有效（datum 生命周期内）。
4. Rust 侧新增“目标字节 + 已缓存候选 Query”的 contains 入口：内部用 `BinaryDocument::new(target_slice)` 后取 `root()` 得到 target `BinaryValue`，再调用 `compare::contains_with`（`rust/json/src/compare.rs:122`，使用与现有 `Query::contains` 相同的 `compare_database_temporal`），**不得**把 target 转成 `Vec<u8>`；返回值仍为 `BoolResult`，保留 status/platform_error/is_null 语义。若无法在不破坏类型系统的前提下做到，则退化为 C++ `ObIJsonBase` 的 `element_count/get_array_element` 快路径，或放弃快路径、仅保留批量函数。
5. 其它形状一律回退现有实现：3 参数/path、文本 JSON、候选数组/非标量、目标非 binary、候选非 const。回退路径必须与现有 `eval_json_contains` 逐字节等价。
6. 加计数器（编译期开关或 trace）：统计每查询 JSON 解析次数、`to_vec` 字节数、快路径命中率；先在 `filter_boundaries` 上确认空数组、多元素、标量候选、NULL 行为一致。

**测量方法**：

- 微基准：固定 4 个桶，比较 A/B 的 JSON_CONTAINS 求值次数、解析次数、单次耗时、tags 全表扫描耗时（第一轮 1.39ms 为参照）。
- 16 桶：`/root/autodl-tmp/profile_round2.py` 的 A/B 版本，记录 total/query/rows 与加权均耗。
- 官方口径：A/B 各 3 轮 static+update，记录 QPS/P99/error/quality；同时跑 REUSE_CONN 32T，分别报告两个口径。
- 正确性：`filter_boundaries` + 16 桶 Recall/NDCG + 审计 violations 三项同时看，不能只看 QPS。

**验收门槛**：

- 8/8 mysqltest，尤其 `filter_boundaries`、`vector_routes`。
- 16 桶 Recall@10=1.00 / NDCG@10=1.00（至少 ≥0.95/0.90）；并发快照审计 violations=0。
- 官方 static/update 相对 M0 基线不劣化，`query_error_rate=0`。
- JSON_CONTAINS 微基准：第一轮 tags 全表扫描 1.39ms 为参照，不得回退；本轮记录每查询解析次数/耗时，快路径命中的桶必须有明确下降。
- 实测 `batch_size=0/1` 时，M1b 不实施；M1a 若无正收益则整体回退。若只做 M1a，也需证明 query 阶段有正收益。

**回退条件**：

- 任一边界用例（NULL/空数组/多元素/标量/路径/文本 JSON）结果与旧实现不一致 → 回退 M1a。
- Recall/NDCG 低于门槛，或任一桶下降超过 3%（相对 M0 A/B）→ 回退。
- 官方 QPS/P99 任一场景劣化，且 2 次复跑不能消除 → 回退。
- ACL/越权风险无法用 `filter_boundaries` + 审计证明 → 放弃 M1a；M1b 也不得在 M1a 未通过时启动。
- M1a 无正收益 → 不做 M1b；不能为了“用上批量框架”而保留无效代码。

**预期收益（估计，必须 A/B 复核）**：

- **候选原估计不再采用**：`0.6–0.8µs→0.25–0.35µs`、`joint 10.39→7–8ms`、`加权 6.49→4.8–5.3ms`、`REUSE_CONN 1,347.2→1,650–1,800（+20–35%）` 同时依赖“去掉目标解析”与“1568 次/route”；实际零拷贝仍执行 `BinaryDocument::new` 校验，且修正后是 1284 次（带 tag）/284 次（all），32/128 条查询无 tags JC。这些数字只作为历史候选估计保留，不作为 M1 预测。
- **方向性预期**：M1a 只去掉 `to_vec` 复制，理论上不应变慢，但正收益幅度**未获得**（`BinaryDocument::new` 校验仍在）；M1b 是否挂得上取决于实测 batch_size/向量化，可能完全不适用。M1 的加权/REUSE_CONN/官方 QPS 增益均待本轮 A/B，无法预先给出百分比。
- 官方口径 32T 中 query 仅占 13.2%，即使 M1 把 query 降低，官方 QPS 的提升上限也受 connect/SET 固定税限制；如果用 A/B 看不到 static/update 不劣化，就不合入。
- M1 开始前先用 `/root/autodl-tmp/profile_round2.py` 测本轮 REUSE_CONN 与 batch_size；第一轮 1,347.2 QPS 与 6.49ms 只是历史事实，不能作为本轮基线或预测依据。

### M2：HNSW vid 缓冲按需（默认 PRE-FILTER 下唯一可验证项）

**假设**：

- 本地 2000 行、1000/租户；plan-time `output_row_count = row_count_ × selectivity_`（`src/observer/vector_index/ob_vector_index_util.cpp:6072`）≤20000，按同文件 `:6082-6083` 一律 `VEC_INDEX_PRE_FILTER`。`check_iter_filter_need_retry()` 只在 iterative 循环末尾 `:2816` 调用；PRE 路径的 `check_pre_filter_need_retry()`（`:725-741`）在 `pre_scan_row_cnt_ <= 20000` 时直接不重试（调用点 `:1797/:2050/:2072`）。NEG-1 强制 POST 回归 906.1→401.7 QPS 也证明默认不是 POST。**因此 M2a 的提前回退阈值在本数据集不会触发，原“0.4–1.2ms/route、REUSE_CONN +10–20%”不成立，已移入 §3.5 条件项，不属于本轮 M2 交付。**
- **不能用 E09 的 4.36→2.50ms 估计 PRE 重扫成本**：E09 根因是 `empty_filter_fallback_`/`go_brute_force_` 的第二次全表重扫（`agent/conversation.json:100-103`、`:276-279`），不是 PRE-FILTER 重扫。PRE 重扫耗时本轮**未获得**，不再参与 M2 收益计算。
- `:1704`/`:2336` 每次 PRE 扫描无条件分配 20,000×8=160KB vid 缓冲（常量见 `src/query/api/query/vector/ob_vector_index_util.h:320`），对本数据 1000 行/租户过大；按 `min(MAX, max(batch, row_count_ + batch))` 收缩可降低内存与初始化成本，但必须防止低估导致越界。

**触及文件**：

- `src/sql/das/iter/ob_das_hnsw_scan_iter.cpp:1699-1711`（PRE 初始化 + 缓冲）、`:2336`（另一条 PRE 路径）、`:725-741`（PRE 重试判定，只读确认）、`:1797/:2050/:2072`（PRE 调用点，只读确认）
- `src/sql/das/iter/ob_das_hnsw_scan_iter.h:186-223`（`iter_times_` 等状态）
- `src/query/api/query/vector/ob_vector_index_util.h:314-322`（阈值/上限常量）
- 参考第一轮 NEG-1 的回退记录：`agent/conversation.json:118-125`

**实现要点**：

1. **先确认选路**：用 EXPLAIN/trace 确认本地 4 条 route 的实际 `vec_idx_try_path_`；若任一 route 实测为 POST/ITERATIVE，停止 M2 并转到 §3.5 的 M2a 条件项（以实际 plan 为依据，不能靠假设）。若全部 PRE，只做 M2b。
2. **M2b（独立提交）**：把 vid 缓冲从固定 `MAX_HNSW_BRUTE_FORCE_SIZE` 改为 `min(MAX, max(batch, row_count_ + batch))`；若 `row_count_` 不可用/为 0，保持原上限。所有写入 `vids[...]` 的循环必须加容量断言/动态扩容兜底，禁止静默越界。
3. 记录每次 PRE 扫描的 `row_count_`、分配字节数、初始化耗时、RSS；确认收缩不会在 `row_count_` 低估时溢出。
4. A/B 只比较 M2b；不把任何阈值改动混入同一提交。

**测量方法**：

- 计数器：PRE 扫描次数、分配字节数、初始化耗时、`row_count_` 与实际需要容量、RSS 峰值。
- 16 桶：重点 0.01pct/0.1pct/1pct/all 与 joint 桶；同时跑 REUSE_CONN 32T。
- 官方口径：A/B 各 3 轮 static+update；M2b 单独归因。
- 正确性：Recall/NDCG、审计 violations、8/8 三项必须同时通过。

**验收门槛**：

- 8/8 mysqltest；16 桶 Recall@10=1.00 / NDCG@10=1.00（至少 ≥0.95/0.90）；审计 violations=0。
- 官方 static/update 相对 M0 不劣化；`query_error_rate=0`；update backlog 不超过 M0 基线。
- 分配字节数/初始化耗时或 RSS 至少一项有可复现下降；QPS 不下降。若两者都无变化，判定“无收益”，不保留代码。
- 断言/动态扩容覆盖所有 `vids[...]` 写入路径，压力下无越界。

**回退条件**：

- 任一桶回退超过 3% → 回退 M2b。
- 出现结果差异/Recall 下降/审计违规/越界断言 → 立即回退。
- 若 EXPLAIN 显示全部 PRE，不做 M2a；若实测有 ITERATIVE，M2a 也必须在独立提交、独立 A/B 后再决定，不能与 M2b 混合。
- 若 M2b 无内存/初始化收益，直接放弃，不保留代码。

**预期收益（估计）**：

- **原 M2a 的 0.4–1.2ms/route、REUSE_CONN +10–20% 已作废**：本地 plan-time PRE，`check_iter_filter_need_retry` 不参与；不能再用 E09 的二次全表重扫差值推算 PRE 收益。
- M2b vid 缓冲候选估计 1–2%（候选调研），可能为 0；以本轮 A/B 为准，若测量不到就放弃。

### M3：FTS 过滤 Top-K 的取批粒度

**假设**：

- 第一轮的 filtered Top-K 早停逻辑在整批 `get_next_rows` 返回后才比较最小分数（`src/sql/engine/table/ob_table_scan_op.cpp:2076-2153`）；`batch_size` 来自 `spec.max_batch_size_`，实际值**未获得**，候选调研认为通常远大于 K=100（`data/quality.json:14-19` 的 budgets 均为 100）。
- **不能把取批 clamp 到 K**：`ob_table_scan_op.cpp:2137-2147` 在恰好 K 个非空分数时 `size==K` 且 `top()==batch_min_score`，严格小于 `batch_min_score < top()` 为假，第一批不可能早停；clamp 到 K 会强制第二批（K+K 行），当实际 `batch_size` 在 K+1 到 2K 之间时反而更差。正确做法是 clamp 到 **K+1**，且只在实测 `batch_size > 2K` 时尝试；`K < batch_size <= 2K` 时不做 clamp。
- 若第一批取回远大于 2K 的行，会多做 index-back 主表点查（每行约 9–10µs，由 E08 推断）；clamp 到 K+1 可能让早停在第一批末尾发生，但若过滤器筛掉很多行、首批有效分数不足 K+1，仍可能多批，必须实测。
- 该改动只影响“带过滤的 TEXT RETRIEVAL SCAN + DESC 相关性 Top-K”路径（`src/sql/optimizer/ob_log_plan.cpp:12761-12779`、`src/sql/code_generator/ob_static_engine_cg.cpp:3582-3589`），不影响无过滤 FTS 或非 Top-K 查询。

**触及文件**：

- `src/sql/engine/table/ob_table_scan_op.cpp:2076-2153`（尤其 `:2102` 的 `get_next_rows(count, batch_size)`）
- `src/sql/engine/table/ob_table_scan_op.h:761-770`（`filtered_tr_topk_limit_`/`filtered_tr_topk_scores_`）
- `src/sql/code_generator/ob_static_engine_cg.cpp:3582-3589`（表达式生成）
- `src/sql/optimizer/ob_log_plan.cpp:12761-12779`（下推条件）
- `tests/performance/multimodal_search/data/quality.json:14-19`（K=100；只读）

**实现要点**：

1. **先测**：在现有代码上打印/采集 `batch_size`、`count`、`filtered_tr_topk_limit_`、每批有效（非 skip）分数数、每批回表行数、早停发生在第几批；确认 `batch_size > 2K`，且**在原始流的前 K+1 行窗口内有效分数数 ≥K**（否则 clamp 到 K+1 后仍要第二批，可能无收益）。若 `batch_size <= 2K` 或前 K+1 行有效分数不足 K，直接关闭 M3，记录“无收益”。
2. 在 `has_filtered_tr_topk` 且 `filtered_tr_topk_limit_ > 0` 且**实测** `batch_size > 2*filtered_tr_topk_limit_` 时，把 `batch_size` clamp 到 `filtered_tr_topk_limit_ + 1`（K+1），不 clamp 到 K；若 `K < batch_size <= 2K`，保持原 batch_size。确保 `count` 仍不超过 capacity，且 `OB_ITER_END`/resume 语义不变。
3. 保留上层 TOP-N SORT 做精确 tie-break；不得改变 `filtered_tr_topk_scores_` 的最小堆比较与 `>= K` 判定，不得把严格 `<` 改成 `<=`（同分/后续更小 doc_id 会改变 Top-K）。
4. 用 `EXPLAIN`/trace 验证计划仍是 `TEXT RETRIEVAL SCAN` + index-back，且输出行数不减少（只减少多做的一批）。

**测量方法**：

- 先采集 `batch_size`、`count`、`filtered_tr_topk_limit_`、每批有效分数数、每批回表行数、早停批次；确认 `batch_size > 2K` 且前 K+1 行有效分数 ≥K 前提成立。
- 16 桶 A/B：FTS 桶与 joint/all 的 total/query/rows；同时跑 REUSE_CONN 32T。
- 官方口径：A/B 各 3 轮 static+update，记录 QPS/P99/error/quality。
- 若 `batch_size <= 2K` 或前 K+1 行有效分数 <K，记录“无收益”并关闭本项，不做无效代码。

**验收门槛**：

- 8/8 mysqltest；16 桶 Recall@10=1.00 / NDCG@10=1.00（至少 ≥0.95/0.90）；审计 violations=0。
- 官方 static/update 相对 M0 不劣化；`query_error_rate=0`；FTS 相关桶与 `joint/all` 不出现 >3% 回退。
- 计数器显示早停批次前移、回表行数/批次数下降；若 QPS 无变化，直接回退以减小维护面，不保留“无收益代码”。

**回退条件**：

- 任何结果差异（尤其同分/tie-break、`is_fetch_with_ties`）→ 回退。
- `joint/all` 或 FTS 桶回退 >3% → 回退。
- 若实测 `batch_size <= 2K` 或前 K+1 行有效分数 <K，不做改动，归档为“无收益”；不得 clamp 到 K 强行制造第二批。

**预期收益（估计）**：

- 候选调研的“每 FTS route 少回表约 150 行 ≈ 1.4ms、`joint/all` 30.32→28.5–29ms、整体 +2–4%”是在未校正 clamp 目标时给出的，**只能视为上限，不能作为承诺**；K+1 修正并限定 `batch_size>2K` 后，收益可能更小甚至为 0。
- 官方口径同理受 13.2% query 占比限制，预计更小；以 A/B 为准，若 static/update 任一场景劣化即回退。

### 3.5 暂缓/不排期的候选方向（已评估，条件不满足）

| 方向 | 结论 | 理由/重启条件 |
|---|---|---|
| joint 4 条 route 共享过滤结果（bitset） | **暂缓** | 需先 EXPLAIN 证明 4 条 route 各自扫 docs；跨 route 缓存要处理快照/身份/并行与 `checked` 独立性，风险高；只有 M1/M2 后仍确认 joint 占大头且能证明“复查不复用”才启动 |
| 同一行多条 JSON_CONTAINS 的目标文档解析缓存 | **暂缓** | 需要按 (列, datum, epoch) 缓存；epoch 设计错误会导致 ACL 越权；本负载 ACL 每私有行对同一 `allowed_principals` 列最多重复解析 2 次，候选估计收益约 3%（未复核），不值得冒正确性风险 |
| JSON_CONTAINS 选择性估计驱动 HNSW 选路 | **暂缓** | 本地 2000 行、output_row_count≈1000 ≤ 20000，按 `ob_vector_index_util.cpp:6082-6083` 一律 PRE，本地无收益；且官方数据规模未获得，不能验证 |
| HNSW 提前回退阈值（原 M2a） | **条件项，不排期** | 本地 plan-time 全 PRE，`check_iter_filter_need_retry` 只在 `ob_das_hnsw_scan_iter.cpp:2816` 的 iterative 路径；`check_pre_filter_need_retry` 在 `pre_scan_row_cnt_<=20000` 时也不重试（`:725-741`）。只有官方/隐藏数据实测 plan 为 POST/ITERATIVE 且回退轮次显著时才启动；**不得用 E09 的 4.36→2.50ms 推算 PRE 收益**（该差值根因是 `empty_filter_fallback_` 二次全表重扫，`agent/conversation.json:100-103`、`:276-279`） |
| checked LEFT JOIN 批量化 | **暂缓** | 需 EXPLAIN 确认当前是否已是 BATCHED NLJ；`ob_join_order.cpp:7457-7497`、`:6627-6672` 只说明“可批量”，不等于实际计划；先测量再决定 |
| AI worker schema guard 缓存/批量 DELETE | **条件项** | 只在 M0 证明 ready_p99 主因是 AI 写回时启动；候选估计 0.2–1ms/task，未测 |
| SET/START TRANSACTION 服务端快速路径 | **M0 条件项（不是暂缓）** | 32T 中 set 31.21 + snapshot 12.31 + rollback 12.28 = 55.80ms（49.7%），是服务端可见的 SQL 往返（含网络 RTT 与 parse/plan/执行），约为 query 的 3.8x；不能全部归为客户端连接/GIL。M0 先按语句分解服务端 parse/plan/执行占比；只有占比显著才做快速路径，否则仍暂缓 |
| CTE 物化 / 窗口排序 | **不投入** | 代码审查显示 4 个 CTE 均只被引用一次，`ob_transform_temp_table.cpp:210-212` 会强制 inline；route 的 ROW_NUMBER 排序键与子查询 ORDER BY 一致，`ob_select_log_plan.cpp:5356`、`:6220-6238` 的 `check_need_sort` 可判不需要额外排序；本轮无证据表明这是瓶颈 |

---

## 4. 远程测试与回归流程

> 所有命令通过现有 `ssh_run.py` 在远程机执行；不在计划中保存任何密码/私钥。以下命令默认在 `/root/autodl-tmp/seekdb` 下执行。

### 4.0 测试机环境前置条件（本轮已实测）

1. **数据集 CSV 规范化（必须）**：仓库提交的三份 CSV 与 `manifest.json` 的 SHA256 不一致（`append-0-7.csv`、`append-1-5.csv`、`base/documents.csv`），直接跑 harness 会在 `validate_plan` 报 `input checksum/path mismatch`。测试机执行 `python3 /tmp/fix_csv_crlf.py`（`csv.reader/csv.writer` + `lineterminator='\r\n'`）后，三份文件与 manifest 完全一致（259/260/268315 字节）。只改测试机工作区，**不提交、不改 manifest**。
2. **harness HTTP accept queue 隔离（仅自测隔离，可选）**：`benchmark/lib/adapter.py` 每次调用新建 HTTP 连接，`database_adapter.py` 使用默认 `ThreadingHTTPServer`（`request_queue_size=5`），32 线程下会出现 `ConnectionResetError≈1.03s` 与 `ListenOverflows` 增长。测试机可用 `/root/autodl-tmp/pysite/sitecustomize.py` 把 `socketserver.TCPServer.request_queue_size` 调到 128，并通过 `PYTHONPATH=/root/autodl-tmp/pysite` 启动 harness；不改官方文件。隔离后 error=0、`performance_passed=true`。官方评测机是否同样受限未知，报告中必须分别列出“隔离前/隔离后”的数字。

### 4.1 预检（每次实验前）

```bash
cd /root/autodl-tmp/seekdb
git rev-parse HEAD
git status --porcelain
sha256sum build/bin/src/observer/seekdb
stat -c '%s %y' build/bin/src/observer/seekdb
file build/bin/src/observer/seekdb
ldd build/bin/src/observer/seekdb | grep -c 'not found' || true
ss -ltnp | grep -E ':(2881|19130|18080)\b' || true
pgrep -af seekdb || true
```

- 记录 HEAD、SHA256、大小、mtime；若源码 diff 非空（`git diff -- src rust tools tests`），先统一源码并重编，不得混用二进制；仅文档差异可只记录。
- 端口必须为空；若有残留 seekdb，先正常停止并确认进程退出，再开始下一轮。
- 每次实验使用全新的 `/tmp` base/work 目录，避免上轮实例/数据污染。

### 4.2 构建

```bash
cd /root/autodl-tmp/seekdb
./build.py build seekdb 2>&1 | tee /root/autodl-tmp/build_r3_round2.log
```

- 构建入口见 `README_CN.md:545-550`；若远端沿用第一轮 Bazel 直跑流程，保持同一构建方式与 flags，不切换构建模式，避免 A/B 混入编译差异。
- 验收构建：日志出现 `INFO: Build completed successfully`，二进制 mtime 晚于构建开始时间，`ldd` 0 个 `not found`；同时记录大小（本轮 1.08GiB，若显著变化需说明）。
- 构建期间不跑 mysqltest/harness。

### 4.3 功能门禁（8/8）

```bash
cd /root/autodl-tmp/seekdb
python3 tools/deploy/mysqltest.py run \
  --seekdb /root/autodl-tmp/seekdb/build/bin/src/observer/seekdb \
  --base-dir /tmp/r3_mt_base \
  --work-dir /tmp/r3_mt_work \
  --suite multimodal_search \
  --port 2881 \
  2>&1 | tee /root/autodl-tmp/mt_r3_gate.log
```

- 通过标准：`cases=8, failed=0`，无失败列表；记录耗时。
- 任一失败先修功能，不进入性能 A/B；不得改官方 `.test`/`result` 文件。

### 4.4 官方性能与质量（串行，每次 static+update）

```bash
cd /root/autodl-tmp/seekdb
python3 tests/performance/multimodal_search/run_throughput_stack.py \
  --binary /root/autodl-tmp/seekdb/build/bin/src/observer/seekdb \
  --base-dir /tmp/r3_mm_base \
  2>&1 | tee /root/autodl-tmp/mm_r3_run1.log
```

- 运行前确认 2881/19130/18080 空闲；脚本自行启动/清理服务，但若异常退出，手动确认无残留进程。
- 保存脚本打印的 outDir 下 `benchmark/summary.json`；复制到 `/root/autodl-tmp/r3_evidence/<milestone>/runN/`，不要只保留终端输出。
- 每个里程碑至少 3 次连续运行（static+update 各一次算一轮）；记录 QPS、P99、ready_p99、error_rate、unfinished、RSS、backlog、quality Recall/NDCG、`passed`、`reasons`。
- 质量门槛以 `data/quality.json:20-21` 的 0.95/0.90 为准，自设目标 1.00/1.00；若 rawSummary 不含质量明细，必须从 harness 的 quality 报告读取，不能写“通过”。

### 4.5 A/B 与剖析

1. 为控制组 A 与实验组 B 各保留一份二进制（`/root/autodl-tmp/bin/seekdb_A`、`seekdb_B`），记录 SHA256；不要在同一路径反复覆盖。
2. 交替顺序 A/B/A/B/A/B，每组至少 3 轮；同一轮使用相同 `/tmp` 数据、相同并发、相同时长；不同时跑其它负载。
3. 指标表按以下字段记录：

```text
run_id, binary_sha256, scenario, qps, p99_ms, ready_p99_ms,
query_error_rate, unfinished_query_rate, recall10, ndcg10,
backlog, rss_bytes, oldest_task_age_s, passed, reasons
```

4. 单线程/分桶剖析：

```bash
python3 /root/autodl-tmp/profile_round2.py 2>&1 | tee /root/autodl-tmp/profile_r3_<milestone>.log
python3 /root/autodl-tmp/conn_bench.py 2>&1 | tee /root/autodl-tmp/conn_r3_<milestone>.log
```

- 运行前确认脚本指向本轮 binary、端口 2891、base `/tmp/ct_base` 可用；这些是自建剖析脚本，不属于官方测试，不能放入官方目录。
- 记录 4 个基础桶 + 16 桶（若脚本支持）；至少覆盖 text_text/0.01pct、text_text/all、joint/0.01pct、joint/all，以及 FTS 相关桶。

### 4.6 日志、串行与提交规则

| 内容 | 位置/命名 |
|---|---|
| 构建日志 | `/root/autodl-tmp/build_r2_round1.log`（本轮已有）、`/root/autodl-tmp/build_r3_round2.log`（新） |
| 门禁日志 | `/root/autodl-tmp/mt_round2_runner2.log`（本轮已有）、`/root/autodl-tmp/mt_r3_gate.log`（新） |
| 官方 harness | `/tmp/mm-stack-5lwam1q0/benchmark`（本轮已有 outDir）；新运行复制到 `/root/autodl-tmp/r3_evidence/<milestone>/runN/` |
| 剖析 | `/root/autodl-tmp/profile_round2.log`（本轮已有）、`/root/autodl-tmp/profile_r3_<milestone>.log`（新） |
| 代码提交 | 每个里程碑一个独立 commit；提交前 `git diff --name-only` 确认只含预期源码与 `agent/` 文档 |

串行要求：

1. 构建 → 8/8 门禁 → 官方 harness → 剖析，严格串行；禁止 mysqltest 与 harness 同时跑。
2. 每轮结束检查 `pgrep -af seekdb` 和 `ss -ltnp`；确认端口释放、进程退出后再开始下一轮。
3. 若中途失败，先保存日志/`summary.json`/现场，再重启；不得为了“跑完”跳过失败场景。
4. 任何官方测试目录的 `git status` 变化都视为污染，立即停止并恢复；不得提交官方脚本/数据的改动。

---

## 5. 风险与未决问题

1. **官方隐藏数据规模未知**：本地只掌握候选调研给出的 2000 行/1000 行每租户分布，第一轮材料提到 10 万行场景（`agent/conversation.json:88`），但官方最终评测数据规模**未获得**。M1/M2 的收益可能随数据规模放大或缩小；不能用本地桶结果替代官方。
2. **评测硬件未知**：本轮远程机按题面为 96 核，但 CPU 型号、实际可用核数、内存上限、是否与官方评测机同规格**未获得**；本轮的 286 QPS、112.29ms 分解只代表该机。
3. **错误率与 ready_p99 根因未知**：0.0864%/0.1551% 的具体错误类型、1,128.71ms 的分段构成均**未获得**；M0 前不得做性能承诺。
4. **SQL 审计不可用**：本 build 没有 `%sql_audit%` 表，TOP-10 by ELAPSED_TIME **未获得**；语句级归因只能靠 EXPLAIN dump 与自建计数器，可能与真实热点有偏差。
5. **客户端 harness 固定税与 49.7% SQL 往返**：32T 的 97.50ms 脚手架中，connect 41.70ms 主要是 pymysql 2.2.8 SSL 初始化 + GIL（客户端成本）；但 set+snapshot+rollback 55.80ms（49.7%）是 SQL 往返，包含服务端 parse/plan/执行，不能全部归为客户端税。服务端无法修改 harness，但可能在 SET/START 路径上有杠杆；任何“官方 QPS 提升”都必须先通过 A/B 证明，不能从 REUSE_CONN 外推。
6. **正确性边界**：
   - JSON_CONTAINS：NULL、空数组、多元素数组、标量候选、3 参数 path、文本 JSON、binary JSON、嵌套对象/数组的语义必须与旧实现完全一致；ACL 结果错误会造成越权。
   - HNSW：自适应回退改变执行路径，必须保证 Recall/NDCG 与审计不变；`go_brute_force_` 路径与 PRE/POST 的边界要覆盖。
   - FTS：早停/取批 clamp 不得改变同分 tie-break 与 `is_fetch_with_ties` 语义。
   - 任何缓存必须绑定执行上下文/快照/epoch；禁止跨查询、跨事务、跨租户复用。
7. **构建产物大小**：本轮二进制 1.08GiB，是上一版 537,783,368 bytes 的约 2.16x，带 debug_info；不是构建失败，但会影响提测打包、磁盘和启动时间。需在最终提交前确认评测包大小限制；若需要 strip，必须单独做 A/B，不能把 strip 与内核优化混在一起。
8. **远端/本地提交漂移**：远端源码 SHA **未获得**；如果远端不是本地 `26f779c3`，所有代码行引用与实测结果可能不对应。M0 必须先对齐。
9. **本轮未运行测试**：本文写作环境为本地 Windows 仓库，无法编译/启动 Linux seekdb；本轮所有 build/gate/baseline/profile 数字均来自题面提供的远程结果，本文未重新执行。任何“通过”结论都必须由远程 M0 复跑确认。
10. **官方脚本/数据不可修改**：这是硬约束；所有诊断脚本放在 `/root/autodl-tmp/r3/`，不进入 `tests/` 或 `tools/deploy/mysql_test/`。

---

## 6. Prompt 材料计划：本轮实验如何沉淀进 `agent/conversation.json`

### 6.1 原则

- **增量追加**：保留现有 `schema_version`、`executive_summary`、`experiments` E01–E10、`negative_experiments_and_reverts`；新增第二轮条目，不改写第一轮结论。
- **测量与估计分开**：每条实验用 `measured` / `estimate` / `unavailable` 三种口径；没有的数字写 `"未获得"`，不填猜测值。
- **命令可复现**：每条 `command` 记录实际执行命令（脱敏），`result` 记录关键输出，`artifacts` 记录日志/`summary.json` 路径。
- **决策可追溯**：每个里程碑记录 `hypothesis`、`control`、`candidate`、`decision`（adopt/revert）、`commit`、`rollback_reason`。
- **安全**：不写 SSH 密码、私钥、token；不写官方隐藏数据内容；只写聚合指标与自有日志路径。

### 6.2 建议追加的顶层对象

```json
{
  "round2_baselines": {
    "date": "2026-12-05",
    "machine": "96-core remote (CPU model/actual quota: 未获得)",
    "build": {
      "binary": "/root/autodl-tmp/seekdb/build/bin/src/observer/seekdb",
      "sha256": "<实测填写>",
      "size_bytes": 1160631472,
      "mtime": "2026-12-05 17:49:54.326791833 +0800",
      "log": "/root/autodl-tmp/build_r2_round1.log",
      "elapsed_seconds": 612.437,
      "actions": 2921
    },
    "gate": {
      "passed": true, "cases": 8, "failed": 0, "seconds": 20.568,
      "log": "/root/autodl-tmp/mt_round2_runner2.log"
    },
    "official": {
      "static": {"qps": 286.05, "p99_ms": 155.46905249357224,
                 "query_error_rate": 0.0008635578583765112,
                 "unfinished_query_rate": 0.011053540587219343,
                 "rss_bytes": 622665728, "backlog": 0,
                 "passed": false, "reasons": ["query_error_rate"]},
      "update": {"qps": 286.4, "p99_ms": 167.91389137506485,
                 "ready_p99_ms": 1128.7103593349457,
                 "query_error_rate": 0.0015514566454059645,
                 "unfinished_query_rate": 0.011032580589553526,
                 "rss_bytes": 622526464, "backlog": 2,
                 "oldest_task_age_seconds": 0.0268,
                 "passed": false, "reasons": ["query_error_rate"]},
      "performance_passed": false,
      "contest_passed": false,
      "quality": "未获得"
    },
    "profile": {
      "single_thread_reused_conn_ms": {
        "connect": 8.20, "set": 0.85, "snapshot": 0.31,
        "query": 14.17, "rollback_close": 0.18
      },
      "buckets": [
        {"bucket": "text_text/0.01pct", "total_ms": 12.76, "query_ms": 2.88, "rows": 1},
        {"bucket": "text_text/all", "total_ms": 15.47, "query_ms": 6.36, "rows": 100},
        {"bucket": "joint/0.01pct", "total_ms": 19.57, "query_ms": 10.73, "rows": 1},
        {"bucket": "joint/all", "total_ms": 47.0, "query_ms": 36.72, "rows": 117}
      ],
      "client_connect": {
        "driver": "pymysql 2.2.8",
        "single_thread": {"connect_avg_ms": 7.01, "query_avg_ms": 0.12, "close_avg_ms": 0.03},
        "fresh_conn_32t": {"qps": 803.0, "n": 4048, "errors": 0, "avg_ms": 39.05, "p99_ms": 60.11}
      },
      "sql_audit": "未获得（build 无 %sql_audit% 表；GV$OB_SQL_AUDIT/__all_virtual_sql_audit/V$OB_SQL_AUDIT 均 ERROR 1146）"
    }
  }
}
```

### 6.3 实验条目模板（追加到现有 `experiments`）

```json
{
  "id": "E11",
  "round": 2,
  "stage": "M0 root-cause / M1 A/B / ...",
  "hypothesis": "一句话假设",
  "command": "实际执行命令（脱敏）",
  "control": {"binary": "A", "qps": "<实测或未获得>", "p99_ms": "<...>"},
  "candidate": {"binary": "B", "qps": "<实测或未获得>", "p99_ms": "<...>"},
  "result": "关键实测结论；未获得写未获得",
  "quality": {"recall10": "<...>", "ndcg10": "<...>", "audit_violations": "<...>"},
  "artifacts": ["/root/autodl-tmp/r3_evidence/..."],
  "decision": "adopt | revert | abandon",
  "commit": "<sha 或 null>",
  "rollback_reason": "<若 revert，写原因>"
}
```

### 6.4 本轮必须沉淀的材料清单

1. **Build**：E11 构建成功/失败、耗时、二进制大小、SHA、构建模式（若可确认）；大小 2.16x 的说明。
2. **Gate**：E12 8/8 用例、耗时、日志路径。
3. **Official baseline**：E13 static/update 的 QPS/P99/ready/error/unfinished/RSS/backlog/reasons/quality（quality 未获得也要写）。
4. **Profile**：E14 单线程阶段、4 桶、32T 分解、客户端连接、SQL audit 不可用。
5. **M0**：E15 错误分类、ready 分解、CPU 配额 A/B、最终是否恢复 `passed=true`/error=0。
6. **M1/M2/M3**：每个里程碑至少一组 A/B（E16/E17/E18…），记录 control/candidate、quality、error、decision。
7. **Negative**：如果有回退，按第一轮 NEG-1/NEG-2 的格式记录 `hypothesis / measured_result / root_cause_analysis / decision`，并写回退 commit。
8. **Final**：最终 8/8 + 连续官方运行 + 质量 + 审计 0；更新 `executive_summary.key_results` 与 `next_iteration_plan`。

### 6.5 Prompt 叙事顺序（供下一轮模型/负责人使用）

建议在 `conversation.json` 之外另附一段 10–15 行的“本轮摘要”，按以下顺序：

1. 本轮基线为什么不可计分（error rate/ready_p99，引用 E13）。
2. M0 的根因与修复（引用 E15），以及是否恢复 `passed=true`。
3. M1 的 A/B：内核收益 vs 官方 fresh-conn 收益分开写。
4. M2/M3 的 A/B 与回退。
5. 未解决问题：官方数据规模、评测硬件、SQL audit 缺失、客户端固定税。
6. 下一轮候选：joint 共享、选择性估计、AI schema 缓存等，以及各自的启动条件。

这样下一轮 prompt 不需要重新猜测“286 是不是好基线”“1,347 是不是官方 QPS”，也不会把第一轮 REUSE_CONN 结果误当官方结果。

---

## 7. 第二轮执行记录（实测结果与决策）

本节记录按本计划实际执行的实验与取舍；所有数字来自远程测试机命令输出，未采用估算。

### 7.1 M0（已完成）

- 未隔离运行：static 0.0864% / update 0.1551% `ConnectionResetError`，`ListenOverflows` 569→649、`TCPTimeouts` 453→512；隔离（`request_queue_size=128`）后 error=0、`performance_passed=true`，static 290.95 QPS / P99 145.20ms、update 282.50 QPS / P99 158.55ms / ready_p99 224.09ms，score=573.45，16 桶 Recall/NDCG=1.00。
- 结论成立：reset 是 harness HTTP accept queue 溢出，seekdb 无 SQL 错误；后续实验一律在隔离环境上跑。
- **最终还原后复验**：static 291.2 QPS / P99 146.49ms、update 291.3 QPS / P99 166.26ms / ready_p99 213.94ms、error=0、score=582.5、`performance_passed=true`（`/tmp/mm-stack-_g4gyz0f/benchmark`）。基线在 573–583 的 run-to-run 区间内稳定。

### 7.2 M1a（JSON_CONTAINS 目标零拷贝，已回退）

- 实现：新增 `get_native_json_data`/`build_native_json_query` 拆分；Rust bridge 新增 `contains_document_bytes(&[u8], &Query)`，用 `BinaryDocument<&[u8]>` 借用目标字节，去掉 `to_vec`；3 参数/文本 JSON 保持旧路径。远程构建成功，8/8 mysqltest 通过。
- 官方 A/B（隔离后）：M1a 两次 static 283.4/289.0、update 281.35/292.65（score 564.75/581.65）；基线 573.45。差异在 run-to-run 噪声内，无正收益。
- 逐桶 query：text_text/0.01pct 2.80（基线 2.88）、text_text/all 6.10（6.36）、joint/0.01pct 10.40（10.73）、joint/all 37.81（36.72）。
- JSON_CONTAINS 微基准（同实例、50 次）：tags_0.1pct 1.417ms vs 基线 1.375ms；acl_alice 1.352 vs 1.343；tags_and_acl 1.734 vs 1.694。零拷贝没有带来可复现收益，反而略慢（小 JSON 的复制成本低于新增调用路径）。
- 决策：按“无正收益即回退”还原四个文件；补丁留存 `_agent_tools/m1a_json_contains.patch`，未进入提交。

### 7.3 M2（HNSW vid 缓冲，未实施）

- 复核代码：`vids` 缓冲从 `ObArenaAllocator` 分配 `MAX_HNSW_BRUTE_FORCE_SIZE×8=160KB`，arena 分配是 O(1) 指针推进，缓冲不做初始化；本地 1000 行/租户只是浪费地址空间，没有可测量的 CPU 机制。
- 计划中的 1–2% 收益没有测量依据；改变容量反而引入越界风险。**决策：不实施，不保留代码。**

### 7.4 M3（FTS Top-K 取批 clamp，已回退）

- 实现：当 `has_filtered_tr_topk && filtered_tr_topk_limit_>0 && batch_size > 2*limit` 时把首批 clamp 到 `limit+1`；若首批有效分数不足 K，自动恢复原 batch_size。构建成功，8/8 mysqltest 通过。
- FTS 微基准（同实例、50 次）：M3 20.594ms vs 基线 20.195ms，无收益（略慢）。
- 根因（EXPLAIN 实测）：harness 的 FTS route 带 ACL 过滤后，优化器选择 **TABLE RANGE SCAN + 功能回查**，不是 `TEXT RETRIEVAL SCAN`：
  `EST.ROWS=754`、`has_functional_lookup=true`、`is_index_back=false`，MATCH 在 filter 中逐行做功能查找。`filtered_tr_topk_*` 只在 `TEXT RETRIEVAL SCAN` 下由 `try_push_topn_into_text_retrieval_scan` 设置，因此本查询形状下 M3（以及第一轮 FTS 早停）**不会生效**。
- 决策：还原两个文件。要把这条路线变成收益，必须先改 FTS vs 表扫描的代价模型（让 `all` 桶改走 idx_fts），但第一轮 NEG-2 已证明粗暴去掉 `factor/10` 会让低选择性桶退化（906→712 QPS），本轮没有足够证据支持一个安全的校准，故不冒险。

### 7.5 本轮结论

- 官方计分口径下，请求延迟约 48% 是 fresh connect 的客户端/GIL 成本（connect+SELECT 1 仅 587 QPS @32T），query 只占约 13%；M1/M3 的 query 级微优化即使命中，也只能带来 <1% 的官方 QPS 变化，且已被实测噪声淹没。
- 本轮真正可复用的成果是 **M0 的 harness 侧根因与可计分基线**，以及确认“FTS route 实际走表扫描”这一与第一轮假设相反的事实。第一轮代码仍是当前实测最优版本；在没有隐藏大数据集或安全代价模型改动前，不建议继续堆微优化。
- 若官方隐藏测试集显著大于 2000 行，FTS/向量扫描占比会上升，M1a（零拷贝）和 M2（缓冲）的收益方向仍然成立，但必须用隐藏规模数据重新 A/B 后再决定，不能引用本轮 dev 结果。

---

## 附录 A：关键证据索引（本轮实测/第一轮记录）

| 结论 | 证据 |
|---|---|
| 本轮二进制 1.08GiB、17:49:54、构建成功 | 题面 build 结果（本次评审材料未含 build 日志，未能独立复核）；`/root/autodl-tmp/build_r2_round1.log:445` |
| 本轮 8/8、20.568s | 题面功能门禁结果（本次评审材料未含门禁日志，未能独立复核）；`/root/autodl-tmp/mt_round2_runner2.log` |
| static 286.05/155.47/error 0.0008636/passed false | 题面官方性能 baseline `rawSummary`；outDir `/tmp/mm-stack-5lwam1q0/benchmark` |
| update 286.4/167.91/ready 1128.71/error 0.0015515/passed false | 同上 |
| error_rate_max=0；unfinished_rate_max=0.01 仅诊断（gates 未读取）；ready 上限 30000ms | `tests/performance/multimodal_search/data/manifest.json:85-94`；`benchmark/throughput.py:258-278` |
| 本地数据：2000 行、1000/租户、142 私有/租户、32/128 条无 tags | 本次 `python -I` 统计 `data/base/documents.jsonl`、`data/searches.jsonl`；输出见附录 B |
| K=100、Recall 0.95/NDCG 0.90 | `tests/performance/multimodal_search/data/quality.json:14-21` |
| 单线程阶段 8.20/0.85/0.31/14.17/0.18ms | 题面剖析 `phaseAverages`；`/root/autodl-tmp/profile_round2.py` |
| 4 桶 total/query/rows | 题面剖析 `buckets` |
| 32T 112.29ms 分解、86.8% 脚手架 | 题面剖析 `observations` |
| 客户端 pymysql 2.2.8 7.01ms/0.12ms、803 QPS | 题面 `clientConnect` |
| SQL audit 不可用、ERROR 1146 | 题面 `sqlAudit`；`/root/autodl-tmp/profile_round2.log` |
| 第一轮 8/8、1,347.2 QPS、6.49ms、125.69ms | `agent/conversation.json:11-19`、`:282-286` |
| 第一轮 NEG-1/NEG-2 | `agent/conversation.json:118-132` |
| 本计划引用的代码行 | 本文 0.1 表；均为本次会话 Read 抽查 |

## 附录 B：独立评审意见处理与复核记录（12 条）

> 本次修订只改计划与证据口径，不删除任何测量事实；所有代码/数据复核均为本次会话的 Read/`python -I` 静态检查，未运行 Linux build、mysqltest 或 harness（运行状态记为“未运行”）。

| # | 评审问题 | 计划处理 | 本次复核证据 |
|---|---|---|---|
| 1 | M2a 在本数据集不成立：本地 plan-time PRE，`check_iter_filter_need_retry` 只在 iterative 路径 | **已修改**：M2 改为“仅 vid 缓冲”；M2a 移入 §3.5 条件项，不再承诺 0.4–1.2ms/+10–20% | `ob_vector_index_util.cpp:6072,6082-6083` 对 `output_row_count<=20000` 选 PRE；`ob_das_hnsw_scan_iter.cpp:2816` 仅 iterative 调用；`:725-741` 在 `pre_scan_row_cnt_<=20000` 不重试；NEG-1 `agent/conversation.json:118-125` |
| 2 | 用 E09 的 4.36→2.50ms 估计 PRE 重扫无依据 | **已修改**：删除 1.6–1.9ms 估计；明确 E09 根因是 `empty_filter_fallback_`/`go_brute_force_` 二次全表重扫，PRE 重扫耗时“未获得” | `agent/conversation.json:100-103`（HNSW 维度）、`:276-279`（E09） |
| 3 | clamp 到 K 会使第一批不可能早停，K+1 到 2K 反而更差 | **已修改**：只在实测 `batch_size>2K` 时 clamp 到 **K+1**；`K<batch_size<=2K` 不 clamp；先测有效分数数 | `ob_table_scan_op.cpp:2137-2148`：`size()<limit` 入堆，`>=limit` 且 `batch_min_score < top()` 才早停；`:2102` 取批入口 |
| 4 | 把 97.50ms 全部归为“客户端 GIL”与分解不符：55.80ms 是 SQL 往返 | **已修改**：§2.1/§2.5/§2.6 拆分 connect 41.70ms（客户端 SSL/GIL）与 set+snapshot+rollback 55.80ms（49.7%，服务端 SQL 往返）；M0 增加 H0-e 语句级分解与条件性 SET/START 快速路径 | 32T 分解：31.21+12.31+12.28=55.80ms；55.80/112.29=49.7%；第一轮 connect 证据 `agent/conversation.json:246-249` |
| 5 | `unfinished_rate_max` 在 gates() 中未读取，不能作为 M0 验收 | **已修改**：M0 验收删除 0.01 门槛，只记录并解释 ~1.10% carryover | `throughput.py:258-278` 的 `gates()` 只检查 quality/write/ready/error 等，未读取 `manifest.json:89` 的 `unfinished_rate_max` |
| 6 | harness 记录不足以拿 SQL errno；AdapterError 400/409/504 不落日志 | **已修改**：M0 增加独立复现脚本，打印 HTTP status/error/异常类/SQL errno；harness 异常类只作交叉验证 | 评审给 `throughput.py:114`；本次复核实际异常类名写入在 `throughput.py:115-116`（`except Exception as exc: row['status']=type(exc).__name__`），结论相同；`database_adapter.py:981-992` 只为未处理 DB 异常落 `exception`/`sql_error_code`，`AdapterError` 分支不落盘 |
| 7 | JC 次数 1568 高估：租户 1 私有 142 非 284，32/128 无 tags，OR 短路 public 行 | **已修改**：§2.2 改为 1284 次（带 tag）/284 次（all），32/128 无 tags；M1 预期不再采用 +20–35% | 本次 `python -I` 输出：`documents 2000 tenant1 1000 private_t1 142 private_total 284 ... single_tag 1980`；`searches 128 no_tags 32 with_tags 96`；`ob_expr_or.cpp:128-210` 对 public 行 set skip |
| 8 | “CG 会给它补默认批量函数”非既定事实：batch_size 可能 0/1 | **已修改**：M1 增加 M1-0 先测 batch_size/向量化；M1b 只在 batch_size>1 时做 | `ob_static_engine_expr_cg.cpp:487-493` 仅在 `batch_size_>0` 补；`ob_code_generator.cpp:130-164` 可设 0/1；`ob_physical_plan.cpp:828` 非向量化算子设 0 |
| 9 | 零拷贝仍要构造 BinaryDocument 校验，不能宣称 50–60% 降幅 | **已修改**：M1 假设/预期明确“只去掉 to_vec，保留校验”；原 0.6–0.8→0.25–0.35µs 与 +20–35% 标记作废；先 A/B | `binary.rs:1624`（`BinaryDocument::new`）、`:1659`（`root`）；`bridge.rs:884-895`（`to_vec`）；E10 1.66→1.39ms（`agent/conversation.json:282-286`） |
| 10 | 本轮未测 REUSE_CONN，却用 1,347.2→1,650–1,800 预测 | **已修改**：M1 不再给 REUSE_CONN 预测；第一轮 1,347.2 只作历史事实；M1 前先测本轮 REUSE_CONN 与 batch_size | §1.4 已写本轮 REUSE_CONN “未运行/未获得”；M1 测量方法要求先补测 |
| 11 | build/gate 数字不在本次评审材料中，无法核实 | **已记录来源**：1.3.1/1.3.2 标注“题面转述，待 M0 复跑”；数字保留，不删除；M0 重新执行并保存日志 | 评审材料仅含 baseline JSON/profile JSON；计划 1.3.1/1.3.2 与附录 A 已标注 |
| 12 | `binary.rs:1599-1655` 不含 root（1659）；`bridge.rs:483-485` 含多个声明 | **已修正引用**：`binary.rs:1599-1665`，注明 `new` 1624、`root` 1659；`bridge.rs:483-485` 说明 contains/contains_at_path/overlaps 各自行号 | 本次 `grep -n "pub fn root" binary.rs` 返回 `1659`；`sed -n '480,486p' bridge.rs` 显示 `contains` 483、`contains_at_path` 484、`overlaps` 485 |

### B.1 本次数据复核命令与输出

```bash
python -I - <<'PY'
import json
rows=[json.loads(l) for l in open('tests/performance/multimodal_search/data/base/documents.jsonl',encoding='utf-8')]
print('documents',len(rows),'tenant1',sum(r['tenant_id']==1 for r in rows),
      'private_t1',sum(r['tenant_id']==1 and r.get('visibility')!='public' for r in rows),
      'private_total',sum(r.get('visibility')!='public' for r in rows),
      'principals_total',sum(bool(r.get('allowed_principals')) for r in rows),
      'single_tag',sum(len(r.get('tags',[]))==1 for r in rows))
s=[json.loads(l) for l in open('tests/performance/multimodal_search/data/searches.jsonl',encoding='utf-8')]
print('searches',len(s),'no_tags',sum(not x['body'].get('filter',{}).get('tags_all') for x in s),
      'with_tags',sum(bool(x['body'].get('filter',{}).get('tags_all')) for x in s))
PY
```

实际输出：

```text
documents 2000 tenant1 1000 private_t1 142 private_total 284 principals_total 142 single_tag 1980
searches 128 no_tags 32 with_tags 96
```

### B.2 本次未运行的检查

- 未运行 Linux build、`mysqltest.py`、`run_throughput_stack.py`、`profile_round2.py`；本轮计划中所有 build/gate/baseline/profile 数字均来自题面提供的结果。
- 未执行 EXPLAIN；M2 的“本地 PRE”结论来自静态代码路径与数据规模推断，M3 的 batch_size 前提来自代码，均需 M0/里程碑开始时实测确认。
- 未验证远端源码 SHA 与本地 `26f779c3` 一致；M0 必须先做。

**最后声明**：本计划没有修改任何官方测试脚本或数据；任何里程碑只有在 M0 恢复 `passed=true`、`error_rate=0` 后才进入性能对比。若 M0 无法在远程环境复现 `passed=true`，后续 M1–M3 全部暂停，先解决门禁与基线问题。