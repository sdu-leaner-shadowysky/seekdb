# 补记（2026-12-06 00:48）：交付链已补齐

- **origin/2026-competition-final 已 fast-forward 到 FINAL**：`db9231cfe..23e9619c4`，`git push origin 23e9619c4:refs/heads/2026-competition-final` rc=0；`git ls-remote origin` 已返回 `23e9619c4`。
- `seeddb26/2026competition_round_final_ch` 此前已是同一 FINAL。
- **测试结果不变**：gate 8/8（cases=8, failed=0, success=True）；harness score=605.7（static 310.85 QPS / P99 126.26ms；update 294.85 / P99 132.62ms / ready_p99 180.26ms；error=0）；quality 32/32 桶，Recall/NDCG min=1.00。
- **构建仍为 up-to-date**：exit 0，`rebuild_performed=false`，二进制 SHA256 `79dd2fffe1f8f17b4ab1f73650a455e452be1f75012bc3eef3b04067055ef58d`，mtime 仍 2026-12-05 21:24:04。
- **provenance 仍为内容级**：远程 HEAD 仍 37f03ef、无 git remote；17/17 源文件与 FINAL 逐字节相同；**提交级 FINAL 绑定不成立**，报告不得写成“FINAL SHA 的全新 worktree 重建通过”。
- **DELIVERED**：本文档将随 docs-only DELIVERED 提交（仅 agent/），其 SHA 见 git log/最终汇报；`submission_state.delivered_commit` 因提交不能包含自身 SHA 记录为 null/self 说明。
- 未做：P2 A/B、`ob_read_consistency`/`sql_select_limit` 探针、libcurl 生命周期；post_deadline 属性不变。

---

# 第四轮执行报告（失败）：FINAL 绑定复核未成立

**报告时间**：2026-12-06 00:42 +0800
**执行模式**：post-deadline execution——24:00 截止已过；本报告全部动作与数字均为 2026-12-06 00:21–00:42 的赛后执行，不是截止前提交，也不声称截止前完成（`agent/development-plan-round4.md:6`）。
**判定**：`mode=failure`。8/8 与 harness 数字本身通过；失败发生在 **FINAL SHA 绑定复核与交付链**：远程没有 FINAL checkout，FINAL 未推送到 `origin/2026-competition-final`，也没有 DELIVERED 回写。

## 1. 结果总览

| 项目 | 结果 | 依据 |
|---|---|---|
| FINAL SHA | `23e9619c412baef6d316b728b031cbe1a19105af`（2026-12-06 00:21:35 +0800） | `git log -1 --format='%H %ci %s' 23e9619c4` |
| docs-only 断言 1–6/8 | 全部 rc=0，只改 8 个 docs 文件 | 第 2 节 |
| 断言 7（远端一致性） | **不成立**：origin 无 FINAL | `git ls-remote origin` 只有 `db9231cfe` |
| 构建 | exit 0，up-to-date；二进制未变 | `/root/autodl-tmp/r4_build_final.log:28-32` |
| Gate（8/8） | 8/8，failed=0，success=True | `out/r4_final_gate.log:27` |
| Harness（1 次） | score=605.7，`performance_passed=true`，exit 0 | `out/r4_final_summary.json:5`、`out/r4_final_summary.json:40` |
| Quality | 32/32 桶通过，Recall/NDCG min=1.00 | `out/r4_final_quality.json:2`、`out/r4_final_quality.json:229-231` |
| FINAL 绑定复核 | **失败（未成立）** | 第 3、7 节 |
| FINAL → origin | **失败**；仅 seeddb26 有 FINAL | 第 7 节 |
| DELIVERED | **not_run** | `agent/conversation.json:791-797` |

时间线：FINAL 提交 00:21:35；seeddb26 ref 更新 00:24:12；build 日志/exit 00:25；gate 日志 00:27；harness 日志 00:31；证据文件 00:34。以上均在 24:00 截止之后。

一句话：测试层是绿的，交付层是红的。本报告不把绿色数字改写成红色，也不因交付失败而夸大性能问题。

## 2. FINAL SHA 与 docs-only 断言

