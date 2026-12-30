---
name: terraform
description: Terraform に関するガイドライン。
---

# Terraform

## Style guide

- https://developer.hashicorp.com/terraform/language/style に従う。
- ファイルはサービス単位で分割する。

例：

| リソース          | ファイル名 |
| ----------------- | ---------- |
| `aws_ecs_service` | `ecs.tf`   |

## Backend

```hcl
terraform {
  backend "s3" {
    bucket       = "terraform-state-370106426606-ap-northeast-1-an"
    key          = "github.com/shibataka000/<REPO>[/PATH]"
    region       = "ap-northeast-1"
    use_lockfile = true
  }
}
```

## Lint and test

Terraform コードを更新したら以下のコマンドを実行する。

```bash
terraform validate
terraform fmt -check -diff -recursive
tflint --recursive
trivy config .
terraform test
```
