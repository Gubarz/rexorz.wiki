# Rexorz

Rexorz gives you a window into the terminals running on a Rex server. That server can be on your own computer or on another machine. If a build takes an hour, you can close the desktop window, reconnect to the same server later, and see how it went.

Start with the [installation guide](Installation) for Linux, Windows, or Apple Silicon Macs.

**Open the command palette** with **Super+Shift+P** on Linux, **Win+Shift+P** on Windows, or **⌘+Shift+P** on macOS. Type a word like `split` or `find` to see matching actions. [Keyboard shortcuts](Keyboard-shortcuts)

## Try it in one session

1. Once connected, open **Command Palette** in the toolbar and choose **New Session**. Use **Rename Session** to give it a name you’ll remember.
2. Run `echo first terminal`. Open the palette again and choose **Split Pane Right**. You now have two shells side by side. Try a command in the new one while the first stays visible.
3. Close the desktop **window**. When you reopen Rexorz and connect to the same server, choose **Change Session…** and select your session by name. Both panes and the line you printed are still there while the server keeps the session running.

![A Rexorz window with sessions in the sidebar, tiled terminals, and a floating pane](workspace.png)

## Where to go next

| When you want to… | Guide |
| --- | --- |
| Return to a project, keep a log pane handy, or reuse a layout | [Workspace](Workspace) |
| Find an error that scrolled away or see which pane needs input | [Terminal output and activity](Terminal-output) |
| Connect to another machine, copy a file back, or open a remote web service | [Remote hosts](Remote-hosts) |
| Run a familiar sequence with one shortcut or read a pane from a script | [Automation](Automation) |
| Build from source, run the checks, or package a release | [Development and releases](Development-and-releases) |
