# Sandbox (SandDock)

SandDock provides isolated environments for AI agents to run code. For example, you can give each test run its own sandbox and restrict outbound access to the package repositories it needs. Suspend the sandbox to continue debugging later, or save a snapshot so other tasks can start from the same state.

## Get started

- **Platform administrators** can [install SandDock](install.md) and verify that the platform discovers the target clusters and worker pools.
- **First-time users** can [create a sandbox from a template](quickstart.md) and configure outbound access.
- To reuse an environment, [suspend the sandbox and take a snapshot](snapshots.md).

## How resources fit together

SandDock runs in the global cluster and discovers member clusters through Container Management (Kpanda).
Each member cluster runs Agent Substrate to schedule sandboxes, execute workloads, and store state.
If the global cluster also hosts sandboxes, install the runtime there as well.

| Resource | Purpose |
| --- | --- |
| Worker pool | Supplies compute capacity for sandboxes. |
| Atespace | Controls access to sandboxes, templates, and snapshots. Sandboxes in different Atespaces can share a worker. |
| Template | Defines the image, command, and resources for repeatable launches. |
| Snapshot | Captures a suspended sandbox's state so multiple sandboxes can start at the same point. |