- FINAL 为 merge commit，parents=`d5a98f648` + `db9231cfe`，标题 `docs(agent): assemble round-4 FINAL submission`；`git log -1` 返回 SHA `23e9619c412baef6d316b728b031cbe1a19105af`。
- 本会话实际执行的断言（工作目录 `F:/Oceanbase/seekdb`，HEAD=FINAL）：
  1. `git merge-base --is-ancestor bf844c995 23e9619c4` → rc=0。
  2. `git diff --quiet bf844c995 23e9619c4 -- src rust tests` → rc=0。
  3. `git diff --name-only bf844c995 23e9619c4` → 仅 8 个 docs 文件。
  4. `git ls-tree -r --name-only 23e9619c4 -- agent learning-report` → 8 个文件。
  5. `python -I -m json.tool agent/conversation.json` → rc=0。
  6. `git diff --quiet c41d1c500 23e9619c4 -- tests/performance` → rc=0。
  7. `git status --porcelain` → 0 行；但 `git ls-remote origin` 无 FINAL，故本条**仅本机半通过**。
  8. `git diff --quiet origin/2026-competition-final 23e9619c4 -- learning-report` → rc=0。
- 结论：`git diff bf844c995 FINAL -- src rust tests` 为空，FINAL 的 docs-only 性质成立（计划断言见 `agent/development-plan-round4.md:387-396`）；缺的是 FINAL 在 origin 的可拉取性。

## 3. 构建：内容级成功，提交级未绑定

- 远程仓库仍是合成历史：`cd /root/autodl-tmp/seekdb && git rev-parse HEAD` → `37f03ef7d2e3ab604ac52a2096f123a0f0156ce7`，不等于 FINAL；`git remote -v` 为空；`ls /root/autodl-tmp/final_wt` → NO_FINAL_WT（`find /root -maxdepth 4 -name final_wt` 也为空）。这与计划要求的“fetch 精确 SHA + 全新 worktree”（`agent/development-plan-round4.md:305`）不符。
- 构建日志 `/root/autodl-tmp/r4_build_final.log`，退出码文件 `/root/autodl-tmp/r4_build_final.exit` 内容为 `0`；`/root/autodl-tmp/r4_build_final.log:28` 为 `Target //src/observer:_executable_link up-to-date`，`:30` 为 `Elapsed time: 22.671s`，`:31` 为 `2920 action cache hit`，`:32` 为 `Build completed successfully`。按计划 `agent/development-plan-round4.md:306`，up-to-date 可接受，但必须记录“二进制未变”。
- 二进制：`sha256=79dd2fffe1f8f17b4ab1f73650a455e452be1f75012bc3eef3b04067055ef58d`，大小 `1,160,752,504` 字节，mtime `2026-12-05 21:24:04`——即 LIVE 使用的旧二进制，不是新构建产物，`rebuild_performed=false`。
- 内容级证明：远程 `git ls-tree -r HEAD -- src rust`（6642 项）与 `git ls-tree -r FINAL -- src rust`（6643 项）只差 17 个 Round-3 路径（远程工作副本 17/17 SHA256 与 FINAL 相同）以及 FINAL 才有的 `rust/.gitignore`（构建无关）；`tests/performance` 的 40 个受跟踪文件 hash 全部相同（远程多 3 个 `.pyc`，与测试语义无关）。因此构建/gate/harness 的**内容级归因成立**：用的是与 FINAL 源文件逐字节相同的 17 个文件；但**提交级归因不成立**。

## 4. Gate：8/8 通过

- 日志：`out/r4_final_gate.log`（与远程 `/root/autodl-tmp/mt_r4_final_gate.log` SHA256 一致，见第 11 节）。
- `out/r4_final_gate.log:1-8` 显示 deploy 的 destroy/start/wait-ready/init 命令，使用 `/root/miniconda3/envs/py311/bin/python` 与端口 2881；`:9-24` 的 8 个用例全部 `OK`，耗时：`ai_dependency_rollback 0.653s`、`file_import_formats 0.213s`、`filter_boundaries 0.061s`、`rrf_reference 0.048s`、`typed_embedding_input 0.640s`、`vector_ann 1.048s`、`vector_routes 0.057s`、`vector_transaction 0.059s`（合计约 2.78s）。
- `out/r4_final_gate.log:27` `slice 0 finished: cases=8, failed=0, success=True`；`:25-26` 显示 base-dir 已 destroy。
- 限制：日志没有记录 `mysqltest.py run` 的完整 argv（计划命令见 `agent/development-plan-round4.md:307`），因此只能证明用例输出 8/8，不能从日志逐字复原调用串。

