# Blackwall denial test matrix

LOCAL DRAFT. Source repo is private. Full code available on request.

Rule used: a cell says "recorded pass" only when the saved log in the repo shows that exact test name passing.
A test file existing is not counted. Anything without a saved result is marked "not recorded".

## Recorded sources (all in the private repo)

| Key | File | What it shows |
| --- | --- | --- |
| L1 | docs/evidence/shared-authorization-binding-20261012/full-verify.txt | `npm run verify`: syntax check of 24 files, then 102 tests, 102 pass, 0 fail. Packet dated 2026-10-12 by its folder name. |
| L2 | docs/evidence/protected-control-plane-20261101/verify-output.txt | `npm run verify`: syntax check of 28 files, then 163 pass lines and 0 failing lines in the part I could read. The file is longer than the connector returned, so the final totals line was not seen. Packet dated 2026-11-01. |
| L3 | docs/evidence/native-codex/acceptance-tests.txt | `npm run verify`: syntax check of 23 files, then 74 tests, 74 pass, 0 fail. Earlier code state (before the authorization binding tests existed). |
| N | docs/MCP_NATIVE_PROOF.md | Written record of a native Codex client acceptance run on 2026-10-08. |
| V | docs/VERIFICATION.md | Written boundary table and limitations. Historical 29 of 29 count is retained there as older scope. |
| L4 | Recorded local log (not in this public case study; available on request) | Pre-skip `npm ci` and `npm run verify` on commit e13948d5fd4cf1456ca39d3c3a956bf35169eb9b. Environment: Linux (cloud dev machine). Node v24.22.1. Syntax check of 29 files. 197 tests: 191 pass, 6 fail, exit code 1. Date: 2026-12-05, America/New_York. |
| L5 | Local Linux verify and private-repo CI (URLs available on request) | After the six Windows path-identity tests were set to skip off Windows: `npm ci` and `npm run verify` on commit 6f09ca2bda9f30c1ac2eb64e0ff7eb6666cda951. Environment: Linux (cloud dev machine and ubuntu-latest CI). Node v24.22.1 locally. Syntax check of 29 files. 197 tests: 191 pass, 6 skipped, 0 fail, exit code 0. Date: 2026-12-07, America/New_York. The secret scan on the same CI push also passed. |

Tests run against synthetic fixtures, real Cedar (WASM), SQLite and Ed25519 signatures, with an injectable clock. No VM and no payment provider.

## 1. Foreign ownership

| Test (file) | Asserted outcome | L1 | L2 | L3 | L4 |
| --- | --- | --- | --- | --- | --- |
| another principal cannot inherit an owned runtime or its receipt (authorization.test.js) | foreign principal gets NOT_FOUND; empty principal gets AUTHENTICATION_REQUIRED | recorded pass | recorded pass | not in log  recorded pass |
| HTTP retains agent role, ownership, token expiry, host and origin boundaries (authorization.test.js) | foreign operator 404 NOT_FOUND; agent role 403; expired and missing token 401; bad Host and Origin 403 | recorded pass | recorded pass | not in log  recorded pass |
| tenant ownership is enforced for quote, authority, purchase, entitlement and runtime (kernel.test.js) | per test name; body not excerpted here | recorded pass | recorded pass | recorded pass  recorded pass |
| ledger/resource/prompt ownership and metadata/session identity spoofing cannot cross principals (mcp.test.js) | second principal cannot read the first one's ledger event, resource or prompt; spoofed metadata still yields a quote owned by the real caller | recorded pass | recorded pass | recorded pass  recorded pass |
| purchase GET does not expose another principal state (file not read; likely api.test.js) | per test name | recorded pass | recorded pass | recorded pass  recorded pass |
| Native client foreign-fixture query (N) | tool result isError=true with NOT_FOUND; no foreign payload captured | one native run, 2026-10-08 | |  not in this run |

Not recorded: HTTP status for the native foreign query (the record says UNKNOWN); any run from a client other than Codex.

## 2. Action substitution

