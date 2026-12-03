# Importing sites

[User guide](README.md) › Importing sites

Sluice can bring over the sites you've saved in other apps, so you don't have to type them again. It finds the sites other apps keep on this computer, lists them, and imports the ones you tick in one step.

## Open Import Sites

- Choose **File › Import Sites…**. Sluice shows the Sites tab, and opens the sheet over it.
- Or, on the empty Sites screen, choose **Import Sites…**, beside **New site**.

Sluice looks for sites only when the sheet opens, never when Sluice starts. While it looks, the sheet says "Looking for sites…".

## Where sites come from

| App | Where Sluice looks |
| --- | --- |
| FileZilla | Its site list, `~/.config/filezilla/sitemanager.xml`, found by itself. |
| Cyberduck | Its bookmarks, found by itself. |
| SSH config | `~/.ssh/config`, found by itself, with the files its `Include` lines name. |
| WinSCP | An export you choose with **Choose a File…**. |

An app that isn't on this computer, or has no sites saved, gets no card.

### Choose a File…

**Choose a File…** adds sites from a file, such as an export made on another computer. The sheet says "An export, such as a WinSCP.ini" beside it. Sluice reads:

- a WinSCP export, which is an `.ini` file, including one made on Windows;
- a FileZilla export or site list, which is an `.xml` file;
- Cyberduck bookmarks, which are `.duck` files, one for each bookmark;
- an SSH config file.

The panel says "Choose an export from another app, or an SSH config file". Select one file or several, then choose **Choose**. Hidden files are shown, so you can reach `~/.ssh`.

- Sluice tells a file by what's in it, not by its name.
- Each file you choose adds a card of its own at the end of the list.
- A file over 10 MB isn't read.

To make a WinSCP export, open WinSCP on Windows, and choose **Tools › Export/Backup Configuration…** on its Login window. Then copy the `.ini` file to this computer.

## The macOS question about Cyberduck

Cyberduck keeps its bookmarks in a folder that macOS protects. So when Sluice looks there, macOS may ask whether Sluice can access data from other apps. The question is about reading Cyberduck's saved sites.

- Choose **Allow**, and Sluice reads Cyberduck's bookmarks, and lists them in a Cyberduck card. Sluice only reads them.
- Choose **Don't Allow**, and the Cyberduck card says "macOS didn't let Sluice read Cyberduck's bookmarks. Choose its .duck files with Choose a File…, or allow it in System Settings, Privacy & Security." The other cards work as usual. [Troubleshooting](troubleshooting.md#importing-sites) explains both ways round it.

## The sheet

![The Import Sites sheet: a card for each app with its logo and its sites, the Bring saved passwords box, Choose a File…, Cancel and the Import button](images/import-sheet.png)

The sheet says "Sluice found sites from these apps on this computer. Untick any you don't want." Under that, each app's sites are in a card of their own, in this order: FileZilla, Cyberduck, SSH config, then the files you choose.

