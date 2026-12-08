## Combined Senior-Admin Reference — Terraform Workspaces + Core + Sentinel + TFC Policy

### 1. Workspaces (state isolation)
`terraform workspace list` — show all workspaces; current marked with `*` 
`terraform workspace new <name>` — create and switch to a new workspace 
`terraform workspace select <name>` — switch to existing workspace 
`terraform workspace delete <name>` — delete workspace (must not be current; state removed) 
`terraform workspace show` — print current workspace name 
`terraform init -backend-config="workspaces/name=..."` — init with workspace-prefixed remote state

### 2. Init / Modules / Providers / Auth / Console / Version / Output
`terraform init` — download providers, modules, configure backend 
`terraform init -upgrade` — upgrade providers and modules 
`terraform init -reconfigure` — ignore saved backend config, re-init 
`terraform init -backend=false` — skip backend (local only) 
`terraform init -plugin-dir=<dir>` — use local plugin directory 
`terraform init -verify-plugins` — verify plugin signatures 
`terraform init -get-plugins` — download plugins 
`terraform get` — download modules 
`terraform get -update` — update module sources 
`terraform modules` — list installed modules 
`terraform login` — authenticate to Terraform Cloud / Enterprise 
`terraform logout` — clear TFC credentials 
`terraform console` — interactive expression evaluation 
`terraform version` — show CLI and provider versions 
`terraform providers` — list required providers 
`terraform providers mirror` — mirror providers to local directory 
`terraform providers lock` — generate dependency lock file 
`terraform output` — show output values 
`terraform output -json` — outputs as JSON 
`terraform output -raw` — raw string output (no quoting)

### 3. Validate / Format / Test / Query / Removed
`terraform validate` — check syntax and internal consistency 
`terraform validate -json` — validation result as JSON 
`terraform fmt` — format all `.tf` files in directory 
`terraform fmt -recursive` — format recursively 
`terraform fmt -check -diff` — check formatting; show diff if bad 
`terraform fmt -list` — list files that need formatting 
`terraform fmt -write=true` — write formatted files 
`terraform test` — run native `.tftest.hcl` tests (1.6+) 
`terraform query` — bulk resource discovery (newer CLI) 
`terraform removed { ... }` — declare resources to drop from state without destroy (1.7)

### 4. Plan / Apply / Destroy / Refresh / Force-unlock
`terraform plan` — dry-run; show changes 
`terraform plan -out=tfplan` — save plan to file 
`terraform plan -var-file="dev.tfvars"` — use variable file 
`terraform plan -target=<res>` — plan only specific resource 
`terraform plan -replace=<res>` — plan to replace resource 
`terraform plan -destroy` — plan full destruction 
`terraform plan -input=false` — disable interactive prompts 
`terraform apply` — execute plan 
`terraform apply tfplan` — apply saved plan file (recommended in CI) 
`terraform apply -auto-approve` — skip confirmation 
`terraform apply -var-file="prod.tfvars"` — apply with variables 
`terraform apply -target=<res>` — apply only target 
`terraform apply -replace=<res>` — replace specific resource 
`terraform apply -parallelism=N` — control concurrent operations 
`terraform apply -input=false` — disable prompts 
`terraform apply -refresh-only` — refresh state only (replaces deprecated `terraform refresh`) 
`terraform refresh` — deprecated; use `apply -refresh-only` 
`terraform destroy` — destroy all managed resources 
`terraform destroy -auto-approve` — destroy without confirmation 
`terraform destroy -target=<res>` — destroy only target 
`terraform force-unlock <LOCK_ID>` — remove stale state lock

### 5. Import / State / Taint / Move / Pull / Push / Replace-provider
`terraform import <type>.<name> <id>` — import existing resource into state 
`terraform import -generate-config-out=<file>` — generate config during import (1.5+) 
`terraform import -var-file=<file>` — import with variables 
`terraform state list` — list resources in state 
`terraform state show <res>` — show resource state details 
`terraform state rm <res>` — remove resource from state 
`terraform state rm -backup=<file> -force` — remove with backup / force 
`terraform state mv <src> <dest>` — move resource address in state 
`terraform state pull > file.json` — export state to file 
`terraform state push file.json` — import state from file 
`terraform state replace-provider <old> <new>` — replace provider in state 
`terraform taint <res>` — mark resource for replacement 
`terraform untaint <res>` — remove taint

### 6. Sentinel CLI (policy-as-code)
`sentinel version` — show Sentinel CLI version 
`sentinel init` — initialize policy / module 
`sentinel apply policy.sentinel` — evaluate policy against mock/plan data 
`sentinel apply -param="key=val"` — pass parameter 
`sentinel apply -param-file=<file>` — load parameters from file 
`sentinel apply -config=<dir>` — use config directory 
`sentinel apply -trace -json -global` — trace output / JSON / global params 
`sentinel test` — run policy tests 
`sentinel test -run=<name>` — run specific test case 
`sentinel test -verbose` — verbose test output 
`sentinel fmt` — format policy files 
`sentinel policy set <name> <path>` — register policy 
`sentinel policy delete <name>` — remove policy 
`sentinel import` — import modules into policy

### 7. TFC / Policy / Enforcement (workspace-level)
`terraform apply` (in TFC with Sentinel) — plan evaluated by Sentinel before apply permitted 
`advisory` — warn only; apply allowed 
`soft-mandatory` — block apply unless overridden by admin 
`hard-mandatory` — always block apply if policy fails 
`tfe_policy_set` / `tfe_policy` — Terraform Cloud resources to attach policies to workspaces / projects / organizations 
Workspace / Project / Organization policy attachment — enforce Sentinel rules at the workspace level via TFC UI / API

If you want this turned into a printable one-page runbook (with `terraform test` `.tftest.hcl` examples, `import {}` syntax, `sentinel apply -param-file` patterns, and `tfe_policy_set` automation), say the word.
