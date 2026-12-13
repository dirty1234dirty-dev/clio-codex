<p align="center">
  <img src="assets/banner.jpg" alt="Clio Codex — Mousai Atelier 03" width="100%">
</p>

<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/clio-codex"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-clio--codex-0D1117?style=flat-square&logo=github&logoColor=white"></a>
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=clio-codex"><img alt="OLITHM" src="https://img.shields.io/badge/OLITHM-olithm.com-D4A574?style=flat-square&logo=googlechrome&logoColor=white"></a>
  <img alt="Agent Skill" src="https://img.shields.io/badge/Agent%20Skill-Mousai%20Atelier-8B5CF6?style=flat-square">
  <img alt="AGPL-3.0" src="https://img.shields.io/badge/license-AGPL--3.0-3DA639?style=flat-square">
</p>

<p align="center"><a href="README.md">English</a> · <b>繁體中文</b> · <a href="README.zh-CN.md">简体中文</a></p>

<!-- community-badges:start -->
<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/clio-codex/graphs/contributors"><img alt="Contributors" src="https://img.shields.io/github/contributors/dirty1234dirty-dev/clio-codex?style=flat-square"></a>
  <a href="CONTRIBUTING.md"><img alt="PRs welcome" src="https://img.shields.io/badge/PRs-welcome-8B5CF6?style=flat-square"></a>
  <a href="https://github.com/dirty1234dirty-dev/clio-codex/discussions"><img alt="Discussions" src="https://img.shields.io/badge/discussions-open-4F9DFF?style=flat-square&logo=github"></a>
  <a href="https://www.olithm.com/me"><img alt="Sponsor OLITHM" src="https://img.shields.io/badge/sponsor-OLITHM-8B5CF6?style=flat-square"></a>
</p>
<!-- community-badges:end -->

# 論文流水線 · Clio Codex

> Mousai Atelier（繆思工坊）系列第 03 個專案 · 由 [OLITHM](https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=clio-codex) 製作。


從一個研究問題，走到一份能投稿的稿件與能回覆審稿人的修訂包。

## OlithmRouter · 統一 LLM API 中轉站

<div align="center">
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=clio-codex">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/router-banner-dark.png">
      <img src="assets/router-banner-light.png" alt="OlithmRouter — 統一 LLM API 中轉站：一個 Key 接入 GPT、Claude、Gemini" width="100%">
    </picture>
  </a>
</div>

本系列技能由 OLITHM 製作與維護；Agent 要穩定跑起來，還需要一個可靠的模型入口。[**OlithmRouter**](https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=clio-codex) 是 OLITHM 自營的 **統一 LLM API 中轉站**：**一個 API Key、一個 Base URL**，同一個域名原生支援 **OpenAI、Anthropic、Gemini** 三種協議，接入 GPT、Claude、Gemini、Grok、DeepSeek、GLM、Kimi 等模型。Codex、Claude Code、Gemini CLI、OpenCode 只改一行 Base URL 即可使用；穩定分組可用率 99%+，上游真出錯才自動切換，模型絕不降級，按量計費、逐條可查。

<p>
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=clio-codex"><img alt="官網" src="https://img.shields.io/badge/%E5%AE%98%E7%B6%B2-olithm.com-4F9DFF?style=flat-square&logo=googlechrome&logoColor=white"></a>
  <a href="https://olithm.com/models?utm_source=github&utm_medium=repo&utm_campaign=clio-codex"><img alt="模型廣場" src="https://img.shields.io/badge/%E6%A8%A1%E5%9E%8B%E5%BB%A3%E5%A0%B4-%E5%8D%B3%E6%99%82%E5%83%B9%E6%A0%BC-2EA043?style=flat-square"></a>
  <a href="https://olithm.com/docs?utm_source=github&utm_medium=repo&utm_campaign=clio-codex"><img alt="API 文檔" src="https://img.shields.io/badge/API%20%E6%96%87%E6%AA%94-%E5%BF%AB%E9%80%9F%E9%96%8B%E5%A7%8B-0A84FF?style=flat-square"></a>
  <a href="https://github.com/dirty1234dirty-dev/OLAPIConnect"><img alt="Windows 客戶端" src="https://img.shields.io/badge/Windows%20%E5%AE%A2%E6%88%B6%E7%AB%AF-%E4%B8%80%E9%8D%B5%E9%85%8D%E7%BD%AE-0078D4?style=flat-square&logo=windows&logoColor=white"></a>
