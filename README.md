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

The action creates the tag at the job's commit (`github.sha`) itself, then the
release for that tag, so the job needs `permissions: contents: write`. This lets
the job's own `GITHUB_TOKEN` release a commit that changes workflow files.

```yaml
- uses: sjawhar/.github/.github/actions/sami-release@v1
  with:
    tag: ${{ steps.version.outputs.tag }}
    files: dist/*.*
```
