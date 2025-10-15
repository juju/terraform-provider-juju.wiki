When you want to create a new release of the provider follow these steps.

# Preparation

## Decide the version number

[Semantic versioning][0] is used to version releases of the provider. 

See HashiCorp's [Version Specification][1] guide for more detailed information.

## Curate the Milestone items

We make releases based on our [milestones](https://github.com/juju/terraform-provider-juju/milestones), and the items in the milestone corresponding to the version being released need to be checked prior to the release.

All the issues and pull-requests in the milestone should be either closed or moved to the next milestone before starting the release process.

# Create a Release Candidate

## Update the `CHANGELOG` and makefile version

See HashiCorp's guide on the [Changelog Specification][2] on how to do this.

Raise and merge a PR updating the `CHANGELOG.md` file.

Update the variable `EDGE_VERSION` in the makefile to the new version.

## Create a tag for the release candidate

Draft a release from: https://github.com/juju/terraform-provider-juju/releases. Use the generate release notes button and set as a pre-release. Under `choose a tag`: create a release and tag for the tip of main in the form, `<version>-rc#`, e.g 0.15.0-rc1. 

As we do not have branches, hold any PRs until we know if the release candidate can be shipped as. These PRs can be marked with the `status/codefreeze` label for identification.

Note: Using a `v` at the beginning of the tag will trigger the release GitHub Action.

### Announce the release candidate

[Announcements](#annoucements) 

Users can use release candidates from GitHub or artefacts built locally by following steps outlined in [Using Release Candidates of the Provider](https://github.com/juju/terraform-provider-juju/wiki/Using-Release-Candidates-of-the-Provider).

# Create a GitHub release

Create a release from: https://github.com/juju/terraform-provider-juju/releases.  Use the generate release notes button and set the latest release. Under `choose a tag`: create a release and tag for the tip of main in the form, `v<version>`, e.g v0.15.0. 

This workflow executes `goreleaser` to build the provider for specified platforms and creates a GitHub *draft* release with build artefacts.

## Publish the GitHub Release

Once happy, go back to the release page click `Publish release`. 

## Close the milestone for this release

https://github.com/juju/terraform-provider-juju/milestones/ 

## Terraform Registry

> **Note** Publish will operate once Terraform Registry integration is setup

The release will automatically be made available via the Terraform Registry. 

## Announcements

1. [CharmHub Discourse](https://discourse.charmhub.io/tags/c/announcements-and-community/33/terraform) using the "announcements" category and "terraform" and "juju" tags.
2. [Terraform Provider for Juju room in the Juju Matrix](https://matrix.to/#/#terraform-provider-juju:ubuntu.com).

## Done!

You have successfully released the provider


[0]: https://semver.org
[1]: https://www.terraform.io/plugin/sdkv2/best-practices/versioning#versioning-specification
[2]: https://www.terraform.io/plugin/sdkv2/best-practices/versioning#changelog-specification