## 5. Harness：1 次，score 605.7，performance_passed=true

- 日志 `/root/autodl-tmp/r4_final_harness.log`；stack `/tmp/mm-stack-6x5p4ldv`；`/root/autodl-tmp/r4_final_harness.log:40` 为 `Benchmark exit 0`。
- 原始字段（`out/r4_final_summary.json:5-41`）：
  - static：`passed=true`，`query_qps=310.85`，`p99_ms=126.2646`，`error_rate=0.0`，`unfinished=0.0100318`，`rss=613,232,640`，`backlog=0`。
  - update：`passed=true`，`query_qps=294.85`，`p99_ms=132.6151`，`ready_p99_ms=180.2566`，`error_rate=0.0`，`unfinished=0.0107365`，`rss=628,420,608`，`backlog=2`，`oldest_task_age=0.0132s`。
  - 总分 `score=605.7`（`qps_sum`），`performance_passed=true`，`reasons=[]`；落在计划验收区间 `[560.35, 634.55]` 内（`agent/development-plan-round4.md:309`）。
- **关于 `contest_passed=false`**：它是 `tests/performance/multimodal_search/benchmark/throughput.py:425` 硬编码的常量，不是本轮才出现的失败；LIVE 三次（617.55/577.35/582.75）的 `run*.json` 同样为 `false`。官方 harness 的退出码由 `performance_passed` 决定（`tests/performance/multimodal_search/benchmark/throughput.py:445` `return 0 if result['performance_passed'] else 1`），本轮 exit 0。若上游验收脚本把 `contest_passed` 当通过位，会把所有历史通过轮次一并判负——这是**验收口径歧义**，应显式记录，不能反推为性能失败。
- 口径限制：`rounds_requested=1, aggregation=single_round`（`tests/performance/multimodal_search/benchmark/throughput.py:424`；`--rounds` 只允许 1，`:436`），所以这是一次单轮，不是三次中位数；隔离 shim `/root/autodl-tmp/pysite/sitecustomize.py`（`request_queue_size=128`）存在，但本轮日志/历史没有记录 `PYTHONPATH`，**shim 是否在本轮生效未验证**。

## 6. Quality：32/32 桶通过

- `out/r4_final_quality.json`：`bucket_count=32`（static 16 + update 16），实际 32 个桶，逐桶检查无 failed 桶；每桶 `files=3`、`samples=24`；全量 `recall_min=1.0`、`ndcg_min=1.0`（`out/r4_final_quality.json:2`、`out/r4_final_quality.json:229-231`）。
- 6 个 `quality.json` 源文件（static-1/update-1 各 3 个 checkpoint），`source_run=/tmp/mm-stack-6x5p4ldv`（`out/r4_final_quality.json:232-240`）。
- 这满足并超过计划门槛 `Recall@10>=0.95`、`NDCG@10>=0.90`（`agent/development-plan-round4.md:21`）。

## 7. 失败原因 / 阻断项

**F1（致命）FINAL 绑定复核未成立。** 计划的复核链是“push FINAL → 远程 fetch 精确 SHA → 全新 worktree → 在该树 build/8-8/harness”（`agent/development-plan-round4.md:304-309`）。实际远程无 git remote、HEAD 仍是 `37f03ef`、无 `final_wt`，且远程 `agent/` 只有旧的 24,077 字节 `conversation.json`（无 FINAL 的 plan/report）；build/gate/harness 全部跑在 `/root/autodl-tmp/seekdb` 的旧工作树上。结果只能算“17/17 源文件 + 数据内容一致的旧树复验”，不能写成“FINAL SHA 的复核通过”。

**F2（致命）FINAL 未推送 `origin`。** `git ls-remote origin` 只有 `db9231cfe refs/heads/2026-competition-final`，没有 FINAL，也没有 `refs/heads/round4-build`。FINAL 只在 `seeddb26` 的 `refs/heads/2026competition_round_final_ch`（`git ls-remote seeddb26` 输出 `23e9619c4...`）。计划要求的两处推送只完成 1/2（`agent/development-plan-round4.md:403-405`）。

