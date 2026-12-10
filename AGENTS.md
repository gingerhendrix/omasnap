# Omasnap — Agent Guide

Omasnap is a super fast, native Wayland screenshot and annotation overlay.
This fork is built for Sway on vanilla Arch Linux. It captures region,
window, or full monitor (plus a scrolling-region mode that stitches a taller
page into one image), then copies it and opens a floating compositor preview.
The preview fades after 7 seconds of idle time unless kept with its pin button,
Ctrl+P, or by dragging it, including within the stack. Hovering and in-progress
actions pause its countdown.
It opens an annotation editor on demand, with vector layers
(arrows, lines, freehand, highlighter, rectangles, ellipses, numbered
markers, text, OCR). Finished captures go to clipboard,
`~/Pictures/Screenshots`, or a floating capture pinned across workspaces.

## Project principles

Each of these has a longer writeup under `docs/` — read it before making a
change that touches the principle, not just this summary.

- **A specialized tool, not a general app.** Omasnap does one job — capture,
  annotate, output — and does it fast. It is not a drawing program, not a
  file manager, not a general Wayland utility. A feature that isn't in
  service of "screenshot, mark it up, send it somewhere" doesn't belong
  here, however useful it might be on its own.
- **The main thread never blocks.** Capture, paint, and input handling are
  the UI thread's whole job. Disk I/O on a full-resolution image, spawning
  a process, PNG encoding — all of it runs on a worker via
  `QtConcurrent`/`QFutureWatcher`, never inline. See
  [docs/threading.md](docs/threading.md).
- **Every operation is undoable.** The operation log is the source of
  truth; the visible image is rebuilt from it. Rendering for editing is a
  pure, repeatable function of that log — nothing is baked into the working
  image as you draw. Fresh captures copy and show a timed preview by default;
  during editing, output is applied only on **Copy**, **Save**, or both
  (or an explicit pin or a return to its preview),
  which is the one moment a flattened image is produced. Redaction is the
  deliberate, documented exception: it must actually destroy pixels at
  render time so nothing recoverable leaks into an export, while remaining
  a normal, undoable log entry until you export. See
  [docs/editing-model.md](docs/editing-model.md).
- **Minimally configurable — pre-configured to be right.**
  No settings UI, no wizards, no onboarding. The defaults are the product;
  a config key is a narrow escape hatch for a real divergent need (where to
  save, what to name it, preset colors), never a general mechanism. Adding
  a new key needs the same justification the existing ones had, not "this
  would be nice to expose."
- **Speed first.** Instant capture, annotate, copy. No startup bloat.
- **Wayland only, Sway only.** Output/window discovery, pin placement, and
  the windowed editor use Sway IPC through `swaymsg`
  (`src/capture.cpp`, `src/sway-ipc.cpp`). Do not reintroduce `hyprctl`,
  Hyprland Lua rules, or Omarchy tools on any path. Code that also runs on
  another wlroots compositor because it stands on a real Wayland protocol
  is a fine accident, not a target. No X11, no macOS/Windows. See
  [docs/platform-scope.md](docs/platform-scope.md).
- **Lean, learned dependencies.** The dependency set is Qt6 + LayerShellQt +
  wayland-client + libdeflate, plus shelling out to a few existing Arch/Sway
  tools (`swaymsg`, `wl-copy`/`wl-paste`, `tesseract`, `notify-send`,
  `xdg-open`)
  instead of linking their equivalents in-process. Know this list before
  proposing an addition to it. See [docs/dependencies.md](docs/dependencies.md).
- **Single small binary.** Everything (capture, editor, pin mode, scroll
  capture) runs from the one `omasnap` executable. Every new dependency or
  vendored asset is weight every install carries.
- **No backwards compatibility.** Break keybindings, CLI flags, file
  formats, or internals whenever it keeps the code simpler or the tool
  faster. Do not add compatibility shims, deprecation aliases, or migration
  code.
