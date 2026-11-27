# Terminal output and activity

## Find the error that scrolled away

Click the pane where the command ran and open **Find…** with **Super+F**. On Windows, Super is the Windows logo key. On macOS, use Command. Type a distinctive piece of output, such as a failing test name. The match count shows how often it appears in that pane’s terminal history. **Enter** moves to the next match, **Shift+Enter** goes back, and **Esc** closes Find.

If you remember *which command* produced the output, try **Jump to Previous Prompt** from the command palette. **Super+↑** and **Super+↓** step between prompts when your shell marks them in the terminal history. Find also works in output without prompt marks.

## Copy several lines from a busy terminal

Copy Mode holds your place while the program keeps printing. You can select a whole stack trace without chasing new lines down the screen.

1. Focus the terminal and choose **Enter Copy Mode** from the palette, or press **Super+Shift+C**.
2. Use **Page Up** and the arrow keys to reach the first line. Press **Shift+V** to start selecting whole lines, then **↓** to extend the selection.
3. Press **y** to copy the selection and return to the live terminal. To leave without copying, press **Esc**.

For a URL in old output, move the Copy Mode cursor onto the link. **Ctrl+O** opens it and **Ctrl+P** previews it.

## Find the pane waiting for an answer

When a program reports its status to Rex, **Activity** can show that it’s working, blocked, done, or has hit an error. Open **Toggle Activity** from the palette. Choose an entry to go to the pane that reported it.

If several jobs need input, choose **Jump to Oldest Blocked Pane**. It checks connected hosts, so you can answer a waiting prompt even when you’ve forgotten which machine or tab it’s on. Choose **Show Activity by Session** to group entries by where they’re running, or **Show Activity by Priority** to bring blocked work to the top.
