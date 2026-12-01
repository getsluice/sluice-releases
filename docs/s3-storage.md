# S3 storage

[User guide](README.md) › S3 storage

This page is about what only S3 sites have: storage classes, files archived in Glacier, versions, deleted files, and unfinished uploads. [Sites](sites.md#s3-sites) explains the S3 site form, and [Browsing](browsing.md#s3-buckets-and-folders) explains how buckets and folders show.

## Storage classes

Every file on S3 is kept in a storage class. The class sets how S3 keeps the file, and what it costs to keep and to read.

- Uploads go in the class the site's **Storage class for uploads** names. See [Sites](sites.md#storage-class-for-uploads).
- While an upload runs, its row in the Transfers tab ends with the class, such as "62% · 1.4 MB/s · Standard-IA".
- The file list's **Class** column shows each file's class.

Sluice offers these classes for each provider:

| Provider | Classes |
| --- | --- |
| Amazon S3 | Standard, Intelligent-Tiering, Standard-IA, One Zone-IA, Glacier Instant Retrieval, Glacier Flexible Retrieval and Glacier Deep Archive. |
| Cloudflare R2 | Standard and Infrequent Access. |
| DigitalOcean Spaces, Wasabi, Backblaze B2, and MinIO or other | Standard. |

A file in a class Sluice doesn't know shows that class by its own name.

### Change the class of files

1. Select one or more files, or folders, and choose **Properties**.
2. Choose the class in **Storage class**.
3. For a folder, tick **Apply to everything inside**. A folder has no class of its own, so its menu can be used only once this is ticked, and it says "Choose a class" until you choose one.
4. Choose **OK**.

The change shows as a row in the Transfers tab, which says "Changing class…" and then "Class changed ✓". It can't be paused.

Sluice changes a file's class by copying it onto itself in the new class. The file keeps its content type, its modified time, its other details and its encryption. In a bucket with versioning, each change adds a new version, and the older version stays in its old class.

Some files can't change class:

- An archived file, or one still coming back, has its **Storage class** menu greyed out, and Properties says "Bring it back from the archive to change its class."
- A file that another app uploaded with an encryption key of its own can't be changed, because Sluice doesn't have the key. Sluice says "This file is encrypted with your own key, which Sluice doesn't have."

In a folder, the row carries on past such files, and lists them at the end. See [Folders on S3](transfers.md#folders-on-s3).

## Archived files

Files in **Glacier Flexible Retrieval** and **Glacier Deep Archive**, and **Intelligent-Tiering** files that S3 has moved to its archive tiers, are archived. S3 keeps them, but can't send them until they're brought back. Files in **Glacier Instant Retrieval** aren't archived, and can be read straight away.

The **Class** column shows an archived file's state before its class:

| Class column | What it means |
| --- | --- |
| Archived · Glacier Flexible Retrieval | The file is archived. Bring it back to download it, edit it, rename it or change its class. |
| Coming back… · Glacier Deep Archive | You've asked for it back, and S3 is bringing it back. |
| Back until 2 Dec · Glacier Flexible Retrieval | A copy is back, and you can download it until that day. Then S3 removes the copy, and the file is archived again. |

Hover over a cell to see all of it, if the column is too narrow.

While a file is archived:

- A download of it fails with "This file is archived. Bring it back first.", and its row in the Transfers tab has **Bring Back**.
- A folder download carries on past it, and lists it at the end with the files it couldn't do. **Show Files** on the row then has **Bring Back from Archive…**.
- A folder with archived files in it can't be renamed. Sluice says, for example, "3 files in this folder are archived, so it can't be renamed yet. Bring them back from the archive first."

### Bring Back from Archive…

1. Select archived files, or folders, and right-click. Choose **Bring Back from Archive…**. For a folder, Sluice brings back every archived file in it.
2. Choose the **Speed**. The sheet says how long each takes, and what it costs:

| Speed | What the sheet says |
| --- | --- |
| Fast | 1–5 minutes. Costs the most. Glacier Flexible Retrieval only. |
| Standard | 3–5 hours, or about 12 for Glacier Deep Archive. |
| Bulk | 5–12 hours, or up to 48 for Glacier Deep Archive. Costs the least. |

3. In **Keep the copy for … days**, type how many days S3 keeps the copy it brings back, from 1 to 365. The default is 7. The sheet says "From 1 to 365 days." under it, and won't take any other number.
4. Choose **Bring Back**, which is the default. **Cancel** or Escape closes the sheet.

**Standard** is the speed the sheet starts on. **Fast** is greyed out when none of the files is in Glacier Flexible Retrieval. If you choose Fast for a mix of files, or for a folder, the sheet says "Fast is for Glacier Flexible Retrieval only. Other files come back at Standard speed."

When all the files are in Intelligent-Tiering, the sheet has no days to choose. It says "Intelligent-Tiering files have no days to choose: they stay back until they're next archived."

### While files come back

The bring-back shows as a row in the Transfers tab, such as "Coming back… · 2 of 5 back". It can't be paused.

- While Sluice is open, the row checks the files every 10 minutes.
- Once every file is back, it says "Back until 2 Dec ✓", with the earliest day a copy is kept until. Intelligent-Tiering files say "Back ✓".
- Sluice doesn't ask again for a file that's already coming back, or already back, because asking again would renew its copy, at a cost.
- If Amazon has no room for Fast bring-backs at the moment, Sluice says "Fast bring-backs aren't available right now. Choose Standard or Bulk."

S3 does the work, so quitting Sluice doesn't stop a bring-back. The row goes when you quit, but the **Class** column still shows "Coming back…" and then "Back until …".

Sluice doesn't download a file by itself once it's back. Download it while the **Class** column says "Back until …".

## Versions

A bucket with versioning keeps the older versions of each file. Versioning is turned on in your provider's console. Sluice shows the versions when versioning is on, or suspended.

Select one file and choose **Properties**. Under **Versions**, it lists the file's versions, newest first, each with its **Date**, **Size** and **Class**. The current one is marked **Current**, and is chosen when the sheet opens. Click another to choose it.

- **Download…** asks for a folder, then downloads the chosen version in the Transfers tab. It's saved under the file's name with the version's date and time, such as `report (2026-11-20 14.02).pdf`.
- **Make Current** copies the chosen version on top of the file, as its newest version. The version that was current stays as a version, so nothing is lost. The list then shows the new current version.
- **Bring Back from Archive…** brings back a version that's archived. It opens the same sheet as for a file.

**Download…** and **Make Current** are greyed out for a version that's archived or still coming back. **Make Current** is greyed out for the current version.

When versioning is suspended, making an older version current could replace another version for good. Sluice doesn't do that. It says "Versioning is suspended in this bucket, so making this version current would replace another version for good."

### Deleting and renaming in a bucket with versioning

- When versioning is on, a delete keeps the older versions. So the delete question says "Older versions stay in the bucket. Show Deleted Files to get them back." instead of saying the delete can't be undone.
- When versioning is on or suspended, the rename sheet says "Older versions stay under the old name."

## Deleted files

In a bucket with versioning, a deleted file can be got back.

Choose View › **Show Deleted Files**. Each S3 tab then also lists the files and folders whose newest version is a deletion. They're greyed out, with **Deleted** after the name, and they can't be opened. Choose it again to hide them. It applies to every S3 tab, and it's greyed out in the menu on other kinds of site.

To get them back, select them, right-click and choose **Undelete**. Sluice removes the deletion, so the version before it is current again. For a folder, it does this for everything inside. The undelete shows as a row in the Transfers tab, which says "Undeleting…" and then "Undeleted ✓". It can't be paused.

The right-click menu of a deleted item has only **Undelete** and **Copy path**.

## Unfinished uploads

A big file goes up to S3 in parts. Until the last part is in, S3 keeps the parts as an unfinished upload, which takes space in the bucket. When you cancel an upload, Sluice clears its parts. See [Big files on S3](transfers.md#big-files-on-s3).

A bucket's **Properties** lists any unfinished uploads in it, so none are left there by mistake:

- At the list of buckets, select a bucket and choose **Properties**.
- On a site with a **Bucket**, choose **Properties** at the top level with nothing selected.

Under **Unfinished uploads**, each one shows its **Name**, when it was **Started**, and its **Size so far**. Uploads from other apps are listed too. **Can continue** marks the ones Sluice can still carry on with. If there are none, it says "No unfinished uploads."

- **Clear** clears one, and **Clear All** clears every one listed.
- Sluice asks first, such as "Clear the unfinished upload of “backup.tar”?", with **Cancel** and **Clear**. It says "Its parts are deleted from the bucket." For an upload marked **Can continue**, it adds that Sluice can then no longer carry on with it from where it stopped.
- An upload that's being sent right now isn't cleared. Sluice says, for example, "“backup.tar” is being uploaded right now, so it wasn't cleared. Pause its transfer to clear it."
