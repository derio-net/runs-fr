<!-- fr:journal-schema=6 -->
# Journal: 2026-12-20-runs-fr-go-patches

<!-- fr:journal kind=repro scope=debug id=6d70e3c93b47 created=2026-12-20T19:09:40+00:00 -->
### 6d70e3c93b47 · repro · Dependency check failed on PR #52

GitHub Actions run 50663876339, job 156332517456, exited 3 at revision eaec1436b551. The build, Go tests and acceptance matrix passed. Use this existing report as the baseline.

<!-- fr:journal kind=hypothesis scope=debug id=f80fb928a852 created=2026-12-20T19:09:53+00:00 -->
### f80fb928a852 · hypothesis · Existing pins precede the fixed versions in CI

Compare the module pins and the CI toolchain source with the published fixes, not the artifact-only PR changes.

<!-- fr:journal kind=root-cause scope=debug id=0f3dffc19033 created=2026-12-20T19:09:55+00:00 -->
### 0f3dffc19033 · root-cause · CI uses the module toolchain and indirect network dependency

Both setup-go steps use go.mod. The report calls for Go 1.27.5 instead of 1.27.4 and golang.org/x/net v0.64.0 instead of v0.62.0. Preserve the supported Go minor and Docker stage.

<!-- fr:journal kind=finding scope=debug id=5334c5b9f474 created=2026-12-20T19:12:04+00:00 state=fixed -->
### 5334c5b9f474 · finding [fixed] · Update Go and x/net without weakening the dependency gate

7bf5ca9a1f uses Go 1.27.5 and x/net v0.64.0. The mutation tests read the active patch from go.mod. go mod tidy -diff, go mod verify, formatting and go test ./test/pins ./internal/server ./internal/kube passed. The existing CI job remains the check for the reported dependency failure.
