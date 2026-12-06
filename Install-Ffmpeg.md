**ffmpeg is optional.** artwright reads PNG on its own. To read JPEG, WebP and other formats it needs either [Pillow](Install-Python#optional-pillow) or ffmpeg, the free command-line video and image converter. If you installed Pillow, you can skip this page.

## Do you already have it?

Open a terminal (Windows: press Start, type `PowerShell`, press Enter. macOS: press Cmd+Space, type `Terminal`, press Enter. Linux: Ctrl+Alt+T) and run:

```sh
ffmpeg -version
```

If the first line starts `ffmpeg version`, any version works; skip to [Getting started](Getting-Started). If it prints `'ffmpeg' is not recognized` or `command not found`, install it below.

## Windows

The ffmpeg project does not publish Windows installers itself; its download page, <https://ffmpeg.org/download.html>, links to builds by gyan.dev, which is what winget installs:

```sh
winget install --id Gyan.FFmpeg --exact
```

Then close the terminal and open a new one, so it sees the new PATH.

## macOS

Not tested on macOS; written from <https://ffmpeg.org/download.html>, read 2026-12-06. With [Homebrew](https://brew.sh) installed:

```sh
brew install ffmpeg
```

## Linux

These steps are for Debian and Ubuntu.

```sh
sudo apt update
sudo apt install ffmpeg
```

## Check the install

```sh
ffmpeg -version
```

```text
ffmpeg version 9.0.1-full_build-www.gyan.dev Copyright (c) 2000-2026 the FFmpeg developers
```

That is the first line on Windows 11 on 2026-12-06. Then `python aw.py doctor` should list `"jpeg, webp and more (ffmpeg)"` under `decode`.

## If something goes wrong

- `'ffmpeg' is not recognized` right after installing: open a new terminal. If it persists, sign out of Windows and back in.
- `doctor` still says `"ffmpeg": false`: the agent was started before ffmpeg was installed. Restart the agent.
- More in [Troubleshooting](Troubleshooting).
