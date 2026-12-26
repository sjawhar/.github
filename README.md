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

`body_path` is optional and defaults to `''`.
The current `v1` tag names a revision that neither declares nor forwards it,
so a caller that sets it there gets no release-body file. To use it, pin the
action to the full revision of this repository that contains the input:

```yaml
- uses: sjawhar/.github/.github/actions/sami-release@<full revision containing body_path>
  with:
    tag: ${{ steps.version.outputs.tag }}
    files: dist/*.*
    body_path: ${{ github.workspace }}/release-notes.md  # UTF-8 release body file
```

The action forwards it to `softprops/action-gh-release@v2`.

The details below were checked at
`3bb12739c298aeb8a4eeaf626c5b8d85266b0e65`.
`@v2` is a moving tag; recheck these details after its revision changes.

- A readable, non-empty file supplies its UTF-8 contents instead of `body` or the
  generated default body. An empty `body_path` keeps the existing behavior: use
  `body` when non-empty, otherwise generate the default body.
- Relative paths are resolved from the JavaScript publisher process's current
  working directory (normally `GITHUB_WORKSPACE`), not the action's checkout.
  `defaults.run.working-directory` applies only to `run` steps and does not set
  the publisher's working directory. Prefer an absolute path to select the exact file.
- If the file cannot be read, the publisher logs a warning and falls back to
  `body` or the generated default body. This is **not fail-closed**: publication
  can continue with fallback text.
- A readable zero-byte file creates an empty release body. When updating an
  existing release for the same tag, an empty file keeps the existing body and
  cannot clear it. Non-empty content replaces the existing body, subject to
  truncation below.
- On both creation and update, the publisher silently truncates bodies to the
  first 124,999 UTF-16 code units (`substring(0, 124999)`). Publication can still
  succeed with truncated text.

Callers requiring exact bytes must compare the UTF-8 bytes of the published body
returned by GitHub with the original file. Never truncate the original file to
make this check pass.
