# Transfers

[User guide](README.md) › Transfers

## Upload

Uploads go into the folder the file list shows.

- Drag files or folders from Finder onto the file list.
- Or choose **Upload** on the toolbar, File › Upload…, or **Upload…** in the right-click menu. A panel opens for you to choose files or folders. Pick them and choose **Upload**.

On WebDAV sites, an uploaded file keeps its own modified time on Nextcloud and ownCloud. On other WebDAV servers, the server sets the file's time itself.

On S3 sites, each file goes in the site's **Storage class for uploads**. Sluice stores the file's own modified time with it, and a download from S3 gives the file that time again. The file list's **Modified** shows when S3 got the file. See [Big files on S3](#big-files-on-s3).

## Download

Select the files and folders to download, then choose **Download** on the toolbar, File › Download…, or **Download…** in the right-click menu. A panel opens for you to choose the folder to download into.

The folder it suggests is set in Settings › Transfers › **Download into**: **The last folder used**, which is your Downloads folder the first time, or a folder you choose.

## Folders and links

Folders go with everything in them.

Links are handled carefully. When you upload, a link to a file is copied as the file it points to. A link to a folder, a link to nothing, and a link that loops back on itself are skipped, and the transfer's row says how many, such as "2 links skipped". Downloads follow the same rules.

## When a file is already there

What happens when a file with the same name is already there is set in Settings › Transfers › **When a file already exists**. The default is **Ask**. Sluice then asks, showing the size and date of the existing file and of the new one:

- **Skip**, the default, leaves the existing file as it is.
- **Overwrite** replaces it.
- **Rename** gives the new file a free name, such as `report (2).txt`.
- **Only if newer** replaces it only if the new file was modified later.
- **Cancel** stops the transfer.

Tick **Apply to all** to give the same answer for the rest of that upload or download.

## The transfer panel

![The transfer panel: finished uploads, a download and a delete, two uploads under way and one waiting](images/transfers.png)

Transfers show in the **Transfers** tab of the bottom panel. Each row shows the server, the file's name (hover over it for its full path), a progress bar and a status, such as:

