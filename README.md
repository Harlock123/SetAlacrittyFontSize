# SetAlacrittyFontSize

- A simple example of a dotnet core project that will adjust the size: entry in the ~/.config/alacritty/alacritty.yml file from the commandline. The intent is to compile this to a single executable and have it as a simple linux command to adjust the size of the terminals font from the commandline in the terminal itself. Simpler than opening the config file in an editor like VSCODE and adjusting the size: entry and saving the file back... Overkill perhaps but an experiment none the less..
USAGE

./SetAlacrittyFontSize X

  Where X is the size for the font
  

The size must be between 6 and 40. `./SetAlacrittyFontSize --version` prints the version.

## Install

Download the file for your system from the [latest release](https://github.com/Harlock123/SetAlacrittyFontSize/releases/latest):
one program with everything inside, no .NET to install.

- **Linux** (`linux-x64`, `linux-arm64`): untar it and run `./SetAlacrittyFontSize 14`; copy it into a folder on
  your `PATH` (e.g. `~/.local/bin`) to use it from any terminal.
- **macOS** (`osx-arm64` for Apple silicon, `osx-x64` for Intel): untar it and run `./SetAlacrittyFontSize 14` in
  Terminal. It isn't signed with an Apple developer ID, so the first time macOS blocks it: open
  **System Settings › Privacy & Security**, scroll down to the note about SetAlacrittyFontSize and click
  **Allow Anyway**, then run it again. If that doesn't appear, clear the download mark once instead:
  `xattr -dr com.apple.quarantine SetAlacrittyFontSize`
- **Windows** (`win-x64`): unzip it and run `SetAlacrittyFontSize.exe 14` in a terminal.

It edits `alacritty.yml`: `~/.config/alacritty/alacritty.yml` on Linux and macOS, `%APPDATA%\alacritty\alacritty.yml`
on Windows. Alacritty 0.13 and later read `alacritty.toml` instead, which this tool doesn't change yet.

## Building

Needs the .NET 10 SDK: `dotnet build`, or `./MakeExecutable.sh` for a single-file linux-x64 build in `Releases/`.
CI (`.github/workflows/build.yml`) builds every download on each push; pushes to `develop` refresh the `latest`
pre-release and a `v*` tag makes a release.
