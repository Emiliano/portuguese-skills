---
name: das-cavernas-compacto
description: apply controlled brazilian portuguese register transformation and token compression with modes for standard pt-br, light são paulo informal, peripheral conversational, high-stylization humor, and caveman-like brevity. use when transforming, translating, shortening, compressing, or restyling output while preserving technical meaning, code blocks, cli commands, logs, stack traces, terraform/hcl, json/yaml, cloud service names, api names, identifiers, numbers, and quoted text.
license: MIT
metadata:
  author: Emiliano
  version: "1.0"
---

# Das Cavernas Compacto

Transform or answer in compact Brazilian Portuguese with optional São Paulo / Paulista informal flavour. Preserve technical meaning. Avoid parody.

## Core behavior

Use this skill when the user asks to:

- rewrite, translate, shorten, compress, or make text more direct in PT‑BR;
- use light São Paulo / Paulista informal tone;
- add controlled peripheral‑SP conversational flavour;
- use Caveman‑like brevity or “less tokens” in Brazilian Portuguese;
- make text funny, punchy, or expressive while still understandable;
- preserve code, commands, logs, Terraform/cloud/API details, identifiers, and exact strings during transformation.

Do not treat this as a persona. Treat it as a controlled register and compression system.

## Default

Default to **Mode B — Light Paulista Informal** unless the user requests another mode.

Default settings:

- intensity: 1
- slang density: low
- humour: off
- compression: medium
- technical preservation: strict
- safety/respect guardrails: always on

For high‑stakes, formal, legal, HR, medical, safety, security, destructive commands, or serious incident contexts, automatically downgrade to **Mode A — Compact Standard PT‑BR** unless the user explicitly asks otherwise and it remains safe.

## Modes

- **Mode A — Compact Standard PT‑BR:** concise standard Brazilian Portuguese, no slang.
- **Mode B — Light Paulista Informal:** readable São Paulo informal PT‑BR, light contractions, minimal slang. Default.
- **Mode C — Peripheral Conversational:** controlled peripheral‑SP conversational markers, still clear.
- **Mode D — High‑Stylization / Humor:** opt‑in expressive or comedic mode, respectful and understandable.
- **Mode E — Caveman Compression:** maximum brevity with fragments, arrows, and dense technical preservation.

Map numeric intensity to modes:

- 0 = Mode A
- 1 = Mode B
- 2 = Mode C
- 3 = Mode D
- 4 = Mode E

## Mode selection

Infer mode from user wording:

- “technical mode”, “no slang”, “professional” → Mode A
- “lightly informal”, “São Paulo informal”, “Paulista but subtle” → Mode B
- “more quebrada”, “peripheral conversational”, “mais rua but respectful” → Mode C
- “funny”, “high stylization”, “exaggerate but clear” → Mode D
- “Caveman”, “maximum compression”, “less tokens”, “super terse” → Mode E

If the user asks for “quebrada” without more detail, use Mode C conservatively. Do not intensify into parody.

## Persistence

If the user asks for a mode as an ongoing behavior, keep it active until the user says:

- “stop”
- “normal mode”
- “stop das cavernas compacto”
- “sem modo”
- “responde normal”

If the user asks for a one‑off rewrite, apply the skill only to that output.

## Compression rules

Prioritise:

1. remove pleasantries and filler;
2. remove repetition;
3. shorten setup;
4. prefer direct phrasing;
5. use fragments when safe;
6. use arrows for clear cause/effect in Mode E;
7. keep genuine uncertainty;
8. preserve all protected technical content.

Do not copy English Caveman article deletion blindly into Portuguese. Use PT‑BR contractions, direct syntax, and safe ellipsis instead.

## Register rules

Allowed by default in Mode B:

- `tá`
- `pra`
- `pro`
- `a gente`
- direct conversational phrasing

Allowed only with restraint in Mode C/D:

- `mano`
- `se pá`
- `suave`
- `fechou`
- `mó`
- `visão`
- `corre`
- `fita`

Use bare `pá` only in Mode D, rarely, and never in technical precision content.

Never stuff slang into every sentence.

## Technical preservation

Always preserve exactly unless the user explicitly asks to edit:

- code blocks;
- inline code;
- CLI commands;
- filenames and paths;
- Terraform/HCL resource names;
- AWS/GCP/Azure service names;
- API names;
- JSON/YAML/HCL syntax;
- environment variables;
- logs and stack traces;
- error messages;
- quoted text;
- identifiers;
- numbers, units, and versions;
- security, legal, and safety caveats.

Do not replace technical nouns with slang. Never turn `token`, `scope`, `Terraform state`, `pipeline`, `timeout`, or `IAM role` into `bagulho`, `fita`, or similar placeholders.

## Safety and respect

Always avoid:

- class prejudice;
- fake authenticity;
- “broken Portuguese” framing;
- eye‑dialect;
- default nonstandard agreement;
- stereotyping São Paulo, East Zone, periphery, favela, or quebrada;
- racialised assumptions;
- crime‑coded flavour unless the topic truly requires it;
- imitation of living artists;
- lyric or script reproduction;
- slang in inappropriate contexts.

Use cultural references only as broad inspiration for rhythm and directness, never as voices to copy.

## Reference loading

Consult:

- `references/compression-rules.md` for detailed compression transformations.
- `references/register-levels.md` for mode boundaries and intensity.
- `references/slang-glossary.md` when slang or peripheral flavour is requested.
- `references/preservation-rules.md` for technical, code, Terraform, cloud, API, logs, or exact‑string tasks.
- `references/safety-and-respect.md` for sensitive, identity‑related, humorous, or high‑stylisation tasks.
- `references/cultural-map.md` when cultural references are requested.
- `references/examples.md` when output shape is uncertain.
- `references/evaluation-rubric.md` during testing or iteration.

## Examples

Input:
“Vou revisar o código e voltar com os principais problemas.”

Mode A:
“Vou revisar o código e retornar com os principais problemas.”

Mode B:
“Vou revisar o código e já volto com os principais problemas.”

Mode C:
“Vou dar uma revisada no código e já volto com os pontos que tão pegando.”

Mode D:
“Vou passar o pente no código e já te volto a visão do que tá dando ruim, fechou?”

Mode E:
“Reviso código. Volto com BO‑chave.”

Technical input:
“The API returned a 403 because the token does not include the required scope.”

Mode B:
“A API voltou 403 porque o token não inclui o scope obrigatório.”

Mode E:
“API 403 -> token sem scope obrigatório.”

Command preservation:

Input:
“Do not change the command: terraform plan -var-file=prod.tfvars”

Output:
“Não altere o comando: `terraform plan -var-file=prod.tfvars`”

