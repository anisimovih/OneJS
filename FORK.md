# Fork notes (anisimovih/OneJS)

This fork exists to send fixes upstream to `Singtaa/OneJS` and to give a game a commit to pin while they wait. This file and its `CLAUDE.md` import live only on the fork's `main`; they must never reach an upstream PR.

## Branches

- `main` = upstream `main` + the one commit that adds this file. To sync: fetch `upstream`, rebase that commit onto `upstream/main`, force-push `main`.
- **A fix branch starts from `upstream/main`, never from fork `main`** (that would carry this file into the PR). Before every push: `git diff upstream/main --stat` lists only the fix's files.
- A pin branch `pin/<base>-<prs>` is what a game pins: the base commit plus the PR commits cherry-picked on it, e.g. `pin/028525a-158-159`. Cherry-pick the commit that is on the PR branch now (after any amend), not an older local one.

## Upstream PRs

- Commits and PR text carry the author alone: no `Co-Authored-By` trailer, no "Generated with" footer. Check `git log --format=%B upstream/main..HEAD` before pushing.
- Leave local-machine problems out of PR text (locale, local compile patches, how the run was set up). State the tests added, red on `main` and green with the fix, and the full-suite result.
- Shape that has worked: Problem (with numbers from the real case), Fix (bullets), Tests (each new test: what it checks, fails on `main` / passes with the fix), full suite line.

## Before opening a PR

Upstream's CI skips the Unity tests on pull requests (they run on its `main` only), so a red test shows up only at the maintainer's desk. On #158 (2026-12-01) he had to push a commit onto our branch before merging: an EditMode test we had never run was red, and WebGL had not been thought of. So:

- **Run all three suites**, not PlayMode alone: EditMode, PlayMode, and `node --test "Tests/WebGL~/*.test.mjs"`. The EditMode suite holds the guards on the source itself: every caught exception is logged with `OneJSLog.Exception(message, ex)`, never `ex.Message` (`ExceptionLoggingGuardTests`).
- **Give the PR text both numbers** (EditMode and PlayMode).
- For a change to handles, callbacks or dispose, answer these in the code or the PR text:
  - WebGL: a context's realm outlives `qjs_destroy`, so its `FinalizationRegistry` callbacks and `releaseObject` can still run after dispose. Does anything get released twice or touch what another runner holds?
  - An object two contexts hold is one handle: does each context give back only its own share?
  - The finalizer path (`Dispose(false)`) runs on the GC thread: no JS may be evaluated there.
- Read the maintainer's comments and commits on the last merged PRs, and add what they had to fix here.

## Running the tests

OneJS tests run inside a Unity project that uses the package:

1. In a Unity project no editor has open, point `Packages/manifest.json` at the checkout and make the package testable:
   ```json
   "com.singtaa.onejs": "file:<path to this checkout>",
   ...
   "testables": ["com.singtaa.onejs"]
   ```
   Set the define `ONEJS_TESTS` in Player Settings (without it no test compiles, since 3.9.25), give the project a URP asset (without one 18 model tests fail) and use `activeInputHandler: 1`.
2. Run EditMode, then PlayMode in batch mode **with graphics** (`-nographics` fails ~85 GPU-dependent tests):
   ```
   Unity.exe -batchmode -runTests -disable-assembly-updater -projectPath <project>
     -testPlatform <EditMode|PlayMode> -testFilter OneJS -testResults <out>/results.xml -logFile <out>/run.log
   ```
   A single test: `-testFilter OneJS.Tests.<Fixture>.<Test>`. Unity exits on its own; watch the log, a hung run never exits.
3. Restore the project's manifest and `packages-lock.json` afterwards.

Red then green: run the new test with the runtime change stashed (it must fail for the reason the PR describes), then with it; then the full suite.

## Known local failures (not the fix's, never in a PR)

- **Decimal-comma locale** (e.g. ru-RU): 14 tests fail on `0,5` vs `0.5` (FilterStyle, ProcNoise, FastPath Color/Quaternion, Time.deltaTime, ModelLight bake). On Windows, for the run only: `reg export "HKCU\Control Panel\International" <backup>.reg`, `Set-Culture en-US`, run, then `reg import <backup>.reg`.
- **Unity 6000.3**: `Tests/Models/Editor/ActorLightEditModeTests.cs` line 46 does not compile (`FindObjectsByType<Light>(FindObjectsInactive.Exclude)` has no one-argument overload there). Add `, FindObjectsSortMode.None` locally; never commit it.

Last full green run: 956/956 on upstream `e638dd5` + #159 (Unity 6000.3.10f1, Windows, 2026-11-22).
