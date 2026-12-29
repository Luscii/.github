# .github

Organisation-wide defaults for Luscii repositories.

## Release notes

[`.github/release-drafter.yml`](.github/release-drafter.yml) is the Release Drafter base (v7 and v8) that Luscii repositories extend. It groups each merged PR once, under the first category that matches its labels, and strips the conventional-commit prefix from each entry. Everything no other category takes lands under 🔧 Internal Changes, so the notes have no `What's Changed` heading.

| Category | Labels |
|---|---|
| 🚨 Breaking Changes (major) | `version: major` |
| ✨ New Features (minor) | `version: minor`, `feature` |
| 🐛 Bug Fixes | `bug`, `fix` |
| 📦 Examples | `examples` |
| ⬆️ Dependency Updates | `dependencies` |
| 🏗️ Infrastructure | `infrastructure` |
| 📚 Documentation | `documentation` |
| 🔧 Internal Changes | everything else |

Left out of the notes, and of version resolution: `skip-changelog` and `internal`, labels a person sets on purpose.

### Using it

In the repository, `.github/release-drafter.yml`:

```yaml
_extends: Luscii/.github:release-drafter.yml@1
```

A repository that deploys a pre-release and promotes it after the deploy adds:

```yaml
prerelease: true
latest: false
```

A Go module adds `tag-template: "v$RESOLVED_VERSION"`; see [Version tags](#version-tags).

The workflow must run `release-drafter/release-drafter` v7 or v8; v5 and v6 cannot read this file. The base sets no `change-template`, because v8 refuses v7's variable names and v7 prints v8's literally. A repository that sets its own needs the names of the version it runs.

### Changing it

1. Every merge to `main` updates a draft release (`Draft Release`, from the base itself).
2. Publishing the draft tags `X.Y.Z` and moves `X`, `X.Y` and `latest` to its commit (`Release` → `Promote Release`). Each moves only when no newer version holds it: `1.2.1`, published after `1.3.0`, moves `1.2` and leaves `1` and `latest` alone. A pre-release moves nothing until it becomes a full release.

A release runs the workflows of its own commit, so a fix branched from `1.0.1` or older needs `release.yml` and `promote-release.yml` from `main` first.

A repository that pins `@1` picks up every `1.*` release. A breaking change to the base (a `feat!:` PR, or the `version: major` label) becomes `2`, which each repository adopts by moving its `_extends`.

PRs are labelled by [`.github/labeler.yml`](.github/labeler.yml), the same rules any repository extending the base can copy.

## Version tags

Luscii and OMRON repositories tag releases `X.Y.Z`, without a `v`: `1.4.2`, not `v1.4.2`. The release *name* keeps the `v` (`v1.4.2`); only the tag is bare. Repositories that others pin also move `X`, `X.Y` and `latest` to the newest full release each covers, so a consumer pins `@1` (or `?ref=1` for a Terraform module).

**The one exception is a Go module.** Go only resolves module versions from `vX.Y.Z` tags (`go install …@v1.4.2`), so a Go module sets `tag-template: "v$RESOLVED_VERSION"`, and its moving tags are `vX` and `vX.Y`.

GitHub Actions are no exception: an action is pinned `@1`, like everything else.