| Status | What it means |
| --- | --- |
| Waiting | In line for a free slot. |
| Counting files… | Sluice is finding out how much a folder holds. |
| 62% · 1.4 MB/s | Under way. |
| Paused | You paused it. |
| Waiting for connection | The connection dropped, and Sluice is reconnecting. |
| Waiting for connection · tries again when you next use this site | Sluice stopped reconnecting. The transfer goes on the next time you use the site. |
| 62% · 1.4 MB/s · Standard-IA | An S3 upload under way, and the storage class it goes in. |
| Renaming · 120 items, Deleting · 2,000 items | A folder being renamed on S3, or deleted, and how many items are done. |
| Coming back… · 2 of 5 back | Files coming back from the archive on S3. See [S3 storage](s3-storage.md#while-files-come-back). |
| Uploaded ✓, Downloaded ✓, Saved to server ✓, Deleted ✓ | Done. |
| Renamed ✓, Class changed ✓, Back until 2 Dec ✓, Undeleted ✓ | Done, on S3. |
| Failed · (the reason) | It couldn't finish. |
| 9,998 of 10,000 done. 2 couldn't be. | An S3 folder row did everything it could. See [Folders on S3](#folders-on-s3). |
| Cancelled | You cancelled it. |

Above the rows, a summary says what's going on, such as "2 running · 1 waiting". **Clear finished** removes the rows that are done or cancelled. Failed rows stay, so you can retry them.

To make the panel taller or shorter, drag its top edge. To hide it, choose the arrow at its right. While it's hidden, **Show transfers** in the status bar brings it back, with the summary and the overall progress.

### How many at once

Sluice runs up to three uploads and downloads at the same time. Change it in Settings › Transfers › **Transfers at the same time**, from 1 to 10. Saves from your editor always go first, ahead of everything else waiting, so a big transfer never holds up a save.

## Pause, Resume, Retry and Cancel

Each row has the buttons that fit its state.

- **Pause** stops an upload or download that's running or waiting. Saves and deletes can't be paused, and nor can S3 folder renames, class changes, bring-backs and undeletes.
- **Resume** starts a paused transfer again. Over SFTP, and over FTP where the server supports it, a file continues from where it stopped. Over SCP, a file starts again from the beginning. Over WebDAV, an upload starts that file again from the beginning, and a download continues from where it stopped if the server supports it. Over S3, an upload of a file over 64 MB carries on from the parts S3 already has, a smaller file starts again, and a download continues from where it stopped. A folder continues from the file it had got to.
- **Retry** tries a failed transfer again, or one waiting for its connection, at once.
- **Cancel** stops any transfer that hasn't finished. Cancelling an S3 upload clears its parts from S3.

## Safe uploads

Where the server allows it, Sluice uploads each file to a temporary file in the same folder, then renames it into place in one step. That way the file on the server is never left half written.

Over WebDAV, Sluice doesn't use a temporary file. It sends each file straight to its place, in one step, so a file you replace stays the same file. On Nextcloud and ownCloud, it keeps its shares, links, comments and versions.

Over S3, Sluice doesn't use a temporary file either. S3 keeps all of a file or none of it, so a file is never left half written there.

## Big files on S3

Files over 64 MB go up to S3 in parts, four at a time. Smaller files go up in one piece. S3 takes files of up to 5 TB.

- Parts already sent stay on S3. After a lost connection, sleep or a pause, the upload carries on from them, and sends only the parts still missing. The row's progress counts what S3 already holds.
- If the file on your computer changes while it uploads, the upload stops with "The file changed while it was uploading." **Retry** starts it again from the beginning, and clears its old parts first.
- **Cancel** clears the parts from S3, so they aren't left in the bucket. A bucket's Properties lists any unfinished uploads left there. See [S3 storage](s3-storage.md#unfinished-uploads).
- Downloads from S3 continue from where they stopped, too.

### Checks that what arrived matches

- On Amazon S3, every upload carries a checksum of the whole file. S3 checks it before it keeps the file.
- With other providers, each upload, or each part of one, carries an MD5 checksum, which the server checks as it arrives. If a server refuses that checksum, Sluice uploads without it. Then, where the server answers with the MD5 of what it kept, Sluice compares that with the file.
- If what arrived doesn't match, S3 refuses it, and Sluice says "What reached S3 didn't match the file, so S3 didn't keep it." If Sluice finds the mismatch only after the server kept the file, it says "What reached S3 didn't match the file. Save or upload it again to replace the copy there."
- Sluice checks every download against the checksum S3 stored, or else the file's MD5, or else its size. If it doesn't match, Sluice downloads the file once more from the start. If it still doesn't match, Sluice says "The downloaded file doesn't match the copy on the server.", and never puts the file in place.

### Folders on S3

On S3, one file that can't be done doesn't stop a whole folder. This is true of folder uploads, downloads, deletes and renames, and of class changes, bring-backs and undeletes. The row carries on with the rest, then lists the files it couldn't do. These are, for example, an archived file in a download, a file that changed while it uploaded, or a file your keys don't have permission for.

The row then says how it went, such as "9,998 of 10,000 done. 2 couldn't be."

- **Show Files** lists the files, each with why, such as "beach.jpg — This file is archived. Bring it back first."
- In that list, **Bring Back from Archive…** shows when some of the files are archived. See [S3 storage](s3-storage.md#bring-back-from-archive).
- **Retry**, there or on the row, tries only those files again.
- **Close** is the default.

A lost connection still stops the whole row, which carries on once Sluice has reconnected.

## When the connection drops

Sluice keeps an eye on each connection. If one drops, it reconnects by itself, while the status bar says **Reconnecting…**.

- It tries five times by default, waiting 1, 2, 4, 8 and then 16 seconds before each try. Change the number in Settings › Connections › **If a connection drops, try to reconnect … times**, from 0 to 10. Tries after the fifth wait 30 seconds each.
- It sends a keepalive every 15 seconds by default, and counts three missed replies as a drop. Change it in Settings › Connections › **Send keepalives every … seconds**, from 5 to 300, or untick it to turn keepalives off.
- When your computer wakes from sleep, or its network changes, Sluice checks each connection, and reconnects the ones that don't answer.

Uploads, downloads and saves that were under way wait while Sluice reconnects, then carry on by themselves.

If Sluice runs out of tries, the status bar says **Disconnected**. The next thing you do on that site, such as opening a folder or choosing Refresh, connects again, and waiting transfers go on then. You can also choose **Retry** on a transfer at any time.

A rename, a new folder, a new file or a permissions change that was cut off by a drop is never sent a second time. Sluice says the connection dropped, lists the folder again, and asks you to check whether the change was made.

## Quitting with transfers under way

If you quit while uploads or downloads haven't finished, Sluice warns that they'll stop, with **Quit anyway** and **Cancel**. **Cancel** is the default.

### S3 uploads that carry on after a quit

S3 uploads, of files or of whole folders, and S3 folder renames are remembered when you quit, if they're on a saved site. Downloads, and transfers on other kinds of site, are cancelled at quit as before. So are the rest of the S3 rows, and those of **Connect without saving**.

The quit question says so, such as "1 S3 transfer hasn't finished. Sluice will offer to continue it when it next opens."

The next time Sluice opens, the Sites tab shows a banner, such as "3 S3 transfers didn't finish: 2 folder uploads and 1 folder rename. Continue them?"

- **Continue** puts their rows back in the Transfers tab, and their sites connect.
- **Later** hides the banner until you next open Sluice.
- **Discard** asks first, then forgets them, and clears the parts already sent from S3. It asks, for example, "Discard these 3 S3 transfers? Parts already sent are cleared from S3." For a folder rename, it adds "A folder rename stays split, with some files under the old name and some under the new." **Cancel** is the default.
- If S3 can't be reached, or refuses to clear an upload's parts, Discard keeps that upload, so its storage isn't left behind unseen. The banner comes back with it, saying why, such as "Sluice couldn't clear its parts from S3, so it's still here. You don't have permission to do that here." Discard it again later, or clear it under **Unfinished uploads** in the bucket's Properties. See [S3 storage](s3-storage.md#unfinished-uploads).

When they continue:

- A file partway through carries on from the parts S3 already has, as long as the file on your computer hasn't changed. In a folder, one that has changed goes again from the start.
- A folder upload goes through the folder again, and sends only what isn't on S3 yet. A file S3 already has, at the same size and modified time, is skipped without a question. For other files already there, an **Apply to all** answer you gave before still counts.
- A file no longer in the folder isn't sent. No file is ever deleted on S3.
- A folder rename carries on with the files still under the old name.

If an upload of a single file can't carry on from where it stopped, its row says why, with **Upload Again** and **Discard**. **Upload Again** sends the file from the start, and **Discard** cancels the upload and clears its parts. [Troubleshooting](troubleshooting.md#s3-transfers-that-cant-carry-on-from-where-they-stopped) lists the reasons.
