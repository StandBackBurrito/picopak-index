# Copilot Instructions for picopak-index

## Purpose

This repository is the package index + artifact source for PicoPak package resolution.
Keep metadata deterministic, machine-readable, and append-only by version.

## Repository layout

- `index.json` - aggregate index used by clients for package lookup.
- `packages/<name>/package.json` - package-level metadata and version pointers.
- `packages/<name>/versions/<version>.json` - version metadata used for install resolution.
- `packages/<name>/artifacts/<name>-<version>.picopak` - package artifact.
- `packages/<name>/artifacts/<name>-<version>.sha256` - hex SHA256 checksum for the artifact.

## Required consistency rules

- `index.json` package key must match `packages/<name>/package.json` `name`.
- `latest_stable` and `latest_prerelease` must reference entries in `versions`.
- Package-level `versions[<version>].artifact` and `sha256` must match the version metadata file.
- Artifact filename must be `<name>-<version>.picopak`.
- Never mutate an existing version artifact or checksum; publish a new version instead.

## Update workflow

1. Add new artifact and `.sha256` file under `packages/<name>/artifacts/`.
2. Add new `packages/<name>/versions/<version>.json`.
3. Update `packages/<name>/package.json` version map and latest pointers.
4. Update `index.json` aggregate pointers.
5. Validate JSON and checksum references before committing.

## Validation commands

- Validate JSON syntax (PowerShell):
  - `Get-Content index.json | ConvertFrom-Json > $null`
  - `Get-Content packages\\<name>\\package.json | ConvertFrom-Json > $null`
  - `Get-Content packages\\<name>\\versions\\<version>.json | ConvertFrom-Json > $null`
- Compute checksum:
  - `Get-FileHash -Algorithm SHA256 packages\\<name>\\artifacts\\<name>-<version>.picopak`

## Conventions

- Use lowercase package IDs for folder names and `name` fields.
- Keep all metadata as JSON (no YAML manifests in this repo).
- Keep docs concise; do not duplicate large package docs from source repos.
