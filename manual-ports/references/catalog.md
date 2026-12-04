# Prefix ownership and reservations

This catalog owns cross-project prefix assignments, standing reservations, and exceptions. Read applied service ports from each repository's startup configuration. A registered prefix does not mean its services have been migrated.

## Projects

Match the project by its `origin` remote, since worktrees live outside these paths. Paths are relative to the user's Developer directory.

| Prefix | Repository |
| --- | --- |
| 51 | github.com/DesignThen/game-stamps |
| 52 | github.com/DesignThen/wisdecks |
| 53 | github.com/DesignThen/the-board-brains |
| 54 | github.com/DesignThen/spoons |
| 55 | github.com/OllieJT/career |
| 56 | github.com/DesignThen/stenly |

Keep each prefix unique across projects. Add new owners here when allocating a prefix; the convention does not prescribe allocation order.

## Reserved ports

| Port | Reason |
| --- | --- |
| 5000, 7000 | macOS AirPlay Receiver; skip Vite slot 0 for prefixes 50 and 70 |
| 5037 | Android Debug Bridge; skip custom HTTP slot 7 for prefix 50 |
| 5201 | iperf3 default; Wisdecks' Vite slot 1 is skipped |
| 5432 | PostgreSQL default; skip Spoons' custom HTTP slot 2 |
| 5554–5555 | Android emulator; skip these in Career's block |

These are standing skips. Inspect current listeners before using other ports; the list is not an exhaustive inventory of software defaults.

## Exceptions

- **Career / Chapters:** its existing `--built` mode shares the chosen development port. It uses the same launcher, not a separate Vite preview command.

- **Stenly / desktop debugging:** Electron's Chrome DevTools Protocol (5650) and standalone React DevTools (5651) sit in the unallocated 50–59 band, since the scheme has no type for debugging listeners. Dev-only.

Record future exceptions with the service, departure from the scheme, and reason. A temporary override leaves this catalog unchanged.
