# nasdaq-deep-research

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Codex Skill](https://img.shields.io/badge/Codex-Skill-blue)](./nasdaq-deep-research/SKILL.md)
[![Docs](https://img.shields.io/badge/docs-included-orange)](./nasdaq-deep-research-docs/README.md)
[![English README](https://img.shields.io/badge/README-English-blue)](./README.md)

[English README](./README.md)

![nasdaq-deep-research banner](./assets/repo-banner.svg)

`nasdaq-deep-research` 是一个开源 Codex Skill，用于做**纳斯达克当日盘前方向深度研究**。

它适合这样的任务：

> 现在是纽约时间凌晨 2:30。请广泛搜索宏观、利率、期货、市场内部结构、期权与仓位流、科技巨头、半导体、财报、政策、地缘政治和风险情绪，判断纳指今天更可能收涨还是收跌，给出最可能的收盘区间，并解释原因。

它不是普通搜索问答，而是一套固定研究流程，目标是提升每日盘前判断的质量、一致性和可复核性，而不是保证预测正确，更不是自动交易。

当前版本已经升级为更完整的研究闭环：

- 每次新预测前先做 `pre-forecast check`
- 根据当天市场类型做 `adaptive weighting`
- 显式检查 `market internals` 与 `options / flow`
- 区分更影响开盘的信号和更影响收盘的信号
- 收盘后执行 `post-close review`
- 将复盘结果沉淀到 `forecast improvement log`

## 目录

- [这个 Skill 做什么](#这个-skill-做什么)
- [核心区间口径](#核心区间口径)
- [研究模型](#研究模型)
- [学习闭环](#学习闭环)
- [什么时候适合用](#什么时候适合用)
- [什么时候不适合用](#什么时候不适合用)
- [仓库结构](#仓库结构)
- [安装](#安装)
- [示例提示词](#示例提示词)
- [设计原则](#设计原则)
- [置信度解释](#置信度解释)
- [向其他指数扩展](#向其他指数扩展)
- [免责声明](#免责声明)
- [许可证](#许可证)

## 这个 Skill 做什么

- 将预测窗口固定为**今天美股常规交易时段收盘**
- 优先研究真正影响当天纳指收盘的变量
- 强制区分 `Facts`、`Inferences`、`Uncertainties`
- 输出主情景收盘区间，而不是单点猜测
- 强制给出 `Confidence`、`Key drivers`、`Invalidation conditions`、`Out-of-range scenario` 和对立情景
- 区分更偏 `open drivers` 的信号和更偏 `close drivers` 的信号
- 在需要时纳入市场广度、权重集中度、领导股确认度、期权与流向扭曲
- 支持结构化复盘和流程修正规则，让错误能反哺下一次预测

## 核心区间口径

这个仓库采用的是一套明确的区间定义：

- `Estimated close move range` 表示**最可能出现的收盘区间**
- 它是主情景区间，不是所有可能结果的全集
- 默认情况下，这个主情景区间的宽度**不超过 0.5 个百分点**
- 如果完整市场判断暗示还有更大的同方向延伸或反转尾部，应写进 `Out-of-range scenario`

## 研究模型

当前流程围绕以下因子组展开：

- `Rates / Fed expectations / Treasury yields`
- `Nasdaq or related futures / overnight tone`
- `Mega-cap tech and semis premarket action`
- `Macro surprise / economic calendar risk`
- `Market internals / breadth / leadership structure`
- `Options / positioning / flow pressure`
- `Earnings / guidance / analyst actions`
- `Volatility / risk sentiment proxies`
- `Policy / regulation / geopolitics`

这些因子不应该每天都使用固定权重。新版 skill 支持**动态权重**，会根据宏观事件日、科技龙头财报日、OpEx/流驱动日、广度分歧日、以及无重大催化剂的平静日做不同强调。

## 学习闭环

每次新预测前，流程都应该先回看近期高频错误模式、读取仍然有效的流程修正规则，并判断今天是否命中了某类已知失败场景。

同时，还应固定检查 CPI、非农、FOMC、美债拍卖、OpEx、月末/季末再平衡、大型财报密集日、异常流动性等特殊交易日因素。

每次收盘后，流程应记录真实结果、分类主要错误类型、判断是否可避免、回看置信度是否校准、并把复盘结论转化为具体的 `Process updates for next forecast`。

复盘不能只停留在“对了/错了”，还必须解释逻辑是否扎实、哪些反证被忽略、失效条件是否覆盖到位、是否把更影响开盘的信号误当成更影响收盘的信号，以及下次流程具体要改什么。

## 什么时候适合用

- 美股开盘前
- 你想要一份可重复、可比较的纳指盘前研究简报
- 你希望严格区分事实、推断和不确定性
- 你想要的是结构化概率判断，而不是松散市场评论
- 你希望随着复盘持续改进预测流程，而不是只做一次性判断

## 什么时候不适合用

- 自动交易
- 个性化投资建议
- 长期资产配置
- 分钟级别的盘中执行
- 只想做收盘后回顾、而不关心流程优化的任务

## 仓库结构

```text
.
|-- LICENSE
|-- README.md
|-- README.zh-CN.md
|-- .gitignore
|-- assets/
|   `-- repo-banner.svg
|-- docs/
|   |-- github-cover-guide.md
|   `-- repository-description.md
|-- nasdaq-deep-research/
|   |-- SKILL.md
|   |-- agents/openai.yaml
|   `-- references/
|       |-- daily_report_template.md
|       |-- example_input_output.md
|       |-- forecast_improvement_log_template.md
|       |-- forecast_record_schema.md
|       |-- pre_forecast_check_template.md
|       |-- review_record_schema.md
|       |-- review_template.md
|       |-- signal_scoring_framework.md
|       `-- source_quality_policy.md
`-- nasdaq-deep-research-docs/
    |-- README.md
    |-- skill_instructions.md
    |-- daily_report_template.md
    |-- example_input_output.md
    |-- forecast_improvement_log_template.md
    |-- forecast_record_schema.md
    |-- pre_forecast_check_template.md
    |-- review_record_schema.md
    |-- review_template.md
    |-- signal_scoring_framework.md
    `-- source_quality_policy.md
```

## 安装

将 Codex 指向 [nasdaq-deep-research/SKILL.md](./nasdaq-deep-research/SKILL.md)，或把整个 skill 文件夹复制到本地 Codex skills 目录中。

## 示例提示词

> 现在是纽约时间早上 7:10。请广泛搜索宏观、利率、期货、市场内部结构、期权与仓位流、科技巨头、半导体、财报、政策、地缘政治和风险情绪。区分 facts、inferences 和 uncertainties。判断 Nasdaq-100 今天更可能收涨还是收跌，给出最可能的收盘区间，解释关键驱动因素，写出 invalidation conditions，并区分哪些信号主要解释开盘、哪些信号更可能持续到收盘。

## 设计原则

- 结构化，胜过印象流
- 概率化，胜过确定性
- 可复盘，胜过神秘化
- 聚焦当日收盘，胜过泛泛市场评论
- 主情景紧凑区间 + 明确尾部风险
- 动态权重，胜过一刀切打分
- 流程改进，胜过一次性叙事表现

## 置信度解释

- `High`：多个高优先级因子同向、来源质量强，而且开盘逻辑与收盘持续逻辑一致
- `Medium`：主情景清晰，但至少有一个重要变量仍然混杂或待确认
- `Low`：证据明显冲突、来源质量偏弱，或存在重大未定催化剂、广度冲突、流向扭曲等因素足以主导当天走势

## 向其他指数扩展

这套流程也可以扩展到其他同日指数判断任务，但当前默认因子优先级主要是按 `Nasdaq-100` 的行为特征调优的。

## 免责声明

本仓库用于研究辅助和流程纪律建设，不构成个性化投资建议，也不保证市场方向判断正确。

## 许可证

MIT。见 [LICENSE](./LICENSE)。
