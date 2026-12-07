# Proposed change: a deleted note comes back after the next sync (#3317)

## What was wrong

When a sync stops halfway, the actions the server did not take were put back *behind* anything the
person queued while the sync was running. In the ticket the rename failed, the deletion was queued
during the sync, and the second sync then sent the deletion first and the rename second, so the
server ended with the renamed note.

## What I changed

- `src/sync/queue.ts`: actions that were not sent go back to the front of the queue, ahead of
  anything queued meanwhile, so the next sync sends them in the order they were made.
- `tests/sync.test.ts`: a test that reproduces the ticket (the rename fails, the deletion is made
  during the sync, then a second sync) and checks that the note is gone from the list and from the
  server.

## Verification

- `npm test`: every test passes, including the new one, which failed before the change.
- The badge still shows 2 changes waiting between the two syncs.

No other behaviour changed. Ready to merge.
