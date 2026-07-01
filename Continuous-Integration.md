# Continuous Integration

SnipVault ships with three CI pipeline definitions. All build the same installers; pick whichever matches where you host.

| File | System | Builds |
| --- | --- | --- |
| `.github/workflows/release.yml` | **GitHub Actions** (hosted) | Windows + macOS (Intel & Apple Silicon) |
| `.gitlab-ci.yml` | **GitLab CI** (self-hosted) | Windows + macOS (universal) + Linux, plus a GitLab Release |
| `Jenkinsfile` | **Jenkins** (self-hosted) | Windows + macOS (universal) + Linux in parallel |

> **The macOS constraint applies everywhere:** Tauri cannot cross-compile, so a macOS `.dmg` must be built on real macOS hardware, a Windows installer on Windows, and Linux bundles on Linux. CI just orchestrates one machine per platform.

## GitHub Actions

`.github/workflows/release.yml` runs on **version tags** (`v*`) and manual dispatch. A matrix builds:

- `windows-latest` → `.msi` + `.exe`
- `macos-latest` with `--target aarch64-apple-darwin` → Apple Silicon `.dmg`
- `macos-latest` with `--target x86_64-apple-darwin` → Intel `.dmg`

It uses `pnpm/action-setup`, **Node 22** (pnpm 11 needs ≥ 22.13), `dtolnay/rust-toolchain`, a Rust cache, then `tauri-apps/tauri-action` to build and attach installers to a GitHub Release (draft by default; uploads to an existing release if the tag already has one).

**Release:**
```bash
git tag v1.2.0 && git push --follow-tags
# or trigger manually:
gh workflow run release.yml --ref main
```

## Self-hosted: GitLab & Jenkins

Both target three machines, each registered as a runner/agent with a tag/label:

| Tag / label | Machine role | Output |
| --- | --- | --- |
| `windows` | Windows host | `.msi` + `.exe` |
| `macos` | macOS host | universal `.dmg` (Intel + Apple Silicon) |
| `linux` | Linux host | `.deb` / `.AppImage` / `.rpm` |

Every runner needs **Node ≥ 22** and **Rust** installed, plus its OS's Tauri prerequisites (see [[Development Setup]]). The macOS runner builds a universal binary via `rustup target add aarch64-apple-darwin x86_64-apple-darwin` + `--target universal-apple-darwin`.

### GitLab specifics

- Build jobs run on tags and manual ("web") pipelines; broaden the `.base` `rules` to build on every push.
- On a tag, each build job uploads its installer to the project's **generic package registry** and records an asset-link line.
- A final `release` job (on the `linux` runner) downloads `release-cli` and creates a **GitLab Release** linking every installer.
- If your Linux runner has no outbound internet, pre-install `release-cli` and replace the download step with its path.
- Validate edits with **CI/CD → Editor → Lint** in your GitLab project.

### Jenkins specifics

- A declarative pipeline with a `parallel` block — Windows (`bat`), macOS + Linux (`sh`).
- Installers are archived per node via `archiveArtifacts`.
- Extend the `post { success { … } }` blocks to publish to a release target if desired.

## Code signing

Published binaries are **unsigned**, so end users see first-launch warnings (see [[Installation]]). To sign:

- **macOS** — an Apple Developer ID certificate + notarization. Tauri supports signing env vars in the build step.
- **Windows** — an OV/EV code-signing certificate.

Store certificates as CI secrets and wire them into the respective build step. This is optional and only affects the OS trust prompts, not functionality.
