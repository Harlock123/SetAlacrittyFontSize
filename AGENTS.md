# AGENTS.md

Notes for anyone, human or AI agent, changing this code. `README.md` says what the tool is for; this file covers
how it works and what to watch when changing it.

## What this is

A tiny command-line tool in C#: `SetAlacrittyFontSize 14` rewrites the font `size:` entry in Alacritty's
YAML config. It targets `net10.0` (it was `net5.0`, which is out of support and has no Apple silicon build). It runs
on Linux, macOS and Windows; releases ship all three.

## Commands

```bash
dotnet build SetAlacrittyFontSize.csproj
dotnet run -- 14                 # sets the font size to 14 (allowed range 6 to 40)
dotnet run -- --version          # prints "SetAlacrittyFontSize <version>" (also -v)
./MakeExecutable.sh              # publishes a trimmed single-file linux-x64 build into Releases/
```

There are no tests yet.

## Layout

- `Program.cs`: the whole program. It checks the argument, reads the config line by line, replaces the first
  `size:` line found after a `font:` line, and writes the file back.
- `SetAlacrittyFontSize.csproj`: the project; there is no solution file. `<Version>` here is the one version number.
- `Assets/`: the icon (`AppIcon.svg`, `AppIcon-small.svg`) and what `make-icons.sh` renders from it.
- `.github/workflows/build.yml`: CI. Builds with warnings as errors, publishes one self-contained single file per
  platform (linux-x64, linux-arm64, win-x64 on Ubuntu; osx-arm64, osx-x64 on macOS, signed ad hoc), refreshes the
  `latest` pre-release from `develop` and makes a release on `v*` tags. It uploads straight to the release, with no
  workflow artifacts. `packaging/release-install.md` starts a tagged release's notes.
- `MakeExecutable.sh`: builds, deletes and recreates `Releases/`, then copies the published binary there.
- `Releases/SetAlacrittyFontSize`: an old committed linux-x64 binary (net5.0); the GitHub releases are the downloads now.
- `.vscode/`: build, publish and watch tasks and a launch profile for VS Code.

## Rules that keep it working

- **The config path.** The file is `SpecialFolder.ApplicationData` + `/alacritty/alacritty.yml`, which on Linux is
  `~/.config/alacritty/alacritty.yml`. Only that YAML file is handled; Alacritty's newer `alacritty.toml` is not.
- **Bad input prints usage.** A missing, non-numeric or out-of-range argument prints the usage text and changes
  nothing. A missing config file throws.
- **Rewrite in place.** Every other line is written back unchanged, with `\n` line endings.
- **The icon.** `Assets/AppIcon.svg` is the source (a terminal window with a small and a large A and an up/down
  arrow); `AppIcon-small.svg` is the simpler version for 16 to 24 px. After changing either, run
  `Assets/make-icons.sh` and commit the `.ico`, `.png` and `.icns` it writes. The `.ico` is the .exe's icon
  (`ApplicationIcon`). It's a console program, so there is no .app bundle or desktop entry.
- **`--version`.** `--version` or `-v` as the only argument prints `SetAlacrittyFontSize <version>` and exits 0;
  CI checks it on Linux and macOS.
- **Line endings.** `Program.cs` is CRLF with a BOM; keep it that way so diffs show only real changes.

## Making a change

- Test against a copy of a config file before pointing it at a real one, since the tool overwrites the file.
- If you change `TargetFramework`, update the output path in `MakeExecutable.sh` too.
- Bump `<Version>` and tag `vX.Y.Z` on a commit whose CI passed to make a release.
- Update `README.md` if the usage changes.
