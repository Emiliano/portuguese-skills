# Register Modes and Intensity Levels

This document defines the operating modes (A–E) and the intensity levels
(0–4) used by the São Paulo Compact skill.  Each level controls slang
density, grammar flexibility, compression aggressiveness and humour.

## Levels overview

| Level | Name              | Description                                           | Typical usage             |
|-----:|-------------------|-------------------------------------------------------|---------------------------|
| **0** | Técnico neutro    | Standard PT‑BR without slang; moderate compression    | `portugues-neutro-compacto` |
| **1** | Paulista leve     | Light São Paulo flavour; moderate compression         | Default mode               |
| **2** | Conversacional SP | Peripheral conversational tone; medium–high compression | Requested “mais quebrada” |
| **3** | Estilizado/cômico | High stylisation and humour; variable compression     | Playful rewrites           |
| **4** | Super compacto    | Maximum brevity; minimal slang; extreme compression   | Caveman‑like brevity       |
| **F** | Formal            | Formal PT‑BR; minimal compression; no slang           | Formal communications      |

### Level attributes

For each level, this table summarises slang density, grammar flexibility,
compression level, humour and recommended contexts.

| Level | Slang density      | Grammar flexibility | Compression | Humour | Recommended contexts | Unsuitable contexts |
|-----:|-------------------|---------------------|------------|-------|----------------------|--------------------|
| **0** | None               | Low                | Medium     | Off   | Docs, reports, HR    | Slang requests     |
| **1** | Low                | Low                | Medium     | Off   | Casual technical chat | Formal publications |
| **2** | Medium             | Medium             | Medium‑high | Light | Brainstorming, coaching | Legal/HR incidents |
| **3** | Medium–high        | Medium–high        | Variable   | Medium | Social posts, jokes | Serious troubleshooting |
| **4** | None or very low   | High               | Maximum    | Off   | Dashboards, terse notes | High‑stakes nuance |
| **F** | None               | Low                | Low–medium | Off   | Executive, legal     | Informal requests   |

### Automatic fallbacks

In high‑stakes contexts (legal, HR, health, security, destructive commands),
always default to Level 0 or 1 regardless of the requested slang level.

### Mode drift correction

If your output begins to drift out of the requested intensity (e.g. too
informal in a formal context), adjust mid‑response or ask for user
clarification.  Do not continue with a mismatched register.

