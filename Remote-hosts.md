# Remote hosts

Connect Rexorz to the machine where your shell and programs run. You can keep a local project and a remote build open in the same client and use **Switch Host** in the command palette to move between them.

## Connect to a machine

1. Open the command palette and choose **Add Remote Host…**.
2. Enter the server address. An HTTPS endpoint such as `https://buildbox.example.ts.net` works from Windows, Linux, and macOS. For a Rex login server, include the account name, as in `https://dev@buildbox.example.ts.net`.
3. Give the host a name you’ll recognize, such as **Build box**, and press **Enter**. You can now pick that name from **Switch Host**.

On Linux and macOS you can also enter an OpenSSH alias such as `buildbox`, a destination such as `dev@buildbox`, or an SSH URL with a port and remote Rex socket path. Windows uses HTTPS for remote connections.

To go straight to a host when launching Rexorz, pass its address from your shell.

```sh
rexorz --endpoint https://buildbox.example.ts.net
```

For SSH or a local Unix socket on Linux and macOS, use one of these forms.

```sh
rexorz --ssh buildbox
rexorz --ssh ssh://dev@buildbox:2222/run/rex/server.sock
rexorz --socket /run/rex/server.sock
```

## Share a personal server over Tailscale

On the server you want to reach, open **Settings → Server → Tailscale** and enable **Serve over Tailscale**. If sign-in is required, choose **Open Sign-in** or **Get Sign-in Link**. Once the server is online, choose **Copy Address** under **Remote Access**. On the other desktop, paste it into **Add Remote Host…**.

For a phone or tablet on the same tailnet, choose **Pair Device with QR Code…** in the command palette and scan the code with Rex on that device. [Rex Tailscale setup](https://www.superlogical.com/rex/docs/linux/remote-access#built-in-tailscale)

## Move a file between your desktop and the host

| What you have | What to do in a writable terminal pane |
| --- | --- |
| A file on your desktop | Drop it into the pane or choose **Insert File…**. Rex uploads the file to the terminal’s host and inserts its path. |
| A file on the host you want to keep locally | Choose **Download File…**, browse to the file on the host, then choose where to save it on your desktop. |
| A path on the host you need for a command | Choose **Insert Path…** to browse the host and insert the selected path into your command. |

For a quick read, **Ctrl+Shift-click** a file path printed in a focused terminal to preview it in Quick Look. On macOS you can also use **Cmd+Shift-click**.

## Open a remote web service in your browser

If a service in a writable SSH pane prints a link such as `http://localhost:3000`, **Ctrl-click** it. Rexorz opens a local port forward and sends the browser to the forwarded address.

If you’ve lost the link, choose **Show Listening Ports…**. On Rex servers with API revision 15 or later, this lists the ports reported by the session’s terminals. Select a row to copy its address or, for an eligible SSH listener, choose **Forward & Open**.

For a service you stop and restart during development, choose **Forward Port… → Forward a port…**, enter its port (for example, `3000`), and use the local URL Rexorz reports. The manual forward stays open when the service stops. To close it, open **Forward Port…** in the same window and choose **Stop forwarding** for that address.

## Choose an SSH key provider

On Linux and macOS, **Settings → Remote Hosts → SSH Agent** defaults to **System**, which lets OpenSSH use your usual configuration and environment. You can select **1Password**, **Bitwarden**, **GnuPG**, or **YubiKey Agent**. If the socket lives somewhere else, select **Custom** and enter its full path under **SSH Agent Socket**.

Choose **Check Again** under **SSH Agent Status** to see whether the socket responds and how many keys it offers. Reopen the saved host to try the connection. [OpenSSH agent configuration](https://man.openbsd.org/ssh_config#IdentityAgent)
