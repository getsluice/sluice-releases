# Troubleshooting

[User guide](README.md) › Troubleshooting

## macOS says it can't check Sluice

Sluice isn't notarised by Apple yet, so the first time you open a new version, macOS asks you to confirm it.

1. Try to open Sluice from the Applications folder once, so macOS knows about it.
2. Open System Settings and go to Privacy & Security.
3. Choose **Open Anyway** next to Sluice.
4. Confirm with your password or Touch ID if macOS asks.

You do this once for each new version.

## "This server only offers encryption that's too old for Sluice to use."

Some older servers and devices offer only older encryption.

- If Sluice says "This server only offers older encryption. To connect, turn on Allow older encryption in this site's settings.", do that: tick **Allow older encryption** in the site's form, then connect again.
- If it says the encryption is too old for Sluice, even with **Allow older encryption** on, the server offers only methods so old that Sluice can't use them at all. Update the server's SSH or TLS settings, or the device's firmware, to offer something newer.

## "SCP (no SFTP here)" in the status bar

This isn't a problem. The site is an SFTP site, but its server has no SFTP, so Sluice carried on over SCP on the same connection. Everything works as it does over SFTP, except that a transfer cut off partway starts that file again from the beginning.

If you know a server has no SFTP, you can choose **SCP** in its site's **Protocol** menu.

Related messages:

- "This server doesn't offer SCP. Choose SFTP for this site instead." means an SCP site's server has no SCP. Choose **SFTP**.
- "This server has neither SFTP nor SCP, so Sluice can't open it." means the server lets you log in over SSH but offers no way to work with files. If it offers FTP, try an FTP site.
- "This account isn't allowed to log in over SSH, so SFTP can't start. Turn on SSH access for it in your hosting panel." means your user name and key or password were accepted, but the server won't start anything for this account. Hosting companies often switch SSH off for an account until you turn it on. Look in your hosting control panel for "SSH access" or "shell access", turn it on, and connect again. For an SCP site, the message says SCP instead of SFTP.

## "This server lets Sluice copy files but not list folders, so Sluice can't open it."

Some accounts may copy files but can't run commands on the server. Over SCP, Sluice needs to run commands to list folders, so it can't browse with an account like that. Ask the server's administrator to turn on SFTP for the account, or to let it run a shell.

## "The server has too many connections open. Try again later."

Many FTP servers limit how many connections one account can have at once. Sluice shares up to four connections for each FTP site: one for browsing, one kept for saves, and two for transfers. When a server allows fewer, Sluice uses fewer, and a save still goes first.

If you see this message, the server already has as many connections as it allows, and refused Sluice's. Other connections may be using up its limit, such as another FTP app, or another computer using the same account. Close them, wait a moment, and try again.

## FTP connections that won't encrypt

"This server doesn't offer encrypted FTP this way." means the server didn't accept the **Encryption** you chose. The message suggests the other TLS choice. Try it first. Choose **None (not encrypted)** only if the server offers nothing else and you trust the network, because your password and files can then be read on the way.

## WebDAV

