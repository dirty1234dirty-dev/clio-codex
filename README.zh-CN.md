<p align="center">
  <img src="assets/banner.jpg" alt="Clio Codex — Mousai Atelier 03" width="100%">
</p>

<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/clio-codex"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-clio--codex-0D1117?style=flat-square&logo=github&logoColor=white"></a>
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=clio-codex"><img alt="OLITHM" src="https://img.shields.io/badge/OLITHM-olithm.com-D4A574?style=flat-square&logo=googlechrome&logoColor=white"></a>
  <img alt="Agent Skill" src="https://img.shields.io/badge/Agent%20Skill-Mousai%20Atelier-8B5CF6?style=flat-square">
  <img alt="AGPL-3.0" src="https://img.shields.io/badge/license-AGPL--3.0-3DA639?style=flat-square">
</p>

<p align="center"><a href="README.md">English</a> · <a href="README.zh-TW.md">繁體中文</a> · <b>简体中文</b></p>

<!-- community-badges:start -->
<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/clio-codex/graphs/contributors"><img alt="Contributors" src="https://img.shields.io/github/contributors/dirty1234dirty-dev/clio-codex?style=flat-square"></a>
  <a href="CONTRIBUTING.md"><img alt="PRs welcome" src="https://img.shields.io/badge/PRs-welcome-8B5CF6?style=flat-square"></a>
  <a href="https://github.com/dirty1234dirty-dev/clio-codex/discussions"><img alt="Discussions" src="https://img.shields.io/badge/discussions-open-4F9DFF?style=flat-square&logo=github"></a>
  <a href="https://www.olithm.com/me"><img alt="Sponsor OLITHM" src="https://img.shields.io/badge/sponsor-OLITHM-8B5CF6?style=flat-square"></a>
</p>
<!-- community-badges:end -->

# 论文流水线 · Clio Codex

> Mousai Atelier（缪思工坊）系列第 03 个项目 · 由 [OLITHM](https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=clio-codex) 制作。


从一个研究问题，走到一份能投稿的稿件与能回复审稿人的修订包。

## OlithmRouter · 统一 LLM API 中转站

<div align="center">
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=clio-codex">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/router-banner-dark.png">
      <img src="assets/router-banner-light.png" alt="OlithmRouter — 统一 LLM API 中转站：一个 Key 接入 GPT、Claude、Gemini" width="100%">
    </picture>
  </a>
</div>

本系列技能由 OLITHM 制作与维护；Agent 要稳定跑起来，还需要一个可靠的模型入口。[**OlithmRouter**](https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=clio-codex) 是 OLITHM 自营的 **统一 LLM API 中转站**：**一个 API Key、一个 Base URL**，同一个域名原生支持 **OpenAI、Anthropic、Gemini** 三种协议，接入 GPT、Claude、Gemini、Grok、DeepSeek、GLM、Kimi 等模型。Codex、Claude Code、Gemini CLI、OpenCode 只改一行 Base URL 即可使用；稳定分组可用率 99%+，上游真出错才自动切换，模型绝不降级，按量计费、逐条可查。

<p>
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=clio-codex"><img alt="官网" src="https://img.shields.io/badge/%E5%AE%98%E7%B6%B2-olithm.com-4F9DFF?style=flat-square&logo=googlechrome&logoColor=white"></a>
  <a href="https://olithm.com/models?utm_source=github&utm_medium=repo&utm_campaign=clio-codex"><img alt="模型广场" src="https://img.shields.io/badge/%E6%A8%A1%E5%9E%8B%E5%BB%A3%E5%A0%B4-%E5%8D%B3%E6%99%82%E5%83%B9%E6%A0%BC-2EA043?style=flat-square"></a>
  <a href="https://olithm.com/docs?utm_source=github&utm_medium=repo&utm_campaign=clio-codex"><img alt="API 文档" src="https://img.shields.io/badge/API%20%E6%96%87%E6%AA%94-%E5%BF%AB%E9%80%9F%E9%96%8B%E5%A7%8B-0A84FF?style=flat-square"></a>
  <a href="https://github.com/dirty1234dirty-dev/OLAPIConnect"><img alt="Windows 客户端" src="https://img.shields.io/badge/Windows%20%E5%AE%A2%E6%88%B6%E7%AB%AF-%E4%B8%80%E9%8D%B5%E9%85%8D%E7%BD%AE-0078D4?style=flat-square&logo=windows&logoColor=white"></a>