</p>

---

## 這是什麼

Clio Codex 是一個可自動觸發的 Agent Skill，把學術工作拆成一條有順序、有交付物的流水線：

- 界定研究問題與範圍，寫出可重跑的檢索策略。
- 篩選文獻，做篩選矩陣、證據表與主張—來源對照。
- 把核心文獻精讀成閱讀卡，標註頁碼與圖表定位。
- 建立論證與章節大綱，再寫草稿。
- 潤色時鎖定事實與術語，只改語言層。
- 模擬審稿，依重要性、有效性、清晰度、證據四維度給意見。
- 逐點回覆審稿意見，產出修訂清單與修訂包。

**適合誰**：正在寫文獻回顧、論文草稿、研究計畫的人；需要把中文稿改成學術英文的人；正在準備審稿回覆與修訂包的人；想先自我審稿再投稿的人。

**不適合誰**：只要簡報或海報排版的人；需要統計軟體實際操作教學的人；要處理投稿系統帳號與流程問題的人。這些需求會超出本技能的邊界。

期刊中立：任何領域與期刊都適用，特定期刊（例如 Nature 或 CNS 系列）只作為格式示例，本技能與任何出版機構沒有合作或背書關係。

## 30 秒安裝

每個專案都是獨立資料夾。安裝時把資料夾複製到 Agent 的 skills 目錄，並將名稱改為技能名 `clio-codex`。

```bash
# 取得專案
git clone https://github.com/dirty1234dirty-dev/clio-codex.git

# Claude Code
mkdir -p "$HOME/.claude/skills"
cp -R clio-codex ~/.claude/skills/clio-codex

# Codex
mkdir -p ~/.codex/skills
cp -R clio-codex ~/.codex/skills/clio-codex

# OpenCode（放在專案內）
mkdir -p .opencode/skills
cp -R clio-codex .opencode/skills/clio-codex
```

其他支援 Agent Skills 的客戶端，把同一個資料夾放進它的 skills 目錄即可，實際路徑以該客戶端官方文件為準。安裝後開新會話，貼上你的研究問題或稿件即可。

不需要安裝任何套件，也沒有外部 API 依賴。沒有網路或全文時，技能會要求你提供 PDF 或摘要，並在交付物標明資料限制。

## 快速開始

以下是可直接照抄的說法：

- 幫我做這個主題的文獻回顧，核對所有引用
- 把這段中文草稿潤色成學術英文，保留術語
- 根據審稿意見寫一封回覆信

第一句會先寫研究問題與檢索式，再做篩選與證據表，最後逐條核對引用；第二句會先建術語表與事實表，再逐句改寫並附新舊對照；第三句會先分類意見，再逐點寫「感謝→重述→改動→位置→證據」。

## 演示

<p align="center">
  <a href="assets/demo.mp4"><img src="assets/demo.webp" alt="Clio Codex 15 秒自動播放演示" width="100%"></a>
</p>

960×540、20 fps 的 WebP 會自動循環播放；[點擊開啟有聲 MP4](assets/demo.mp4)（1280×720，附原創環境音）。

畫面為以生成式工具製作的原創示意，用來說明工作流與交付型態；影片由主視覺的慢速運鏡、功能字幕與進度條構成，不是實際軟體介面，也不含第三方商標圖像或素材。

## 自動觸發怎麼運作

Agent 只讀 `SKILL.md` 的 `name` 與 `description`。本技能的描述包含：

1. 能力：文獻回顧、閱讀卡、草稿、潤色、模擬審稿、回覆信、研究計畫。
2. 英文意圖：`Use when the user asks for a literature review with verified citations ...`。
3. 觸發詞：論文、文獻回顧、文獻、引用、參考文獻、潤色、投稿、審稿、回覆信、研究計畫、學術、精讀、manuscript、literature review、citation、paper card。

要調整觸發範圍，只改 `description` 這一行。若常被簡報排版或統計操作誤觸發，把邊界寫得更明確，或移除過於通用的詞。

## 工作流

