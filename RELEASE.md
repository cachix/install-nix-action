# Release

As of v31, releases of this action follow Semantic Versioning.

### Publishing a new release

#### Publish the release

Draft [a new release on GitHub](https://github.com/cachix/install-nix-action/releases):

- In `Choose a tag`, create a new tag, like `v32.0.0`, following semver.
- Click `Generate release notes`.
- `Set as the latest release` should be selected automatically.
- Publish release

#### Update the major tag

The major tag, like `v32`, allows downstream users to opt-in to automatic non-breaking updates.
It should always point to the latest release of that major version.

This process follows GitHub's own guidelines:
https://github.com/actions/toolkit/blob/main/docs/action-versioning.md

##### After a major release

Create a new major tag and push it. Do not create a GitHub release for it.
For example, after publishing `v33.0.0`:

With git:

```
git fetch --tags --force
git tag v33 v33.0.0
git push origin v33
```

With jj:

```
jj git fetch
jj tag set v33 -r v33.0.0
jj git push --tag v33
```

##### After a minor or patch release

Move the existing major tag and push it. Do not create a GitHub release for it.
For example, after publishing `v32.1.1`:

With git:

```
git fetch --tags --force
git tag -f v32 v32.1.1
git push origin v32 --force
```

With jj:

```
jj git fetch
jj tag set --allow-move v32 -r v32.1.1
jj git push --tag v32
```
