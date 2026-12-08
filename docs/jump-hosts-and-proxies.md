# Jump hosts and proxies

[User guide](README.md) › Jump hosts and proxies

Some servers can't be reached straight from your computer. Either they sit behind another server you log in to first, called a jump host or a bastion, or your network sends connections out through a proxy. Sluice can connect through either, or both, for every site type: SFTP, SCP, FTP and FTPS, WebDAV and S3.

Nothing changes until you set one up. A new site connects directly, and the default proxy in Settings starts as **None**.

## The Connection line

![The site form for a Database site on db.internal, with its Connection line open: Connect through Bastion, and the Proxy menu greyed out with the hint Set by Bastion](images/site-form-jump.png)

At the bottom of each site's form, a line says how the site is reached, such as "Connection: Direct · default proxy (none)". Click it to open it. It opens by itself for a site that has a jump host or a proxy of its own, and when one of its fields needs fixing.

The line reads, for example:

- `Direct · default proxy (none)`: no jump host, and the default proxy, here None;
- `Direct · system proxy`: no jump host, and whatever proxy this computer's settings name;
- `through bastion`: the site goes through your saved site called bastion, which connects as it does on its own;
- `through bastion.example.com · SOCKS5 proxy.example.com:1080`: the site goes through a jump host typed into its form, reached through the site's own SOCKS5 proxy.

Open, the line has two menus: **Connect through** and **Proxy**.

## Connect through

- **Directly** is the default.
- **One of your saved SFTP or SCP sites**, listed by name, in their folders. Sluice connects to that site first, and goes on to this one from there.
- **Type a jump host…** is for a jump host you haven't saved as a site. Fill in:
  - **Jump host** and **Port**, which starts at 22;
  - **User**;
  - **Log in with**: Password, Key file, SSH agent or One-time code, as for a site. Leave **Save password** ticked to save a password, encrypted like a site's. Untick it, or leave a key's **Passphrase** empty, and Sluice asks when it connects. When a password is saved, the empty field says "Unchanged".

### Through a saved site

A saved jump site is reached exactly as it connects on its own: through its own proxy, and its own **Connect through**. So it connects the same way whether you open it or go through it.

- While **Connect through** names a saved site, this site's **Proxy** menu is greyed out, with the hint "Set by", then the jump site's name. To change the proxy, change the jump site's.
- A jump site can itself go through another one. Sluice follows each site's **Connect through**, up to 5 jump hosts. With more, it says "This site's route has more than 5 jump hosts."
- A site that would loop back to this one is greyed out in the menu, with the tooltip "This would loop back to this site."
- If the jump site is changed to FTP, WebDAV or S3, which can't be jump hosts, it's treated as gone in the same way, and the hint names it, such as "bastion isn't an SFTP or SCP site any more."
- If the jump site is deleted, **Connect through** shows **Directly**, with the hint "The site this one went through no longer exists." Until you save the form, connecting says "The site this one connects through no longer exists. Choose another in Connection." Choose another site, or save the form as it is to connect directly.

### One connection for many sites

Sites that go through the same saved site share one connection to it. It opens with the first of them, and closes when the last one is done. A typed jump host is shared only by sites whose jump host, port, user and proxy are all the same.

If the connection to the jump host drops, every tab that goes through it reconnects as usual, the jump host first. Keepalives run on the jump host's connection too.

### Logging in to a jump host

A jump host's identity is checked as any SSH server's is. The first time, Sluice asks **Trust this server?** about it, and it warns you if the jump host's key ever changes. The site's own identity, or its certificate, is then checked on the real site, as without a jump host. See [Security and privacy](security-and-privacy.md#jump-hosts-and-proxies).

Questions for a jump host's password, passphrase or one-time code name the jump host, so you know which login they're for.

## Proxy

- **Use the default** is the default. It follows the default proxy in Settings, named in brackets, such as "Use the default (none)". See [The default proxy](#the-default-proxy).
- **None**: no proxy for this site, whatever the default.
- **Use the system's settings** follows this computer's proxy settings, automatic proxy configuration included. Sluice asks the system for each connection. It uses the first SOCKS5 or HTTP proxy the system offers, or connects directly when the system says to. It skips SOCKS4 and other kinds.
- **SOCKS5** or **HTTP**: a proxy of the site's own. Fill in **Proxy host** and **Port**, which starts at 1080 for SOCKS5 and 8080 for HTTP. Fill in **User** and **Password** if the proxy asks for a login. **Save password** works as it does for the site.

With a typed jump host, the proxy carries the connection to the jump host, and the jump host carries it on to the site. The proxy sees only the jump host's address.

- **SOCKS5** sends server names for the proxy to look up, so names that only work inside your network work.
- **An HTTP proxy** carries every site type through a tunnel (HTTP CONNECT), WebDAV and S3 included.
- **Proxy logins** are a user name and a password. A proxy that asks for another kind of login, such as NTLM or Kerberos, gives the message "This proxy asks for a kind of login Sluice doesn't support yet."

If a proxy password isn't saved, Sluice asks for it once when a tab connects, with the title "Password for the proxy", then the proxy's host and port.

## The default proxy

![Settings, Connections: Default proxy for all sites set to SOCKS5, with the proxy host proxy.example.com, port 1080 and the user shop](images/settings-connections.png)

**Default proxy for all sites**, in Settings › Connections, is the proxy every site follows unless it sets its own. It offers **None**, which it starts as, **Use the system's settings**, **SOCKS5** and **HTTP**, with the same fields as a site's. Each site can follow it, turn it off with **None**, or set its own.

Its password is saved encrypted, like a site's. While one is saved, the field says "Saved". Untick **Save password** to forget it. See [Settings](settings.md#connections).

## FTP and FTPS

FTP opens a new connection for each transfer and each folder listing.

- Through a jump host or a SOCKS5 proxy, every one of these connections goes through too.
- Through an HTTP proxy, Sluice asks the proxy for each one, and some proxies refuse. Sluice then says "The proxy wouldn't open FTP's transfer connection. Ask for FTP to be allowed, or use SOCKS5 or a jump host." When you choose HTTP for an FTP site, the form says "Some proxies refuse FTP transfers."

## The status bar

A tab's status bar names its route, such as:

- `SFTP · via bastion · Connected`;
- `WebDAV · via proxy · Connected`;
- `S3 · Amazon S3 · eu-west-2 · via bastion and proxy · Connected`.

The jump host it names is the one the site connects through. The lock still describes the connection to the site itself. When the system's settings say to connect directly, the status bar names no route.

## Changes

A change to a site's Connection, or to the default proxy, counts from the next connection. Open tabs keep the route they connected with.

## Imported sites

Importing your SSH config fills in `ProxyJump`, and imports from WinSCP bring over a site's tunnel and its SOCKS5 or HTTP proxy. See [Importing sites](importing-sites.md#jump-hosts-and-proxies).

Sites imported with Sluice 1.6 that go through another server came over without their jump host. Set it once in each site's Connection line. Importing again doesn't change sites already in Sluice.

## What Sluice doesn't do

- `ProxyCommand` lines in an SSH config.
- SOCKS4 proxies, and proxy logins other than a user name and a password.
- Agent forwarding, and port forwarding for other apps.
- Sluice's check for new versions follows this computer's proxy settings, not the default proxy.

The messages a route can give are in [Troubleshooting](troubleshooting.md#jump-hosts-and-proxies).
