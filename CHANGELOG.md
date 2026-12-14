# Changelog

All notable changes to the golden-path workflows. Versions follow [VERSIONING.md](VERSIONING.md).

## v1.0.1 (2026-12-14)

- Deprecation: every run warns that v1 gets security fixes only until 2027-03-14 and links the v2 migration (VERSIONING.md).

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
