# VSCodesk

**A fork of Visual Studio Code with windows on an infinite canvas, in the browser. Not made by Microsoft.**

Files, terminals and tools are windows that you move, resize, dock and minimize to icons.

### [Open VSCodesk](https://espmaniac.github.io/vscodesk/)

It works right away, without installing anything. To use the files, terminals, git and extensions of your computer, connect it.

## Connect your computer

Run one command. It installs a small server the first time, starts it, and prints a link that opens VSCodesk connected to your computer.

**Windows**, in PowerShell:

```powershell
irm https://espmaniac.github.io/vscodesk/connect.ps1 | iex
```

**macOS and Linux**, in a terminal:

```sh
curl -fsSL https://espmaniac.github.io/vscodesk/connect.sh | sh
```

Instead of opening the link, you can choose **Connect to Computer** at the bottom left of the site, and enter the key that the command prints. The browser asks whether the site may reach devices on your network: allow it.

Run the same command each time you want to connect. When the site has a new version, it brings the server of that version. Ctrl+C stops the server.

| System | Computers |
|---|---|
| Windows 10 (1803) and newer | x64, ARM64 |
| macOS | Apple silicon, Intel |
| Linux with glibc: Ubuntu, Debian, Fedora... | x64, ARM64 (Ubuntu 22.04, Debian 12 and newer) |

Nothing else is needed: the server brings its own Node.js. It takes about 80 MB to download.

## Other ways

### Download it yourself

| | x64 | ARM64 |
|---|---|---|
| Windows | [win32-x64.tar.gz](https://github.com/espmaniac/vscodesk/releases/latest/download/win32-x64.tar.gz) | [win32-arm64.tar.gz](https://github.com/espmaniac/vscodesk/releases/latest/download/win32-arm64.tar.gz) |
| macOS | [darwin-x64.tar.gz](https://github.com/espmaniac/vscodesk/releases/latest/download/darwin-x64.tar.gz) | [darwin-arm64.tar.gz](https://github.com/espmaniac/vscodesk/releases/latest/download/darwin-arm64.tar.gz) |
| Linux | [linux-x64.tar.gz](https://github.com/espmaniac/vscodesk/releases/latest/download/linux-x64.tar.gz) | [linux-arm64.tar.gz](https://github.com/espmaniac/vscodesk/releases/latest/download/linux-arm64.tar.gz) |

Unpack it into a folder of its own, and start it there with the address of the site:

```sh
mkdir vscodesk && tar -xzf darwin-arm64.tar.gz -C vscodesk
cd vscodesk
./node site/start.ts https://espmaniac.github.io/vscodesk/
```

On Windows, the last line is `.\node.exe site\start.ts https://espmaniac.github.io/vscodesk/`. The server has to be of the version that the site has: download it again when the site says that they differ.

### Another computer, over SSH

Run the command for its system on that computer, and forward its port to yours:

```sh
ssh -L 8000:127.0.0.1:8000 user@computer
```

Then open the link that the command printed there in the browser of your computer.

### Another port

Port 8000 may be taken. `SERVER_PORT` sets another one:

```sh
curl -fsSL https://espmaniac.github.io/vscodesk/connect.sh | SERVER_PORT=9000 sh
```

```powershell
$env:SERVER_PORT = 9000; irm https://espmaniac.github.io/vscodesk/connect.ps1 | iex
```

### From the source

The code is in [espmaniac/vscode](https://github.com/espmaniac/vscode). [site/README.md](https://github.com/espmaniac/vscode/blob/main/site/README.md) tells how to build the site and the server, and to run both on your computer.

### As an app

The fork is also an app for the desktop, which has to be built from the source: `pnpm install`, then `pnpm run gulp vscode-darwin-arm64`, `vscode-win32-x64` or `vscode-linux-x64`.

## Is it safe?

- Your files and commands stay on your computer: the site is only files that GitHub Pages serves, and the browser talks to the server directly.
- The server listens to your computer only, and takes connections from this site only, with a key that is new each time. Do not give the link or the key to anyone: with it, they could use your files and terminals.
- To remove everything, delete the folder `.vscodesk` in your home folder.

## How it is published

The [Publish](.github/workflows/publish.yml) workflow builds the site and the servers from one commit of the fork, and checks every server on its own system before anything is published.

The fork is based on [Code - OSS](https://github.com/microsoft/vscode), under the [MIT license](https://github.com/espmaniac/vscode/blob/main/LICENSE.txt). Visual Studio Code is a product of Microsoft, which neither makes nor endorses this project.