| 階段 | 做什麼 | 完成條件 |
|---|---|---|
| 1 界定 | 問題、範圍、任務類型 | 問題、範圍、交付物三者一致 |
| 2 檢索 | 資料庫、關鍵詞、同義詞、檢索紀錄 | 檢索可重跑，命中數對得起來 |
| 3 篩選 | 納入排除、篩選矩陣 | 每篇排除都有原因 |
| 4 精讀 | 閱讀卡、頁碼定位 | 核心文獻全有卡 |
| 5 論證 | 主張—證據—推理、大綱 | 每個主張有來源或標缺口 |
| 6 草稿 | 章節各司其職、數字附來源 | 引用與清單一對一 |
| 7 潤色 | 事實鎖定、術語表 | 數字與術語零變動 |
| 8 審稿回覆 | 模擬審稿、逐點回覆、修訂包 | 每條意見有位置與證據 |

完整的誠信邊界寫在 `SKILL.md`：不發明參考文獻或資料，區分「沒有找到」與「不存在」，沒有全文時要求提供 PDF。

## 目錄結構

```text
clio-codex/
├── SKILL.md                      # 自動觸發入口與八階段工作流
├── README.md                     # English guide
├── README.zh-TW.md               # 你在讀的這一頁
├── README.zh-CN.md               # 简体中文版
├── LICENSE                       # AGPL-3.0
├── assets/
│   ├── banner.jpg              # 1600×500 系列 banner
│   ├── demo.png                  # 1792×1024 主視覺
│   ├── demo.mp4                  # 15 秒、720p 演示影片（有聲）
│   └── demo.webp                  # 15 秒自動播放 WebP（20 fps）
├── references/
│   ├── literature-review.md      # 問題界定、檢索、篩選、證據、引用核對
│   ├── writing-and-polish.md     # 論證、章節、段落、潤色、去 AI 腔
│   └── review-and-response.md    # 模擬審稿、意見分類、回覆信、修訂包
└── examples/
    ├── prompts.md                # 6 條會路由到本技能的 prompt
    └── reading-card.example.md   # 一份虛構的閱讀卡示例
```

## 獨立性

本專案是 Mousai Atelier 系列的一員，但完全獨立：自帶方法文件、範例與 AGPL-3.0 授權，不引用其他專案，也不要求先安裝任何技能。缺少網路或全文資料庫時，它以檢索計畫、篩選表與閱讀卡模板完成交付，並標明限制。版本與發布以本資料夾為單位，可直接抽成獨立倉庫。

## 客製化

可以改：

- `description` 的觸發詞與適用邊界。
- `references/writing-and-polish.md` 的術語表與語言風格。
- `references/review-and-response.md` 的評分維度與回覆模板。
- `examples/reading-card.example.md` 的欄位，換成你的領域習慣。

不要改壞：

- 誠信邊界：不發明引用、資料與審稿意見。
- 主張—證據—推理的三元結構。
- 潤色的事實鎖定與術語一致規則。
- 回覆信「感謝→重述→改動→位置→證據」的五步結構。

## 系列導覽

十個專案彼此獨立；你現在看的是第 03 個。只安裝這一個也能完整運作。

