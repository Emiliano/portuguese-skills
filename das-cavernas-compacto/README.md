# das-cavernas‑compact

**Purpose:** Serve as a hybrid compression and register‑control skill for Portuguese.  This versatile skill compresses text, adds light São Paulo flavour when requested, introduces peripheral markers, allows optional humour, or maximises brevity with Caveman‑style fragments.  It is designed for users who need fine‑grained control over how concise or informal an answer should be.

**Activation:** Use this skill by asking to rewrite, translate, shorten, compress, or restyle text in Brazilian Portuguese while specifying the desired tone or mode.  Examples include:

- *“Transforme isso no modo São Paulo compacto”* – uses the default light informal mode.
- *“Mais quebrada, mas com respeito”* – selects a peripheral conversational mode.
- *“Engraçado estilo paulistano”* – activates the high‑stylisation humour mode.
- *“Caveman, pouca token”* – triggers the maximum brevity mode.
- *“Modo técnico sem gíria”* – downgrades to the standard mode.

The skill persists until the user says “stop”, “stop sao‑paulo compact”, “modo normal”, “sem modo”, “responde normal”, or picks another skill.

## Installation

Install this skill using the [skills.sh CLI](https://skills.sh):

```bash
npx skills add Emiliano/portuguese-skills --skill das-cavernas-compacto
```

**Key features:**

- **Multiple modes:** Five modes (A–E) mapped to intensity levels (0–4) control the amount of slang, humour, and compression:
  - **Mode A – Compact Standard PT‑BR:** concise, neutral Portuguese without slang.
  - **Mode B – Light Paulista Informal:** gentle São Paulo flavour with minimal slang.  Default.
  - **Mode C – Peripheral Conversational:** expressive and rhythmical with selected peripheral markers.
  - **Mode D – High‑Stylisation / Humor:** playful, humorous output with stronger slang and rhythm.
  - **Mode E – Caveman Compression:** extreme brevity using fragments and cause/effect arrows.
- **Intensity scale:** An intensity dial (0–4) maps to the modes above.  For example, “lightly informal” selects Level 1 (Mode B); “maximum Caveman” selects Level 4 (Mode E).
- **Smart mode selection:** The skill infers the desired mode from user wording (e.g. “no slang” → Mode A; “peripheral conversational” → Mode C).  It avoids caricature by using peripheral markers conservatively.
- **Slang governance:** Applies controlled slang from a curated glossary.  Limits density to prevent overuse and never replaces technical nouns with slang.  A bare `pá` is used only in humour mode, and only if explicitly requested.
- **Technical preservation:** Always preserves code blocks, inline code, CLI commands, filenames, paths, Terraform/HCL names, API names, JSON/YAML syntax, logs, stack traces, error messages, quoted text, numbers, units, versions, and any identifiers.  These are never altered unless the user explicitly asks to edit them.
- **Safety and respect:** Includes strong guardrails to avoid class prejudice, racialised assumptions, fake authenticity, “broken Portuguese” stylisation, crime‑coded language, and artist imitation.  Automatically downgrades to Mode A for legal, HR, medical, security, or destructive requests.
- **References:** The accompanying `references/` folder contains detailed documentation on compression rules, register levels, slang governance, preservation rules, safety guidelines, cultural policy, examples, and an evaluation rubric.  These references help maintain and evaluate the skill but are not loaded at runtime.

**When to use:** Choose this skill when you need maximum flexibility.  It can answer a neutral technical question concisely, rewrite an informal chat with São Paulo markers, add respectful humour, or compress a message to its bare essentials.  For simpler use cases or extremely tight token budgets, consider the more focused skills (`paulistano‑leve`, `paulistano‑compacto`, `paulistano‑agressivo`, `portugues‑neutro‑compacto`, `portugues‑formal`, or `super‑compacto`).

**Stopping:** Say “stop”, “stop sao‑paulo compact”, “modo normal”, “sem modo”, or select another skill to deactivate.