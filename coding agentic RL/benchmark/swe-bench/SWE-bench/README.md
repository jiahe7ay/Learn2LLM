# SWE-bench · 修好一个网址，要过几道测试？

[**下载交互版 HTML**](https://github.com/jiahe7ay/Learn2LLM/raw/refs/heads/main/coding%20agentic%20RL/benchmark/swe-bench/SWE-bench/swe-bench.html) · [HTML 源码](./swe-bench.html) · [论文 PDF](./SWE-bench.pdf) · [🏆 Full 排行榜](#swe-bench-full-排行榜) · [原版数据集](https://huggingface.co/datasets/princeton-nlp/SWE-bench)

SWE-bench 给模型一份修复前的代码仓库和一段问题描述，要求它提交代码补丁。评测器运行测试，判断补丁有没有解决问题、有没有破坏原有功能。

这篇笔记用 Django 的一道真题，讲清楚 **一条需求怎样变成一道题，一份补丁怎样拿到 1 分**。

> 下载 HTML 后用浏览器打开，可以自己输入文章标题，对比修复前后的网址，也可以逐项切换测试结果，看看得分怎么变。

## 01　文章标题变成网址，多出来的符号怎么办？

写博客时，Django 的 `slugify()` 能把标题 `Hello World` 转成网址里的一段文本 `hello-world`。用户在 [工单 #28694](https://code.djangoproject.com/ticket/28694) 中提出，希望它也能去掉标题两端多余的短横线和下划线。

| 文章标题 | 修复前 | 修复后 |
| :--- | :--- | :--- |
| `___This is a test ---` | `___this-is-a-test-` | `this-is-a-test` |
| `Hello, World!` | `hello-world` | `hello-world` |
| `__hello_world---` | `__hello_world-` | `hello_world` |

最后一行最容易被忽略。如果直接删掉所有下划线，`hello_world` 就会变成 `helloworld`。用户只想清理两端。

开发者在 [PR #12983](https://github.com/django/django/pull/12983/files) 中改了 `django/utils/text.py` 的两行代码。

```diff
- value = re.sub(r'[^\w\s-]', '', value.lower()).strip()
- return re.sub(r'[-\s]+', '-', value)
+ value = re.sub(r'[^\w\s-]', '', value.lower())
+ return re.sub(r'[-\s]+', '-', value).strip('-_')
```

为什么把 `.strip('-_')` 放到最后？试试 `_ -hello _-`。如果先清理两端，遇到空格就会停下，接着空格又被转成短横线。先把连续空格和短横线合并，再清理两端，结果才是 `hello`。

## 02　93,139 个 PR，怎样筛出 2,294 道题？

| 阶段 | 12 个 Python 仓库合计 | 其中 Django |
| :--- | ---: | ---: |
| 抓取 PR | 93,139 | 16,914 |
| 按属性筛选，转换成候选题 | 11,407 | 2,880 |
| 执行验证，保留可评测的题目 | **2,294** | **850** |

数据见论文 [§2.1 图 2](https://arxiv.org/pdf/2310.06770v3#page=2) 和 [附录 A.3 表 10](https://arxiv.org/pdf/2310.06770v3#page=20)。表中只统计各阶段的保留数量，无法据此推算有多少题因安装失败被淘汰。

### 初筛看什么？

1. **PR 已合并。** 只关闭、没合入的提案会被排除。
2. **能找到它解决的问题。** 论文描述的通用方法是扫描 PR 标题、正文和提交信息，查找 `fixes #24` 等引用。Django 这道题的原始需求保存在自己的工单系统里。
3. **改动涉及测试文件。** 用路径中的 `test`、`testing` 等关键词初筛。即使只改了测试文件里的注释，也可能命中，所以还得实际执行。

通过初筛后，研究者按文件路径拆分 PR。以 [`django__django-12983`](https://github.com/SWE-bench/swe-bench-tasks/blob/3d07b464b7b311a0cbfb5ed5b2d8a3b96f84a33d/tasks/django__django-12983/task.yaml) 为例，编号末尾取自修复 PR，原始工单号是 28694。

| 字段 | 这道题里放了什么 |
| :--- | :--- |
| `base_commit` | 修复前的仓库版本 [`3bc4240d`](https://github.com/django/django/tree/3bc4240d979812bd11365ede04c028ea13fdc8c6) |
| `problem_statement` | 工单中的需求、示例输入、实际输出和期望结果 |
| [`test_patch`](https://github.com/SWE-bench/swe-bench-tasks/blob/3d07b464b7b311a0cbfb5ed5b2d8a3b96f84a33d/tasks/django__django-12983/test.patch) | 在 `tests/utils_tests/test_text.py` 中补充 7 组输入和预期输出 |
| [`patch`](https://github.com/SWE-bench/swe-bench-tasks/blob/3d07b464b7b311a0cbfb5ed5b2d8a3b96f84a33d/tasks/django__django-12983/gold.patch) | 开发者对 `slugify()` 的参考修复，也称 gold patch |

原文对照 · [附录 A.1，选仓和初筛](https://arxiv.org/pdf/2310.06770v3#page=16) · [图 7 和表 9，任务字段](https://arxiv.org/pdf/2310.06770v3#page=17) · [附录 A.2，拆分补丁](https://arxiv.org/pdf/2310.06770v3#page=18)

### 怎样确认旧代码能运行，测试也确实能抓住问题？

原论文按仓库和发布版本分组，参考每组最新候选题的源码、README 和 CONTRIBUTING，确定 Python 版本、依赖与安装命令，创建 Conda 环境。每道题仍要单独检出、安装和验证。

| 论文步骤 | 操作 | 观察结果 |
| :--- | :--- | :--- |
| (a)–(b) | 清理上一题的改动，检出 `base_commit`，安装旧代码 | 确认项目能安装 |
| (c)–(d) | **只加测试补丁**，运行它涉及的测试文件，包括文件中原有的用例 | 保存修复前的 `log_pre` |
| (e)–(f) | **保留测试，再加参考修复**，重跑同一条命令 | 保存修复后的 `log_post` |

如果断言期望得到 `strip-mixed-value`，实际却得到 `__strip-mixed-value-`，说明测试跑到了断言，成功暴露了问题。依赖安装失败、补丁无法应用或运行中断则会让两次结果无法比较，这类候选题会被淘汰。

作者还会剔除修复前日志中出现 `ImportError` 或 `AttributeError` 的候选题。例如，测试直接导入了参考修复新建的函数，题面却没交代函数名，模型就可能被迫猜名字。

最后，按**同一个测试名**核对两份日志。前面的检查都通过后，至少要有一项从失败变为通过，才能证明这批测试可以识别修复带来的变化。

| 修复前 → 参考修复后 | 分组 | 含义 |
| :--- | :--- | :--- |
| 失败 → 通过 | `FAIL_TO_PASS` | 能抓住原问题，也能验证修复 |
| 通过 → 通过 | `PASS_TO_PASS` | 检查原本正常的行为是否保留 |
| 失败 → 失败 | `FAIL_TO_FAIL` | 参考修复后仍失败 |
| 通过 → 失败 | `PASS_TO_FAIL` | 原本通过，参考修复后失败 |

原文对照 · [附录 A.3，环境、执行步骤与日志检查](https://arxiv.org/pdf/2310.06770v3#page=19) · [测试分组与结果缓存](https://arxiv.org/pdf/2310.06770v3#page=20)

## 03　新增了 7 组输入，为什么只记 1 项修复？

把 PR 新增的 7 组输入逐一交给修复前后的函数，旧版有 4 组不符合预期，修复后全部符合。开发者把这 7 组数据加进了同一个 [`test_slugify` 测试方法](https://github.com/django/django/blob/3bc4240d979812bd11365ede04c028ea13fdc8c6/tests/utils_tests/test_text.py#L190-L204) 里，循环检查每组结果。只要一次断言失败，整个方法就失败。

<details>
<summary>展开查看 7 组输入的逐组对比</summary>

| 输入 | 修复前 | 修复后 |
| :--- | :---: | :---: |
| `" multiple---dash and  space "` | 通过 | 通过 |
| `"\t whitespace-in-value \n"` | 通过 | 通过 |
| `"underscore_in-value"` | 通过 | 通过 |
| `"__strip__underscore-value___"` | ❌ 失败 | 通过 |
| `"--strip-dash-value---"` | ❌ 失败 | 通过 |
| `"__strip-mixed-value---"` | ❌ 失败 | 通过 |
| `"_ -strip-mixed-value _-"` | ❌ 失败 | 通过 |

这里对比的是单独运行新旧函数的结果。引号标出字符串边界，`\t` 代表制表符，`\n` 代表换行。

</details>

[官方清单](https://github.com/SWE-bench/swe-bench-tasks/blob/3d07b464b7b311a0cbfb5ed5b2d8a3b96f84a33d/tasks/django__django-12983/tests.json) 按测试方法记录结果，所以只有 **1 项** `FAIL_TO_PASS`，就是 `test_slugify`。另有 **15 项** `PASS_TO_PASS`，包括检查文本换行的 `test_wrap`。

模型解题时能看到旧仓库和问题描述，自己提交 `model_patch`。评测器已保存两组测试名，无需再把参考修复应用到模型的代码上。

这道题的 [Docker 评测脚本](https://github.com/SWE-bench/swe-bench-tasks/blob/3d07b464b7b311a0cbfb5ed5b2d8a3b96f84a33d/tasks/django__django-12983/eval.sh) 会在应用模型补丁后恢复指定的测试文件，加入评测用例，再运行下面的命令。

```bash
./tests/runtests.py --verbosity 2 --settings=test_sqlite --parallel 1 utils_tests.test_text
```

## 04　16 项测试过了 15 项，能拿分吗？

**这道题得 0 分。** 假设补丁成功应用，测试都正常执行，每项只有通过和失败两种结果。下面是三种判分示例。

| 模型补丁的表现 | 缺陷测试 | 回归测试 | 本题得分 |
| :--- | ---: | ---: | ---: |
| 只清理短横线，漏掉下划线 | 0 / 1 | 15 / 15 | 0 |
| 修好网址，却破坏了文本换行 | 1 / 1 | 14 / 15 | 0 |
| 修好网址，原有功能也正常 | 1 / 1 | 15 / 15 | **1** |

SWE-bench 按题统计解决率。**% Resolved = 完全解决的题数 ÷ 评测总题数 × 100%**。例如，如果原版 2,294 道题中有 1,147 道完全解决，解决率就是 50%。

### SWE-bench Full 排行榜

**原版 2,294 题** · [官方 Full 榜](https://www.swebench.com/#test) · [榜单数据快照](https://github.com/SWE-bench/swe-bench.github.io/blob/3e09d1e57cdad5ac3aa2ff55bd38786d2e08ce4e/data/leaderboards.json) · [逐题结果](https://github.com/SWE-bench/experiments/tree/main/evaluation/test)

2026-12-29 核对时，Full 榜共收录 24 条提交，最近一条日期为 **2025-12-19**。下表按官方解决率降序排列，不含 Verified、Lite 或 Pro。不同提交的 Agent、工具和尝试次数可能不同，分数反映整套系统的表现。

**文中的 Django 题有多难？** 前 10 名中有 9 个系统解决了它，全部 24 条提交中有 14 条解决。表中「本题」一栏的 ✓ 表示 `django__django-12983` 出现在该次提交的 `resolved` 列表中，— 表示未列入。

| 排名 | Agent / 方法 | 基础模型 | 解决率 | 本题 | 提交日期 |
| ---: | :--- | :--- | ---: | :---: | :--- |
| 1 | [Sonar Foundation Agent](https://github.com/SWE-bench/experiments/tree/main/evaluation/test/20251219_sonar-foundation-agent_claude-opus-4-5) | Claude Opus 4.5 | **52.62%** | ✓ | 2025-12-19 |
| 2 | [Salesforce SAGE（bash-only）](https://github.com/SWE-bench/experiments/tree/main/evaluation/test/20251027_salesforce_SAGE) | Claude Sonnet 4.5 + GPT-5 | **44.25%** | ✓ | 2025-10-27 |
| 3 | [Atlassian Rovo Dev](https://github.com/SWE-bench/experiments/tree/main/evaluation/test/20250605_atlassian-rovo-dev) | 未披露 | **41.98%** | ✓ | 2025-06-05 |
| 4 | [Amazon Q Developer Agent v20250405-dev](https://github.com/SWE-bench/experiments/tree/main/evaluation/test/20250522_amazon-q-developer-agent-20250405-dev) | 未披露 | **37.10%** | ✓ | 2025-05-22 |
| 5 | [SWE-agent 1.0](https://github.com/SWE-bench/experiments/tree/main/evaluation/test/20250227_sweagent-claude-3-7-20250219) | Claude 3.7 Sonnet | **33.83%** | ✓ | 2025-02-27 |
| 6 | [Amazon Q Developer Agent v20241202-dev](https://github.com/SWE-bench/experiments/tree/main/evaluation/test/20250131_amazon-q-developer-agent-20241202-dev) | 未披露 | **29.99%** | — | 2025-01-31 |
| 7 | [OpenHands + CodeAct v2.1](https://github.com/SWE-bench/experiments/tree/main/evaluation/test/20241103_OpenHands-CodeAct-2.1-sonnet-20241022) | Claude 3.5 Sonnet (20241022) | **29.38%** | ✓ | 2024-11-03 |
| 8 | [AutoCodeRover v2.0](https://github.com/SWE-bench/experiments/tree/main/evaluation/test/20241121_autocoderover-v2.0-claude-3-5-sonnet-20241022) | Claude 3.5 Sonnet (20241022) | **24.89%** | ✓ | 2024-11-21 |
| 9 | [Honeycomb](https://github.com/SWE-bench/experiments/tree/main/evaluation/test/20240820_honeycomb) | 未披露 | **22.06%** | ✓ | 2024-08-20 |
| 10 | [Amazon Q Developer Agent v20240719-dev](https://github.com/SWE-bench/experiments/tree/main/evaluation/test/20240721_amazon-q-developer-agent-20240719-dev) | 未披露 | **19.75%** | ✓ | 2024-07-21 |

<details>
<summary>展开查看其余 14 条提交</summary>

| 排名 | Agent / 方法 | 基础模型 | 解决率 | 本题 | 提交日期 |
| ---: | :--- | :--- | ---: | :---: | :--- |
| 11 | [Factory Code Droid](https://github.com/SWE-bench/experiments/tree/main/evaluation/test/20240617_factory_code_droid) | 未披露 | **19.27%** | — | 2024-06-17 |
| 12 | [AutoCodeRover v20240620](https://github.com/SWE-bench/experiments/tree/main/evaluation/test/20240628_autocoderover-v20240620) | GPT-4o | **18.83%** | ✓ | 2024-06-28 |
| 13 | [SWE-agent](https://github.com/SWE-bench/experiments/tree/main/evaluation/test/20240620_sweagent_claude3.5sonnet) | Claude 3.5 Sonnet | **18.13%** | — | 2024-06-20 |
| 14 | [AppMap Navie](https://github.com/SWE-bench/experiments/tree/main/evaluation/test/20240615_appmap-navie_gpt4o) | GPT-4o | **14.60%** | ✓ | 2024-06-15 |
| 15 | [Amazon Q Developer Agent v20240430-dev](https://github.com/SWE-bench/experiments/tree/main/evaluation/test/20240509_amazon-q-developer-agent-20240430-dev) | 未披露 | **13.82%** | ✓ | 2024-05-09 |
| 16 | [SWE-agent](https://github.com/SWE-bench/experiments/tree/main/evaluation/test/20240402_sweagent_gpt4) | GPT-4 (1106) | **12.47%** | ✓ | 2024-04-02 |
| 17 | [SWE-agent](https://github.com/SWE-bench/experiments/tree/main/evaluation/test/20240728_sweagent_gpt4o) | GPT-4o | **11.99%** | ✓ | 2024-07-28 |
| 18 | [SWE-agent](https://github.com/SWE-bench/experiments/tree/main/evaluation/test/20240402_sweagent_claude3opus) | Claude 3 Opus | **10.51%** | — | 2024-04-02 |
| 19 | [RAG baseline](https://github.com/SWE-bench/experiments/tree/main/evaluation/test/20240402_rag_claude3opus) | Claude 3 Opus | **3.79%** | — | 2024-04-02 |
| 20 | [RAG baseline](https://github.com/SWE-bench/experiments/tree/main/evaluation/test/20231010_rag_claude2) | Claude 2 | **1.96%** | — | 2023-10-10 |
| 21 | [RAG baseline](https://github.com/SWE-bench/experiments/tree/main/evaluation/test/20240402_rag_gpt4) | GPT-4 (1106) | **1.31%** | — | 2024-04-02 |
| 22 | [RAG baseline](https://github.com/SWE-bench/experiments/tree/main/evaluation/test/20231010_rag_swellama13b) | SWE-Llama 13B | **0.70%** | — | 2023-10-10 |
| 22 | [RAG baseline](https://github.com/SWE-bench/experiments/tree/main/evaluation/test/20231010_rag_swellama7b) | SWE-Llama 7B | **0.70%** | — | 2023-10-10 |
| 24 | [RAG baseline](https://github.com/SWE-bench/experiments/tree/main/evaluation/test/20231010_rag_gpt35) | GPT-3.5 | **0.17%** | — | 2023-10-10 |

第 18 名的[原始结果](https://github.com/SWE-bench/experiments/blob/main/evaluation/test/20240402_sweagent_claude3opus/results/results.json)中，`resolved` 有 241 条记录，去重后为 213 个题号。表中保留官网公布的 10.51%，本题一栏只检查题号是否出现。

</details>

## 05　相同的 0 分，训练时该怎么看？

一个 Agent 找错了文件，另一个找到了 `slugify()`，却只写了 `.strip('-')`。两者的最终奖励都是 0，但前者需要改进定位，后者需要补上遗漏的输入情况。

做 Agentic RL 实验时，我会在独立训练集上分别记录文件定位、补丁应用、缺陷测试和回归测试的结果，再回看 Agent 有没有主动试过下划线、混合空格和中间分隔符。这些记录用于诊断训练过程，榜单仍按整题解决率计分。

## 论文与源码

[**论文 PDF**](./SWE-bench.pdf) · [arXiv 原文](https://arxiv.org/abs/2310.06770v3) · [评测代码](https://github.com/SWE-bench/SWE-bench)

**SWE-bench: Can Language Models Resolve Real-World GitHub Issues?**

Carlos E. Jimenez、John Yang 等，ICLR 2024。收录的是 [arXiv v3](https://arxiv.org/pdf/2310.06770v3)（52 页），原文未改动，采用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 许可。

[执行流程](https://github.com/SWE-bench/SWE-bench/blob/02e7a74ffd0b707aab73d203fe87bdc7c76afc8e/swebench/harness/run_evaluation.py) · [评分逻辑](https://github.com/SWE-bench/SWE-bench/blob/02e7a74ffd0b707aab73d203fe87bdc7c76afc8e/swebench/harness/grading.py) · [官方评测指南](https://www.swebench.com/SWE-bench/guides/evaluation/)