- **Minimal aesthetics.** Freedesktop `notify-send` notifications,
  `OMASNAP_OCR_LANGS`, then the legacy `OMARCHY_OCR_LANGS`, for OCR languages,
  minimal vector-drawn icons (no icon-theme dependency), the bundled Neucha
  font. Chrome text uses `chromeFont()`/`chromeMonoFont()`
  (`src/overlay-chrome.cpp`), pinned in code, and `main()` installs
  `chromeDefaultFont()` as the application font; external desktop platform
  themes are deliberately bypassed at startup in favour of Qt's built-in
  `generic` theme (see [docs/dependencies.md](docs/dependencies.md)). Chrome
  must use the pinned fonts and explicit colours; do not derive chrome from
  `QFontDatabase::systemFont`, `QStyle`, or `palette()`.

## Repository layout

| Path | Purpose |
|---|---|
| `src/main.cpp` | CLI parsing, single-instance lock, mode dispatch |
| `src/instance-lock.cpp/.hpp` | Single-instance handover: cancel a running overlay, or stop it and take over for `--file` |
| `src/capture.cpp/.hpp` | Capture, render pipeline, output (clipboard/save/notify), source+JSON operation-log persistence, config loading glue |
| `src/editor.cpp/.hpp` | Annotation editor: tools, vector layers, operation-log undo/redo, the select↔edit phase machine, export |
| `src/overlay-chrome.cpp/.hpp` | Shared chrome every overlay wears: the capture-kind tab strip, hotkey legend, status pill |
| `src/scroll-capture.cpp/.hpp` | The scroll-capture panel: region-live page, manual/auto mode, grips, stitched result |
| `src/scroll-inject.cpp/.hpp` | Auto-scroll wheel injection (uinput / `zwlr_virtual_pointer_v1`) |
| `src/auto-capture.cpp/.hpp`, `src/stitch.cpp/.hpp` | Pure, offline-testable frame classification and stitching |
| `src/stitch-replay.cpp` | Standalone tool: replay a dumped frame directory through the stitcher with no compositor |
| `src/surface-capture.cpp` | In-process output capture via `ext-image-copy-capture` |
| `src/cut.cpp/.hpp` | Cut-band tool: remove a strip and collapse the gap |
| `src/recent-snaps.cpp/.hpp` | The recents shelf: shelving/reopening working documents |
| `src/output-config.cpp/.hpp`, `src/palette-config.cpp/.hpp` | The optional `omasnap.conf` INI: output destination/filename, color presets |
| `src/pin.cpp/.hpp`, `src/pin-file.cpp/.hpp`, `src/pin-layout.cpp/.hpp` | Floating pinned captures, their files, and compositor placement |
| `src/sway-ipc.cpp/.hpp` | Bounded `swaymsg` runner, command-reply checks, and the flat Sway view list used by pins and the windowed editor |
| `src/pin-expiry.cpp/.hpp` | Preview countdown, interaction pauses, and fade |
| `src/icons.cpp/.hpp` | Vector icon renderer for toolbar and pin controls |
| `src/cli-path.cpp/.hpp` | Command-line image target resolution |
| `src/eyedropper.cpp/.hpp` | Display-to-source color sampling |
| `tests/*-smoke.cpp/.hpp` | `omasnap_tests`, headless Qt Test coverage: offscreen region clicks, async capture, single-instance handover, stitching fixtures |
| `docs/` | Longer writeups of the principles above — read before changing behavior they cover |
| `install-arch` | Arch/Sway dependency-checking installer (installs to `~/.local`) |
| `bin/build`, `bin/test` | Build, and test through ctest |
| `Makefile` | Container, headless Sway and `make check` targets |
| `CMakeLists.txt` | Build definition; reads the version from the release tag |

## Build and verify

```bash
bin/test
```

