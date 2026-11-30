# Training Ground spec: expense approvals

A small expense-approval system, sized for one person in two weeks. It exists to give pstack workflows real stateful logic, multi-file changes, a drivable surface, CI, and a PR flow to work on. Its scope grows by exercise: build only what the current task asks for.

## Stack

- TypeScript (strict), Node 20+, pnpm.
- Tests with Vitest. Typecheck with `tsc --noEmit`.
- Storage: one JSON file per data directory, written atomically.
- CI: GitHub Actions running install, typecheck, and tests on every PR.

## Domain

An **Expense Request** is a claim by a **Submitter** for an amount of money, in integer cents, with a description.

Lifecycle:

```
Draft ──submit──▶ Submitted ──approve──▶ Approved ──pay──▶ Paid
  ▲                  │  │
  └────withdraw──────┘  └──reject──▶ Rejected
```

Rules:

1. Only the Submitter can submit or withdraw their own request. Withdraw returns it to Draft.
2. An **Approver** can never approve or reject their own request.
3. Requests at or above 100000 cents need approvals from two distinct Approvers before they reach Approved. Below that, one approval suffices.
4. A rejection by any Approver ends the request, even if it already holds one approval.
5. Only Approved requests can be paid. Paid and Rejected are final.
6. Every command is safe to retry: repeating a command that already took effect leaves the same end state and reports it, rather than failing or applying twice.
7. Every state change appends an entry to the request's history: who, what, when.

## Surfaces

- **CLI** (`expense`): `create`, `submit`, `withdraw`, `approve`, `reject`, `pay`, `show`, `list` (filter by state and by person). The acting person is passed as `--as <name>`.
- **Web** (later exercise, not the skeleton): a page listing requests with an approve/reject action.

## Skeleton scope (first exercise)

The domain model and lifecycle, JSON storage, the full CLI, tests for every rule above, and CI. No web surface.
