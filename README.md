# fw-requests (skeleton, phase 2)

Inbox for **proposed** connectivity (policy) requests from application teams and ServiceNow catalog items. Not authoritative: approved intent is promoted to `fw-intent-config` by the pipeline bot.

Not used in the phase 1 platform lab. The structure is in place so that access control and CODEOWNERS can be shown.

| Path | Holds |
| --- | --- |
| `apps/<app-id>/app.yml` | application record (CMDB app ID, owners) |
| `apps/<app-id>/requests/<date>-<name>.yml` | add / modify / remove flow requests |
| `apps/<app-id>/approved-flows.yml` | read-only view published by the bot |
| `schemas/` | request schema (to be defined in phase 2) |
