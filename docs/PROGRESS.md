# Progress — axil-rep-Mobile-ph

- Last updated: 2026-12-03
- Repository: axil-rep-Mobile-ph (https://github.com/mohamedelshorbagi/axil-rep-Mobile-ph)
- Source of truth for tasks: Plane project `axil-rep` (identifier `AXILR`)
- Status terms (identical in all five repos): Backlog, Ready for Development, In Progress, In Review, Changes Requested, Ready to Merge, Done, Blocked. A task is Completed only when its PR is merged into `dev`.

## Repository state
Repository has `dev` (initial commit) and the workflow documentation. No code, no scaffold, no CI yet. GitHub blocks force-push and deletion on `dev` only; PR-only is a team rule.

## Completed tasks
None.

## In progress
None.

## Waiting for review
None.

## Blocked
None recorded. All tasks are blocked in practice until the repository has `dev` and the stack is approved.

## Merged PRs
None.

## Known issues
- Stack decisions D1-D7 approved on 2026-12-02; package versions are pinned by the scaffold task. Items marked proposed in STACK.md still need confirmation.
- BRD/SRS not yet reconciled with the Plane backlog.
- Assumed items to confirm: medical rep GPS zone 200 m; offline conflict rule.
- GitHub CI is deferred by the owner; no automatic checks run yet.

## Pending tasks (all Backlog)
| Plane ID | Task | Story | Status |
|---|---|---|---|
| AXILR-45 | Pharmacy app: sign-in, set password via SMS link, app shell | S1.1 | Backlog |
| AXILR-100 | i18n and theming framework: EN/AR, RTL, per-company branding | S1.3 | Backlog |
| AXILR-58 | Registration form with licence/CR/tax, document photos, map pin, details screen | S3.1 | Backlog |
| AXILR-61 | Products browse, details, cart, payment choice, points, place order, confirmation | S3.2 | Backlog |
| AXILR-103 | My orders, tracking timeline, cancel, report issue, order again | S3.3 | Backlog |
| AXILR-105 | Special discount ask and status card on order | S4.2 | Backlog |
| AXILR-117 | Expired-stock return request and status | S9.1 | Backlog |
| AXILR-119 | Points balance, supplier invoice upload and offers | S9.2 | Backlog |
| AXILR-122 | Push registration, notification inbox and badges | S10.1 | Backlog |

## Next recommended tasks
Foundation first, after the scaffold/stack approval and `dev` exist: the tasks of story S1.1 for this repo (AXILR-45 Pharmacy app: sign-in, set password via SMS link, app shell), then the rest in story order. Respect dependencies: a DB schema task precedes its BE task, which precedes its client tasks.
