# macOS arm64 CLI

Tagged `v*` builds on a native macOS arm64 runner produce
`local-mcp-v<version>-macos-arm64.zip` and `SHA256SUMS`. The workflow
checks that the tag matches `Cargo.toml`, builds with `--locked`, checks the
archive, and creates a **draft** GitHub release. Review and publish the draft
manually. `workflow_dispatch` builds downloadable Actions artifacts without
creating a release. No token, database, configuration, or private file is
included in the ZIP. The archive contains the CLI, README, and license.

The ZIP entries have fixed timestamps and omit extra file attributes. Builds
use the repository's pinned lockfile and the runner's current stable Rust;
byte-for-byte binary reproducibility across toolchain revisions is not
promised. For a local build, use the same commit and Rust toolchain on an
arm64 Mac:

```sh
cargo build --release --locked --target aarch64-apple-darwin
```

Download both release assets into the same directory and verify before
extracting:

```sh
shasum -a 256 -c SHA256SUMS
unzip local-mcp-v<version>-macos-arm64.zip
install -m 755 local-mcp/local-mcp "$HOME/.local/bin/local-mcp"
```

Replace `<version>` with the release version. macOS may require approval for
a downloaded unsigned CLI. Run it from a terminal once before configuring
`launchd` so errors are visible.

## Run as a user LaunchAgent

Choose a root directory containing only files that this service may expose.
Keep the token and state database outside that root. Create the directories
and a random token in a private environment file:

```sh
mkdir -p "$HOME/.config/local-mcp" "$HOME/Library/Application Support/local-mcp"
chmod 700 "$HOME/.config/local-mcp"
( umask 077; printf 'LOCAL_MCP_TOKEN=%s\n' "$(openssl rand -hex 32)" > "$HOME/.config/local-mcp/launch.env" )
```

A LaunchAgent plist does not expand shell variables or read environment files.
Make a small user-owned wrapper script outside the exposed root that reads
`launch.env`, sets `LOCAL_MCP_ROOT` to the chosen absolute directory,
`LOCAL_MCP_STATE_DB` to
`$HOME/Library/Application Support/local-mcp/state.db`, and
`LOCAL_MCP_BIND=127.0.0.1:8080`, then `exec`s the installed binary.
Restrict the wrapper and environment file to your user. Use absolute paths in
the plist's `ProgramArguments`; set `RunAtLoad` and `KeepAlive` to true,
and `StandardOutPath`/`StandardErrorPath` to private log files outside the
exposed root. Load with:

```sh
launchctl bootstrap "gui/$(id -u)" "$HOME/Library/LaunchAgents/local-mcp.plist"
launchctl print "gui/$(id -u)/local-mcp"
curl --fail http://127.0.0.1:8080/healthz
```

Do not put the bearer token in the plist or command arguments. For a server
reachable beyond loopback, configure a deliberate network boundary, TLS, and
`LOCAL_MCP_ALLOWED_HOSTS` for the actual hostname. See the main README for
central server and tunnel modes.
