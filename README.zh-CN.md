# nasdaq-deep-research

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Codex Skill](https://img.shields.io/badge/Codex-Skill-blue)](./nasdaq-deep-research/SKILL.md)
[![Docs](https://img.shields.io/badge/docs-included-orange)](./nasdaq-deep-research-docs/README.md)
[![English README](https://img.shields.io/badge/README-English-blue)](./README.md)

[English README](./README.md)

![nasdaq-deep-research banner](./assets/repo-banner.svg)

`nasdaq-deep-research` 是一个开源的 Codex Skill，用于做**纳斯达克当日盘前方向深度研究**。

它适合这样的请求：

> 现在是纽约时间凌晨 2:30。请充分搜索宏观、利率、期货、科技权重股、半导体、财报、政策、地缘和风险偏好信息，判断今天纳指更可能收涨还是收跌，给出最可能的收盘区间，并解释原因。

它不是普通搜索问答，而是一套固定研究工作流，目标是提升每日盘前判断的质量、一致性和可复核性，而不是保证预测正确，更不是自动交易。

## 目录

- [这个 Skill 做什么](#这个-skill-做什么)
- [核心区间口径](#核心区间口径)
- [推荐仓库 Description](#推荐仓库-description)
- [什么时候适合用](#什么时候适合用)
- [什么时候不适合用](#什么时候不适合用)
- [研究优先级](#研究优先级)
- [输出结构](#输出结构)
- [仓库结构](#仓库结构)
- [安装方式](#安装方式)
- [示例 Prompt](#示例-prompt)
- [GitHub 封面图建议](#github-封面图建议)
- [设计原则](#设计原则)
- [如何理解置信度](#如何理解置信度)
- [如何扩展到其他指数](#如何扩展到其他指数)
- [免责声明](#免责声明)
- [许可证](#许可证)

## 这个 Skill 做什么

- 将预测窗口固定为**今天美股常规交易时段收盘**
- 优先研究真正影响“当天纳指走势”的变量
- 强制区分 `Facts`、`Inferences`、`Uncertainties`
- 输出**主情景收盘区间**，而不是单点猜测
- 强制输出 `Confidence`、`Key drivers`、`Invalidation conditions`、`Out-of-range scenario`
- 在保持基础区间紧凑的同时，不削弱原本的方向判断

## 核心区间口径

本仓库采用一套明确的区间表达规则：

- `Estimated close move range` 表示**最可能出现的收盘范围**
- 它是**主情景区间**，不是所有可能结果的全集
- 默认情况下，这个主情景区间的宽度**不超过 0.5 个百分点**
- 如果完整研究判断显示同方向还有更大的尾部延伸，则放入 `Out-of-range scenario`

例如：

- 主情景：`-0.5% 到 -0.2%`
- 超范围情景：如果油价继续大涨、利率继续上行，纳指可能收在 `-0.8%` 附近

这样做的目的是：

- 不把尾部风险藏掉
- 也不为了满足窄区间要求，强行把原本偏空或偏多的观点“洗弱”

## 推荐仓库 Description

推荐 GitHub 仓库 Description：

`A Codex Skill for structured same-day Nasdaq premarket research with base-case range, confidence, invalidation, and tail-risk framing.`

更短版本：

`Structured same-day Nasdaq premarket research as a reusable Codex Skill.`

## 什么时候适合用

- 美股开盘前
- 你希望每天得到格式一致的纳指研究简报
- 你希望明确区分事实、推断和不确定性
- 你希望得到结构化的方向概率判断，而不是松散评论

## 什么时候不适合用

- 自动交易
- 个性化投资建议
- 长期资产配置
- 分钟级别日内执行
- 收盘后的复盘总结

## 研究优先级

默认的辅助权重框架优先关注对**当天纳指收盘**最常见、最直接的驱动因素：

- `Rates / Fed expectations / Treasury yields`: 25%
- `Nasdaq or related futures / overnight tone`: 20%
- `Mega-cap tech and semis premarket action`: 20%
- `Macro surprise / economic calendar risk`: 15%
- `Earnings / guidance / analyst actions`: 10%
- `Volatility / risk sentiment proxies`: 5%
- `Policy / regulation / geopolitics`: 5%

这些权重是帮助组织证据，不是机械替代判断。

## 输出结构

每次报告应包含：

- `Direction`
- `Estimated close move range`
- `Confidence`
- `Facts`
- `Inferences`
- `Uncertainties`
- `Key drivers`
- `Invalidation conditions`
- `Out-of-range scenario`
- `Bull case`
- `Bear case`
- `Final takeaway`
- `Disclaimer`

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
|       |-- signal_scoring_framework.md
|       |-- source_quality_policy.md
|       `-- example_input_output.md
`-- nasdaq-deep-research-docs/
    |-- README.md
    |-- skill_instructions.md
    |-- daily_report_template.md
    |-- signal_scoring_framework.md
    |-- source_quality_policy.md
    `-- example_input_output.md
```

## 安装方式

### Windows

```powershell
Copy-Item -Recurse -Force .\nasdaq-deep-research "$env:USERPROFILE\.codex\skills\nasdaq-deep-research"
```

### macOS

```bash
mkdir -p "$HOME/.codex/skills"
cp -R ./nasdaq-deep-research "$HOME/.codex/skills/nasdaq-deep-research"
```

### Linux

```bash
mkdir -p "$HOME/.codex/skills"
cp -R ./nasdaq-deep-research "$HOME/.codex/skills/nasdaq-deep-research"
```

然后重启 Codex 以加载新 Skill。

### 作为 Git 仓库安装

如果你通过 GitHub 管理 Skill，可以发布此仓库，并从包含 `nasdaq-deep-research/SKILL.md` 的仓库路径安装该 Skill。

## 示例 Prompt

```text
Use $nasdaq-deep-research. 现在是纽约时间 2026 年 3 月 12 日凌晨 2:30，请深度研究今天纳指更可能收涨还是收跌，给出最可能的收盘区间，并解释核心驱动、风险和失效条件。
```

## GitHub 封面图建议

请参考 [github-cover-guide.md](./docs/github-cover-guide.md)。

简版建议：

- 尺寸：`1280 x 640`
- 主标题：`nasdaq-deep-research`
- 副标题：`纳斯达克盘前结构化方向研究`
- 视觉元素：纳指风格折线、期货发光轨迹、美债收益率曲线、宏观日历网格
- 整体气质：克制、机构化、高信息密度

## 设计原则

- 研究辅助，不是自动交易
- 稳定流程，不是临场随意评论
- 克制表达，不是假装确定
- 逻辑可复核，不是黑箱结论
- 主情景紧凑区间 + 单独尾部风险说明，不是把所有可能性混成一个大区间

## 如何理解置信度

- `High`：高优先级信号大体一致，且来源质量较高
- `Medium`：主情景逻辑成立，但有重要变量仍然混合或不完整
- `Low`：证据冲突明显、来源偏弱，或高度依赖未落地事件

高置信度也不等于高确定性。

## 如何扩展到其他指数

这个 Skill 可以扩展到其他美股指数，主要需要调整：

- 目标指数与对应期货
- 核心权重股 / 领导板块篮子
- 各因子的权重侧重

大致方向：

- `S&P 500`：提高广义宏观与行业广度的重要性
- `Russell 2000`：提高国内增长、信用环境、小盘风险偏好的重要性

## 免责声明

本项目仅用于研究辅助和市场解读。

- 它**不是**个性化投资建议。
- 它**不是**执行系统或自动交易系统。
- 它**不保证**预测准确性。
- 本项目提供的任何方向判断、区间判断或决策意见均仅供参考。
- 对于因使用本项目而产生的任何投资收益或投资损失，项目作者与贡献者**不承担责任**。

## 许可证

本项目采用 [MIT License](./LICENSE) 开源。
