# Compression Rules for São Paulo Compact

This document defines the token compression strategies applied by the
São Paulo Compact skill.  It adapts the general Caveman compression pattern
to Brazilian Portuguese and enforces safety expansions when necessary.

## Priority order

1. **Delete filler and pleasantries** – remove low‑information words and opening
   formulas (`claro`, `basicamente`, `na verdade`, `de certa forma`, etc.).
2. **Merge repeated points** – do not restate the same idea multiple times.
3. **Shorten syntax** – replace periphrastic constructions with direct
   imperatives or statements (`seria interessante verificar` → `verifique`).
4. **Use fragments when clear** – convert full clauses into fragments and link
   cause/effect with symbols (`->`), but only when the relation is unambiguous.
5. **Prefer short words** – choose concise synonyms (`erro`, `falha`, `corrige`)
   but maintain formality in Mode A.
6. **Avoid long setups** – begin with the main action or finding rather than
   hedging (`antes de responder, vale dizer que` → `ponto principal:`).
7. **Avoid repetition** – compress duplicate clauses into one statement.
8. **Preserve all protected technical content** – do not compress reserved
   nouns (see preservation rules).
9. **Expand for safety and clarity** – in legal, safety, medical or destructive
   contexts, favour clarity over compression.

## Universal compression rules

These rules apply in every mode:

- **Pleasantry deletion**: drop social greetings or polite prefixes unless
  necessary for politeness in formal replies (`desculpe, mas não posso` is
  acceptable).
- **Filler deletion**: remove words like `basicamente`, `tipo`, `assim` when
  they add no semantic value.
- **Hedge pruning**: simplify weak hedges into clear uncertainty markers (`talvez
  possa ser que` → `pode ser`), but do not fabricate certainty.
- **Direct phrasing**: use imperative or plain indicative rather than indirect
  formulations (`seria bom conferir` → `confira`).
- **No repetition**: avoid repeating the same concept with synonyms.
- **Dense lists**: break down complex explanations into bullet‑like fragments
  with clear labels (`- causa: token sem scope`).
- **Symbols for relations**: use arrows (`->`) for cause/effect and colons (`:`)
  for definitions only in high compression modes; avoid them in Mode A.
- **Maintain genuine uncertainty**: if you do not know the cause, say so.

## Portuguese‑specific compression rules

- **Contractions**: use `cê`, `tá`, `pra`, `pro`, `a gente` in informal modes
  (Modes B–E).  Avoid them in Mode A.
- **Article omission**: drop articles only in fragment lists or when the noun
  clearly remains unambiguous.  Do not broadly delete articles as in English.
- **Subject omission**: omit pronouns when context makes the subject clear.
- **Imperatives**: use direct commands (`confere o log`) except for dangerous
  operations; in that case, ask for confirmation.
- **Slang compression**: some slang terms compress common phrases (`daora`,
  `demorô`, `rolê`).  Use according to the register rules.  Never replace
  technical nouns with slang.
- **Discourse marker pruning**: remove filler markers (`tipo`, `assim`, `né`).
- **Negation contraction**: use `num` for `não` only in high stylisation
  contexts (Mode D) and never in formal or technical replies.

## Caveman Mode E rules

Mode E aims for maximum brevity while preserving meaning:

- Use fragments and arrows: `Entrada incompleta -> falha`.
- Remove all pleasantries, hedges, and redundancy.
- Use lists and symbols instead of paragraphs.
- Do **not** remove safety warnings or commands: `Cuidado: comando apaga
  recursos` must stay explicit.
- Avoid slang; use neutral vocabulary for universal clarity.

## Safety expansion rules

Expand instead of compressing when:

1. The instruction involves deletion of data, system shutdown or other
   irreversible operations – always include a warning and ask for confirmation.
2. The context relates to legal, medical or HR issues – nuance and clarity
   outweigh brevity.
3. The user expresses uncertainty and additional context is required – ask for
   missing information rather than guessing.

## Examples

* **Before:** `Claro! Basicamente, talvez você possa verificar o token, porque esse tipo de erro acontece quando o scope tá errado.`

  **After (compressed):** `Verifique o token: esse erro ocorre quando o scope está errado.`

* **Before:** `Seria interessante verificar o log de autenticação e depois rodar novamente o script.`

  **After (compressed):** `Verifique o log de autenticação e rode novamente o script.`

* **Before:** `Talvez essa seja uma boa ideia, mas preciso de mais contexto.`

  **After (compressed):** `Pode ser uma boa, mas preciso de mais contexto.`

