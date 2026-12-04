```mermaid
flowchart TD
  subgraph FE["Frontend tests"]
    V["Vitest unit tests<br/>make unit"]
    P["Playwright e2e<br/>Chrome, phone, Safari"]
    A["axe accessibility scan"]
  end

  subgraph BE["Backend tests"]
    T["pytest<br/>make test"]
    M["migration up/down/up"]
    H["/health and /ready"]
  end

  L["Load test (ab)<br/>make load"]

  FE_SRC["React app<br/>frontend/src"]
  API["FastAPI backend"]
  DB[("Postgres")]
  CI["GitHub Actions CI"]

  V -->|tests helpers| FE_SRC
  P -->|clicks through| FE_SRC
  A -.->|runs inside| P
  FE_SRC -->|HTTP| API
  T -->|calls| API
  H -->|calls| API
  M -->|runs scripts on| DB
  L -->|many requests| API
  API --> DB
  CI -->|runs| T
  CI -.->|not e2e| P

  classDef test fill:#e6e7ff,stroke:#5b5bd6;
  classDef app fill:#fef3c7,stroke:#854d0e;
  class V,P,A,T,M,H,L test;
  class FE_SRC,API,DB app;
```

# Testing

We test the backend, the frontend, the whole app in a real browser, and the speed of the API.
All commands run from the project folder.

## Test types

| Type | Tool | Command | What it checks |
|---|---|---|---|
| Backend | pytest | `make test` | API, database, login, verification, RAG (521 tests, 71% coverage, CI needs 60%) |
| Frontend unit | Vitest | `make unit` | schedule times, theme, API helpers, password rules (38 tests) |
| End to end (e2e) | Playwright | `make e2e` | real browser clicks through login, pages, group chat, appointments, password pages |
| Phone size | Playwright | part of `make e2e` | pages at 375x812, no sideways scroll |
| Safari | Playwright (webkit) | part of `make e2e` | same tests in Safari's engine |
| Keyboard | Playwright | part of `make e2e` | Tab order, login with Enter, menu with Enter and Space |
| Accessibility | axe-core | part of `make e2e` | WCAG 2.1 A and AA in 3 themes (light, dark, color-safe) |
| Load and stress | ApacheBench (`ab`) | `make load` | 1, 10, 50 and 100 users on 5 pages |
| Migrations | pytest | part of `make test` | every migration goes up, down and up again |
| Health | pytest | part of `make test` | `/health` and `/ready` |

## How to run

1. Start Docker (`docker compose up -d`) and seed the database.
2. `make test`, `make unit` and `make load` work as they are.
3. `make e2e` restarts the backend itself and sets the two test students.
   First time only: `cd frontend && npx playwright install webkit`

Test accounts: `test_student2` (verified) and `test_student4` (not verified), password `Password_123`.

## Results

- Backend: 521 passed, 71.24% coverage
- Frontend unit: 38 passed
- Load test: 0 errors in 20 runs, about 400 requests per second for database pages at 100 users, saved in `docs/LOAD_TEST_RESULTS.txt`
- E2E and accessibility log: `docs/QA_TEST_LOG.md`

## What CI runs

pytest with the 60% coverage gate, lint, format, build and the security scanners.
CI does not run the e2e tests, they need the full app running.