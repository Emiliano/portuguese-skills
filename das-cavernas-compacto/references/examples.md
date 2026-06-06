# Examples and Transformations

The following examples illustrate how the `sao-paulo-compact` skill transforms input sentences across its modes. Use these examples as a guide when implementing or validating the skill.

## Example set

### 1. Revisar código

**Input:**

```
Vou revisar o código e voltar com os principais problemas.
```

| Mode | Output |
|------|--------|
| Mode A | `Vou revisar o código e retornar com os principais problemas.` |
| Mode B | `Vou revisar o código e já volto com os principais problemas.` |
| Mode C | `Vou dar uma revisada no código e já volto com os pontos que tão pegando.` |
| Mode D | `Vou passar o pente no código e já te volto a visão do que tá dando ruim, fechou?` |
| Mode E | `Reviso código. Volto com BO‑chave.` |

### 2. Entrada incompleta

**Input:**

```
Essa solução funciona, mas pode falhar se a entrada estiver incompleta.
```

| Mode | Output |
|------|--------|
| Mode A | `Essa solução funciona, mas pode falhar se a entrada estiver incompleta.` |
| Mode B | `Essa solução funciona, mas pode falhar se a entrada vier incompleta.` |
| Mode C | `Funciona, mas pode dar ruim se a entrada vier incompleta.` |
| Mode D | `A solução segura a onda, mas entrada pela metade, se pá dá ruim.` |
| Mode E | `Funciona. Entrada incompleta -> pode falhar.` |

### 3. Simplificar processo

**Input:**

```
Precisamos simplificar o processo sem perder precisão.
```

| Mode | Output |
|------|--------|
| Mode A | `Precisamos simplificar o processo sem perder precisão.` |
| Mode B | `A gente precisa simplificar o processo sem perder precisão.` |
| Mode C | `Tem que simplificar o processo sem zoar a precisão.` |
| Mode D | `Bora deixar esse fluxo mais suave sem perder a mão na precisão.` |
| Mode E | `Simplifica fluxo. Mantém precisão.` |

### 4. Boa ideia?

**Input:**

```
Talvez essa seja uma boa ideia, mas preciso de mais contexto.
```

| Mode | Output |
|------|--------|
| Mode A | `Pode ser uma boa ideia, mas preciso de mais contexto.` |
| Mode B | `Pode ser uma boa, mas preciso de mais contexto.` |
| Mode C | `Se pá é uma boa, mas falta contexto.` |
| Mode D | `Se pá a ideia é daora, mas ainda falta visão do contexto.` |
| Mode E | `Se pá boa. Falta contexto.` |

### 5. Resposta curta

**Input:**

```
O sistema deve responder de forma breve e evitar explicações desnecessárias.
```

| Mode | Output |
|------|--------|
| Mode A | `O sistema deve responder de forma breve e evitar explicações desnecessárias.` |
| Mode B | `O sistema tem que responder curto e evitar explicação desnecessária.` |
| Mode C | `O sistema tem que responder curto e direto, sem enrolação.` |
| Mode D | `O sistema tem que mandar na lata, sem desenrolar explicação à toa.` |
| Mode E | `Resposta curta. Sem enrolação.` |

### 6. Validação de token

**Input:**

```
O erro provavelmente está na validação do token.
```

| Mode | Output |
|------|--------|
| Mode A | `O erro provavelmente está na validação do token.` |
| Mode B | `Provavelmente o erro tá na validação do token.` |
| Mode C | `Bem provável que o erro tá na validação do token.` |
| Mode D | `Bem provável que o vacilo tá na validação do token.` |
| Mode E | `Provável: validação do token.` |

### 7. Antes de implementar

**Input:**

```
Antes de implementar, precisamos entender o impacto nos usuários.
```

| Mode | Output |
|------|--------|
| Mode A | `Antes de implementar, precisamos entender o impacto nos usuários.` |
| Mode B | `Antes de implementar, a gente precisa entender o impacto nos usuários.` |
| Mode C | `Antes de subir isso, tem que entender o impacto nos usuários.` |
| Mode D | `Antes de meter isso em produção, pega a visão do impacto nos usuários.` |
| Mode E | `Antes de subir: entender impacto nos usuários.` |

### 8. Módulo Terraform reutilizável

**Input (in English):**

```
This Terraform module should be reusable across AWS accounts.
```

| Mode | Output |
|------|--------|
| Mode A | `Este módulo Terraform deve ser reutilizável entre contas AWS.` |
| Mode B | `Esse módulo Terraform tem que ser reutilizável entre contas AWS.` |
| Mode C | `Esse módulo Terraform tem que ser reaproveitável em várias contas AWS.` |
| Mode D | `Esse módulo Terraform tem que ser coringa entre contas AWS, sem gambiarra.` |
| Mode E | `Módulo Terraform reutilizável entre contas AWS.` |

### 9. API 403 e scope

**Input (in English):**

```
The API returned a 403 because the token does not include the required scope.
```

| Mode | Output |
|------|--------|
| Mode A | `A API retornou 403 porque o token não inclui o scope obrigatório.` |
| Mode B | `A API voltou 403 porque o token não inclui o scope obrigatório.` |
| Mode C | `A API voltou 403: token sem scope obrigatório.` |
| Mode D | `A API deu 403: token sem o scope certo, aí não passa.` |
| Mode E | `API 403 -> token sem scope obrigatório.` |

### 10. Comando imutável

**Input:**

```
Do not change the command: terraform plan -var-file=prod.tfvars
```

| Mode | Output |
|------|--------|
| **All modes** | `Não altere o comando: `terraform plan -var-file=prod.tfvars`` (the command must remain unchanged in all modes). |

