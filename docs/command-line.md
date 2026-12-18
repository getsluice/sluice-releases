# Command line

[User guide](README.md) › Command line

The `sluice` command works with your saved sites from the terminal: it lists, copies, moves and deletes files, runs commands on your servers, and edits server files in your terminal's editor. You name a site, and Sluice logs in with what you saved, so a password never appears in the command. It works for scripts, AI tools and other programs too.

To work in a full screen instead, with your sites and their files as lists, type `sluice` on its own: see [Full screen in the terminal](full-screen.md).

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
| `sluice` | Opens your sites in a [full screen](full-screen.md). `sluice shop` opens one at once, and `sluice shop:/var/www` at a folder. |
| `sluice ls site:path` | Lists a folder. Without a path, the site's start folder. `-a` shows names starting with a dot too. |
| `sluice cat site:path` | Prints a file. Name several to print them one after another. |
| `sluice get site:path [local]` | Downloads files and folders. |
| `sluice put local site:path` | Uploads files and folders. |
| `sluice mkdir site:path` | Makes a folder. `-p` makes the folders above it too. |
| `sluice mv site:path site:path` | Renames or moves a file or folder. It never overwrites. |
| `sluice rm site:path` | Deletes a file. `-r` deletes folders too. |
| `sluice run site -- command` | Runs a command on the server. |
| `sluice shell site` | Opens a shell on the server in this terminal. `sluice shell site:/path` opens it in that folder. |
| `sluice edit site:path` | Edits a server file in this terminal. Every save uploads. Name several files to edit them together. |
| `sluice open site:path` | Brings Sluice forward with the site open in a new tab, at that folder. A file opens its folder with the file selected. |
| `sluice open` | Brings Sluice forward on its Sites tab. |
| `sluice sites` | Lists your saved sites: name, folder, type, what the command may do there, and login. |
| `sluice help` | Shows the commands. `sluice help rm` shows one command's options and examples. |
| `sluice --version` | Shows Sluice's version. |

Each command works on one site at a time, except `sluice edit`.

### Naming a site

Name a site as it appears in the Sites list. Capitals don't matter, so `sluice open "my shop"` finds "My shop". Put a name with spaces in quotes.

If two sites have the same name, the command lists them and asks you to rename one in Sluice. Sites you connect to without saving can't be named.

### Naming a file or folder

Put the path after the site name and a colon, such as `shop:/var/www/index.php`.

- A path starting with `/` is from the server's top.
- `~` is your login folder on the server, so `shop:~/notes.txt` is `notes.txt` in it.
- Anything else is from the site's **Folder to open after connecting**, or from your login folder if the site doesn't name one.

A site name can contain colons: the path starts at the first colon followed by `/` or `~`. If there isn't one, the command looks for a saved site's name before a colon.

## Copying files

`get` and `put` show in the window's **Transfers** tab like any other transfer, and go by the same rules as your system's own copy command:

- **Into a folder:** `sluice put a.txt shop:/var/www` puts `a.txt` inside `/var/www`, as that's a folder. So does a path ending in `/`.
- **Under a new name:** `sluice put new.conf shop:/etc/nginx/nginx.conf` uploads `new.conf` as `nginx.conf`.
- **Several at once:** `sluice get shop:/a.txt shop:/b.txt backup/` needs a folder to put them in.
- **Here:** `sluice get shop:/var/www/index.php` downloads into the folder you're in.
- **A whole folder** goes under its own name, with everything in it. So `sluice put . shop:/var/www` makes a folder there named after the one you're in.

The folder has to be there already. The command never makes one up from a mistyped path.

### When a file is already there

At a terminal, the command asks: overwrite it, skip it, keep both, overwrite only if the new one is newer, or cancel. A capital letter answers for all the rest.

To decide beforehand, add `--if-exists overwrite`, `skip`, `rename` or `newer`. In a script, without that option, the command stops at the first file already there, and says how many more weren't copied. It doesn't use **When a file exists** from Settings, so a script does the same thing on every computer.

## Deleting

`sluice rm` deletes from the server for good. Only a server that keeps deleted files itself, such as an S3 bucket with versions, can bring them back.

- A folder needs `-r`. At a terminal, the command asks once before it deletes one. `-f` doesn't ask, and passes over what isn't there.
- Every path is checked first. If one is wrong, nothing is deleted.
- The server's top level, your login folder and the folders above it are never deleted, and neither is an S3 bucket. A path ending in `.` or `..` is refused too, so a mistake in a script can't delete a folder you didn't name.
- A `*` is taken as it's written, as the server's files aren't known to your terminal. To use one, run the server's own command: `sluice run shop -- 'rm /tmp/cache-*'`.

## Running a command on the server

`sluice run shop -- uptime` runs `uptime` on the server and prints what it says. It works on SFTP and SCP sites, as those connect over SSH.