- A card's heading has the app's logo, its name, and how many sites it holds, such as "FileZilla · 4 sites". The SSH config card counts hosts, such as "SSH config · 2 hosts", and has a `>_` badge in place of a logo.
- A file you chose has its name in the heading too, such as "WinSCP · WinSCP.ini · 12 sites".
- The tick box in a heading ticks or unticks all the card's sites. It's half-ticked when only some are ticked.
- The arrow at the right of a heading folds the card, or opens it. A card with more than 50 sites starts folded.
- If Sluice couldn't read some or all of an app's sites, the card says why, under its heading. See [Troubleshooting](troubleshooting.md#importing-sites).

Each site has a row, with its tick box, its name, and its type and host, such as "SFTP · shop.example.com". A site in a folder shows its folder first, such as "Clients › Acme · shop". Tags at the right end of the row say more about the site. Hover over a name or a tag to see all of it. An unticked row is grey.

Every site starts ticked, except those already in Sluice, those found in an earlier card, and those Sluice can't connect to. See [Duplicates](#duplicates).

If Sluice finds no sites at all, the list says "Sluice didn't find sites from other apps on this computer. Choose an export with Choose a File…" in place of the cards.

### Tags

An amber tag marks a site that needs a look. The site starts ticked, and comes over, but you may need to change it before it connects. A grey tag is information.

| Tag | Colour | What it means |
| --- | --- | --- |
| Goes through another server | Amber, with a warning sign | The site reaches its server through a jump host or a proxy, which Sluice can't do yet. Its tooltip says "Goes through another server, which Sluice can't do yet." |
| Key file not found on this computer | Amber | The site logs in with a key file that isn't on this computer, such as a Windows path from WinSCP. The site comes over with that path. |
| Password locked by a master password | Amber | The other app locks its saved passwords with a master password, so the password can't come over. The site comes over without it. |
| Check this site's settings | Amber | A setting couldn't come over as it was, so Sluice changed it to save the site. See [Troubleshooting](troubleshooting.md#check-this-sites-settings). |
| Already in Sluice | Grey | You already have this site in Sluice. It starts unticked. |
| Also in FileZilla | Grey | The same site is in an earlier card, here FileZilla's. It starts unticked. |
| No password saved | Grey | The site logs in with a password, but the other app didn't save one. Sluice asks for it at the first connect. This tag shows only while **Bring saved passwords** is ticked. |
| Not supported: Google Drive | Grey | The site is of a kind Sluice can't connect to, named as the other app names it. It can't be ticked. |

### Bring saved passwords

**Bring saved passwords** is ticked to start with. While it's ticked, sites come over with the passwords the other app's file holds. S3 sites come over with their secret access keys, and their session tokens when the file has them.

Untick it to leave every password behind. The sites then ask for their passwords at their first connect.

Sluice saves the passwords encrypted with your computer's keychain, like any password you save in Sluice. See [Saved passwords](security-and-privacy.md#saved-passwords).

### Import and Cancel

- **Import 8 Sites**, or however many are ticked, imports the ticked sites. It's greyed out while no site is ticked.
- Sluice saves all the sites in one go. If the save fails, nothing is imported, the sheet says why, and you can try again.
- **Cancel**, or Escape, closes the sheet and imports nothing. Neither works while an import is under way.

## What comes over

For each site:

- its name and its folder;
- its type: SFTP, SCP, FTP and FTPS, WebDAV or S3;
- its host and port, and its username;
- how it logs in: with a password, a key file, an SSH agent or a one-time code;
- its key file;
- its folder to open after connecting;
- for FTP and WebDAV sites, its encryption, and for a WebDAV site its server path;
- for S3 sites, its provider, region, account ID or endpoint, and bucket;
- its saved password, while **Bring saved passwords** is ticked.

How some of these come over:

- **Folders.** Sluice's folders are one level deep, so a folder inside a folder becomes one folder, named with "›", such as "Clients › Acme". If Sluice already has a folder of that name, the sites go in it. Cyberduck has no folders, so a bookmark's first label becomes its folder.
- **Names.** A site keeps its name. A site with no name is called `user@host`.
- **Ports.** A site with no port takes its type's usual port.
- **FTP encryption.** A FileZilla site set to "Use explicit FTP over TLS if available" comes over as **TLS, explicit (recommended)**. Sluice then insists on encryption. If the server has none, see [FTP connections that won't encrypt](troubleshooting.md#ftp-connections-that-wont-encrypt).
- **WebDAV.** A path that starts with a server's WebDAV address, such as Nextcloud's `/remote.php/dav/files/shop`, becomes the **Server path**. The rest becomes the folder to open after connecting.
- **S3.** Sluice works out the provider from the site's address, such as Amazon S3, Cloudflare R2, DigitalOcean Spaces, Wasabi or Backblaze B2. Any other address comes over as **MinIO or other**, with that address as its **Endpoint**. A bucket named in the address, or first in the site's path, becomes its **Bucket**. **Storage class for uploads** is **Standard**.

### SSH config

Each name on a `Host` line becomes an SFTP site, at the top of the list, named as the line names it, such as `db-private`. A name with `*`, `?` or `!` in it only gives settings to the hosts it matches.

Each site takes the settings `ssh` would use for it: `HostName`, `User`, `Port`, `IdentityFile` and `IdentityAgent`.

- With no `User`, the username is your user name on this computer.
- With no `IdentityFile`, the site logs in with the first of `~/.ssh/id_rsa`, `~/.ssh/id_ecdsa` and `~/.ssh/id_ed25519` that's there, or with a password if none is.
- `Include` lines are followed, with wildcards, relative to `~/.ssh`.
- `Match` blocks are skipped.
- A host with `ProxyJump` or `ProxyCommand` is tagged "Goes through another server".

## What doesn't come over

- **Passwords kept in the Keychain.** Cyberduck keeps its passwords there, so Cyberduck sites come over without them. Sluice asks for each at the site's first connect.
- **Passwords locked by a master password.** FileZilla and WinSCP can lock saved passwords with one. Sluice doesn't unlock them, so those sites come over without their passwords, and ask at the first connect.
- **Jump hosts and proxies.** Sluice doesn't connect through another server yet. Sites that use one come over tagged, and connect only if this computer can reach them directly.
- **Settings Sluice has no place for.** These are left behind, such as transfer modes, speed limits, character sets, colours, comments, and an FTP account.
- **Sites Sluice can't connect to.** These are listed as "Not supported", such as Google Drive or Dropbox sites, and S3 sites that use keys from an AWS profile or anonymous access. A site with no host name is listed as "Not supported: no host name".

## Duplicates

Sluice doesn't bring a site over twice. Two sites are the same when their type, host, port and username are, whatever the capitals in the host.

- **Already in Sluice** marks a site you already have. It starts unticked. Tick it to import it anyway, as a second site.
- **Also in**, then an app's name, marks a site found in an earlier card. A site is ticked only in the first card it's in: FileZilla, Cyberduck, SSH config, then the files you choose, in the order you chose them.

The same site twice in one app is ticked both times.

## After the import

The sheet closes. The Sites list shows the new sites, with their folders open, and the first new site selected, with its settings on the right. Imported sites are like any others: change them, connect to them and delete them as usual.

If any site needs a look, a short sheet opens first. Its title says how many sites came in, such as "Imported 8 sites". Under it are headings, each with the names of the sites it's about:

| Heading | What to do |
| --- | --- |
| These go through another server, which Sluice can't do yet. They'll connect only if this computer can reach them directly. | Try them. They connect if this computer can reach their servers directly, such as over a VPN. |
| Choose the key file in these sites' settings. | In each site's form, choose the key file in **Key file**, then choose **Save**. |
| These ask for their password at their first connect. | Type the password when Sluice asks. To have Sluice remember it, type it in the site's form with **Save password** ticked, then choose **Save**. |
| Check these sites' settings. | See [Check this site's settings](troubleshooting.md#check-this-sites-settings). |

When every imported site asks for its password, one line says "Every imported site asks for its password at its first connect." instead, with no names.

**OK** closes the sheet, and so do Return and Escape. When no site needs a look, there's no such sheet.

## Read only

Sluice only reads the other apps' files. It never changes, moves or deletes them, so the other apps keep their sites as they were.

The passwords Sluice reads stay inside Sluice. It forgets them when the sheet closes, except the ones it saves with the sites you import.
