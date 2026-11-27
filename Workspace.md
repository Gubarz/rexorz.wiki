# Workspace

A **session** keeps a job together on one Rex server. Each **tab** gives you a separate view of that job. Split a tab into **panes** when you want to see two things at once.

## Put two terminals side by side

With your editor open in one pane, choose **Split Pane Right** from the command palette. Run your tests in the new shell. Drag the divider to give the output more room, or double-click the pane header to fill the tab. Double-click again to see both panes.

Choose **New Tab** when you want a whole tab for another part of the job. Right-click its name in the sidebar and choose **Rename Tab**.

To rearrange a running terminal, drag its header to the edge of another tiled pane. Dropping in the center swaps the two panes within the same tab. You can also drop it on another tab or drag it into another Rexorz window connected to the same server. Its shell and running programs go with it.

For a terminal that sits over the others, use **Pop Out** on the pane header. Drag it near an edge or corner to snap it into place. **Pop In** returns it to the tiled layout.

If your typing lands in the wrong pane as you move the pointer, turn off **Settings → Interface → Focus Follows Mouse**. To make log text easier to read across the room, adjust **Settings → Terminal → Font Size**.

## Leave a job running and come back

Close the **desktop window** when you’re done watching a build or log. Rex keeps the session and its programs running on the server. Later, open Rexorz, connect to the same host, and pick the session by name in **Change Session…**. You can do this from another computer that can reach the host.

**Close Pane**, **Close Tab**, and **Close Session** remove work from the server workspace. If you just closed a pane or tab by mistake, open the palette and choose **Undo Close**. This is available on servers that support it.

## Open a project by folder

In **Change Session…**, choose **Manage Projects…**. Use **Pin Folder…** for a directory you visit often. If you keep several repositories under one directory, use **Add Project Root…** and enter its full path. Its immediate subfolders become choices in the picker. For a remote root, open a terminal on that host so Rexorz can list its folders.

Next time, type the folder name in **Change Session…**. Selecting it opens the associated session or starts one in that folder. You can rename the session and still find it by project.

## Keep a spare shell for logs

Open **Scratchpads…** in the command palette, type `logs`, and choose **Create logs**. Run a log viewer in the floating terminal. While it’s focused, open **Scratchpads…** again and choose **Hide logs**. Later, choose **Show logs** from any tab in that session. Rexorz takes you back to the same running shell, even after you’ve closed and reopened the desktop window.

## Start a new session with a familiar layout

Arrange your tabs and panes, then choose **Save Current Session as Layout…**. Give the template a name. Turn on **Include working directories** if you want the new shells to start in those folders. Choose **Save**.

**New Session with Layout…** creates fresh panes with the saved names, splits, and floating positions. To run a command in a new pane automatically, add its startup command to the template’s JSON in **Settings → Layouts**. You can also set a default layout for all new sessions or choose one for a specific host.

For finding a line that scrolled away or seeing which pane needs attention, see [Terminal output](Terminal-output). For the keys behind these actions, see [Keyboard shortcuts](Keyboard-shortcuts).
