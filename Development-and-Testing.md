# Development & Testing

## Local Development
```bash
# Backend
cargo run --bin recipemanager

# Frontend
cd frontend && npm ci && npm run build
```

## Rust Checks & Coverage
```bash
cargo fmt --all
cargo clippy --all -- -D warnings
cargo test --all
```
CI builds a `tester` Docker target containing `cargo-llvm-cov` and `cargo-audit` to produce Rust coverage reports and badges.

## Playwright UI Tests & V8 JS Coverage
All UI specs live in `tests/ui/` and import `{ test, expect } from './coverage'`.

```bash
# Run Chromium suite against built binary
cargo build --bin recipemanager
USE_BINARY=1 npx playwright test --project=chromium --workers=1

# Run with V8 JS coverage report
PW_COVERAGE=1 USE_BINARY=1 npx playwright test --project=chromium --workers=1
node scripts/playwright-coverage-report.mjs
```

### How Coverage Works
- When `PW_COVERAGE=1`, `tests/ui/coverage.ts` records Chromium V8 JS coverage for `/assets/*.js` bundles.
- `scripts/playwright-coverage-report.mjs` merges raw intervals across all tests and shards using the **innermost-range rule** (so nested `count: 0` functions override enclosing top-level module evaluation ranges).
- Outputs a Markdown table to stdout and `$GITHUB_STEP_SUMMARY`, and saves `coverage-playwright/summary.md` & `coverage-playwright/summary.json`.

## CI/CD Pipelines
- **GitHub Actions (`.github/workflows/ui-tests.yml`)** — Builds frontend + Rust binary once, runs 4 sharded Chromium jobs with `PW_COVERAGE=1`, and merges coverage in a `coverage-report` job.
- **Forgejo (`.forgejo/workflows/build-and-push.yml`)** — Runs Rust tests & `cargo-llvm-cov` coverage, runs Playwright UI tests & V8 coverage (`ui-coverage`), runs security scans (Gitleaks, Semgrep, Trivy, `cargo-audit`), and builds/pushes the container image.
- Both pipelines ignore docs-only changes (`docs/**`, `README.md`, `AGENTS.md`, `.agents/**`).
