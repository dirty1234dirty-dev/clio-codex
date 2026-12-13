<div align="center">
  <img src="assets/banner.jpg" alt="Clio Codex — Mousai Atelier 03" width="100%">
</div>

<h1 align="center">Clio Codex · Research Pipeline</h1>

<p align="center"><b>Run an academic project as a traceable pipeline — from research question to response letter, with citations that survive scrutiny.</b></p>

<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/clio-codex"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-clio--codex-0D1117?style=flat-square&logo=github&logoColor=white"></a>
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=clio-codex"><img alt="OLITHM" src="https://img.shields.io/badge/OLITHM-olithm.com-4F9DFF?style=flat-square&logo=googlechrome&logoColor=white"></a>
  <img alt="Agent Skill" src="https://img.shields.io/badge/Agent%20Skill-Mousai%20Atelier-8B5CF6?style=flat-square">
  <img alt="AGPL-3.0" src="https://img.shields.io/badge/license-AGPL--3.0-3DA639?style=flat-square">
  <img alt="Version" src="https://img.shields.io/badge/version-1.1.0-blue?style=flat-square">
</p>

<p align="center"><b>English</b> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.zh-CN.md">简体中文</a></p>

<p align="center">Part of <b>Mousai Atelier</b> — ten standalone Agent Skills. Built by <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=clio-codex">OLITHM</a>.</p>

---

## OlithmRouter · Unified LLM API Gateway

<div align="center">
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=clio-codex">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/router-banner-dark.png">
      <img src="assets/router-banner-light.png" alt="OlithmRouter — unified LLM API gateway: one key for GPT, Claude, and Gemini" width="100%">
    </picture>
  </a>
</div>

Every skill in this series is built and maintained by OLITHM, and agents need a dependable model endpoint to run on. [**OlithmRouter**](https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=clio-codex) is our own **unified LLM API gateway**: **one API key, one Base URL**. A single domain speaks the **OpenAI, Anthropic, and Gemini** protocols natively and serves GPT, Claude, Gemini, Grok, DeepSeek, GLM, Kimi, and more. Codex, Claude Code, Gemini CLI, and OpenCode connect by changing one line of Base URL. Stable groups hold a 99%+ availability rate, failover happens only when an upstream really errors, models are never silently downgraded, and usage is metered and itemised.

<p>
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=clio-codex"><img alt="Website" src="https://img.shields.io/badge/website-olithm.com-4F9DFF?style=flat-square&logo=googlechrome&logoColor=white"></a>
  <a href="https://olithm.com/models?utm_source=github&utm_medium=repo&utm_campaign=clio-codex"><img alt="Model catalog" src="https://img.shields.io/badge/models-live%20pricing-2EA043?style=flat-square"></a>
  <a href="https://olithm.com/docs?utm_source=github&utm_medium=repo&utm_campaign=clio-codex"><img alt="API docs" src="https://img.shields.io/badge/API%20docs-quick%20start-0A84FF?style=flat-square"></a>
  <a href="https://github.com/dirty1234dirty-dev/OLAPIConnect"><img alt="One-click Windows client" src="https://img.shields.io/badge/Windows%20client-one--click%20setup-0078D4?style=flat-square&logo=windows&logoColor=white"></a>
</p>

---

## What it is

Clio Codex is a standalone Agent Skill that turns academic work into an ordered pipeline with concrete deliverables. It is journal-agnostic: any field and any venue can use it, and specific journals appear only as formatting examples.

- Scope the research question and write a reproducible search strategy.
- Screen literature with an inclusion/exclusion matrix, an evidence table, and a claim-to-source map.
- Deep-read core papers into reading cards with page numbers and figure locations.
- Build the argument and section outline before drafting.
- Polish language while locking facts and terminology.
- Run a mock review across importance, validity, clarity, and evidence.
- Answer reviewers point by point and produce a revision checklist and package.

## Who it is for

**Good fit:** Researchers writing a literature review, manuscript, or proposal; authors turning a Chinese draft into academic English; teams preparing reviewer responses and revision packages; anyone who wants a self-review before submission.

**Not a fit:** Slide or poster layout, hands-on statistics software tutorials, or submission-system account problems. Those are outside this skill's boundary.

## What you get

- A research question, scope, and deliverable that agree with each other.
- A search log that another person can rerun.
- Reading cards for every core paper.
- An argument map where every claim has a source or an explicit gap.
- A response letter with a location and evidence for every reviewer point.

## Install in 30 seconds

Each project is one self-contained folder. Copy it into your agent's skills directory and keep the folder name as the skill name.

