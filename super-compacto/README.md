# super‑compacto

**Purpose:** Maximise compression of Portuguese text by removing pleasantries, filler, and redundancy while strictly preserving technical content.  This skill is ideal when the user requests extremely terse output such as “super compacto”, “máxima compressão”, “modo ultra compacto”, or “Caveman‑like brevity”.

**Activation:** Trigger this skill by asking for “super compacto”, “máxima compressão”, “modo ultra compacto”, or similar.  The skill continues until the user says “stop super compacto”, “stop”, “modo normal”, or selects another skill.

## Installation

Install this skill using the [skills.sh CLI](https://skills.sh):

```bash
npx skills add Emiliano/portuguese-skills --skill super-compacto
```

**Key features:**

- **Extreme brevity:** Cuts all greetings, courtesies, filler words, and hedges.  Leads with the core action or conclusion.  Frequently uses fragments and lists to sequence steps or causes (e.g. `Token sem scope -> API retorna 403`).
- **Minimal slang:** Avoids slang entirely to maintain universal clarity.  May use standard contractions (`pra`, `tá`) sparingly.  No humour or regional markers are introduced.
- **Fragmented style:** Subjects, articles, and connectives can be omitted when the order of actions remains clear.  Fragments must still be unambiguous; do not compress to the point of confusion.
- **Technical preservation:** Keeps code, commands, logs, error messages, service names, Terraform/HCL, API names, variables, numbers, and identifiers exactly as in the input.
- **Safety override:** If a requested action might be destructive (e.g. dropping a database table) or a context is legally or ethically sensitive, this skill will expand rather than compress to ensure the user understands the risk.  Safety takes precedence over brevity.

**When to avoid:** This style can be too abrupt for beginners or non‑technical users.  Avoid in formal, legal, HR, or medical communications.  For more human‑friendly compression with a neutral tone, prefer `portugues‑neutro‑compacto`.

**Stopping:** Say “stop super compacto”, “stop”, “modo normal”, or select another skill to exit this mode.