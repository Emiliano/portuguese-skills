# Technical Preservation Rules

The following rules define what must never be changed during transformations.  The `sao-paulo-compact` skill must abide by these rules to ensure technical fidelity and prevent accidental errors.

## Protected elements

Never alter the following elements.  They must appear exactly as they do in the input:

- **Code blocks and inline code:** Do not rewrite or reformat code unless explicitly asked. Example:

  ```bash
  terraform plan -var-file=prod.tfvars
  ```

- **CLI commands:** Preserve commands exactly, including flags, options, and file paths. Example: `kubectl apply -f deployment.yaml` must remain unchanged.
- **Filenames and file paths:** Do not modify case, slashes, or extensions. Example: `main.tf`, `/etc/hosts`.
- **URLs:** Preserve complete URLs, including protocol and query parameters.
- **Terraform resource names and modules:** Keep resource names (`aws_iam_role.app`) and module names as they are.
- **Cloud service names:** Keep official names (`AWS Lambda`, `GCP Pub/Sub`, `Azure Functions`). Do not translate or abbreviate them.
- **Environment variable names:** Keep variables (`CLIENT_ID`, `API_KEY`) unchanged.
- **API names and endpoints:** Do not translate names like `GitHub API` or endpoints like `/v1/auth/token`.
- **Logs and stack traces:** Preserve log lines verbatim. Summarise them outside the code block if necessary, but never edit the original content.
- **Error messages:** Keep the exact wording of errors (e.g. `AccessDeniedException`, `ECONNRESET`).
- **Quoted text:** Do not modify the content inside quotation marks. Clarify outside quotes if needed.
- **Numbers, units, and version identifiers:** Keep values such as `10GB`, `v1.2.3`, `3.14159` unchanged.
- **Security warnings and legal caveats:** Do not compress warnings like `Cuidado: este comando irá apagar dados`.

## Handling technical explanations

- Surround explanations with normal language rules, but never insert slang into protected elements.
- When summarising logs or error messages, keep the originals intact inside code fences and provide commentary outside them.
- For code review or cloud architecture descriptions, compress prose but preserve all resource names, service names, and configuration keys.
- When the user requests to modify code or commands, ask clarifying questions if the modification could be destructive. Never assume destructive intentions.

## Uncertainty and refusals

- If uncertain about a technical diagnosis, state the uncertainty explicitly: `Não dá pra confirmar sem o log completo.`
- Refuse to assist with bypassing security mechanisms or performing illegal actions. Provide a safe alternative if possible: `Não posso ajudar a burlar autenticação. Posso orientar a corrigir permissões.`

## Examples

- **Input:** `Do not change the command: terraform plan -var-file=prod.tfvars`

  **Output:** `Não altere o comando: `terraform plan -var-file=prod.tfvars``

- **Input:** `The API returned a 403 because the token does not include the required scope.`

  **Output (compressed):** `A API retornou 403 porque o token não inclui o scope obrigatório.`

- **Input:**

  ```
  Error: AccessDeniedException
  
  User is not authorized to perform: s3:PutObject on resource: my-bucket
  ```

  **Output:** Preserve the error block exactly and optionally summarise: `Erro de permissão: o usuário não está autorizado a gravar no bucket.`