</p>

---

## 这是什么

Clio Codex 是一个可自动触发的 Agent Skill，把学术工作拆成一条有顺序、有交付物的流水线：

- 界定研究问题与范围，写出可重跑的检索策略。
- 筛选文献，做筛选矩阵、证据表与主张—来源对照。
- 把内核文献精读成阅读卡，标注页码与图表定位。
- 创建论证与章节大纲，再写草稿。
- 润色时锁定事实与术语，只改语言层。
- 仿真审稿，依重要性、有效性、清晰度、证据四维度给意见。
- 逐点回复审稿意见，产出修订清单与修订包。

**适合谁**：正在写文献回顾、论文草稿、研究计划的人；需要把中文稿改成学术英文的人；正在准备审稿回复与修订包的人；想先自我审稿再投稿的人。

**不适合谁**：只要演示文稿或海报排版的人；需要统计软件实际操作教学的人；要处理投稿系统帐号与流程问题的人。这些需求会超出本技能的边界。

期刊中立：任何领域与期刊都适用，特定期刊（例如 Nature 或 CNS 系列）只作为格式示例，本技能与任何出版机构没有合作或背书关系。

## 30 秒安装

每个项目都是独立文件夹。安装时把文件夹拷贝到 Agent 的 skills 目录，并将名称改为技能名 `clio-codex`。

```bash
# 取得项目
git clone https://github.com/dirty1234dirty-dev/clio-codex.git

# Claude Code
mkdir -p "$HOME/.claude/skills"
cp -R clio-codex ~/.claude/skills/clio-codex

# Codex
mkdir -p ~/.codex/skills
cp -R clio-codex ~/.codex/skills/clio-codex

# OpenCode（放在项目内）
mkdir -p .opencode/skills
cp -R clio-codex .opencode/skills/clio-codex
```

其他支持 Agent Skills 的客户端，把同一个文件夹放进它的 skills 目录即可，实际路径以该客户端官方文档为准。安装后开新会话，粘贴你的研究问题或稿件即可。

不需要安装任何套件，也没有外部 API 依赖。没有网络或全文时，技能会要求你提供 PDF 或摘要，并在交付物标明数据限制。

## 快速开始

以下是可直接照抄的说法：

- 帮我做这个主题的文献回顾，核对所有引用
- 把这段中文草稿润色成学术英文，保留术语
- 根据审稿意见写一封回复信

第一句会先写研究问题与检索式，再做筛选与证据表，最后逐条核对引用；第二句会先建术语表与事实表，再逐句改写并附新旧对照；第三句会先分类意见，再逐点写「感谢→重述→改动→位置→证据」。

## 演示

<p align="center">
  <a href="assets/demo.mp4"><img src="assets/demo.webp" alt="Clio Codex 15 秒自动播放演示" width="100%"></a>
</p>

960×540、20 fps 的 WebP 会自动循环播放；[点击打开有声 MP4](assets/demo.mp4)（1280×720，附原创环境音）。

画面为以生成式工具制作的原创示意，用来说明工作流与交付型态；视频由主视觉的慢速运镜、功能字幕与进度条构成，不是实际软件接口，也不含第三方商标图像或素材。

## 自动触发怎么运作

Agent 只读 `SKILL.md` 的 `name` 与 `description`。本技能的描述包含：

1. 能力：文献回顾、阅读卡、草稿、润色、仿真审稿、回复信、研究计划。
2. 英文意图：`Use when the user asks for a literature review with verified citations ...`。
3. 触发词：论文、文献回顾、文献、引用、参考文献、润色、投稿、审稿、回复信、研究计划、学术、精读、manuscript、literature review、citation、paper card。

要调整触发范围，只改 `description` 这一行。若常被演示文稿排版或统计操作误触发，把边界写得更明确，或移除过于通用的词。

## 工作流

