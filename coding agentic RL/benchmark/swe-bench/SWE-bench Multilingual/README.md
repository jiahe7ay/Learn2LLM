# SWE-bench Multilingual · Pro 也有多种语言，区别在哪？

[**下载交互版 HTML**](https://github.com/jiahe7ay/Learn2LLM/raw/refs/heads/main/coding%20agentic%20RL/benchmark/swe-bench/SWE-bench%20Multilingual/swe-bench-multilingual.html) · [HTML 源码](./swe-bench-multilingual.html) · [官方报告](https://www.swebench.com/multilingual.html) · [数据集](https://huggingface.co/datasets/SWE-bench/SWE-bench_Multilingual) · [上一篇 · SWE-bench Lite](../SWE-bench%20Lite/README.md)

**Multilingual 重点看 Agent 换一种编程语言后还能不能解决问题，Pro 更关注它能否完成一连串相互依赖的改动。** 假设你的 Agent 已经会修 Python 项目，换到 Java、Rust 或 C++，它还能找到代码入口、编译项目、跑对测试吗？

> 下载 HTML 后用浏览器打开，可以交换幂运算的底数和指数，观察缓存为什么会给出错误结果。还可以切换两版的仓库分布，点开每个语言组查看具体项目的成绩。

## 01　Multilingual 和 Pro 分别怎么出题？

| 对比项 | [Multilingual](https://www.swebench.com/multilingual.html) | [Pro](../SWE-bench%20Pro/README.md) |
| :--- | :--- | :--- |
| 公开规模 | 300 道题，按题号统计有 41 个仓库 | V2 公开集 642 道题，11 个仓库 |
| 编程语言 | C、C++、Go、Java、JavaScript、TypeScript、PHP、Ruby、Rust | Python、Go、JavaScript、TypeScript |
| 题目来源 | 真实 Issue 和解决它的 PR，人工筛查题面与测试 | 从相邻提交中提取任务，工程师整理需求和接口说明 |
| 模型输入 | 问题描述和修复前的代码仓库 | 修改前的仓库、任务描述、验收要求和适用的接口说明 |
| 评测环境 | 沿用 SWE-bench 框架，为不同项目配置构建和测试命令 | V2 固定协议限制答题阶段的联网访问，在干净环境中重新应用补丁并判分 |

两版共同覆盖的语言有 **Go、JavaScript 和 TypeScript**。交卷时都要让原本失败的目标测试转为通过，同时让指定的回归测试继续通过。

Multilingual 里的“多语言”指代码使用的编程语言。另一个名字相近的 [Multi-SWE-bench](https://multi-swe-bench.github.io/) 是独立发布的项目。

## 02　给 Apache Druid 加一个幂运算，为什么还要改缓存？

来看 Multilingual 的 Java 真题 `apache__druid-13704`。Apache Druid 支持对查询结果做加减乘除。[PR #13704](https://github.com/apache/druid/pull/13704/files) 增加了 `pow`。写下 `Math.pow(lhs, rhs)` 之后，还有一个问题要回答。交换左右两个参数，能不能复用缓存？

| 运算 | 第一次计算 | 交换参数后 | 忽略参数顺序会怎样？ |
| :--- | :--- | :--- | :--- |
| 加法 | 2 + 3 = 5 | 3 + 2 = 5 | 这组整数可以复用结果 |
| 幂运算 | 2⁴ = 16 | 4² = 16 | 碰巧相等，暴露不了错误 |
| 幂运算 | 2³ = 8 | 3² = 9 | 若命中第一次的缓存，会误读 8 |

参考补丁在运算枚举里注册了 `POW`，还把它放进 `preserveFieldOrderInCacheKey` 的保序分支，和减法、除法放在一起。

这里有两种不同的错误。[修改前的代码](https://github.com/apache/druid/blob/51dfde02840017092486fb75be2b16566aff6a19/processing/src/main/java/org/apache/druid/query/aggregation/post/ArithmeticPostAggregator.java)遇到未处理的运算会抛异常。只注册枚举、漏掉缓存分支，构造缓存键时就可能报错。上表模拟的是另一种情况，开发者误把幂运算归入了允许交换顺序的分支。

### 评分器检查了缓存键吗？

这道题列出 1 项目标测试 `testPow` 和 2 项回归测试 `testDiv`、`testQuotient`。新增断言检查了 4 的平方根和多种底数的零次幂，没有直接比较交换参数前后的缓存键。交互版里的缓存实验是额外的教学示例。

## 03　和 Pro 的论坛排序题放在一起看，差别在哪？

[Pro 篇的 NodeBB](../SWE-bench%20Pro/README.md) 要把最久没人回复的帖子排到前面。先取最新两条，再把这两条倒过来，最旧的帖子早就被分页排除了。

| 真题 | 容易想到的第一步 | 还得追踪什么？ |
| :--- | :--- | :--- |
| Druid · Java | 调用 `Math.pow` | 缓存键是否保留底数和指数的顺序 |
| NodeBB · JavaScript | 修改时间比较函数 | 全站、标签和分类查询是否都在截取结果前按正确方向取数 |

两题都只改了一个业务源码文件，Druid 还改了文档。看整套题的分布，Multilingual 参考补丁改动行数的中位数为 **10 行**，[Pro 初版公开集](https://labs.scale.com/leaderboard/swe_bench_pro_public_v2)为 **55 行**。后者来自初版的 731 道题，不能套用到 V2，也不能把行数之比直接当作难度之比。

仓库分布也不同。Multilingual 中题量最多的两个项目各有 17 题。Pro V2 的 Ansible 和 Open Library 各有 82 题。一个 Agent 如果特别熟悉某个项目的构建流程，这项优势对两张卷子总分的影响也不同。

## 04　9 种编程语言，为什么只列 7 组成绩？

官方把 C 与 C++ 合并统计，也把 JavaScript 与 TypeScript 合并统计。2025 年 5 月发布报告采用 SWE-agent 搭配 Claude 3.7 Sonnet，每题预算上限为 2.50 美元。

| 语言组 | 解决题数 | 总题数 | 解决率 |
| :--- | ---: | ---: | ---: |
| C / C++ | 12 | 42 | 28.57% |
| Go | 13 | 42 | 30.95% |
| JavaScript / TypeScript | 15 | 43 | 34.88% |
| Ruby | 19 | 44 | 43.18% |
| PHP | 21 | 43 | 48.84% |
| Java | 23 | 43 | 53.49% |
| Rust | 25 | 43 | 58.14% |
| **全部** | **128** | **300** | **42.67%** |

Rust 组里，Nushell 的 5 道题全部解决，Ruff 只解决了 7 道里的 2 道。再看 C/C++ 组，nlohmann/json 的 100% 只来自 1 道题。读语言分数时，最好把项目和题量一起看。

## 05　做 Coding Agent 实验，先跑哪一套？

- **适配构建工具**时，先跑 Multilingual。按语言记录构建成功率、目标测试启动率和解决率，区分环境问题与代码错误。
- **优化长任务规划**时，先跑 Pro V2。固定模型和工具预算，在干净环境中复评补丁，再检查有哪些入口被遗漏、哪些旧行为遭到破坏。
- **改进 Go 代码检索**时，两版都可以用。分别在相同题号上比较改动前后的表现，避免把仓库差异算成检索收益。

回到 Druid，如果连 `testPow` 都没启动，先查 Java 环境和 Maven 命令。如果已经运行却算错了，再查运算逻辑。如果测试全过，交换参数仍然读到错误缓存，就要补查测试覆盖。这三种情况需要不同的改进。

## 资料与复算方法

[Multilingual 官方报告](https://www.swebench.com/multilingual.html) · [逐题评测记录](https://github.com/SWE-bench/experiments/blob/main/evaluation/multilingual/20260213_mini-v2.0.0a0_claude-4-5-haiku/per_instance_details.json) · [Pro 论文](https://proceedings.mlr.press/v306/deng26f.html) · [Pro V2 任务目录](https://github.com/scaleapi/SWE-bench_Pro-os/tree/main/v2/tasks) · [Pro V2 评测协议](https://github.com/scaleapi/SWE-bench_Pro-os/blob/main/v2/README.md)

**为什么这里写 41 个仓库？** Multilingual 官方简介写的是 42 个。附录 A 逐行统计得到 41 个仓库，共 300 道题。再从上面的逐题记录中去掉题号末尾的 PR 编号，按仓库前缀分组，结果也是 41 个，各仓库的题量与附录一致。本文采用明细统计值。

语言成绩取自发布报告附录 B，按每组解决题数除以该组总题数计算。逐题记录仅用于核对仓库和题量。Pro V2 按官方任务目录下的 642 个任务名分组。
