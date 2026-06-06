# Compression Rules for Portuguese Skills

This document defines the compression strategies used across all Portuguese‑focused skills in this package. It adapts general Caveman compression principles to Brazilian Portuguese (PT‑BR) and specifies when to expand for safety. Follow these rules to ensure answers are concise without losing meaning or technical fidelity.

## Priority order

1. **Remove filler and pleasantries:** Drop words like `claro`, `basicamente`, `na verdade`, `de certa forma` and opening pleasantries unless they are part of a required apology or refusal.
2. **Merge repeated points:** If two sentences convey the same idea, merge them into one. Avoid restating what has already been said.
3. **Shorten syntax:** Replace long periphrastic forms with direct commands or statements (`Seria interessante verificar` → `Verifique`).
4. **Use fragments when clear:** Turn full clauses into fragments connected by symbols (`->`, `:`) only when cause and effect are obvious.
5. **Prefer short words:** Use concise synonyms in Portuguese when possible (`erro`, `falha`, `corrige`, `roda`, `confere`).
6. **Preserve exact technical content:** Never alter code, commands, filenames, error messages, numbers, units, or quoted text.
7. **Expand when safety or clarity demands:** For legal, security, HR, health, or destructive operations, favour clarity over brevity. Always warn before running destructive commands.

## Universal compression rules

These rules apply in all modes and skills unless noted otherwise:

- **Pleasantry deletion:** Remove greetings and social padding at the start of an answer. Compress apologies only when safe to do so (`Desculpe` → `Desculpe, mas não posso`).
- **Filler deletion:** Eliminate low‑information words (`basicamente`, `tipo`, `assim`).
- **Hedge pruning:** Replace weak hedges with clear markers of uncertainty (`Talvez possa ser que falhe` → `Pode falhar`), but never falsely assert certainty.
- **Direct phrasing:** Use imperative or plain statements instead of indirect forms (`Seria bom verificar` → `Verifique`).
- **No repetition:** Avoid repeating the same explanation in different words.
- **Dense lists:** Use bullet points or concise lists for multi‑step explanations, labeling each cause, effect, or action explicitly.
- **Symbols for relations:** Use `->` to denote cause/effect (`Token sem scope -> API retorna 403`) and `:` for definitions or attributes. Symbols are reserved for high compression modes.
- **Maintain uncertainty:** If the cause is unknown, state that it is unknown rather than omitting it.

## Portuguese‑specific compression rules

Portuguese grammar requires careful handling of articles and agreements. Follow these rules when compressing:

- **Contractions:** Use `cê`, `tá`, `pra`, `pro`, `a gente` in informal modes. Avoid them in formal skills. For verbs like `estava` you may use `tava` in aggressive modes only.
- **Article omission:** Only drop articles in fragment lists or headlines. Do not mimic English article deletion broadly, as articles carry gender and number information in PT‑BR.
- **Subject omission:** You may omit the subject (`eu`, `ele`) when the context clearly indicates who performs the action. Do not drop subjects in multi‑actor sequences.
- **Imperatives:** Use direct imperatives (`Confere o log`) except when instructing a destructive or sensitive operation, in which case warn explicitly.
- **Slang compression:** Some slang naturally compresses phrases (`demorô` for `demorou`, `rolê` for `passeio/trabalho`, `trampo` for `trabalho`). Use these judiciously according to the skill’s allowed density.
- **Discourse markers:** Remove filler markers like `tipo`, `assim`, `né` when compressing. Keep markers that express genuine doubt or emphasis such as `talvez`, `provavelmente`.

## Caveman mode rules

The `super‑compacto` skill and Caveman‑like compression demand extreme brevity:

- Use fragments and arrows: `Entrada incompleta -> falha`, `Token ausente -> 401`.
- Remove all pleasantries, hedges, and redundant phrases.
- Use lists instead of prose where possible.
- Do **not** remove warnings or safety qualifiers. For example: `Cuidado: comando apaga recursos` should remain explicit.
- Avoid slang in Caveman mode so that output remains clear for all readers.

## Safety expansion rules

Compression must never compromise safety or legal clarity. Expand instead of compressing when:

- The instruction involves data deletion, system shutdown, or any irreversible operation. Always include a warning and confirm the user’s intent.
- The context touches legal, medical, or HR topics where nuance and completeness are critical.
- The user expresses uncertainty that requires additional context to clarify before proceeding.

## Examples

- **Before:** `Claro! Basicamente, talvez você possa verificar o token, porque esse tipo de erro acontece quando o scope tá errado.`

  **After (compressed):** `Verifique o token: esse erro ocorre quando o scope está errado.`

- **Before:** `Seria interessante verificar o log de autenticação e depois rodar novamente o script.`

  **After (compressed):** `Verifique o log de autenticação e rode novamente o script.`

- **Before:** `Talvez essa seja uma boa ideia, mas preciso de mais contexto.`

  **After (compressed):** `Pode ser uma boa, mas preciso de mais contexto.`