**F3（阻断）无 DELIVERED、无回写。** `git log --all --grep='DELIVERED'` 为空；唯一含 "delivered" 的提交是 2026-11-15 的旧提交 `c1fff11c6`（"delivered baseline"，与本轮无关）。`agent/conversation.json:791-797` 的 `build_source_commit=null`、`rebuild_performed=false`、`delivered_commit=null`；`agent/conversation.json:534`、`agent/conversation.json:542` 仍写“远程重建、FINAL 绑定 8/8 与 harness、push、DELIVERED 为 not_run”。00:25–00:34 的实际证据没有进入交付材料。

**F4（口径风险）`contest_passed=false`。** 见第 5 节：硬编码常量误读会直接触发“harness 未通过”的判定；若上游按此字段验收，本轮必判失败。

**F5（现场）清理不完整。** 见第 8 节。

## 8. 已清理现场

- Gate 的 base-dir `/tmp/r4_final_mt_base` 已 destroy（`out/r4_final_gate.log:1-2`、`out/r4_final_gate.log:25-26`），`ls` 确认不存在。
- 端口 2881/19130/18080 无监听；无 `seekdb`/`mock_server`/`database_adapter` 进程残留（`ss -ltnp`、`ps aux` 实测输出 `none`）。
- 本地仓库在复核时 `git status --porcelain` 为 0 行（写出本报告前）。
- 未清理：远程 `/tmp/mm-stack-*` 共 23 个目录（含本轮 `/tmp/mm-stack-6x5p4ldv`）；检查时 Bazel server PID 451375 仍在运行（其命令行含 `/root/autodl-tmp/seekdb`，被 `pgrep seekdb` 命中）；`/root/autodl-tmp/r4_final_evidence` 保留。远程工作树的 17 个源文件修改也仍在（这是内容级证据，不能当作脏现场删除）。

## 9. 未执行项（not_run）

| 项 | 状态 | 说明 |
|---|---|---|
| FINAL worktree checkout / fetch | not_run | 远程无 remote、无 `final_wt`（第 3 节） |
| 从 FINAL SHA 的重建 | not_run | 仅旧树 up-to-date build；`rebuild_performed=false` |
| FINAL 绑定的 8/8 与 harness | not_run | 实际是在旧树上的内容级复验 |
| 独立 `validate-only` 与 CSV 规范化复核 | not_run | harness 启动隐含 `validate_plan` 通过（`throughput.py:440`），但独立日志未留存，数据规范化状态未复核 |
| DELIVERED 提交与断言 1–8 重跑 | not_run | 无 DELIVERED |
| FINAL→origin / round4-build 推送 | not_run（失败） | origin 仍 `db9231cfe` |
| conversation/submission_state 回写 | not_run | 仍 null/false |
| 3 次中位数 harness | not_run | 本轮只要求 1 次；对比 LIVE 617.55/577.35/582.75 时不可外推 |
| pristine 官方客户端 harness | not_run | 隔离 shim 状态未验证 |
| P2 A/B（M3 回退实验） | not_run | 计划默认不做（`agent/development-plan-round4.md:290`） |
| P1 新探针 | not_run | 计划默认不做；32 连接探针 LIVE 结果 DIRTIED 40/CHECKED 32/BAD 0 保留 |
| `ob_read_consistency`/`sql_select_limit` 覆盖 | not_run | `agent/conversation.json` limitations 已标 partially_executed |

## 10. 下一步（按阻断顺序）

1. **补推送**：把 FINAL 推到 `origin/2026-competition-final`（`db9231cfe` 是祖先，应 FF）并保留 `seeddb26/2026competition_round_final_ch`；用 `git ls-remote` 校验两处 SHA 都等于 FINAL。若 origin 不接受，明确记录评测器实际拉取的分支。
2. **补 FINAL 绑定复核**：远程添加可 fetch 的 remote（或上传 bundle），`git fetch origin 2026-competition-final`，校验 `FETCH_HEAD=FINAL`，用全新 worktree checkout；在该树 build→8/8→harness→quality，记录新二进制 SHA256 与大小。
3. **只在复核成立后回写**：docs-only DELIVERED（`build_source_commit=FINAL`、`rebuild_performed` 按是否实际重建、`delivered_commit=DELIVERED`），在 DELIVERED 上重跑断言 1–8，再推送 `origin/2026-competition-final` 与 `seeddb26/2026competition_round_final_ch`（`agent/development-plan-round4.md:398-405`）。
4. **若无法补做**：保持 `delivered_commit=null`（或按计划降级 `delivered_commit=FINAL`）并在所有材料写 `rebuild_not_run`/`gate_not_run`；不得声称 FINAL 绑定复核通过。
5. **口径与现场**：与评测方确认 `contest_passed` 是否被当作验收位；清理 23 个 `/tmp/mm-stack-*`、停止 Bazel server；本报告位于 FINAL 之外，若要随交付发布需另做 docs-only 提交并在新 SHA 上复核。

