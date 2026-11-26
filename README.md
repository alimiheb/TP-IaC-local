# Infrastructure as Code with Terraform + GitHub Actions

A two-tier stack — a **PostgreSQL database** and an **nginx web container** — declared in **Terraform** with the Docker provider, and validated/applied automatically by a **GitHub Actions** workflow.

## What it provisions

```mermaid
flowchart LR
    TF[Terraform] -->|docker provider| DB[(postgres container<br/>:5432)]
    TF -->|builds ./docker-build| APP[nginx web container<br/>:8083 → 80]
    APP -. depends_on .-> DB
```

| File | Purpose |
|---|---|
| `main.tf` | Images and containers (PostgreSQL, web app built from `docker-build/Dockerfile`), explicit `depends_on` ordering |
| `variables.tf` | Database name/user/password and external port as input variables |
| `outputs.tf` | Container name and the app URL |
| `.github/workflows/terraform.yml` | CI: `init` → `plan` on every push and PR, `apply` only on pushes to `main` |

## Run it

```bash
terraform init
terraform plan
terraform apply          # app on http://localhost:8083
terraform destroy
```

Override variables without editing code, e.g. `terraform apply -var="db_password=$DB_PASSWORD"`.

## Notes

- The plan runs on pull requests so changes are reviewed before they are applied; apply is gated to `main`.
- The default credentials in `variables.tf` are for local use only — in a real environment they would come from `TF_VAR_*` secrets or a secrets manager.

## Stack

Terraform · Docker provider (kreuzwerker/docker) · Docker · PostgreSQL · nginx · GitHub Actions
