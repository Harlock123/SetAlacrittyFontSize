<!-- The start of every tagged release's notes (build.yml prepends it to GitHub's generated changelog). -->
## Install

One download per system, a single program with everything inside (no .NET to install). It's a command-line tool:
run it in a terminal.

- **Linux** (`linux-x64`, `linux-arm64`): untar, then `./SetAlacrittyFontSize 14` (put it somewhere on your `PATH`
  to run it from anywhere).
- **macOS** (`osx-arm64` for Apple silicon, `osx-x64` for Intel): untar, then `./SetAlacrittyFontSize 14` in
  Terminal. It isn't signed with an Apple developer ID, so the first time macOS blocks it: open **System Settings ›
  Privacy & Security**, scroll down to the note about SetAlacrittyFontSize and click **Allow Anyway**, then run it
  again. If that doesn't appear, clear the download mark once in Terminal, in the folder it's in:
  ```bash
  xattr -dr com.apple.quarantine SetAlacrittyFontSize
  ```
- **Windows** (`win-x64`): unzip, then `SetAlacrittyFontSize.exe 14` in a terminal.

The size must be between 6 and 40. `--version` prints the version. It edits `alacritty.yml` (on Linux and macOS
`~/.config/alacritty/alacritty.yml`, on Windows `%APPDATA%\alacritty\alacritty.yml`); Alacritty 0.13 and later use
`alacritty.toml` instead, which this tool doesn't change yet.
