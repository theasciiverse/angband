# Changes from upstream

This is the Asciiverse packaging of Angband 4.2.6 by the Angband Dev Team
(maintainer Nick McConnell), from [angband/angband](https://github.com/angband/angband)
(the `upstream` remote). Branch `asciiverse` starts at upstream's tag
`4.2.6` (commit `f3082213b`, 2025-12-15), is built from upstream's
`master` at commit `57ec343de` (2026-12-01, still version 4.2.6), merged
on 2026-12-06, and carries the commits below.

Licence: Angband is under either the GNU GPL version 2 or the "Angband
licence" (non-commercial), at the user's choice (`docs/copying.rst`). The
text says "version 2" with no "or later", so this edition is taken under
GPL-2.0-only. `asciiverse/GPL-2` is the licence text (upstream ships
none), copied from Debian's `/usr/share/common-licenses/GPL-2`.

## Removed

- The Shockbolt tileset (`lib/tiles/shockbolt/`, its entries in
  `lib/tiles/list.txt`, `lib/tiles/Makefile` and `src/Makefile.std`):
  Raymond Gaustadnes' terms forbid modifying it or using it with other
  projects, so it is not free. Debian's `+dfsg` repack drops its
  `64x64.png` for the same reason. It is still in upstream's history,
  which this repository carries. Debian also drops the MP3 sounds and the
  Windows `.fon` fonts; we keep them in the tree but build and ship
  neither.

## Code

- Paths (`src/main.c`, `src/init.c`): on Unix the game reads its data
  (`gamedata`, `customize`, `help`, `screens`) from a `lib` folder beside
  the running program when there is one, found through `/proc/self/exe`
  on Linux and `_NSGetExecutablePath()` on macOS, so av's symbolic link
  in `~/.local/bin` still finds it; otherwise from the configured
  `/usr/share/angband`. The data is only read. The player's folder,
  `~/.angband/Angband` upstream, is `$XDG_DATA_HOME/angband` (else
  `~/.local/share/angband`), holding options, keymaps, character dumps
  and the `save`, `scores`, `panic` and `archive` folders. Upstream's
  `-d<dir>=<path>` options still override any of these.
- Windows (`src/main.c`, `src/init.c`, since v4.2.6-av.4): the console
  edition finds its `lib` beside the `.exe` the same way, through
  `GetModuleFileNameA()`, and keeps the player's folder in
  `%APPDATA%\angband` (with no `APPDATA`, upstream's `lib\user`). Both
  only under `WIN32_CONSOLE_MODE`.

## Packaging (new files)

- `asciiverse/build.sh`: autotools build of the curses (GCU) frontend
  only (`--enable-curses --disable-x11 --disable-sdl --disable-sdl2`, no
  sound), `--with-private-dirs` (no setgid, no shared score file),
  `--sysconfdir=/usr/share` so the whole read-only lib is
  `/usr/share/angband`, and `--disable-ncursestest` (configure's runtime
  check calls `initscr()`, which fails in a build container). Fully static in Alpine (musl, static ncursesw);
  on macOS it links the system ncurses through upstream's own
  `NCURSES_CONFIG` workaround from its `mac.yaml`. Git is hidden from
  the build so the version shown is `4.2.6`, not a `git describe` of our
  commits.
- Windows x64 and ARM64 (`asciiverse/build.sh` under MSYS2, since
  v4.2.6-av.4): upstream's console edition, `main-gcu.c` with
  `WIN32_CONSOLE_MODE`, drawing in the Windows console through PDCurses
  3.9 (`asciiverse/win-pdcurses.sh`, pinned, wide characters and UTF-8),
  linked statically. Upstream's makefiles do not build it and its CMake
  route uses MSYS2's ncurses; the script compiles the object lists of
  `src/Makefile.src` plus `main.c` and `main-gcu.c` itself, with
  `USE_PRIVATE_PATHS` as `--with-private-dirs` gives on Unix. UCRT64 gcc
  for x64, CLANGARM64 clang for ARM64. The archive is a zip with
  `angband.exe` beside `lib`. macOS builds both architectures on the
  Intel runner (arm64 runners were often not available), arm64 as a
  cross build (`configure --host`).
- `asciiverse/stage.sh`: puts the program, `lib/{gamedata,customize,help,screens}`
  without the build files (`Makefile`, `.deps`), `docs/copying.rst` and `GPL-2` in `stage/`, the av
  archive's contents. No tiles, fonts, sounds or icons are shipped.
- `asciiverse/nfpm.yaml`: .deb, .rpm, .apk and Arch packages: `/usr/bin/angband`,
  `/usr/share/angband`, the licence in `/usr/share/doc/angband`. No
  `.desktop` file or icon.
- `asciiverse/record-preview.py` and `asciiverse/angband.cast`: the
  catalog preview, a scripted Warrior who visits the General Store and
  explores the first dungeon level (best of several takes).
- `.github/workflows/release.yml`: builds all of it on a tag. Upstream's
  own workflows (`release.yaml` and the rest) run only on pushes to
  `master`, which this repository does not push.

## Not built

- X11, SDL, SDL2, sound, tiles, the stats and test frontends.

## Ours

- **How to play it, at the top of README.md.** A short note on installing and
  starting it with av, or from a release archive; the original text follows
  unchanged.
