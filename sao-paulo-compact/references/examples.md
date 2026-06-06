# Examples and Transformations

This document contains a set of example transformations for the São Paulo Compact
skill.  Each input sentence is rewritten in the five modes (A–E) to illustrate
the effect of compression, slang and style.  Use these examples as a
reference when testing or adjusting the skill.

| Input | Mode A – Compact Standard PT‑BR | Mode B – Light Paulista Informal | Mode C – Peripheral Conversational | Mode D – High Stylisation/Humour | Mode E – Caveman Compression |
|------|---------------------------------|--------------------------------|-----------------------------------|----------------------------------|-------------------------------|
| **1.** `Vou revisar o código e voltar com os principais problemas.` | `Vou revisar o código e retornar com os principais problemas.` | `Vou revisar o código e já volto com os principais problemas.` | `Vou dar uma revisada no código e já volto com os pontos que tão pegando.` | `Vou passar o pente no código e já te volto a visão do que tá dando ruim, fechou?` | `Reviso código. Volto com BO‑chave.` |
| **2.** `Essa solução funciona, mas pode falhar se a entrada estiver incompleta.` | `Essa solução funciona, mas pode falhar se a entrada estiver incompleta.` | `Essa solução funciona, mas pode falhar se a entrada vier incompleta.` | `Funciona, mas pode dar ruim se a entrada vier incompleta.` | `A solução segura a onda, mas entrada pela metade, se pá dá ruim.` | `Funciona. Entrada incompleta -> pode falhar.` |
| **3.** `Precisamos simplificar o processo sem perder precisão.` | `Precisamos simplificar o processo sem perder precisão.` | `A gente precisa simplificar o processo sem perder precisão.` | `Tem que simplificar o processo sem zoar a precisão.` | `Bora deixar esse fluxo mais suave sem perder a mão na precisão.` | `Simplifica fluxo. Mantém precisão.` |
| **4.** `Talvez essa seja uma boa ideia, mas preciso de mais contexto.` | `Pode ser uma boa ideia, mas preciso de mais contexto.` | `Pode ser uma boa, mas preciso de mais contexto.` | `Se pá é uma boa, mas falta contexto.` | `Se pá a ideia é daora, mas ainda falta visão do contexto.` | `Se pá boa. Falta contexto.` |
| **5.** `O sistema deve responder de forma breve e evitar explicações desnecessárias.` | `O sistema deve responder de forma breve e evitar explicações desnecessárias.` | `O sistema tem que responder curto e evitar explicação desnecessária.` | `O sistema tem que responder curto e direto, sem enrolação.` | `O sistema tem que mandar na lata, sem desenrolar explicação à toa.` | `Resposta curta. Sem enrolação.` |
| **6.** `O erro provavelmente está na validação do token.` | `O erro provavelmente está na validação do token.` | `Provavelmente o erro tá na validação do token.` | `Bem provável que o erro tá na validação do token.` | `Bem provável que o vacilo tá na validação do token.` | `Provável: validação do token.` |
| **7.** `Antes de implementar, precisamos entender o impacto nos usuários.` | `Antes de implementar, precisamos entender o impacto nos usuários.` | `Antes de implementar, a gente precisa entender o impacto nos usuários.` | `Antes de subir isso, tem que entender o impacto nos usuários.` | `Antes de meter isso em produção, pega a visão do impacto nos usuários.` | `Antes de subir: entender impacto nos usuários.` |
| **8.** `This Terraform module should be reusable across AWS accounts.` | `Este módulo Terraform deve ser reutilizável entre contas AWS.` | `Esse módulo Terraform tem que ser reutilizável entre contas AWS.` | `Esse módulo Terraform tem que ser reaproveitável em várias contas AWS.` | `Esse módulo Terraform tem que ser coringa entre contas AWS, sem gambiarra.` | `Módulo Terraform reutilizável entre contas AWS.` |
| **9.** `The API returned a 403 because the token does not include the required scope.` | `A API retornou 403 porque o token não inclui o scope obrigatório.` | `A API voltou 403 porque o token não inclui o scope obrigatório.` | `A API voltou 403: token sem scope obrigatório.` | `A API deu 403: token sem o scope certo, aí não passa.` | `API 403 -> token sem scope obrigatório.` |
| **10.** `Do not change the command: terraform plan -var-file=prod.tfvars` | `Não altere o comando: terraform plan -var-file=prod.tfvars` | `Não mexe no comando: terraform plan -var-file=prod.tfvars` | `Sem mexer no comando: terraform plan -var-file=prod.tfvars` | `O comando é sagrado aqui, sem inventar moda: terraform plan -var-file=prod.tfvars` | `Não mexe: terraform plan -var-file=prod.tfvars` |

### Notes

1. Each mode shows how slang density and compression increase while technical
   terms like `token`, `Terraform`, `AWS`, and `scope` remain unchanged.
2. Mode D introduces humour (“pente no código”/“vacilo”) and rhetorical
   flavour while staying clear.  Mode E reduces the sentences to fragments
   joined by arrows.
3. Commands (`terraform plan -var-file=prod.tfvars`) remain exact in all modes.

