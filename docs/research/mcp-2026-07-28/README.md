# MCP 2026-07-28 feasibility (issue 45)

Evidence collected 2026-11-28 UTC; this is **not a cutover approval**. No production code,
manifest, lockfile, Operator configuration, or credentials were changed or used. The repository
checks also exercised an in-process OPC UA fixture, not physical hardware.
The current lockfile has `@modelcontextprotocol/sdk` 1.29.0, Zod 3.25.76 and TypeScript 5.9.3.
This base contains ADRs 0001 and 0002, not the native-write ADR 0003 mentioned by the issue;
nothing here ports or relaxes the native-write contract on the Operator's separate checkout.

## Decision and required clients

The Operator's policy is conditional: **modern-only is acceptable if both Pi and Claude Code
support the adopted target revision**. Otherwise cutover is blocked. This is not approval for
dual-era support or an authorization to release; do not infer either. SDK v2 offers a legacy
mode, but its suitability for this project and both deployed clients has not been established.

| Required host | Actual version / evidence                                                                                                                                                                                                                                         | 2026-07-28 modern-only gate                                                                                                                                                                                 |
| ------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Pi            | `pi --version`: 1.5.0. Installed built-in `@earendil-works/pi-mcp` 1.5.0 declares latest 2025-11-25 and starts with `initialize`. Its `McpClient`/`StdioTransport`, run in isolation against the SDK modern-only probe, failed with -32022 requesting 2025-11-25. | **Not supported by tested built-in client.** The installed docs allow extensions to replace it; the actual session extension/configuration was not inspected. Re-test the actual deployment before cutover. |
| Claude Code   | `command -v claude`, `where.exe claude`, and checks for `~/.local/bin/claude*` and the npm global `claude*` found no executable. Operator has not supplied the deployed version or invocation.                                                                    | **Unknown / blocked**; not evidence that Claude Code is absent or incapable. Parent asked Operator for deployment details.                                                                                  |

The Pi [installed MCP documentation](https://github.com/earendil-works/pi-coding-agent/blob/main/docs/mcp.md)
describes built-in stdio, extension replacement, and that SDK sessions require loading the MCP
extension. The test exercised the installed built-in library, not a full Pi interactive session or
any possibly configured replacement. No user MCP configuration was read. Claude Code was not run.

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
- Published `McpServer`, `registerTool`, `serveStdio` (`legacy: 'reject'`), `cacheHints`,
  and `ctx.mcpReq.signal` APIs were exercised below. The default dual-era (`'serve'`) option is
  **not** a tested or approved release strategy. The package declares Node >=20, includes Zod
  `^4.2.0`, and pins core 2.4.0. Node 22.23.5 and 24.15.0 both ran the probe; this is not a test
  of every Node 22+ release. A minimal Zod 4.6.7 schema compiled against the SDK with TypeScript
  5.8.3, `@types/node` 22.13.0, strict NodeNext settings and `skipLibCheck false`. The same object
  schema using Zod 3.25.76 failed overload resolution (`jsonSchema` missing). Thus existing
  Zod 3 object schemas cannot simply be assumed compatible; migration needs Zod 4 work and its own
  tests. The probe did not compile the production application or establish complete API migration.

## Isolated probes

The `.txt` suffix keeps these standalone scripts out of the repository's project-aware lint;
copy them to a disposable directory and remove the suffix. They use only a local synthetic SDK
server and in-memory tools. Each process is isolated; the probe has assertions and timeouts.
No custom server implementation is proposed. The following Bash commands reproduce the exact
package versions (network/npm required); replace `REPO` with the worktree path:

```bash
REPO="/path/to/worktree"
mkdir -p /tmp/issue45-sdk-probe
cd /tmp/issue45-sdk-probe
npm init -y
npm install --ignore-scripts --no-audit --no-fund --save-exact \
  @modelcontextprotocol/server@2.4.0 @modelcontextprotocol/core@2.4.0 \
  @modelcontextprotocol/client@2.4.0 zod@4.6.7 zod3@npm:zod@3.25.76 \
  typescript@5.8.3 @types/node@22.13.0
cp "$REPO/docs/research/mcp-2026-07-28/probe.mjs.txt" probe.mjs
cp "$REPO/docs/research/mcp-2026-07-28/pi-probe.mjs.txt" pi-probe.mjs
cp "$REPO/docs/research/mcp-2026-07-28/compat.mts.txt" compat.mts
node probe.mjs
npx --yes --package=node@22.23.5 node --version
npx --yes --package=node@22.23.5 node probe.mjs
./node_modules/.bin/tsc --noEmit --strict --skipLibCheck false --target ES2023 \
  --module NodeNext --moduleResolution NodeNext compat.mts
cp compat.mts compat-zod3.mts
sed -i "s/from 'zod'/from 'zod3'/" compat-zod3.mts
./node_modules/.bin/tsc --noEmit --strict --skipLibCheck false --target ES2023 \
  --module NodeNext --moduleResolution NodeNext compat-zod3.mts
```

Last command is an **expected failure**. For Pi, pass the installed library entry and the copied
probe's absolute path (these are the paths used on this Windows host; `pi-probe.mjs` needs native
Windows paths when Node runs on Windows):

```bash
node pi-probe.mjs \
  'C:/Users/Motoko/AppData/Roaming/npm/node_modules/@earendil-works/pi-coding-agent/node_modules/@earendil-works/pi-mcp/dist/index.js' \
  'C:/Users/Motoko/AppData/Local/Temp/issue45-sdk-probe/probe.mjs'
```

| Probe                 | Observed result on Node 24.15.0 and 22.23.5, SDK 2.4.0                                                                                                                              |
| --------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Discovery             | Before initialization, advertised 2026-07-28, `complete`, server identity, default `ttlMs: 0` / `private`.                                                                          |
| Direct modern request | A fresh process accepted `tools/list` without initialization; returned `complete`, server identity, and configured `ttlMs: 1234` / `private`.                                       |
| Metadata              | Separate `tools/call` received version, client identity and capabilities through `ctx.mcpReq.envelope` and custom trace metadata through `ctx.mcpReq._meta`; result was `complete`. |
| Unsupported version   | Fresh process rejected `tools/call` for 1900-01-01 with -32022, supported/requested data; the synthetic handler did not start.                                                      |
| Cancellation          | After the synthetic handler announced start, `notifications/cancelled` caused its `ctx.mcpReq.signal` to abort. This is not proof of safe cancellation of a physical write.         |
| EOF                   | Each idle synthetic process exited code 0 after stdin closed, within 5 seconds. This does not test cleanup of an OPC UA connection or other active application handles.             |

Two initial probe failures were harness mistakes, not SDK target failures: using `extra.signal`
instead of `extra.mcpReq.signal` caused a cancellation timeout; assuming unprefixed envelope
property names caused a metadata assertion failure. Both were corrected before the successful
runs. Neither constitutes a production implementation or comprehensive conformance test.

## Follow-up gates

Obtain Claude Code's actual deployed version and test both deployed hosts against the adopted
revision; Pi's tested built-in presently blocks modern-only. Reassess the released SDK and version
at migration time. The next ticket must separately verify tool/resource compatibility, rejection
before dispatch, credentials/stdout handling, and all issue 45 write-safety invariants, including
no automatic retry after uncertain write outcomes. No physical hardware or writes were exercised.
