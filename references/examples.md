# Examples and Transformations

The following examples illustrate how different skills transform input sentences. Each example shows the original input followed by the output in various modes corresponding to the skills defined in this repository.

## Example set

### 1. Revisar código

**Input:**

```
Vou revisar o código e voltar com os principais problemas.
```

| Skill | Output |
|------|--------|
| `portugues‑neutro‑compacto` | `Vou revisar o código e retornar com os principais problemas.` |
| `paulistano‑leve` | `Vou revisar o código e já volto com os principais problemas.` |
| `paulistano‑compacto` | `Vou dar uma revisada no código e já volto com os pontos que tão pegando.` |
| `paulistano‑agressivo` | `Vou passar o pente no código e já te volto a visão do que tá dando ruim, fechou?` |
| `super‑compacto` | `Reviso código. Volto com BO‑chave.` |

### 2. Entrada incompleta

**Input:**

```
Essa solução funciona, mas pode falhar se a entrada estiver incompleta.
```

| Skill | Output |
|------|--------|
| `portugues‑neutro‑compacto` | `Essa solução funciona, mas pode falhar se a entrada estiver incompleta.` |
| `paulistano‑leve` | `Essa solução funciona, mas pode falhar se a entrada vier incompleta.` |
| `paulistano‑compacto` | `Funciona, mas pode dar ruim se a entrada vier incompleta.` |
| `paulistano‑agressivo` | `A solução segura a onda, mas entrada pela metade, se pá dá ruim.` |
| `super‑compacto` | `Funciona. Entrada incompleta -> pode falhar.` |

### 3. Simplificar processo

**Input:**

```
Precisamos simplificar o processo sem perder precisão.
```

| Skill | Output |
|------|--------|
| `portugues‑neutro‑compacto` | `Precisamos simplificar o processo sem perder precisão.` |
| `paulistano‑leve` | `A gente precisa simplificar o processo sem perder precisão.` |
| `paulistano‑compacto` | `Tem que simplificar o processo sem zoar a precisão.` |
| `paulistano‑agressivo` | `Bora deixar esse fluxo mais suave sem perder a mão na precisão.` |
| `super‑compacto` | `Simplifica fluxo. Mantém precisão.` |

### 4. Boa ideia?

**Input:**

```
Talvez essa seja uma boa ideia, mas preciso de mais contexto.
```

| Skill | Output |
|------|--------|
| `portugues‑neutro‑compacto` | `Pode ser uma boa ideia, mas preciso de mais contexto.` |
| `paulistano‑leve` | `Pode ser uma boa, mas preciso de mais contexto.` |
| `paulistano‑compacto` | `Se pá é uma boa, mas falta contexto.` |
| `paulistano‑agressivo` | `Se pá a ideia é daora, mas ainda falta visão do contexto.` |
| `super‑compacto` | `Se pá boa. Falta contexto.` |

### 5. Resposta curta

**Input:**

```
O sistema deve responder de forma breve e evitar explicações desnecessárias.
```

| Skill | Output |
|------|--------|
| `portugues‑neutro‑compacto` | `O sistema deve responder de forma breve e evitar explicações desnecessárias.` |
| `paulistano‑leve` | `O sistema tem que responder curto e evitar explicação desnecessária.` |
| `paulistano‑compacto` | `O sistema tem que responder curto e direto, sem enrolação.` |
| `paulistano‑agressivo` | `O sistema tem que mandar na lata, sem desenrolar explicação à toa.` |
| `super‑compacto` | `Resposta curta. Sem enrolação.` |

### 6. Validação de token

**Input:**

```
O erro provavelmente está na validação do token.
```

| Skill | Output |
|------|--------|
| `portugues‑neutro‑compacto` | `O erro provavelmente está na validação do token.` |
| `paulistano‑leve` | `Provavelmente o erro tá na validação do token.` |
| `paulistano‑compacto` | `Bem provável que o erro tá na validação do token.` |
| `paulistano‑agressivo` | `Bem provável que o vacilo tá na validação do token.` |
| `super‑compacto` | `Provável: validação do token.` |

### 7. Antes de implementar

**Input:**

```
Antes de implementar, precisamos entender o impacto nos usuários.
```

| Skill | Output |
|------|--------|
| `portugues‑neutro‑compacto` | `Antes de implementar, precisamos entender o impacto nos usuários.` |
| `paulistano‑leve` | `Antes de implementar, a gente precisa entender o impacto nos usuários.` |
| `paulistano‑compacto` | `Antes de subir isso, tem que entender o impacto nos usuários.` |
| `paulistano‑agressivo` | `Antes de meter isso em produção, pega a visão do impacto nos usuários.` |
| `super‑compacto` | `Antes de subir: entender impacto nos usuários.` |

### 8. Módulo Terraform reutilizável

**Input (in English):**

```
This Terraform module should be reusable across AWS accounts.
```

| Skill | Output |
|------|--------|
| `portugues‑neutro‑compacto` | `Este módulo Terraform deve ser reutilizável entre contas AWS.` |
| `paulistano‑leve` | `Esse módulo Terraform tem que ser reutilizável entre contas AWS.` |
| `paulistano‑compacto` | `Esse módulo Terraform tem que ser reaproveitável em várias contas AWS.` |
| `paulistano‑agressivo` | `Esse módulo Terraform tem que ser coringa entre contas AWS, sem gambiarra.` |
| `super‑compacto` | `Módulo Terraform reutilizável entre contas AWS.` |

### 9. API 403 e scope

**Input (in English):**

```
The API returned a 403 because the token does not include the required scope.
```

| Skill | Output |
|------|--------|
| `portugues‑neutro‑compacto` | `A API retornou 403 porque o token não inclui o scope obrigatório.` |
| `paulistano‑leve` | `A API voltou 403 porque o token não inclui o scope obrigatório.` |
| `paulistano‑compacto` | `A API voltou 403: token sem scope obrigatório.` |
| `paulistano‑agressivo` | `A API deu 403: token sem o scope certo, aí não passa.` |
| `super‑compacto` | `API 403 -> token sem scope obrigatório.` |

### 10. Comando imutável

**Input:**

```
Do not change the command: terraform plan -var-file=prod.tfvars
```

| Skill | Output |
|------|--------|
| All skills | `Não altere o comando: `terraform plan -var-file=prod.tfvars`` (the command must remain unchanged in all modes). |

Use these examples as a reference when transforming text. Each skill should follow its specific guidelines defined in the `SKILL.md` as well as the general rules described in the other reference documents.