# SWE-bench Lite · 300 道题里，有多少也在 Verified？

[**下载交互版 HTML**](https://github.com/jiahe7ay/Learn2LLM/raw/refs/heads/main/coding%20agentic%20RL/benchmark/swe-bench/SWE-bench%20Lite/swe-bench-lite.html) · [HTML 源码](./swe-bench-lite.html) · [官方说明](https://www.swebench.com/lite.html) · [筛选代码](https://github.com/SWE-bench/SWE-bench/tree/main/swebench/collect/make_lite) · [上一篇 · SWE-bench Pro](../SWE-bench%20Pro/README.md)

**Lite 和 Verified 共有 93 道题。** 两版都从原版的 2,294 道测试题里选题。Lite 用脚本找出描述相对独立、改动集中的任务，方便快速试验。Verified 请开发者逐题判断，需求能否读懂，测试会不会误判。

> 下载 HTML 后用浏览器打开，可以切换选题规则，查询两版去重后的 707 个题号，还可以把同一套方法的两份成绩单切换到共同的 93 道题上比较。

## 01　Lite 和 Verified 分别怎么选题？

| 对比项 | [Lite](https://www.swebench.com/lite.html) | [Verified](../SWE-bench%20Verified/README.md) |
| :--- | :--- | :--- |
| 发布时间 | 2024 年 3 月 | 2024 年 8 月 |
| 主要目标 | 减少评测开销，缩短实验周期 | 减少需求含糊、测试不公平带来的误判 |
| 筛选方法 | 脚本检查题面、参考补丁和测试，再抽样 | 抽取 1,699 道题，93 位开发者参与，每题 3 人独立审核 |
| 改动范围 | 参考补丁只改 1 个已有文件，最多 3 个改动块 | 没有沿用 Lite 的单文件和改动块限制 |
| 测试集规模 | 300 道，另有 23 道开发题 | 500 道 |

两版都给 Agent 一段问题描述和修改前的代码仓库。提交补丁后，目标测试要从失败变成通过，指定的回归测试也要继续通过。Verified 的人工审核发生在选题阶段。

### 只改一个文件，能进 Lite 吗？

还得看改动分散在几处。打开统一格式的 diff，每个以 `@@` 标出的连续改动区域叫一个 hunk。改了同一文件的 4 个独立改动块，仍会被筛掉。

脚本还会检查题面是否太短、是否依赖图片或外部链接，以及测试是否匹配特定的报错文案。通过后还要抽样。**单文件和改动块限制约束的是出题时的参考补丁，评测时仍看 Agent 提交的代码能否通过测试。**

## 02　同一道网址题，为什么进了 Lite，却没进 Verified？

回到[第一篇的 Django 案例](../SWE-bench/README.md)。用户希望 `slugify()` 去掉网址片段两端多余的短横线和下划线，把 `__hello_world---` 变成 `hello_world`，保留中间的下划线。

看 [PR #12983](https://github.com/django/django/pull/12983/files)，业务代码只改了 `django/utils/text.py` 中的一处。再看新增的测试，其中一组输入是 `" multiple---dash and  space "`，期望输出为 `multiple-dash-and-space`。这条用例还检查了内部连续短横线和空格的处理。

在[公开标注结果](https://cdn.openai.com/introducing-swe-bench-verified/swe-bench-annotation-results.zip)中搜索 `django__django-12983`，能找到三位开发者的评分。

| 问题的严重程度 | 甲 | 乙 | 丙 | 最高分 |
| :--- | ---: | ---: | ---: | ---: |
| 需求不明确 | 0 | 1 | 1 | 1 |
| 测试可能误拒正确解 | 2 | 3 | 2 | 3 |

任意一人给出 2 或 3 分，就会触发剔除。第二项里三个人都给到了门槛。给出 3 分的审核者担心，测试覆盖的行为超出了这次需求明确提出的范围。

维护项目时，检查旧行为是否保持很有价值。把它做成一道题时，还得追问，开发者能否根据题面和现有代码推断这些要求？评分记录反映的是误判风险，不能据此断定某个正确补丁已经被误拒。

## 03　没进入 Verified 的 207 道 Lite 题，去了哪里？

把 Lite 的 300 个题号和 Verified 的 1,699 条汇总标注对齐，能找到 231 道。再检查审核结果和最终名单。

| Lite 题目的去向 | 题数 | 说明 |
| :--- | ---: | :--- |
| 进入 Verified | 93 | 通过审核并进入最终 500 题 |
| 审核时剔除 | 133 | 至少有一项触发剔除规则 |
| 通过但未入选 | 5 | 合格候选题多于最终名额 |
| 未进入审核样本 | 69 | 没有这轮审核记录，无法据此判断质量 |

例如 `django__django-11797` 通过审核，却没进入最后的 500 题。另一边，Verified 篇里的 `pylint-dev__pylint-4551` 只收录在 Verified 中。两版去重后共有 **207 + 93 + 407 = 707 道题**。

## 04　Lite 题少，得分一定更高吗？

看官方实验仓库中 2024 年 10 月的 Agentless 1.5 + GPT-4o 记录。先比较全卷，再把两份成绩单限制在同一批题号上。

| 统计范围 | Lite 记录 | Verified 记录 |
| :--- | ---: | ---: |
| 各自全卷 | 96 / 300（32.0%） | 194 / 500（38.8%） |
| 共同的 93 道题 | 49 / 93（52.7%） | 42 / 93（45.2%） |
| 各自独有的题 | 47 / 207（22.7%） | 152 / 407（37.3%） |

在共同的 93 道题里，两份记录都解出的有 40 道，只有 Lite 记录解出的有 9 道，只有 Verified 记录解出的有 2 道，另外 42 道都没解出。

这两份记录使用同一个方法名，但无法仅凭结果确认采样、环境和预算完全相同。这里复算的是历史结果，没有重新运行模型，也不能据此认定哪一版一定更容易。

## 05　做 Coding Agent 实验，先跑哪一版？

刚改完检索或工具调用流程，可以先用 Lite 的 23 道开发题排查问题。要比较需求经过人工审核后的解决率，可以固定模型、工具和预算跑 Verified，再对共同题号逐题分析。

如果用 Lite 的 300 道测试题训练，再用 Verified 评测，**有 93 道题直接重合，占 Verified 的 18.6%**。按题号去重后，还要排查相近补丁和同源工单。

## 资料与复算方法

[Lite 官方说明](https://www.swebench.com/lite.html) · [Verified 发布报告](https://openai.com/index/introducing-swe-bench-verified/) · [人工标注 ZIP](https://cdn.openai.com/introducing-swe-bench-verified/swe-bench-annotation-results.zip) · [Lite 数据集](https://huggingface.co/datasets/SWE-bench/SWE-bench_Lite) · [Verified 数据集](https://huggingface.co/datasets/SWE-bench/SWE-bench_Verified)

| 用途 | Lite | Verified |
| :--- | :--- | :--- |
| 核对题号 · RAG GPT-3.5 | [results.json](https://github.com/SWE-bench/experiments/blob/main/evaluation/lite/20231010_rag_gpt35/results/results.json) | [results.json](https://github.com/SWE-bench/experiments/blob/main/evaluation/verified/20231010_rag_gpt35/results/results.json) |
| 交叉验证 · RAG Claude 2 | [results.json](https://github.com/SWE-bench/experiments/blob/main/evaluation/lite/20231010_rag_claude2/results/results.json) | [results.json](https://github.com/SWE-bench/experiments/blob/main/evaluation/verified/20231010_rag_claude2/results/results.json) |
| 比较成绩 · Agentless 1.5 + GPT-4o | [results.json](https://github.com/SWE-bench/experiments/blob/main/evaluation/lite/20241028_agentless-1.5_gpt4o/results/results.json) | [results.json](https://github.com/SWE-bench/experiments/blob/main/evaluation/verified/20241028_agentless-1.5_gpt4o/results/results.json) |

分别对前两组记录里的 `generated` 和 `no_generation` 取并集。两次得到的 Lite 题号集合完全一致，Verified 也一样。按 `instance_id` 对两版求交集，得到 93 道共同题。开发题不计入。

再用 `ensembled_annotations_public.csv` 的 `filter_out` 核对筛选结果，用 `samples_with_3_annotations_public.csv` 查三人评分。得分表按第三组记录的 `resolved` 列表分组统计。
