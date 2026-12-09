# renovate-config

Central repository for Renovate configuration files.


## Example Usage
```renovate.json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": [
    "github>tx-pts-dai/renovate-config"
  ]
}
```

## Developing Custom Configurations



### Regex Manager

Renovate supports the ECMAScript (JavaScript) flavor of regex.

https://docs.renovatebot.com/modules/manager/regex/

#### Test tool and escaping

https://docs.renovatebot.com/modules/manager/regex/#online-regex-testing-tool-tips

## Exclude rules

*exclude.json* is meant to store configuration for disabling renovate PRs for specific managers on specific repositories or packages.

## HashiCorp hold

*hold-hashicorp.json* holds every `hashicorp/**` update: providers, the Terraform CLI, `hashicorp/setup-terraform` and HashiCorp images. HashiCorp release signing keys were stolen on 2026-12-05 ([HCSEC-2026-64](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems/78844)), and HashiCorp advises to avoid automated Terraform upgrades for now.

Renovate opens no PR for these until someone ticks the update on the repository's Renovate Dashboard. Before approving, check that the release was signed with HashiCorp's new key. Remove the preset from *default.json* once HashiCorp has rotated its keys.

## Contribute

Run *pre-commt run -a* before any commit

We do not accept external contributions to this repository.
