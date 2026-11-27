# Development and releases

## Run the checks

From a source checkout with the Linux build dependencies installed, use `make check-dev` while editing. It checks formatting, Python lint, shell syntax, and Rust compilation. Before submitting a change, run `make check` for the Rust tests, Clippy, static security checks, and duplicate detection. [Build from source](Installation#build-from-source-on-linux)

To exercise the desktop itself, build it and choose a scenario. These commands run on a private X11 display and Rex server.

```sh
make build
python3 tests/desktop/workspace.py target/release/rexorz --pane-drag
python3 tests/desktop/workspace.py target/release/rexorz --layout-animation
python3 tests/desktop/workspace.py target/release/rexorz --benchmark-local
```

The benchmark measures how long a tab switch or typed character takes to appear. The harness needs Rex, Xvfb, xauth, D-Bus, Python Xlib, Pillow with XCB support, and a Vulkan driver. Some scenarios also use Tesseract. A skip with exit code 77 identifies a missing prerequisite. Use `python3 tests/desktop/audit.py --help` for the broader suite.

## Run mutation tests

Mutation tests change small pieces of code and check whether the tests catch each change. Install `cargo-mutants` and put `rex` on your PATH. Run `make mutation` for all five areas, or pick one of `mutation-workspace`, `mutation-terminal`, `mutation-remote`, `mutation-workflows`, and `mutation-desktop`. For example,

```sh
make mutation-workspace MUTATION_FLAGS=--list
make mutation-workspace MUTATION_FLAGS='--shard 1/4'
```

The first command lists candidates. The second runs the first of four shards. Reports go to `target/mutation/<area>/mutants.out`. Set a separate `MUTATION_OUTPUT` directory for each concurrent run. The remote tests use OpenSSH and a local `sshd`. Desktop tests use the X11 harness dependencies.

## Package a release

On Linux x86-64, `make share` builds the client, checks the architecture and required glibc symbols, and writes `target/share/rexorz-linux-x86_64.tar.xz`.

A clean checkout at a tag embeds that tag as the build version. Other Git builds report `dev-<commit>`, with `-dirty` for tracked edits. A source tree without Git metadata reports the Cargo version followed by `-source`. Check either binary with `--version`.

For a release tag such as `v1.2.3`, GitHub Actions builds Linux x86-64 and cross-compiles Windows x86-64 and macOS arm64 on Ubuntu. The Mac packaging step checks the architecture, deployment target, and ad-hoc signature. The publish job checks the archives against their SHA-256 files and uploads both to the GitHub release. Tags with a hyphen are published as prereleases. [Release workflow](https://github.com/Gubarz/rexorz/blob/main/.github/workflows/release.yml)

## Publish a signed Linux update feed

A publisher can distribute Linux desktop updates through a signed feed. Users opt in by placing `updates.json` under `$XDG_CONFIG_HOME/rexorz` or `~/.config/rexorz`. Give them the feed root and public key through a trusted channel. The configuration takes four fields.

| Field | Value |
| --- | --- |
| `executable` | The canonical absolute path of the installed Rexorz binary |
| `public_key` | The base64-encoded Ed25519 public key |
| `initial_sequence` | The starting release sequence for this installation |
| `feeds` | A map from channel name (`preview` or `snapshot`) to an HTTPS URL or absolute directory |

The current user must own the config file, executable, and installation directory. Only the owner may have write permission on those paths.

For each update, publish the executable, then its `release.json` envelope. Sign the exact UTF-8 manifest bytes with Ed25519. The envelope contains the base64-encoded manifest and signature. The manifest names the product, operating system, architecture, channel, version, increasing sequence, artifact, size, and SHA-256 digest.

Open **Settings → General → Rexorz Updates** to check the feed, or choose **Report Update Status** from the command palette. Rexorz verifies the update and records the new version once the replacement desktop reports it is ready. If startup fails, the updater restores the previous executable.
