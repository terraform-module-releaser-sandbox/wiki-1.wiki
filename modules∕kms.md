# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "modules_kms" {
  source = "git::ssh://git@github.com/terraform-module-releaser-sandbox/wiki-1.git?ref=450158fe1f20a2cb2cc462a9080047a5174ad705" # v1.0.0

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
| [terraform_data.key](https://registry.terraform.io/providers/hashicorp/terraform/latest/docs/resources/data) | resource |

## Inputs

No inputs.

## Outputs

No outputs.

<!-- END_TF_DOCS -->

# Changelog

## `v1.0.0` (2026-12-23)

- :twisted_rightwards_arrows:**[PR #36](https://github.com/terraform-module-releaser-sandbox/wiki-1/pull/36)** - fix: name the key input

<!-- techpivot/terraform-module-releaser:release-pr:1:terraform-module-releaser-sandbox/wiki-1#36 -->