---
name: scheduled-delivery-reconciliation
description: Reconcile scheduled delivery state
---

# Reconcile scheduled delivery state

## Treat scheduler success as a claim, not proof

- Read the scheduler or worker result and name the exact run, job, and scheduled time it claims to have completed.

- Open the user-visible destination and check whether the expected item is actually present for that scheduled time.

- Keep the run marked as unverified until the destination check confirms delivery.

- Record the run id, the scheduled time, and what the destination showed.

## Mark delivered only after the destination confirms it

- Set a delivered or dedup marker only after you see the item in the destination.

- Never let a scheduler success alone flip a dedup marker to delivered.

- If the marker is already set but the item is missing, correct the marker back to the true state before the next run.

- Write the correction in the same state record the scheduler reads, so the next run does not skip the missed period.

## Backfill a missed period without duplicating it

- List the scheduled periods that have no destination item and no valid delivered marker.

- Publish or restore each missing period once, then verify it in the destination.

- Check the destination again before any retry, because the first attempt may have delivered late.

- Report each period as backfilled only after the destination shows it, and keep the run id for the correction.


## Alternatives for better results

- Add a destination check to the scheduled job definition when the same delivery repeats, so the worker verifies before it exits.

- Keep one state record per scheduled period with the run id, destination evidence, and marker history, so a later audit can see what was skipped and why.

- Prefer the destination listing or search over a worker log when they disagree, because logs can report success while delivery failed.
