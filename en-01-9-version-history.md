# Version history

This is a summary of the main milestones. Full detail lives in
[`CHANGELOG.md`](https://github.com/seguidodoblado/bloguero/blob/main/CHANGELOG.md) in the repository.

## Current version: 0.1.0 (not released yet)

First working version, with all six milestones of the original blueprint completed:

- **Login and data**: desktop OAuth authentication with libsecret, blog selector, entry listing with
  status filters (published/drafts/scheduled).
- **Editing**: create, edit, publish, revert to draft and delete (with confirmation) entries; labels and
  scheduled publication with date and time.
- **Rich editor (WYSIWYG)** native in GTK (bold, italic, underline, strikethrough, headings, lists,
  quote, code, links, text color), serializing directly to/from the HTML the Blogger API expects — no
  Markdown or WebKit involved.
- **Local cache and offline work**: instant load from SQLite, unsaved changes persisted right away
  (`dirty`), conflict detection if the entry changed on Blogger elsewhere, and graceful handling of
  network errors without crashing.
- **Internationalization**: full interface in Spanish and English via `gettext`, with a documented
  translation extraction/compilation workflow reusable in other projects.
- **Packaging**: a `.deb` with dependencies resolved via `apt` (no `pip` or virtual environment at
  runtime).

See also: [Troubleshooting](en-01-7-troubleshooting).