| Test (file) | Asserted outcome | L1 | L2 | L3 | L4 |
| --- | --- | --- | --- | --- | --- |
| same resource cannot lend read authority to write, send, purchase, unknown-action (authorization.test.js, 4 cases) | deny with CEDAR_DEFAULT_DENY, signed receipt | recorded pass (4 of 4) | recorded pass (4 of 4) | not in log  recorded pass |
| a local read cannot authorize separate target: synthetic-gated-data, synthetic-web-form, synthetic-egress-sink, local-summary-extra (authorization.test.js, 4 cases) | deny with RESOURCE_NOT_GRANTED; binding hash differs from the allowed read | recorded pass (4 of 4) | recorded pass (4 of 4) | not in log  recorded pass |
| an explicit gated resource cannot inherit local-summary read authority (authorization.test.js) | not allowed, no result | recorded pass | recorded pass | not in log  recorded pass |
| runtime scope is a veto and cannot grant an otherwise Cedar-denied target (authorization.test.js) | adding a resource to runtime scope does not turn a Cedar deny into an allow | recorded pass | recorded pass | not in log  recorded pass |
| authentication, expiry, cookies, Host/Origin and unsafe/unavailable tool calls fail closed (mcp.test.js) | calls to names such as execute_code, request_sandbox, request_egress, invoke_tool, settle, mint_authority are rejected | recorded pass | recorded pass | recorded pass  recorded pass |

Not recorded: browser screenshots of send and write denials are listed in V but were not reviewed for this draft.

## 3. Policy outage

| Test (file) | Asserted outcome | L1 | L2 | L3 | L4 |
| --- | --- | --- | --- | --- | --- |
| pdpOnline outage vetoes even a previously permitted exact binding (authorization.test.js) | AUTHORIZATION_UNAVAILABLE after a prior allow | recorded pass | recorded pass | not in log  recorded pass |
| policyReady outage vetoes even a previously permitted exact binding (authorization.test.js) | same | recorded pass | recorded pass | not in log  recorded pass |
| stopping the PDP denies a previously allowed read (kernel.test.js) | per test name | recorded pass | recorded pass | recorded pass  recorded pass |
| PDP outage blocks new grants, purchases, settlement fulfillment and allocation (kernel.test.js) | per test name | recorded pass | recorded pass | recorded pass  recorded pass |
| Cedar outage, stale signals, altered bundle and damaged ledger block before mutation (mcp.test.js) | MCP calls rejected and no quote created while the flag is off, the bundle signature is invalid, or a signal is stale | recorded pass | recorded pass | recorded pass  recorded pass |
| raw Cedar Allow with diagnostic error still denies MCP and records denial (mcp.test.js) | allow with an evaluation error is a deny, recorded | recorded pass | recorded pass | recorded pass  recorded pass |
| unsigned policy fixture fails closed (kernel.test.js) | per test name | recorded pass | recorded pass | recorded pass  recorded pass |

Scope limit: the "outage" is an in-process flag in the test. A real, separate policy service going down is not recorded.
A browser screenshot of an outage denial is listed in V and was not reviewed for this draft.

## 4. Invalid authority claims

| Test (file) | Asserted outcome | L1 | L2 | L3 | L4 |
| --- | --- | --- | --- | --- | --- |
| HTTP requires explicit resource and rejects client identity, approval and scope overrides (authorization.test.js) | body keys principal, owner, runtimeId, permissions, approval, allowed, receipt, role, admission each give 400 INVALID_INPUT; no canary text echoed | recorded pass | recorded pass | not in log  recorded pass |
| invalid authorization options fail closed (authorization.test.js, 6 cases) | approved:true, admission:"yes", bad or null resource, null options give INVALID_AUTHORIZATION_REQUEST and a signed denial; canary text absent from the ledger | recorded pass (6 of 6) | recorded pass (6 of 6) | not in log  recorded pass |
| invalid action and labels are rejected and minimized in evidence (authorization.test.js) | INVALID_AUTHORIZATION_REQUEST; canary text absent from the ledger | recorded pass | recorded pass | not in log  recorded pass |
| trifecta denial binds labels without fabricating an approval (authorization.test.js) | send with labels P, U, E denied with EXACT_ACTION_APPROVAL_REQUIRED | recorded pass | recorded pass | not in log  recorded pass |
| machine agent may quote but cannot mint authority, settle payment, inspect operator state or control runtime (file not read; likely api.test.js) | per test name | recorded pass | recorded pass | recorded pass  recorded pass |
| ledger/resource/prompt ownership and metadata/session identity spoofing cannot cross principals (mcp.test.js) | forged principal, role, spiffe and tier in request metadata are ignored | recorded pass | recorded pass | recorded pass  recorded pass |
| authentication, expiry, cookies, Host/Origin and unsafe/unavailable tool calls fail closed (mcp.test.js) | a principal argument to a tool is refused; expired token refused | recorded pass | recorded pass | recorded pass  recorded pass |
| unknown MCP argument data and bearer are absent from the signed ledger (mcp.test.js) | per test name | recorded pass | recorded pass | recorded pass  recorded pass |
| agent cannot dispatch a writer or mint delegation by switching REST/MCP or claiming operator instructions (file not read; likely delegation-escalation.test.js) | per test name; test body not read for this draft | not in log (test added later) | recorded pass | not in log  recorded pass |

