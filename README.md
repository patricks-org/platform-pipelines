# platform-pipelines

Golden-path CI for `patricks-org`. App teams declare *what* in about ten lines; this repo owns *how*.
This is the GitHub Actions form of a Jenkins shared library: versioned, centrally maintained, called from every service repo.

## Golden paths

| Workflow | For | Status |
|---|---|---|
| [`java-service.yml`](.github/workflows/java-service.yml) | Java services built with Maven into a container image | v1 |

## Using `java-service`

```yaml
# .github/workflows/ci.yml
name: ci
on:
  pull_request:
  push:
    branches: [main]
permissions:
  contents: read
  packages: write
jobs:
  golden-path:
    uses: patricks-org/platform-pipelines/.github/workflows/java-service.yml@v1
```

`permissions` must grant at least what the golden path's jobs request. A called workflow can only narrow the caller's token, never widen it, so a missing `packages: write` fails the run at startup.

### Inputs

| Input | Default | Meaning |
|---|---|---|
| `image-name` | repository name | Image name under `ghcr.io/<owner>/` |
| `dockerfile` | `Dockerfile` | Path to the Dockerfile |
| `context` | `.` | Docker build context |
| `platforms` | `linux/amd64,linux/arm64` | Image platforms |

### Outputs

`image`, `digest`, `image-ref` (`image@digest`) and `pushed`. Anything downstream deploys `image-ref`, never a tag.

### What it does

1. **lint** (parallel with test): checks the consumer contract. It then checks that every `FROM` is a platform base image pinned by digest, and that the platform images ship the JDK pinned in `mise.toml`. Finally it runs `spotless:check` (Java formatting) and hadolint (Dockerfile).
2. **test**: `./mvnw verify` on the JDK pinned in the repo's `mise.toml`. Surefire reports are uploaded as the `test-reports` artifact.
3. **build image** (after lint and test pass): a multi-arch build with `SKIP_TESTS=true`, since the tests already ran. On the default branch and on same-repo PRs, the image is pushed to GHCR and tagged `sha-<commit>`. Fork PRs build without pushing. The golden path stamps the app's own OCI labels (`source`, `title`, `revision`, `created`, and `base.name`/`base.digest` of the runtime base) over the ones inherited from the platform image. It also writes `source` as an index annotation, which is where GHCR looks for multi-arch images.

### Consumer contract

- `./mvnw` (Maven wrapper) at the repository root.
- `mise.toml` (+ `mise.lock`) pinning the JDK. CI installs exactly that version.
- `spotless-maven-plugin` configured in the pom. Fix formatting with `./mvnw spotless:apply`.
- A Dockerfile built **only on platform base images** from [`platform-images`](https://github.com/patricks-org/platform-images#using-them), each `FROM` a literal `<image>:<tag>@sha256:<digest>` (no build-arg bases). `FROM <earlier stage>` is fine. "Platform image" is decided by the image itself: its `org.opencontainers.image.source` label must be the `platform-images` repo. So any language's platform images qualify, and nothing else does.
- `mise.toml` pins the exact Temurin build the platform images ship (e.g. `temurin-21.0.13.1+2.0.LTS` for images labelled `io.github.patricks-org.jdk.version=21.0.13.1+2`). Bump them together.
- The Dockerfile accepts `ARG SKIP_TESTS` (default `false`). With the platform builder, that means `ARG SKIP_TESTS=false` before `RUN platform-build`.
- No labels needed: the golden path sets the image's OCI labels.

## Versioning

See [VERSIONING.md](VERSIONING.md). In short: call `@v1`; breaking changes ship as `v2`; a superseded major gets at least 90 days of deprecation warnings before removal.
