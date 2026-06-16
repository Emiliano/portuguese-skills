# São Paulo Compact Skill

This repository contains a single agent skill named **São Paulo Compact**.  The
skill implements a hybrid **compression** and **register‑control** system for
Brazilian Portuguese (PT‑BR), inspired by two research reports:

* **Caveman + Skill Pattern Reverse Engineering Report** – analysed
  Matt Pocock/Julius Brussee “Caveman” skills to extract reusable patterns for
  token compression, persistent modes, triggers, and technical preservation.
* **São Paulo/East‑Zone Peripheral Brazilian Portuguese Register Research
  Report** – collected sociolinguistic information about informal speech in
  São Paulo, including slang, cultural references, and safety considerations.

Combining these studies, we designed a skill that can compress long answers
into concise PT‑BR, optionally add a light São Paulo informal tone, include
peripheral conversational markers on request, switch to humorous or ultra‑brief
“Caveman” styles, and always preserve code, commands, logs, Terraform
resources, API names, identifiers and other technical content.  It never tries
to impersonate a real person or “write like the quebrada”; rather it exposes
configurable registers that users can request by intensity level.

## Structure

```
sao-paulo-compact/
├── SKILL.md              # Main skill definition and instructions
├── agents/
│   └── openai.yaml       # Metadata for ChatGPT UI
├── references/
│   ├── compression-rules.md
│   ├── register-levels.md
│   ├── slang-glossary.md
│   ├── preservation-rules.md
│   ├── safety-and-respect.md
│   ├── cultural-map.md
│   ├── examples.md
│   └── evaluation-rubric.md
└── README.md            # This file
```

### Creation process

The skill was designed using the [Agent Skills specification](https://agentskills.io/specification)
as guidance.  The specification requires each `SKILL.md` to begin with a
YAML frontmatter including `name` and `description` and discourages extremely
long instructions (we kept ours under 500 lines).  We adopted the recommended
folder structure with an optional `references/` directory to hold detailed
documentation separate from the runtime logic.

We summarised the Caveman and São Paulo register research to devise:

* **Five intensity levels** (0–4) controlling compression, slang density, humor
  and grammar flexibility.
* **Five operating modes** (A–E) mapping to those levels: Standard PT‑BR,
  Light Paulista Informal, Peripheral Conversational, High‑Stylization/Humour,
  and Caveman Compression.
* **Compression rules** adapted to Portuguese (removing filler, pleasantries,
  hedges; using safe contractions; avoiding broad article deletion).
* **Register rules** defining which slang and contractions are allowed at each
  level and which are forbidden.
* **Technical preservation rules** protecting commands, code, logs, cloud
  names, Terraform/HCL constructs, identifiers and quoted text from any
  transformation.
* **Safety and respect guardrails** to avoid stereotyping or imitating
  specific communities or artists.
* **Cultural reference policy** describing how to draw inspiration from
  São Paulo’s cultural products without copying lyrics or voices.
* **Evaluation rubric** to test compression efficiency, clarity, technical
  precision, cultural plausibility, and other dimensions before release.

The `README.md` files at both the root and skill level explain how to use the
skill, its modes, and its design principles.  The `openai.yaml` file contains
metadata consumed by the ChatGPT UI.  The `skills.sh.json` file is omitted
here because this repository contains only one skill; grouping becomes
meaningful when multiple skills are distributed together.

## References

All detailed rules and examples live in the `references/` directory and are
linked from the main skill file.  These documents include:

* **compression-rules.md** – token compression taxonomy and examples.
* **register-levels.md** – definition of modes and intensity levels.
* **slang-glossary.md** – slang categories, density limits, and usage notes.
* **preservation-rules.md** – technical content that must never change.
* **safety-and-respect.md** – guardrails against stereotyping and unsafe
  output.
* **cultural-map.md** – allowed influences and forbidden imitations.
* **examples.md** – transformations across modes for sample inputs.
* **evaluation-rubric.md** – scoring criteria and test guidance.

Please consult these references for deeper guidance when applying the skill.

## Installation

Install this skill using the [skills.sh CLI](https://skills.sh):

```bash
npx skills add Emiliano/portuguese-skills --skill sao-paulo-compact
```

## Using the Skill

When installed into an agent, the skill is triggered when the user asks to
rewrite, shorten, compress, add Paulista flavour, or otherwise transform
answers in Brazilian Portuguese while preserving technical content.  The
default mode is **Light Paulista Informal** (Mode B).  Users can request
other modes by describing their desired intensity (“mais quebrada”, “bem
humorado”, “máxima compressão”) or by using the numeric levels 0–4.  The
skill persists the mode across turns until the user says “stop” or selects
another mode.

If you’d like to build additional skills or group multiple skills into
categories, refer to the [skills.sh customization guide](https://www.skills.sh/docs/customize) and the
Agent Skills specification.

