---
name: jmap
description: Generic JMAP email utilities. Use when syncing emails from any sender domain to disk, querying the local JMAP server, or downloading attachments. The sync script lives at ./.claude/skills/jmap/sync_emails.py inside the Atomikettu repository — always invoke it directly instead of writing ad-hoc Python.
---

# JMAP Email Utilities

## Infrastructure

- JMAP proxy runs on the remote host; accessed locally via **reverse SSH tunnel on port 8895**
- Base URL: `http://127.0.0.1:8895`
- Account ID: set `JMAP_ACCOUNT_ID` in the environment or pass `--account`; the script has no default

Verify the tunnel is up before any JMAP operation:
```bash
xh GET http://127.0.0.1:8895/.well-known/jmap
```
If that fails with "Connection refused", ask the user to bring up the tunnel from the remote host.

## Email Sync Script

**Always run the pre-made script** — never write ad-hoc Python for email sync:

```bash
python3 ./.claude/skills/jmap/sync_emails.py \
  --from-filter <domain-or-address-fragment> \
  --output-dir  <absolute-path-to-email-folder>
```

Optional flags:
| Flag | Default | Purpose |
|------|---------|---------|
| `--account` | `$JMAP_ACCOUNT_ID` | JMAP account ID; required when the variable is unset |
| `--jmap-url` | `http://127.0.0.1:8895` | JMAP base URL |
| `--limit` | `500` | Max emails per run |
| `--earliest-date-filter` | Latest date already fetched | Earliest received date to fetch, in `YYYY-MM-DD` format |
| `--earliest-date-filter none` | Off | Disable the date filter and fetch all matching messages |

### Examples

```bash
# All mail from one sender domain
python3 ./.claude/skills/jmap/sync_emails.py \
  --from-filter example.com \
  --output-dir ~/documents/archive/example-com/emails

# A second sender, archived separately
python3 ./.claude/skills/jmap/sync_emails.py \
  --from-filter example.org \
  --output-dir ~/documents/archive/example-org/emails
```

The script is idempotent: existing `email.md` files and attachments are skipped. By default it fetches messages from the latest date already represented in the output directory onward. Use `--earliest-date-filter YYYY-MM-DD` to override that date, or `--earliest-date-filter none` to disable the date filter entirely.

## Output Layout

```
<output-dir>/YYYY-MM-DD <Subject>/
  email.md        # headers + plain-text body
  <attachment>    # original filename, downloaded once
```

Characters illegal in filenames (`< > : " / \ | ? *`) are replaced with `_`.

## JMAP Quick Reference

| Operation | Filter field | Example value |
|-----------|-------------|---------------|
| By sender domain | `"from"` | `"example.com"` |
| By mailbox | `"inMailbox"` | `"INBOX"` |
| Full-text search | `"text"` | `"capital call"` |
| Date range | `"after"` / `"before"` | `"2026-01-01T00:00:00Z"` |

Sort options: `"receivedAt"`, `"subject"`, `"size"` — add `"isAscending": false` for newest-first.

Download URL pattern:
```
http://127.0.0.1:8895/jmap/download/{accountId}/{blobId}/{filename}
```
Both `blobId` and `filename` must be URL-encoded.

## Verified proxy behavior (2026-11-17)

- Prefer sender and subject filters for a known invitation. A combined `from` / `subject` query succeeded; a broad `text` query exceeded its 30-second client timeout. This does not establish that all full-text queries fail.
- A subject filter containing non-ASCII characters returned `serverFail` with an ASCII encoding error. The same sender/date query with an ASCII-only subject fragment succeeded. Use a distinguishing ASCII fragment or omit the subject filter, then check the returned subject locally; do not treat this server error as an empty search result.
- Request `fetchTextBodyValues: true` and `fetchHTMLBodyValues: true` with `bodyValues` in `Email/get.properties`. The deployed proxy returned empty body values with `fetchAllBodyValues: true` alone. The sync helper now uses the explicit text and HTML flags; check that newly saved bodies contain text before treating them as complete.
- Different attachment blob IDs can share a filename. In one verified message, four inline attachments were all named `image.png`; the helper downloaded the first and skipped the others because the destination existed. A completed sync does not prove that colliding attachments were all saved. Check the returned attachment list before relying on the archive for source documents.
- An inline `text/calendar` MIME part can be missing from `attachments` even when the original email contains the calendar event. The deployed proxy did not return `bodyStructure`; its download endpoint accepted attachment IDs shaped `FOLDER:UID:INDEX`, but rejected the whole-message `blobId`. Do not infer that an invitation has no calendar data from an empty attachment list.
- A matching message in an existing Thunderbird inbox cache supplied the missing calendar part. Match its full Message-ID, read the cached mbox without changing it, and preserve the original message plus the decoded `text/calendar` part. Read `DTSTART`, `DTEND` and the included `VTIMEZONE` rules before converting times. No raw-message download through this proxy was verified.

## Sender-filter scope verified 2026-11-18

A sender-fragment query returned a message whose display name contained the
requested organization, although its email address belonged to a different
domain. Treat the filter as candidate discovery, not proof that the sender's
email address belongs to the requested domain. Check the returned `from[].email`
before selecting company documents or opening links. For a known correspondent,
use the actual address returned by a verified message.

## Mailbox and result order checks (2026-11-22)

- For the configured Gmail account, `Mailbox/get` failed on the non-selectable
  `[Gmail]` folder, while `Email/query` and `Email/get` worked for `INBOX`.
  This observation does not establish access to the other Gmail folders.
- For the configured `kaihola` and `ambitone_antti` accounts, `Mailbox/get`
  exceeded a 15-second client timeout, while an `Email/query` against `INBOX`
  returned results. A timeout does not mean that a mailbox is empty.
- `Email/get` returned a page of messages in a different order from the
  newest-first query. Match messages by ID and use each `receivedAt`, rather
  than inferring chronology from the order of the returned message objects.
- When the proxy could not open one account because of a TLS handshake error,
  its configured Thunderbird offline INBOX supplied older cached messages.
  The file's modification time was 21.11.2026, but the newest message in it
  was dated 27.10.2026. Check message dates and treat the cache as incomplete;
  its modification time does not establish that the mailbox is current.

## Archive checks verified 2026-11-22

- The sync helper logged an attachment's HTTP 500 error but exited successfully after printing `Done.`. Verify that each required attachment exists and parses; a zero helper exit status alone does not establish a complete archive.
- Generated source-email Markdown preserved trailing spaces from the message. `git diff --check` then exited 2. Apply editorial whitespace checks to generated analysis documents, not unchanged source-email content; preserve the source instead of trimming it to satisfy the check.
- A folded subject retained CR/LF characters in its archive directory name. Percent-encode these characters in file links. Do not rename existing source directories automatically.
