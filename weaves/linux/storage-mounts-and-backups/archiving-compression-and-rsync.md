---
id: "91a134be-a1c7-5b60-9445-12ef6615e96f"
slug: archiving-compression-and-rsync
title: Archives with tar, gzip, and rsync
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: linux/storage-mounts-and-backups/archiving-compression-and-rsync
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: man-tar
    publisher: GNU Project / Linux man-pages
    title: 'tar(1): an archiving utility'
    url: https://man7.org/linux/man-pages/man1/tar.1.html
    accessed: "2026-12-09"
    license: GPLv3+
  - id: man-rsync
    publisher: Samba Team / Linux man-pages
    title: 'rsync(1): a fast, versatile, remote and local file-copying tool'
    url: https://man7.org/linux/man-pages/man1/rsync.1.html
    accessed: "2026-12-09"
    license: GPLv3+
  - id: arch-rsync
    publisher: Arch Linux Project
    title: 'ArchWiki: rsync'
    url: https://wiki.archlinux.org/title/Rsync
    accessed: "2026-12-09"
    license: GFDL 1.3
---

# Archives with tar, gzip, and rsync

## In plain words

Linux separates **archiving** (bundling files, permissions, and timestamps into one stream with `tar`) from **compression** (`gzip`, `zstd`, or `xz` shrinking a single byte stream), and provides `rsync` for file synchronization across local paths or SSH hosts. [src:man-tar] [src:man-rsync]

`tar` uses three core mode flags (`-c` creates an archive, `-x` extracts it, and `-t` lists its contents without extracting) together with `-f file` to specify the archive filename (always immediately before the filename). Adding `-z` compresses with `gzip` (`.tar.gz`), `-J` uses `xz`, and `--zstd` uses `zstd`; when listing (`-t`) or extracting (`-x`), GNU `tar` can also auto-detect compression without an explicit compression flag, though passing `-z` explicitly stays portable. Pass `-C /target/dir` to change directory before extracting members into a chosen existing destination directory. [src:man-tar]

For ongoing backups and mirrors, `rsync -avh` combines archive mode (`-a`, preserving permissions, symlinks, and modification times), verbose output (`-v`, listing transferred filenames and `deleting` lines), and human-readable sizes (`-h`), skipping files whose size and modification time match at the destination. Over remote transfers such as SSH (`user@host:/dest/`), its delta algorithm sends unmatched data and references to matching blocks in the destination's basis file (and adding `-z` compresses data in transit), whereas local copies default to whole-file transfer (`--whole-file`). Always preview destructive flags like `--delete` using `-n` (`--dry-run`) together with `-v` (to list affected paths and deletions) or `-i` (to itemize each proposed content or attribute change), and pay strict attention to whether the **source path** ends with a trailing slash `/`. [src:man-rsync] [src:arch-rsync]

## Picture

```quarry-visual
caption: tar -czf bundles a source directory into one compressed archive, while rsync previews changes with --dry-run before syncing to the mirror destination. [src:man-tar] [src:man-rsync]
alt: 'A left-to-right flowchart: top branch goes from Source dir through tar -czf to backup.tar.gz; bottom branch goes from Source dir through rsync -avh --dry-run to a Dry run OK decision, then removes --dry-run to run rsync -avh into Mirror dest.'
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        S[Source dir] -->|tar -czf| A[(backup.tar.gz)]
        S -->|rsync -avh --dry-run| C{Dry run OK?}
        C -->|Yes: remove --dry-run| R[rsync -avh]
        R --> M[Mirror dest]
    title: tar archives vs rsync sync
  alt: 'A left-to-right flowchart: top branch goes from Source dir through tar -czf to backup.tar.gz; bottom branch goes from Source dir through rsync -avh --dry-run to a Dry run OK decision, then removes --dry-run to run rsync -avh into Mirror dest.'
```

![A left-to-right flowchart: top branch goes from Source dir through tar -czf to backup.tar.gz; bottom branch goes from Source dir through rsync -avh --dry-run to a Dry run OK decision, then removes --dry-run to run rsync -avh into Mirror dest.](./assets/diagrams/archiving-compression-and-rsync-picture-1.svg)

## Why it works

Unlike plain `cp -r`, `tar` and `rsync -a` preserve permissions, symlinks, and timestamps, and over remote links `rsync` avoids resending files whose size and modification time match instead of copying an entire tree from scratch on every run. [src:man-rsync] Listing members with `tar -tf` before extracting shows whether an archive unpacks into a single top-level directory or directly into the target directory. [src:man-tar]

## The rule

Inspect unfamiliar archives with `tar -tf` before extracting with `-C`, preview every `rsync --delete` command with `--dry-run` (`-n`), and verify trailing slashes on `rsync` sources (`src/` copies contents; `src` copies the directory itself). [src:man-tar] [src:man-rsync]

## How to do it

1. Create a gzip-compressed backup archive with `tar -czf etc-backup.tar.gz /etc/nginx`. [src:man-tar]
2. List an archive's paths before unpacking with `tar -tzf etc-backup.tar.gz`, then create a fresh empty destination directory and extract into it in one guarded chain: `RESTORE_DIR=$(mktemp -d) && tar -xzf etc-backup.tar.gz -C "$RESTORE_DIR"` (if you choose a fixed path instead, chain `mkdir /tmp/restore && tar -xzf etc-backup.tar.gz -C /tmp/restore` so extraction stops if the directory already exists). [src:man-tar]
3. Dry-run an incremental backup mirror with `rsync -avhn --delete /srv/app/ /mnt/backup/app/` and review every listed change. [src:man-rsync]
4. Once the dry run matches expectations, remove `-n` to run the reviewed local sync (`rsync -avh --delete /srv/app/ /mnt/backup/app/`). For a remote host over SSH (`-e ssh` is the default with `host:` targets), preview that remote command with `-n` first and then run `rsync -avhz /srv/app/ ops@backup:/srv/backups/app/`, where `-z` compresses data in transit. [src:man-rsync]
5. Test every backup strategy periodically by restoring into a scratch directory (extracting a `tar` archive with `-C`, or copying back from an `rsync` mirror with `rsync -avh /mnt/backup/app/ /tmp/restore-test/`) and comparing checksums against the source with `sha256sum`. [src:arch-rsync]

