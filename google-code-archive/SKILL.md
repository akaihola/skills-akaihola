---
name: google-code-archive
description: Find out what happened to a project that was hosted on Google Code (code.google.com, closed 2016) - its metadata, release downloads and last Subversion revision - from the Google Code Archive's static JSON and source zip. Use when an old repository, mirror or dependency points to code.google.com/p/NAME or NAME.googlecode.com.
---

# Google Code Archive

Google Code closed in January 2016. The archive's web page
`https://code.google.com/archive/p/NAME` needs JavaScript, but the data behind
it is static files on Google Cloud Storage that `curl` and `jq` can read.
Verified on 2026-11-21 with the `pyffmpeg` project.

Link people to `https://code.google.com/archive/p/NAME`; the old
`https://code.google.com/p/NAME/` addresses no longer work.

## Metadata and downloads

```bash
B=https://storage.googleapis.com/google-code-archive/v2/code.google.com/NAME
curl -sf "$B/project.json" | jq '{name, summary, license, stars, labels, movedTo, repoType}'
curl -sf "$B/downloads-page-1.json" |
  jq -r '.downloads[] | [.filename, .fileSize, (.uploadDate | todate), .summary] | @tsv'
```

- `uploadDate` is Unix seconds. Release tarballs listed here may be newer
  than anything committed to the repository: pyffmpeg's last code commit was
  2010-01-18, but releases 2.0 and 2.1 beta were uploaded later as tarballs
  only.
- `movedTo` is the project's own "moved to" URL, often empty.
- Untested: `downloads-page-2.json` for projects with more downloads.

## Source and the last revision

```bash
curl -sfO https://storage.googleapis.com/google-code-archive-source/v2/code.google.com/NAME/source-archive.zip
unzip -q source-archive.zip -d src
```

For a Subversion project the zip is a working copy of the whole repository
(`trunk/`, `branches/`, `tags/`, `wiki/`), not its history. It still tells when
the code last changed: each `.svn/entries` file (format 10) has the committed
date on line 10 and the committed revision on line 11.

```bash
find src -path '*/.svn/entries' -exec awk 'NR==10||NR==11{printf "%s ", $0} END{print FILENAME}' {} \; |
  sort -k2 -n | tail
```

Ignore the other timestamps in `entries`; those from 2016 are the time of the
archive's own checkout. Untested: projects that used Git or Mercurial.
