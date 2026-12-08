Below is the senior-admin command reference: **Terraform Workspaces**, **Core Admin / State / Lifecycle**, and **Sentinel (Policy-as-Code)** — with syntax, flags, and workspace-integrated patterns.

---

## 1. Terraform Workspaces (State Isolation)

```bash
# List workspaces (current marked with *)
terraform workspace list

# Create and switch
terraform workspace new dev
terraform workspace new prod

# Select existing
terraform workspace select dev
terraform workspace select prod

# Show current workspace
terraform workspace show

# Delete (must not be current; state file removed)
terraform workspace delete dev

# Init with workspace (auto-selects if backend supports it)
terraform init -backend-config="workspaces={name=dev}"

# Plan / apply against a specific workspace (explicit)
terraform plan -var-file="dev.tfvars"
terraform apply -auto-approve -var-file="dev.tfvars"

# Workspace-aware state commands
terraform state list
terraform state show aws_instance.web
terraform state rm aws_instance.old
terraform state mv aws_instance.a aws_instance.b
terraform state pull > dev-state.json
terraform state push dev-state.json
```

**Workspace + backend patterns**
```bash
# Remote backend with workspace prefix (e.g., S3 / Consul / Terraform Cloud)
terraform init \
 -backend-config="bucket=my-tf-state" \
 -backend-config="key=workspaces/dev/terraform.tfstate" \
 -backend-config="region=us-east-1"

# Force workspace in CI (non-interactive)
terraform workspace select $WORKSPACE || terraform workspace new $WORKSPACE
```

---

## 2. Core Admin / Lifecycle Commands

```bash
# Initialize (download providers, modules, configure backend)
terraform init
terraform init -upgrade # upgrade providers/modules
terraform init -reconfigure # ignore saved backend config
terraform init -backend=false # skip backend (local only)
terraform init -plugin-dir=/opt/plugins

# Validate / format
terraform fmt -recursive -check -diff
terraform fmt -recursive -write=true
terraform validate

# Plan (dry-run with workspace context)
terraform plan
terraform plan -out=tfplan
terraform plan -var="env=dev" -var-file="vars.tfvars"
terraform plan -target=aws_vpc.main -refresh-only
terraform plan -destroy # plan removal

# Apply
terraform apply
terraform apply tfplan # apply saved plan (recommended in CI)
terraform apply -auto-approve -var-file="prod.tfvars"
terraform apply -replace="aws_instance.web"

# Destroy (workspace-scoped)
terraform destroy
terraform destroy -auto-approve -target=aws_subnet.public

# Refresh / import / taint / untaint
terraform refresh
terraform import aws_instance.web i-0abcd1234
terraform import -var-file="dev.tfvars" aws_instance.web i-0abcd1234

terraform taint aws_instance.web
terraform untaint aws_instance.web

# State management (admin / recovery)
terraform state list
terraform state show <resource>
terraform state rm <resource>
terraform state mv <source> <dest>
terraform state pull > backup.json
terraform state push backup.json
terraform state replace-provider hashicorp/aws registry.terraform.io/hashicorp/aws

# Modules / sources
terraform get
terraform get -update
terraform modules

# Lock / unlock (if using local state or manual backend)
terraform force-unlock <LOCK_ID>
```

**Workspace-aware flags**
```bash
terraform plan -workspace=dev # deprecated in newer CLI; use workspace select
terraform workspace select dev && terraform plan
```

---

## 3. Sentinel (Policy-as-Code) — HashiCorp

Sentinel runs in **Terraform Cloud / Enterprise** (and locally via CLI for testing). It enforces policies on `terraform plan` outputs.

### 3.1 Sentinel CLI (local testing / CI)

```bash
# Check version
sentinel version

# Initialize policy set / module
sentinel init

# Apply policy against mock / real data
sentinel apply policy.sentinel
sentinel apply -param="region=us-east-1" policy.sentinel

# Test policies with test cases
sentinel test
sentinel test -run=TestName
sentinel test -verbose

# Policy set / import management
sentinel policy set <name> <path>
sentinel policy delete <name>

# Import / module references (in policy)
# In policy: import "tfplan" / import "tfplan/v2" / import "strings"
```

### 3.2 Sentinel Policy Structure (brief)

```hcl
# policy.sentinel
import "tfplan/v2" as tfplan
import "strings"

main = rule {
 all tfplan.resources.aws_instance as _, instances {
 all instances as _, r {
 r.applied.tags contains "Environment"
 }
 }
}
```

### 3.3 Sentinel Commands in Terraform Cloud / Enterprise (Workspace Integration)

In **Terraform Cloud / Enterprise**, Sentinel policies are attached to **workspaces / organization / project** via the UI/API — not CLI directly. Admin commands (API / CLI via `tfe` provider or `curl`):

```bash
# List policies (TFC API)
curl \
 --header "Authorization: Bearer $TFE_TOKEN" \
 --header "Content-Type: application/vnd.api+json" \
 https://app.terraform.io/api/v2/policies

# Attach policy to workspace (TFC API / UI)
# Workspace -> Settings -> Policies -> Enforce

# Policy sets (group policies to workspaces)
# Create policy set -> assign to workspace(s) / project(s)
```

**Sentinel enforcement levels (per workspace / policy set)**
- `advisory` — warn, allow apply
- `soft-mandatory` — block apply unless overridden by admin
- `hard-mandatory` — always block

```bash
# Example: enforce via TFC workspace settings (API)
curl -X PATCH \
 --header "Authorization: Bearer $TFE_TOKEN" \
 --header "Content-Type: application/vnd.api+json" \
 --data '{"data":{"type":"workspaces","attributes":{"operations":true,"execution-mode":"remote"}}}' \
 https://app.terraform.io/api/v2/workspaces/<ws-id>
```

---

## 4. Combined Senior-Admin Patterns

```bash
# Full CI pipeline (workspace + plan + sentinel gate)
terraform workspace select $ENV || terraform workspace new $ENV
terraform init -backend-config="key=workspaces/$ENV/terraform.tfstate"
terraform validate
terraform plan -out=tfplan -var-file="$ENV.tfvars"
terraform apply tfplan

# If using Terraform Cloud with Sentinel: plan is evaluated by Sentinel
# before apply is permitted (hard-mandatory = block).

# Backup / migrate workspace state
terraform workspace select prod
terraform state pull > prod-backup-$(date +%F).json
terraform state push prod-backup-$(date +%F).json

# Lock inspection
terraform force-unlock <LOCK_ID> # only if lock is stale / owner dead
```

---

## 5. Quick Reference Table

| Task | Command |
|---|---|
| List workspaces | `terraform workspace list` |
| Create / switch | `terraform workspace new <name>` / `select <name>` |
| Delete workspace | `terraform workspace delete <name>` |
| Init | `terraform init [-upgrade] [-reconfigure]` |
| Plan / apply | `terraform plan [-out=...]` / `terraform apply [planfile]` |
| Destroy | `terraform destroy [-auto-approve]` |
| Import resource | `terraform import <type>.<name> <id>` |
| Taint / untaint | `terraform taint/untaint <resource>` |
| State pull/push | `terraform state pull/push` |
| Sentinel apply | `sentinel apply policy.sentinel` |
| Sentinel test | `sentinel test [-run=...]` |
| TFC policy attach | API / UI: Workspace → Policies → Enforce |

If you need **Sentinel policy examples** (cost, tagging, region, VPC rules) or **Terraform Cloud workspace + Sentinel enforcement scripts** (`tfe` provider / `curl` automation), specify the target (AWS / Azure / GCP) and I’ll expand with policy code and CI pipeline commands.
