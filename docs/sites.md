# Sites

[User guide](README.md) › Sites

A site is a server you've saved: its address, how to log in, and the folder to open. Your sites are on the **Sites** tab. To show it, choose **＋** in the tab strip, **Sites…** on the toolbar, or press ⌘T.

You can make each site yourself, with the form below, or bring over the sites you've saved in other apps, with **File › Import Sites…**. See [Importing sites](importing-sites.md).

## The Sites tab

The left side lists your saved sites, folders first, then the sites that aren't in a folder, each in name order. Below the list are three buttons: **New site**, **New folder** and **Delete**.

To make the list wider or narrower, drag the line between it and the site's settings. Double-click the line to put it back to its usual width. With the line selected, the left and right arrow keys move it too. Sluice remembers the width, and every Sites tab uses it.

- Click a site to show its settings on the right.
- Double-click a site, or select it and press Return, to connect.
- Hover over a site to see its `user@host`.

The right side is the selected site's form. Change anything in it, then choose **Save**, or **Connect** to save and connect in one go.

## The form, field by field

![The site form for an SFTP site that logs in with a key file](images/site-form-sftp.png)

### Name

What the site is called in the list and on its tab. If you leave it empty, Sluice names it `user@host`. For an S3 site, that's the access key ID and the provider's address.

### Folder

