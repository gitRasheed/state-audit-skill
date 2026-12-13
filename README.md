# State Audit

[State Audit](skills/state-audit/SKILL.md) helps coding agents find explicit and hidden state machines, trace how they can fail and fix one approved machine at a time. A lifecycle can live in a single enum or span a database row, a retry queue and a lease.

## Example: a late reply overwrites a newer result

A profile view starts request A, then request B. B finishes first and displays the right profile. When A finishes, it replaces B’s result.

```ts
async function loadProfile(id: string) {
  const user = await api.getUser(id)
  state = { kind: "ready", user }
}
```

The rule is that only the latest request may update the view. Comparing user IDs would miss two requests for the same profile. Give each attempt its own identity and check it at the write, on both success and failure.

```ts
type ProfileState =
  | { kind: "idle" }
  | { kind: "loading" }
  | { kind: "ready"; user: User }
  | { kind: "error"; message: string }

let state: ProfileState = { kind: "idle" }

async function loadProfile(id: string) {
  const pending = { kind: "loading" } as const
  state = pending
  try {
    const user = await api.getUser(id)
    if (state === pending) state = { kind: "ready", user }
  } catch (error) {
    if (state === pending) state = { kind: "error", message: String(error) }
  }
}
```

Each call creates a fresh `pending` object. Once B starts, A’s object no longer matches. To test the fix, complete B first, then resolve or reject A and check that B’s result stays visible.

## How the audit works

**Pass 1.** The agent leaves product code untouched and writes `STATE_MACHINES.md` or the file you specify. Each machine gets a summary row with its key transition, invariant, evidence and source. Detailed findings show the path from a real entry point, the impact and the smallest plausible fix.

| Evidence | What it establishes |
| --- | --- |
| Traced | A concrete path and schedule can reach the failure. |
| Confirmed | A failing test or script reproduces it. |
| Hypothesis | Part of the path remains uncertain. |
| Inspected | The agent read the code and traced no failure in scope. |
| Checked | A named test or model exercised a specific property within stated bounds and found no violation. |

**Pass 2.** Once you approve a machine, the agent tries to reproduce the failure, tests the affected transitions and makes the smallest fix that restores the invariant. A test that misses the critical ordering leaves the trace open.

On request, the agent can draw the lifecycle or use [Formal Verification](https://github.com/gitRasheed/formal-verification-skill) to check a specific property. It replays model counterexamples against the implementation before reporting a product bug.

## Install and use

```bash
npx skills add https://github.com/gitRasheed/state-audit-skill --skill state-audit -g
```

Add `-a claude-code`, `-a codex`, or `-a antigravity` for a single harness. Invoke with `/state-audit` or `$state-audit`, optionally scoped to a directory:

```text
/state-audit src/checkout
```
