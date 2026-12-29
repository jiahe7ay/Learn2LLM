# SWE-bench Verified

## 官方技术报告

[**Introducing SWE-bench Verified**](https://openai.com/index/introducing-swe-bench-verified/) · [标注指南 PDF](https://cdn.openai.com/introducing-swe-bench-verified/swe-b-annotation-instructions.pdf) · [标注结果 ZIP](https://cdn.openai.com/introducing-swe-bench-verified/swe-bench-annotation-results.zip)

OpenAI 与 SWE-bench 团队于 2024 年 8 月 13 日发布了这份网页报告。93 位 Python 开发者参与审核，每道题由三人独立标注。团队从 1,699 道候选题中选出 500 道，重点检查需求是否明确、测试能否公平判断不同的正确实现。

[项目官网](https://www.swebench.com/verified.html) 的 Paper 链接指向 [SWE-bench 原始论文](../SWE-bench/SWE-bench.pdf)。想了解这 500 道题的筛选过程，可以先读报告的 [Our Approach](https://openai.com/index/introducing-swe-bench-verified/#our-approach) 一节。

## 后续研究

[**Does SWE-Bench-Verified Test Agent Ability or Model Memory?**](./SWE-bench-Verified-Study.pdf) · [arXiv 原文](https://arxiv.org/abs/2512.10218v2)

Thanosan Prathifkumar、Noble Saji Mathews、Meiyappan Nagappan，2025。作者研究了模型仅凭 Issue 描述定位待修改文件的表现，探讨训练数据重叠对评测的影响。这是独立研究，收录的 PDF 为原文（4 页），采用 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) 许可。

另见 OpenAI 于 2026 年发布的[评测复盘](https://openai.com/index/why-we-no-longer-evaluate-swe-bench-verified/)。
