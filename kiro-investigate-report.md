# Security Group Investigation Report — Moodle on AWS

**Scope:** `terraform/modules/networking/main.tf`, `terraform/modules/database/main.tf`, `terraform/modules/compute/main.tf`, `terraform/main.tf`, `terraform/variables.tf`, `terraform/terraform.tfvars`

---

## Summary

The Security Group design is architecturally correct — the RDS instance is never directly reachable from the internet, and the EC2→RDS ingress rule is scoped to the EC2 security group instead of a broad CIDR. However, three concrete risks exist:

1. **RDS egress is fully open (0.0.0.0/0)** despite the comment saying it should be restricted.
2. **`ssh_allowed_cidr` defaults to `0.0.0.0/0`** in both `variables.tf` and `terraform.tfvars.example`, exposing SSH to the entire internet.
3. **`terraform.tfvars` stores the database password in plain text** (`ChangeMeToSecurePassword123!`) — not committed yet, but a placeholder that is easy to leave in place and leak.

---

## Evidence

### 1. RDS Security Group — egress is fully open

**File:** `terraform/modules/database/main.tf`, lines 10–26

```hcl
resource "aws_security_group" "rds" {
  ...
  # Egress - Restrito (RDS não precisa sair)
  egress {
    description = "Allow all outbound"
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]   # ← contradicts the comment above
  }
}
```

The comment reads *"RDS não precisa sair"* (RDS doesn't need to go out) but the rule allows all outbound traffic to any destination. A fully open egress rule means that if the RDS instance were somehow compromised or if an attacker leveraged the database connection, outbound connections from the database instance would not be blocked at the security group level. For a database that only speaks to one EC2 instance on port 5432, outbound should be limited to that specific security group and port, or removed entirely.

### 2. No ingress rule in the RDS Security Group itself

**File:** `terraform/modules/database/main.tf`; **File:** `terraform/main.tf`, lines 112–120

```hcl
resource "aws_security_group_rule" "rds_ingress_from_ec2" {
  type                     = "ingress"
  from_port                = 5432
  to_port                  = 5432
  protocol                 = "tcp"
  source_security_group_id = module.compute.ec2_security_group_id
  security_group_id        = module.database.db_security_group_id
  description              = "PostgreSQL from EC2"
}
```

The ingress rule is defined correctly as a standalone `aws_security_group_rule` in `main.tf` (to avoid a circular dependency), and it restricts port 5432 access to only the EC2 security group. This is the right pattern. The finding is only about egress, not ingress.

### 3. SSH exposed to 0.0.0.0/0 in defaults

**File:** `terraform/variables.tf`, lines 68–72

```hcl
variable "ssh_allowed_cidr" {
  description = "CIDR permitido para acesso SSH (restrinja ao seu IP)"
  type        = string
  default     = "0.0.0.0/0"    # ← exposes port 22 globally
}
```

**File:** `terraform/terraform.tfvars.example`, line 36

```hcl
ssh_allowed_cidr  = "0.0.0.0/0"  # ⚠️ ALTERE PARA SEU IP/32
```

The comment warns to change it, but the actual default and the example both use `0.0.0.0/0`. Anyone who runs `terraform apply` without setting this value explicitly will expose port 22 to the internet. The active `terraform.tfvars` currently sets it to `138.99.162.82/32`, which is correct — but the default makes the infrastructure insecure for anyone else cloning this repo or deploying without that file.

The EC2 security group in `terraform/modules/compute/main.tf` lines 20–38 applies this variable directly:

```hcl
ingress {
  description = "SSH access"
  from_port   = 22
  to_port     = 22
  protocol    = "tcp"
  cidr_blocks = [var.ssh_allowed_cidr]
}
```

There is no validation on `ssh_allowed_cidr` to reject `/0` values.

### 4. Database password stored in plain text in tfvars

**File:** `terraform/terraform.tfvars`, line 50

```hcl
db_password = "ChangeMeToSecurePassword123!" # ⚠️ ALTERE ESTA SENHA
```

`terraform.tfvars` is correctly listed in `.gitignore` and is not currently tracked by git (confirmed with `git ls-files terraform/terraform.tfvars`). However, the password is still a placeholder string that any team member could use as-is. The `variables.tf` description says to use `TF_VAR_db_password`, but the tfvars file contradicts that guidance. If the gitignore were ever removed, or if the file were copied to a CI secret incorrectly, the password would be exposed.

### 5. `deletion_protection = false` on RDS

**File:** `terraform/modules/database/main.tf`, line 70

```hcl
deletion_protection = false # Para ambiente de desenvolvimento
```

Minor: acceptable for dev, but if this configuration is promoted to production unchanged, the database can be deleted by a single `terraform destroy`. The comment acknowledges this, but there is no environment-conditional guard.

---

## Conclusions

| Risk | Severity | Currently exploitable |
|---|---|---|
| RDS egress 0.0.0.0/0 | Low–Medium | Only if RDS is compromised |
| SSH default 0.0.0.0/0 | High | Yes, for any deploy without custom tfvars |
| Plain-text password in tfvars | Medium | No (file not in git), but fragile |
| No SSH CIDR validation | Medium | Latent — silent misconfiguration |
| `deletion_protection = false` | Low (dev) | Intentional for dev |

---

## Recommendations

### Fix 1 — Restrict RDS egress

Replace the open egress rule in `terraform/modules/database/main.tf` with one that allows only return traffic to the EC2 security group on port 5432:

```hcl
# Remove the open egress block from aws_security_group.rds, then add this rule in main.tf:
resource "aws_security_group_rule" "rds_egress_to_ec2" {
  type                     = "egress"
  from_port                = 5432
  to_port                  = 5432
  protocol                 = "tcp"
  source_security_group_id = module.compute.ec2_security_group_id
  security_group_id        = module.database.db_security_group_id
  description              = "PostgreSQL return traffic to EC2"
}
```

If the RDS needs no outbound at all (true for most configurations), you can remove the egress block entirely — AWS Security Groups are stateful, so responses to inbound connections are allowed automatically.

### Fix 2 — Remove the `ssh_allowed_cidr` default and add validation

In `terraform/variables.tf`:

```hcl
variable "ssh_allowed_cidr" {
  description = "CIDR permitido para acesso SSH. Use seu IP com /32. Nunca use 0.0.0.0/0 em produção."
  type        = string
  # Remove the default entirely — force the caller to provide a value

  validation {
    condition     = !endswith(var.ssh_allowed_cidr, "/0") || var.environment == "dev"
    error_message = "ssh_allowed_cidr must not be 0.0.0.0/0 outside of dev environments."
  }
}
```

Also update `terraform.tfvars.example` to show a placeholder (`"YOUR_IP/32"`) instead of `"0.0.0.0/0"`.

### Fix 3 — Use an environment variable for the database password, remove it from tfvars

Remove `db_password` from `terraform.tfvars` and `terraform.tfvars.example` entirely. Document in the README that the password must be injected at plan/apply time:

```bash
export TF_VAR_db_password="$(pass moodle/db-password)"
terraform apply
```

For the GitHub Actions workflow, store the password as a repository secret and pass it as:
```yaml
env:
  TF_VAR_db_password: ${{ secrets.DB_PASSWORD }}
```

### Fix 4 — Add `deletion_protection = true` for non-dev environments

```hcl
deletion_protection = var.environment != "dev"
```

This guards against accidental destruction when the same code is reused for staging or production.
