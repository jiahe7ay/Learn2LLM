# SWE-bench Verified · 和原版有什么区别？

[**下载交互版 HTML**](https://github.com/jiahe7ay/Learn2LLM/raw/refs/heads/main/coding%20agentic%20RL/benchmark/swe-bench/SWE-bench%20Verified/swe-bench-verified.html) · [HTML 源码](./swe-bench-verified.html) · [官方报告](https://openai.com/index/introducing-swe-bench-verified/) · [研究论文 PDF](./SWE-bench-Verified-Study.pdf) · [上一篇 · SWE-bench](../SWE-bench/README.md)

SWE-bench Verified 是从原版 SWE-bench 测试集的 2,294 道题中，经人工审核和抽样选出的 500 道题。**开发者在模型答题前审核题目，模型提交补丁后，仍由自动化测试判分。**

> 下载 HTML 后用浏览器打开，可以切换两个补丁，观察测试在哪一步失败。还可以调整筛选条件，看看有多少道题能留下来，或比较模型只读 Issue 和多看一份文件目录时的表现。

## 01　哪些环节变了？

| 对比项 | SWE-bench 原版 | SWE-bench Verified |
| :--- | :--- | :--- |
| 题目来源 | 真实开源项目的 Issue 和对应的 PR | 从原版测试集中随机抽取 1,699 道候选题 |
| 筛选方式 | 主要通过自动化流程构造和验证任务 | 增加人工审核，93 位开发者参与，每题由 3 人独立评审 |
| 测试集规模 | 2,294 道 | 500 道 |
| 模型输入 | Issue 描述和修复前的代码仓库 | 同原版 |
| 模型输出 | 代码补丁 | 同原版 |
| 得分条件 | 目标测试转为通过，指定的回归测试继续通过 | 同原版 |

审核者要回答两个关键问题。读完 Issue，开发者知道该改什么吗？换一种正确的实现，测试还会放行吗？

## 02　类图画对了，为什么还得 0 分？

看一道入选 Verified 的真题 [pylint-dev__pylint-4551](https://github.com/pylint-dev/pylint/pull/4551)。给定参数 `a: str = None`，用户希望 pyreverse 生成的 UML 类图能显示 `a : String`。

假设两份补丁都画对了类图，区别只在于读取类型注解的辅助函数叫什么。测试文件加载时会执行下面的导入语句，这里只保留相关部分。

```python
from pylint.pyreverse.utils import get_annotation
```

| 补丁示意 | 类图输出 | 测试结果 |
| :--- | :--- | :--- |
| A 用 `read_type()`，没有定义 `get_annotation()` | `a : String` | 导入时报 `ImportError`，整题 0 分 |
| B 用 `get_annotation()` | `a : String` | 导入成功，还要继续跑后面的测试 |

用户说清了希望看到的类型，却没有指定辅助函数名。补丁 A 还没走到检查类图的断言，就被拦下了。这个导入冲突来自 [OpenAI 的评测复盘](https://openai.com/index/why-we-no-longer-evaluate-swe-bench-verified/)，两份补丁是为了演示原因而做的简化。

### 三位审核者当时怎么打分？

在[公开标注结果](https://cdn.openai.com/introducing-swe-bench-verified/swe-bench-annotation-results.zip)中搜索这道题的编号，可以找到三条个人记录。

| 问题的严重程度 | 甲 | 乙 | 丙 | 最高分 |
| :--- | ---: | ---: | ---: | ---: |
| 需求不明确 | 0 | 0 | 0 | 0 |
| 测试可能误拒正确解 | 0 | 0 | 1 | 1 |

这两项各按 0 到 3 分记录，任意一人给出 2 或 3 分就会触发剔除。这道题最高只有 1 分，也没有被标记为存在其他重大问题，因此通过了审核。

## 03　1,699 道候选题，怎样选出 500 道？

复算公开的 5,097 条个人标注和 1,699 条汇总记录，可以把审核和抽样分开看。

| 步骤 | 剩余题数 | 这一步做了什么 |
| :--- | ---: | :--- |
| 抽取候选题 | 1,699 | 从原版 2,294 道题中随机抽取 |
| 排除需求不明确的题 | 1,049 | 剔除 650 道 |
| 再排除测试可能误拒正确解的题 | 549 | 1,039 道被标记，其中 539 道已在上一步剔除 |
| 再排除其他重大问题 | 539 | 额外剔除 10 道 |
| 选出 Verified | 500 | 优先保留预计耗时 1–4 小时和超过 4 小时的题，再随机抽取其余题目补足 |

表里按顺序去重，方便看清每一步新增剔除多少题。**通过审核的有 539 道，最终入选的有 500 道。** 两者相差的 39 道也通过了质量审核。

## 04　复盘里的 59.4%，分母是多少？

2026 年，OpenAI 从 500 道题里挑出 o3 在 64 次独立尝试中没能稳定解决的 138 道题，交给工程师复核。**这 138 道题里，59.4% 存在实质性的测试或题面问题。** 这批题按模型表现选出，不能把这个比例直接套到全部 500 道题上。

- **测试限制了实现方式**。Pylint 的测试要求一个题面没提到的函数名。
- **测试扩大了任务范围**。[SymPy 的一个 PR](https://github.com/sympy/sympy/pull/18199) 同时处理三个问题，题面只描述了其中一个，测试却还检查另外的要求。

### 只读 Issue，能猜中要改的文件吗？

[Prathifkumar 等人的研究](./SWE-bench-Verified-Study.pdf)让模型在看不到源码的情况下预测文件路径。下表取自论文表 1 和表 3，统计 Claude 3.5 Sonnet 的预测清单覆盖全部目标文件的题目占比。

| 题集 | 只给 Issue | Issue 加文件目录 |
| :--- | ---: | ---: |
| SWE-bench Verified | 65% | 76% |
| BeetleBox | 12.2% | 21% |
| SWE-rebench（2025 年 1 月） | 17.43% | 43.12% |
| SWE-rebench（2025 年 9 月） | 12% | 28% |

这里的 65% 衡量文件定位。只要列全目标文件，即使多报了其他文件也可能命中。模型没有提交补丁。不同题集之间的差距值得追查训练数据重叠，但 Issue 里的路径提示、项目结构和预测清单长度也会影响结果。

## 05　用测试结果做奖励，遇到 0 分先看什么？

一个补丁没处理类型注解，另一个补丁画对了类图却导入失败。训练程序如果只拿到最终的 0 分，就看不出这两次失败的区别。

我会先看测试日志，区分环境启动、测试导入、行为断言和回归失败。再固定用户能看到的输出，只换内部函数名。如果得分跟着变，就回到 Issue 确认这个名字是不是公开接口的一部分。对这道 Pylint 题来说，最值得先检查的是生成的类图有没有保留类型。

## 官方技术报告

[**Introducing SWE-bench Verified**](https://openai.com/index/introducing-swe-bench-verified/) · [标注指南 PDF](https://cdn.openai.com/introducing-swe-bench-verified/swe-b-annotation-instructions.pdf) · [标注结果 ZIP](https://cdn.openai.com/introducing-swe-bench-verified/swe-bench-annotation-results.zip)

OpenAI 与 SWE-bench 团队于 2024 年 8 月 13 日发布了这份网页报告。93 位 Python 开发者参与审核，每道题由三人独立标注。团队从 1,699 道候选题中选出 500 道，重点检查需求是否明确、测试能否公平判断不同的正确实现。

[项目官网](https://www.swebench.com/verified.html) 的 Paper 链接指向 [SWE-bench 原始论文](../SWE-bench/SWE-bench.pdf)。想了解这 500 道题的筛选过程，可以先读报告的 [Our Approach](https://openai.com/index/introducing-swe-bench-verified/#our-approach) 一节。

## 后续研究

[**Does SWE-Bench-Verified Test Agent Ability or Model Memory?**](./SWE-bench-Verified-Study.pdf) · [arXiv 原文](https://arxiv.org/abs/2512.10218v2)

Thanosan Prathifkumar、Noble Saji Mathews、Meiyappan Nagappan，2025。作者研究了模型仅凭 Issue 描述定位待修改文件的表现，探讨训练数据重叠对评测的影响。这是独立研究，收录的 PDF 为原文（4 页），采用 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) 许可。

另见 OpenAI 于 2026 年发布的[评测复盘](https://openai.com/index/why-we-no-longer-evaluate-swe-bench-verified/)。
