# MCP 2026-07-28 feasibility (issue 45)

Evidence collected 2026-11-28 UTC. This is a feasibility decision, **not a production release
approval**. No production code, manifest, lockfile, Operator configuration, or Operator credentials
were changed or used. Repository checks exercised an in-process OPC UA fixture, not physical hardware.
This base contains ADRs 0001 and 0002, not the native-write ADR 0003 mentioned by the issue;
nothing here ports or relaxes the native-write contract in the separate Operator checkout.

## Decision and required client

The Operator has confirmed **Pi is the sole required host**; Claude Code was removed from the
required-client list. The earlier conditional modern-only policy remains applicable only if all
required clients support the adopted target. The Operator also confirmed that official SDK dual-era
support is acceptable **if the full Pi session test passes**. The isolated SDK session test below
passed that condition against a synthetic server. Accordingly, dual-era is acceptable for
feasibility; it is **not an authorization to release a production upgrade**, nor approval to build
a custom protocol router. Production migration, its security/write invariants, and deployed
configuration validation remain follow-up release gates.

| Required host | Version and tested setup                                                                             | Evidence and limitation                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| ------------- | ---------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Pi            | Installed `pi --version` 1.7.0; built-in `@earendil-works/pi-mcp` and `@earendil-works/pi-ai` 1.7.0. | The built-in library uses legacy `initialize` and lists 2025-11-25 as its newest revision. It fails against the synthetic modern-only server with -32022, but initializes, lists and calls a tool against the same SDK server configured dual-era. A real SDK `AgentSession` with the built-in MCP extension discovered and called the synthetic tool and shut down its server. The isolated SDK session used a local faux provider, not an interactive TUI, real LLM, normal Operator configuration or a potentially installed replacement extension. |

The tested Pi built-in does **not** establish support for modern requests; modern-only cutover is
therefore blocked for this setup. Historical cycle 1 tested Pi 1.5.0's built-in client with the
same modern-only rejection. The installed Pi `README.md`, `docs/mcp.md`, `docs/sdk.md`, and
`examples/sdk/14-codemode-mcp.ts` describe stdio, replacement extensions, and the explicit MCP
extension and `bindExtensions()` required by SDK sessions. The probe uses those APIs and an
isolated temporary agent directory. No normal MCP configuration was read.

## SDK and specification

