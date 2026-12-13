---
name: state-audit
description: "Audit explicit and implicit state machines, trace lifecycle and concurrency bugs across retries, and document reachable failures. Use for /state-audit or to find hidden state machines. Audit first. Fix one approved machine per change."
---

# State Audit

## Pass 1. Audit

Leave product code untouched. Write one `STATE_MACHINES.md` or the requested file. Keep new reports untracked. Update existing reports in place to reflect current behavior. Omit change logs.

### Find the machines

Include a lifecycle when its history constrains the next action, resource ownership, ordering or recovery. One enum with one writer can still allow an illegal transition.

Trace lifecycles spread across timestamps, errors, queues, files and leases. Look for competing writers, state crossing process, network or privilege boundaries, and work ordered by callbacks, timers or retries. For a write after `await`, ask what could invalidate the result while the caller waits.

Skip static snapshots, derived values and independent toggles with no lifecycle. Check each axis separately. All four combinations of pinned and archived can be legal even if unarchiving is forbidden. A documented limit excludes only the behavior it covers. An empty inventory is valid.

### Trace transitions

Follow real reads and writes from entry points. Check database constraints and conditional writes, upstream parsers, ownership and cleanup, and storage commit markers before reporting a missing guard. Check each relevant path, including alternate callers and bindings.

Before trusting a guard, trace what changes or resets its value. Can a stale operation still satisfy the check? What can change between the check and its effect?

Trace retries and fallbacks as new requests. Can an earlier operation finish last and overwrite a newer result?

When independent events have offsetting effects, check partial combinations. The worst case may occur when only some events happen.

- **Timeouts and cleanup.** After the caller returns, what can still produce an effect? Who stops it? Check for orphaned processes, inherited handles blocking EOF and failed cleanup that skips later steps.
- **Progress.** Can a crash, cancellation, lease expiry or restart leave a state with no exit? Can a lock prevent the consumer from draining a full queue?
- **Partial effects.** Can one operation fail after changing only part of the state? What will the next reader or retry see? Trace failures between a local write and an external effect. Check for duplicate delivery, writes by expired owners and cached errors that survive retries.
- **Mixed versions.** Can a reader mix two snapshots by resolving `current` separately for each file? Check for stale references after ancestor deletion and incompatible states during rolling deployments.
- **Skipped checks.** Look for bypasses through other entry points and rejection checks that accept missing values, `NaN` or failed probes.
- **Event order.** Check repeated input, focus changes, inconsistent updates within a tick and terminal conditions that hold before loading or spawning.

### Evidence and risk

Cite `symbol (path)` and use one evidence label per claim. Use line numbers only in untracked snapshots.

- **Traced.** Give a path from a real entry point, including configuration and the schedule that makes the failure possible. Explain overlap or show the order on a single executor.
- **Confirmed.** A failing test or script reproduces the defect.
- **Hypothesis.** The path is incomplete or crosses an unexamined boundary. Keep it unranked.
- **Inspected.** Read within scope with no failure traced. This leaves untested schedules open.
- **Checked.** A named test or model exercised the property without finding a violation. State the entry point and bounds. A reducer test cannot establish that callers use it correctly. For guards, verify that an invalid input or transition is actually rejected for the intended reason.

For traced and confirmed findings, rate impact (High, Medium, Low) and likelihood (Common, Edge, Extreme). Explain the harm and trigger. Distinguish irreversible loss from recoverable failures and cosmetic glitches.

### Report

1. State scope and revision. Give short reasons for exclusions. Group repeated patterns.
2. Use one row per machine. Show its key transition, invariant, evidence, source and any risk. For unresolved interactions, include a concrete untested schedule or input combination beside the relevant machine.
3. For traced or confirmed defects, include the invariant, external state, failure path, exits and smallest plausible fix. Map transitions as `from | trigger | actor | guard | to | effects | symbol (path)`.
4. List hypotheses separately. Recommend up to three next steps by impact and likelihood.

Stop after the audit unless the user has approved a machine to check or fix.

## Pass 2. Reproduce and fix

- Fix one approved machine per change. Start with one representative of a repeated pattern. Use existing test and state-machine dependencies.
- Try to reproduce the violation through a real entry point before editing. Verify the critical ordering at the write or the partial effect at the point of failure. If the host or test cannot trigger it, keep `Traced` and record the limitation. If the trigger occurred without the predicted failure, revisit the trace and downgrade or withdraw unsupported claims.
- Test the affected transitions and illegal combinations. Prefer the smallest fix that restores the invariant. Consider a guard or conditional write, removing redundant state, representing exclusive states as a union, or centralizing transitions. Keep resource handles with their owner. When a write and an external effect can fail independently, consider an outbox or idempotent recovery.
- Preserve public APIs, ordering and errors unless the user approves a change. For a behavior change, give the smallest input that exposes it. Keep the finding open for any callers or failure modes still exposed.

## Diagrams and formal checks

On request, show the intended lifecycle and overlay traced failures. Use sequence diagrams for interleavings. For formal checks, use `formal-verification` when available and replay model counterexamples against the implementation before reporting a product bug.
