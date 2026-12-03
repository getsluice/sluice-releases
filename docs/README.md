# Sluice user guide

Sluice is a free file manager for your servers. It connects over SFTP, SCP, FTP, FTPS and WebDAV, and to Amazon S3 and S3-compatible storage. It opens files in its built-in editor or VS Code, with every save uploaded straight back to the server. It can also bring over the sites you've saved in other apps.

This guide is for Sluice 1.6. Sluice is currently for macOS.

## Pages

1. [Getting started](getting-started.md): installing Sluice, opening it the first time, and connecting to your first server.
2. [Sites](sites.md): the site form, field by field, for SFTP, SCP, FTP, WebDAV and S3, and how to keep sites in folders.
3. [Importing sites](importing-sites.md): bringing over the sites you've saved in FileZilla, Cyberduck, WinSCP and your SSH config, what comes over, and what doesn't.
4. [Browsing](browsing.md): tabs, the folder tree, the file list, the path bar, hidden files, sorting, the status bar, the keyboard, and S3 buckets.
5. [Editing files](editing.md): double-click editing, which app opens a file, upload on save, and what happens when the server's copy has changed.
6. [Transfers](transfers.md): uploads and downloads, the transfer panel, pausing and retrying, reconnecting after a drop, big files on S3, and S3 uploads that carry on after a quit.
7. [S3 storage](s3-storage.md): storage classes, bringing files back from Glacier, versions, deleted files, and unfinished uploads.
8. [Terminal and Find](terminal-and-find.md): a terminal on the server, and finding files by name.
9. [Settings](settings.md): every setting, pane by pane.
10. [Security and privacy](security-and-privacy.md): server identity checks, certificates, plain FTP and HTTP, redirects, saved passwords and secrets, and what Sluice sends over the internet.
11. [Troubleshooting](troubleshooting.md): what Sluice's messages mean, what to do about them, and how to report a problem.

## What works today

| Protocol | Status |
| --- | --- |
| SFTP | Works today. |
| SCP | Works today, for servers without SFTP. |
| FTP and FTPS | Works today. FTPS is the default for FTP sites. |
| WebDAV | Works today, including Nextcloud and ownCloud. HTTPS is the default for WebDAV sites. |
| Amazon S3 and S3-compatible storage | Works today, including Cloudflare R2, DigitalOcean Spaces, Wasabi, Backblaze B2 and MinIO. |

## Also in this repository

- [LICENSE.md](../LICENSE.md): the licence for the Sluice app.
- [TERMS.md](../TERMS.md): the terms of use.
- [PRIVACY.md](../PRIVACY.md): the privacy policy.
- [THIRD-PARTY-NOTICES.txt](../THIRD-PARTY-NOTICES.txt): the open-source components Sluice includes, and their licences.
