# Command line

[User guide](README.md) › Command line

The `sluice` command opens your saved sites and edits server files from the terminal. It works through Sluice, so it uses your saved sites, saved passwords and trusted server keys, and every save uploads as it does in the window.

## Turn it on

1. Open Settings › General.
2. Choose **Install the sluice Command…**. If your computer asks for your password, that's so Sluice can add the command to `/usr/local/bin`. Installing also ticks **Allow the sluice command**, and the note under the button says "Installed at /usr/local/bin/sluice."
3. Open a new terminal window, and type `sluice sites` to check it works.

Install from the copy of Sluice in your Applications folder. From anywhere else, Sluice says "Move Sluice to your Applications folder first, then install the command."

Installing adds two links into Sluice: the command, and its Tab completion for zsh. They follow the app, so updating Sluice updates the command too. Sluice never replaces a `sluice` command that isn't its own. If another program already uses the name, Sluice leaves it alone and says so.

To take the command away, choose **Remove the sluice Command**, which removes only Sluice's own links. To stop it working without removing it, untick **Allow the sluice command**.

## The commands

| Command | What it does |
| --- | --- |
| `sluice edit site:path` | Edits a server file in this terminal. Every save uploads. Name several files to edit them together. |
| `sluice open site:path` | Brings Sluice forward with the site open in a new tab, at that folder. A file opens its folder with the file selected. |
| `sluice open site` | Opens the site at its start folder. |
| `sluice open` | Brings Sluice forward on its Sites tab. |
| `sluice sites` | Lists your saved sites: name, folder, type and login. |
| `sluice sites --json` | The same list as JSON, for scripts. |
| `sluice help` | Shows the commands. |
| `sluice --version` | Shows Sluice's version. |

### Naming a site

Name a site as it appears in the Sites list. Capitals don't matter, so `sluice open "my shop"` finds "My shop". Put a name with spaces in quotes.

If two sites have the same name, the command lists them and asks you to rename one in Sluice. Sites you connect to without saving can't be named.

### Naming a file or folder

Put the path after the site name and a colon, such as `shop:/var/www/index.php`.

- A path starting with `/` is from the server's top.
- `~` is your login folder on the server, so `shop:~/notes.txt` is `notes.txt` in it.
- Anything else is from the site's **Folder to open after connecting**, or from your login folder if the site doesn't name one.

A site name can contain colons: the path starts at the first colon followed by `/` or `~`.

## Editing in the terminal

`sluice edit shop:/etc/nginx/nginx.conf` downloads a private copy of the file and opens it in your terminal's editor, the same way `git` picks one:

1. the editor named in `VISUAL`;
2. otherwise the one in `EDITOR`;
3. otherwise nano.

To use vim for one edit, type `EDITOR=vim sluice edit shop:/etc/hosts`. To use it every time, add `export EDITOR=vim` to `~/.zshrc`.

If it takes more than a moment to connect, the command says "Connecting to shop…" first.

While the file is open, every save uploads straight away, as with any edit in Sluice, and shows in the window's **Transfers** tab. The Editing tab lists the file as open in your editor, such as "Editing in nano".

### When you quit the editor

The command uploads anything not yet uploaded, then prints one line for each file:

| Line | What it means |
| --- | --- |
| Saved nginx.conf to shop ✓ | The server has your changes. |
| nginx.conf: no changes | You didn't change the file, so nothing was uploaded. |
| nginx.conf isn't on the server yet: shop can't be reached. … | The save couldn't reach the server. Sluice keeps it in its Editing tab and tries again for 10 minutes, then when you next use the site or press **Upload**. |
| nginx.conf wasn't saved: (why). Your changes wait in Sluice's Editing tab. | The server refused the save, for example because you can't write to the file. |
| nginx.conf wasn't uploaded; it waits in Sluice. | The server's copy had changed and you chose Cancel. See below. |
| Kept the server's copy of nginx.conf; yours is in the Trash. | The server's copy had changed and you kept it. |
| nginx.conf was saved, but the server's copy changed again at the same moment. Check it. | Another program wrote the file just as Sluice saved it. Look at the file to see whose change is there. |
| Sluice quit while nginx.conf was open. Your copy is kept; open Sluice to upload it. | Sluice quit before you quit the editor. When it next opens, the Sites tab offers to upload your copy. |

