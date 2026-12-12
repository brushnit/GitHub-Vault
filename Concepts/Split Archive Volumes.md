---
type: concept
aliases: []
tags:
  - concept
  - archive
---
# Split Archive Volumes

> [!note] General background
> This definition is general background. It is not taken from the project source.

A split archive is one archive stored as several files of a fixed maximum size. These files are called volumes. Each volume has a numbered extension, such as `.001` and `.002`. Splitting lets a large archive fit under a host file size limit.

## Used in

- [[local-audio-files]]: `backup.py` runs 7-Zip as a subprocess to archive `music/` into `data/`.
  - Command options: `a`, `-tzip`, `-p<key>`, `-mem=AES256`, `-v99m`, `-y`. The call uses `check=True`.
  - Volume size: 99 MiB = 103,809,024 bytes. The last volume holds the remainder.
  - Reason: stay under hosts with a 100 MB file limit.
  - Format: plain zip with AES-256. Not a solid archive. M4A is already compressed.
  - Output: `data/music.zip.001`, `data/music.zip.002`, and so on.
  - Restore: put all volumes in one folder. Open the `.001` file with 7-Zip.
  - The script deletes every file in `data/` before it archives. A failed run leaves no backup.
