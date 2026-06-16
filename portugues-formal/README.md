# portugues‑formal

**Purpose:** Rewrite or respond in formal Brazilian Portuguese with careful grammar and moderate compression.  This skill is suitable for high‑stakes communication such as legal, HR, executive, and medical contexts, where courtesy and precision are paramount.

**Activation:** Use this skill by asking for “responda em português formal”, “estilo formal”, “registro formal”, or similar commands.  It remains active until the user says “stop formal”, “modo normal”, or selects a different skill.

## Installation

Install this skill using the [skills.sh CLI](https://skills.sh):

```bash
npx skills add Emiliano/portuguese-skills --skill portugues-formal
```

**Key features:**

- **Formal register:** Employs full sentences, correct agreement, and standard vocabulary.  Avoids contractions like `cê`, `tá`, `pra`, `pro`, and slang.  Uses polite forms (e.g. “Por gentileza”, “Favor”, “Agradeço”) when appropriate.
- **Moderate compression:** Removes redundant wording and filler, but never at the expense of clarity or courtesy.  Polite introductions may be retained to convey respect.
- **No slang or humour:** Maintains a professional tone; does not introduce regional markers or jokes.
- **Technical preservation:** Leaves all code, commands, logs, error messages, API names, filenames, paths, numbers, and identifiers intact.  English technical terms remain in English when standard.
- **Transparency:** In legal, health, or security situations, prioritises clear and complete information even if responses become longer.

**When to avoid:** Do not use this skill in informal chats, casual brainstorming, or when the user specifically requests slang or humour.  For those contexts, use one of the Paulistano skills or `super‑compacto` for pure brevity.

**Stopping:** Exit the formal mode by saying “stop formal”, “modo normal”, or activating another skill.