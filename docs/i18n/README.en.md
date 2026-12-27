# Lower English AI Rate (`lower-english-ai-rate`)

> 🌐 **Languages**: [简体中文](../../README.md) | **English** | [日本語](./README.ja.md) | [한국어](./README.ko.md)

A **Codex Skill** designed to review, diagnose, and revise English prose—such as articles, essays, scripts, emails, and newsletters—that sounds formulaic or machine-generated. It focuses on eliminating empty filler, templated syntax, over-engineered formatting, and missing authorial perspective while preserving your original meaning, factual accuracy, citations, and target register.

> [!NOTE]
> "AI rate" (`lower-english-ai-rate`) is simply user-friendly shorthand for reducing an AI-like writing style. **This Skill does not calculate or fabricate an "AI generation percentage," does not claim detector scores establish authorship, and makes no guarantee of passing third-party AI detectors.**

---

## Key Features

- **Three Flexible Modes**:
  - **Diagnosis Only**: Delivers an evidence-based audit quoting specific AI-like patterns in your draft without rewriting the text.
  - **Full Rewrite & Revision**: Restructures and polishes prose in order of repair priority while safeguarding your core message, audience, and tone.
  - **Locked-Wording Suggestions**: When exact wording cannot be altered directly (e.g., approved scripts or locked quotes), keeps the original text intact and provides actionable edit suggestions separately.
- **Seven-Layer Repair Framework**: Built on the companion guide [*How to Stop Writing Like an AI: A Practical Guide*](../../references/article-en-dsv-v2.md), addressing AI tells from 30-second surface cleanups to deep content and voice repairs rather than relying on outdated banned-word lists alone.
- **Strict Factual & Stylistic Guardrails**:
  - **Zero Hallucination**: Never invents facts, statistics, names, or anecdotes. Missing supporting evidence is explicitly flagged with `[NEEDS: ...]`.
  - **Domain Precision**: Preserves legitimate technical terms (e.g., *robust statistics*, *attack surface landscape*), necessary formality, citations, and functional lists.
  - **No Fake-Human Gimmicks**: Never injects deliberate typos, fabricated stories, or mechanical short/long sentence alternation to mimic human writing.

---

## The Seven-Layer Framework (Ordered by Repair Priority)

Most writers waste time swapping individual words while leaving deeper structural tells untouched. This Skill prioritizes fixes by return on effort:

| Priority | Layer | Core Issue | Repair Cost | What the Skill Does |
| :---: | :--- | :--- | :---: | :--- |
| **1st** | **L7 Residue** | Chat artifacts that should never ship | Lowest | Strips conversational prompt residue and assistant filler immediately. |
| **2nd** | **L6 Formatting** | Visually over-structured layout | Low | Removes excessive headings, mechanical bulleting, and decorative dividers while keeping functional lists. |
| **3rd** | **L1 Vocabulary** | Words carrying a machine fingerprint | Low | Replaces Tier 1 tells (`delve into`, `utilize`, `tapestry`, `testament`), breaks up Tier 2 clusters (`robust`, `seamless`, `pivotal`), and cuts Tier 3 zero-information throat-clearing (`It's worth noting that…`) using plain words—while keeping domain terms intact. |
| **4th** | **L2 Syntax** | Sentences built from templates | Medium | Dismantles negative parallelisms (*"It isn't just X, it's Y"*), trailing `-ing` clauses (*"…, highlighting its importance"*), reflexive rule-of-three triads, false ranges (*"From X to Y"*), and bloated nominalizations. |
| **5th** | **L3 Structure** | Predictable paragraph skeleton | Medium-High | Breaks repetitive paragraph formulas and symmetrical transitions so structure serves the argument. |
| **6th** | **L5 Voice** | No human perspective behind the prose | High | Restores clear authorial point of view and proportionate judgment matched to the target audience and genre. |
| **7th** | **L4 Content** | Vague claims with nothing concrete | Highest *(Most Important)* | Replaces generic assertions with supplied names, examples, mechanisms, consequences, or explicit `[NEEDS: ...]` markers. |

---

## Installation

Install this repository directly as a Codex Skill, or clone/copy the directory into `~/.codex/skills/lower-english-ai-rate/`:

```bash
mkdir -p ~/.codex/skills
git clone https://github.com/zhenghuiyu06/lower-english-ai-rate.git ~/.codex/skills/lower-english-ai-rate
```

The Skill entry point is [`SKILL.md`](../../SKILL.md), and the full seven-layer reference guide is located at [`references/article-en-dsv-v2.md`](../../references/article-en-dsv-v2.md).

---

## Usage Examples

Once installed, invoke the Skill in Codex using natural-language prompts (in English or Chinese):

- **Diagnosis Only (No Rewrite)**
  - `"Use lower-english-ai-rate to review this English draft—only point out the issues with examples, do not rewrite."`
  - `"用降低英文ai率检查这段英文，只指出问题，不改写。"`
- **Rewrite Preserving Facts & Citations**
  - `"Use lower-english-ai-rate to revise this English article while preserving all facts, technical terms, and quotes."`
  - `"用降低英文ai率改写这篇英文文章，保留事实和引文。"`
- **Locked Text / Edit Suggestions Only**
  - `"The wording of this English video script is locked—please list specific revision suggestions separately."`
  - `"这份英文视频脚本不能改动原文，请列出修改建议。"`

> [!TIP]
> Sharing your **target audience**, **genre** (e.g., academic essay, SaaS blog post, video script, executive email), and **must-keep terms or citations** helps the Skill calibrate tone and precision on the first pass.

---

## Repository Structure

```text
lower-english-ai-rate/
├── README.md                        # Primary documentation (Simplified Chinese)
├── SKILL.md                         # Codex Skill definition, workflow, and guardrails
├── references/
│   └── article-en-dsv-v2.md         # "How to Stop Writing Like an AI: A Practical Guide"
└── docs/
    └── i18n/
        ├── README.en.md             # English documentation
        ├── README.ja.md             # Japanese documentation
        └── README.ko.md             # Korean documentation
```

---

## Notes & Disclaimer

- **Limits on AI Detectors**: This Skill never reports a fabricated "AI percentage," never implies that AI detector scores prove authorship, and never guarantees lower detector scores. If you share a detector result, the Skill treats it only as one piece of stylistic feedback and notes its uncertainty.
- **Reference Material Verification**: The companion article in [`references/article-en-dsv-v2.md`](../../references/article-en-dsv-v2.md) is an original reference manuscript provided by the user. Any cited studies, statistics, time-sensitive claims, or external links within that reference should be independently verified before formal citation.
