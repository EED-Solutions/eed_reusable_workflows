# EED GitHub Actions Workflows

This repository contains the EED reusable GitHub workflows. The composite
actions they use are maintained separately in
[`eed_composite_actions`](https://github.com/EED-Solutions/eed_composite_actions).

## Components

- Reusable workflows live under `.github/workflows/`:
  - `callable_pytests.yml`
  - `callable_pytests_cov.yml`
  - `callable_publish_pypi.yml`
  - `callable_ruff.yml`

Generated package repositories should use these reusable workflows as their
supported CI interface. Direct use of a composite action is possible for
special cases, but those consumers own their runner setup, matrices, and
action-version pins.

## Using the workflows in a consumer repository

Create one `.github/workflows/ci.yml` in the consumer repository. Trigger it on
pushes to `main`, pull requests targeting `main`, and manual dispatch. The
workflow should call the three reusable workflows at a released version:

```yaml
name: ci

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
  workflow_dispatch:

jobs:
  ruff:
    uses: EED-Solutions/eed_reusable_workflows/.github/workflows/callable_ruff.yml@0.3.0
  pytests:
    uses: EED-Solutions/eed_reusable_workflows/.github/workflows/callable_pytests.yml@0.3.0
  pytests-cov:
    uses: EED-Solutions/eed_reusable_workflows/.github/workflows/callable_pytests_cov.yml@0.3.0
    with:
      package_name: my_python_package
```

Replace `my_python_package` with the importable Python package name. Keep the
distribution name in `pyproject.toml` separate if it uses kebab-case.

Use a published stable version tag such as `0.3.0`, not `main`, for production
consumer workflows. Each reusable workflow pins its composite action from
`eed_composite_actions` to a separate stable version. These versions are
independent: for example, workflow release `0.3.0` can use actions release
`0.1.0`.
Consumers do not need to reference or update action versions directly.

Use prerelease tags such as `0.3.0-rc.1` only for integration testing. Mark
them as prereleases on GitHub and do not recommend them for production
consumers. Publish the stable tag on the same commit only after the
Copier-generated canary repository has validated the candidate.

## Publishing a Python package

Generated package repositories receive a separate `publish.yml` workflow. It
calls `callable_publish_pypi.yml` when a GitHub Release is published:

- GitHub prereleases publish to TestPyPI.
- Stable GitHub Releases publish to PyPI.
- The release tag must match the version in both built distributions. Projects
  may declare a static version or derive it from Git tags, for example with
  Hatch-VCS. The publisher fetches Git tags before building and validates the
  wheel and source-distribution metadata against the release tag. Supported
  tags are stable versions such as `1.2.0` and release candidates such as
  `1.2.0-rc.1` (published as `1.2.0rc1`).

Before the first upload, configure a [Trusted Publisher](https://docs.pypi.org/trusted-publishers/adding-a-publisher/)
for the package on each index. For a package that does not exist yet, configure
a [pending publisher](https://docs.pypi.org/trusted-publishers/creating-a-project-through-oidc/);
the first successful upload creates the project. Use the generated repository,
the workflow filename `publish.yml`, and the matching GitHub environment:
`testpypi` on TestPyPI and `pypi` on PyPI. Trusted Publishing uses GitHub OIDC,
so no PyPI API token needs to be stored as a repository secret. Configure
both publishers if you plan to publish release candidates to TestPyPI and
stable versions to PyPI.

The reusable workflow builds the wheel and source distribution, then publishes
those build artifacts in a separate job. Since publishing uses a reusable
workflow, validate the OIDC publisher configuration with a canary package on
TestPyPI before relying on production publishing.

## CI for this repository

This repository's own `ci.yml` runs Ruff directly on pushes to `main`, pull
requests targeting `main`, and manual dispatch. It does not call the reusable
workflows hosted here. That avoids making this repository's CI depend on a
workflow release tag that may not exist yet while a new version is being
prepared.

The `pytests.yml` and `ruff.yml` workflows are manual-dispatch wrappers around
the reusable workflows. They are useful for checking a published release and
are not the repository's pull-request CI.

## Releasing and validating a version

1. Make and review reusable-workflow changes. Its standalone Ruff CI does not
   depend on a release tag.
2. Merge the changes to `main` after CI passes.
3. Create an immutable workflow prerelease tag on that commit, for example
   `0.3.0-rc.1`. The callable workflows in this candidate already pin a stable
   action version from `eed_composite_actions`.
4. Update the Copier-generated canary to use the candidate workflow tag and
   verify its CI. If action changes are also required, release those from
   `eed_composite_actions` first and update the action pin in this repository.
5. After the candidate passes, create the stable workflow tag on the same
   commit. Do not move or reuse published tags.
6. Update the template to use the stable workflow tag and verify it in the
   canary before broad rollout.

For action changes, follow the separate action-repository release process
documented in
[`eed_composite_actions`](https://github.com/EED-Solutions/eed_composite_actions#releasing-actions).
The template's maintainer guide documents the complete rollout sequence:
[eed_package_template/CONTRIBUTING.md](https://github.com/EED-Solutions/eed_package_template/blob/main/CONTRIBUTING.md).
