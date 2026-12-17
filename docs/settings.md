# Settings

[User guide](README.md) › Settings

Open Settings with ⌘, (Sluice › Settings…). It has four panes: **General**, **Editing**, **Transfers** and **Connections**. With one of their buttons in focus, ← and → move between them. Every change applies at once; there's no Save button.

## General

| Setting | What it does | Default |
| --- | --- | --- |
| Appearance | **Light**, **Dark**, or **Match Mac**, which follows your computer's appearance. | Light |
| Show hidden files | Shows files and folders whose names start with a dot, in every tab and in the folder tree. ⇧⌘. does the same. | Off |
| Tell me when a new version is available | Checks GitHub for a new version when Sluice starts and once a day after that. Turn it off to stop the check. | On |
| Command line: Allow the sluice command | Lets the `sluice` command use your saved sites from the terminal: read, change and delete files, and run commands. While it's on, so can other programs you run. Each site's form then has **Command line access**, which can limit that. See [Command line](command-line.md). | Off |

Below the command line setting, **Install the sluice Command…** adds the command to `/usr/local/bin` and ticks **Allow the sluice command**. Once it's installed, the button is **Remove the sluice Command**. The note under the button says whether the command is installed, and where.

![Settings, General: Appearance Light, Show hidden files and the new-version check ticked, and the command line allowed, with Install the sluice Command…](images/settings-general.png)

**Show Deleted Files**, for S3 sites, is in the View menu rather than here. It's off until you turn it on. See [S3 storage](s3-storage.md#deleted-files).

## Editing

![Settings, Editing: Open text files in Built-in editor, and apps chosen for other file types](images/settings-editing.png)

| Setting | What it does | Default |
| --- | --- | --- |
| Open text files in | **Built-in editor**, **Default text editor**, **VS Code**, or an app you choose with **Other App…**. | Built-in editor |
| Open these file types with | A table of file endings, such as `.png`, and the app that opens each. Use **+** and **−** to add and remove them. It applies whatever the setting above says. | Empty |

A file type is a dot, then up to 32 of a–z, 0–9, _, - and +. [Editing files](editing.md#which-app-opens-it) explains how Sluice picks the app.

## Transfers

| Setting | What it does | Default |
| --- | --- | --- |
| Transfers at the same time | How many uploads and downloads run at once, from 1 to 10. Saves from your editor always go first. | 3 |
| When a file already exists | **Ask**, **Overwrite**, **Skip**, **Rename** or **Only if newer**. | Ask |
| Download into | **The last folder used**, or a folder you pick with **Choose…**. | The last folder used |

The first time you download, **The last folder used** starts in your Downloads folder.

## Connections

![Settings, Connections: keepalives every 15 seconds, 5 reconnect tries, hosts in known_hosts trusted, and a default SOCKS5 proxy](images/settings-connections.png)

| Setting | What it does | Default |
| --- | --- | --- |
| Send keepalives every … seconds | How often Sluice checks that a connection is still there, from 5 to 300 seconds. Three missed replies count as a drop. Untick it to turn keepalives off. | On, 15 seconds |
| If a connection drops, try to reconnect … times | How many times Sluice tries to reconnect by itself, from 0 to 10. | 5 |
| Also trust hosts in ~/.ssh/known_hosts | Counts the server keys you already trust in your SSH `known_hosts` file, as well as those you've trusted in Sluice. | On |
| Default proxy for all sites | The proxy every site follows unless it sets its own: **None**, **Use the system's settings**, **SOCKS5** or **HTTP**. For SOCKS5 and HTTP, fill in **Proxy host** and **Port**, and **User** and **Password** if the proxy asks for a login. Each site can follow it, turn it off, or set its own. See [Jump hosts and proxies](jump-hosts-and-proxies.md#the-default-proxy). | None |

Connection settings count from the next connection, or the next check of a server's key.

The default proxy's password is saved encrypted, like a site's. While one is saved, the **Password** field says "Saved". Untick **Save password** to forget it.

## Settings for each site

Some settings belong to a site rather than to Sluice: the protocol, the encryption, the server path for WebDAV, the provider, bucket and storage class for S3, **Allow older encryption**, how you log in, the folder to open, and its jump host and proxy. They're in the site's form on the Sites tab. See [Sites](sites.md).