The folder of sites this site is in, or **None** to keep it at the top of the list. See [Folders of sites](#folders-of-sites).

### Protocol

How Sluice talks to the server.

- **SFTP** is the default, and the right choice for most servers you reach over SSH.
- **SCP** is for servers without SFTP, such as some routers, NAS boxes and locked-down hosting. The form says "For servers without SFTP." under it.
- **FTP** is for servers you reach over FTP or FTPS. Choosing it adds the **Encryption** menu and takes away **Log in with**, because FTP logs in with a password only.
- **WebDAV** is for servers you reach over WebDAV, such as Nextcloud and ownCloud, NAS boxes, and company servers. Choosing it adds the **Encryption** menu and the **Server path** field, and takes away **Log in with**, because WebDAV logs in with a password only. See [WebDAV sites](#webdav-sites).
- **S3** is for Amazon S3 and S3-compatible storage, such as Cloudflare R2, DigitalOcean Spaces, Wasabi, Backblaze B2 and MinIO. Choosing it puts the **Provider** menu, and the provider's own fields, where **Host** and **Port** were. It adds **Bucket**, **Storage class for uploads** and **Session token**, and takes away **Log in with**, because S3 logs in with access keys only. See [S3 sites](#s3-sites).

You don't always need to choose SCP yourself. If an SFTP site's server turns out to have no SFTP, Sluice carries on over SCP on the same connection, so you don't log in a second time. The status bar then says "SCP (no SFTP here)", and the site stays an SFTP site.

### Encryption (FTP)

![The site form for an FTP site, with Encryption set to TLS, explicit (recommended)](images/site-form-ftp.png)

- **TLS, explicit (recommended)** is the default. The connection starts on the FTP port and is then encrypted. Sluice requires the encryption: if the server won't encrypt the connection, Sluice doesn't connect, and it never quietly drops to plain FTP.
- **TLS, implicit** is for servers that encrypt from the very start. Its usual port is 990.
- **None (not encrypted)** is plain FTP, for servers that offer nothing else. Your password and files can be read on the way, so Sluice asks before it connects. See [Security and privacy](security-and-privacy.md#plain-ftp).

WebDAV sites have an **Encryption** menu of their own. See [Encryption for WebDAV](#encryption-for-webdav).

### Host

The server's address, such as `example.com` or an IP address.

For a WebDAV site, you can paste the server's full address here, and Sluice fills in the fields from it. See [Paste a full address into Host](#paste-a-full-address-into-host).

S3 sites have no **Host** or **Port**. Sluice works out the address from the **Provider** and its fields. See [Provider](#provider).

### Port

The port the server listens on. Sluice fills in the usual one: 22 for SFTP and SCP, 21 for FTP with explicit TLS or no encryption, 990 for FTP with implicit TLS, 443 for WebDAV with HTTPS, and 80 for WebDAV with HTTP. When you change the protocol or the encryption, the port moves to the new usual one, unless you've typed a port of your own, which Sluice keeps.

### Allow older encryption

Lets Sluice use older methods that some older servers and devices still need: older SSH methods for SFTP and SCP sites, and TLS 1.0 and 1.1 for FTPS sites and for WebDAV sites over HTTPS. It's set for each site, so your other sites aren't affected. Leave it off unless a server needs it. If it does, Sluice tells you: "This server only offers older encryption. To connect, turn on Allow older encryption in this site's settings."

FTP sites with **None (not encrypted)**, and WebDAV sites with **HTTP (not encrypted)**, don't show this box, because there's no encryption to allow.

S3 sites show it only for **MinIO or other**, with an **Endpoint** that starts with `https://`. The other providers' own addresses always use modern encryption, so they don't need it.

### Username

The name you log in with. On an S3 site, this field is **Access key ID**. See [Access key ID, Secret access key and Save secret](#access-key-id-secret-access-key-and-save-secret).

### Log in with (SFTP and SCP)

- **Password**: type it in **Password**. Leave **Save password** ticked to have Sluice remember it, encrypted with your computer's keychain. Untick it to have Sluice ask for the password each time you connect. When a password is saved, the empty field says "Unchanged": type a new one only to replace it.
- **Key file**: a private key on your computer. Type its path in **Key file**, or choose **Choose…** to pick it. Sluice reads OpenSSH, PEM and PuTTY `.ppk` keys. If the key has a passphrase, type it in **Passphrase** to save it, or leave that empty and Sluice asks for it when you connect.
- **SSH agent**: Sluice asks your SSH agent for keys and tries each one in turn. By default it uses the agent named by `SSH_AUTH_SOCK`. To use another agent, type the path to its socket in **Agent socket**.
- **One-time code**: for servers that ask questions as you log in, such as a code from an app. The form says "The server's questions, such as a one-time code, are asked when you connect." Sluice shows each question the server sends, and sends back your answers. If the server asks for a password instead, Sluice asks you for one.

With a password, if the server asks for a one-time code after the password, Sluice shows that question too.

Sluice gives you three tries at a password or passphrase before it stops.

### Password (FTP and WebDAV)

FTP and WebDAV sites always log in with a password. **Save password** works as it does for SFTP. Key files and SSH agents are for SFTP and SCP sites only. For how WebDAV logs in, see [Logging in to WebDAV](#logging-in-to-webdav).

S3 sites log in with an access key ID and a secret access key instead, and have **Save secret** in place of **Save password**. See [S3 sites](#s3-sites).

### Folder to open after connecting

The folder Sluice shows when it connects, as a full path starting with `/`, such as `/var/www`. Leave it empty to open your home folder on the server.

On a WebDAV site, this folder is below the **Server path**, and leaving it empty opens the server path itself. See [Server path](#server-path).

On an S3 site, `/` is the top level: the list of buckets, or the site's **Bucket** if it names one. Leave it empty to open the top level. The empty field says "The top level". With no **Bucket**, start the path with the bucket's name, such as `/shop-backups/2026`. With a **Bucket**, the path is inside it, such as `/2026`.

### WebDAV sites

![The site form for a WebDAV site: Protocol WebDAV, Encryption HTTPS (recommended), Host cloud.example.com, Port 443, and Server path /remote.php/dav/files/shop, with the hint under it](images/site-form-webdav.png)

A WebDAV site has the fields an FTP site has, with an **Encryption** menu of its own, and a **Server path** under the row with **Host** and **Port**.

#### Encryption for WebDAV

- **HTTPS (recommended)** is the default. The connection is encrypted, and the server proves who it is with a certificate, which Sluice checks as it does for FTPS. See [Security and privacy](security-and-privacy.md#ftps-and-https-certificates). Its usual port is 443. Sluice never quietly drops to HTTP.
- **HTTP (not encrypted)** is for servers that offer nothing else. Its usual port is 80. Your password and files can be read on the way, so Sluice asks before it connects. See [Security and privacy](security-and-privacy.md#plain-http-webdav-and-s3).

When you change the encryption, the port moves to the new usual one, unless you've typed a port of your own.

#### Server path

Where the server's WebDAV folders start, such as `/remote.php/dav/files/alice` on Nextcloud, where `alice` is the username. The form says "Where the server's WebDAV folders start, such as /remote.php/dav/files/alice." under it. If you don't know it, the server's own help pages, or its administrator, can tell you.

- Leave it empty, or type `/`, when the WebDAV folders start at the top of the server.
- Otherwise, it starts with `/`. If it doesn't, Sluice says "Use a path starting with /".
- Sluice shows the server path as `/`, in the folder tree and the path bar, and never goes above it.
- **Folder to open after connecting** is below the server path. For example, with the server path `/remote.php/dav/files/alice`, the folder to open `/Photos` is `/remote.php/dav/files/alice/Photos` on the server.

#### Paste a full address into Host

If you have the server's full WebDAV address, such as `https://cloud.example.com/remote.php/dav/files/alice/`, paste it into **Host**. Sluice fills in the fields from it:

- **Protocol** becomes **WebDAV**;
- **Encryption** is **HTTPS (recommended)** for an address that starts with `https://` or `davs://`, and **HTTP (not encrypted)** for one that starts with `http://` or `dav://`;
- **Host**, **Port** and **Server path** come from the address. If it names no port, the port is the usual one for the encryption.

A username and password in the address, as in `https://alice:secret@cloud.example.com/…`, are moved into **Username** and **Password**, so **Host** holds only the server's name.

#### Logging in to WebDAV

WebDAV sites log in with a password only, so the form has no **Log in with** menu. Sluice uses the kind of password login the server asks for:

- **Basic** and **Digest**, which most WebDAV servers use;
- **Windows login (NTLM)**, for servers such as IIS with Windows authentication, and SharePoint on-premises. Windows login is new in Sluice 1.4, so please [tell us](https://github.com/getsluice/sluice-releases/issues) how it works for you.

When a server offers more than one, Sluice prefers Windows login, then Digest, then Basic. You don't choose: the same **Username** and **Password** fields work for all three.

For a Windows login, type the username as `DOMAIN\user` or `user@domain`, or just the user name if the server needs no domain.

Sluice tries at most three passwords, a saved one included, before it stops.

A Nextcloud account with two-step login needs an app password, and some servers accept only logins Sluice can't make yet, such as Kerberos single sign-on or OAuth. [Troubleshooting](troubleshooting.md#webdav) explains both.

### S3 sites

![The site form for an S3 site: Protocol S3, Provider Amazon S3, Region London (eu-west-2), Bucket shop-backups, and Storage class for uploads Standard-IA, with the access key ID and the secret access key under them](images/site-form-s3.png)

An S3 site has no **Host**, **Port** or **Log in with**. Beside **Protocol** are the **Provider** menu and the provider's own fields. Under them are **Bucket** and, where the provider offers a choice, **Storage class for uploads**. Then come **Access key ID**, **Secret access key** with **Save secret**, and **Session token**.

#### Provider

Choose where your storage is. Each provider has a field or two of its own:

| Provider | Its own fields | What to enter |
| --- | --- | --- |
| Amazon S3 | Region | Choose your region from the menu, such as London (eu-west-2). It starts on N. Virginia (us-east-1). |
| Cloudflare R2 | Account ID | Your Cloudflare account ID, which is 32 characters long. R2 has no region to choose. |
| DigitalOcean Spaces | Region | Choose your region from the menu, such as `ams3`. It starts on `nyc3`. |
| Wasabi | Region | Choose your region from the menu, such as `eu-central-1`. It starts on `us-east-1`. |
| Backblaze B2 | Region | Type your account's region, such as `us-west-004`. It's the part of the bucket's endpoint after `s3.`, as in `s3.us-west-004.backblazeb2.com`. |
| MinIO or other | Endpoint and Region | In **Endpoint**, type the server's address, starting with `https://` or `http://`, with a port if it needs one, such as `https://minio.example.com:9000`. In **Region**, type the region the server is set to. It starts on `us-east-1`. |

Sluice works out the provider's address from these fields, such as `s3.eu-west-2.amazonaws.com`. The providers' own addresses always use HTTPS.

- On Amazon S3, Sluice finds each bucket's own region by itself, so a bucket in another region still opens. With other providers, a bucket in another region makes Sluice say "This bucket is in another region. Check the region in this site's settings."
- An **Endpoint** is only an address and a port, with no path after it.
- An endpoint that starts with `http://` isn't encrypted, so Sluice asks before it connects. See [Security and privacy](security-and-privacy.md#plain-http-webdav-and-s3).
- An endpoint that starts with `https://` has its certificate checked, as for FTPS and WebDAV. See [Security and privacy](security-and-privacy.md#ftps-and-https-certificates).

When you choose another provider, the region goes back to the one that provider starts on. For Backblaze B2, it starts empty.

#### Bucket

A bucket is where S3 keeps files. Your buckets are the top-level folders of the site.

- Leave **Bucket** empty to see every bucket your keys can list. The empty field says "All buckets", and the form says "Leave it empty to see every bucket these keys can list." under it.
- Type a bucket's name to work inside that bucket alone. The bucket is then `/`, and Sluice never goes above it. This is for keys that can reach only one bucket, because those often can't list buckets.

A bucket's name has 3 to 63 lowercase letters, digits, dots and hyphens, and starts and ends with a letter or digit.

Sluice doesn't make, delete or rename buckets, or change their settings. Make them in your provider's console.

#### Access key ID, Secret access key and Save secret

S3 logs in with access keys, which you make in your provider's console. They come in two parts.

- **Access key ID**: the ID of your keys.
- **Secret access key**: the secret that goes with the ID. When a secret is saved, the empty field says "Unchanged": type a new one only to replace it.
- **Save secret** works as **Save password** does. Leave it ticked to have Sluice remember the secret, encrypted with your computer's keychain. Untick it to have Sluice ask for the secret each time you connect. The question is titled "Secret access key for", then the site's name.

If the server doesn't accept the secret, Sluice asks again, saying "The server didn't accept the secret access key. Try again." It tries at most three secrets, a saved one included. Then it stops, and says "The secret access key is wrong."

#### Session token

Temporary keys come with a session token, as well as an access key ID and a secret. Type the token in **Session token**. Leave it empty for keys that have none. The empty field says "Optional".

- **Save secret** saves the session token too, encrypted in the same way as the secret. When a token is saved, the empty field says "Unchanged".
- A token works only with the keys it came with. If you change the **Access key ID**, or where the storage is, Sluice forgets a saved token, unless you type a new one.
- Temporary keys run out. Sluice then says "The session token is wrong or has run out. Enter a new one in this site's settings."

#### Storage class for uploads

The storage class your uploads go in, such as **Standard-IA**. It starts on **Standard**.

The form shows this menu only for Amazon S3 and Cloudflare R2, which offer more than one class. With the other providers, uploads go in as Standard. When you choose another provider, the class goes back to **Standard** if the new provider doesn't offer it.

[S3 storage](s3-storage.md#storage-classes) lists the classes, and explains how to change the class of files already there.

### Connection

At the bottom of the form, a line says how the site is reached, such as "Connection: Direct · default proxy (none)". Click it to choose a jump host to connect through, a saved SFTP or SCP site or one you type in, and a proxy. See [Jump hosts and proxies](jump-hosts-and-proxies.md).

## Save, Connect and Connect without saving

- **Save** saves the site and says "Saved".
- **Connect** saves the site, then connects in this tab. Return does the same. If **Save password** is unticked, a password you've typed is used for this connection but not saved.
- **Connect without saving** connects with what you've typed, and saves nothing. The site isn't added to the list, and the password is used whether or not **Save password** is ticked. If the form has no name, the tab is called `user@host`.

If a field needs fixing, Sluice marks it and says why:

| Field | Message |
| --- | --- |
| Host | Enter the server address |
| Port | Port must be a number from 1 to 65535 |
| Username | Enter a username |
| Key file | Choose a key file |
| Key file, Agent socket | Use a full path starting with / or ~/ |
| Server path | Use a path starting with / |
| Account ID | Enter the 32-character account ID |
| Endpoint | Enter an address starting with https:// or http:// |
| Region, for Backblaze B2 | Enter a region such as us-west-004 |
| Region, for MinIO or other | Enter a region such as us-east-1 |
| Bucket | A bucket name has 3 to 63 lowercase letters, digits, dots and hyphens |
| Access key ID | Enter the access key ID |
| Folder to open after connecting | Use a full path starting with / |
| Connect through | Choose a site |
| Jump host | Enter the jump host |
| Proxy host | Enter the proxy host |

A jump host's **Port**, **User** and **Key file**, and a proxy's **Port**, give the same messages as the site's own.

If the connection fails, the reason shows at the bottom of the form, and everything you typed stays. [Troubleshooting](troubleshooting.md) lists the messages.

## Folders of sites

Folders keep the list tidy. They hold sites, one level deep.

- **New folder** adds a folder. Type its name and press Return, or press Escape to cancel.
- To rename a folder, double-click its name, or select it and press F2.
- To open or close a folder, click its arrow, double-click it, or use → and ←.
- To move a site into a folder, drag it onto the folder, or choose the folder in the site's **Folder** menu and save. To take it out, drag it onto the empty space below the list, or choose **None**.

**New site** starts the new site in the selected folder, or in the folder of the selected site.

Imported sites keep their folders. A folder inside a folder comes over as one folder, such as "Clients › Acme". See [Importing sites](importing-sites.md#what-comes-over).

## Delete a site or a folder

Select it and choose **Delete**, or press ⌘⌫. Sluice asks first, with **Cancel** as the default.

- Deleting a site deletes its saved password too.
- Sites that went through a deleted site show **Directly** in their Connection line, with the hint "The site this one went through no longer exists." See [Jump hosts and proxies](jump-hosts-and-proxies.md#through-a-saved-site).
- Deleting a folder moves its sites to the top level. No site is deleted.

## Keyboard in the list

| Key | What it does |
| --- | --- |
| ↑ and ↓ | Select the site or folder above or below. |
| → and ← | Open or close a folder; ← on a site in a folder selects the folder. |
| Return | Connect to the selected site, or open or close the selected folder. |
| F2 | Rename the selected folder. |
| ⌘⌫ | Delete the selected site or folder. |