```bash
git clone https://github.com/dirty1234dirty-dev/clio-codex.git

<!-- community-badges:start -->
<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/clio-codex/graphs/contributors"><img alt="Contributors" src="https://img.shields.io/github/contributors/dirty1234dirty-dev/clio-codex?style=flat-square"></a>
  <a href="CONTRIBUTING.md"><img alt="PRs welcome" src="https://img.shields.io/badge/PRs-welcome-8B5CF6?style=flat-square"></a>
  <a href="https://github.com/dirty1234dirty-dev/clio-codex/discussions"><img alt="Discussions" src="https://img.shields.io/badge/discussions-open-4F9DFF?style=flat-square&logo=github"></a>
  <a href="https://www.olithm.com/me"><img alt="Sponsor OLITHM" src="https://img.shields.io/badge/sponsor-OLITHM-8B5CF6?style=flat-square"></a>
</p>
<!-- community-badges:end -->

# Claude Code
mkdir -p "$HOME/.claude/skills"
cp -R clio-codex ~/.claude/skills/clio-codex

# Codex
mkdir -p ~/.codex/skills
cp -R clio-codex ~/.codex/skills/clio-codex

# OpenCode (project-local)
mkdir -p .opencode/skills
cp -R clio-codex .opencode/skills/clio-codex
```

For other clients that support Agent Skills, copy the same folder into that client's skills directory; use the client's official documentation for the exact path. Open a new session after installing.

## Quick start

Ask naturally. These prompts are intended to route here:

- Build a literature review on this topic and verify every citation.
- Polish this Chinese draft into academic English without changing the terminology.
- Write a response letter to these reviewer comments.

The first prompt writes the question and search string, then screens and builds an evidence table before checking citations. The second builds a terminology and fact table before rewriting sentence by sentence. The third classifies comments, then answers each with thank, restate, change, location, and evidence.

## Demo

<p align="center">
  <a href="assets/demo.mp4"><img src="assets/demo.webp" alt="Clio Codex · Research Pipeline 15-second autoplay demo" width="100%"></a>
</p>

<sub>The 960×540, 20 fps WebP loops automatically. Click it to open the MP4 with audio (1280×720).</sub>

## How auto-trigger works

The agent reads only `name` and `description` from `SKILL.md` to decide whether to load this skill. The description packs four things into one line: the capability, English intent phrases, bilingual trigger words, and boundaries. That is why you can describe the task instead of calling a command.

The skill is selected when your request matches that intent. If it does not trigger, name it once explicitly, for example: “Use the Clio Codex skill to ...”. Then confirm that the installed folder is named `clio-codex`.

## Workflow

| Stage | Output | Done when |
|---|---|---|
| 1. Scope | Question, scope, task type | Question, scope, and deliverable agree |
| 2. Search | Databases, keywords, synonyms, search log | Search is reproducible and hit counts reconcile |
| 3. Screen | Inclusion/exclusion and screening matrix | Every exclusion has a reason |
| 4. Deep read | Reading cards with page locations | Every core paper has a card |
| 5. Argue | Claim-evidence-reasoning and outline | Every claim has a source or a marked gap |
| 6. Draft | Sections with distinct jobs; numbers have sources | Citations and reference list match one to one |
| 7. Polish | Fact lock and terminology table | Numbers and terms do not change |
| 8. Review and respond | Mock review, point-by-point reply, revision package | Every comment has a location and evidence |

## Quality gates

- No invented references, data, or reviewer comments.
- A clear distinction between “not found” and “does not exist”.
- When full text is unavailable, the skill asks for a PDF instead of guessing.
- Polishing changes language only; facts, numbers, and terms are locked.

## Common failure modes

- A citation list that looks complete but cannot be traced to a source.
- A literature review that summarizes papers without building an argument.
- A response letter that thanks reviewers but never says what changed.
- Terminology drift between sections.

## Repository layout

```text
clio-codex/
├── SKILL.md                      # Auto-trigger entry and eight-stage workflow
├── README.md                     # This page (English)
├── README.zh-TW.md               # Traditional Chinese guide
├── README.zh-CN.md               # Simplified Chinese guide
├── LICENSE                       # AGPL-3.0
├── assets/
│   ├── banner.jpg                # 1600×500 series banner
│   ├── demo.png                  # 1792×1024 key visual
│   ├── demo.mp4                  # 15-second, 720p demo (with audio)
│   └── demo.webp                  # 15-second autoplay WebP (20 fps)
├── references/
│   ├── literature-review.md      # Question, search, screening, evidence, citation checks
│   ├── writing-and-polish.md     # Argument, sections, paragraphs, de-AI polish
│   └── review-and-response.md    # Mock review, comment classes, response letters
└── examples/
    ├── prompts.md                # Six prompts that route here
    └── reading-card.example.md   # A fictional reading-card example
```

## Independence

This repository is one self-contained folder. It has no runtime dependencies and no paid API. Without network or full text it asks for PDFs and clearly marks the limits of the deliverable.

## Customization

You can change:

- Edit trigger words and boundaries in `description`.
- Replace the terminology table and language style in `references/writing-and-polish.md`.
- Adjust review dimensions and response templates in `references/review-and-response.md`.
- Change the fields in `examples/reading-card.example.md` to match your field.

