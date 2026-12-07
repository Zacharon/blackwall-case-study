# Blackwall: agent authorization, a sanitized case study

Source repo is private. This is a public-safe case study, not the full source.
Designed and directed by me, implemented with AI coding assistants, and verified by tests.

Author: Zachary Hatch.
Snapshot: private repo main as of 2026-12-01.

Full code available on request.

## What this is

I designed and directed implementation of a local agent-authorization
foundation. It lets AI agents act on a system without letting them decide
what they are allowed to do. It runs as a
loopback Node.js service with Cedar as the only policy decision engine, a signed
local evidence ledger, and a scoped MCP endpoint. Everything here runs against
synthetic fixtures. No real money moves and no real workload runs.

This page shows the authorization pattern and the recorded test results. It
leaves out the system around it.

## The problem

An agent that can call tools can also be talked into asking for more than it
should have. Three failures matter most:

1. The agent says who it is, and the server believes it.
2. The agent gets one narrow permission and stretches it to a different action or a different target.
3. The system keeps allowing things when the policy engine or the audit trail is broken.

## Trust boundaries

| Boundary | Rule in the code |
| --- | --- |
| Identity | The server resolves the principal and role from its own credential lookup. The request body cannot carry a principal, role, grant, approval, admission flag or receipt. Extra fields are rejected. |
| Ownership | A principal can only use runtimes it owns. A foreign principal gets NOT_FOUND, not "forbidden". |
| Action and resource | An allow is bound to the exact principal, runtime, action, resource and labels. A read on one resource does not carry over to another action or another resource. |
| Narrowing only | Runtime scope and health gates can veto an allow. They cannot widen what Cedar permits. |
| Model output | A prompt, a tool argument or request metadata cannot approve spending or mint authority. |
| Failure | If the policy engine is not ready, or the evidence ledger is unusable, the answer is deny. A denial with a broken ledger is returned unsigned rather than with an invented receipt. |
| Receipts | A decision receipt is diagnostic. It is not a permit that something else can execute. |

## Architecture

Two diagrams, kept separate on purpose:

- [architecture-target.mmd](architecture-target.mmd) is the existing architecture diagram from the repo, copied as is. It is the target design. Most of the node, guest, gateway and commerce zones are simulated or not connected in the code.
- [architecture-implemented-path.mmd](architecture-implemented-path.mmd) was drawn for this case study from the request hook, the decide route, the MCP route and the test assertions. It shows only the path that exists today.

```mermaid
flowchart LR
  C["Client: bearer token or browser session"] --> H["Host and Origin allow-list"]
  H --> B["Server looks up the bearer (or cookie session + CSRF)"]
  B --> E{"Token known and not expired?"}
  E -- no --> X1["401 AUTHENTICATION_REQUIRED"]
  E -- yes --> I["Server freezes identity: principal + role"]
  I --> R{"Route"}
  R -- "POST /v1/runtimes/:id/decide" --> O{"Role is operator?"}
  O -- no --> X2["403 OPERATOR_REQUIRED"]
  O -- yes --> S["Strict schema: action, resource, labels only"]
  S -- "extra field" --> X3["400 INVALID_INPUT"]
  S --> D["kernel.decide(principal, runtimeId, action, labels, resource)"]
  D --> Q["Outcomes seen in tests: NOT_FOUND, RESOURCE_NOT_GRANTED,<br/>CEDAR_DEFAULT_DENY, AUTHORIZATION_UNAVAILABLE,<br/>EVIDENCE_UNAVAILABLE, INVALID_AUTHORIZATION_REQUEST,<br/>or allow with a signed local receipt"]
  R -- "POST /mcp" --> M1["Revalidate bearer again"]
  M1 --> M2["kernel.authorizeMcp(principal, role, method, target)"]
  M2 --> M3["Signed MCP_REQUEST_AUTHORIZATION event"]
  M3 --> M4{"Allowed?"}
  M4 -- no --> X4["403 or 503 with evidence event id"]
  M4 -- yes --> M5["Per-request MCP server bound to the real identity"]
  M5 --> M6["Tool guard: revalidate + authorizeMcp again"]
  M6 --> M7["Tool runs, signed MCP_TOOL_COMPLETED event"]
```

## Implementation excerpts

Trimmed and reformatted. Each is a few lines from a larger file.

### 1. The Cedar decision

The only allow rule for runtime actions is bounded, local, read-only work. Everything else falls to Cedar's default deny.

```cedar
// The only ALLOW rule is bounded, local read-only work.
permit (
  principal is Blackwall::Principal,
  action == Blackwall::Action::"read",
  resource == Blackwall::Tool::"local-summary"
)
when {
  principal.org == resource.org &&
  context.leaseState != "FROZEN" &&
  context.identityFresh &&
  context.policyReady
};
// Default deny for sends, writes, purchases, and unknown tools.
```

A test also pins a subtle case: Cedar can return `allow` while reporting an
evaluation error. The MCP check treats that as a deny and records it
(test `raw Cedar Allow with diagnostic error still denies MCP and records denial`).

### 2. Principal and resource binding

The principal comes from the server-side identity. The body is a strict schema, so a client cannot add a principal or an approval.

```js
// src/app.js (route, reformatted)
app.post('/v1/runtimes/:id/decide', request => {
  operator(request);                       // role check from server identity
  const b = z.object({
    action:   z.enum(['read', 'write', 'send', 'purchase']),
    resource: z.string().regex(/^[a-z][a-z0-9-]{0,79}$/),
    labels:   z.array(z.enum(['P', 'U', 'E'])).max(3)
  }).strict().parse(request.body);         // unknown keys are an error
  return kernel.decide(request.identity.principal, id.parse(request.params.id),
                       b.action, b.labels, { resource: b.resource });
});
```

