# Suspend Sandboxes and Reuse Snapshots

Suspend a sandbox to continue a task later. To start several independent tasks from the same state, take a snapshot and create a separate sandbox for each task.

## Suspend and start a sandbox

1. Under __Sandboxes__, select __Suspend__ for a running sandbox. To confirm that the state has reached persistent storage, choose __Suspend and wait for persistence__ and let the operation finish.
2. Verify that the sandbox is suspended. Select __Start__ to resume work. If browser access is configured, selecting __Open__ also wakes the sandbox on demand.

## Create a sandbox from a snapshot

1. In the suspended sandbox's actions menu, select __Create snapshot__. Enter a name and submit.
2. Under __Snapshots__, verify that the snapshot is ready.
3. Return to __Sandboxes__, select __Create sandbox__, and choose the original cluster and target Atespace.
4. Choose __Snapshot__ as the startup source. Select a snapshot in the target Atespace or a published snapshot in the same cluster. The new sandbox uses the template associated with the snapshot.
5. Enter a new name, review the outbound policy, and start the sandbox. Verify that the saved state is available.

!!! warning "Check dependencies before deleting a snapshot"

    Sandboxes created from the snapshot that have never been suspended will permanently lose their state if you delete it. Suspend each sandbox you want to keep and wait for persistence to finish before deleting the snapshot.
