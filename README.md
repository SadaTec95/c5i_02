# PipelineFlow

A minimal kanban board built with Next.js 15 (App Router) and TypeScript. Each card
is a case moving through a four-stage pipeline. The code uses generic "issue" naming;
see [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for the mapping.

> **Training framing:** cards stand in for loan or claims cases and are treated as
> regulated data for this exercise. Read [CLAUDE.md](CLAUDE.md) before making changes.

## Requirements

- Node.js 18.18 or newer (the minimum in Next.js 15's `engines` field)
- npm (the repo ships `package-lock.json`)

## Getting started

```bash
npm install
npm run dev
```

Open http://localhost:3000. The board starts with three seeded cases.

## Scripts

| Command             | What it does                          |
|---------------------|----------------------------------------|
| `npm run dev`       | Dev server with hot reload             |
| `npm run build`     | Production build                       |
| `npm run start`     | Serve the production build             |
| `npm run typecheck` | `tsc --noEmit` (strict mode)           |

There is no test runner yet. See CLAUDE.md for the expectation when one is needed.

## Pipeline statuses

| Key           | Label       | Meaning in the training framing |
|---------------|-------------|----------------------------------|
| `backlog`     | Backlog     | Submitted                        |
| `todo`        | Todo        | Document Review                  |
| `in_progress` | In Progress | Underwriting                     |
| `done`        | Done        | Decisioned                       |

`STATUSES` in `lib/types.ts` is the single source of truth. Only these four keys are
valid. **The server does not yet enforce this** (see Known limitations).

## Project layout

```
app/
  layout.tsx, page.tsx, globals.css
  api/issues/route.ts                    list, create
  api/issues/[id]/route.ts               get, update, delete
  api/columns/[status]/reorder/route.ts  reorder within or between columns
components/
  Board.tsx, Column.tsx, IssueCard.tsx   client-side board and drag and drop
lib/
  types.ts    Status, Issue, STATUSES
  store.ts    in-memory store (Map), shared across dev hot reloads
docs/
  ARCHITECTURE.md
```

## Architecture

```mermaid
flowchart LR
  subgraph Browser
    Page["app/page.tsx"] --> Board["Board.tsx<br/>state, add form, drag handlers"]
    Board --> Column["Column.tsx<br/>droppable + sortable list"]
    Column --> Card["IssueCard.tsx<br/>draggable card, status select"]
  end
  Board -- "fetch JSON" --> Routes
  subgraph Server["Next.js route handlers"]
    Routes["app/api/issues/**<br/>app/api/columns/[status]/reorder"]
  end
  Routes --> Store["lib/store.ts<br/>in-memory Map&lt;id, Issue&gt;"]
  Types["lib/types.ts<br/>STATUSES, Status, Issue"] -.-> Board
  Types -.-> Routes
  Types -.-> Store
```

The browser renders the board and sends changes over `fetch`. Route handlers parse
requests and call the store. Nothing is persisted outside process memory.

## API

All bodies are JSON. Errors return `{ "error": string }`.

| Method | Path                              | Body                                      | Responses |
|--------|-----------------------------------|-------------------------------------------|-----------|
| GET    | `/api/issues`                     | none                                      | 200 array, sorted by `order` |
| POST   | `/api/issues`                     | `{ title, description?, status? }`        | 201 issue; 400 if `title` missing |
| GET    | `/api/issues/:id`                 | none                                      | 200 issue; 404 |
| PATCH  | `/api/issues/:id`                 | any of `{ title?, description?, status?, order? }` | 200 issue; 404 |
| DELETE | `/api/issues/:id`                 | none                                      | 204; 404 |
| PUT    | `/api/columns/:status/reorder`    | `{ orderedIds: string[] }`                | 200 column contents; 400 if `orderedIds` is not an array |

Notes:
- Changing `status` without `order` moves the card to the end of the new column.
- Reorder sets `status` and `order` for each listed id. Unknown ids are ignored.
- `:status` in the reorder path is not validated yet.

## Data and persistence

Data lives in memory in `lib/store.ts` and is lost on every server restart. There is
no database, and none should be added (CLAUDE.md). The store runs as a single process.
Running several server instances would give each its own data.

## Known limitations

These are tracked in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md#known-gaps):

- Status values are not validated on the server.
- `PATCH` applies the whole request body, so `id` and `createdAt` can be overwritten.
- Malformed JSON is not handled, and `title` is neither trimmed nor length-limited on the server.
- The client does not catch failed requests, and updates are optimistic.
- No authentication, users, or audit trail.
