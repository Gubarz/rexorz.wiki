# Automation

## Put a recurring command on a shortcut

Suppose you often keep a log open next to your shell. On a host with `tail`, open a terminal in the folder containing the log, then open **Settings → Custom Actions → New Command**.

| Field | Value |
| --- | --- |
| Title | Follow app log |
| Action ID | `follow-app-log` |
| Command Arguments | `["tail", "-f", "app.log"]` |
| Placement | Split side by side |
| Working Directory | Current pane |

Replace `app.log` with your log’s filename. Choose **Test Run** to see new lines appear beside your shell. Press **Ctrl+C** in the log pane when you’re done. Choose **Save**, then **Record Shortcut** beside the saved action. You can also find it by title in the command palette.

## Open a tab with two terminals

Under **Settings → Custom Actions → New Lua Workflow**, the starter script already does this. The first line opens a tab. The second splits its terminal to the right.

```lua
rex.client.queue("client.tab.new", {})
rex.client.queue("pane.split.right", {})
```

Give it the title **Review workspace** and the ID `review-split`. **Test Run** executes it in the current workspace. **Save** checks the syntax using the Rex CLI and adds the workflow to the palette. [Rex Lua API](https://www.superlogical.com/rex/docs/reference/lua)

## Open a folder or return to a session from the shell

Run `rexorz --open-folders .` from a project directory. To open related directories together, pass several paths. Rexorz creates a local session with a tab for each folder. On Linux with the desktop entry installed, you can also choose **Open With → Rexorz** in your file manager.

Run `rex ls --short=false` to list sessions with their full IDs. Open a particular one with `rexorz --session SESSION_ID`, replacing `SESSION_ID` with the ID from the list. For a session on another machine, include the same connection option you normally use. [Remote hosts](Remote-hosts)

## Run the saved workflow from a script

`rex` is the Rex server’s CLI. `rexorz-headless` is the separate Rexorz tool for running saved Lua workflows and reading a pane. The source build includes it. To build just that tool from the Rexorz checkout, run `cargo build --release --locked --bin rexorz-headless`. The binary lands in `target/release`. The examples below assume it’s on your PATH.

Inside the Rex terminal you want to use, run `rex whoami --json` to find the session and block (pane) IDs. Run `rex client ls --short=false` on the same host to find the ID of your Rexorz window. Substitute these full IDs for the uppercase placeholders.

```sh
rexorz-headless run review-split --session SESSION_ID --client CLIENT_ID
```

**Copy CLI Command** on a saved Lua workflow copies the command with its ID. Supply the desktop client for a workflow that operates on a window. A server-only workflow can run without a desktop. Use `--args` with a JSON object to pass values to the script as `rex.args`.

For a one-off action, use `rex -C CLIENT_ID actions` to see what the window offers. For example, `rex -C CLIENT_ID do pane.split.right` splits its active pane. [Rex CLI reference](https://www.superlogical.com/rex/docs/reference/cli)

## Read a pane without taking it over

```sh
rexorz-headless --session SESSION_ID --block BLOCK_ID
rexorz-headless --session SESSION_ID --block BLOCK_ID --follow --json
```

The first command prints the visible terminal once. The second prints a JSON object whenever the visible text changes. Each object contains `session_id`, `block_id`, and `viewport`, an array of lines. Stop following with **Ctrl+C**. Plain-text follow output separates screens with a form feed. On Linux and macOS, add `--ssh buildbox` to observe a pane on an SSH host.
