# Security and privacy

[User guide](README.md) › Security and privacy

## Server identity checks (SFTP and SCP)

Every SSH server has a key that proves who it is. Sluice checks it on every connection, so you know you're talking to your server and not to someone in between.

### The first time

The first time you connect to a server, Sluice asks **Trust this server?** It shows the key's type and its fingerprint, such as `SHA256:…`, and asks you to check that the fingerprint matches the one your server shows. **Trust and connect** is the default.

To see the fingerprint on the server, you can run a command such as this one there, for the key type Sluice showed:

```
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

Sluice remembers the keys you trust, and checks the key on every connection after that.

### If the key changes

If a server's key ever changes, Sluice says **This server's identity has changed**, and shows the key it saved and the key the server sent now. This can happen after a server is reinstalled, but it can also mean someone is intercepting the connection.

Here **Cancel** is the default, and Return always cancels. To trust the new key, you have to click **Trust the new key**. Do that only if you know why the key changed. If you cancel, Sluice says "Connection cancelled because the server's identity wasn't trusted."

### Keys you already trust

By default, keys you already trust in `~/.ssh/known_hosts` count too, so a server you've already connected to with `ssh`, at the same address, doesn't ask again. To count only the keys you've trusted in Sluice, turn off **Also trust hosts in ~/.ssh/known_hosts** in Settings › Connections.

## FTPS and HTTPS certificates

FTPS sites, with **TLS, explicit** or **TLS, implicit**, WebDAV sites with **HTTPS (recommended)**, and S3 sites over HTTPS, are encrypted, and the server proves who it is with a certificate. Certificates work the same way for all of them.

S3 providers' own addresses always use HTTPS. An S3 site with **MinIO or other** uses HTTPS when its **Endpoint** starts with `https://`.

