# Installation

Install Rexorz on the computer where you want the window. Your shells run on a Rex server, which can be on that computer or on a remote host. Choose the archive for your desktop from the release's **Assets** list. [Rexorz releases](https://github.com/Gubarz/rexorz/releases)

## Windows

Extract `rexorz-windows-x86_64.zip` and open `rexorz.exe`.

For local terminals, sign in on the Rex Server for Windows installation page to get the server. Make sure `rex.exe` is on your PATH. If Rexorz was already open, restart it after installing the server. For remote terminals, connect to the server's HTTPS endpoint. [Windows server installation](https://www.superlogical.com/rex/docs/windows/installation) · [Remote hosts](Remote-hosts)

## Linux

On an x86-64 machine with Wayland or X11, open a terminal in the download folder and run

```sh
tar -xf rexorz-linux-x86_64.tar.xz
./rexorz-linux-x86_64
```

For local terminals, install Rex for your distribution. Rexorz can start your personal server once the `rex` command is available. For remote terminals, use SSH or HTTPS. [Linux server installation](https://www.superlogical.com/rex/docs/linux/installation) · [Remote hosts](Remote-hosts)

## macOS

The Mac release targets Apple Silicon and macOS 12 or later. Extract `rexorz-macos-arm64.zip`, move `Rexorz.app` to Applications, and open it. The release workflow cross-compiles the app on Linux and verifies the bundle’s ad-hoc signature. Native launch on macOS is unconfirmed.

For local terminals, install the Rex app in `/Applications` or `~/Applications`, or put the `rex` CLI on your PATH. [Rex installation for macOS](https://www.superlogical.com/rex/docs/installation)

## Open your first session

Start Rexorz. It looks for your personal server on launch. To use another machine, choose **Add Remote Host…** in the command palette and enter its address. [Remote hosts](Remote-hosts)

Select an existing session in the sidebar, or choose **New Session** to open a shell. Run `echo hello` to check that your shell accepts input. [Try splitting and reopening this session](Home#try-it-in-one-session)

If Rexorz shows **Local Server Setup**, open it to inspect the installation. You can return here through **Settings → Server → Manage Server Versions**. On Linux, a Rexorz-managed server lets you choose a signed version under **Release Channel**. If you installed Rex through a package manager, use that manager for updates.

## Build from source on Linux

Install Rust 1.96 or newer, Zig 0.17.x, and your distribution's native build tools. The Ubuntu release job uses Clang, pkg-config, and the development packages for Fontconfig, FreeType, Wayland, X11/XCB, and xkbcommon with X11 support. On Fedora the last package is `libxkbcommon-x11-devel`. The default Linux build downloads pinned Ghostty source and dependencies on first use.

From the repository root, run

```sh
make build
./target/release/rexorz
```

If Zig is outside your PATH, use `ZIG=/path/to/zig make build`. To add the desktop launcher and install both `rexorz` and `rexorz-headless` under `~/.local`, run `make install`. [Development and releases](Development-and-releases)
