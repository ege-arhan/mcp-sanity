# mcp-sanity

**Live doctor for MCP server configs.** Claude Desktop, Cursor, Codex and opencode all point at MCP servers that are quietly broken: binary not on PATH, server prints logs to stdout, process dies on boot. The client says "connected" and lists zero tools. `mcp-sanity` spawns every configured server, runs the real JSON-RPC handshake, and tells you exactly which one is broken and how to fix it.

Not another static config linter — it launches the servers.

[![CI](https://github.com/ege-arhan/mcp-sanity/actions/workflows/ci.yml/badge.svg)](https://github.com/ege-arhan/mcp-sanity/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)
[![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue?style=flat-square)](pyproject.toml)
[![Zero dependencies](https://img.shields.io/badge/dependencies-0-success?style=flat-square)](pyproject.toml)


```
$ mcp-sanity

cursor
  ✔ brave-search             OK                2 tool(s)
  ✖ filesystem               MISSING_BIN       'npx' not found on PATH
      ↳ fix: Node.js missing or not on PATH: https://nodejs.org
  ✖ my-notes                 PROCESS_EXIT      server exited code 1; stderr: ModuleNotFoundError: anthropic
      ↳ fix: Python module missing — install the server's requirements
  ⏱ weather                  HANDSHAKE_TIMEOUT no initialize response within 10s
      ↳ fix: server started but never answered initialize; check if it serves HTTP/SSE instead

claude-desktop
  ✖ legacy-db                BAD_JSON          non-JSON line on stdout: 'INFO: booting...'
      ↳ fix: server leaked a log line to stdout — stdout must be JSON-RPC only

warnings
  ⚠ cursor/brave-search: env ${BRAVE_API_KEY} not resolved — export it or inline it

4 servers, 1 OK, 3 broken, 1 warning
```

## Install

```bash
pipx install git+https://github.com/ege-arhan/mcp-sanity   # PyPI release pending
# or from a clone:
pipx install .
```

Python ≥ 3.11, standard library only. No dependencies.

## Usage

```bash
mcp-sanity                     # auto-discover known client configs
mcp-sanity --config my.json    # check specific files (repeatable; .json or .toml)
mcp-sanity --timeout 30        # slow startup (npx cold install)
mcp-sanity --json              # machine-readable, for CI
mcp-sanity --only brave-search # tek server (isim, client/name veya glob)
mcp-sanity --only cursor/* --skip "*notes*"  # glob + atlama
mcp-sanity --compare           # ayni komut/url'yi paylasan server'lari karsilastir
mcp-sanity -j 4                # paralel probe sayisi (varsayilan 8, 1 = sirali)
mcp-sanity --fix-dry-run       # guvenli fix adaylarini ve diff'i onizle
mcp-sanity --fix               # guvenli fix'leri uygula (chmod +x, bos env, duplicate)
```

Exit codes: `0` all healthy · `2` server can't start (missing binary / crashes) · `3` starts but speaks no MCP (timeout, non-JSON stdout) · `4` usage error. CI gate: `mcp-sanity --json && echo all good`.

`--json` output carries `schema_version` (currently `"1"`) and the fixed columns `client/name/config/command/status/detail/tools/hint/ms/attempts`. `--json-schema` prints the JSON Schema. Breaking field changes bump `schema_version`; additive fields don't.

`--compare` groups results by identical `command + args` (or `url`): shared entries across clients get `[same]` or `[DIVERGENT]` (same command, different status — usually env/PATH or per-client config drift). `--json --compare` adds an optional `compare` array; without the flag the schema is unchanged.

`-j / --concurrency N` controls parallel probe worker pool (default 8, 1 forces sequential).

`--fix` safely applies deterministic fixes without user prompt: `chmod +x` on unexecutable server files, cleans empty env variables, and strips exact duplicate server definitions in JSON configs. `--fix-dry-run` previews unified diffs without modifying files on disk. `--json --fix` reports an added `fixes` array.

### GitHub Action

```yaml
- uses: ege-arhan/mcp-sanity@v0.1.0
  with:
    config: .mcp.json
    timeout: "30"
    sarif: mcp-sanity.sarif
    upload-sarif: "true"   # needs security-events: write
```

Exit-code gate without the action: `pipx run --spec git+https://github.com/ege-arhan/mcp-sanity mcp-sanity --config .mcp.json --timeout 30`.
SARIF report for code scanning: `mcp-sanity --config .mcp.json --sarif results.sarif`.

## What it detects

| Status | Meaning | Typical fix |
|---|---|---|
| `MISSING_BIN` | `command` not on PATH | install it, or use absolute path in config |
| `NOT_EXECUTABLE` | file exists, no `+x` | `chmod +x` |
| `PROCESS_EXIT` | server died before handshake | run the printed command by hand, read stderr |
| `HANDSHAKE_TIMEOUT` | alive, but `initialize` never answered | wrong transport, or needs more time (`--timeout`) |
| `BAD_JSON` | log/print noise on stdout | stdout must carry JSON-RPC only |
| `EMPTY_RESPONSE` | closed stdout without replying | check args |
| `TOOL_ERROR` | `tools/list` rejected | server-side schema bug |
| `HTTP_UNREACHABLE` | remote `url` not reachable (refused/DNS/TLS) | server down, port/host/VPN |
| `HTTP_STATUS` | non-200 from remote `url` | 401/403 auth, 404 path (usually ends `/mcp`) |
| `HTTP_TIMEOUT` | remote `url` too slow | check endpoint, `--timeout 30` |
| `HTTP_BAD_JSONRPC` | HTTP 200 but no JSON-RPC | endpoint not MCP, check url |
| `FLAKY` | crashed on first attempt, passed a later one | transient: hunt the crash source (stderr stack, race/OOM), don't just re-run |

Servers that crash, exit or go unreachable are retried up to 3 times (`--retries N`, 1 disables). A retry that then passes is reported `FLAKY` (exit 4), not `OK` — an intermittently dying MCP server still bites in production.

Config warnings: unresolved `$ENV` placeholders, empty/placeholder `env` values, known secret patterns (OpenAI/Anthropic/GitHub/AWS/Slack/Google, bearer) in `env`, `--token`-style secrets in `args`, credentials in `url` (userinfo or `?token=`), duplicate command+args across servers.

## Supported configs

`~/.cursor/mcp.json` · Claude Desktop `claude_desktop_config.json` (macOS + Linux paths) · `~/.codex/config.toml` `[mcp_servers]` · opencode `mcp` (string commands) · project `.mcp.json`. Anything with the `mcpServers` object shape works via `--config`. Entries with a remote `url` (Streamable HTTP, plain JSON or SSE) are probed over HTTP; stdio `command` entries are spawned locally.

## Demo

```bash
bash demo/run.sh                        # 60 sn'lik canli senaryo: 1 OK, 1 MISSING_BIN, 1 BAD_JSON
bash demo/run.sh --record demo/demo.cast # typescript kaydi (asciinema upload'a hazir)
```

`demo/mcp.json.tpl`, fixture server'larla 3'lu kirik-config sahnesi kurar: `run.sh` once tam tabloyu, sonra `--only` + `--json` ile CI gorunumunu gosterir.

## Development

```bash
python3 tests/selfcheck.py   # 13 assertion groups, no frameworks
```

MIT © Ege Arhan