Once the command has finished, Sluice removes its copy of each file that has nothing left to upload.

If you press Ctrl-C while the last save is still on its way, the command stops and says "Sluice carries on uploading in the background." The save still goes.

### When the server's copy has changed

If someone changed the file on the server while you were editing it, Sluice asks when you quit the editor. It never prints over your editor while it's open.

```
The server's copy of nginx.conf changed since you opened it.
  [o] Overwrite the server's copy with yours
  [k] Keep the server's copy (yours goes to the Trash)
  [d] Show the differences
  [c] Cancel: keep yours in Sluice, not uploaded
Choose o, k, d, c:
```

**Show the differences** prints the changes between the server's copy and yours, then asks again. If the file has gone from the server, you can only upload yours or cancel. A cancelled file waits in Sluice's Editing tab, with **Upload** and **Discard**, as in [Editing files](editing.md#edits-that-havent-reached-the-server).

### Editors that return straight away

Some editors hand the file to a window and return at once, such as `code` without `--wait`. When the editor returns within 2 seconds without changing anything, Sluice keeps editing the file: saves from that window still upload. The command says so, and the file stays in the Editing tab until you choose **Stop** there. To have the command wait, use an editor that waits, such as `EDITOR="code --wait"`.

### What the command won't edit

- A file that isn't on the server. The command doesn't create files.
- A file that isn't text: "… isn't a text file, so it can't be edited in the terminal."
- A file that's already open for editing, in the window or another terminal: "… is already open in … Finish there first."
- A file with changes that haven't reached the server yet: "… has changes that haven't reached the server yet. Open Sluice to upload or discard them."

If you name several files and one is refused, nothing opens.

While a file is open in the terminal, Sluice's window won't open, stop or discard it, so nothing changes the copy under your editor. The window says "… is open in nano from the command line. Finish there first."

## Questions in the terminal

While `sluice edit` connects, the questions Sluice would ask in the window are asked in the terminal instead:

- a password, key passphrase or login code, typed without showing it;
- a server key Sluice hasn't seen, or one that has changed: "Trust this key and connect? [y/N]";
- a certificate that can't be verified: "Trust it and connect? [y/N]";
- a connection that isn't encrypted: "Connect anyway? [y/N]".

Return on its own answers no. If the question comes up while your editor is open, it waits until you quit the editor.

`sluice open` asks nothing in the terminal: the new tab asks in the window, as it does when you connect there.

## When Sluice isn't open

The command needs Sluice running. If it isn't, the command starts it in the background: its icon shows in the Dock, but it opens no window, and the terminal stays in front. That Sluice quits by itself a minute after the last command finishes, unless a window is open or a file is still being edited or uploaded. Clicking its Dock icon opens the window as usual.

The first command after a new version can take a few seconds while macOS checks the new app.

## Tab completion

In zsh, Tab completes site names after `sluice open` and `sluice edit`, and the commands after `sluice`. It reads a list of names only, which Sluice keeps up to date while the command is on, and it never starts Sluice.

If Tab doesn't complete, add this line to `~/.zshrc` and open a new terminal window:

```
autoload -Uz compinit && compinit
```

## Exit codes

For scripts, the command exits with:

| Code | Meaning |
| --- | --- |
| 0 | Done. |
| 1 | Failed: the connection, login or server refused. |
| 2 | The command was typed wrongly, or the site isn't known or isn't unique. |
| 3 | The command is off, or Sluice couldn't be reached or started. |
| 4 | An edit didn't reach the server: it waits in Sluice. |
| 130 | Interrupted with Ctrl-C. |

Results go to standard output, and progress and questions to standard error.

## Security

While the command is on, any program you run can use your saved sites through Sluice, as the command does. It can open and edit files on your saved servers, but it can't read your saved passwords. That's why the command is off until you turn it on. [Security and privacy](security-and-privacy.md#the-sluice-command) has the details.

If something doesn't work, see [Troubleshooting](troubleshooting.md#command-line).
