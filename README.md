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

```yaml
- uses: sjawhar/.github/.github/actions/sami-release@v1
  with:
    tag: ${{ steps.version.outputs.tag }}
    files: dist/*.*
    body_path: release-notes.md  # optional, UTF-8 release body file
```

`body_path` is optional and defaults to `''`. It follows the behavior of
`softprops/action-gh-release@v2`:

- When `body_path` is non-empty and readable, the file's UTF-8 contents override
  `body` and the generated default body. An empty `body_path` keeps the existing
  behavior: use `body` when non-empty, otherwise generate the default body.
- Relative paths are resolved from the runner's working directory, not the
  action's directory. Callers may also pass an absolute path.
- If the file cannot be read, the publisher logs a warning and falls back to
  `body` or the generated default body. This is **not fail-closed**: publication
  can continue with fallback text. Callers that need exact published bytes must
  compare the published release body with their file.
- GitHub's release body size limits still apply. Publishing for a tag that
  already has a release updates that release and overwrites its body by default.
