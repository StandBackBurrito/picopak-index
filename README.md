# picopak-index

Repository index for storing and versioning PicoPak packages.

## Structure

- `index.json` - aggregate package index consumed by PicoPak clients.
- `packages/<name>/package.json` - package-level metadata and versions map.
- `packages/<name>/versions/<version>.json` - version-level metadata.
- `packages/<name>/artifacts/<name>-<version>.picopak` - package artifact.
- `packages/<name>/artifacts/<name>-<version>.sha256` - artifact checksum.

## Publishing flow

1. Add/update package metadata under `packages/<name>/`.
2. Add the `.picopak` artifact and matching `.sha256` file.
3. Update `index.json` with latest package pointers.
4. Commit and push to publish index changes.

## Notes

- Artifacts are immutable by version.
- `latest_stable` and `latest_prerelease` in metadata must point to existing versions.
