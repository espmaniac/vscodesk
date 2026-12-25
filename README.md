# VSCodesk

**A fork of Visual Studio Code with windows on an infinite canvas, in the browser. Not made by Microsoft.**

Files, terminals and tools are windows that you move, resize, dock and minimize to icons. It works by itself, and can connect to your computer to use its files, terminals, git and extensions.

**Open it: https://espmaniac.github.io/vscodesk/**

## Connect it to your computer

Choose **Connect to Computer** at the bottom left, and run the command that it shows in a terminal:

```sh
curl -fsSL https://espmaniac.github.io/vscodesk/connect.sh | sh -s https://espmaniac.github.io/vscodesk/
```

It downloads a server to `~/.vscodesk` the first time (about 80 MB), and prints a link that opens the editor connected to your computer. The browser asks whether the site may reach devices on your network.

- For Macs with Apple silicon and Linux on x64.
- The server listens to this computer only, takes connections from this site only, and has a new key each time. Your files and commands do not pass through GitHub.
- Ctrl+C stops it. Delete `~/.vscodesk` to remove it.

## How it is published

The code is in [espmaniac/vscode](https://github.com/espmaniac/vscode), a fork of [Code - OSS](https://github.com/microsoft/vscode) under the [MIT license](https://github.com/espmaniac/vscode/blob/main/LICENSE.txt). The [Publish](.github/workflows/publish.yml) workflow of this repository builds the site and the servers from one commit of it, and keeps the servers as [releases](https://github.com/espmaniac/vscodesk/releases). Visual Studio Code is a product of Microsoft, which neither makes nor endorses this project.