| # | 專案 | 一句話 |
|---|---|---|
| 01 | [Aeolus Reel](https://github.com/dirty1234dirty-dev/aeolus-reel) | 把故事、口播、需求變成有鏡頭語言的動畫與影片提示詞 |
| 02 | [Ares Tileforge](https://github.com/dirty1234dirty-dev/ares-tileforge) | 從遊戲企劃到 2D 可玩原型，管手感、關卡與數值 |
| 03 | **Clio Codex**（本專案） | 學術檢索、精讀、寫作、潤色、審稿回覆的完整流水線 |
| 04 | [Theia Figure](https://github.com/dirty1234dirty-dev/theia-figure) | 論文配圖從分析、定風格、出圖到可編輯 PPT |
| 05 | [Calliope Press](https://github.com/dirty1234dirty-dev/calliope-press) | 選題、調研、寫稿、去 AI 味、一稿多平台 |
| 06 | [Daedalus Deck](https://github.com/dirty1234dirty-dev/daedalus-deck) | 海報、信息圖、簡報、Logo、公眾號排版的視覺決策 |
| 07 | [Pygmalion Brush](https://github.com/dirty1234dirty-dev/pygmalion-brush) | 角色設定、風格蒸餾、漫畫分頁與批量出圖質檢 |
| 08 | [Hephaestus Patch](https://github.com/dirty1234dirty-dev/hephaestus-patch) | 變更計畫、合併衝突、架構圖、HTML 原型與 PR 梳理 |
| 09 | [Telchine Rig](https://github.com/dirty1234dirty-dev/telchine-rig) | Blender / Maya / ZBrush 的製作路線、檢查表與交接 |
| 10 | [Metis Foundry](https://github.com/dirty1234dirty-dev/metis-foundry) | 打造、驗證、評測、維護你自己的 Agent Skill |

## 由 OLITHM 製作

<p align="center">
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=clio-codex"><img src="https://img.shields.io/badge/OLITHM-olithm.com-D4A574?style=for-the-badge&logo=googlechrome&logoColor=white" alt="OLITHM 官方網站"></a>
  <a href="https://github.com/dirty1234dirty-dev?tab=repositories"><img src="https://img.shields.io/badge/GitHub-更多專案-0D1117?style=for-the-badge&logo=github&logoColor=white" alt="更多專案"></a>
</p>

Mousai Atelier 是 [OLITHM](https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=clio-codex) 的開源 Agent Skills 系列。若你需要 LLM API 中轉、下載工具、自動化或客製技能，歡迎從官網開始。

<!-- community:start -->
## 貢獻者與社群

<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/clio-codex/graphs/contributors">
    <img src="https://contrib.rocks/image?repo=dirty1234dirty-dev/clio-codex&max=100&columns=14" alt="Clio Codex · 學術寫作工坊 貢獻者" />
  </a>
</p>

[完整貢獻名單](https://github.com/dirty1234dirty-dev/clio-codex/graphs/contributors) · [系列貢獻牆](https://github.com/dirty1234dirty-dev/dirty1234dirty-dev/blob/main/CONTRIBUTORS.md)

這個技能由社群一起打磨：回報觸發錯誤、補充範例、修正文件，都會讓它更可靠。

- [參與貢獻](CONTRIBUTING.md)：問題回報、文件修正、範例補充、PR
- [行為準則](CODE_OF_CONDUCT.md)：讓討論保持專業與友善
- [安全性政策](SECURITY.md)：漏洞請私下回報，不要開公開 Issue
- [支援與贊助](SUPPORT.md)：取得協助、企業合作、贊助這個專案
- [Discussions](https://github.com/dirty1234dirty-dev/clio-codex/discussions)：提問、分享用法、投票選下一批功能

如果這個專案幫你省下時間，歡迎按 Star、分享給需要的人，或透過 [Buy Me a Coffee](https://buymeacoffee.com/dirty1234dj) 或 [olithm.com/me](https://www.olithm.com/me)（充值額度可同時用於 OlithmRouter 中轉，也視為贊助） 支持後續維護。
<!-- community:end -->

## 授權

本專案以 GNU AGPL-3.0 授權發布。所有文字、示例與程式均為原創；專案內不含其他專案的程式碼，也不標註來源。可自由使用、修改與再發布；若將修改版作為網路服務提供，必須依 AGPL 提供對應原始碼。

## English summary

Clio Codex is a standalone Agent Skill that runs an academic research pipeline end to end: scoping the question, designing a reproducible search, screening literature, building deep-reading cards, mapping claims to evidence, drafting, polishing without changing facts, running a mock review, and writing point-by-point response letters. It is journal-agnostic and treats specific venues only as formatting examples. Integrity rules are explicit: no invented references or data, a clear distinction between "not found" and "does not exist", and a request for source PDFs when full text is unavailable. All methods are documented in three references and a fictional reading-card example.

---

<details>
<summary>🔎 關鍵詞 / Keywords：學術寫作 Agent Skill · 文獻回顧 · 審稿回覆（點開展開）</summary>

**繁中**：學術寫作技能、學術 Agent Skill、文獻回顧、文獻檢索、精讀、閱讀卡、論文草稿、學術潤色、模擬審稿、審稿回覆信、研究計畫、引用查核、peer review

**English**: academic writing agent skill · literature review · paper reading cards · manuscript drafting · academic polishing · mock peer review · reviewer response letter · research proposal

</details>
