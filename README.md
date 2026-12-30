<h1 align="center">📚 Learn2LLM</h1>

<p align="center">我的大模型学习笔记，记录读论文、看源码和做实验时的思考。</p>

| 学习方向 | 关注主题 |
| :--- | :--- |
| 🤖 **Coding Agentic RL** | 代码智能体 · 强化学习 · 训练环境 · 奖励设计 |
| 🏗️ **训练框架 Infra 解析** | 框架源码 · 分布式训练 · 资源调度 · 训练与推理协同 |
| ⚡ **大模型推理** | 推理引擎 · KV Cache · 请求调度 · 性能优化 |
| 🧩 **大模型基础** | Transformer · 注意力机制 · 预训练 · 后训练 |

## 📝 技术笔记

**[SWE-bench · 修好一个网址，要过几道测试？](./coding%20agentic%20RL/benchmark/swe-bench/SWE-bench/README.md)**　[下载交互版 HTML](https://github.com/jiahe7ay/Learn2LLM/raw/refs/heads/main/coding%20agentic%20RL/benchmark/swe-bench/SWE-bench/swe-bench.html)

从 Django 的 `slugify()` 出发，看看 93,139 个 PR 怎样筛成 2,294 道题，以及为什么 16 项测试通过了 15 项，补丁仍然得 0 分。

**[SWE-bench Verified · 和原版有什么区别？](./coding%20agentic%20RL/benchmark/swe-bench/SWE-bench%20Verified/README.md)**　[下载交互版 HTML](https://github.com/jiahe7ay/Learn2LLM/raw/refs/heads/main/coding%20agentic%20RL/benchmark/swe-bench/SWE-bench%20Verified/swe-bench-verified.html)

从 Pylint 的一个函数名出发，看看 1,699 道候选题怎样选出 500 道，以及为什么三个人审过的题，仍可能把正确的补丁判成 0 分。

**[SWE-bench Pro · 和原版、Verified 差在哪？](./coding%20agentic%20RL/benchmark/swe-bench/SWE-bench%20Pro/README.md)**　[下载交互版 HTML](https://github.com/jiahe7ay/Learn2LLM/raw/refs/heads/main/coding%20agentic%20RL/benchmark/swe-bench/SWE-bench%20Pro/swe-bench-pro.html)

从 NodeBB 论坛的排序功能出发，看看 Pro 怎样重新出题，以及为什么先取一页再倒序，可能通过测试却漏掉最久没人回复的帖子。

**[SWE-bench Lite · 300 道题里，有多少也在 Verified？](./coding%20agentic%20RL/benchmark/swe-bench/SWE-bench%20Lite/README.md)**　[下载交互版 HTML](https://github.com/jiahe7ay/Learn2LLM/raw/refs/heads/main/coding%20agentic%20RL/benchmark/swe-bench/SWE-bench%20Lite/swe-bench-lite.html)

回到 Django 的 `slugify()`，看看同一道题为什么进了 Lite 却没进 Verified，再看看只比较两版共有的 93 道题时，成绩会怎么变。

**[SWE-bench Multilingual · Pro 也有多种语言，区别在哪？](./coding%20agentic%20RL/benchmark/swe-bench/SWE-bench%20Multilingual/README.md)**　[下载交互版 HTML](https://github.com/jiahe7ay/Learn2LLM/raw/refs/heads/main/coding%20agentic%20RL/benchmark/swe-bench/SWE-bench%20Multilingual/swe-bench-multilingual.html)

从 Apache Druid 的 `pow` 运算出发，看看交换底数和指数为什么会影响缓存，再对照 Pro 的论坛排序题，比较两版怎样考查 Agent 的工程能力。

**[Terminal-Bench 2.1 · 程序跑对了，为什么还得 0 分？](./coding%20agentic%20RL/benchmark/terminal-bench/2.1/README.md)**　[下载交互版 HTML](https://github.com/jiahe7ay/Learn2LLM/raw/refs/heads/main/coding%20agentic%20RL/benchmark/terminal-bench/2.1/terminal-bench-2.1.html)

从编译后多出来的 `cmain` 文件出发，看看 2.1 怎样修正旧版误判，再用一道 SQLite 优化题试试，为什么只慢 1 毫秒就可能从 1 分变成 0 分。

**[Terminal-Bench 4.1 · 和 2.1 比，交卷后发生了什么？](./coding%20agentic%20RL/benchmark/terminal-bench/4.1/README.md)**　[下载交互版 HTML](https://github.com/jiahe7ay/Learn2LLM/raw/refs/heads/main/coding%20agentic%20RL/benchmark/terminal-bench/4.1/terminal-bench-4.1.html)

从一块少打了一个孔的底板出发，看看为什么交了 3D 零件文件还要再跑脚本，以及 4.1 怎样用 4.0 保存的答卷重新评分。
