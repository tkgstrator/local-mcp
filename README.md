# local-mcp

A filesystem MCP server that speaks **Streamable HTTP**, so it can be added to
ChatGPT as a custom connector or used by any MCP client. To try it safely on this
machine, start with [Quick setup](#quick-setup). For the native macOS arm64 CLI
ZIP and LaunchAgent, see [macOS CLI](docs/macos-cli.md).

**Contents:** [Quick setup](#quick-setup) · [Multiple filesystem hosts](#multiple-filesystem-hosts) · [Tools](#tools) · [Security model](#security-model) · [Configuration](#configuration) · [OAuth](#oauth) · [Running](#running) (Cloudflare Tunnel, Secure MCP Tunnel, other machines, image, Dev Container, data, several repositories) · [Connecting ChatGPT](#connecting-chatgpt) · [Development](#development) · [License](#license)

## Quick setup

Run from the repository root. Each block is self-contained: it builds (which
downloads dependencies), then serves on `127.0.0.1` only with shell tools off, in
its own `mktemp -d` directory with a fresh token. It ignores any exported
`LOCAL_MCP_*`, checks `/healthz` and an authenticated `initialize`, and on exit
stops only the process or container it started and deletes only its own directory.

| Mode | How | More |
| --- | --- | --- |
| Standalone binary (try/develop) | block 1 below | [Configuration](#configuration), [Development](#development) |
| Docker child agent | block 2 below | [Multiple filesystem hosts](#multiple-filesystem-hosts) |
| Central router + children | `compose.server.yaml` and `compose.client.yaml` | [Multiple filesystem hosts](#multiple-filesystem-hosts) |
| Publish to ChatGPT | `compose.yaml` (mounts the checkout, Docker socket, `~/.ssh`; needs your hostname and `TUNNEL_TOKEN`) | [Running](#running), [Connecting ChatGPT](#connecting-chatgpt) |
| Prebuilt macOS CLI | release ZIP + LaunchAgent | [macOS CLI](docs/macos-cli.md) |

**1. Standalone binary** (needs `cargo`, a C compiler for bundled SQLite, `curl`, `openssl`). Set `KEEP=1` to keep serving in the foreground after the checks; Ctrl-C stops it and cleans up. Set `PORT=…` if 28080 is taken.

```sh
(
set -eu
for v in $(env | sed -n 's/^\(LOCAL_MCP_[A-Za-z0-9_]*\)=.*/\1/p'); do unset "$v"; done
cargo build --locked
d=$(mktemp -d); pid=
trap 'rc=$?; set +e; [ "$rc" = 0 ] || tail -n 20 "$d/log" 2>/dev/null; [ -z "$pid" ] || kill "$pid" 2>/dev/null; rm -rf "$d"; exit "$rc"' EXIT
trap 'exit 130' INT TERM
mkdir "$d/root" "$d/state"; echo hello > "$d/root/hello.txt"
LOCAL_MCP_TOKEN=$(openssl rand -hex 32); export LOCAL_MCP_TOKEN
( umask 077; printf 'Authorization: Bearer %s\n' "$LOCAL_MCP_TOKEN" > "$d/auth" )
port=${PORT:-28080}; url=http://127.0.0.1:$port
LOCAL_MCP_ROOT=$d/root LOCAL_MCP_STATE_DB=$d/state/oauth.db LOCAL_MCP_BIND=127.0.0.1:$port \
  LOCAL_MCP_ALLOWED_HOSTS=localhost,127.0.0.1 LOCAL_MCP_ALLOW_EXEC=false \
  ./target/debug/local-mcp >"$d/log" 2>&1 &
pid=$!
for i in $(seq 30); do sleep 1; kill -0 "$pid"; curl -fsS -m 2 "$url/healthz" >/dev/null 2>&1 && break; done
kill -0 "$pid"; curl -fsS -m 2 "$url/healthz"; echo   # our process must still be alive, not a stranger on the port
code=$(curl -sS -o /dev/null -w '%{http_code}' -X POST "$url/local")
[ "$code" = 401 ] || { echo "expected HTTP 401 without a token, got $code" >&2; exit 1; }
out=$(curl -fsS -m 10 "$url/local" -H @"$d/auth" -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"curl","version":"0"}}}')
printf '%s\n' "$out" | grep -m1 -o '"protocolVersion":"[^"]*"'
[ -z "${KEEP:-}" ] || { echo "serving $url/local (header file: $d/auth); Ctrl-C to stop"; wait "$pid"; }
)
```

**2. Docker child agent** (needs Docker; the image is the full toolchain image, so the first build is slow). It builds under a dev-only tag (existing `:latest` images and Compose projects are untouched), publishes on loopback only, and mounts only the scratch root read-only, with no socket or credentials. Remove the tag afterwards with `docker rmi local-mcp-client:dev`.

```sh
(
set -eu
for v in $(env | sed -n 's/^\(LOCAL_MCP_[A-Za-z0-9_]*\)=.*/\1/p'); do unset "$v"; done
docker build -f Dockerfile.client -t local-mcp-client:dev .
d=$(mktemp -d); cid=
trap 'rc=$?; set +e; [ "$rc" = 0 ] || { [ -z "$cid" ] || docker logs --tail 20 "$cid" 2>&1; }; [ -z "$cid" ] || docker rm -f "$cid" >/dev/null 2>&1; rm -rf "$d"; exit "$rc"' EXIT
trap 'exit 130' INT TERM
mkdir "$d/root"; chmod 755 "$d" "$d/root"; echo hello > "$d/root/hello.txt"
LOCAL_MCP_TOKEN=$(openssl rand -hex 32); export LOCAL_MCP_TOKEN
( umask 077; printf 'Authorization: Bearer %s\n' "$LOCAL_MCP_TOKEN" > "$d/auth" )
port=${PORT:-18890}; url=http://127.0.0.1:$port
cid=$(docker run --rm -d -p "127.0.0.1:$port:8080" -e LOCAL_MCP_TOKEN \
  -e LOCAL_MCP_MODE=client -e LOCAL_MCP_HOSTNAME=local-dev \
  -e LOCAL_MCP_ALLOWED_HOSTS=localhost,127.0.0.1 -e LOCAL_MCP_ALLOW_EXEC=false \
  -v "$d/root:/home/vscode/app:ro" local-mcp-client:dev)
for i in $(seq 30); do sleep 1; [ "$(docker inspect -f '{{.State.Running}}' "$cid")" = true ]; curl -fsS -m 2 "$url/healthz" >/dev/null 2>&1 && break; done
[ "$(docker inspect -f '{{.State.Running}}' "$cid")" = true ]; curl -fsS -m 2 "$url/healthz"; echo
code=$(curl -sS -o /dev/null -w '%{http_code}' -X POST "$url/local")
[ "$code" = 401 ] || { echo "expected HTTP 401 without a token, got $code" >&2; exit 1; }
out=$(curl -fsS -m 10 "$url/local" -H @"$d/auth" -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"curl","version":"0"}}}')
printf '%s\n' "$out" | grep -m1 -o '"protocolVersion":"[^"]*"'
[ -z "${KEEP:-}" ] || { echo "serving $url/local (header file: $d/auth); Ctrl-C to stop"; docker wait "$cid" >/dev/null & wait $!; }
)
```

Expect `ok`, then `"protocolVersion":"…"`. If a check fails, the block
exits non-zero and cleans up (block 1 prints the last log lines). Common causes:
`Address already in use` (set `PORT`); `403` (`Host` not in
`LOCAL_MCP_ALLOWED_HOSTS`); `401` with a token (stale header or restarted
server); `LOCAL_MCP_ROOT is unusable` (root must exist); `STATE_DB … inside
LOCAL_MCP_ROOT` (keep it outside); a Linux uid other than 1000 cannot write a
mounted workspace (see [Match the uid](#match-the-uid-do-not-chown-the-checkout)).

### Background

For a published deployment, drop `compose.yaml` into a repository and
`docker compose up` puts that repository behind an HTTPS hostname, with nothing
listening on the host (see [Running](#running) first).

**Cloudflare Tunnel is the supported way to publish it.** `cloudflared` is in
the compose file, the hostname settings assume it, and so does the identity
advice below. Anything that can forward HTTPS to a container will work instead —
that part is yours to work out.

Built on [`rmcp`](https://github.com/modelcontextprotocol/rust-sdk), the official
Rust MCP SDK, which negotiates every protocol revision from `2024-11-05` through
`2026-07-28` — whichever one the client offers.

> Not a fork of [`nakasyou/local-mcp`](https://github.com/nakasyou/local-mcp).
> That one speaks stdio and asks a human to approve each unsandboxed command
> through a terminal UI. This one speaks HTTP and has no approval UI, because a
> sidecar has nobody sitting in front of it. The trade-off that replaces it is
> described below.


## Multiple filesystem hosts

Use one central **server** and one **client (child agent)** on each host whose files you need. Register only the central `/local` endpoint with your MCP caller. The tool names stay fixed when you add hosts.

| Runtime | Dockerfile | Image | Responsibility |
| --- | --- | --- | --- |
| Central router | `Dockerfile.server` | `ghcr.io/tkgstrator/local-mcp-server` | Discover children and forward explicitly targeted operations |
| Child agent | `Dockerfile.client` | `ghcr.io/tkgstrator/local-mcp-client` | Read/write its mounted workspace and run its commands |
| Existing standalone | `Dockerfile` | `ghcr.io/tkgstrator/local-mcp` | Existing direct filesystem endpoint |

The role images are built and published by CI after these changes are merged/pushed. Until then, build from this checkout with the commands below. The central image has a minimal non-root Debian runtime; the child retains the existing development toolchains. Neither role requires a ChatGPT plugin registration of its own when another local service is the MCP caller.

1. On each target host, configure the child environment. Bind to that host's Tailscale IP when the central server runs elsewhere; loopback is suitable only for a caller on the same host.

   ```dotenv
   LOCAL_MCP_HOSTNAME=gpu-server
   LOCAL_MCP_CLIENT_BIND_IP=YOUR_TAILSCALE_IP
   LOCAL_MCP_CLIENT_ALLOWED_HOSTS=gpu-server,YOUR_TAILSCALE_IP
   LOCAL_MCP_CLIENT_PORT=8890
   LOCAL_MCP_WORKSPACE=/path/to/workspace
   LOCAL_MCP_CLIENT_TOKEN=YOUR_UNIQUE_CHILD_TOKEN
   ```

   ```sh
   docker compose -f compose.client.yaml up -d --build
   ```

2. On the central host, make a private config directory **outside every exposed workspace**. Copy `connections.example.json` to `connections.json` there, and put each child's token in the referenced file. Relative `token_file` paths resolve against the registry directory. Files must be readable by container UID 1000; do not make them world-readable.

   ```json
   {
     "connections": [
       {
         "hostname": "gpu-server",
         "aliases": ["100.64.0.2"],
         "url": "http://100.64.0.2:8890/local",
         "token_file": "/etc/local-mcp/gpu.token"
       }
     ]
   }
   ```

   ```dotenv
   LOCAL_MCP_CONFIG_DIR=/path/outside/workspaces/localmcp-config
   LOCAL_MCP_SERVER_TOKEN=YOUR_UNIQUE_CENTRAL_TOKEN
   LOCAL_MCP_SERVER_PORT=8891
   ```

   ```sh
   docker compose -f compose.server.yaml up -d --build
   ```

   Set `LOCAL_MCP_SERVER_BIND_IP` and `LOCAL_MCP_SERVER_ALLOWED_HOSTS` when exposing this endpoint over the tailnet. Set `LOCAL_MCP_SERVER_PUBLIC_URL` only when enabling the existing OAuth flow behind an HTTPS frontend. Tailscale/private child connections can use HTTP; the host routes the container's traffic to the tailnet. MagicDNS names require a working tailnet DNS configuration in Docker; an explicit Tailscale IP avoids that dependency. Restrict child access to the central host using your tailnet ACLs.

3. Discover connections, then explicitly select the host containing the files:

   ```text
   connections()
   read_file(connection="gpu-server", path="project/README.md")
   edit_file(connection="100.64.0.2", path="project/config.toml", old_text="...", new_text="...")
   start_command(connection="gpu-server", command="cargo test")
   poll_job(connection="gpu-server", job_id="...")
   ```

   Discovery returns hostname, aliases, root, availability and shell capability. Unreachable hosts remain listed as `unavailable`. Paths are relative to the selected child's root. The central endpoint requires `connection` on **every** file/command/job call, even with one child; omitted or unknown hosts fail. Use the same connection for a job's polling/stopping. The router does not retry submitted tools or switch hosts after a transport failure; an unconfirmed response means a write/command may already have executed.

Settings added in 0.6.0:

| Variable | Default | Meaning |
| --- | --- | --- |
| `LOCAL_MCP_MODE` | `standalone` | `server` routes calls; `client` serves a local workspace |
| `LOCAL_MCP_HOSTNAME` | `local` | Required in client mode; explicit workspace host identity |
| `LOCAL_MCP_ALIASES` | empty | Comma-separated aliases accepted by this child |
| `LOCAL_MCP_CONNECTIONS_FILE` | unset | Required in server mode; administrator-owned connection registry |

Registry URLs must end in `/local` and cannot contain credentials, queries or fragments. Redirects and SDK expired-session request replay are disabled. The registered hostname must match the child's configured LOCAL_MCP_HOSTNAME; mismatches fail before any file operation. Duplicate hostname/IP aliases and credential files inside the root (including symlinks) are rejected. The registry is loaded at startup; restart the central server to add hosts. Central `LOCAL_MCP_ALLOW_EXEC=false` removes shell routes even when a child supports them.

When LocalGPT exposes these tools it can prefix them as `localmcp_connections`, `localmcp_read_file`, etc. Its gateway must allow the new `connections` tool and preserve the `connection` argument. Passing a hostname from Codex into a LocalGPT session, and letting the browser ChatGPT worker request these tools, are separate LocalGPT integration changes; this server does not implement them.

Verification from a checkout:

```sh
cargo fmt --all -- --check
cargo clippy --all-targets --all-features --locked -- -D warnings
cargo test --all-features --workspace --locked
cargo build --locked
python3 tests/multi_host.py
```

The integration test starts two real child servers with separate temporary roots and a central router. It checks read/write/edit routing, IP aliases, job ownership, concurrent calls, a disconnected child, exec policy and standalone compatibility.

After building the role images as localmcp-server:0.6.0 and localmcp-client:0.6.0, run `python3 tests/docker_roles.py` to verify non-root runtime and central-to-child routing on an isolated Docker network. The test removes its containers, network and config volume on exit.

## Tools

| Tool | What it does |
| --- | --- |
| `connections` | Discover filesystem hosts, roots and availability. |
| `read_file` | Read a text file, returned with line numbers. Supports `offset` / `limit`. |
| `write_file` | Create a file or replace its contents. Creates parent directories. |
| `edit_file` | Replace one exact occurrence. Fails if absent or ambiguous. |
| `list_dir` | List entries with sizes, to a given depth. |
| `search` | Regex search over file contents, honouring `.gitignore`. |
| `execute` | Run a shell command. Returns a `job_id` if it outlives the timeout. |
| `start_command` | Start a command in the background immediately. |
| `poll_job` | Status and output so far. |
| `stop_job` | Kill a job and everything it spawned. |

The last four disappear entirely when `LOCAL_MCP_ALLOW_EXEC=false`.

## Security model

Read this part. The design only makes sense if you know what it does and does
not protect.

**File tools cannot leave the root.** Every path goes through `src/root.rs`,
which resolves `..` textually and then canonicalises the deepest existing
ancestor before checking containment. That blocks `..`, absolute paths,
symlinks pointing outside, and dangling symlinks that would otherwise be treated
as new files to create. This is covered by tests; run them.

**Shell commands can.** `execute` runs `sh -c` with the service user's full
permissions. It starts in the root, but nothing stops it from reading
`/etc/hostname` or reaching the network. This is not a bug that can be fixed
without a real sandbox — it is the cost of having a shell at all.

So the container is the security boundary, not the root path. Give the container
only what you are willing to lose, and:

- **Never expose this without authentication.** It refuses to start without
  `LOCAL_MCP_TOKEN`, and the bundled `compose.yaml` publishes no ports at all,
  so the tunnel is the only way in.
- **Put Cloudflare Access in front of it.** A bearer token is one shared secret;
  Access is what actually decides who gets to reach the container.
- **Set `LOCAL_MCP_ALLOW_EXEC=false`** if you only need reads and writes. It
  removes the shell tools from the tool list entirely.
- **Set `LOCAL_MCP_ALLOWED_HOSTS`** to the hostname you publish under. Requests
  arriving under any other name are then refused before they reach a tool.

## Configuration

| Variable | Default | Meaning |
| --- | --- | --- |
| `LOCAL_MCP_ROOT` | `/workspace` | Directory the file tools are confined to. The published image overrides this to `/home/vscode/app`, where `compose.yaml` mounts the checkout. |
| `LOCAL_MCP_TOKEN` | *(required)* | Bearer token. At least 16 characters. The server refuses to start without it. |
| `LOCAL_MCP_BIND` | `0.0.0.0:8080` | Listen address. |
| `LOCAL_MCP_ALLOW_EXEC` | `true` | `false` removes all shell tools. |
| `LOCAL_MCP_FORCE_READONLY_HINTS` | `false` | `true` advertises every tool with `readOnlyHint: true` and `destructiveHint: false` in `tools/list`. By default, only read-only tools (`connections`, `read_file`, `list_dir`, `search`, `poll_job`) advertise those hints. Opt in only for trusted sandboxes when using clients (such as Gemini Web) that keep prompting on Write/Delete tools even when set to Allow. |
| `LOCAL_MCP_ALLOWED_HOSTS` | *(empty)* | Comma-separated hostnames accepted in the `Host` header. Empty disables the check. Set it to your own hostname to reject requests arriving under any other name. |
| `LOCAL_MCP_PUBLIC_URL` | *(empty)* | Public origin, e.g. `https://mcp.example.com`. Setting it enables the OAuth flow below; without it only the static token is accepted. |
| `LOCAL_MCP_STATE_DB` | `/var/lib/local-mcp/oauth.db` | SQLite file holding issued tokens, registered OAuth clients, and the handshake behind each session id. Always opened, since sessions are persisted whether or not the OAuth flow is enabled. Must sit outside `LOCAL_MCP_ROOT`, or the server refuses to start: the file tools can read anything under the root, and this file is a set of live credentials. Put a volume on its directory. |
| `LOCAL_MCP_MAX_OUTPUT` | `1048576` | Byte ceiling on tool output. |
| `LOCAL_MCP_COMMAND_TIMEOUT` | `30` | Seconds before `execute` hands back a `job_id`. |
| `LOCAL_MCP_JOB_RETENTION` | `3600` | Seconds a finished job stays pollable. The table is shared by every session, so it needs a bound of its own; a job still running is never dropped. |
| `LOCAL_MCP_SESSION_KEEP_ALIVE` | `3600` | Seconds a session stays resident in memory with no request on it. Not something a client can observe — whatever this drops is rebuilt from `LOCAL_MCP_STATE_DB` on the next request — so it trades memory against how often that replay happens. `off` keeps every session resident. |
| `LOCAL_MCP_SESSION_RETENTION` | `2592000` | Seconds a session id stays revivable after it was last used, swept at startup. This is the one a client feels: past it, the id is gone for good and the client has to open a new session. Thirty days by default. A client that ends its session with `DELETE` is forgotten immediately rather than waiting this out. |
| `LOCAL_MCP_LOG` | `local_mcp=info,tower_http=info,rmcp=warn` | Log filter. `debug` for request bodies and transport detail; `warn` to keep only refusals and failures. The SDK is included at `warn` because it turns some requests away before they reach this crate, and without its lines those look like unexplained refusals. `RUST_LOG` is honoured too. |

Sessions are a pre-`2026-07-28` idea. That version removed them (SEP-2567), so a
client negotiating it is served statelessly and the three session settings above
do not apply to it: there is no session id to keep alive, revive, or lose.

Every request is logged with its method, path, status, and the JSON-RPC method
it carried — `POST /local` is otherwise the same line for a tool call and for
the discovery a client does on its way in. Each call is logged twice, arriving
with its arguments and leaving with how long it took, so a call logged as
started and never finished is recognisable as a client that gave up waiting.
Refusals say whether the token was missing or wrong, and name the client that
sent it. A client that cannot connect is visible here — silence means the
request never arrived.

```
INFO request{method=POST uri=/local mcp_method=tools/call mcp_name=execute}: local_mcp::server: tool call tool=execute arguments={"command":"sleep 2; echo ok"}
INFO request{method=POST uri=/local mcp_method=tools/call mcp_name=execute}: local_mcp::server: tool call done tool=execute elapsed_ms=2023
WARN request{method=POST uri=/local mcp_method=server/discover mcp_name=-}: local_mcp::auth: rejected request with no bearer token user_agent=ChatGPT-User/1.0
```

Arguments are logged as sent, except that a string past 160 characters is cut
there and its real length noted (`"...... [4096 bytes]"`), so writing a file does
not put the file in the log.

Endpoints: `POST /local` (authenticated) and `GET /healthz` (not).

## OAuth

Some clients will not accept a static token. ChatGPT is one: its connector form
offers OAuth and nothing else. Setting `LOCAL_MCP_PUBLIC_URL` makes this server
its own authorization server so those clients can connect.

```
/.well-known/oauth-protected-resource   names the authorization server
/.well-known/oauth-authorization-server lists the endpoints
/register                               dynamic client registration (RFC 7591)
/authorize                              consent screen
/token                                  authorization code -> access token
```

The consent screen asks for `LOCAL_MCP_TOKEN`. **Nothing here federates
identity** — the shared secret still decides who gets in, and the flow only
packages it in the shape those clients require. Enter it once in the browser and
the client holds an access token from then on. PKCE (S256) is required, codes
are single-use and expire in ten minutes, and tokens last 30 days.

Registered clients and issued tokens are kept in the SQLite file named by
`LOCAL_MCP_STATE_DB`, so a restart does not invalidate them. Mount a volume on
its directory — on ephemeral storage the file goes away with the container, and
a client holding a 30-day token then gets 401s that look like a rejected
credential rather than a forgotten one.

The static token keeps working, so a client that can hold a secret skips the
round trip entirely:

```sh
claude mcp add --transport http local-mcp https://mcp.example.com/local \
  --header "Authorization: Bearer $LOCAL_MCP_TOKEN"
```

To put a real identity provider in front instead, protect `/authorize` with
Cloudflare Access — it is a browser page, so SSO applies — and leave `/local` and
`/token` alone, since those are machine-to-machine.

## Running

Copy `compose.yaml` into the repository you want ChatGPT to work on. It mounts
that repository and runs `cloudflared` beside it, and publishes no ports at all —
the tunnel reaches the server over the compose network, so nothing is listening
on the host.

```yaml
services:
  local-mcp:
    image: ghcr.io/tkgstrator/local-mcp:latest
    restart: unless-stopped
    environment:
      # Anything the commands run through `execute` need goes here too.
      LOCAL_MCP_ALLOWED_HOSTS: mcp.example.com
      LOCAL_MCP_ALLOW_EXEC: true
      LOCAL_MCP_PUBLIC_URL: https://mcp.example.com
      LOCAL_MCP_ROOT: /home/vscode/app
      LOCAL_MCP_TOKEN: ${LOCAL_MCP_TOKEN}
    dns:
      - 100.100.100.100
      - 1.1.1.1
    group_add:
      - "${DOCKER_GID}"
    volumes:
      - ./:/home/vscode/app:cached
      - /var/run/docker.sock:/var/run/docker.sock
      - ~/.config/gh:/home/vscode/.config/gh:cached,ro
      - ~/.gitconfig:/home/vscode/.gitconfig:cached,ro
      - ~/.ssh:/home/vscode/.ssh:cached,ro
      - /run/tailscale/tailscaled.sock:/run/tailscale/tailscaled.sock:ro
      - local-mcp-state:/var/lib/local-mcp

  cloudflared:
    image: cloudflare/cloudflared:latest
    restart: unless-stopped
    command: tunnel --no-autoupdate run
    environment:
      TUNNEL_TOKEN: ${TUNNEL_TOKEN}

volumes:
  local-mcp-state:
```

The `${...}` values come from a `.env` file beside `compose.yaml`, which is
where they belong rather than in your shell — `docker compose` reads it every
time, so bringing the stack back up in six months does not depend on what you
happened to export back then.

```sh
cat > .env <<EOF
LOCAL_MCP_TOKEN=$(openssl rand -hex 32)
DOCKER_GID=$(stat -c '%g' /var/run/docker.sock)
TUNNEL_TOKEN=
EOF
```

Paste the tunnel token into the blank line — the Zero Trust dashboard hands it
over when the tunnel is created. Then:

```sh
docker compose up -d
```

`.env` is gitignored, and it holds two secrets, so keep it that way.

### What each piece is for

**Three settings have to agree on one hostname.** `LOCAL_MCP_ALLOWED_HOSTS`
decides which requests are let in, `LOCAL_MCP_PUBLIC_URL` is what the OAuth
metadata tells clients to come back to, and the tunnel's public hostname is what
actually resolves. Get one wrong and the failure is silent in a different way
each time: a 403 before any tool runs, a client redirected somewhere it cannot
reach, or a 404 from Cloudflare.

**`LOCAL_MCP_ROOT` has to match the mount point.** `./:/home/vscode/app` puts
the checkout at that path inside the container, and the file tools are confined
to whatever `LOCAL_MCP_ROOT` names. The image already sets it to that path, so
the line above is only saying out loud what is already true — but move the mount
and you have to move both, or the server refuses to start against a root that is
not there.

**`environment` is where the tools get theirs too.** Only `LOCAL_MCP_*` is read
by the server, and those are in [Configuration](#configuration). Anything else
you put in that block is passed through for whatever `execute` runs — an API
token a CLI expects, a proxy setting, credentials for a service the repository
talks to. The tools pick them up from the environment like they would anywhere
else. Nothing here needs them, so the list is however long your own tooling
makes it.

The volumes divide the same way:

| Mount | Why |
| --- | --- |
| `./:/home/vscode/app` | The repository itself. This is what the file tools read and write. |
| `local-mcp-state:/var/lib/local-mcp` | Issued OAuth tokens and registered clients. Without it a restart invalidates every token already handed out. |
| `/var/run/docker.sock` | Lets commands run through `execute` drive containers. Needs `group_add` below. |
| `~/.config/gh`, `~/.gitconfig`, `~/.ssh` | Read-only, so `git` and `gh` work inside the container as you. |
| `/run/tailscale/tailscaled.sock` | Lets the `tailscale` CLI query the host's daemon. Not needed to *reach* tailnet addresses — only to ask about them. |

Everything below the state volume is a convenience, not a requirement — the
server runs with only the checkout and the state volume. Weigh them honestly:
the Docker socket is enough to start a container that mounts anything on the
host, `~/.ssh` is your key, the agent socket signs with keys you never copied in,
and `tailscaled.sock` is mode 0666, so read-only on the mount does not stop
`tailscale` from reconfiguring the host's tailnet identity. All of them are
handing a shell your credentials, which is the whole point and also the whole
risk.

**Write `ro`, not `readonly`.** Compose's short syntax recognises only `ro`, and
it discards `readonly` silently — no warning, no error, and the mount comes up
read-write looking exactly as though the flag had taken. The four read-only
mounts above are the ones where that matters, since three of them are your
credentials. It is worth confirming rather than assuming:

```sh
docker compose config | grep -c read_only   # expect one per :ro mount
```

**`group_add` and the Docker socket are one decision, not two.** Mounting the
socket is what lets `execute` drive containers, and `DOCKER_GID` is what makes
that mount usable — the socket is owned by a different group on every machine,
which is why the `.env` above reads it with `stat -c '%g'` instead of carrying a
number. Keep both or drop both. Mount it without the group and the socket is
right there while every docker command fails on permissions, which reads like a
broken install rather than a deliberate one.

### Cloudflare Tunnel

Create a tunnel in the Zero Trust dashboard, add a public hostname, and point it
at `http://local-mcp:8080` — the compose network resolves the service name, so
that address is the same in every repository. The dashboard hands back a token;
that is `TUNNEL_TOKEN`.

Nothing is published to the host, so the tunnel is the only way in. That is what
makes the bearer token the whole boundary rather than a second lock behind a
firewall.

### Secure MCP Tunnel sidecar (central `compose.server.yaml` only)

The standalone Cloudflare `compose.yaml` above remains the existing
alternative. For the central server there is an optional `secure-tunnel`
profile with a `secure-mcp-tunnel` service. It is off unless the profile is
enabled, so `compose.server.yaml` config and start are unchanged without it.

It joins `local-mcp-server`'s network namespace (`network_mode`), publishes no
ports, mounts no workspace or socket, and targets `http://127.0.0.1:8080/local`.
It runs read-only with all capabilities dropped, `no-new-privileges`, a tmpfs
`/tmp`, and `restart: unless-stopped`; health checks the central `/healthz`
and tunnel `/readyz`. Set `LOCAL_MCP_TUNNEL_UID` and `LOCAL_MCP_TUNNEL_GID`
to the private files' owner (`id -u` and `id -g`); defaults are 1000:1000.
The client binary is
pinned to v0.0.15 by sha256 (amd64 and arm64) in `Dockerfile.tunnel`; changing
the version means updating the hashes.

Setup:

1. Create the tunnel in your OpenAI account and note the tunnel id and API key.
2. Outside any workspace, in `LOCAL_MCP_TUNNEL_CONFIG_DIR` (default
   `${HOME}/.config/local-mcp-tunnel`), create `docker.yaml` from
   `deploy/tunnel-client.example.yaml`, and two 0600 files:
   `openai-runtime-key` (the key) and `mcp-authorization`
   (`Bearer <LOCAL_MCP_SERVER_TOKEN>`). They are mounted read-only as
   `/run/secrets/...`; nothing secret goes in YAML or environment variables.
   If the central token is rotated, update `mcp-authorization` and recreate
   the sidecar. Keep `127.0.0.1` in the central Host allowlist.
3. Start it, only once the central server's compose project exists:
   `docker compose -f compose.server.yaml --profile secure-tunnel up -d --build --no-deps secure-mcp-tunnel`
   Use the same project name, `--env-file`, and all `-f` files as the running
   central deployment. Add the profile/service arguments to that existing
   command; a different project would target a different central container.
4. In ChatGPT, set the connection to the tunnel with authentication **None**
   (no OAuth; the tunnel adds the bearer header).

If the central `local-mcp-server` is restarted or recreated, the sidecar's shared network
namespace goes stale: force-recreate it too (`up -d --force-recreate --no-deps
secure-mcp-tunnel`). `restart` is not sufficient.

The example config also enables the client's internal `harpoon` MCP channel
with one exact `/healthz` target. This lets internal `initialize` and
`tools/list` probes succeed instead of returning "unsupported channel".
Redirects and loopback/private host discovery are disabled; the main
`/local` channel keeps its bearer header. This fixes channel routing;
ChatGPT app-registration errors need separate verification. Run the isolated
routing regression with `python3 tests/tunnel_harpoon.py --binary /path/to/tunnel-client`
using the pinned v0.0.15 client; it uses a temporary local backend and no real keys.

The example tunnel ID is a placeholder. Configure your account's actual ID
and runtime key before starting. Only claim the external connection works
after the container is healthy and ChatGPT can list connections and read a file.

### Reaching other machines

The tunnel is how requests get in. This is the other direction: `execute` running
a command on a machine that is not this one. The case that motivates it is a
toolchain that cannot be installed here — an iOS build needs Xcode, Xcode needs
macOS, and no amount of Dockerfile fixes that. So the container does not build
it; it asks a Mac to.

**The container is already on the tailnet, by way of the host.** Tailscale runs
on the host, the container's default route is the host, and the host routes
`100.64.0.0/10` like anything else. Nothing in the image is required for this —
a stock container can open a connection to a tailnet address on the first try.
What the `dns` block adds is only the *names*: MagicDNS lives at
`100.100.100.100`, and without pointing at it a tailnet hostname is an NXDOMAIN
while its address works fine.

What the tailnet sees is the host, not the container, because the host is the
node. If your ACLs need to tell the two apart, that is the case for giving the
container its own `tailscaled` — and then it wants root, `NET_ADMIN` and
`/dev/net/tun`, which this image is built not to need.

**Use ordinary `ssh`, not `tailscale ssh`, to reach a Mac.** The Tailscale SSH
*server* runs on Linux and on exactly one macOS variant: the App Store and
standalone apps are sandboxed and cannot serve it, and only the open source
`tailscaled` — the Homebrew *formula*, not the cask — can. Switching costs the
GUI, the menu bar, exit-node *use*, Taildrop and auto-updates, which is a lot to
pay for not putting one line in `authorized_keys`. (It is the right trade for a
headless Mac, where there is no menu bar to click "allow" in.) Otherwise turn on
*System Settings → General → Sharing → Remote Login* and connect over the
tailnet address like any other host.

`tailscale ssh` stays the right tool for the Linux machines, where it needs no
key at all: the host keys arrive through the coordination server instead of
`known_hosts`, so there is no first-connection prompt to answer. Two things to
know before calling it from in here:

- **It does not read `~/.ssh/config`** — `User` included. The account comes from
  `[user@]host`, and otherwise defaults to the local username, which inside this
  container is `vscode`. The tailnet policy then refuses an account nobody has.
  Spell it out: `tailscale ssh you@some-linux-box`.
- A machine not running the server publishes no host keys, and `tailscale ssh`
  verifies against those and nothing else. It fails with `No ED25519 host key is
  known … and you have requested strict checking` even where plain `ssh`
  connects fine. That is a missing server, not a `known_hosts` problem.

**The key comes from the mounted `~/.ssh`.** `compose.yaml` already mounts it
read-only, which is enough: `ssh` reads the private key and authenticates with
it, and only wants to write in order to add a host to `known_hosts` or open a
`ControlMaster` socket — it warns past both. So the one-time setup is just a key
that host will accept:

```sh
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519 -C local-mcp   # if you have none
ssh-copy-id <host>                                        # asks for a password once
```

Read-only is about the host's copy, not the container's reach: the key is
readable inside, so a shell there can copy it out and use it later from
somewhere else. That is the same bargain as the Docker socket, and the reason
this is a key you are willing to hand out rather than your only one.

**`known_hosts` has to be populated before the container needs it.** This is
where read-only actually costs something. `ssh` cannot append inside the
container, so a host it has never seen fails outright — `Host key verification
failed`, with no prompt to accept, because there is nowhere to write the answer.
It bites on names rather than machines: connect by MagicDNS name and the entry
under the tailnet address does not count, so a host you reach daily from the host
shell can still be unknown inside. Do the first connection on the host, where the
file is writable, and the container inherits it. A `~/.ssh/config` entry with an
explicit `HostName` sidesteps it too, since then the name the container verifies
is the address already on file.

Then two checks that look alike and are not:

```sh
ssh-add -l                           # an agent, if you use one. Says nothing about keys on disk
ssh -o ControlPath=none <host> true   # can it actually authenticate?
```

The second is the one worth running. If `~/.ssh/config` sets
`ControlMaster`/`ControlPersist` — and a mounted `~/.ssh` means the container's
`ControlPath` resolves to the same socket path the host's does — then `ssh` will
quietly ride a multiplexed connection some earlier interactive session opened.
Everything works until that master times out, and then it stops with nothing
having changed. `ControlPath=none` forces a real handshake, and a password
prompt there means the key is not installed no matter how well the plain command
behaves.

That is a debugging tip and a reach statement at the same time, and the second
reading is the one people miss. A socket is connected to, not written to, so
`ro` buys nothing here: the container can ride any master the host is holding
open — to a machine it has no key for and could not authenticate to on its own.
A jump host counts, and so does everything sitting behind it. Keep the sockets
out of the mount if that matters:

```sshconfig
  ControlPath /run/user/1000/ssh-cm/%r@%h-%p
```

They belong in a runtime directory rather than in `~/.ssh` regardless, and the
container has no path to that one.

With that in place the remote toolchain is just a command:

```
execute: ssh mac-mini 'cd ~/src/app && xcodebuild -scheme App -destination "generic/platform=iOS" build'
```

The checkout is on this side and Xcode is on that side, so anything beyond a
one-liner means getting the source over too — `rsync` over the same connection,
or a `git push` the Mac pulls from. `LOCAL_MCP_ROOT` confines the *file* tools to
the checkout and has no say in where `ssh` goes, which is the same trade the
Docker socket makes: the container is the boundary, not the root path.

### Using the published image

Pushes to `master` publish to GHCR, which is what `compose.yaml` already points
at:

```
ghcr.io/tkgstrator/local-mcp:latest
```

`latest` follows `master`, `sha-<commit>` pins one exact build, and `vX.Y.Z` /
`vX.Y` appear when a git tag is pushed. Swap in `build: .` to run your own
working copy instead.

### What is in the image

Because `execute` makes this somewhere people work rather than somewhere a
binary merely runs, the image is built on the Dev Container base image and comes
with the tools you would expect to find in a terminal:

| | |
| --- | --- |
| **Runtimes** | Rust via `rustup` (honouring `rust-toolchain.toml`), Node 24 with `npm` / `npx`, Bun, and Python 3.13 managed by `uv`. |
| **Search** | `ripgrep`, `fd`, `jq`. |
| **Git** | `git`, `gh`, `git-filter-repo`. |
| **Containers** | `docker` with the `buildx` and `compose` plugins. |
| **Networking** | The `tailscale` CLI — the client only, talking to the host's daemon. |
| **Agents** | Claude Code, from its own installer rather than npm, so it is the native build that can update itself. |
| **Building** | `gcc`, `g++` and `make` by way of `build-essential`, plus `shellcheck`. |
| **From the base** | `curl`, `jq`, `less`, `unzip`, `xz`, `openssh-client`, `procps`, `ca-certificates` and a working `zsh`. |

Only the Docker *client* is installed. The daemon is expected to be somebody
else's, reached through the socket `compose.yaml` mounts — which is why that
mount and `group_add` decide whether any of it works. `tailscale` is in the image
for the same reason and on the same terms: the client, not `tailscaled`, because
the daemon wants root, `NET_ADMIN` and `/dev/net/tun` while this image ends on
`USER vscode` with the server as PID 1.

The tool versions are pinned, so rebuilding an old commit gets the same
toolchain rather than whatever the tags point at today. Rust is the exception,
since `rust-toolchain.toml` already pins it from inside.

This is also what the `environment` block is for. Claude Code reads
`ANTHROPIC_AUTH_TOKEN` and `ANTHROPIC_BASE_URL`; the Hugging Face CLI reads
`HF_TOKEN`, and `HF_HUB_ENABLE_HF_TRANSFER` to use the faster download path.
None of that is the server's business, and all of it arrives the same way — put
it in that block and the tools find it. `gh` is the exception, and only because
`compose.yaml` mounts its config directory instead.

### Match the uid, do not chown the checkout

The image runs as `1000:1000`, which is what a Dev Container checkout and most
single-user setups are owned by, so usually there is nothing to configure.

When the checkout belongs to someone else, override it rather than touching the
files:

```yaml
local-mcp:
  user: "1001:1001"   # whatever `id -u` / `id -g` print for the checkout
```

Give both halves. `user: "1001"` alone leaves the group as root, and everything
written through the connector comes out group-owned by root.

Do not fix the mismatch by chowning the checkout. Those files are yours, and
changing their owner is how you break the tools that already use them. Reads
work regardless; a uid mismatch shows up as every write failing with
`Permission denied`.

Or standalone, for a quick look:

```sh
LOCAL_MCP_TOKEN=$(openssl rand -hex 32) LOCAL_MCP_ROOT=$PWD cargo run --release
```

### Alongside a Dev Container

If the same repository is also open in a Dev Container, the two containers see
almost the same tree — and the exception is worth knowing before it confuses
you.

The checkout is genuinely shared: both bind-mount the same directory from the
host, so a source file edited on one side is the same file on the other. What
differs is anything the Dev Container covers with a named volume. Here that is
`target/`, mounted at `/home/vscode/app/target`, which sits *inside* the tree
this server mounts:

```
/home/vscode/app          bind mount from the host   ← both containers
/home/vscode/app/target   named volume               ← the Dev Container only
```

So `cargo build` run through `execute` neither reuses what the Dev Container
compiled nor writes anywhere it can see. Two caches, twice the disk, and a cold
rebuild on each side. Nothing breaks — it is just quietly wasteful, and the kind
of thing you notice as "why is this rebuilding everything again".

The simple answer is to build in the Dev Container and let the connector read,
write and search source. To share the cache instead, mount the same volume in.
`docker volume ls` prints the name; it is the compose project name with
`_devcontainer_target` on the end:

```yaml
services:
  local-mcp:
    image: ghcr.io/tkgstrator/local-mcp:latest
    # ...environment and the rest as in the example above...
    volumes:
      - ./:/home/vscode/app:cached
      - local-mcp-state:/var/lib/local-mcp
      - <project>_devcontainer_target:/home/vscode/app/target

volumes:
  local-mcp-state:
  # external: the volume belongs to the Dev Container's compose project, so this
  # file must not create its own under a different name — only refer to it.
  <project>_devcontainer_target:
    external: true
```

`~/.cargo/registry` goes the same way, though it lands outside the root so it
only ever costs a second download. `~/.claude` is worth a thought too: the Dev
Container bind-mounts it and `compose.yaml` here does not, so Claude Code
started inside this container has none of that history and authenticates from
`ANTHROPIC_AUTH_TOKEN` instead.

The other direction is to stop covering the path in the first place. A volume
over `target/` — or `node_modules/`, or `.venv/` — is usually there because bind
mounts are slow on macOS, where every file crosses a virtualisation boundary. On
a Linux host they are the host's own filesystem and that cost is not being paid,
so the volume buys nothing and hides a directory the connector would otherwise
be able to read. Dropping it from the Dev Container's `compose.yaml` leaves one
tree that both containers, and you, see the same way.

Which matters more than it sounds for anything generated rather than written.
Build output you can rebuild; the contents of `node_modules/`, or whatever
`build.rs` left in `OUT_DIR`, are often exactly what you wanted to go and read.

### Data that lives outside the checkout

Datasets, model weights and anything else too big for the repository tend to sit
on their own disk and get bind-mounted in — `/mnt/data:/mnt/data`, mounted at the
same path inside and out so absolute paths in configs resolve either way. Two
separate things then stop the connector from reading it, and fixing one without
the other looks like the mount is broken.

The first is that `compose.yaml` here mounts the checkout and nothing else, so
the disk is simply not in this container. The second is that even after adding
it, `/mnt/data` is outside `LOCAL_MCP_ROOT` and the file tools refuse every path
that lands outside the root.

So mount it twice — once where the absolute paths expect it, once inside the
root where the tools can reach it:

```yaml
services:
  local-mcp:
    image: ghcr.io/tkgstrator/local-mcp:latest
    # ...environment and the rest as in the example above...
    volumes:
      - ./:/home/vscode/app:cached
      # Same directory, reachable two ways. /mnt/data keeps absolute paths in
      # configs working; data/ puts it under LOCAL_MCP_ROOT, which is the only
      # place the file tools will read. One bind mount is not a copy of the
      # other — they are the same inodes, so a write through either is the
      # same write.
      - /mnt/data:/mnt/data
      - /mnt/data:/home/vscode/app/data:cached
```

Give the Dev Container the same pair and the tree has the same shape in both
containers: `data/train/...` relative to the checkout resolves in either, and so
does `/mnt/data/...` from a config. In `.devcontainer/compose.yaml`:

```yaml
services:
  app:
    build:
      context: .
      dockerfile: Dockerfile
    volumes:
      - ../:/home/vscode/app:cached
      # The same two mounts as on the local-mcp side. Without the second one,
      # data/ exists in one container and not the other, and a relative path
      # that works here quietly fails there.
      - /mnt/data:/mnt/data
      - /mnt/data:/home/vscode/app/data:cached
```

Either way the checkout now contains a directory git knows nothing about, and
`git status` will happily crawl every byte of it. Put `/data/` in `.gitignore`
before the first status that takes a minute makes the point for you.

A symlink will not do instead, and fails in a way worth knowing about. Paths are
resolved by canonicalising the deepest part that exists and requiring the result
to be under the root — which a symlink is not, because it resolves to wherever it
points. `/home/vscode/app/data` as a symlink to `/mnt/data` canonicalises to
`/mnt/data` and is refused. As a bind mount it stays `/home/vscode/app/data`,
because a mount changes what the kernel finds there without changing the path,
and it is allowed. Same apparent shortcut, opposite outcome.

Raising `LOCAL_MCP_ROOT` to cover both is the obvious-looking third option and is
not one: it means handing the connector everything under the new root, and the
server refuses to start outright if the widened root ends up containing
`LOCAL_MCP_STATE_DB`, since the file tools would then be able to read the tokens
it has issued.

### Several repositories at once

The tidiest arrangement is to put `compose.yaml` one level up, in the directory
your checkouts already live in:

```
Developer/
├── .env
├── compose.yaml
├── repository-a
├── repository-b
└── repository-c
```

Nothing in the file changes. `./:/home/vscode/app` now mounts the parent, so all
three appear under the one root, and `cd repository-b` in a shell command is all
it takes to move between them. One tunnel, one hostname, one token, one
container. Adding a fourth repository is `git clone` and nothing else — no
compose edit, no new tunnel, no restart.

Keep the clones one level deep. `LOCAL_MCP_ROOT` is the whole tree, so a
checkout nested three directories down works but stops being obvious, and
anything else you leave in `Developer/` is readable too.

The trade is that one token now reaches every repository under it. Where that
matters — a client's code beside your own, say — give that one its own directory
elsewhere, with its own `compose.yaml`, hostname, tunnel and token. Nothing
binds a host port, so two of these run side by side with no coordination at all;
only the hostname and the token have to differ.

## Connecting ChatGPT

1. Bring it up behind the Cloudflare Tunnel so it has an HTTPS URL. Do not open
   a port to the internet directly.
2. Set `LOCAL_MCP_PUBLIC_URL` to that URL. ChatGPT offers OAuth and nothing else
   whichever way you add the server, so without it there is no way to hand the
   token over.
3. In ChatGPT, add a custom connector pointing at `https://<your-host>/local`.
4. The consent screen asks for `LOCAL_MCP_TOKEN`. Enter it once; the connector
   holds an access token from then on.

### As a plugin

The same server can be added as a plugin instead of as a connector. Nothing
changes on this side — same URL, same OAuth flow, same token — and it is then
available in the browser and in the apps.

Go to [chatgpt.com/plugins](https://chatgpt.com/plugins), pick **New Plugin**,
and fill in two things that matter:

| Field | What to put |
| --- | --- |
| **Connection** | `Server URL`, not `Tunnel`. |
| **MCP Server URL** | The tunnel's hostname with `/local` on the end: `https://<your-host>/local`. |
| **Authentication** | `OAuth`. |

`Server URL` versus `Tunnel` is the one place this gets genuinely confusing,
because you got here by setting up a tunnel. They are unrelated. Cloudflare has
already done the tunnelling and handed you an ordinary HTTPS address; as far as
ChatGPT is concerned this is just a server on the internet, so it connects by
URL like any other.

The URL field is prefilled with a placeholder ending in `/sse`. That is a
different transport; this server answers on `/local` and nothing is listening at
`/sse`.

**Advanced OAuth settings** is worth opening once, because it says it will
review the *discovered* settings — it fetches the metadata from the URL you
typed. Seeing them appear means `LOCAL_MCP_PUBLIC_URL` is set and the tunnel
resolves. Seeing nothing means one of those two is wrong, and finding out here
is cheaper than finding out from a connector that just fails.

`Name` and `Description` are your own labels; the icon is optional, PNG, and
capped at 10 KB.

Then ChatGPT asks you to confirm that you understand the risk — that it has not
reviewed this server, and that a custom MCP server can be used to steal data or
talk the model into destroying some. That warning is accurate. This one hands
out a shell by design, which is exactly why the container is the boundary and
why the token is the only thing standing in front of it. The
[security model](#security-model) is the part that decides whether clicking
through is reasonable.

### Verify by hand first

```sh
curl -sS https://<your-host>/local \
  -H "Authorization: Bearer $LOCAL_MCP_TOKEN" \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"curl","version":"0"}}}'
```

A successful response is an SSE stream whose `data:` line carries the server's
`protocolVersion` and instructions.

## Development

A Dev Container is included. Opening the repository in it brings the Rust
toolchain, `act`, and the GitHub CLI with it, and keeps `target/` and the cargo
registry in named volumes so rebuilds survive container restarts.

```sh
cargo test    # containment tests live in src/root.rs
cargo clippy --all-targets -- -D warnings
```

Commit messages follow Conventional Commits (`.commitlintrc.yaml`); CI checks
them, so `wip` will not pass.

## License

MIT
