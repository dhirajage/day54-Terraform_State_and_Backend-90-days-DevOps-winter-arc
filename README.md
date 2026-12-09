# DevOps Winter Arc — Day 54: Terraform State & Backend Management

A hands-on DevOps lab exploring how Terraform tracks infrastructure using state files, safe state inspection commands, local vs. remote backends, state locking, and security best practices.

## Architecture Diagram

![Terraform State & Backend Architecture](screenshots/architecture-diagram.png)

## Lab Overview & Commands Practiced

This lab uses Terraform's `local` provider to safely inspect state metadata without provisioning cloud resources.

```bash
# Initialize provider plugins and backend
terraform init

# Preview infrastructure changes
terraform plan

# Provision local_file.demo and generate terraform.tfstate
terraform apply -auto-approve

# List all resources tracked in state
terraform state list

# Inspect detailed attributes of a specific resource
terraform state show local_file.demo

# Output raw state JSON (safe for inspection/backup)
terraform state pull

# Human-readable state summary
terraform show

# Clean up local lab resources
terraform destroy -auto-approve
```

## State Management Exercises

### 1. Impact of Lost or Manually Edited State

* **If State is Lost:** Terraform loses its mapping between `.tf` configuration blocks and real-world resources. Subsequent `terraform apply` runs will attempt to create duplicate resources or fail with conflict errors, requiring manual `terraform import` recovery.

* **If State is Manually Edited:** Invalid JSON syntax breaks all Terraform CLI operations. Modifying resource IDs or dependencies introduces state drift, risking unintended destruction or recreation of live infrastructure.

### 2. `terraform state mv` vs. `terraform state rm`

| Command | Purpose | Common Use Case | 
| ----- | ----- | ----- | 
| `terraform state mv <src> <dst>` | Renames or moves a resource address inside the state file without touching real infrastructure. | Refactoring resources into modules or renaming resource blocks cleanly without forcing a destroy/recreate cycle. | 
| `terraform state rm <addr>` | Removes a resource from Terraform state tracking while leaving the actual resource running. | Transferring resource ownership to another Terraform state/team or retiring IaC management safely. | 

## Backend Concepts

* **What a Backend Does:** Defines where Terraform stores its state snapshots and how operations are executed.

* **Local Backend:** Stores `terraform.tfstate` as plain JSON on the local filesystem. Ideal for solo learning, but unsafe for teams due to lack of locking and shared access.

* **Remote Backend:** Stores state in a centralized, shared service (e.g., AWS S3, GCS, Azure Blob, Terraform Cloud), enabling seamless team collaboration against a single source of truth.

* **State Locking:** Acquires a lock before write operations (`apply`, `destroy`) so two engineers cannot modify state simultaneously and corrupt it. Supported by S3, GCS, Azure Blob, and Terraform Cloud.

* **Security, Encryption & Backups:** Because state files store sensitive values (passwords, keys, tokens) in plain text, remote backends must enforce encryption at rest (SSE-KMS), strict IAM least-privilege access, and versioning for disaster recovery.

### Reference S3 Backend Configuration

```hcl
terraform {
  backend "s3" {
    bucket = "EXISTING-BUCKET-NAME"     # Pre-existing S3 bucket storing state
    key    = "day54/terraform.tfstate"  # Path/filename inside the S3 bucket
    region = "ap-south-1"               # AWS region where the bucket resides
  }
}
```

> **Note:** Updating a backend configuration requires running `terraform init` (and migrating state if moving from local to remote).

## Security & Hygiene Rules

* Never commit `*.tfstate`, `*.tfstate.backup`, or `*.tfvars` files to version control.

* Always treat state files as sensitive secrets.

* Never edit `terraform.tfstate` manually; always use `terraform state` subcommands.

* Enforce `.gitignore` rules before pushing changes.