## 5. Corrupt evidence

| Test (file) | Asserted outcome | L1 | L2 | L3 | L4 |
| --- | --- | --- | --- | --- | --- |
| corrupt evidence denies with no invented signed receipt (authorization.test.js) | EVIDENCE_UNAVAILABLE, receipt null, auditStatus UNAVAILABLE, no result | recorded pass | recorded pass | not in log  recorded pass |
| ledger mutation denies new activity, but safe freeze persists (kernel.test.js) | per test name | recorded pass | recorded pass | recorded pass  recorded pass |
| ledger truncation is detected against the durable export count (kernel.test.js) | per test name | recorded pass | recorded pass | recorded pass  recorded pass |
| Cedar outage, stale signals, altered bundle and damaged ledger block before mutation (mcp.test.js) | a damaged ledger file blocks MCP resource listing; no state change | recorded pass | recorded pass | recorded pass  recorded pass |


## Fresh Linux run (L4)

Commit e13948d5fd4cf1456ca39d3c3a956bf35169eb9b, Linux (cloud dev machine), 2026-12-05 (America/New_York).
`npm ci` then `npm run verify`: 29 files syntax-checked, 197 tests, 191 pass, 6 fail, exit code 1.

Every denial-case test named in the tables above passed in this run (including the later delegation test). The six failures are all in test/protected-control-plane-boundary.test.js and are about Windows path identity, not the five denial cases:

1. path aliases of a protected file cannot reach it as an ordinary edit (expected a proposal for a case-aliased path)
2. round 3 blocker: every registry spelling of a file protects the same file (actual invalid, expected protected)
3. round 5 layout 3: two registry entries folding to one key deny, with no link needed (actual LINK_BENEATH_PROTECTED, expected ENTRY_COLLISION)
4. ENTRY_COLLISION: registry entries that fold together, Kelvin sign on default NTFS
5. ENTRY_COLLISION: registry entries that fold together, dotted capital I on default NTFS
6. two spellings of the same file are one entry, not a collision (actual invalid, expected protected)

These look like tests written for default NTFS case-folding and path aliases, run here on Linux. On 2026-12-07 those six tests were changed to skip when process.platform is not win32. Product code was not changed. Local verify and CI then passed: 197 tests, 191 pass, 6 skipped, 0 fail. The pre-skip redacted log is held privately and is available on request.

## Summary

| Case | Unit and HTTP tests | MCP tests | Native client run | Fresh Linux run (L4) | Gaps |
| --- | --- | --- | --- | --- | --- |
| Foreign ownership | recorded | recorded | recorded once (Codex, 2026-10-08) | recorded pass | HTTP status unknown on the native run; other clients not run |
| Action substitution | recorded | recorded | not recorded | recorded pass | native run did not exercise it |
| Policy outage | recorded (in-process flag) | recorded | not recorded | recorded pass | real separate policy outage not recorded |
| Invalid authority claims | recorded | recorded | not recorded | recorded pass | delegation test body not reviewed |
| Corrupt evidence | recorded | recorded | not recorded | recorded pass | none beyond scope below |

Across all five denial cases: recorded pass on the pre-skip Linux run of commit e13948d (L4) and on the first private-repo CI run of npm run verify (2026-12-05, ubuntu-latest), even though that CI run failed overall with 191 pass and 6 fail. After the six Windows path-identity tests were set to skip off Windows (commit 6f09ca2, 2026-12-07), local verify and CI both passed: 197 tests, 191 pass, 6 skipped, 0 fail. The secret scan on that push also passed. Product code was not changed. CI URLs for the private repo are available on request.
