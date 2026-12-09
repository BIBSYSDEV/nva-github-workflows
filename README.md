# NVA Github workflows

This repository holds GitHub workflows that are intended to be shared across NVA repositories.

## Development

Versioning is done by keeping one long-lived branch per major version that can be referenced by calling workflows in other repositories.
Do not introduce breaking changes in existing branches.
To add changes that would require changes in caller workflows, create a new branch from the current newest major version with the same name pattern (e.g. `v2`, `v3` etc).

The branch rule stays until every caller pins a release (see [Releases](#releases)), since a caller on `@v2` runs each merge at once.

## Releases

The [release workflow](.github/workflows/release.yml) releases every merge to `v2`.
It tags the merged commit with the next version and creates a GitHub release with generated notes.
The pull request title decides the version:

- A breaking change, marked with `!` (`feat!:`, `fix(java)!:`), bumps the major version.
- `feat:` bumps the minor version.
- Anything else bumps the patch version.

A merge that only changes Markdown files, `templates/` or `.github/dependabot.yml` gets no release of its own, since callers never run those files.
The next release includes it.

Never move or delete a released tag: callers pin its commit.

## Usage

Pin the commit SHA of the newest [release](https://github.com/BIBSYSDEV/nva-github-workflows/releases), with the version in a comment.
With the `github-actions` entry from the [Dependabot template](#dependabot), Dependabot opens a pull request for each new release and updates the comment too.
To find the commit of a release:

```shell
gh api repos/BIBSYSDEV/nva-github-workflows/commits/v2.0.0 --jq .sha
```

Callers on `@v2` keep working while they move to pinned releases.

### v2 (recommended)

```yml
# Filename: .github/workflows/build.yml
name: Build

on:
  push:
    branches: [main]
  pull_request:
    types: [opened, reopened, synchronize]

permissions:
  contents: write # To submit dependency graph
  checks: write # To publish test results
  pull-requests: write # To comment on PRs

jobs:
  build:
    uses: BIBSYSDEV/nva-github-workflows/.github/workflows/java.yml@<commit SHA of the release> # v2.0.0
    secrets:
      codacy_token: ${{ secrets.CODACY_PROJECT_TOKEN }}
```

The workflow cancels the older runs of a pull request when a new commit is pushed, so the caller needs no `concurrency` of its own.

This workflow does not lint OpenAPI documents.
Lint them with [Spectral](https://github.com/stoplightio/spectral) in the Gradle build instead, through `nva.spectral` in [nva-gradle-plugins](https://github.com/BIBSYSDEV/nva-gradle-plugins#configuration):

```groovy
nva {
    spectral {
        documents = ['docs/*.yaml']
        rulesetFile = file('.spectral.yaml') // optional, defaults to the ruleset bundled with nva-gradle-plugins
    }
}
```

The inputs `lint_openapi` and `openapi_files` are deprecated and ignored.
They stay declared because a caller that passes an undeclared input fails, and will be removed once no caller passes them.

The CloudFormation linting job runs [cfn-lint](https://github.com/aws-cloudformation/cfn-lint) on `template.yaml` in the repository root.
To lint other templates, list them under `templates` in a `.cfnlintrc.yaml` in the repository root:

```yaml
templates:
  - infrastructure/*.yaml
```

Running `cfn-lint` locally in the repository root picks up the same file.
Set `lint_cloudformation: false` to skip the job.

### v1 (legacy)

```yml
# Filename: .github/workflows/build.yml
name: Build

on:
  push:
    branches: [main]
  pull_request:
    types: [opened, reopened, synchronize]

permissions:
  contents: read
  checks: write
  pull-requests: write

jobs:
  build:
    uses: BIBSYSDEV/nva-github-workflows/.github/workflows/java.yml@v1
    secrets:
      codacy_token: ${{ secrets.CODACY_PROJECT_TOKEN }}
```

## Publishing to Maven Central

`maven-central.yml` publishes a library to Maven Central.
A first job looks up the version on Maven Central, and the publish job runs only when the version is not there yet.
So a push that does not change the version skips the publish, asks no one for approval, and ends green.

The publish job only compiles, signs and publishes:

- `setup-gradle` validates the Gradle wrapper JAR before Gradle starts, and the job fails if it is not an official one.
- No tests, check tooling or cache: the job has no access to the Actions cache, and Gradle runs with `--no-build-cache`.
- The token is read-only, and the checkout does not keep it.
- The job runs in the GitHub Environment `maven-central` in the calling repository.

A repository adopts it with a workflow like this:

```yml
# Filename: .github/workflows/maven-central.yml
name: Publish to Maven Central

on:
  push:
    branches: [main]

permissions:
  contents: read

jobs:
  publish:
    uses: BIBSYSDEV/nva-github-workflows/.github/workflows/maven-central.yml@<commit SHA of the release> # v2.1.0
    secrets:
      OSSRH_USERNAME: ${{ secrets.OSSRH_USERNAME }}
      OSSRH_PASSWORD: ${{ secrets.OSSRH_PASSWORD }}
      SIGNING_KEY: ${{ secrets.SIGNING_KEY }}
      SIGNING_PASSWORD: ${{ secrets.SIGNING_PASSWORD }}
```

Pass the four secrets by name, never with `secrets: inherit`, which would hand every secret in the repository to the job.

The only input is `java_version`, the JDK version from Corretto, which defaults to `21`.

The workflow has two outputs for jobs that run after it:

- `version`: the version the build defines.
- `already_published`: `true` when the version was on Maven Central already, so the publish was skipped.

The job runs `./gradlew --no-build-cache publishToSonatype closeAndReleaseSonatypeStagingRepository`, so the build has to:

- apply the Gradle Nexus publish plugin with a repository named `sonatype`,
- sign the publications it publishes (`sign publishing.publications`), which makes `publishToSonatype` run the signing tasks,
- read the secrets from the Gradle properties `sonatypeUsername`, `sonatypePassword`, `signingKey` and `signingPassword`, which the job sets through `ORG_GRADLE_PROJECT_` variables,
- give every publication the same version: the lookup fails otherwise, and counts the version as released when any one of them is on Maven Central.

### The environment

The job that calls a reusable workflow cannot set an environment, so the job in `maven-central.yml` sets it.
Create an environment named `maven-central` in the publishing repository before the first run.
Limit its deployment branches to `main`, or to the version tags in a repository that publishes on a release.
A run that refers to an environment that does not exist creates it, with no deployment rules and no secrets.

The secrets can stay repository secrets when a repository switches, and move to the environment later.
An environment secret takes precedence over a repository secret with the same name, so the caller passes the same names before and after the move.
Delete the repository secrets once the environment has them.

### A GitHub release for each published version

`github-release.yml` tags the commit of the run as `v` plus the version, and creates a GitHub release with generated notes.
It fails when the tag exists.
To release each version that reaches Maven Central, add a job after the publish:

```yml
  release:
    needs: publish
    if: needs.publish.outputs.already_published != 'true'
    permissions:
      contents: write # To create the tag and the release
    uses: BIBSYSDEV/nva-github-workflows/.github/workflows/github-release.yml@<commit SHA of the release> # v2.1.0
    with:
      version: ${{ needs.publish.outputs.version }}
```

The job is skipped when the publish fails or is rejected in the environment.
If the release job itself fails after a publish, re-run the failed job or create the release by hand, since later pushes skip it.
Compare with `!= 'true'`, not `== 'false'`.
If the outputs ever go missing, the job then fails on the empty version, where `== 'false'` would skip every release without a sign.

## Dependabot

Every NVA repository should have a Dependabot config that follows the shared [template](templates/dependabot.yml).
Copy it to `.github/dependabot.yml` and change only what the repository needs.
The template is the source of truth, so change it here first when the convention changes.

What it sets up:

- Weekly runs on Monday at 07:00, Europe/Oslo.
- One grouped pull request per ecosystem for minor and patch updates.
  Major updates get a pull request each.
- A 7-day cooldown, so a release that gets yanked or patched is usually caught before it reaches us.
  Our own artifacts (`com.github.bibsysdev:*`) and our own workflows and actions (`BIBSYSDEV/*`) are exempt, since we release them ourselves, usually to get a fix out.
- Commit message prefixes `build` for dependencies and `ci` for GitHub Actions.

The template is written for Gradle repositories.
Listing the root directory is enough for Gradle: Dependabot has been observed to open pull requests for `buildSrc/build.gradle` and `build-logic/build.gradle` with only `/` configured.

For an npm or uv repository, change `package-ecosystem` to `npm` or `uv`, rename the group to match (`npm-minor-and-patch`, `python-minor-and-patch`), and remove the cooldown `exclude` from that entry.
Keep the `exclude` in the `github-actions` entry.
A repository with more than one ecosystem gets one `updates` entry per ecosystem.

Dependabot does not follow `nvaCommonsVersion` in `gradle.properties`, so nva-commons and the shared version catalog are still bumped by hand.
