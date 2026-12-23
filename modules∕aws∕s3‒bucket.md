# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "modules_aws_s3_bucket" {
  source = "git::ssh://git@github.com/terraform-module-releaser-sandbox/wiki-1.git?ref=859cc01cc3435d5e3c245bab438f6768be153a0a" # v1.1.0

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

No requirements.

## Providers

| Name | Version |
|------|---------|
| terraform | n/a |

## Modules

No modules.

## Resources

| Name | Type |
|------|------|
| [terraform_data.bucket](https://registry.terraform.io/providers/hashicorp/terraform/latest/docs/resources/data) | resource |
| [terraform_data.tags](https://registry.terraform.io/providers/hashicorp/terraform/latest/docs/resources/data) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| bucket | Name of the bucket | `string` | n/a | yes |

## Outputs

No outputs.

<!-- END_TF_DOCS -->

# Changelog

## `v1.1.0` (2026-12-23)

- :twisted_rightwards_arrows:**[PR #37](https://github.com/terraform-module-releaser-sandbox/wiki-1/pull/37)** - feat: add tags to the bucket

<!-- techpivot/terraform-module-releaser:release-pr:1:terraform-module-releaser-sandbox/wiki-1#37 -->

## `v1.0.0` (2026-12-23)

- :twisted_rightwards_arrows:**[PR #36](https://github.com/terraform-module-releaser-sandbox/wiki-1/pull/36)** - fix: name the key input

<!-- techpivot/terraform-module-releaser:release-pr:1:terraform-module-releaser-sandbox/wiki-1#36 -->