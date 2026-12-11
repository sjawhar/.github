# sjawhar/.github

Shared GitHub Actions for sjawhar repos.

## Composite Actions

### `sami-version`

Computes a deterministic version tag from project metadata.

```yaml
- uses: sjawhar/.github/.github/actions/sami-version@v1
  id: version
  with:
    source: cargo          # cargo, bun, or node
    manifest_path: cli/Cargo.toml  # optional, defaults to root
```

Outputs: `version`, `tag`, `timestamp`

### `sami-release`

Creates a GitHub Release and uploads assets.

The action pushes the tag at the job's commit (`github.sha`) with git and the
job's own token, then creates the release for that tag, so the job needs
`permissions: contents: write`. This lets the job's own `GITHUB_TOKEN` release a
commit that changes workflow files.

If the tag exists at another commit, the action fails without moving the tag or creating a release.

```yaml
- uses: sjawhar/.github/.github/actions/sami-release@v1
  with:
    tag: ${{ steps.version.outputs.tag }}
    files: dist/*.*
```
