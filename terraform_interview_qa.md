# Terraform Interview Q&A Guide

## Part 1: Concept-Based Questions (25)

### 1. What is Terraform and what problem does it solve?
Terraform is an open-source Infrastructure as Code (IaC) tool that lets you define, provision, and manage infrastructure declaratively using HCL. It solves the problem of manually creating infrastructure through consoles/scripts by making infrastructure changes repeatable, version-controlled, and predictable.

### 2. What is HCL?
HashiCorp Configuration Language — a declarative language designed to be both human-readable and machine-friendly, used to write Terraform configuration files (`.tf`).

### 3. What is a Terraform provider?
A plugin that allows Terraform to interact with a specific platform's API (AWS, Azure, GCP, Kubernetes, etc.), translating resource blocks into actual API calls.

### 4. What is the Terraform state file, and why is it needed?
A JSON file that maps declared resources to real infrastructure objects. Terraform needs it to track metadata, determine what has changed, and calculate an accurate execution plan.

### 5. What's the difference between `terraform plan` and `terraform apply`?
`plan` computes and displays proposed changes without making them. `apply` executes those changes against real infrastructure.

### 6. What is idempotency in the context of Terraform?
Running the same configuration multiple times produces the same end state — Terraform only makes changes needed to reach the desired state, not redundant re-creation.

### 7. What is a resource block?
The fundamental building block in Terraform representing a single infrastructure object (e.g., an EC2 instance, S3 bucket) that Terraform manages.

### 8. What is a data source?
A read-only block (`data`) used to fetch information about existing infrastructure not managed by the current configuration (e.g., looking up an existing AMI ID).

### 9. What's the difference between a resource and a data source?
A resource creates/manages an object; a data source only reads existing information without managing its lifecycle.

### 10. What is a Terraform module?
A container for multiple resources used together, allowing reusable and organized configuration. Every Terraform configuration has at least a root module.

### 11. Explain `count` vs `for_each`.
`count` creates N instances indexed numerically (0-based); `for_each` iterates over a map or set of strings, identifying instances by key — more stable when the collection changes order or membership.

### 12. What is a variable, and how can it be assigned a value?
An input parameter (`variable` block) that can be assigned via `.tfvars` files, CLI flags (`-var`), environment variables (`TF_VAR_name`), or defaults in the block itself.

### 13. What is a `local` value used for?
Computed or derived values used internally within a module to avoid repeating expressions and simplify configuration.

### 14. What are output values?
Values exposed after `apply`, used to display information (like an IP address) or to pass data between modules.

### 15. What is the purpose of the `terraform.tfstate.backup` file?
An automatic backup of the previous state file, created before state is modified, useful for recovery if the new state becomes corrupted.

### 16. What is a backend in Terraform?
Configuration that determines where state is stored (local disk, S3, Terraform Cloud, Azure Blob, etc.) and how operations are executed.

### 17. Why should you avoid storing state locally in a team environment?
Local state isn't shared, can't be locked against concurrent changes, and risks being lost or out of sync — remote state solves collaboration and locking issues.

### 18. What is state locking?
A mechanism to prevent simultaneous writes to the state file by multiple users/processes, avoiding corruption. Supported by backends like S3+DynamoDB or Terraform Cloud.

### 19. What is a provisioner in Terraform?
A block used to execute scripts or commands on a resource during creation/destruction (e.g., `remote-exec`, `local-exec`). Considered a last resort compared to native provider features.

### 20. What is the difference between `terraform destroy` and removing a resource block?
`destroy` tears down all resources in the state. Removing a resource block from configuration and running `apply` destroys only that specific resource.

### 21. What are Terraform workspaces?
Named, isolated instances of state within the same configuration — commonly used to manage multiple environments (dev/staging/prod) without duplicating code.

### 22. What is the `terraform.lock.hcl` file for?
It records the exact provider versions and checksums used, ensuring consistent provider versions across team members and CI/CD.

### 23. What is drift, and how do you detect it?
Drift occurs when real infrastructure changes outside of Terraform (manual edits). You detect it by running `terraform plan`, which compares actual state against configuration.

### 24. What does `terraform import` do?
Brings existing, manually created infrastructure under Terraform management by associating it with a resource address in state (configuration must still be written to match).

### 25. What is the difference between "declarative" and "imperative" IaC approaches?
Declarative (Terraform) describes the desired end state, letting the tool figure out how to get there. Imperative (shell scripts, some Ansible playbooks) describes the exact steps to execute in order.

---

## Part 2: Scenario-Based Questions (25)

### 1. Your `terraform apply` fails halfway through, creating some resources but not others. What do you do?
Run `terraform plan` again — Terraform's state now reflects the partially created resources, so plan will show only the remaining changes needed. Fix the underlying error, then re-run `apply`. Avoid manually deleting resources unless you also remove them from state.

### 2. Two team members ran `apply` at the same time and now the state is locked, but the process crashed without releasing the lock. What do you do?
Use `terraform force-unlock <lock-id>` to release the stale lock — but only after confirming no `apply` is actually still running, to avoid corrupting state.

### 3. You need to rename a resource in your configuration without destroying and recreating the underlying infrastructure. How?
Use `terraform state mv <old_address> <new_address>` to update the resource's address in state to match the renamed configuration block, avoiding a destroy/recreate cycle.

### 4. A resource was deleted manually in the AWS console. What happens on the next `terraform plan`?
Terraform will detect the drift (the resource exists in state but not in reality) and plan to recreate it, since the desired state still declares it.

### 5. You want to deploy the same infrastructure to dev, staging, and prod, but with different sizes/configs per environment. How would you structure this?
Use a shared module for the common infrastructure pattern, and separate `.tfvars` files (or workspaces, or separate root modules) per environment to supply environment-specific values.

