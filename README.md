# platform-pipelines

Golden-path CI for `patricks-org`. App teams declare *what* in about ten lines; this repo owns *how*.
This is the GitHub Actions form of a Jenkins shared library: versioned, centrally maintained, called from every service repo.

## Golden paths

| Workflow | For | Status |
|---|---|---|
| [`java-service.yml`](.github/workflows/java-service.yml) | Java services built with Maven into a signed container image | v2 (v1 deprecated) |
| [`gitops-bump.yml`](.github/workflows/gitops-bump.yml) | Deploying the default branch's image to `dev` in the gitops repo | v2 |

## Using `java-service`

```yaml
# .github/workflows/ci.yml
name: ci
on:
  pull_request:
  merge_group:
  push:
    branches: [main]
permissions:
  contents: read
  packages: write
  id-token: write
  attestations: write
jobs:
  golden-path:
    uses: patricks-org/platform-pipelines/.github/workflows/java-service.yml@v2
  gitops:
    needs: golden-path
    uses: patricks-org/platform-pipelines/.github/workflows/gitops-bump.yml@v2
    with:
      image-ref: ${{ needs.golden-path.outputs.image-ref }}
      client-id: ${{ vars.GITOPS_APP_CLIENT_ID }}
    secrets:
      GITOPS_APP_PRIVATE_KEY: ${{ secrets.GITOPS_APP_PRIVATE_KEY }}   # resolves only inside the environment
```

**The gitops App key goes in an environment, never in repo or caller secrets.** Create the `gitops-bump` environment, restrict its deployment branches to `main`, and add the key as its secret `GITOPS_APP_PRIVATE_KEY`. The `bump` job enters that environment, so only `main` runs can read the key. Still pass the secret by name as above: a reusable workflow gets an environment secret only if the caller passes it.

`permissions` must grant at least what the golden path's jobs request. A called workflow can only narrow the caller's token, never widen it, so a missing permission fails the run at startup ("nested job is requesting ..."). `id-token: write` is only used by the `sign and attest` job.

**Require exactly one check: `golden-path / gate`.** It runs with `if: always()` and fails if any job failed or was cancelled, and passes when the plan skipped them (docs-only PR). Enable the merge queue; the `merge_group` trigger is what lets it run there.

### Inputs

| Input | Default | Meaning |
|---|---|---|
| `image-name` | repository name | Image name under `ghcr.io/<owner>/`. Keep the default: admission only admits images named after the repository they were built from. |
| `dockerfile` | `Dockerfile` | Path to the Dockerfile |
| `context` | `.` | Docker build context |
| `platforms` | `linux/amd64,linux/arm64` | Image platforms |

### Outputs

`image`, `digest`, `image-ref` (`image@digest`) and `pushed`. Anything downstream deploys `image-ref`, never a tag.

### What it does

1. **lint** (parallel with test): checks the consumer contract. It then checks that every `FROM` is a platform base image pinned by digest, proven by its SLSA provenance signed by `platform-images`' publish workflow (labels can be forged), and that the platform images ship the JDK pinned in `mise.toml`. Finally it runs `spotless:check` (Java formatting) and hadolint (Dockerfile).
2. **test** (a matrix): one job per affected Maven module, `./mvnw -pl <module> -am verify` on the JDK pinned in `mise.toml` (single-module repos: one `./mvnw verify` job). On PRs, *affected* means modules with changed files plus their dependents; root build files mean all. Surefire reports are uploaded per module.
0. **plan**: decides what this event needs. Pull requests that only touch docs (`*.md`, `docs/`, `LICENSE`) skip lint, test and the image. The merge queue verifies, builds, pushes and signs: that is the release build, because main is fast-forwarded to exactly the tested commit. The push to main then **promotes** that image (verifying its provenance names the commit) instead of rebuilding. Same-repo PRs push and sign preview images.
3. **build image** (after lint and test pass): a multi-arch build with `SKIP_TESTS=true`, since the tests already ran. The merge queue pushes `sha-<commit>`; same-repo PRs push `pr-<number>-<head sha>` (what the preview ApplicationSet deploys). Fork PRs build without pushing. A push to main builds only when the commit skipped the queue. The golden path stamps the app's own OCI labels (`source`, `title`, `revision`, `created`, and `base.name`/`base.digest` of the runtime base) over the ones inherited from the platform image. It also writes `source` as an index annotation, which is where GHCR looks for multi-arch images.
4. **sign and attest** (pushed images only, in its own job so the build never holds an OIDC token): `cosign sign` (keyless; a Sigstore bundle stored as an OCI referrer), an SPDX SBOM from syft, and `actions/attest` SLSA v1 build provenance plus an SBOM attestation, both pushed to the registry and to the GitHub attestations API. The certificate identity is this workflow, not the app:
   `https://github.com/patricks-org/platform-pipelines/.github/workflows/java-service.yml@refs/tags/v2` (issuer `https://token.actions.githubusercontent.com`).
5. **gate**: the single required check.

Verify an image yourself:

```sh
cosign verify ghcr.io/patricks-org/<app>@sha256:... \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --certificate-identity https://github.com/patricks-org/platform-pipelines/.github/workflows/java-service.yml@refs/tags/v2
gh attestation verify oci://ghcr.io/patricks-org/<app>@sha256:... --owner patricks-org \
  --signer-workflow patricks-org/platform-pipelines/.github/workflows/java-service.yml
```

`gitops-bump` (default branch only) verifies that provenance again, then commits the new digest to `apps/<app>/overlays/dev` in the gitops repo through a GitHub App installed only there, and merges the PR (dev is continuously deployed; stage and prod are promoted by PR in the gitops repo).

### Consumer contract

- `./mvnw` (Maven wrapper) at the repository root.
- `mise.toml` (+ `mise.lock`) pinning the JDK. CI installs exactly that version.
- `spotless-maven-plugin` configured in the pom. Fix formatting with `./mvnw spotless:apply`.
- A Dockerfile built **only on platform base images** from [`platform-images`](https://github.com/patricks-org/platform-images#using-them), each `FROM` a literal `<image>:<tag>@sha256:<digest>` (no build-arg bases). `FROM <earlier stage>` is fine. "Platform image" is decided by the image itself: its `org.opencontainers.image.source` label must be the `platform-images` repo. So any language's platform images qualify, and nothing else does.
- `mise.toml` pins the exact Temurin build the platform images ship (e.g. `temurin-21.0.13.1+2.0.LTS` for images labelled `io.github.patricks-org.jdk.version=21.0.13.1+2`). Bump them together.
- The Dockerfile accepts `ARG SKIP_TESTS` (default `false`). With the platform builder, that means `ARG SKIP_TESTS=false` before `RUN platform-build`.
- No labels needed: the golden path sets the image's OCI labels.

## Versioning

See [VERSIONING.md](VERSIONING.md). In short: call `@v2`; breaking changes ship as a new major; a superseded major gets at least 90 days of deprecation warnings before removal.
