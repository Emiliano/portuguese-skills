# Portuguese Skills Package

This repository contains a collection of **Agent Skills** designed to rewrite or answer in **Brazilian Portuguese** while preserving technical precision and applying tailored compression and register settings.  The skills in this package were crafted by synthesising two in‑depth research reports:

1. **Caveman + Skill Pattern Reverse Engineering Report** — A study of token‑efficient “Caveman” compression patterns and the architecture of modular skills.  It provided insights on persistent transformation modes, trigger and stop behaviour, progressive disclosure, and strict preservation of code, commands, logs, and identifiers.  These findings guided our compression rules and overall skill architecture.
2. **São Paulo / East‑Zone Peripheral Brazilian Portuguese Register Research Report** — A sociolinguistic analysis of informal speech registers in São Paulo, including slang usage, register intensity levels, cultural references, and safety guardrails.  It informed the register modes, intensity scale, slang governance, and respect constraints.

By integrating the lessons from both reports, we designed a suite of skills that can compress and transform Portuguese text in a controlled manner.  Each skill balances brevity with clarity, keeps protected technical content untouched, and offers a range of regional flavours from neutral to strongly São Paulo‑inflected speech.  The package also includes a hybrid multi‑mode skill for fine‑grained control.

## Skills in This Repository

The package currently ships eight distinct skills.  Each skill lives in its own directory with a `SKILL.md` file containing the core instructions, an `agents/openai.yaml` file for UI metadata, and a `README.md` describing how and when to use the skill.  The skills are summarised below:

| Skill | Purpose |
| --- | --- |
| **sao‑paulo‑compact** | A multi‑mode skill that transforms text into compact Brazilian Portuguese with optional São Paulo flavour, peripheral markers, humour, or Caveman‑like brevity.  It provides a full register scale (Modes A–E) and intensity levels for precise control.  The skill comes with extensive reference documentation in the `references/` folder. |
| **das‑cavernas‑compacto** | An alternative multi‑mode skill with a Portuguese‑first approach, offering the same five‑mode system as sao‑paulo‑compact (Modes A–E) with Caveman‑style compression.  Currently in testing alongside São Paulo Compact.  Also includes reference documentation. |
| **paulistano‑leve** | Produces concise PT‑BR with a light touch of São Paulo slang and moderate compression.  It is suitable for friendly work chat and casual technical replies where clarity matters. |
| **paulistano‑compacto** | Applies strong compression and São Paulo slang without humour.  It uses selected slang terms to shorten expressions while always preserving technical nouns. |
| **paulistano‑agressivo** | Delivers ultra‑compressed, stylised, humorous answers using heavier slang and playful tone.  Despite the humour, it never caricatures or replaces technical terms with slang. |
| **portugues‑neutro‑compacto** | Compresses text into neutral Brazilian Portuguese without slang.  Ideal for summarising technical explanations in a concise but professional tone. |
| **portugues‑formal** | Rewrites responses in formal Portuguese with moderate compression and no slang.  It retains polite formulas where needed and is appropriate for high‑stakes, legal, HR, or medical contexts. |
| **super‑compacto** | Provides maximum brevity in Portuguese using fragments, lists, and cause/effect arrows while preserving all technical content.  It is useful when the user explicitly requests “super compacto” or Caveman‑like brevity. |

## Repository Structure

```
portuguese-skills/
├── README.md                   ← this document
├── skills.sh.json              ← grouping file for the skills.sh marketplace
├── sao-paulo-compact/          ← hybrid multi‑mode skill with references
│   ├── README.md
│   ├── SKILL.md
│   ├── agents/
│   │   └── openai.yaml
│   └── references/
│       ├── compression-rules.md
│       ├── register-levels.md
│       ├── slang-glossary.md
│       ├── preservation-rules.md
│       ├── safety-and-respect.md
│       ├── cultural-map.md
│       ├── examples.md
│       └── evaluation-rubric.md
├── das-cavernas-compacto/      ← hybrid multi‑mode skill with references
│   ├── README.md
│   ├── SKILL.md
│   ├── agents/
│   │   └── openai.yaml
│   └── references/
│       ├── compression-rules.md
│       ├── register-levels.md
│       ├── slang-glossary.md
│       ├── preservation-rules.md
│       ├── safety-and-respect.md
│       ├── cultural-map.md
│       ├── examples.md
│       └── evaluation-rubric.md
├── paulistano-leve/
│   ├── README.md
│   ├── SKILL.md
│   └── agents/openai.yaml
├── paulistano-compacto/
│   ├── README.md
│   ├── SKILL.md
│   └── agents/openai.yaml
├── paulistano-agressivo/
│   ├── README.md
│   ├── SKILL.md
│   └── agents/openai.yaml
├── portugues-neutro-compacto/
│   ├── README.md
│   ├── SKILL.md
│   └── agents/openai.yaml
├── portugues-formal/
│   ├── README.md
│   ├── SKILL.md
│   └── agents/openai.yaml
└── super-compacto/
    ├── README.md
    ├── SKILL.md
    └── agents/openai.yaml
```

