# Versioning and deprecation policy

The golden-path workflows are a product with an API. The API is each workflow's inputs, outputs, required consumer permissions, the consumer contract (files and plugins it expects) and the observable behaviour (what gets pushed, when, and with what identity).

## Tags

| Tag | Moves? | Use |
|---|---|---|
| `vMAJOR.MINOR.PATCH`, e.g. `v1.0.0` | Never | The release record. Pin one only to reproduce or bisect. |
| `vMAJOR`, e.g. `v1` | Yes, to the latest `v1.x.y` | **What consumers reference.** |

Consumers reference the moving major, today `@v2`. This is a deliberate exception to pin-by-SHA:

- It is first-party code, released by the platform team through a reviewed PR, not a third-party action.
- Fixes and security updates reach every consumer without a fleet of bump PRs. That bump-PR lag was the main pain of a shared library at scale.
- The Sigstore signing identity is the stable `.../java-service.yml@refs/tags/v2`, which admission policy can pin (the lab's Kyverno policy accepts any `refs/tags/vN`, so a new major doesn't need a policy change on day one).

What makes the moving tag safe: a tag ruleset restricts creating, moving and deleting `v*` tags to the platform maintainers; `v1` only ever moves to a commit that already carries an immutable `v1.x.y` tag; and `main` passes `self-test` before it is tagged.

## What counts as breaking (needs a new major)

- Removing or renaming an input or output, or changing an input's type or default in a way that changes behaviour.
- Requiring a new consumer permission or a new file or plugin in the consumer repo.
- Changing what gets pushed or when (registry, tag scheme, push policy), or changing the signing identity. Pushing the same artifact earlier, or reusing it instead of rebuilding, is not breaking when registry, tag, digest semantics and outputs stay the same (v2.1.0: build once in the merge queue).

Adding an optional input or a new output, tightening something internal, or bumping a pinned action or tool is a minor or patch release.

## Release procedure

1. Merge to `main` with `self-test` green and an entry in [CHANGELOG.md](CHANGELOG.md).
2. Tag the immutable release: `git tag -a v1.2.0 -m "v1.2.0"` and push it. Tags are annotated, not signed (signing is deferred; revisit with M3).
3. Move the major: `git tag -fa v1 -m "v1 -> v1.2.0" v1.2.0^{}` then `git push -f origin v1`. Tag rulesets let only org admins create or move `v*` tags; `v*.*.*` tags can never be moved or deleted.
4. Rollback means moving `v1` back to the previous `v1.x.y`. No consumer change is needed.

## Deprecation

When `v(N+1)` ships, `vN` enters deprecation:

- `vN` keeps receiving security fixes for **at least 90 days**.
- Its workflows emit a `::warning::` annotation and a job-summary banner naming the replacement and the removal date. That is the in-product nudge, the equivalent of a Jenkins shared-library `@Deprecated` log line.
- The platform tracks which repos still call `vN` (a code search for `java-service.yml@vN`) and reaches out before the date.
- After the date, the `vN` tag stays in place for reproducibility but receives no fixes. Nothing deletes tags that consumers still reference.