- The official [2026-07-28 changelog](https://modelcontextprotocol.io/specification/2026-07-28/changelog.md),
  [versioning](https://modelcontextprotocol.io/specification/2026-07-28/basic/versioning.md),
  [stdio](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/stdio.md), and
  [discovery](https://modelcontextprotocol.io/specification/2026-07-28/server/discover.md) pages
  existed and returned HTTP 200. Discovery and request metadata replace the legacy handshake;
  cacheable results require `ttlMs` and `cacheScope`, and normal results require `resultType`.
- Official stable [TypeScript SDK release v2.4.0](https://github.com/modelcontextprotocol/typescript-sdk/releases/tag/v2.4.0),
  published 2026-10-23, supplies `@modelcontextprotocol/server`, `core`, and `client` 2.4.0.
  Its [server package](https://www.npmjs.com/package/@modelcontextprotocol/server/v/2.4.0)
  identifies v2 as stable and implements 2026-07-28. The old single package
  `@modelcontextprotocol/sdk` latest was 1.32.2; it is not the v2 server package.
  The v2.4.0 tag resolves to `951fe5603a7ec0b2dcb6a0b95d92cd86f93ad9e5`.
- Published `McpServer`, `registerTool`, `serveStdio` with `legacy: 'serve'` and `'reject'`,
  `cacheHints`, and `ctx.mcpReq.signal` APIs were exercised below. The package declares Node
  `>=20`, includes Zod `^4.2.0`, and pins core 2.4.0. Node 22.23.5 and 24.15.0 ran the synthetic
  modern probes; this does not test every Node 22+ release. A minimal Zod 4.6.7 schema compiled
  with TypeScript 5.8.3, `@types/node` 22.13.0, strict NodeNext and `skipLibCheck false`. The
  same object schema using Zod 3.25.76 failed overload resolution (`jsonSchema` missing).
  The current project lockfile has SDK 1.29.0, Zod 3.25.76 and TypeScript 5.9.3; its schemas
  cannot simply be assumed compatible with v2. This does not compile or migrate the application.

## Isolated probes

The `.txt` suffix keeps standalone scripts out of the repository's project-aware lint; copy them
to a disposable directory and remove the suffix. They have assertions, use local synthetic tools,
and do not access OPC UA. In both modes `probe.mjs` starts a **fresh process per case**. The Pi
library and the full session also have separate stdio connections, so this is not an era switch on
one connection. The full session creates temporary MCP configuration, uses an in-memory session
and a deterministic faux provider, clears inherited environment except OS execution essentials,
and observes its server PID exit after emitting `session_shutdown`. It does not call a real model.

To reproduce on Git Bash for Windows, use a clean, unprivileged shell with **no Operator
credentials** in its environment or accessible configuration and no Node preload options
(including `NODE_OPTIONS`). Use trusted, already-installed Node 24.15.0 and npm 11.13.0 on
`PATH`, and a separate trusted, already-installed Node 22.23.5 binary. Network/npm is needed.
Use this recipe only if `https://registry.npmjs.org/` is approved for the environment. The recipe
checks the effective default registry and any scope overrides, then checks every package's
recorded origin in the lockfile before installing or running package code. It does not print
registry settings or resolved URLs. This checks recorded origins, not network redirects or
package safety: `--ignore-scripts` is not a sandbox, and pinned package versions do not pin
every transitive npm dependency. Replace `REPO` with the Git Bash worktree path and `NODE22`,
`PI_AGENT`, `PI_MCP`, and `PI_AI` with native absolute Windows paths to the local executable or
entry files. Specify all three Pi files separately: `pi-mcp` and `pi-ai` may be hoisted outside
the agent's directory.
Use trusted local Pi 1.7.0 files. The temporary directory is uniquely created and removed on exit;
the copied probe path is converted to a native absolute Windows path for Pi.

```bash
(
set -eo pipefail
set +x
REPO='/path/to/worktree'
NODE22='C:/path/to/node-22.23.5/node.exe'
PI_AGENT='C:/path/to/pi-coding-agent/dist/index.js'
PI_MCP='C:/path/to/pi-mcp/dist/index.js'
PI_AI='C:/path/to/pi-ai/dist/index.js'
scratch=$(mktemp -d /tmp/issue45-sdk-probe.XXXXXXXX)
trap 'cd /; rm -rf -- "$scratch"' EXIT
cd -- "$scratch"
cat > package.json <<'EOF'
{"name":"issue45-sdk-probe","version":"1.0.0","private":true}
EOF
# Text output keeps redacted entries visible; npm omits them from JSON output.
npm config list --long --json=false --logs-max=0 2>/dev/null | node -e '
  const registries = require("node:fs").readFileSync(0, "utf8").split(/\r?\n/)
    .map((line) => /^(registry|@[^=\s]+:registry) = (.*)$/.exec(line)).filter(Boolean);
  const approved = JSON.stringify("https://registry.npmjs.org/");
  if (!registries.some(([, key]) => key === "registry") ||
    registries.some(([, , value]) => value !== approved)) {
    console.error("Expected the approved npm default registry and no unapproved scope registries");
    process.exitCode = 1;
  }
'
npm install --package-lock-only --ignore-scripts --no-audit --no-fund --save-exact --logs-max=0 \
  @modelcontextprotocol/server@2.4.0 \
  zod@4.6.7 zod3@npm:zod@3.25.76 typescript@5.8.3 @types/node@22.13.0 \
  >/dev/null 2>&1 || { echo 'npm lockfile generation failed' >&2; exit 1; }
node -e '
  try {
    const lock = JSON.parse(require("node:fs").readFileSync("package-lock.json", "utf8"));
    const packages = Object.entries(lock.packages).filter(([path]) => path !== "");
    if (lock.lockfileVersion !== 3 || !packages.length || !packages.every(([, { resolved, link }]) => {
      if (link || typeof resolved !== "string") return false;
      const url = new URL(resolved);
      return url.protocol === "https:" && url.origin === "https://registry.npmjs.org" &&
        !url.username && !url.password;
    })) throw new Error();
  } catch {
    console.error("Expected a v3 lockfile with every package resolved to the approved npm origin");
    process.exitCode = 1;
  }
'
npm ci --ignore-scripts --no-audit --no-fund --logs-max=0 >/dev/null 2>&1 || {
  echo 'npm ci failed' >&2; exit 1;
}
cp "$REPO/docs/research/mcp-2026-07-28/probe.mjs.txt" probe.mjs
cp "$REPO/docs/research/mcp-2026-07-28/pi-probe.mjs.txt" pi-probe.mjs
cp "$REPO/docs/research/mcp-2026-07-28/pi-session-probe.mjs.txt" pi-session-probe.mjs
cp "$REPO/docs/research/mcp-2026-07-28/compat.mts.txt" compat.mts
PROBE=$(cygpath -m "$PWD/probe.mjs")
node probe.mjs                         # modern-only
node probe.mjs --dual                  # SDK dual-era, modern sessions
"$NODE22" probe.mjs                    # modern-only
"$NODE22" probe.mjs --dual             # SDK dual-era, modern sessions
./node_modules/.bin/tsc --noEmit --strict --skipLibCheck false --target ES2023 \
  --module NodeNext --moduleResolution NodeNext compat.mts
cp compat.mts compat-zod3.mts
sed -i "s/from 'zod'/from 'zod3'/" compat-zod3.mts
# Expected failure: inspect the diagnostic for the Zod 3 overload mismatch.
if ./node_modules/.bin/tsc --noEmit --strict --skipLibCheck false --target ES2023 \
  --module NodeNext --moduleResolution NodeNext compat-zod3.mts; then
  echo 'Unexpected success compiling with Zod 3' >&2
  exit 1
fi
node pi-probe.mjs "$PI_MCP" "$PROBE"
node pi-probe.mjs "$PI_MCP" "$PROBE" --dual
node pi-session-probe.mjs "$PI_AGENT" "$PI_AI" "$PROBE"
)
```

These commands describe a reproduction, not a new validation of the historical results below.

| Probe                 | Observed result, SDK server/core 2.4.0                                                                                                                                                                                                              |
| --------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Discovery             | Before initialization: 2026-07-28 advertised, `complete`, server identity, default `ttlMs: 0` / `private`.                                                                                                                                          |
| Direct modern request | Fresh process accepted `tools/list` without initialization; `complete`, server identity, configured `ttlMs: 1234` / `private`.                                                                                                                      |
| Metadata              | `tools/call` received version, client identity and capabilities through `ctx.mcpReq.envelope` and custom trace metadata through `ctx.mcpReq._meta`; result was `complete`.                                                                          |
| Unsupported version   | Fresh process rejected `tools/call` for 1900-01-01 with -32022 and supported/requested data; synthetic handler did not start.                                                                                                                       |
| Cancellation          | After the synthetic handler announced start, `notifications/cancelled` caused its `ctx.mcpReq.signal` to abort. This is not proof of safe cancellation of a physical write.                                                                         |
| EOF                   | Each idle synthetic server exited code 0 after stdin closed, within 5 seconds; active application handles and OPC UA cleanup were not tested.                                                                                                       |
| Pi library            | On Node 24.15.0, Pi MCP 1.7.0 legacy initialize negotiated 2025-11-25, listed `echo` and `wait`, and called `echo` in dual-era mode; modern-only returned -32022.                                                                                   |
| Pi SDK session        | On Node 24.15.0, Pi 1.7.0 `AgentSession` with `createMcpExtension()` discovered both direct tools, completed `mcp__probe__echo` through the real tool pipeline using scripted faux responses, and its `session_shutdown` terminated the server PID. |

Discovery, direct requests, metadata, rejection, cancellation and EOF passed in both modern-only
and dual-era server modes on Node 24.15.0 and 22.23.5. Pi's legacy and session tests used Node
24.15.0. Both eras were tested on the same server configuration, not the production server.

Initial cycle 1 harness mistakes used `extra.signal` instead of `extra.mcpReq.signal` and assumed
unprefixed envelope properties. In cycle 2 the session harness initially failed because the faux
provider was not registered, then because the legacy echo result contained Pi's progress token
rather than an empty object. Corrected assertions and registration passed. These were harness
errors, not evidence that target SDK support failed.

## Follow-up gates

Before release, test the actual deployed Pi setup and any replacement extensions against the
migrated server; verify all tool/resource contracts and issue 45 security/write invariants,
including rejection before dispatch, credential redaction, stdout isolation, and no automatic
retry after an uncertain write outcome. Reassess released SDK versions and integrate/validate Zod
4 in the production migration ticket. No physical hardware or writes were exercised here.
