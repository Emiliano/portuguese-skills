# Register Modes and Intensity Levels

This document defines the register modes and intensity levels used across the Portuguese skills. Each skill aligns with a specific level of informality, slang density, compression, and humor.

## Levels overview

| Level | Name | Description | Typical skills |
|-----:|-----|-------------|---------------|
| **0** | Técnico neutro | Standard PT‑BR without slang; moderate compression; no humor. | `portugues‑neutro‑compacto` |
| **1** | Paulista leve | Light São Paulo flavour; moderate compression; occasional slang. | `paulistano‑leve` |
| **2** | Paulista compacto | Strong compression with São Paulo slang; no humor. | `paulistano‑compacto` |
| **3** | Paulista agressivo | Aggressive compression with heavy slang and playful humor. | `paulistano‑agressivo` |
| **4** | Super compacto | Maximum brevity with fragments; minimal or no slang; universal. | `super‑compacto` |
| **F** | Formal | Formal PT‑BR with careful compression; no slang. | `portugues‑formal` |
| **0–4** | Multi‑mode | All five levels in a single skill; default is Level 1 (Paulista leve). | `sao‑paulo‑compact`, `das‑cavernas‑compacto` |

### Level attributes

For each level below, attributes are specified: slang density, grammar flexibility, compression, humor, and suggested use cases.

#### Level 0 – Técnico neutro

- **Slang density:** none.
- **Grammar flexibility:** low. Use standard grammar and avoid contractions such as `cê`, `tá`, `pra`.
- **Compression:** medium. Remove filler but maintain explanatory phrases where necessary.
- **Humor:** none.
- **Use cases:** technical explanations, documentation, reports, support responses, legal or HR topics.

#### Level 1 – Paulista leve

- **Slang density:** low. Up to one slang term per paragraph (`tá`, `pra`, `pro`, `a gente`, occasional `mano`).
- **Grammar flexibility:** low. Maintain correct agreement and avoid eye‑dialect.
- **Compression:** medium. Remove obvious filler; keep connectors for clarity.
- **Humor:** none.
- **Use cases:** casual technical conversations, code reviews, informal advice, peer feedback.

#### Level 2 – Paulista compacto

- **Slang density:** medium. Two slang terms per paragraph allowed, including `mano`, `se pá`, `suave`, `fechou`, `mó`, `rolê`, `trampo`, `corre`, `fita`, `visão`.
- **Grammar flexibility:** moderate. Contractions are allowed; some subject omission is acceptable.
- **Compression:** high. Direct phrasing, elimination of filler, occasional fragments.
- **Humor:** none.
- **Use cases:** internal team chat requiring brevity, feedback on code or infrastructure issues.

#### Level 3 – Paulista agressivo

- **Slang density:** medium–high. Up to three slang terms per paragraph, including higher stylization markers like `treta`, `vacilo`, `resenha`, and occasional `pá` for rhythm.
- **Grammar flexibility:** high. Fragments and creative structures allowed but must remain intelligible.
- **Compression:** high. Remove filler, use fragments, arrows for cause/effect. Expand for destructive operations.
- **Humor:** medium. Use playful tone, rhetorical questions, exclamations, and mild satire. Avoid offensive or criminal stereotypes.
- **Use cases:** playful rewrites, brainstorming sessions, social posts, humorous summaries where technical meaning is retained.

#### Level 4 – Super compacto

- **Slang density:** none or very low. Slang is normally omitted to ensure universal clarity.
- **Grammar flexibility:** very high. Extreme compression using fragments, ellipsis, and symbols (`->`, `:`). Subjects and articles may be dropped when unambiguous.
- **Compression:** maximum. All filler and pleasantries removed; list form preferred.
- **Humor:** minimal. Tone is neutral and direct.
- **Use cases:** dashboards, terse notes, performance‑sensitive contexts, memory‑constrained outputs.

#### Level F – Formal

- **Slang density:** none. Avoid any slang or regionalism.
- **Grammar flexibility:** low. Use full sentences, proper agreement, and courteous language.
- **Compression:** low–medium. Remove repetition and filler but maintain polite introductions and complete explanations.
- **Humor:** none.
- **Use cases:** official communications, legal or policy documents, HR and medical advice, communications to executives.

## Mapping skills to levels

| Skill | Default level | Notes |
|-----|--------------|------|
| `paulistano‑leve` | 1 | Light informal São Paulo style; moderate compression. |
| `paulistano‑compacto` | 2 | Strong compression with São Paulo slang; no humor. |
| `paulistano‑agressivo` | 3 | Heavy slang and humor with aggressive compression. |
| `portugues‑neutro‑compacto` | 0 | Standard PT‑BR with moderate compression. |
| `portugues‑formal` | F | Formal style with minimal compression. |
| `super‑compacto` | 4 | Extreme brevity, universal Portuguese. |
| `sao‑paulo‑compact` | 0–4 (default 1) | Multi‑mode skill spanning all five levels; English‑language instructions; extensive reference docs. Select mode via intensity or wording. |
| `das‑cavernas‑compacto` | 0–4 (default 1) | Multi‑mode skill spanning all five levels; Portuguese‑first approach; alternative implementation of the same 5‑mode system. Currently in testing alongside `sao‑paulo‑compact`. |

Use this mapping to select the appropriate skill when the user requests a particular intensity or register. Skills may internally reference this document for guidance on allowed features and fallback strategies.