`bin/test` builds everything (`bin/build`) and runs it through ctest offscreen: `omasnap_tests`, the headless smoke suite (simulated region clicks, asynchronous capture, single-instance handover, stitching fixtures), and `omasnap_lint`, clang-tidy with the checks in `.clang-tidy`, which fails on any finding and runs whenever `run-clang-tidy` is installed. `bin/test -R omasnap_tests` runs only the smoke suite.

Smoke artifacts belong in `build/smoke-output/` (or `smoke-output/` beside a
custom build's executable). Direct smoke runs use that default too; use
`--output-dir <directory>` for an explicit alternative. Keep generated test
screenshots and other debugging artifacts out of the repository root.

Always run `bin/test` after behavioral changes. CI (`.github/workflows/build-linux.yml`) runs `make docker-check` and `make docker-e2e` on every push to `main` and every PR.

To run the checks the way CI does, use `make docker-check`. It builds the
image from `container/Dockerfile`, bind-mounts the checkout at `/src`, and runs
`make check` in it as your uid with `BUILD_DIR=build-docker`. CI calls the same
targets, so the package list lives only in the Dockerfile. `make docker-shell`
opens a shell in the image, and `make docker-run CMD='...'` runs one command.
`DOCKER_TARGET=e2e` selects the image with a headless Sway, `grim`, `wtype`,
`jq` and ImageMagick for compositor tests. Docker caches the `pacman -Syu`
layer, so refresh a local image with
`make docker-image DOCKER_BUILD_FLAGS='--pull --no-cache'`.

`make docker-e2e` runs the compositor end-to-end scenarios in `tests/e2e/`
inside the `e2e` image. Each scenario starts a private headless Sway with two
outputs (HEADLESS-1 at scale 1.5, HEADLESS-2 at scale 1), drives omasnap with
`wtype` and the `omasnap-e2e-vptr` virtual pointer, and asserts on `swaymsg`
replies, files, the clipboard, D-Bus notifications and output pixels. It
records one `video.mp4` per scenario, with the current step shown in the Sway
bar, for human review. Results go to `build-docker/e2e-output/`, and
`summary.md` there lists every scenario. `E2E='pins save-as'` runs a subset,
`E2E_PACE=0` drops the pauses that make the videos readable, and
`E2E_RECORD=0` skips recording. `make e2e` runs the same scenarios with the
tools on the host. It never touches the live session: it unsets `SWAYSOCK`
and `WAYLAND_DISPLAY` and gives each scenario its own runtime folder and
D-Bus session bus. The headless seat has no input devices, so each scenario
holds one virtual pointer and one `wtype` virtual keyboard for its whole run;
without them, clients bind `wl_pointer` and `wl_keyboard` too late and lose
the first events. Add a scenario as `tests/e2e/scenarios/NN-name.sh` using
the helpers in `tests/e2e/lib.sh`. Mark a known gap with `e2e_xfail`, which
records XFAIL and does not fail the run.

Dependencies (Arch): `base-devel cmake ninja pkgconf qt6-base layer-shell-qt
wayland wayland-protocols libdeflate sway wl-clipboard libnotify xdg-utils
tesseract tesseract-data-eng`. See
[docs/dependencies.md](docs/dependencies.md) before adding to this list.

## Release process

The release tag is the version; nothing in the tree records it, so a release
needs no commit. CMake reads it from `git describe` in a checkout. The
`Makefile` reads it on the host and passes it to container builds as
`OMASNAP_VERSION`, because the image has no git.

1. Build and run the smoke test (above).
2. Tag `v<version>`, push main and the tag. The GitHub workflow attaches the
   build artifact to the release automatically.
3. Write the GitHub release notes as a short list of user-facing changes.

Fork syncs merge the upstream release tag into a branch cut from `sway`,
keep the Sway adapters, and record each conflict resolution in the sync
notes. Upstream's omarchy-pkgs packaging step does not apply to this fork.

See `README.md` for user-facing features, keybindings, and install
instructions — keep it in sync when behavior changes.
