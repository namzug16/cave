# Changelog

Each release's section is published as its GitHub release notes.

## 0.2.0 - 2026-12-10

Fixes from a review of the whole codebase. Replace `CaveKit.swift` in your app with the new copy,
then run `cave up`.

- The render host no longer dies when a client hangs up before its answer, as after Ctrl-C, a
  render timeout or a `cave status` during a long render. cave itself no longer dies that way
  before it prints its JSON.
- The host stops waiting for a request after 10 s, so a client that connects and stalls no
  longer blocks every later command.
- `cave up` uses the build settings of the scheme's `.app` target, not of the first target, so
  schemes that also build an extension or a test bundle work. When several `.app` targets could
  be the host, it fails and names them.
- `--json` works before the command too (`cave --json status`), and `cave version --json`
  prints `{"ok": true, "version": …}`.
- `cave status` always suggests a command that runs: `cave list --json` (or
  `cave reload --full --json`) when the host is down, and `cave guide` plus a `hint` when no
  fixtures are registered.
- `stale_files` ignores names in comments and strings, so a view named only in a commented-out
  fixture is reported. Extensions of a patched type count as reached.
- Swift files added in new subfolders are detected, so `cave status` asks for a full build. The
  search skips hidden folders such as `.git` and `.cave`.
- `cave up` fills the patch module cache in the background, so the first reload after a fresh
  `.cave` compiles in about 1.5 s instead of 7 s.
- The host gets `HOME` pointed at `.cave/home` too, so code that reads the variable stays out of
  the real home folder.
- The host pid is saved as soon as the host starts, so `cave down` can stop a host whose start
  was interrupted. It only kills processes inside `.cave/host`.
- The tests run on every push to `master`.
- The README and `cave guide` now say that added Swift files need `--full`, that renders use the
  display's pixel scale, and that `cave reload` renders only with `--render`.

## 0.1.0 - 2026-11-18

First release.

- `cave up` builds the app's Debug scheme and starts it as a hidden render host. A failed build
  leaves the old host running.
- `cave render` renders a registered fixture to PNG at any number of sizes, in light and dark
  appearance, at the display's pixel scale. Liquid Glass and other backdrop effects render.
- `cave reload` patches the Swift files edited since the last build into the running host and
  renders again, usually in under two seconds, and lists edited views it can't show in
  `stale_files`.
- `cave status`, `cave list` and `cave guide` tell an agent what runs, what it can render and the
  next command to run. Every command takes `--json`.
- `cave down` stops the host, `cave clean` deletes rendered PNGs, and `cave version` prints the
  version.
- Install with `brew install namzug16/tap/cave` or the `install.sh` script.