## Worked example

```quarry-example
- id: linux/storage-mounts-and-backups/archiving-compression-and-rsync/tar-and-rsync-dry-run
  title: Create and list a tar.gz archive and preview an rsync mirror
  code: |-
    tar -czf configs.tar.gz /etc/nginx/nginx.conf /etc/nginx/conf.d
    tar -tzf configs.tar.gz
    rsync -avhn --delete /srv/www/ /mnt/backup/www/
  stdin: ""
  output: |
    tar: Removing leading '/' from member names
    etc/nginx/nginx.conf
    etc/nginx/conf.d/
    etc/nginx/conf.d/site.conf
    sending incremental file list
    deleting stale.html
    index.html

    sent 142 bytes  received 22 bytes  328.00 bytes/sec
    total size is 4.12K  speedup is 25.12 (DRY RUN)
  text: GNU `tar` strips leading `/` by default so member paths stay relative on extraction; `-tzf` lists members without writing files. `rsync -avhn --delete` prints `(DRY RUN)` on the final summary line and lists `deleting stale.html` without modifying `/mnt/backup/www/`. [src:man-tar] [src:man-rsync]
```

## Trace

```quarry-trace
caption: Compare how a trailing slash on the `rsync` source changes the destination layout [src:man-rsync]
columns:
- Command
- What gets copied
- Resulting path at destination
rows:
- cells:
  - '`rsync -a /srv/app /backup/`'
  - Directory `app` and its contents
  - '`/backup/app/file.txt`'
  text: No trailing slash on `/srv/app` creates an `app` subfolder inside `/backup/`. [src:man-rsync]
- cells:
  - '`rsync -a /srv/app/ /backup/`'
  - Contents directly into `/backup/`, applying `/srv/app`'s attributes to `/backup/` under `-a`
  - '`/backup/file.txt`'
  text: A trailing slash copies the contents of `/srv/app` directly into `/backup/` and, with `-a`, applies `/srv/app`'s directory attributes (such as permissions and timestamps) to `/backup/`. [src:man-rsync]
- cells:
  - '`rsync -ain --delete src/ dst/`'
  - Nothing (simulation only)
  - Destination is unchanged; itemizes proposed additions, updates, and deletions
  text: '`-n` (`--dry-run`) simulates without modifying `dst/`, and `-i` itemizes proposed additions, updates, and deletions before running `--delete` for real. [src:man-rsync]'
- cells:
  - '`tar -xzf a.tar.gz -C /tmp/out`'
  - Archive members into `/tmp/out`
  - '`/tmp/out/...`'
  text: '`-C /tmp/out` changes `tar`''s working directory to `/tmp/out` before extracting members there instead of into the caller''s current directory. [src:man-tar]'
```

## The trap

Combining `rsync --delete` with the wrong trailing slash, or swapping source and destination, can delete files across the destination directory. With `tar`, `-f` must directly precede the filename: writing `tar -cfz out.tar.gz dir` accidentally creates a file literally named `z`. [src:man-rsync] [src:man-tar]

## Quick checks

```quarry-quick
- id: linux/storage-mounts-and-backups/archiving-compression-and-rsync/rsync-trailing-slash
  q: The directory `/backup` holds sibling folders `/backup/db` and `/backup/www`, and `/srv/www/` contains only website files (such as `index.html`, with no `db` or `www` subdirectory). Between `rsync -a --delete /srv/www/ /backup/www/` and `rsync -a --delete /srv/www/ /backup/`, which command uses `/backup/www/` as the mirror root, and what would the other command delete?
  a: '`rsync -a --delete /srv/www/ /backup/www/` uses `/backup/www/` as the mirror root (preview with `-n` first); `rsync -a --delete /srv/www/ /backup/` treats `/backup/` as the mirror root and deletes `/backup/db` and `/backup/www` (along with any other entries in `/backup/` absent from `/srv/www/`).'
  why: A trailing slash on `/srv/www/` syncs its contents directly into the specified destination directory, so `--delete` removes extraneous entries inside that destination root.
  cite: man-rsync
- id: linux/storage-mounts-and-backups/archiving-compression-and-rsync/tar-inspect-flag
  q: Which `tar` command lists the contents of `release.tar.gz` without extracting any files to disk?
  a: '`tar -tzf release.tar.gz` (or `tar -tf release.tar.gz` with modern auto-detection).'
  why: '`-t` lists archive members without writing them, letting you verify paths before unpacking.'
  cite: man-tar
- id: linux/storage-mounts-and-backups/archiving-compression-and-rsync/tar-f-flag-order
  q: Running `tar -tzf nginx-backup.tar.gz` prints `etc/nginx/nginx.conf` (no leading `/`). From `/home/ops`, what path does `tar -xzf nginx-backup.tar.gz` write without `-C`, and what path does `sudo tar -xzf nginx-backup.tar.gz -C /` target instead?
  a: Without `-C`, it extracts to `/home/ops/etc/nginx/nginx.conf`; with `-C /`, it targets the live file `/etc/nginx/nginx.conf`.
  why: GNU `tar` strips leading `/` by default so archived paths stay relative to the extraction working directory, which is why restore tests extract with `-C` into a fresh scratch directory rather than `/`.
  cite: man-tar
```
