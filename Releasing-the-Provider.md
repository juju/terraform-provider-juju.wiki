When you want to create a new release of the provider follow these steps.

## Create a Release Candidate

Create a tag for the tip of main which begins with `rc` then the expected release number. As we do not have branches, hold any PRs until we know if the release candidate can be shipped as is.

## Decide the version number

[Semantic versioning][0] is used to version releases of the provider. 

See HashiCorp's [Version Specification][1] guide for more detailed information.

### Pre-release versioning 

Our pre-`1.0.0` releases are increments of `MINOR` and `PATCH` components, e.g. `0.1.0`, `0.1.1`, `0.2.0`, `0.3.0` etc..

- `MAJOR` is always set to `0`
- `MINOR` increments are used to signify addition of new features, breaking changes etc... (It effectively acts as the `MAJOR` component)
- `PATCH` increments for fixing of bugs.

## Curate the Milestone items

We make releases based on our [milestones](https://github.com/juju/terraform-provider-juju/milestones), and the items in the milestone corresponding to the version being released need to be checked prior to the release.

All the issues and pull-requests in the milestone should be either closed or moved to the next milestone before starting the release process.

## Update the `CHANGELOG`

See HashiCorp's guide on the [Changelog Specification][2] on how to do this.

Raise and merge a PR updating the `CHANGELOG.md` file.

## Create a GitHub release

Create a git tag in the form of `v*` matching the version you are releasing, e.g.:

```sh
git tag v0.1.0
```

Push the tag to trigger the Release workflow:

```
git push origin v0.1.0
```

This workflow executes `goreleaser` to build the provider for specified platforms and creates a GitHub *draft* release with build artefacts.

## Update GitHub release notes

Take the new contents of the `CHANGELOG.md` added in the earlier PR and use it to form the description of the GitHub release.

## Publish the GitHub Release

If the release is a pre-release, ensure you select the "This is a pre-release" so it is appropriately labelled in the UI.

Once happy, click `Publish release`. 

## Terraform Registry

> **Note** Publish will operate once Terraform Registry integration is setup

The release will automatically be made available via the Terraform Registry. 

## Notifications

1. [CharmHub Discourse](https://discourse.charmhub.io/tags/c/announcements-and-community/33/terraform) using the "announcements" category and "terraform" and "juju" tags.
2. [Terraform Provider for Juju room in the Juju Matrix](https://matrix.to/#/#terraform-provider-juju:ubuntu.com).

## Done!

You have successfully released the provider

Users can use pre-releases from GitHub or artefacts built locally by following steps outlined in [Using Early Releases of the Provider](https://github.com/juju/terraform-provider-juju/wiki/Using-Early-Releases-of-the-Provider).

[0]: https://semver.org
[1]: https://www.terraform.io/plugin/sdkv2/best-practices/versioning#versioning-specification
[2]: https://www.terraform.io/plugin/sdkv2/best-practices/versioning#changelog-specification