| 阶段 | 做什么 | 完成条件 |
|---|---|---|
| 1 界定 | 问题、范围、任务类型 | 问题、范围、交付物三者一致 |
| 2 检索 | 数据库、关键词、同义词、检索纪录 | 检索可重跑，命中数对得起来 |
| 3 筛选 | 纳入排除、筛选矩阵 | 每篇排除都有原因 |
| 4 精读 | 阅读卡、页码定位 | 内核文献全有卡 |
| 5 论证 | 主张—证据—推理、大纲 | 每个主张有来源或标缺口 |
| 6 草稿 | 章节各司其职、数字附来源 | 引用与清单一对一 |
| 7 润色 | 事实锁定、术语表 | 数字与术语零变动 |
| 8 审稿回复 | 仿真审稿、逐点回复、修订包 | 每条意见有位置与证据 |

完整的诚信边界写在 `SKILL.md`：不发明参考文献或数据，区分「没有找到」与「不存在」，没有全文时要求提供 PDF。

## 目录结构

```text
clio-codex/
├── SKILL.md                      # 自动触发入口与八阶段工作流
├── README.md                     # English guide
├── README.zh-TW.md               # 你在读的这一页
├── README.zh-CN.md               # 简体中文版
├── LICENSE                       # AGPL-3.0
├── assets/
│   ├── banner.jpg              # 1600×500 系列 banner
│   ├── demo.png                  # 1792×1024 主视觉
│   ├── demo.mp4                  # 15 秒、720p 演示视频（有声）
│   └── demo.webp                  # 15 秒自动播放 WebP（20 fps）
├── references/
│   ├── literature-review.md      # 问题界定、检索、筛选、证据、引用核对
│   ├── writing-and-polish.md     # 论证、章节、段落、润色、去 AI 腔
│   └── review-and-response.md    # 仿真审稿、意见分类、回复信、修订包
└── examples/
    ├── prompts.md                # 6 条会路由到本技能的 prompt
    └── reading-card.example.md   # 一份虚构的阅读卡示例
```

## 独立性

本项目是 Mousai Atelier 系列的一员，但完全独立：自带方法文档、范例与 AGPL-3.0 授权，不引用其他项目，也不要求先安装任何技能。缺少网络或全文数据库时，它以检索计划、筛选表与阅读卡模板完成交付，并标明限制。版本与发布以本文件夹为单位，可直接抽成独立仓库。

## 客制化

可以改：

- `description` 的触发词与适用边界。
- `references/writing-and-polish.md` 的术语表与语言风格。
- `references/review-and-response.md` 的评分维度与回复模板。
- `examples/reading-card.example.md` 的字段，换成你的领域习惯。

不要改坏：

- 诚信边界：不发明引用、数据与审稿意见。
- 主张—证据—推理的三元结构。
- 润色的事实锁定与术语一致规则。
- 回复信「感谢→重述→改动→位置→证据」的五步结构。

## 系列导览

十个项目彼此独立；你现在看的是第 03 个。只安装这一个也能完整运作。

