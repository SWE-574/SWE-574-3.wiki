# Testing Strategy

Three layers of tests, all driven from the repo `Makefile`.

## What to run

| Command | What it does |
| --- | --- |
| `make test` | Backend unit + integration + frontend Vitest. The default. |
| `make test-unit` | Backend unit tests + frontend Vitest. Fast feedback loop. |
| `make test-integration` | Backend integration tests + frontend Vitest. Hits Postgres/Redis. |
| `make coverage` | Same as `test` but produces HTML coverage reports for backend and frontend. |
| `make coverage-report` | Opens both HTML reports in the browser. |

The backend test suite enforces a 70% coverage floor (`--cov-fail-under=70` in `pytest.ini`). Falling below blocks the CI check.

## Running a single test

Backend (must use the venv python, must `cd backend`):

```
cd backend && ../backend/.venv/bin/python -m pytest api/tests/unit/test_ranking.py::TestClass::test_method -q
```

Frontend Vitest:

```
cd frontend && npm run test -- --run path/to/file.test.tsx
```

## End-to-end tests (Playwright)

Full stack must be running first (`make dev`). Backend needs `DJANGO_E2E=1` so the E2E-only endpoints are mounted and the throttle bypass is active. From `frontend/`:

```
PLAYWRIGHT_BASE_URL=http://localhost:5173 npm run test:e2e -- tests/e2e/feature-5
PLAYWRIGHT_BASE_URL=http://localhost:5173 npm run test:e2e -- --headed tests/e2e/auth.spec.ts
```

The full guide is in [`frontend/tests/e2e/TEST_GUIDE.md`](https://github.com/SWE-574/SWE-574-3/blob/main/frontend/tests/e2e/TEST_GUIDE.md).

## What needs a test

- **Every new endpoint:** at least one happy-path and one error-path test. Backend integration tests live under `backend/api/tests/integration/`.
- **Every new UI component or page:** Vitest + React Testing Library coverage in `frontend/src/**/__tests__/`.
- **Cross-cutting flows (auth, handshake, check-in):** Playwright E2E spec under `frontend/tests/e2e/`.
- **Bug fixes:** add a regression test that fails before the fix and passes after.

## Time-window testing

Some flows depend on the server clock (handshake feedback windows, event check-in lockdown). Shift the DB container's clock for testing:

```
make db-time SET="2026-04-15 10:00"
make db-time-reset
```

`db-time-reset` restores real time. Don't leave a shifted clock in place between sessions.

## Throttling during tests

DRF throttling is on outside DEBUG. To make tests deterministic, set one of:

- `DJANGO_E2E=1` (or `E2E=1`) bumps every limit to 100k/hour.
- `DISABLE_THROTTLING=True` bypasses entirely (default in DEBUG).
- `THROTTLE_RELAXED=True` keeps throttling on but with very high limits (default in production).

If a new throttle scope is added, register the rate under all three branches in `REST_FRAMEWORK['DEFAULT_THROTTLE_RATES']` in `settings.py`, otherwise the bypass tests will fail.
