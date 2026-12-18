# Full screen in the terminal

[User guide](README.md) › Full screen in the terminal

Type `sluice` in a terminal, and Sluice fills it: your saved sites, then a server's files, all by keyboard. You can browse, copy, edit, rename, delete and search, open a shell on the server, and add or change the sites themselves.

![A site's files in the terminal, with this computer's files beside them and an upload under way](images/full-screen.png)

You need the `sluice` command turned on: see [Turn it on](command-line.md#turn-it-on).

## Start it

- `sluice` shows your saved sites.
- `sluice shop` opens the site "shop" at once, and `sluice shop:/var/www` at that folder. Put a name with spaces in quotes.
- A command's name comes before a site's, so open a site called "ls" from the list.

The terminal has to be at least 60 columns by 16 rows. In a smaller one, Sluice says so and waits: make the window bigger, and everything is as you left it.

In a script, or with its output sent elsewhere, `sluice` prints its help instead.

## The site list

Type a few letters of a site's name, folder or address to find it, then press Enter to connect.

| Key | What it does |
| --- | --- |
| Letters | Find a site. Esc shows them all again. |
| Enter | Connect. |
| Ctrl-N | Add a site. |
| Ctrl-E | Change the site. |
| Ctrl-X | Delete the site from Sluice. Nothing on the server is deleted. |
| Ctrl-T | Show the transfers. |
| F5 | Read the list again. |
| Esc | Quit. |

## A site's files

The last line always shows the keys you need most, and `?` shows them all.

| Key | What it does | Also |
| --- | --- | --- |
| ↑ ↓, PgUp PgDn, Home End | Move | `j` `k` |
| Enter | Open a folder, or show a file | F3 |
| Backspace | Go to the folder above | |
| Space, `a` | Select one, select all. A selected item has a `*`. | |
| `/` | Find a name in this list | |
| `g` | Go to a path. `~` is your login folder. | |
| `v` | Show a file | |
| `e` | Edit in your own editor | F4 |
| `u`, `d` | Upload, download | |
| `n` | Make a folder | F7 |
| `r` | Rename, or move by typing a path | F2 |
| `x` | Delete | F8 |
| `p` | Change permissions | |
| `f` | Find files in this folder and below | |
| `s` | Open a shell on the server, in this folder | |
| Tab | Show or hide this computer's files | |
| `t` | Show the transfers | |
| `o` | Change the order: by name, newest first, largest first | |
| `.` | Show or hide hidden files | |
| F5 | Read the folder again | Ctrl-R |
| Esc | Go back: from finding, then the selection, then to the site list | |
| `q` | Quit | |

A key works on what you selected, or on the line the cursor is on when nothing is selected. Deleting always asks first and names what goes. It can't be undone.

These work everywhere: F1 for help, Ctrl-L to draw the screen again, Ctrl-Z to go back to your shell for a while (`fg` comes back), and Ctrl-C to quit.

### Show and edit

- **`v`** opens the file in your pager: the one in `PAGER`, or `less`. Control characters are shown as `^X`, so a file can't change how your terminal behaves.
- **`e`** opens it in your editor: `VISUAL`, then `EDITOR`, then nano. Every save uploads. When you quit the editor, the result shows above the keys, and if the server's copy changed meanwhile, Sluice asks what to do. It's the same as [`sluice edit`](command-line.md#editing-in-the-terminal).

### Copy files

Press Tab to show this computer's files beside the server's, starting in the folder you typed `sluice` in. The left and right arrows change sides.

- **Download:** select files on the server's side and press `d`. They go to the folder on the other side. With that side hidden, Sluice asks where.
- **Upload:** select files on this computer's side and press `u`. They go to the folder shown on the server's side.

If a file is already there, Sluice asks: overwrite, skip, keep both, overwrite only if the new one is newer, or cancel. A capital letter answers for all the rest.

Copies go on while you browse, or open another site. The line above the keys shows what's moving. This computer's side is for copying: it opens folders and makes new ones, and leaves your own files alone otherwise.

### Transfers

`t` lists every transfer Sluice has, the window's included. Press `p` to pause one or go on with it, `r` to try a failed one again, `c` to cancel it, and `C` to clear the finished ones.

Copies you start here belong to this screen. If you quit while some are going, Sluice asks whether to stop them. To leave a long copy running, start it in Sluice's window.

### Find files

`f` looks for names in this folder and below, with `*` and `?`, as [Find in the window](terminal-and-find.md) does. Results show as they're found. Enter goes to a result in its folder, and Esc comes back to the results. `v`, `e` and `d` work on results too.

### Permissions

`p` shows who can read, write and run the item. Move with the arrows and press Space, or type the three digits, such as 644. For a folder, you can change everything inside it too. WebDAV and S3 sites have no permissions to change.

### A shell

`s` opens a shell on the server, already logged in, in the folder you're looking at. Type `exit` to come back. It needs an SFTP or SCP site, as those connect over SSH. From your own shell, `sluice shell shop:/var/www` does the same.

## Add and change sites

Ctrl-N and Ctrl-E open the site form, with the same fields as in the window. Press Enter on a line to change it, and Ctrl-S to save. A password is typed without showing it, and a saved one only says "saved".

Some things can only be done in Sluice's window, because any program you run can use the `sluice` command as you do:

- **Command line access** can be lowered here, but not raised.
- A **Read only** site can't be deleted here, and its address and login can't be changed.
- A new site can't have more access than a limited site with the same address and login.
- An **Off** site can't be opened, changed or deleted here, and no site can connect through it by typing its address as a jump host.
- If other sites connect through a site, how it connects can't be changed here.

When you change how a site connects, such as its address, port or login, Sluice forgets its saved password and the form says "type it again". Otherwise a program could send the password to a server of its own. [Security and privacy](security-and-privacy.md#the-sluice-command) has more.

## If something goes wrong

- **The connection drops:** the top line says "reconnecting…" and the list stays. If Sluice gives up, press F5 to try again.
- **Sluice quits:** the screen says so. Press Enter to start it again.
- **The terminal looks wrong after Sluice was killed:** type `reset` and press Enter. Sluice puts the terminal back however it ends, except when its process is killed outright.

Colours follow your terminal's own. To turn them off, set `NO_COLOR=1`.

More messages are explained in [Troubleshooting](troubleshooting.md#command-line).
