# Changelog

All notable changes to the golden-path workflows. Versions follow [VERSIONING.md](VERSIONING.md).

## v2.2.2 (2026-12-16)

- Fix for v2.2.1: the caller must pass `GITOPS_APP_PRIVATE_KEY: ${{ secrets.GITOPS_APP_PRIVATE_KEY }}` under `secrets:`. A reusable workflow job that sets `environment` gets the environment's value only for secrets its caller passed; an unpassed one is silently empty, and v2.2.1's docs said not to pass it. The secret still resolves only inside the main-only environment. The error now names both causes.

## v2.2.1 (2026-12-16)

- **gitops-bump reads the App key from an environment.** The `bump` job runs in the caller's `gitops-bump` environment (input `credentials-environment`), and the key is that environment's secret `GITOPS_APP_PRIVATE_KEY`. Restrict the environment to the default branch, and branch workflows can no longer read the key.
- Passing `secrets: private-key` still works but warns, and is deprecated (support ends in v3). To migrate: create the environment, restrict it to the default branch, add the secret there, stop passing `private-key`, and remove the repo from any org-level copy of the key.
- A missing key fails with the exact `gh secret set` command.

## v2.2.0 (2026-12-14)

No consumer changes needed.

- **Test matrix over affected Maven modules.** `plan` reads the root pom's `<modules>` and each module's dependencies. On a PR it tests the modules whose files changed plus every module that depends on them, transitively. Anything outside a module that isn't docs (root pom, wrapper, `mise.toml`, Dockerfile, workflows) tests all modules; so do the merge queue and main. `test` becomes one job per module (`test (<module>)`, `./mvnw -pl <module> -am verify`); a single-module repo gets one `test (.)` job. Test reports are uploaded per module (`test-reports-<module>`).
- *Resolve dependencies* uses `dependency:go-offline -DexcludeReactor=true` for multi-module builds (`dependency:resolve` would look for not-yet-built sibling modules in Maven Central).
- Multi-module apps build with `ENV PLATFORM_MODULE=<module>` on platform-images `acc2afc` or later.

## v1.0.1 (2026-12-14, `release/v1` branch)

- Deprecation: every v1 run warns that v1 gets security fixes only until 2027-03-14 and links the v2 migration.

## v2.1.0 (2026-12-14)

No consumer changes needed.

- **Build once through the merge queue.** `merge_group` (into the default branch) now pushes and signs `sha-<commit>`; GitHub fast-forwards main to exactly that commit, so the push to main no longer rebuilds. A new `promote queue build` job verifies the image's provenance names this exact commit and the golden path, and hands its digest to the outputs (`gitops-bump` deploys it). If no queue build exists (merged around the queue), main falls back to building and signing, with a warning.
- **Base images are verified by signed provenance, not by label.** Lint's *Platform base images* step requires each `FROM` to carry SLSA provenance signed by `patricks-org/platform-images/.github/workflows/publish.yml` on main (`gh attestation verify --bundle-from-oci`). Bases published before platform-images `d559bd1` have none: bump to a newer digest.
- `gitops-bump`: verifies the provenance names exactly the commit on main (`--source-digest`) and accepts builds from main or its merge queue; the PR now auto-merges once the gitops repo's required checks pass instead of merging immediately. The job is named `bump` (was the unevaluated `bump ${{ inputs.environment }}` when skipped).
- `plan` warns when the `image-name` input differs from the repository name: admission only admits `ghcr.io/<owner>/<name>` built from `<owner>/<name>`.

## v2.0.0 (2026-12-14)

Breaking: consumers must grant `id-token: write` and `attestations: write`, and the required check is now `golden-path / gate`. Migration: copy the README example (add the two permissions, `merge_group`, `@v2`) and require `golden-path / gate` instead of the individual jobs.

- **Supply chain.** New `sign and attest` job (only job with `id-token: write`): cosign 3.1.6 keyless signature, syft SPDX SBOM, `actions/attest` SLSA v1 build provenance and SBOM attestation, all pushed to GHCR as OCI referrers. Signer identity: `.../java-service.yml@refs/tags/v2`.
- **plan** job: docs-only PRs skip lint, test and the image; `merge_group` verifies and builds without pushing; PR images are tagged `pr-<number>-<head sha>` (previews), default-branch images `sha-<commit>`.
- **gate** job (`if: always()`): the single required check.
- New reusable workflow `gitops-bump.yml`: verifies the image's provenance (default branch, golden-path signer) and deploys its digest to the gitops repo's dev overlay through a GitHub App token.

## v1.0.0 (2026-12-14)

First release of `java-service.yml`.

- Parallel `lint` (consumer-contract check, platform-base check, JDK parity check, Spotless, hadolint) and `test` (`./mvnw verify` on the `mise.toml` JDK, reports uploaded) jobs.
- `build image`: multi-arch (`linux/amd64,linux/arm64`) Buildx build with the GHA layer cache. It pushes to GHCR by digest on the default branch and same-repo PRs, and only builds on fork PRs.
- The Maven cache key rolls over monthly (`maven-<os>-<yyyy-mm>-<pom hash>`), so stale artifacts brought back by the `restore-keys` fallback can't accumulate indefinitely.
- Platform-base enforcement: every `FROM` must be a digest-pinned image whose `org.opencontainers.image.source` is `patricks-org/platform-images`. It's language-agnostic, and each violation gets an actionable error.
- JDK parity: the `mise.toml` Temurin pin must equal the `io.github.patricks-org.jdk.version` label of the platform images.
- App OCI labels (`source`, `title`, `revision`, `created`, `base.name`, `base.digest`) override the ones inherited from the platform base. `source` is also written as an index annotation for GHCR.
- `lint` and `test` fetch Maven through the wrapper first: Maven Central, then, if it refuses (the warning shows its HTTP status), Google's Maven Central mirror via `MVNW_REPOURL`, which is exported to the rest of the job. The wrapper still verifies `distributionSha256Sum`. Maven Central refuses some CI runner IPs outright, and the wrapper never retries (pipeline-lab ADR 0009).
- `lint` and `test` resolve dependencies and plugins up front. If Maven Central refuses a transfer (the warning shows its HTTP status), they retry with `-U` through a global settings file that mirrors `central`, and export `MAVEN_ARGS` for the rest of the job (pipeline-lab ADR 0010).
- The formatting hint ("run `./mvnw spotless:apply`") appears only when Spotless actually reports violations. Any other Spotless-step failure says so instead.
- Outputs `image`, `digest`, `image-ref` and `pushed`.
- Least-privilege `permissions` per job; every action pinned by commit SHA.
