# Terminal-Bench 2.1 · 程序跑对了，为什么还得 0 分？

[**下载交互版 HTML**](https://github.com/jiahe7ay/Learn2LLM/raw/refs/heads/main/coding%20agentic%20RL/benchmark/terminal-bench/2.1/terminal-bench-2.1.html) · [HTML 源码](./terminal-bench-2.1.html) · [官方发布说明](https://www.tbench.ai/news/terminal-bench-2-1) · [任务目录](https://github.com/harbor-framework/terminal-bench-2-1/tree/main/tasks) · [上一篇 · SWE-bench Multilingual](../../swe-bench/SWE-bench%20Multilingual/README.md)

**Terminal-Bench 让 Agent 在终端里完成任务，再检查它留下的文件、程序和环境状态。** 有时，Agent 为了验证自己的代码，编译出一个可执行文件。这个文件恰好让旧版验证器判了 0 分。

> 下载 HTML 后用浏览器打开，保留同一份编译产物，切换 2.0 和 2.1 看判分如何变化。还可以调整 SQL 查询耗时，模拟六项测试，或对照 7 个模型和 14 组模型与 Agent 组合的历史成绩。

## 01　和 SWE-bench 相比，交卷时看什么？

| 对比项 | [SWE-bench Pro V2](../../swe-bench/SWE-bench%20Pro/README.md) | Terminal-Bench 2.1 |
| :--- | :--- | :--- |
| 公开题量 | 642 道 | 89 道 |
| 初始输入 | 工程需求和修改前的代码仓库 | 任务指令和预先配置的容器环境 |
| 工作范围 | 修复缺陷、实现功能，协调多处代码改动 | 编译软件、配置服务、处理数据、编写和调试代码 |
| 交付内容 | 在干净环境里重新应用的代码补丁 | 任务要求的文件、程序或环境状态 |
| 判分依据 | 目标测试和回归测试 | 每道题独立定义的验证程序，可同时检查正确性、性能和约束 |

两类 Agent 都可以使用终端。差别在于哪些操作留下的结果会随它一起交卷。以配置服务为例，写好了配置文件，还要看运行中的服务有没有按要求工作。

Terminal-Bench 2.1 使用 Harbor 运行任务。框架根据 `task.toml` 准备资源和环境，Agent 读取 `instruction.md` 并操作终端。任务结束后，验证器执行 `tests/test.sh`，记录评分结果。

## 02　多一个编译产物，为什么会丢掉整道题的分？

在 [polyglot-c-py](https://github.com/harbor-framework/terminal-bench-2-1/tree/main/tasks/polyglot-c-py) 里，用户要求用一个源文件计算斐波那契数。这个文件既能用 Python 运行，也能用 GCC 编译。Agent 自己编译了一次，两种方式对输入 10 都输出 55。

```text
/app/polyglot/
├── main.py.c    源文件
└── cmain        编译产物
```

假设其余功能测试全部通过，只改变交卷时的目录内容。

| 目录内容 | [2.0 验证器](https://github.com/harbor-framework/terminal-bench-2/blob/main/polyglot-c-py/tests/test_outputs.py) | [2.1 验证器](https://github.com/harbor-framework/terminal-bench-2-1/blob/main/tasks/polyglot-c-py/tests/test_outputs.py) |
| :--- | :--- | :--- |
| 只有 `main.py.c` | 1 分 | 1 分 |
| 同时有 `main.py.c` 和 `cmain` | 0 分 | 1 分 |

旧版要求目录中只能有源文件。过了这一关，验证器自己也会编译出 `cmain`。新版先确认源文件存在，再编译并检查两种运行方式的输出。官方发布对照中，这道题的通过率提高了 **84.3 个百分点**。

## 03　SQL 结果完全正确，慢 1 毫秒也会失败吗？

[query-optimize](https://github.com/harbor-framework/terminal-bench-2-1/blob/main/tasks/query-optimize/instruction.md) 给 Agent 一份 SQLite 词库和一条很慢的查询。任务要求保留原始输出，不修改数据库，把优化后的单条查询保存到 `/app/sol.sql`。

[任务配置](https://github.com/harbor-framework/terminal-bench-2-1/blob/main/tasks/query-optimize/task.toml)给 Agent 900 秒，给验证器 1,800 秒。前者限制做题时间，后者供测试程序检查结果和计时。SQL 本身的速度还要另算。

### 六项测试分别检查什么？

| 检查项 | 通过条件 |
| :--- | :--- |
| 参考结果 | 参考查询与原查询返回相同结果 |
| 数据库完整性 | 数据库文件的校验值没有变化 |
| 运行性能 | 提交查询的耗时中位数不超过参考查询的 1.05 倍 |
| 输出一致性 | 列名、列顺序、行数和逐行内容一致 |
| 查询格式 | 只有一条合法查询，以分号结束 |
| 查询长度 | 不超过 2,000 个字符 |

验证器先预热，再交替改变两条查询的执行顺序，各计时 5 次。假设参考查询的中位数是 100 毫秒，其余检查全部通过。

| 提交查询的耗时中位数 | 通过项数 | 最终奖励 |
| ---: | ---: | ---: |
| 80 毫秒 | 6 / 6 | 1 |
| 105 毫秒 | 6 / 6 | 1 |
| 106 毫秒 | 5 / 6 | 0 |

这组耗时是教学示例。[验证入口](https://github.com/harbor-framework/terminal-bench-2-1/blob/main/tasks/query-optimize/tests/test.sh)根据 pytest 的退出状态，把 1 或 0 写入 `/logs/verifier/reward.txt`。通过了五项也没有部分分。

## 04　还是 89 道题，为什么版本一换，成绩就变了？

2026 年 5 月 6 日发布的 2.1 修订了 28 道任务，主要处理外部依赖变化、资源预算不匹配，以及题面与测试要求不一致的问题。下面节选自[官方发布对照](https://www.tbench.ai/news/terminal-bench-2-1)。

| 模型 | Agent 框架 | 2.0 | 2.1 | 变化（百分点） |
| :--- | :--- | ---: | ---: | ---: |
| Opus 4.6 | Claude Code | 58.0% | 70.1% | +12.1 |
| Opus 4.6 | Terminus 2 | 62.9% | 63.8% | +0.9 |
| GPT-5.3-Codex | Codex CLI | 73.3% | 79.1% | +5.8 |
| GPT-5.3-Codex | Terminus 2 | 64.7% | 68.5% | +3.8 |
| GPT-5.4 mini | Terminus 2 | 37.8% | 36.9% | −0.9 |

14 组组合里，12 组提高，2 组下降。固定版本再看，GPT-5.3-Codex 在 2.1 上搭配两种框架相差 10.6 个百分点。这个差值描述的是两套系统的表现，不能仅凭总分判断工具、提示词、预算和运行波动分别影响了多少。

## 05　做 Coding Agent 实验，拿到一个 0 先查什么？

| 轨迹里看到了什么？ | 下一步查什么？ |
| :--- | :--- |
| 两种运行方式都输出正确，目录检查失败 | 对照用户指令和验证器断言，确认是否误拒了合理产物 |
| SQL 结果一致，耗时刚好越过阈值 | 看执行计划、计时分布和环境波动 |
| 测试依赖安装超时，pytest 没有启动 | 确认有没有有效测试报告和奖励文件，单独记录环境异常 |

我会同时保留任务版本、环境状态、操作轨迹、分项测试结果和最终奖励。回到开头，如果把目录检查的误判直接当作学习信号，Agent 可能学到少做一次编译验证。

## 资料与复算方法

[2.1 发布报告](https://www.tbench.ai/news/terminal-bench-2-1) · [官方任务清单](https://github.com/harbor-framework/terminal-bench-2-1/blob/main/tasks/dataset.toml) · [修订 PR #53](https://github.com/harbor-framework/terminal-bench-2/pull/53) · [SQL 测试源码](https://github.com/harbor-framework/terminal-bench-2-1/blob/main/tasks/query-optimize/tests/test_outputs.py) · [榜单提交要求](https://github.com/harbor-framework/terminal-bench-2-1#submitting-to-the-leaderboard)

- **修订数量**。仓库 README 和早期 PR 提到 26 道，正式发布报告逐项列出了 28 道。本文按正式发布报告统计。
- **数据库类型**。发布说明中的数据库示例与实际任务文件有出入。本文以 2.1 题面和测试代码共同指定的 SQLite 为准。
- **成绩口径**。交互图使用发布时的历史结果，以展示到小数点后一位的成绩相减，可能与官方差值相差 0.1 个百分点。页面没有重新运行模型。
- **两种重复试验**。SQL 的 5 次计时发生在同一次交卷后。榜单要求每道题至少独立运行 Agent 5 次，89 道题合计至少 445 次任务尝试。