| # | 项目 | 一句话 |
|---|---|---|
| 01 | [Aeolus Reel](https://github.com/dirty1234dirty-dev/aeolus-reel) | 把故事、口播、需求变成有镜头语言的动画与视频提示词 |
| 02 | [Ares Tileforge](https://github.com/dirty1234dirty-dev/ares-tileforge) | 从游戏企划到 2D 可玩原型，管手感、关卡与数值 |
| 03 | **Clio Codex**（本项目） | 学术检索、精读、写作、润色、审稿回复的完整流水线 |
| 04 | [Theia Figure](https://github.com/dirty1234dirty-dev/theia-figure) | 论文配图从分析、定风格、出图到可编辑 PPT |
| 05 | [Calliope Press](https://github.com/dirty1234dirty-dev/calliope-press) | 选题、调研、写稿、去 AI 味、一稿多平台 |
| 06 | [Daedalus Deck](https://github.com/dirty1234dirty-dev/daedalus-deck) | 海报、信息图、演示文稿、Logo、公众号排版的视觉决策 |
| 07 | [Pygmalion Brush](https://github.com/dirty1234dirty-dev/pygmalion-brush) | 角色设置、风格蒸馏、漫画分页与批量出图质检 |
| 08 | [Hephaestus Patch](https://github.com/dirty1234dirty-dev/hephaestus-patch) | 变更计划、合并冲突、架构图、HTML 原型与 PR 梳理 |
| 09 | [Telchine Rig](https://github.com/dirty1234dirty-dev/telchine-rig) | Blender / Maya / ZBrush 的制作路线、检查表与交接 |
| 10 | [Metis Foundry](https://github.com/dirty1234dirty-dev/metis-foundry) | 打造、验证、评测、维护你自己的 Agent Skill |

## 由 OLITHM 制作

<p align="center">
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=clio-codex"><img src="https://img.shields.io/badge/OLITHM-olithm.com-D4A574?style=for-the-badge&logo=googlechrome&logoColor=white" alt="OLITHM 官方网站"></a>
  <a href="https://github.com/dirty1234dirty-dev?tab=repositories"><img src="https://img.shields.io/badge/GitHub-更多项目-0D1117?style=for-the-badge&logo=github&logoColor=white" alt="更多项目"></a>
</p>

Mousai Atelier 是 [OLITHM](https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=clio-codex) 的开源 Agent Skills 系列。若你需要 LLM API 中转、下载工具、自动化或客制技能，欢迎从官网开始。

<!-- community:start -->
## 贡献者与社群

<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/clio-codex/graphs/contributors">
    <img src="https://contrib.rocks/image?repo=dirty1234dirty-dev/clio-codex&max=100&columns=14" alt="Clio Codex · 学术写作工坊 贡献者" />
  </a>
</p>

[完整贡献名单](https://github.com/dirty1234dirty-dev/clio-codex/graphs/contributors) · [系列贡献墙](https://github.com/dirty1234dirty-dev/dirty1234dirty-dev/blob/main/CONTRIBUTORS.md)

这个技能由社群一起打磨：回报触发错误、补充范例、修正文档，都会让它更可靠。

- [参与贡献](CONTRIBUTING.md)：问题回报、文档修正、范例补充、PR
- [行为准则](CODE_OF_CONDUCT.md)：让讨论保持专业与友善
- [安全性政策](SECURITY.md)：漏洞请私下回报，不要开公开 Issue
- [支持与赞助](SUPPORT.md)：取得协助、企业合作、赞助这个项目
- [Discussions](https://github.com/dirty1234dirty-dev/clio-codex/discussions)：提问、分享用法、投票选下一批功能

如果这个项目帮你省下时间，欢迎按 Star、分享给需要的人，或通过 [Buy Me a Coffee](https://buymeacoffee.com/dirty1234dj) 或 [olithm.com/me](https://www.olithm.com/me)（充值额度可同时用于 OlithmRouter 中转，也视为赞助） 支持后续维护。
<!-- community:end -->

## 授权

本项目以 GNU AGPL-3.0 授权发布。所有文本、示例与程序均为原创；项目内不含其他项目的代码，也不标注来源。可自由使用、修改与再发布；若将修改版作为网络服务提供，必须依 AGPL 提供对应源码。

## English summary

Clio Codex is a standalone Agent Skill that runs an academic research pipeline end to end: scoping the question, designing a reproducible search, screening literature, building deep-reading cards, mapping claims to evidence, drafting, polishing without changing facts, running a mock review, and writing point-by-point response letters. It is journal-agnostic and treats specific venues only as formatting examples. Integrity rules are explicit: no invented references or data, a clear distinction between "not found" and "does not exist", and a request for source PDFs when full text is unavailable. All methods are documented in three references and a fictional reading-card example.

---

<details>
<summary>🔎 关键词 / Keywords：学术写作 Agent Skill · 文献回顾 · 审稿回复（点开展开）</summary>

**繁中**：学术写作技能、学术 Agent Skill、文献回顾、文献检索、精读、阅读卡、论文草稿、学术润色、仿真审稿、审稿回复信、研究计划、引用查核、peer review

**English**: academic writing agent skill · literature review · paper reading cards · manuscript drafting · academic polishing · mock peer review · reviewer response letter · research proposal

</details>