- **Where it runs:** in your login folder, or in a folder you name: `sluice run shop:/var/www -- git pull`.
- **Quotes and wildcards:** the words after `--` are joined with spaces and read by the server's shell, as `ssh` does. Put the whole command in quotes to keep quotes and wildcards for the server: `sluice run shop -- 'tail -n 50 /var/log/nginx/*.log'`.
- **Input:** `sluice run shop -- 'mysql shop' < backup.sql` sends a file to the command. A pipe works too. In a `while read` loop, add `< /dev/null` after the command, or it reads the rest of the loop's lines, as `ssh` does.
- **Passwords:** there's no terminal on the server's side, so a command that asks for a password, such as `sudo` on many servers, fails.
- **Stopping it:** Ctrl-C interrupts the command on the server too. A few servers ignore that.
- **If the connection drops,** nobody knows whether the command finished, and Sluice says so. It never runs a command twice.

## A shell on the server

`sluice shell shop` opens a shell on the server in your terminal, already logged in, in your login folder. Name a folder to start there: `sluice shell shop:/var/www`. Type `exit` to leave it.

It works on SFTP and SCP sites, needs **Full** access, and needs a terminal, so a script uses `sluice run` instead. Four shells can be open on one server at a time, the window's terminals included. It exits with the shell's own code, or with 255 when Sluice couldn't open it or the connection dropped.

## What each site allows

While the command is on, each saved site has **Command line access** in its form, below **Folder to open after connecting**:

![A site's form with Command line access set to Read only](images/site-form-access.png)

| Access | What the command can do there |
| --- | --- |
| **Full** | Everything. Sites start with this. |
| **Read only** | `ls`, `cat`, `get` and `open`. Nothing that changes the server, so no `edit`, `run` or `shell`. |
| **Off** | Nothing, and no other site is reached through it as a jump host. |

It holds for everyone who uses the command: you, your scripts and other programs. Sluice's window is never limited. A change holds from the next command.

Choose **Read only** for a server you only want to look at from the terminal, and **Off** for one whose files no program should read. Reading includes files that hold passwords, such as `.env`.

## In scripts

- **`--json`** prints one JSON object, whether the command worked or not. A failure is `{"error": {"code": "…", "message": "…"}}`. `sluice help ls` and the other commands' help show what each one prints.
- **A script is never asked anything.** When there's no terminal to ask in, or with `--no-input`, a command that would need an answer stops and says what to do instead. For example: "shop's identity hasn't been checked yet. Connect to it once in Sluice."
- To let a script use a site that asks for a login code, connect to it in Sluice's window and leave it open. The script then uses the same connection.
- **`sluice cat`** gives a file's exact bytes to a pipe or a file. At a terminal, it shows control characters as `^X`, so a file can't change how your terminal behaves.

## With AI tools

An AI tool that can run commands on your computer can work on your servers with `sluice`. You don't give it a login: it names a site, and Sluice logs in.

1. Choose what each site allows first, as above. **Read only** is a good start for a server you want help looking at. Give **Full** to the ones it may change.
2. Tell the tool about the command, for example: "Use the `sluice` command to work on my servers. Run `sluice help` first."

Keep in mind:

- **What a tool reads, it sends to the company that runs it.** That includes files it prints with `sluice cat`, and they can hold passwords. Set a site to **Off** if its files mustn't leave your computer and the server.
- Sluice never gives the tool your saved passwords.
- Sluice can't tell the tool from you, so a site's access holds for both. It also can't stop a tool that reaches the server another way, such as with your SSH keys.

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

While a command connects, the questions Sluice would ask in the window are asked in the terminal instead:

- a password, key passphrase or login code, typed without showing it;
- a server key Sluice hasn't seen, or one that has changed: "Trust this key and connect? [y/N]";
- a certificate that can't be verified: "Trust it and connect? [y/N]";
- a connection that isn't encrypted: "Connect anyway? [y/N]".

Return on its own answers no. If the question comes up while your editor is open, it waits until you quit the editor.

`sluice open` asks nothing in the terminal: the new tab asks in the window, as it does when you connect there.

## When Sluice isn't open

The command needs Sluice running. If it isn't, the command starts it in the background: its icon shows in the Dock, but it opens no window, and the terminal stays in front. Clicking its Dock icon opens the window as usual.

Sluice stays connected to a site for five minutes after the last command that used it, so the next one starts at once and a login code isn't asked for again. Changing the settings of the site, or of its jump host, closes that connection. A Sluice that a command started quits by itself a minute after it has nothing left to do: no connection kept, no window open, and no file being edited or copied.

The first command after a new version can take a few seconds while macOS checks the new app.

## Tab completion

In zsh, Tab completes the commands and the names of your sites after `sluice`, then site names after a command, and files on your computer for `get` and `put`. It doesn't complete paths on the server. It reads a list of names only, which Sluice keeps up to date while the command is on, and it never starts Sluice.

If Tab doesn't complete, add this line to `~/.zshrc` and open a new terminal window:

```
autoload -Uz compinit && compinit
```

## Exit codes

The command exits with:

| Code | Meaning |
| --- | --- |
| 0 | Done. |
| 1 | Failed: the connection, login or server refused, or one of several files did. |
| 2 | The command was typed wrongly, or the site isn't known or isn't unique. |
| 3 | The command is off, or Sluice couldn't be reached or started. |
| 4 | An edit didn't reach the server: it waits in Sluice. |
| 5 | The site's **Command line access** doesn't allow it. |
| 130 | Interrupted with Ctrl-C, or you answered no. |

`sluice run` exits with the server command's own code, so a script can check it, and `sluice shell` with the shell's. `sluice run` exits with 128 plus the signal's number when a signal ended the command, and with 255 when Sluice couldn't run it.

Results go to standard output, and progress and questions to standard error.

## Security

While the command is on, any program you run can use your saved sites through Sluice, as the command does. It can read, change and delete files on your saved servers and run commands there, as far as each site's **Command line access** allows, but it can't read your saved passwords. That's why the command is off until you turn it on. [Security and privacy](security-and-privacy.md#the-sluice-command) has the details.

If something doesn't work, see [Troubleshooting](troubleshooting.md#command-line).
