# State Audit

[State Audit](skills/state-audit/SKILL.md) finds explicit and hidden state machines in a codebase, traces how retries and concurrent actors can break them, and documents reachable failures before changing any code.

It runs in two passes. Pass 1 leaves product code untouched and writes `STATE_MACHINES.md` with each machine's transitions, invariants, and evidence level. Pass 2 reproduces and fixes one approved machine at a time.

## What State Audit catches

A background worker claims a job with a 30-second lease, runs it, and saves the result. There is no state enum anywhere in the file.

```ts
async function runJob(job: Job) {
  const output = await process(job)
  await db.saveResult(job.id, output)
}
```

State Audit traces the implicit lifecycle across the queue, the lease timer, and the database row.

| Time | Worker A | Worker B | Database row |
| --- | --- | --- | --- |
| `t = 0s` | Claims job 42 (lease `L1`, 30s) | | `running`, lease `L1` |
| `t = 31s` | Stalled in `process()` | Lease expires; claims job 42 (`L2`) | `running`, lease `L2` |
| `t = 35s` | | Finishes; saves result `B` | `done`, result `B` |
| `t = 38s` | Wakes up; calls `saveResult(42, A)` | | `done`, result `A` (corrupted) |

Checking `status === "running"` in memory before calling `saveResult` still fails, because the lease can expire between the check and the write.

The smallest fix binds the write to the lease token atomically at the database boundary.

```sql
UPDATE jobs
SET status = 'done', output = $1
WHERE id = $2 AND status = 'running' AND lease_token = $3
```

Worker A's late write now updates zero rows and leaves Worker B's result intact. In Pass 2, the skill writes a test that forces this exact interleaving (Worker B completes before Worker A writes) before editing the query.

## Install

```bash
npx skills add https://github.com/gitRasheed/state-audit-skill --skill state-audit -g
```