### 6. Your team wants to prevent accidental deletion of a critical production database via Terraform. How?
Add `lifecycle { prevent_destroy = true }` to the resource block, which causes `terraform destroy` or `apply` (if it would destroy that resource) to fail with an error unless removed.

### 7. You need to migrate from local state to an S3 backend without losing existing resources. What's the process?
Add the `backend "s3" {}` block to your configuration, then run `terraform init`, which will detect the backend change and prompt to migrate/copy the existing state into the new backend.

### 8. A `for_each` loop over a map needs to skip resources where a certain condition is true. How would you approach it?
Filter the map before passing it to `for_each`, typically using a `local` value with a comprehension like:
```hcl
locals {
  filtered = { for k, v in var.items : k => v if v.enabled }
}
```

### 9. You changed an input variable's type and now `terraform plan` shows unexpected resource replacement. How do you investigate?
Run `terraform plan` with `-detailed-exitcode` or inspect the diff carefully; check if the changed variable feeds into an argument that forces replacement (`ForceNew` in provider terms). Use `terraform state show <resource>` to compare current vs desired attributes.

### 10. How would you safely test a destructive change (like resizing a database) before applying it to production?
Use `terraform plan -out=tfplan` to review exactly what will change, ideally test in a non-prod workspace/environment first, and consider `-target` cautiously to scope the initial validation.

### 11. Your CI/CD pipeline needs to run Terraform without manual approval, but you still want a safety net for destructive changes. What's a common pattern?
Use `terraform plan` to generate a plan file, run automated policy checks (e.g., Sentinel, OPA, or `terraform plan -json` parsed for destroy actions), and gate `apply` behind those checks or a required approval step in the pipeline.

### 12. You need to reference an AMI that already exists but isn't managed by your Terraform configuration. How?
Use a `data "aws_ami"` block with appropriate filters to look it up, then reference `data.aws_ami.example.id` in your resource.

### 13. Multiple resources need to be created in a specific order, but there's no direct attribute reference between them. How do you enforce ordering?
Use `depends_on` explicitly on the resource block that must wait, listing the resource(s) it depends on.

### 14. Your state file was accidentally deleted. What are your recovery options?
Check for a `terraform.tfstate.backup` file or remote backend versioning (e.g., S3 versioning) to restore a previous version. If unrecoverable, you may need to `terraform import` all existing resources back into a fresh state file.

### 15. You want to split one large monolithic Terraform configuration into smaller modules without destroying existing resources. What's the safest approach?
Use `terraform state mv` to move resources into their new module addresses as you restructure the code, verifying with `terraform plan` (expecting no changes) after each move.

### 16. A `count`-based resource list had an item removed from the middle of the list, and now Terraform wants to destroy/recreate many unrelated resources. Why, and how do you avoid this?
Because `count` uses numeric indexes, removing a middle item shifts every subsequent index, making Terraform think those resources changed. Switching to `for_each` with a stable key (like a name) avoids this issue going forward.

### 17. You need different cloud providers for different modules in the same configuration (e.g., AWS + Cloudflare for DNS). How do you set this up?
Declare multiple `provider` blocks (one per provider), and optionally use `alias` if you need multiple configurations of the same provider (e.g., multi-region AWS).

### 18. Your organization requires that all secrets (like DB passwords) never appear in plaintext in version control. How do you handle this in Terraform?
Pull secrets from a secrets manager (AWS Secrets Manager, Vault) via data sources at apply time, or use environment variables / encrypted `.tfvars` files that are excluded from version control (`.gitignore`), and mark corresponding variables `sensitive = true`.

### 19. After an `apply`, you realize an output value containing a password was printed to CI logs. How do you prevent this in the future?
Mark the variable and/or output as `sensitive = true`, which suppresses it from CLI output (note: it will still be stored in state, so state must also be protected, e.g., encrypted backend + restricted access).

### 20. You need to roll back to a previous known-good infrastructure state after a bad deployment. What are your options?
If using version control, check out the previous Terraform configuration commit and re-apply; alternatively, use a previous state file snapshot (if using versioned remote state) combined with the matching configuration version — Terraform doesn't have true built-in rollback, so this relies on config + state versioning together.

### 21. Your team wants each pull request to show a preview of infrastructure changes before merging. How would you implement this?
Set up CI to run `terraform plan` on each PR (using a read-only or plan-only credential) and post the plan output as a PR comment, often using tools like Atlantis, Terraform Cloud VCS integration, or custom CI scripts.

### 22. A resource needs to be recreated because a critical field changed that can't be updated in-place, but you also need zero downtime. What Terraform feature helps?
`lifecycle { create_before_destroy = true }` ensures the new resource is created before the old one is destroyed, minimizing downtime (useful for things like load balancer target groups, launch configurations, etc.).

### 23. You suspect someone manually modified tags on a resource outside of Terraform, and you want your next apply to enforce the declared configuration without touching anything else. What do you check?
Run `terraform plan` — it will show the tag drift, and a normal `apply` will correct only that specific attribute back to the declared value, leaving other unmanaged aspects untouched.

### 24. You're managing 100+ nearly identical resources (e.g., IAM users) and want the configuration to remain readable and DRY. What approach fits best?
Use `for_each` over a map or set of names/configs, ideally sourced from a variable or external data file, combined with a module if the resource group is repeated across environments.

### 25. Your infrastructure spans three AWS accounts (dev/staging/prod) and you want a single Terraform codebase to manage all three safely. How would you architect this?
Use provider aliases scoped by account/role (via `assume_role`), combined with separate state files per account/environment (via workspaces or separate backend configs), so that a mistake in one environment's apply cannot affect another.