Both **`sao-paulo-compact`** and **`das-cavernas-compacto`** skills include `references/` directories containing detailed documentation on compression rules, register levels, slang governance, preservation rules, safety and respect guidelines, cultural reference policy, examples, and evaluation rubric.  These documents are primarily for development and evaluation; the skills themselves load only the core instructions from `SKILL.md` at runtime.

## Skills.sh Grouping

The file `skills.sh.json` organises the skills into groups for display on the [skills.sh](https://skills.sh/) marketplace.  It follows the [skills.sh schema](https://skills.sh/schemas/skills.sh.schema.json) and defines categories with titles, descriptions, and lists of skill names.  The categories reflect the kinds of registers and compression available:

* **São Paulo Compact** – for the multi‑mode `sao‑paulo‑compact` skill with English‑language instructions, offering both compression and register control.
* **Das Cavernas Compacto** – for the alternative multi‑mode `das‑cavernas‑compacto` skill with Portuguese‑first approach, currently in testing alongside São Paulo Compact.
* **Paulistano** – for the three São Paulo‑flavoured single‑mode skills (`paulistano‑leve`, `paulistano‑compacto`, `paulistano‑agressivo`).  These are lighter‑weight alternatives to the hybrid skills when you only need a specific intensity.
* **Portuguese Formal & Neutral** – for standard and formal skills (`portugues‑neutro‑compacto`, `portugues‑formal`).
* **Compression** – for the `super‑compacto` skill that maximises brevity without adding regional markers.

## Creation Process

The development of these skills was guided by the two research reports cited above.  Key steps included:

1. **Hybrid design:** We chose a hybrid compression + register‑control architecture rather than a simple slang generator.  This allows the user to request different levels of informality and brevity while always preserving technical content.
2. **Mode and intensity scales:** Based on the São Paulo report, we established five intensity levels (0–4) and multiple modes (standard, light informal, peripheral, high‑stylisation, Caveman).  These controls prevent over‑styling and caricature.
3. **Slang governance:** We curated a glossary of slang terms, categorised them by safety, and set limits on density and placement to avoid stereotyping or misuse.
4. **Technical preservation:** We defined strict rules for leaving code, commands, identifiers, logs, Terraform/HCL, JSON/YAML, and error messages untouched.  These rules apply across all skills.
5. **Safety guardrails:** We added guidelines to prevent class prejudice, racialised assumptions, fake authenticity, and crime‑coded language.  The skills downgrade to formal registers in sensitive contexts.
6. **Reference documentation:** For the multi‑mode skills, we wrote detailed reference files with compression rules, register levels, slang glossary, preservation rules, safety/respect guidelines, cultural policy, examples, and evaluation rubric.  These documents support ongoing maintenance and human review.
7. **Grouping and metadata:** We provided per‑skill READMEs, `agents/openai.yaml` files for display metadata, and a `skills.sh.json` file to organise the skills into categories for easier discovery.

## Installation

You can install all the skills in this package at once using the [skills.sh CLI](https://skills.sh):

```bash
npx skills add Emiliano/portuguese-skills
```

Or install individual skills from this package using the `--skill` flag:

```bash
npx skills add Emiliano/portuguese-skills --skill <skill-name>
```

For example:

```bash
npx skills add Emiliano/portuguese-skills --skill sao-paulo-compact
```

## Using These Skills

1. Place the `portuguese-skills` directory (or its subfolders) into your agent's skills directory.  The agent will automatically discover each skill via its `SKILL.md` metadata.
2. See the README in each skill folder for activation phrases and usage guidelines.  For example, to trigger the `paulistano‑compacto` skill you can ask: *“Responda no paulistano compacto”*.
3. The `sao‑paulo‑compact` skill supports multiple modes; consult its README and reference files to select an appropriate intensity level.
4. Use the `skills.sh.json` file when publishing your skills to the skills.sh marketplace to ensure they are grouped correctly.

## Research Acknowledgement

These skills owe much to the research presented in the **Caveman + Skill Pattern Reverse Engineering Report** and the **São Paulo / East‑Zone Peripheral Brazilian Portuguese Register Research Report**.  Their insights into compression patterns, transformation modes, sociolinguistic variation, and safety considerations were indispensable in producing a balanced, respectful, and versatile set of Portuguese‑language skills.

Human review by native speakers familiar with São Paulo Portuguese is strongly recommended before deploying these skills widely.  Feedback from such reviewers can help refine slang usage, tone, and cultural sensitivity.