# Changelog

All notable changes to the golden-path workflows. Versions follow [VERSIONING.md](VERSIONING.md).

## v1.0.0

First release of `java-service.yml`.

- Parallel `lint` (consumer-contract check, Spotless, hadolint) and `test` (`./mvnw verify` on the `mise.toml` JDK, reports uploaded) jobs.
- `build image`: multi-arch (`linux/amd64,linux/arm64`) Buildx build with the GHA layer cache. It pushes to GHCR by digest on the default branch and same-repo PRs, and only builds on fork PRs.
- The Maven cache key rolls over monthly (`maven-<os>-<yyyy-mm>-<pom hash>`), so stale artifacts brought back by the `restore-keys` fallback can't accumulate indefinitely.
- Outputs `image`, `digest`, `image-ref` and `pushed`.
- Least-privilege `permissions` per job; every action pinned by commit SHA.
