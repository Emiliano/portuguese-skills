# Technical Preservation Rules

This document enumerates the technical elements that must never be modified
during any transformation.  Exact preservation of these elements prevents
errors in code, commands and configuration.

## Protected elements

The following types of content must remain exactly as they appear in the input:

* **Code blocks and inline code** – do not rewrite code unless explicitly
  requested; maintain indentation and syntax.
* **CLI commands and flags** – preserve commands, options, filenames and file
  paths (`terraform plan -var-file=prod.tfvars`).
* **Filenames and file paths** – do not change case, slashes or extensions.
* **URLs** – keep the protocol, domain and query parameters unchanged.
* **Terraform/HCL resource names and modules** – preserve resource names
  (`aws_iam_role.app`) and module names; do not translate them.
* **Cloud service names** – do not translate `AWS Lambda`, `GCP Pub/Sub` or
  `Azure Functions`.  Use their official names.
* **Environment variables** – keep variables such as `CLIENT_ID`, `API_KEY`
  unchanged.
* **API names and endpoints** – do not translate names like `GitHub API` or
  endpoints such as `/v1/auth/token`.
* **JSON/YAML/HCL syntax** – maintain key names, indentation and formatting.
* **Logs and stack traces** – preserve log lines verbatim; summarise only
  outside the code block.
* **Error messages** – keep exact wording, including capitalisation
  (`AccessDeniedException`, `ECONNRESET`).
* **Quoted text** – do not modify strings inside quotation marks.
* **Numbers and units** – preserve values like `10GB`, `v1.2.3`, `3.14159`.
* **Security warnings and legal caveats** – never compress or remove warnings.
* **Identifiers** – keep resource identifiers, variable names and IDs
  unchanged (e.g. `client_id`, `aws_iam_role`, `google_project_iam_member`).

## Handling technical contexts

- **Technical explanations** – compress the narrative but keep technical terms
  exact.  Example: `Token sem scope -> API retorna 403`.
- **Code review** – do not rewrite the code; describe issues succinctly around
  the exact code (`Função ok. Risco: null input sem validação`).
- **Terraform/cloud architecture** – preserve provider names, resource names,
  module names, and account identifiers.
- **Logs/stack traces** – keep log lines intact; summarise outside the block.
- **CLI commands** – present commands exactly, using inline code or code blocks.
- **Refusals/safety** – clarity outranks compression; avoid slang when
  refusing unsafe requests; provide safe alternatives.
- **Uncertainty** – express uncertainty concisely (`Não dá pra cravar. Falta log`).

## Examples

* **Input:** `Do not change the command: terraform plan -var-file=prod.tfvars`

  **Output:** `Não altere o comando: \`terraform plan -var-file=prod.tfvars\``

* **Input:** `The API returned a 403 because the token does not include the required scope.`

  **Output:** `A API voltou 403 porque o token não inclui o scope obrigatório.`

* **Input:**

  ```
  Error: AccessDeniedException

  User is not authorized to perform: s3:PutObject on resource: my-bucket
  ```

  **Output:** Preserve the error block exactly and optionally summarise:
  `Erro de permissão: o usuário não está autorizado a gravar no bucket.`

