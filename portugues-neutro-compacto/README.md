# portugues‑neutro‑compacto

**Purpose:** Produce concise, neutral Brazilian Portuguese without slang.  This skill focuses on clarity and objectivity, making it ideal for technical explanations, documentation, reports, or any situation where professionalism matters but brevity is desired.

**Activation:** Activate by requesting a “pt neutro compacto” answer or saying “resumo em português”, “mais curto e claro”, “modo neutro”, or similar phrases.  The skill stays active until the user says “stop neutro”, “modo normal”, or selects a different skill.

## Installation

Install this skill using the [skills.sh CLI](https://skills.sh):

```bash
npx skills add Emiliano/portuguese-skills --skill portugues-neutro-compacto
```

**Key features:**

- **Neutral register:** Uses standard Portuguese grammar with no regional slang or colloquialisms.  Contractions like `pra`, `pro`, `tá`, and `a gente` may appear sparingly but never dominate.
- **Moderate compression:** Eliminates filler words and redundant phrases while keeping necessary connectors.  Subjects may be omitted when context is obvious.
- **No slang or humour:** This skill does not introduce slang or jokes.  It is suitable for clear, professional communication.
- **Technical preservation:** Keeps code, commands, service names, error messages, logs, API names, numbers, and identifiers untouched.  Protected terms remain in English when they are standard (e.g. `scope`, `Terraform state`).
- **Safety considerations:** Expands explanations rather than compressing when dealing with legal, HR, medical, or security topics.  Accuracy and clarity take priority over brevity.

**When to avoid:** This skill may sound too stiff in casual or highly informal conversation.  In those cases, consider `paulistano‑leve` or `paulistano‑compacto` for a lighter tone.

**Stopping:** End this mode by saying “stop neutro”, “modo normal”, or invoking another skill.