These messages are about WebDAV sites. [Sites](sites.md#webdav-sites) explains the WebDAV fields.

### "This server doesn't offer WebDAV browsing at …"

The full message is "This server doesn't offer WebDAV browsing at (server path). Check the server path in this site's settings." Sluice reached the server, but found no WebDAV folder at the **Server path**.

- Check the site's **Server path**. On Nextcloud, for example, it's usually `/remote.php/dav/files/` followed by your username, such as `/remote.php/dav/files/alice`.
- If you have the server's full WebDAV address, paste it into **Host**, and Sluice fills in the server path from it.
- An empty server path means the top of the server, which is shown as `/` in the message. Many servers keep their WebDAV folders lower down.
- If the path is right, the server may not offer WebDAV at all, or not to your account. Ask its administrator.

### WebDAV connections that expect the other encryption

- "This server expects HTTPS on this port. Choose HTTPS (recommended) for this site." means the site is set to **HTTP (not encrypted)**, but the server wants HTTPS. Choose **HTTPS (recommended)** in the site's **Encryption** menu.
- "This server doesn't answer HTTPS on this port. Check the port, or choose HTTP if you trust the network." means the site is set to **HTTPS (recommended)**, but the server didn't answer in HTTPS. Check **Port** first: HTTPS is usually on 443. Choose **HTTP (not encrypted)** only if the server offers nothing else and you trust the network, because your password and files can then be read on the way.

### WebDAV redirects

Sluice follows a server's redirect only when it stays on the same server, with the same encryption. [Security and privacy](security-and-privacy.md#redirects-webdav) explains why. Otherwise it stops, with one of these messages:

| Message | What to do |
| --- | --- |
| The server tried to send Sluice to (address), another address. If that's the right one, put it in this site's settings. | The server sent Sluice to another server or another port. If you know the address is right, put it in the site: you can paste the whole address into **Host**. If you don't recognise the address, leave the site as it is, and ask the server's administrator. |
| The server tried to send Sluice to another address, but didn't say which. Check this site's settings. | The server sent Sluice elsewhere without naming the address. On S3, check the site's **Region** and **Endpoint**. |
| The server tried to send Sluice to (address), which isn't encrypted, so Sluice stopped. | The site uses HTTPS, and the server tried to move the connection to plain HTTP. This is usually a mistake in the server's settings, so tell its administrator. Sluice never follows such a redirect. |
| The server sends Sluice to (address), its encrypted address. Choose HTTPS (recommended) for this site. | Choose **HTTPS (recommended)** in the site's **Encryption** menu. The port moves to 443, unless you've typed a port of your own. If the address in the message names another port, type that port. |
| The server sent Sluice from address to address too many times. | The server redirected Sluice more than five times in a row. Check the **Server path**, and tell the server's administrator if it keeps happening. |

### "Sluice can't log in to this server yet."

The server accepts only kinds of login that Sluice doesn't offer yet:

- "Sluice can't log in to this server yet. It only accepts Kerberos single sign-on, which Sluice doesn't offer." Sluice can make a Windows login (NTLM) with a password, but this server accepts only Kerberos.
- "Sluice can't log in to this server yet. It asks for a kind of login Sluice doesn't offer, such as OAuth."

Sluice logs in to WebDAV with a password, by Basic, Digest or Windows login (NTLM). Ask the server's administrator whether the server can also accept one of those.

### Nextcloud accounts with two-step login

If your Nextcloud account uses two-step login, Nextcloud doesn't accept your usual password over WebDAV, and Sluice says "The server didn't accept the username, password or key."

Make an app password for Sluice instead. In Nextcloud, open Settings, then Security, and create an app password under Devices and sessions. Then type that app password in the site's **Password**, with your usual username.

### "The server says this item is locked, perhaps because someone has it open. Try again later."

Another app or person has locked the file or folder on the server, for example while editing it. Sluice doesn't lock files itself. Wait until they're done, then try again.

### "There isn't enough space on the server for this."

The server, or your account's share of it, is full. Free some space on the server, or ask its administrator for more, then try again.

### "The server won't take a file this large."

The server limits how big a file can be. Ask the server's administrator whether the limit can be raised.

### "The server is busy, or down for maintenance. Try again later."

The server said it's too busy to answer, or that it's down for maintenance. Wait a while, then try again.

S3 sites show this message too, when the storage is busy or asks Sluice to slow down.

## S3

These messages are about S3 sites. [Sites](sites.md#s3-sites) explains the S3 fields, and [S3 storage](s3-storage.md) explains storage classes, archives and versions.

### "These access keys aren't known to the server."

The server doesn't know the **Access key ID**.

- Check the access key ID in the site's form. Copy it again from your provider, without spaces.
- Check **Provider** and its fields. Keys made with one provider don't work at another.
- The keys may have been deleted or turned off. If so, make new ones in your provider's console.

### "The secret access key is wrong."

The server knows the access key ID, but the secret doesn't go with it. Sluice asks for the secret again, saying "The server didn't accept the secret access key. Try again." After three tries, it stops with this message.

Copy the secret again, whole, from where you keep it. If you no longer have it, make new keys in your provider's console, and type both parts in the site's form.

### "This computer's clock is … minutes off, and S3 refuses requests until it's right."

The full message says how far off the clock is, such as "This computer's clock is 20 minutes off, and S3 refuses requests until it's right." S3 refuses requests whose time is too far from its own.

Open System Settings, go to General, then Date & Time, and turn on **Set time and date automatically**. Then connect again.

### "These keys can't list buckets. Enter the bucket's name in the site."

The site's **Bucket** is empty, so Sluice asked for every bucket, but your keys aren't allowed to list them. Keys made for one bucket often can't. Type the bucket's name in the site's **Bucket**, then connect again.

### "There's no bucket called … here."

The full message is "There's no bucket called (name) here. Check the bucket's name in this site's settings." When Sluice can't tell the name, it says "There's no such bucket here. Check the bucket's name in this site's settings."

- Check the spelling of the site's **Bucket**. Bucket names are in lowercase.
- Check **Provider** and its fields, such as **Region**. The bucket may be with another provider, account or region.

### "This bucket is in another region. Check the region in this site's settings."

Choose the bucket's region in the site's **Region**. On Amazon S3, Sluice finds a bucket's region by itself, so you'll see this mostly with other providers.

### "These access keys don't have permission for …"

The full message names the file or folder, such as "These access keys don't have permission for /shop-backups/2026." Your keys reach the storage, but aren't allowed to do that there.

Ask whoever manages the keys to allow it, or use keys that are allowed. In a folder's row, the other files go on, and the row lists the ones refused at the end.

### "The session token is wrong or has run out. Enter a new one in this site's settings."

Temporary keys last for a limited time, and then their session token runs out. Get new temporary keys from your provider. Type the new **Access key ID**, **Secret access key** and **Session token** in the site's form, because they go together. For keys that aren't temporary, leave **Session token** empty.

### "This file is archived. Bring it back first."

The file is in Glacier Flexible Retrieval or Glacier Deep Archive, or in an Intelligent-Tiering archive tier. S3 can't send it until it's brought back.

1. Choose **Bring Back** on the transfer's row, or right-click the file and choose **Bring Back from Archive…**.
2. Choose a speed and how many days to keep the copy, then choose **Bring Back**.
3. Once the **Class** column says "Back until …", download the file again.

A folder with archived files in it can't be renamed until they're back. Sluice then says, for example, "3 files in this folder are archived, so it can't be renamed yet. Bring them back from the archive first." [S3 storage](s3-storage.md#archived-files) explains more.

### "The file changed while it was uploading."

The file on your computer changed while Sluice was sending it, for example a backup that was still being written. Wait until the file is finished, then choose **Retry**. The upload starts again from the beginning, and its old parts are cleared from S3.

### "The downloaded file doesn't match the copy on the server."

Sluice checks every download from S3. This one didn't match what S3 stored, even after a second try from the start, so Sluice didn't put it in place. Choose **Retry**. If it keeps happening, please [report it](#report-a-problem).

### "What reached S3 didn't match the file …"

There are two messages:

- "What reached S3 didn't match the file, so S3 didn't keep it." The file was damaged on the way, and S3 refused it. Choose **Retry**.
- "What reached S3 didn't match the file. Save or upload it again to replace the copy there." This server doesn't check uploads as they arrive, so Sluice checked afterwards. The damaged copy is on the server until you save or upload the file again.

### "This file is locked by its bucket's retention settings."

The bucket uses Object Lock, and the file is kept by a retention period or a legal hold, so S3 refused the change. The file's Properties show its **Retention** and **Legal hold**. Wait until the retention ends, or ask the bucket's owner.

### "S3 takes files of up to 5 TB, and this one is larger."

S3 can't keep a file this big. Split it into smaller files, then upload those.

### "This file is encrypted with your own key, which Sluice doesn't have."

The file was uploaded by another app with an encryption key of its own. Without that key, Sluice can't read it, copy it or change its class. Use the app that uploaded it.

### "Fast bring-backs aren't available right now. Choose Standard or Bulk."

Amazon has no room for Fast bring-backs at the moment. Choose **Standard** or **Bulk**, or try **Fast** again later.

### "Versioning is suspended in this bucket, so making this version current would replace another version for good."

Sluice doesn't make that version current, because another version would be lost. Use **Download…** to get the version instead. Or turn versioning back on in your provider's console, then try again.

### "The file changed on the server while it was being renamed, …"

The full message is "The file changed on the server while it was being renamed, so both names are kept: the new one has the file as it was copied, and the old one has the change." Look at both files, keep the one you want, and delete the other.

### S3 transfers that can't carry on from where they stopped

An S3 upload carries on from the parts already sent, after a pause, a lost connection or a quit. Sometimes it can't:

- "The file changed since its upload stopped, so it can't carry on from there." The file on your computer has changed since the upload stopped.
- "S3 no longer has the parts of this upload, so it can't carry on from there." The parts were cleared, for example with **Clear** in the bucket's Properties, or by a rule set on the bucket.

For both, the row has **Upload Again**, which sends the file from the start, and **Discard**, which cancels the upload and clears its parts. In a folder upload, such files go again from the start by themselves.

A remembered transfer can also say "This site's bucket or address has changed since the transfer stopped, so it can't carry on from there." The site's **Bucket**, or its **Provider** or the provider's fields, were changed after the transfer stopped. Cancel the transfer, and start it again.

### Good to know

- Sluice doesn't create or delete buckets, or change their settings. Do that in your provider's console.
- Only S3 uploads and S3 folder renames, on saved sites, carry on after a quit. Downloads, and transfers on other kinds of site, are cancelled at quit as before.
- When you rename a folder, its files of up to 5 GB take the bucket's default encryption. A file you rename on its own keeps its encryption.
- S3 has no terminal, and no permissions or owners.

## Logging in

| Message | What to do |
| --- | --- |
| The server didn't accept the username, password or key. | Check the username, and the password or key. Sluice gives you three tries at a password. On Nextcloud, see [Nextcloud accounts with two-step login](#nextcloud-accounts-with-two-step-login). |
| This file isn't a private key Sluice can read. Use an OpenSSH, PEM or PuTTY .ppk private key. | Choose the private key, not the `.pub` file. |
| Sluice couldn't read the key file … | Check that the file is there and that your account can read it. |
| No SSH agent is running. Start one, or choose a key file instead. | Start your SSH agent, or enter its socket in **Agent socket**. |
| The SSH agent has no keys loaded. Add one, or choose a key file instead. | Add a key to the agent, for example with `ssh-add`. |
| Connection cancelled because the server's identity wasn't trusted. | You cancelled the server's key question. Connect again and check the fingerprint. See [Security and privacy](security-and-privacy.md). |
| Can't store passwords securely on this Mac. | Sluice couldn't use your keychain. Choose **Always Allow** if macOS asks about it. Until then, untick **Save password**, or **Save secret** for S3, and type the password or secret when you connect. |

## Reaching the server

| Message | What to do |
| --- | --- |
| Can't reach (host):(port). Check the address and your network. | Check **Host** and **Port**, and that you're online. Some servers can only be reached from certain networks or over a VPN. |
| The connection to … was lost. | Sluice reconnects by itself. See [Transfers](transfers.md#when-the-connection-drops). |
| The connection to … dropped before the server answered. | The connection dropped mid-step. Sluice lists the folder again; check whether the change was made. |

## Jump hosts and proxies

| Message | What to do |
| --- | --- |
| Sluice couldn't reach the proxy (host):(port). | Check the proxy's address and port, in the site's Connection line or in Settings › Connections, and that you're on the network the proxy is on. Sluice gives up after 20 seconds without an answer. |
| The proxy didn't accept the user name or password. | Check the proxy's **User** and **Password**. |
| The proxy wouldn't connect to (host):(port). | The proxy refused to reach that server. Sluice adds the proxy's reason when it gives one, after "It said:". Ask whoever runs the proxy to allow it. |
| This proxy asks for a kind of login Sluice doesn't support yet. | The proxy wants a login such as NTLM or Kerberos. Use a proxy that takes a user name and a password, or none. |
| The jump host (name) wouldn't connect to (host):(port). | The jump host refused to forward the connection. Check the site's **Host** and **Port** as the jump host sees them, and that the jump host allows forwarding. |
| This site's route loops back to itself. Check Connect through. | A jump site goes through this site in turn. Choose another site in **Connect through**. |
| This site's route has more than 5 jump hosts. | Shorten the chain of sites that go through one another. |
| The site this one connects through no longer exists. Choose another in Connection. | Its jump site was deleted. Choose another, or save the form to connect directly. |
| The site this one connects through, (name), isn't an SFTP or SCP site any more. Choose another in Connection. | Its jump site was changed to FTP, WebDAV or S3, which can't be a jump host. Choose another site in **Connect through**, or change that site back. |
| The proxy wouldn't open FTP's transfer connection. Ask for FTP to be allowed, or use SOCKS5 or a jump host. | Some HTTP proxies refuse FTP's transfer connections. See [Jump hosts and proxies](jump-hosts-and-proxies.md#ftp-and-ftps). |
| The proxy wouldn't open FTP's transfer connection. Ask for FTP to be allowed, or use a jump host. | The same, from a SOCKS5 proxy. |

A jump host that can't be reached, or doesn't accept a login, gives the usual messages, naming the jump host. See [Logging in](#logging-in) and [Reaching the server](#reaching-the-server).

## Files and folders

| Message | What it means |
| --- | --- |
| You don't have permission to do that here. | The server didn't allow it for your account. |
| You don't have permission to open this folder. | Your account can't list this folder. |
| There's no file or folder there. It may have been moved or deleted. | Someone else may have moved or deleted it. Choose Refresh. |
| An item with that name already exists. | Choose another name. |
| There isn't enough space on this Mac's disk. | Free some space on your computer, then retry. |
| The server sent this name in a form Sluice can't send back, so Sluice can't open, rename or change it. | The name's characters can't be sent back to the server as they came. |
| This server doesn't allow changing permissions. | Properties can't change permissions here. Over FTP, the server needs `SITE CHMOD`. |

## Editing

| Message | What it means |
| --- | --- |
| Sluice's editor only opens UTF-8 text. Open the file in another app instead. | Use **Open with…** in the right-click menu. |
| No app on this Mac opens this kind of file. Use Open with… to choose one. | Use **Open with…**, or add the file type in Settings › Editing. |
| The file changed on the server, so your save wasn't uploaded. | You chose Cancel when the server's copy had changed. See [Editing files](editing.md#when-the-servers-copy-has-changed). |
| Another file open for editing would share this file's copy on this Mac … Stop editing it first. | Two files whose names differ only in capitals or accents can't be edited at once. Stop editing the other one. |
| Sluice couldn't move your version to the Trash, so it kept it and changed nothing. | Keep server version or Discard couldn't use the Trash. Nothing was changed. |

## Importing sites

These messages show in the Import Sites sheet. [Importing sites](importing-sites.md) explains the sheet. A message on one card doesn't stop the other cards: their sites can still be imported.

### "Sluice doesn't recognise this file. It reads FileZilla, Cyberduck and WinSCP exports, and SSH config files."

The file you chose with **Choose a File…** isn't one of those. Sluice tells a file by what's in it, not by its name, so renaming a file doesn't help. The card is headed with the file's name alone.

- For WinSCP, choose the `.ini` file from **Tools › Export/Backup Configuration…**, on WinSCP's Login window.
- For FileZilla, choose its `sitemanager.xml`, or an export from **File › Export…**.
- For Cyberduck, choose its `.duck` bookmark files.
- Sluice tells an SSH config by its lines. Each line is a setting, such as `HostName example.com`, or a comment, and at least one is a `Host`, `Match` or `Include` line.

### "macOS didn't let Sluice read Cyberduck's bookmarks. …"

The full message is "macOS didn't let Sluice read Cyberduck's bookmarks. Choose its .duck files with Choose a File…, or allow it in System Settings, Privacy & Security." macOS protects the folder where Cyberduck keeps its bookmarks, and Sluice wasn't allowed to read it, for example because **Don't Allow** was chosen when macOS asked.

Either way works:

- Choose **Choose a File…**. In the panel, press ⇧⌘G, and go to `~/Library/Group Containers/G69SCX94XU.duck/Library/Application Support/duck/Bookmarks`. Select the `.duck` files, such as with ⌘A, then choose **Choose**. Each file adds a Cyberduck card.
- Or allow Sluice in System Settings, Privacy & Security, then close the sheet and open **Import Sites…** again.

Bookmarks in Cyberduck's older folder may still be listed under the message, if Sluice could read that one.

### "Sluice couldn't read (file): (why)."

The message names the file, and says why it couldn't be read, such as "Sluice couldn't read sitemanager.xml: it isn't valid XML." The card then holds no sites, and the other cards work as usual.

| Why | What to do |
| --- | --- |
| it isn't there | The file was moved or deleted. Choose it again from where it is now. |
| access to it was refused | Your account isn't allowed to read the file. Copy it somewhere you can read, such as your Desktop, then choose the copy. |
| it's a folder | Choose the files inside the folder. |
| it couldn't be opened | Something stopped Sluice opening the file. Copy it to your Desktop, then choose the copy. |
| it's over 10 MB | Sluice reads files of up to 10 MB. Export fewer sites at a time. |
| it isn't valid XML | The file is damaged, or was cut short. Export it again from its app. |
| it isn't a FileZilla site list | The file at FileZilla's place isn't one FileZilla wrote. Export your sites again from FileZilla. |
| it has too many folders inside folders | FileZilla's folders are nested more than 100 deep. Move the sites into fewer folders in FileZilla, then try again. |
| it's a binary bookmark file | The `.duck` file is in binary form, which Sluice doesn't read. Make a copy, turn it into text in Terminal with `plutil -convert xml1` and the copy's name, then choose the copy. |
| it isn't a property list | The `.duck` file is damaged, or isn't a Cyberduck bookmark. |
| it isn't a Cyberduck bookmark | The file is a property list, but not one of Cyberduck's bookmarks. |
| it has too many values inside values | The `.duck` file holds more than Sluice reads. It's probably damaged. |
| it holds something Sluice didn't expect | Sluice couldn't make sense of part of the file. Please [report it](#report-a-problem), without the file, as it may hold passwords. |

When Sluice finds Cyberduck's bookmarks by itself, it passes over a bookmark it can't read, and lists the rest.

### "Check this site's settings"

The sheet tags a site "Check this site's settings", in amber, when Sluice couldn't use one of its settings as it was. After the import, the site is listed under "Check these sites' settings." Sluice changed the setting so it could save the site:

- a port that isn't a number from 1 to 65535 is the site type's usual port;
- an S3 region the provider doesn't have is the provider's usual region;
- an S3 bucket name Sluice doesn't accept is left out of **Bucket**, and goes first in **Folder to open after connecting**;
- a way of logging in Sluice doesn't know is a password;
- a WinSCP FTP encryption Sluice doesn't know is **TLS, explicit (recommended)**.

Open the site on the Sites tab, and compare its settings with the other app's. Fix what's different, then choose **Save**. [Sites](sites.md) explains each field.

### "Sluice didn't find sites from other apps on this computer. …"

The full message ends with "Choose an export with Choose a File…", because Sluice looks by itself only for FileZilla's site list, Cyberduck's bookmarks and `~/.ssh/config`. For anything else, such as a WinSCP export or a file from another computer, choose it with **Choose a File…**.

### "Can't store passwords securely on this Mac."

When this shows in the Import Sites sheet, nothing was imported, because Sluice couldn't use your keychain for the passwords. Choose **Always Allow** if macOS asks about the keychain, then import again. Or untick **Bring saved passwords**, and import the sites without their passwords.

## Command line

[Command line](command-line.md) explains the `sluice` command, and [Full screen in the terminal](full-screen.md) what `sluice` on its own opens.

### "command not found: sluice"

- Install the command: Settings › General › **Install the sluice Command…**. Then open a new terminal window.
- If the note under the button says "The command can't find Sluice. Install it again.", Sluice was moved or renamed after the command was installed. Choose **Install the sluice Command…** again.
- If it says "Installed for another copy of Sluice.", the command starts a different copy. Install it from the copy you use, in the Applications folder.
- If it says "Another program already uses the name sluice.", another program has `/usr/local/bin/sluice`, and Sluice leaves it alone. Remove or rename that program yourself if you'd rather have Sluice's.

### "The sluice command is off. Turn it on in Sluice › Settings › General."

Tick **Allow the sluice command** in Settings › General.

### The command can't start Sluice after an update

macOS asks you to confirm each new version of Sluice, and it can't ask while the command starts Sluice in the background. Open the new version from the Applications folder once, confirm it as in [macOS says it can't check Sluice](#macos-says-it-cant-check-sluice), then try the command again. Until then, the command may say "Sluice couldn't be started", or macOS may stop it.

### `sluice` prints its help instead of opening the full screen

It opens only in a terminal window. In a script, with its output sent elsewhere, or with `--json` or `--no-input`, it prints the help. Some editors' built-in terminals set `TERM=dumb`, which can't show a full screen.

### The terminal looks wrong after Sluice ended

Type `reset` and press Enter, even if you can't see what you type. This can happen only when Sluice's process was killed outright, or the computer stopped it.

### Messages

| Message | What it means |
| --- | --- |
| There's no command or site called "…". | Check the site's name with `sluice sites`. Put a name with spaces in quotes. |
| Unknown command "…". To list a site's files: sluice ls … | You named a site where there's no terminal to show the full screen. Use `sluice ls`. |
| Sluice needs at least 60 × 16 here. | Make the terminal window bigger. Nothing is lost meanwhile. |
| Sluice has quit. Enter starts it again, q quits. | Sluice was quit while the full screen was open. |
| That works on the server's side. | That key does nothing on this computer's files. Press the left arrow first. |
| … can't be read: this computer doesn't allow it. | Your account, or your computer's privacy settings, keep your terminal out of that folder. macOS asks once before a terminal reads Documents, Desktop or Downloads. |
| Command line access can only be raised in Sluice's window. / … is limited for the command line, so … | See [Add and change sites](full-screen.md#add-and-change-sites). |
| … is the same server and is Read only, so this can't have more. | Another saved site for the same address and login is limited. Change that site in Sluice's window, or give this one the same access. |
| … is Off for the command line, so no site here can connect through the same server. | A jump host typed in the site has the address and login of a site that is **Off**. |
| … connects through …, so …'s connection can only be changed in Sluice's window. | Passwords of the sites that go through it would cross the new connection. |
| type it again | Shown in place of a saved password: the site now connects in another way, so Sluice forgets the old password when you save. |
| … is already in … Copy it again to choose what to do. | You tried a failed copy again, and the file is there now. Start the copy anew, and Sluice asks. |
| The pager "…" couldn't be run. | The pager named in `PAGER` isn't installed. Fix it, or remove it to use `less`. |
| No saved site is called "…". Run sluice sites to see them. | Check the name with `sluice sites`. Put a name with spaces in quotes. |
| More than one site is called "…": … Rename one in Sluice to tell them apart. | Two sites have the same name. Rename one in its site's form. |
| sluice edit needs a terminal. / sluice shell needs a terminal. | It was run from a script, or with its output sent elsewhere. Run it in a terminal window. |
| … is already open in … Finish there first. | The file is open for editing in the window, another app or another terminal. Finish there, or choose **Stop** in the Editing tab. |
| … has changes that haven't reached the server yet. Open Sluice to upload or discard them. | Choose **Upload** or **Discard** for it in the Editing tab, then try again. |
| … is open in nano from the command line. Finish there first. | Shown in Sluice's window. Quit the editor in the terminal first. If you closed that terminal window, the message stops once Sluice sees the command has gone. |
| … isn't a text file, so it can't be edited in the terminal. | Edit it from Sluice's window instead. |
| There's no file or folder there. It may have been moved or deleted. | The path isn't on the server. Check it, and remember that a path not starting with `/` or `~` is from the site's start folder. The command doesn't create files. |
| … is still listed as open in … Stop it in Sluice's Editing tab first. | An editor that returned straight away left the file open in Sluice. Choose **Stop** for it in the Editing tab. |
| … is Read only for the command line. / … is Off for the command line. | The site's **Command line access** doesn't allow that. Change it in the site's form. See [What each site allows](command-line.md#what-each-site-allows). |
| … is reached through …, which is Off for the command line. | The site's jump host is set to **Off**. Change the jump host's **Command line access**, not this site's. |
| … asked for a password, and this command can't ask you. | A script can't type one. Save the password in the site's form, or connect to the site in Sluice's window and leave it open. |
| …'s identity hasn't been checked yet. / …'s identity has changed since you last connected. | Connect to the site in Sluice's window and check the server's key or certificate there. |
| … has changed, and Sluice is still connected to where it was. | You changed the site's address, but a tab or a transfer is still on the old server. The command won't work on the wrong one. Close the site's tabs in Sluice, then run the command again. |
| sluice: the output couldn't be written (…). | What the command printed couldn't be saved, for example because the disk is full. `ENOSPC` means exactly that. |
| … didn't connect within a minute. | A script gave up waiting. Look in Sluice's window for a question. |
| Your computer may be asking whether Sluice can use … | macOS asks once before an app uses Documents, Desktop or Downloads. Allow it, then run the command again. |
| … is already in … To replace it, add --if-exists overwrite. | A file with that name is there, and a script can't be asked. See [When a file is already there](command-line.md#when-a-file-is-already-there). |
| … isn't a folder on … | The folder you named isn't there, and the command never makes one up. Check the path, or make it with `sluice mkdir`. |
| Sluice doesn't delete … from the command line. | It's the server's top level, your login folder or a folder above it, or an S3 bucket. Name what's inside it instead. |
| The connection dropped while the command was running. It may or may not have finished. | Check on the server before you run the command again. |
| … doesn't allow commands. / sluice run needs an SSH site, and … isn't one. / sluice shell needs an SSH site, and … isn't one. | These work on SFTP and SCP sites whose server lets you run commands. |
| Four terminals are already open on this server. Close one to open another. | The window's terminals count too. |
| Sluice quit before it answered. The command may or may not have finished. | Sluice was quit while the command was working. Check, then run it again. |
| The editor "…" couldn't be run (exit 127). | The editor named in `VISUAL` or `EDITOR` isn't installed, or isn't on your PATH. Fix the setting, or remove it to use nano. Nothing was changed. |
| … returned straight away, so Sluice keeps editing … | Your editor handed the file to a window. See [Editors that return straight away](command-line.md#editors-that-return-straight-away). |
| This sluice command belongs to Sluice …, but Sluice … is running. Quit Sluice and try again. | An older Sluice is still running after an update. Quit it, and the command starts the new one. |
| Sluice couldn't be started: … | See [The command can't start Sluice after an update](#the-command-cant-start-sluice-after-an-update). If the reason names a file, see [Sluice's own files](#sluices-own-files). |
| Move Sluice to your Applications folder first, then install the command. | Shown in Settings. Drag Sluice to the Applications folder, open it from there, and install again. |

## Sluice's own files

- "Your saved sites file was damaged, so Sluice started a new one. The old file was kept at …" shows on the Sites tab. The message says where the old file is.
- "Your list of files open for editing was damaged" means Sluice kept the edits it could still read, and moved the old list aside.
- "Sluice couldn't start" with "Sluice couldn't read the file … Fix or move it, then open Sluice again." names the file it couldn't read. Fix that file, or move it somewhere else, then open Sluice again.

## Report a problem

[Open an issue](https://github.com/getsluice/sluice-releases/issues) on GitHub. Please include:

- your version of Sluice, from Sluice › About Sluice;
- your version of macOS;
- the site's protocol, for FTP and WebDAV its encryption, and for S3 its provider;
- the kind of server, if you know it, such as OpenSSH, vsftpd, Nextcloud, MinIO or a particular NAS;
- for an import, which app the sites came from;
- Sluice's message, word for word;
- what you did just before it happened.

Never include passwords, passphrases, private keys, secret access keys or session tokens.

If you'd rather not post in public, email [meeeet.dev@gmail.com](mailto:meeeet.dev@gmail.com).
