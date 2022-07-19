An early release of the provider is an `0.y.z` release that is not present in the Terraform Registry. To use an early release it must be downloaded from GitHub and installed manually. 

These instructions describe setting up a file system mirror for the Juju Terraform Provider. This allows Terraform to resolve the provider locally rather than from the Terraform Registry.

Other methods are available – please refer to Terraform documentation.

## Create a File System Mirror for the Juju Terraform Provider

1. Create a directory for the Juju provider releases:
```
mkdir -p /usr/share/terraform/providers/juju
```
2. Use the following command to create a [cli configuration file][1] that instructs Terraform to use the directory as a mirror for the provider:
```shell
cat << EOF > ~/.terraformrc
provider_installation {
  filesystem_mirror {
    path    = "/usr/share/terraform/providers/juju"
    include = ["registry.terraform.io/canonical/juju"]
  }
  direct {
    exclude = ["registry.terraform.io/canonical/juju"]
  }
}
EOF
```
3. Download the distribution for your platform from the available [releases][0]
4. Place the zip archive under `/usr/share/terraform/providers/juju`
5. Declare the provider in your Terraform configuration ensuring you set the correct `version`, for example:
```hcl
terraform {
  required_providers {
    juju = {
      source  = "canonical/juju"
      version = "0.0.1"
    }
  }
}
```
6. Initialise the current working directory containing your Terraform configuration files:
```shell
terraform init
```

Further early releases only need to placing in `/usr/share/terraform/providers/juju`, but when doing so, ensure you update the provider `version` in your Terraform projects.

[0]: https://github.com/juju/terraform-provider-juju/releases
[1]: https://www.terraform.io/cli/config/config-file
[2]: https://registry.terraform.io