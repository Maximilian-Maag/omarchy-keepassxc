# Changelog

All notable changes to omarchy-keepassxc are documented here.

## [1.3.3] — 2026-11-29

### Fixed
- **`install.sh` stopped after its first step on a HOME with more than a couple of `.kdbx`
  files.** The database scan ran `find "$HOME" … | head -1`. Under `set -o pipefail` the
  `head` that exits as soon as it has its line turns `find`'s next write into a SIGPIPE, the
  pipeline reports 141, and `set -e` ended the install right there: steps 3 to 7 — pynacl,
  autostart, the keybindings, the theme — never ran, and the run that did happen looked
  successful up to that point. A HOME holding a KeePassXC source build (whose test data alone
  is 60-odd `.kdbx` files) triggers it every time. The scan now uses `find -print -quit`, and
  the mono-orphan gate no longer pipes `pacman -Qdtq` into `grep -q` for the same reason. A
  shell regression test builds a HOME whose matching paths exceed one write and asserts the
  install still reaches its summary.

## [1.3.2] — 2026-11-02

### Added
- **A way to make KeePassXC use the desktop palette** (`docs/keepass-patch/`).
  KeePassXC cannot follow the Omarchy palette: its themes are `auto` (renders
  light), `light`, `dark` (its own grey) and `classic`, the colours are a C++
  `QPalette`, and it ignores `QT_QPA_PLATFORMTHEME=gtk3` because its own
  stylesheet always wins. `render-palette.py` rewrites that palette from the
  theme's `colors.toml`; `build-patched-keepassxc.sh` builds a patched Arch
  package. Every substitution is asserted, so a KeePassXC release that changes
  the files fails loudly instead of shipping a half-themed app. This is a
  rebuild, like the QtWebEngine patch in omarchy-qutebrowser: re-run it after a
  stock upgrade. Seven unit tests cover the mapping, idempotency, `--check`,
  and the guard rails.

## [1.3.1] — 2026-10-28

### Fixed
- **The `theme-set` hook did nothing once installed, and its name collided** (#1). It
  resolved its plugin with `$(dirname "$BASH_SOURCE")/..`, which is the hooks directory
  after `omarchy hook install` copies it there, so `"$PLUGIN_DIR/bin/keepassxc-theme.py"`
  did not exist and — under `set -euo pipefail` — the hook aborted before writing
  `ApplicationTheme`. It now self-locates (`$OMARCHY_KEEPASSXC_DIR` → the installed plugin
  dirs → the dev checkout) and fails loudly when the plugin is absent. Renamed to
  `hooks/keepassxc-theme-set`: the bare basename `theme-set` is shared with
  omarchy-thunderbird / -contacts / -qutebrowser and only the last installed survives.
- **The mutation runner ignored every declared equivalent mutant** (#2). Its filter looked
  up `r.get("kind")` while the survivor record stores `"operator"`, so the `equivalent`
  list was silently inert and an unkillable mutant stayed in the denominator. It now reads
  `r.get("operator")`, matching the sibling repos, with a regression test driving the real
  runner over a fixture.

## [1.3.0] — 2026-10-08

### Added
- Test harness: policy as code plus unit, regression, integration, shell and
  mutation tests, with `tools/run_tests.sh` as the single entry point and CI
  running it (.github/workflows/test.yml). Mutation score is enforced at >= 0.80,
  and no source file may be left neither mutated nor exempted with a reason.

## [1.2.0] — 2026-10-08

Feature set as of this release (earlier versions predate this changelog):

- Replaces KeePass2 with KeePassXC — removes `keepass` and `mono`, installs
  `keepassxc` via `omarchy pkg add`.
- No migration step: KeePassXC reads existing `.kdbx` files directly
  (`~/Nextcloud/Dokumente/private-accounts.kdbx` by default).
- `Super+Shift+/` launches or focuses KeePassXC, replacing the 1Password default.
- Starts at login on workspace 5, silently (does not switch the active workspace).
- Follows the Omarchy light/dark mode through a `theme-set` hook, since KeePassXC
  has no Omarchy palette support of its own.
- Browser integration with qutebrowser via `qute-keepassxc`.
