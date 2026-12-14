<p align="center"><img src="media-sorter-icon.png" width="96" height="96" alt="Media Sorter icon: a stack of photos with a green check mark"></p>

# Media Sorter: downloads

This page holds the installable packages of **Media Sorter**, a program that runs on your own computer and helps you
sort big folders of photos and videos: it finds exact and near-duplicate files, groups shots taken together, scores each
file, lets you search, tag and rate, and moves rejects to a review folder. It never deletes anything by itself, and your
photos stay on your computer unless you choose a cloud AI option.

The program's source code is not published here. This page only carries the finished downloads.

## Get it (Windows)

1. Open **[Releases](../../releases/latest)** and download `MediaSorter-x.y.z.zip` and `SHA256SUMS` from the newest release.
2. *(Optional, recommended.)* Check the download is complete and unchanged. In PowerShell, in the folder you saved it to:
   `Get-FileHash MediaSorter-x.y.z.zip -Algorithm SHA256`
   The long code it prints must be identical to the code in `SHA256SUMS` (and in the release notes).
3. Right-click the zip, choose **Extract All**, open the new folder and double-click **`install.bat`**.
4. Windows may say **"Windows protected your PC"** (SmartScreen). The program is not code-signed yet, so this is expected.
   Click **More info**, then **Run anyway**.
5. Wait for "Done". The first install takes a few minutes: it downloads its own Python and ffmpeg (about 120 MB) and
   nothing else on the computer is changed. Afterwards use the **Media Sorter** shortcut on the Desktop or Start menu.

Mac: a `install.command` is included for Apple M-series Macs, but it has not been tried on a Mac yet.

## Update

An installed copy (version 0.12.1 or newer) offers an **Update** button when a newer release is published here (0.12.0 can only be updated by hand, below, or by adding one line to its `config.json`: `"update_source": "10xequity/media-sorter-releases"`). It downloads the new zip and its
`SHA256SUMS`, and installs only if the checksum matches and the version is newer. The previous version is kept: run
`update.bat --rollback` to go back. Your library, settings and exports are never touched. If you do not want the app to
look for updates, turn on **Offline mode** in its settings.

You can also update by hand: save the new zip next to its `.sha256` file and drag the zip onto `update.bat`.

## Current release: 0.12.1

`MediaSorter-0.12.1.zip` is 315,601 bytes with SHA-256
`6a243ef1abfeaccad3663aec56c9325fce8539fc8059276246666af1dee0d446`.

Every release page lists the checksum of its own zip. If the code you compute does not match, do not install it.
Older: 0.12.0 (190,268 bytes, `016d89141da085f45bd9ecbed6698059d0d25270231f5459a9e26da0e680becc`).
