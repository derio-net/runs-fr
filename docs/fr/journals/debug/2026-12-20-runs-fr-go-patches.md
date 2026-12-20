<!-- fr:journal-schema=6 -->
# Journal: 2026-12-20-runs-fr-go-patches

<!-- fr:journal kind=repro scope=debug id=6d70e3c93b47 created=2026-12-20T19:09:40+00:00 -->
### 6d70e3c93b47 · repro · Dependency check failed on PR #52

GitHub Actions run 50663876339, job 156332517456, exited 3 at revision eaec1436b551. The build, Go tests and acceptance matrix passed. Use this existing report as the baseline.

<!-- fr:journal kind=hypothesis scope=debug id=f80fb928a852 created=2026-12-20T19:09:53+00:00 -->
### f80fb928a852 · hypothesis · Existing pins precede the fixed versions in CI

Compare the module pins and the CI toolchain source with the published fixes, not the artifact-only PR changes.
