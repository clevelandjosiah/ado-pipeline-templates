# ado-pipeline-templates

Central Azure DevOps pipeline templates, kept in GitHub. Project repos stay small: each one holds a short `azure-pipelines.yml` that extends a template here, pinned to a release tag.

## What the Terraform template does

```mermaid
flowchart LR
    pr[Pull request or push] --> scan{Checkov scan}
    scan -->|Findings| tests[Tests tab]
    scan -->|Fail on a PR| ai[OpenAI posts fixes<br/>on the GitHub PR]
    scan -->|Pass| plan[Terraform plan<br/>saved as artifact]
    plan -->|main only| gate[Approval on the<br/>azure-prod environment]
    gate --> apply[Apply the exact<br/>approved plan]
    apply -->|Workload identity<br/>federation| azure[(Azure)]
```

| Stage | Runs when | What it does |
|---|---|---|
| Scan | Every run | Checkov on the Terraform folder. Any finding fails the stage. Findings publish to the Tests tab and as an artifact. |
| AI remediation | Scan failed on a PR | Sends the findings to OpenAI and posts suggested fixes as one comment on the GitHub PR. |
| Plan | Scan passed | `init`, `fmt -check`, `validate`, `plan -out=tfplan`. The plan file is saved as an artifact. |
| Apply | Plan passed, on `main`, not a PR | A deployment job against the `azure-prod` environment, so it waits for approval. It applies the saved plan, so what was approved is exactly what deploys. |

Design choices:
- **No stored Azure credentials.** The service connection uses workload identity federation. Terraform signs in with a short-lived OIDC token.
- **Approvals live on the environment, not in YAML.** A project can't remove its own approval gate.
- **Secrets are scoped to one stage.** The Key Vault variable group loads only in the AI stage.
- **The AI script lives here, not in each project.** Fix it once and every project gets the fix at its next version bump.
- **Pinned tools.** Terraform is version-pinned and checksum-verified. Checkov is pinned to a minor version.

## Using it from a project repo

```yaml
trigger:
  branches:
    include: [main]
pr:
  branches:
    include: [main]

resources:
  repositories:
    - repository: templates            # must be named "templates"
      type: github
      name: clevelandjosiah/ado-pipeline-templates
      endpoint: github-clevelandjosiah
      ref: refs/tags/v1.0.0            # pin a release; upgrade on purpose

extends:
  template: terraform-azure.yml@templates
  parameters:
    workingDirectory: terraform/foundation
    serviceConnection: sc-azure-devsecops
```

Optional parameters: `environment`, `secretsGroup`, `terraformVersion`, `aiModel`, `cloudName`, `enableAiRemediation`, `vmImage`.

## Versioning

- Releases are Git tags: `v1.0.0`, `v1.1.0`, `v2.0.0`.
- A published tag is never moved. Fixes ship as a new tag.
- A breaking change (a renamed parameter, a removed stage) bumps the major version.

## One-time setup

### 1. Azure: state storage and Key Vault

```bash
az group create -n rg-tfstate -l eastus

az storage account create -n <statestorage> -g rg-tfstate -l eastus \
  --sku Standard_LRS --min-tls-version TLS1_2 \
  --allow-blob-public-access false --allow-shared-key-access false

az storage container create --account-name <statestorage> -n tfstate --auth-mode login

az keyvault create -n <kv-name> -g rg-tfstate -l eastus   # RBAC authorization by default
az keyvault secret set --vault-name <kv-name> -n openai-api-key --value "<key>"
az keyvault secret set --vault-name <kv-name> -n github-pat --value "<token>"
```

The GitHub token should be fine-grained, limited to the project repo, with **Pull requests: Read and write** only. It expires, so put a reminder on your calendar before it does.

### 2. Azure DevOps organization

1. Create an organization and project at dev.azure.com.
2. **Request the free Microsoft-hosted agent** (Organization settings > Parallel jobs). New organizations get none until Microsoft approves it, which can take a few days.

### 3. Service connections (Project settings > Service connections)

- **Azure Resource Manager**, Workload identity federation (automatic), scoped to your subscription, named `sc-azure-devsecops`. Then give its identity:
  - `Storage Blob Data Contributor` on the state storage account
  - `Key Vault Secrets User` on the Key Vault
- **GitHub**, named `github-clevelandjosiah`, so pipelines can read this template repo.

### 4. Variable group (Pipelines > Library)

Create `devsecops-secrets`, turn on **Link secrets from an Azure key vault**, choose the service connection and vault, and add `openai-api-key` and `github-pat`.

### 5. Environment (Pipelines > Environments)

Create `azure-prod`. Under **Approvals and checks**, add:
- **Approvals:** yourself
- **Branch control:** allow only `refs/heads/main`
- **Required template** (optional): require `terraform-azure.yml` from this repo, so nothing reaches prod without this pipeline. If the check doesn't list GitHub as a repository type in your organization, skip it and note it as a gap.

### 6. The pipeline

Pipelines > New pipeline > GitHub > select the project repo > Existing YAML > `azure-pipelines.yml`. On the first run, approve the pipeline's use of the service connection, variable group and environment.