- A certificate your computer already trusts is accepted without a question.
- With explicit TLS, Sluice requires the encryption. If the server won't encrypt the connection, Sluice doesn't connect. It never quietly drops to plain FTP.
- Over HTTPS, Sluice never quietly drops to HTTP, and never follows a server that tries to send it to HTTP. See [Redirects (WebDAV)](#redirects-webdav).
- For a WebDAV or S3 site, Sluice sends nothing, not even your password or keys, until the certificate has been accepted.

### When a certificate can't be verified

When a certificate can't be verified, Sluice says **This server's certificate couldn't be verified**, and why. For example:

- It's self-signed, so no certificate authority vouches for it.
- Its issuer isn't a certificate authority that Sluice or your system trusts.
- It was issued for another name.
- It has expired, or isn't valid yet.

It also shows who the certificate was issued to and by, the dates it's valid, and its SHA-256 fingerprint, so you can check it. Then choose **Trust and connect**, or **Cancel**.

![The question when a certificate can't be verified: who it was issued to and by, its dates and its SHA-256 fingerprint, with Cancel and Trust and connect](images/certificate-question.png)

Sluice remembers a certificate you trust for that server and port. If the server later sends a different certificate that can't be verified either, Sluice says **This server's certificate has changed**, and shows the fingerprints of the old certificate and the new one. As with a changed host key, **Cancel** is the default, Return always cancels, and trusting the new one takes a click on **Trust the new certificate**.

## Plain FTP

A site with **None (not encrypted)** sends your password and files unencrypted, so anyone on the network between you and the server can read them. Use it only for servers that offer nothing else, on a network you trust.

Before such a site sends anything, Sluice asks:

> **This connection isn't encrypted**
>
> Your password and files can be read on the way. Connect anyway?

![The question before a plain FTP connection: This connection isn't encrypted, with Cancel and Connect](images/plain-ftp-question.png)

For a saved site, Sluice asks the first time it connects, and asks again if you change the site's host or port. With **Connect without saving**, it asks every time.

While you're connected, the status bar shows an open lock and "FTP (not encrypted)".

## Plain HTTP (WebDAV and S3)

A WebDAV site with **HTTP (not encrypted)** is like plain FTP: your password and files are sent unencrypted, so anyone on the network between you and the server can read them. Use it only for servers that offer nothing else, on a network you trust.

The same goes for an S3 site with **MinIO or other** whose **Endpoint** starts with `http://`. Its requests, and your files, are sent unencrypted.

Before such a site sends anything, Sluice asks the same question as for plain FTP, **This connection isn't encrypted**, with **Cancel** and **Connect**. It asks at the same times: the first time a saved site connects, again if you change the site's host or port, and every time with **Connect without saving**. For an S3 site, the host and port are those in its **Endpoint**.

While you're connected, the status bar shows an open lock and "WebDAV (not encrypted)" or "S3 (not encrypted)". Over HTTPS, it shows a closed lock and "WebDAV" or "S3".

## Redirects (WebDAV)

A WebDAV server can answer with a redirect, which sends Sluice to another address. Sluice follows a redirect only when it stays on the same server: the same host and port, and still HTTPS, or still HTTP. It follows up to five of those in a row.

Sluice never silently follows a redirect anywhere else. It stops, and says where the server tried to send it:

- to another server, or another port, it says "The server tried to send Sluice to …, another address. If that's the right one, put it in this site's settings.";
- from HTTPS to HTTP, it says "The server tried to send Sluice to …, which isn't encrypted, so Sluice stopped.";
- from HTTP to HTTPS on the same server, it says "The server sends Sluice to …, its encrypted address. Choose HTTPS (recommended) for this site.".

[Troubleshooting](troubleshooting.md#webdav-redirects) says what to do about each.

## Allow older encryption

Some older servers and devices offer only older encryption: older SSH methods for SFTP and SCP, or TLS 1.0 and 1.1 for FTPS, for WebDAV over HTTPS, and for S3 at an `https://` endpoint of MinIO or other. Sluice doesn't use these unless you turn on **Allow older encryption** in that site's settings.

These older methods are weaker, so turn it on only for a site that needs it. It's set for each site, so your other sites aren't affected. A few of the very oldest methods can't be used at all. When a server offers only those, Sluice says "This server only offers encryption that's too old for Sluice to use."

## Jump hosts and proxies

- A jump host's identity is checked exactly as any SSH server's is, with the same questions and warnings. Sluice then checks the site's own identity, or its certificate, on the real site, as without a jump host. So a jump host can't pass itself off as the site.
- A proxy sees the address of the server you connect to, or of the jump host, but not your files or passwords on an encrypted connection: SFTP, SCP, FTPS, WebDAV over HTTPS, and S3 over HTTPS. Every site type goes through an HTTP proxy in a tunnel (HTTP CONNECT), so the proxy passes the connection on without taking part in it.
- On a connection that isn't encrypted, such as plain FTP, the proxy or the jump host can read what passes, as the network could.

See [Jump hosts and proxies](jump-hosts-and-proxies.md).

## Saved passwords

- Saved passwords and key passphrases are encrypted with your computer's keychain, and stored only on your computer.
- Sluice saves a password only when **Save password** is ticked. Untick it, and Sluice asks for the password each time you connect.
- For a key file, Sluice saves the file's path, not the key itself.
- An S3 site's secret access key and session token are saved in the same way, when **Save secret** is ticked. Its access key ID is saved with the site, as a username is.
- Sluice keeps a saved session token only for the access key ID and the address it was saved with. If you change either, Sluice forgets the token, unless you type a new one.
- A typed jump host's password or key passphrase, a site's proxy password, and the default proxy's password are saved in the same way, when **Save password** is ticked.
- Deleting a site deletes its saved password or secret too.
- Sluice never shows a saved password or secret again. In the site's form, the empty field says "Unchanged".

## Copies of the files you edit

When you edit a file, Sluice keeps a private copy of it on your computer, which only your user account can read. When you stop editing, and nothing is left to upload, Sluice removes the copy. If you keep the server's version after a change on the server, your version goes to the Trash, not away for good.

## The sluice command

The [`sluice` command](command-line.md) talks to Sluice through a private connection on your computer that only your user account can use.

- **It's off until you turn it on**, in Settings › General.
- **While it's on, any program you run can use your saved sites through Sluice**, as the command does. Sluice can't tell the `sluice` command from another program running as you. Such a program can read, change and delete files on your saved servers, run commands there, add, change and delete saved sites within the limits below, and answer Sluice's questions, such as whether to trust a server's key.
- **It can't read your saved passwords or secrets.** Sluice never sends them to the command, and never prints them. A password you type at the command's prompt goes only to Sluice.
- **A saved password never follows a site somewhere else.** When how a site connects is changed from the terminal (its type, address, port, login, encryption, jump host or proxy), Sluice forgets its saved passwords, and you type them again. A site that others connect through can't have its connection changed from the terminal at all. Changes you make in Sluice's window work as before.
- **Each site can limit that**, with **Command line access** in its form: **Full**, **Read only** or **Off**. See [What each site allows](command-line.md#what-each-site-allows). **Read only** still lets a program read every file you can, including ones that hold passwords, such as `.env`. Choose **Off** for a site no program should read.
- **From the terminal, a limit can be lowered but not raised.** There, a **Read only** site also can't be deleted or given another address or login, a new site can't have more access than a limited one with the same address and login, and an **Off** site can't be seen in detail, changed or deleted, or reached through as a jump host typed with its address and login. Only Sluice's window can do those.
- **The limit guards against mistakes. It isn't a lock.** It holds for the `sluice` command and the saved site it's set on. A program running as you could reach the server some other way, for example with your SSH keys, through another saved site for the same server under another address or login, or by changing Sluice's own files.
- **An AI tool sends what it reads to the company that runs it**, including files it reads through the command. See [With AI tools](command-line.md#with-ai-tools).
- After a command, Sluice stays connected to its site for five minutes. During that time, another command can use the site without logging in again.
- Programs running as you can already read your files and SSH keys, so this is the same trust you already give them. If you don't want them to reach your servers through Sluice, leave the command off, or untick **Allow the sluice command** when you're done.
- Files you edit with the command use the same private copies as any edit, described above.

## What Sluice sends over the internet

- Sluice connects only to the servers you add to it. For an S3 site, that's the provider's address, or the endpoint you typed. On Amazon S3, it's also the address of each bucket's own region. A site that goes through a jump host or a proxy connects to those too.
- To tell you about new versions, it asks GitHub for the latest release when it starts and once a day after that. It requests `https://api.github.com/repos/getsluice/sluice-releases/releases/latest` with the header `User-Agent: Sluice/<version>`. To stop it, turn off **Tell me when a new version is available** in Settings › General.
- It sends no analytics, crash reports or usage data.
- Your saved sites, settings and the copies of files you're editing stay on your computer.
- If you open files in another app, such as VS Code, that app's own privacy terms apply to it.

The [privacy policy](../PRIVACY.md) has the details, for the app and for the website.
