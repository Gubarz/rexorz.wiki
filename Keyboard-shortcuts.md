# Keyboard shortcuts

**Super+Shift+P opens the command palette.** Type part of an action name, such as `split` or `rename`, select an action, and press Enter. You can also click **Command Palette** in the toolbar.

**Super** means the Windows logo key on Windows, the Super key (often marked with the Windows logo) on Linux, and Command (⌘) on macOS. These are the default bindings.

## Everyday shortcuts

| What you want to do | Keys |
| --- | --- |
| Find a session or project | Super+K |
| Start a new session | Super+Shift+N |
| Open a new tab | Super+T |
| Switch to the next or previous tab | Ctrl+Tab or Ctrl+Shift+Tab |
| Split the current pane to the right | Super+D |
| Split below the current pane | Super+Shift+D |
| Focus the next or previous pane | Super+] or Super+[ |
| Zoom the current pane or restore its split view | Super+Shift+Enter |
| Search the focused terminal’s output | Super+F |
| Enter Copy Mode | Super+Shift+C |
| Open Settings | Super+, |

For a worked example, see [Find and copy terminal output](Terminal-output).

## Change a shortcut

Open **Settings → Shortcuts** and search for the action by name. Click its current keys, or **Assign** if the action has no binding. Press the combination you want and choose **Save**. **Reset** on that row restores the original binding. This is also where you can pick the tmux or Zellij key preset.

## Show or hide Rexorz from another app on Linux

In your desktop environment’s keyboard settings, add a custom shortcut. Set its command to `rexorz --toggle-visibility` and assign an unused combination such as **Ctrl+Alt+R**. If you run the extracted archive directly, use the full path to `rexorz-linux-x86_64` followed by `--toggle-visibility`.

Press the shortcut from another app to bring Rexorz forward. Press it again with Rexorz focused to hide the window.
