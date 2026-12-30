# SWE-bench Pro · 和原版、Verified 差在哪？

[**下载交互版 HTML**](https://github.com/jiahe7ay/Learn2LLM/raw/refs/heads/main/coding%20agentic%20RL/benchmark/swe-bench/SWE-bench%20Pro/swe-bench-pro.html) · [HTML 源码](./swe-bench-pro.html) · [论文 PDF](./SWE-Bench-Pro.pdf) · [评测代码](https://github.com/scaleapi/SWE-bench_Pro-os) · [上一篇 · SWE-bench Verified](../SWE-bench%20Verified/README.md)

**Verified 从原版里挑题，Pro 换了一批仓库重新出题。** 工程师还要搭建运行环境，把代码提交里的需求整理成验收条件，再检查测试能否验证这些条件。三版都让 Agent 提交代码补丁，由自动化测试判分。

> 下载 HTML 后用浏览器打开，可以给论坛切换排序方式和每页条数，观察哪些帖子会消失。还可以比较参考补丁的大小，切换 Pro 公开集版本，模拟只完成部分需求时能拿几分。

## 01　三版分别给 Agent 什么任务？

| 对比项 | [SWE-bench 原版](../SWE-bench/README.md) | [Verified](../SWE-bench%20Verified/README.md) | Pro |
| :--- | :--- | :--- | :--- |
| 题目来源 | 12 个 Python 仓库中关联 Issue 的合并 PR | 从原版随机抽取 1,699 道候选题 | 从另外 41 个仓库的相邻代码提交中提取任务 |
| 题目规模 | 2,294 道 | 500 道 | 论文共 1,865 道，V2 公开集有 642 道 |
| 主要语言 | Python | Python | Python、Go、JavaScript、TypeScript |
| 人工参与 | 主要靠脚本筛选和运行测试 | 每题由 3 人独立审核需求和测试 | 搭环境、补充需求与接口说明、核查测试 |
| 模型输入 | 修复前的仓库和 Issue 描述 | 沿用原版输入 | 修改前的仓库、整理后的任务描述、验收要求，必要时附上接口说明 |

上一篇里，Pylint 的测试要求一个题面没提到的函数名。Pro 在出题时多做了一步，把影响验收的条件写进题面。条件写得更清楚，完成任务还要走多少步？来看一道真实的 JavaScript 题。

## 02　论坛要找最久没人回复的帖子，把列表倒过来就行吗？

[NodeBB 的这道题](https://github.com/scaleapi/SWE-bench_Pro-os/blob/main/v2/tasks/instance_NodeBB__NodeBB-05f2236193f407cf8e2072757fbd6bb170bc13f0-vf2cf3cbd463b7ad942381f1c6d077626485a1e9e/instruction.md)要求增加一个排序键 `old`，按最后一次回复的时间从早到晚排列。一个三年前发布、刚刚有人回复的帖子，应该排在后面。

假设四个帖子的最后回复都在同一天，原有的 `recent` 返回 D（18:00）、C（15:00）、B（11:00）、A（08:00）。现在要取最久没人回复的两个帖子。

| 做法 | 一次取完 4 条 | 第一页只取 2 条 |
| :--- | :--- | :--- |
| 先按最新回复取一页，再把这一页倒过来 | A、B、C、D | C、D ❌ |
| 先按最后回复时间升序排列，再取一页 | A、B、C、D | A、B ✅ |

如果先取了最新的两条，A 和 B 就已经被排除在外。后面再怎么调整顺序，也找不回它们。一次取完时，这个错误恰好看不出来。

### 一个排序键，为什么要改三个查询入口？

翻开[参考补丁](https://github.com/scaleapi/SWE-bench_Pro-os/blob/main/v2/tasks/instance_NodeBB__NodeBB-05f2236193f407cf8e2072757fbd6bb170bc13f0-vf2cf3cbd463b7ad942381f1c6d077626485a1e9e/solution/gold_patch.diff)，改动集中在 `src/topics/sorted.js` 这一个文件里。

| 入口 | 参考补丁怎样处理 `old` |
| :--- | :--- |
| 全站 | 复用 `topics:recent` 有序集合，从最早的一端读取 |
| 标签 | 将时间集合与标签集合求交集，改用正向查询 |
| 分类 | 选择分类对应的主题集合，按正向取值，保留置顶帖处理逻辑 |

最后还要按 `lastposttime` 升序比较，保留 `recent`、`posts`、`votes` 原有的行为，并遵守分页边界。只改最后的比较函数，解决不了前面取错候选集的问题。

## 03　Pro 的改动范围有多大？

| 每份参考补丁的平均改动 | 原版 | Pro 论文报告值 |
| :--- | ---: | ---: |
| 增删行数 | 32.8 行 | 107.4 行 |
| 涉及文件数 | 1.7 个 | 4.1 个 |

数据见[原版论文表 1](https://arxiv.org/pdf/2310.06770v3#page=4)和 [Pro 预印本第 2 页](https://arxiv.org/pdf/2509.16941#page=2)。这是两篇论文各自报告的均值，不能直接套到 Verified 或 Pro V2 上。

行数也不能直接换算成难度。NodeBB 这题只改了一个业务文件，Agent 却要追踪三个查询入口，弄清数据在哪一步被截断，再检查旧的排序方式是否仍然可用。

## 04　1,865、731、642，复现实验时看哪个数字？

[Pro 初版](https://labs.scale.com/leaderboard/swe_bench_pro_public_v2)有 41 个仓库，共 1,865 道题，分成三组。

| 初版拆分 | 仓库数 | 题数 | 用途 |
| :--- | ---: | ---: | :--- |
| 公开集 | 11 | 731 | 公开下载与复现 |
| 留出集 | 12 | 858 | 代码公开，题目留作内部评估 |
| 商业集 | 18 | 276 | 来自合作企业的私有代码库 |

复现公开评测时，先确认 [Hugging Face 数据集](https://huggingface.co/datasets/ScaleAI/SWE-bench_Pro)的配置。初版用 `v1`，共 731 道。V2 复核后剔除 89 道，默认配置 `default` 留下 **642 道**。`hard` 是其中的 51 道难题，已经计入这 642 道。

### 为什么交了补丁还要换个环境再跑一次？

假设 Agent 改了本地依赖缓存，测试通过了。换一台机器，只拿它提交的代码，还能跑通吗？

[V2 固定评测流程](https://github.com/scaleapi/SWE-bench_Pro-os/blob/main/v2/README.md)给每题 50 分钟，答题时仅允许访问模型端点，并关闭网页工具。结束后，评测框架保存 `git diff`，在干净的环境中重新应用补丁并运行测试，以复评结果为准。

发布前，官方用参考补丁跑通了 642 道题，空补丁通过了 0 道。那只完成一部分需求的补丁呢？

## 05　一个目标测试，能检查三个入口吗？

在 NodeBB 这题的[评分配置](https://github.com/scaleapi/SWE-bench_Pro-os/blob/main/v2/tasks/instance_NodeBB__NodeBB-05f2236193f407cf8e2072757fbd6bb170bc13f0-vf2cf3cbd463b7ad942381f1c6d077626485a1e9e/tests/config.json)里，能数出 1 项 `FAIL_TO_PASS` 和 172 项 `PASS_TO_PASS`。再读[测试补丁](https://github.com/scaleapi/SWE-bench_Pro-os/blob/main/v2/tasks/instance_NodeBB__NodeBB-05f2236193f407cf8e2072757fbd6bb170bc13f0-vf2cf3cbd463b7ad942381f1c6d077626485a1e9e/tests/test_patch.patch)，唯一的目标测试在同一分类下创建两个主题，按 `old` 查询，设置 `stop: -1` 一次取完，再检查两个标题的顺序。

这条用例直接检查了分类页的全量排序。它没有单独验证全站、标签和只取第一页的结果。**如果分类用例和 172 项回归测试全部通过，即使另一个入口仍有遗漏，按这份配置也能拿到 1 分。** 这是根据评分条件做的推演，交互版没有运行真实仓库。

上一篇 Pylint 的例子提醒我们，测试可能误拒行为正确的补丁。NodeBB 则提醒我们，测试也可能漏掉题面里的要求。

如果用这样的反馈训练 Agent，我会单独记录官方分数，再给开发集补上分页检查。造四个最后回复时间不同的帖子，分别从全站、标签和分类取最早两条。看到整页正确、分页错误，就回到取数据的那一步查原因。

## 论文与源码

[**论文 PDF**](./SWE-Bench-Pro.pdf) · [PMLR 原文](https://proceedings.mlr.press/v306/deng26f.html) · [评测代码](https://github.com/scaleapi/SWE-bench_Pro-os)

**SWE-Bench Pro: Can AI Agents Solve Long-Horizon Software Engineering Tasks?**

Xiang Deng、Jeff Da 等，ICML 2026，PMLR 第 306 卷。收录的是正式发表版（18 页），原文未改动，采用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 许可。

如需复现新版公开测试集的结果，请另读 Scale AI 的 [V2 更新说明](https://labs.scale.com/leaderboard/swe_bench_pro_public_v2)。