Keep these invariants:

- Keep the integrity boundary: no invented citations, data, or review comments.
- Keep the claim-evidence-reasoning structure.
- Keep fact locking and terminology consistency during polish.
- Keep the five-step response structure: thank, restate, change, location, evidence.

## Mousai Atelier

Mousai Atelier is a set of ten independent, auto-triggering Agent Skills. Each folder installs and ships on its own; use only the ones you need.

| # | Skill | What it delivers |
|---|---|---|
| 01 | [Aeolus Reel](https://github.com/dirty1234dirty-dev/aeolus-reel) | Shot tables, style locks, video prompts, edit QA |
| 02 | [Ares Tileforge](https://github.com/dirty1234dirty-dev/ares-tileforge) | 2D playable slice, sprites, level pacing, balance |
| 03 | [**Clio Codex** (this project)](https://github.com/dirty1234dirty-dev/clio-codex) | Literature review, reading cards, drafts, review replies |
| 04 | [Theia Figure](https://github.com/dirty1234dirty-dev/theia-figure) | Figure contracts, journal-style figures, editable PPTX |
| 05 | [Calliope Press](https://github.com/dirty1234dirty-dev/calliope-press) | Topics, research, long-form drafts, de-AI editing |
| 06 | [Daedalus Deck](https://github.com/dirty1234dirty-dev/daedalus-deck) | Posters, infographics, decks, logos, article layout |
| 07 | [Pygmalion Brush](https://github.com/dirty1234dirty-dev/pygmalion-brush) | Character sheets, style distillation, batch QC |
| 08 | [Hephaestus Patch](https://github.com/dirty1234dirty-dev/hephaestus-patch) | Change plans, merge triage, diagrams, PR summaries |
| 09 | [Telchine Rig](https://github.com/dirty1234dirty-dev/telchine-rig) | Blender / Maya / ZBrush routes, checklists, handoff |
| 10 | [Metis Foundry](https://github.com/dirty1234dirty-dev/metis-foundry) | SKILL.md, triggers, routing tests, evaluation, maintenance |

<!-- community:start -->
## Contributors and community

<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/clio-codex/graphs/contributors">
    <img src="https://contrib.rocks/image?repo=dirty1234dirty-dev/clio-codex&max=100&columns=14" alt="Clio Codex contributors" />
  </a>
</p>

[Full contributor list](https://github.com/dirty1234dirty-dev/clio-codex/graphs/contributors) · [Series contributors wall](https://github.com/dirty1234dirty-dev/dirty1234dirty-dev/blob/main/CONTRIBUTORS.md)

This skill is polished by its community: trigger bug reports, extra examples, and documentation fixes all make it more reliable.

- [Contributing](CONTRIBUTING.md): bug reports, documentation fixes, examples, and pull requests
- [Code of Conduct](CODE_OF_CONDUCT.md): keep discussions professional and welcoming
- [Security policy](SECURITY.md): report vulnerabilities privately, never in a public issue
- [Support and sponsorship](SUPPORT.md): get help, discuss partnerships, sponsor the project
- [Discussions](https://github.com/dirty1234dirty-dev/clio-codex/discussions): ask questions, share usage, vote on the roadmap

If this project saves you time, star it, share it with someone who needs it, or support maintenance through [Buy Me a Coffee](https://buymeacoffee.com/dirty1234dj) or [olithm.com/me](https://www.olithm.com/me) (credit top-ups are usable through the OlithmRouter relay and count as sponsorship).
<!-- community:end -->

## License

AGPL-3.0. See [LICENSE](LICENSE). You may use, modify, and redistribute this skill under the GNU Affero General Public License v3.0; if you make a modified version available over a network, you must offer its corresponding source.

## Made by OLITHM

[OLITHM](https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=clio-codex) builds agent skills, LLM tooling, and cross-platform software. Visit [olithm.com](https://olithm.com/) for products, services, and support.

If this skill saves you time, star the repository or share it with someone who needs it.

---

## Star history

<p align="center">
  <a href="https://star-history.com/#dirty1234dirty-dev/clio-codex&Date">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=dirty1234dirty-dev/clio-codex&type=Date&theme=dark">
      <img src="https://api.star-history.com/svg?repos=dirty1234dirty-dev/clio-codex&type=Date" alt="Star history of clio-codex" width="600">
    </picture>
  </a>
</p>

<details>
<summary>🔎 關鍵詞 / Keywords：學術寫作 Agent Skill · 文獻回顧 · 審稿回覆（點開展開）</summary>

**繁中**：學術寫作技能、學術 Agent Skill、文獻回顧、文獻檢索、精讀、閱讀卡、論文草稿、學術潤色、模擬審稿、審稿回覆信、研究計畫、引用查核、peer review

**English**: academic writing agent skill · literature review · paper reading cards · manuscript drafting · academic polishing · mock peer review · reviewer response letter · research proposal

</details>
