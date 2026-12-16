# OpenCode in Rust — fork status

Fork of the official [`anomalyco/opencode`](https://github.com/anomalyco/opencode)
(MIT). This is **not** built by the OpenCode team and is not affiliated with them.

## What is already Rust upstream

The official monorepo is TypeScript/Bun overall, but its CLI/TUI and AI SDK already
have Rust ports in progress:

| Path | What it is | Ships? |
|---|---|---|
| `packages/cli-rs` | `opencode-native` — Rust TUI/CLI client on OpenTUI (`opentui` crates). A **client of the TypeScript `opencode` server** over HTTP; shares sessions/`cli.json` with the TS client. Runs TS TUI plugins on a Bun sidecar and script plugins in-process. | Upstream: "does not ship yet" |
| `packages/ai-rs` | `opencode-ai` — Rust port of `@opencode/ai`, 38 providers, streaming/tool loops. | Library crate |
| `packages/desktop` | "Rune" desktop app (separate Rust workspace). | Not built by this fork's workflow |

Everything else (server, core, protocol, SDK, plugins, web UI) is still TypeScript.
A literal "translate everything to Rust" port is months of upstream-scale work;
this fork instead **builds and releases the Rust parts that exist**, and tracks
upstream `dev`.

## Building via GitHub Actions

Workflow: [`.github/workflows/rust-release.yml`](.github/workflows/rust-release.yml)

- `check-ai-rs` — `cargo fmt/clippy/test` for `packages/ai-rs` on Linux.
- `build-cli-rs` — native builds of `opencode-native` (`--profile dist`) on
  Linux x64/arm64, macOS arm64/x64, Windows x64. Each tarball bundles the
  published TypeScript `opencode` server binary (from npm `@opencode/cli-<target>`)
  beside the native binary, plus `LICENSE`, because the Rust client drives that
  server process. Smoke-tests both `--version`s before packaging.
- `publish` (only on `rust-v*` tags or manual dispatch with `publish=true`) —
  creates a GitHub **prerelease** with the tarballs + SHA256SUMS.

Differences from upstream `release-cli-rs.yml`: no Apple notarization, no Windows
Azure signing, no Zig/glibc-2.17 relink. Artifacts are **unsigned**.

```bash
# build only (artifacts on the run page)
gh workflow run rust-release.yml --ref dev --repo BorgorNinja/opencode-rust
gh run watch --repo BorgorNinja/opencode-rust

# build + publish prerelease rust-v0.1.0-fork.1
gh workflow run rust-release.yml --ref dev --repo BorgorNinja/opencode-rust \
  -f version=0.1.0-fork.1 -f publish=true
```

## Build locally (same commands CI uses)

Rust is pinned by `packages/cli-rs/rust-toolchain.toml` (read by rustup).
Always go through the package script — it fetches OpenTUI's native library first:

```bash
cd packages/cli-rs
rustup toolchain install
bun run cargo build --locked --profile dist --bin opencode-native
./target/dist/opencode-native --version   # needs an `opencode` server beside it / on PATH
```

## Updating from upstream

```bash
git remote add upstream https://github.com/anomalyco/opencode.git   # already set in the maintainer clone
git fetch upstream
git merge upstream/dev   # resolve; keep .github/workflows/rust-release.yml + this file
```