What the result is bound to, as asserted in `test/authorization.test.js`:

```js
assert.deepEqual(decision.binding, {
  principal: owner, runtimeId: r.id, action: 'read',
  resource: 'local-summary', labels: []
});
assert.equal(decision.bindingHash, digest(decision.binding));
```

### 3. The MCP recheck

Authorization is repeated at the endpoint and again inside each tool call. The in-memory credential and its expiry are checked again each time, so an expired token stops working mid-session (asserted in the MCP tests).

```js
// src/mcp.js (tool guard, trimmed)
const guard = (method, target) => {
  if (!revalidate()) throw new Fault('AUTHENTICATION_REQUIRED', 401);
  const decision = kernel.authorizeMcp(owner, identity.role, method, target);
  if (!decision.allowed) throw new Fault(decision.reason, 403);
  return decision;
};
// No user-supplied principal, role, tier, code or identity claims are trusted.
```

```js
// src/mcp.js (endpoint, trimmed)
if (!request.revalidateMcpIdentity()) throw new Fault('AUTHENTICATION_REQUIRED', 401);
const decision = kernel.authorizeMcp(identity.principal, identity.role, b.method, target);
// signed MCP_REQUEST_AUTHORIZATION event is written before the allow/deny reply
```

The MCP surface exposes six bounded tools (catalog and quote aliases, catalog,
get_quote, create_purchase_intent, query_ledger), four resources and one
resource template. It has no tool for running code, provisioning machines,
settling payment, minting authority or brokering credentials, and a test asserts
that calls to those names fail.

## Tests and recorded results

Short version. Full table with citations: [TEST-MATRIX.md](TEST-MATRIX.md).

| Denial case | Recorded result in the repo |
| --- | --- |
| Foreign ownership | Recorded: unit, HTTP and MCP tests pass in the saved full runs. A native Codex client run also recorded a foreign-fixture query returning an error with NOT_FOUND. |
| Action substitution | Recorded: read cannot become write, send, purchase or an unknown action; a read on one resource cannot reach another resource. |
| Policy outage | Recorded for an in-process outage flag and a stale policy signature. Not recorded for a real separate policy server outage. |
| Invalid authority claims | Recorded: client-supplied identity, role, approval, admission and receipt fields rejected over HTTP and MCP. |
| Corrupt evidence | Recorded: a corrupt ledger denies with no invented receipt; mutation and truncation are detected. |

A pre-skip Linux run on commit e13948d5fd4cf1456ca39d3c3a956bf35169eb9b,
2026-12-05, Node v24.22.1, recorded 197 tests, 191 pass, 6 fail. The six
failures were Windows path-identity tests in
protected-control-plane-boundary.test.js, not the authorization denial
cases. All five denial cases passed in that run.

Those six tests now skip when process.platform is not win32 (private-repo
commit 6f09ca2bda9f30c1ac2eb64e0ff7eb6666cda951, 2026-12-07). A local Linux
verify on that commit, Node v24.22.1, recorded 197 tests, 191 pass, 6
skipped, 0 fail. Private-repo CI on the same commit also passed with the
same counts (2026-12-07, America/New_York). The secret scan on that push
also passed.

Earlier saved logs, from older commits: a 102 of 102 pass run (packet dated
2026-10-12), a later run with 163 passing lines and no failing lines in the
readable part (packet dated 2026-11-01), and a 74 of 74 pass run from the
native client acceptance (2026-10-08). Tests use synthetic fixtures and a
fixed clock.

## Not yet done

Stated plainly, because this is a foundation and not a product:

- Native acceptance used a development bearer credential, which is being rotated.
- No SPIFFE or SPIRE. Workload identity strings in the code are examples, not attested identities. The MCP gate output says "SPIRE NOT CONNECTED".
- No credential revocation is implemented or proven.
- No model-driven workflow. The native acceptance made no model turn. UI display acceptance was not run.
- No production containment. The runtime provider is simulated and executes no workload. A real microVM run was not performed. Production is marked blocked.
- No egress gateway and no downstream credential proxy. Both are marked not connected.
- Evidence is a locally signed chain with generated keys. It is not an independently witnessed log, and the policy signatures are not independent human approvals.
- Lease and health signals share one process. There is no distributed observer authentication.
- Native acceptance covered one client (Codex) only. Other MCP clients were not run. The negotiated MCP revision for the native run is recorded as unknown.
- A positive purchase-intent path was not run natively, and prompt retrieval was not run natively.
- A workflow that runs npm run verify on push and pull requests is in the private repo. The first CI run (2026-12-05) failed with six Windows path-identity tests. Those tests now skip when process.platform is not win32 (commit 6f09ca2, 2026-12-07). A later CI run on 2026-12-07 (America/New_York) passed: 197 tests, 191 pass, 6 skipped, 0 fail. The secret scan on that push also passed. Product code was not changed. CI URLs for the private repo are available on request.
- Payments are fixtures. Real payment rails are not connected.
- The earlier host probe was Windows-only. The 2026-12-05 verify ran on Linux; no KVM isolation test was performed.

## Safe to share, and not shared

Shared: the pattern, short trimmed excerpts, test names, recorded outcomes.
Not shared: core decision logic, the signing and ledger code, commerce and
payment internals, provider internals, keys, credentials, local paths, event
and quote identifiers, and anything from the evidence packets that carries them.

Full code available on request.
