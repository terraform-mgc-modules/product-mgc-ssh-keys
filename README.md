# Terraform SSH Keys Management - Magalu Cloud

Este projeto configura e gerencia chaves SSH na Magalu Cloud usando Terraform. O GitHub Actions valida e planeja; o **apply é manual** (veja [Aplicação manual](#-aplicação-manual)).

---

```mermaid
sequenceDiagram
    participant Usuário
    participant Script (.sh)
    participant Terraform
    participant Cloudflare R2
    participant Magalu Cloud

    Usuário->>Script (.sh): Executa quick-start.sh ou terraform-menu.sh
    Script (.sh)->>Script (.sh): Verifica .env e inicializa variáveis
    Script (.sh)->>Terraform: Executa init/plan/apply/destroy
    Terraform->>Cloudflare R2: Armazena/recupera estado remoto via backend S3 customizado
    Terraform->>Magalu Cloud: Gerencia chaves SSH via provider MGC
    Terraform->>Usuário: Retorna outputs e logs
```

```mermaid
sequenceDiagram
    participant GitHub Actions
    participant Usuário
    participant Terraform
    participant Cloudflare R2
    participant Magalu Cloud

    Usuário->>GitHub Actions: Dispara workflow (push ou execução manual do plan)
    GitHub Actions->>Terraform: Executa init/validate/test/plan com variáveis de ambiente
    Terraform->>Cloudflare R2: Lê estado remoto
    Terraform->>Magalu Cloud: Compara o estado com o plano
    Terraform->>GitHub Actions: Outputs e status do plano
```

---


## 🖐️ Aplicação manual

O pipeline **não aplica mais nada**: o workflow `terraform.yml` só roda `init`, `fmt`, `validate`, `test` e `plan`. `apply` e `destroy` são feitos por você, na sua máquina, porque alteram infraestrutura de verdade e precisam das credenciais do backend R2.

1. **Configure as variáveis** (uma vez): copie `.env.example` para `.env` e preencha. O `.env` é lido pelos scripts e não é versionado.

   ```bash
   cp .env.example .env
   ```

   Além das variáveis do exemplo, o `plan`/`apply` exigem `TF_VAR_cloudflare_api_token`, `TF_VAR_r2_access_key` e `TF_VAR_r2_access_secret`, e o backend usa `AWS_ACCESS_KEY_ID`/`AWS_SECRET_ACCESS_KEY` com as credenciais do R2.

2. **Revise o plano** antes de aplicar:

   ```bash
   cd tools && ./terraform-plan.sh
   ```

3. **Aplique**:

   ```bash
   cd tools && ./terraform-apply.sh
   ```

   Ou use o menu interativo, que reúne plan, apply, destroy, show e output: `cd tools && ./terraform-menu.sh`.

4. **Destruir** (quando for o caso): `cd tools && ./terraform-destroy.sh`.

O state continua no bucket R2 (`mgc-ssh-keys/terraform.tfstate`), então o plano do CI e o seu apply leem o mesmo estado. Se o CI acabou de rodar, o plano local pode mostrar o mesmo conjunto de mudanças que você viu no check.

---

## 🔧 Pré-requisitos

1. **Conta na Magalu Cloud** com acesso às credenciais de APIs.
2. **Bucket no Cloudflare R2** para armazenar o state do Terraform e credenciais da Cloudflare.
3. **Secrets adicionadas** para utilização do Github Actions.

## Requirements

| Name                                                                         | Version |
| ---------------------------------------------------------------------------- | ------- |
| <a name="requirement_cloudflare"></a> [cloudflare](#requirement\_cloudflare) | ~> 4    |
| <a name="requirement_local"></a> [local](#requirement\_local)                | 2.5.2   |
| <a name="requirement_mgc"></a> [mgc](#requirement\_mgc)                      | 0.33.0  |

## Providers

No providers.

## Modules

| Name                                                                         | Source                                        | Version |
| ---------------------------------------------------------------------------- | --------------------------------------------- | ------- |
| <a name="module_mgc_ssh_keys"></a> [mgc\_ssh\_keys](#module\_mgc\_ssh\_keys) | github.com/terraform-mgc-modules/mgc-ssh-keys | v2.0.0  |

## Resources

No resources.

## Inputs

| Name                                                                                                  | Description                   | Type     | Default                              | Required |
| ----------------------------------------------------------------------------------------------------- | ----------------------------- | -------- | ------------------------------------ | :------: |
| <a name="input_cloudflare_account_id"></a> [cloudflare\_account\_id](#input\_cloudflare\_account\_id) | ID da conta Cloudflare        | `string` | `"4839c9636a58fa9490bbe3d2e686ad98"` |    no    |
| <a name="input_cloudflare_api_token"></a> [cloudflare\_api\_token](#input\_cloudflare\_api\_token)    | Token de API da Cloudflare    | `string` | n/a                                  |   yes    |
| <a name="input_mgc_api_key"></a> [mgc\_api\_key](#input\_mgc\_api\_key)                               | API Key para autenticação     | `string` | n/a                                  |   yes    |
| <a name="input_mgc_key_id"></a> [mgc\_key\_id](#input\_mgc\_key\_id)                                  | ID da chave do objeto         | `string` | n/a                                  |   yes    |
| <a name="input_mgc_key_secret"></a> [mgc\_key\_secret](#input\_mgc\_key\_secret)                      | Segredo da chave do objeto    | `string` | n/a                                  |   yes    |
| <a name="input_r2_access_key"></a> [r2\_access\_key](#input\_r2\_access\_key)                         | ID da chave de acesso R2      | `string` | n/a                                  |   yes    |
| <a name="input_r2_access_secret"></a> [r2\_access\_secret](#input\_r2\_access\_secret)                | Segredo da chave de acesso R2 | `string` | n/a                                  |   yes    |
| <a name="input_ssh_key_name"></a> [ssh\_key\_name](#input\_ssh\_key\_name)                            | Nome da chave SSH             | `string` | `"nataliagranatodeassis"`            |    no    |
| <a name="input_ssh_key_value"></a> [ssh\_key\_value](#input\_ssh\_key\_value)                         | Valor da chave SSH            | `string` | n/a                                  |   yes    |

## Outputs

| Name                                                                            | Description               |
| ------------------------------------------------------------------------------- | ------------------------- |
| <a name="output_ssh_key_name"></a> [ssh\_key\_name](#output\_ssh\_key\_name)    | Nome da chave SSH criada  |
| <a name="output_ssh_key_value"></a> [ssh\_key\_value](#output\_ssh\_key\_value) | Valor da chave SSH criada |




## Contato

Para dúvidas ou reporte de vulnerabilidades, consulte o [SECURITY.md](SECURITY.md).

---