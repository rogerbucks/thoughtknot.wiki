# Quality

The figures every release is held to. A release that does worse on any of them fails, unless the reason is written down in [`quality/accepted.json`](https://github.com/rogerbucks/thoughtknot/blob/main/quality/accepted.json).

| Measure | Figure | What it means |
|---|---|---|
| Tests covering the code | 96.8% | How much of the code the tests run |
| Flaky tests | 0 | Tests that pass and fail without a change |
| Known vulnerabilities in dependencies | 0 | From `npm audit` |
| Secrets found in the code | 0 | Passwords, keys or tokens left in the code |
| Plugin size | 2.0 MB | What a user downloads |
| Largest source file | 390 lines | Kept under 400 so code stays readable |
| Test suite time | 24.3 s | How long every test takes to run |

Measured on 9 Oct 2026.

---
_Made from `quality/baseline.json` at [`9bb1920`](https://github.com/rogerbucks/thoughtknot/commit/9bb19209612c059cdc5fa45c8f2011937d6e68fc) on 30 Nov 2026. This page is generated: change the repository, not this page, as edits here are overwritten._