## 11. 证据与可追溯性

- 本会话实际运行的检查包括：`git merge-base --is-ancestor`、`git diff --quiet`、`git ls-tree -r`、`python -I -m json.tool`、`git status --porcelain`、`git ls-remote origin|seeddb26`，远程 `git rev-parse HEAD`、`git remote -v`、`git status`、`sha256sum`、`ls -d /tmp/mm-stack-*`、`ss -ltnp`、`ps aux`，以及 Python 对 `out/r4_final_quality.json` 的桶计数。未运行的检查已标 not_run。
- 证据一致性：`out/` 三份文件与远程原件 SHA256 完全相同：
  - `out/r4_final_gate.log` = `9ac1b243c2a8be135694bd27df6143f1a5823153e87b846db9e66000151ae210`
  - `out/r4_final_summary.json` = `7b4644f480b1d54e5f2b1ecd6219f5f2c33a0f138df9f874c7fd0f142b47a1ae`
  - `out/r4_final_quality.json` = `debe1dee573db8a7fa9576bbb9ed1617ff5a05cb579eb1a25ed79f821801d723`
- 17/17 源文件 SHA256（本地 FINAL 与远程工作副本逐字节相同）：

```
bd57e08557f94c9cdba685426ab59d7f62b8bb128b0f3c287d2dd671420f06d8  rust/http-client/include/sdk.h
350706e5444cfcaa5a05be02eed87dc7fd315f756a535acfd8d4fe374f6482ff  rust/http-client/src/bridge.rs
1f1c0a8a5cd55e71810801eec4f32a33ece1dca06cd7e52249fd122b9293d79f  rust/http-client/src/native.rs
de5ae8c20a66a75784214f4a858b2dc9db0bb00bfdf54b44b8caf4ea85d1af94  rust/http-client/src/sdk.cpp
c4ad3f4d7374dd1578190222a16d6c0a0c74ad9d1eb5c6a62b544c46f3b85c49  src/observer/mysql/obmp_connect.cpp
400a72ce8448ac2224892ff8232fcb6bcc59d84cb105f299fb480870370caeff  src/observer/mysql/obmp_query.cpp
781bf1c28f4da183c499483348cf577b198762e1c594de215b565aedacf6cb36  src/observer/mysql/obmp_query.h
8b1e6f27af7ff77550329fce380c99996f6bbd477676efd3942a5ccf4d25bbdc  src/observer/omt/ob_ai_service.cpp
c56297cf2b905da9d741608600e52d4b8ed5bb99f72cfdc4af5d953c5572c50f  src/share/ai_service/ob_ai_service_struct.h
17abd3afffbaced5a8d469c54e43938638e46d946a7d73954192501b10f089cb  src/sql/optimizer/ob_log_plan.cpp
833f093ac03ef7e06ff58434581c39accc43dc5cbd5e25acdc743c76610db3f9  src/sql/optimizer/ob_log_table_scan.cpp
00f8aa26b50f9b8ffef59a82513a5bedb1e4b80840f113ca623c232ace865c15  src/sql/optimizer/ob_opt_est_cost_model.cpp
108d9c812b0685c75c718e93b257795fc6860d48698e9eb03c57ba2ea1e97031  src/sql/session/ob_basic_session_info.cpp
eb3d02407c245d124acf89a7c3f30bf8ea72953614420ec3a08ab2833f9d00ce  src/sql/session/ob_basic_session_info.h
2885697df291df5331001a0a542015e3fc1e9c074fbb432133fa2eaa4039c571  src/sql/session/ob_sql_session_mgr.cpp
5941a119df1bb591556b175bd2a89abfce530ac7487cc6cb838133274da3ebab  src/sql/session/ob_sql_session_mgr.h
aef555048ce3f5e218bd8f108097c6e84b69bcefbe6783d2840673dfc7dd248d  src/sql/session/ob_system_variable.cpp
```
