# Version history

This is a summary of the main milestones. Full detail lives in
[`CHANGELOG.md`](https://github.com/seguidodoblado/bloguero/blob/main/CHANGELOG.md) in the repository.

## Current version: 0.1.14 (2026-12-05)

A formatting-only change (bold, quote, link, color…) is now saved to the local cache: before, it was lost if you closed the app without typing anything. The repository adds automated interface tests, in their own CI job.

## 0.1.13 (2026-11-17)

Accents no longer stay floating in text fields with `GTK_IM_MODULE=ibus` (GTK's built-in input method is used, so IBus engines that compose characters don't work inside Bloguero). Repository documents become a single file in Spanish and English.

## 0.1.12 (2026-11-06)

Fixes synchronisation with more than 10 posts: the second page of results failed, the application stayed on "Offline" showing only the cache, and new drafts or changes made on the web did not appear. Drafts deleted on the web are now also removed from the local cache. Errors are logged to `~/.cache/bloguero/bloguero.log`.

## 0.1.11 (2026-10-05)

"Schedule publication" is a check box again instead of a switch.

## 0.1.10 (2026-10-05)

Real application ID (`io.github.seguidodoblado.Bloguero`, the form Flathub requires for GitHub-hosted projects,
instead of one that assumed an owned domain) and the English text of the code of conduct fixed. No saved data
changes.

## 0.1.9 (2026-10-05)

If there is no saved session but there is cached data, the "You are not signed in" banner has a **Connect with
Google** button; before, the app showed local data without offering a way to sign in. The privacy policy is added
(`PRIVACY.md`, in Spanish and English), linked from the READMEs.

## 0.1.8 (2026-10-04)

Debian-compliant packaging: the `.deb` installs in `/usr/share/bloguero` (it used to be `/opt/bloguero`), with
`copyright`, `changelog` and manual pages in English and Spanish, and passes lintian with no errors. The header
menu shows system icons. The repository gets continuous integration (ruff, pytest and lintian) and a deployment
that only leaves the release as a draft if CI passes.

## 0.1.7 (2026-10-04)

Tweaks the About window: it uses GTK's standard GPL-3.0-or-later license instead of a custom text, the
authorship includes the e-mail as a link and the project link shows the repository address. With the
interface in English, the translator credits are also shown.

## 0.1.6 (2026-10-04)

Adds the standard GNOME About window, with three views (About, Credits and License): version, authorship,
a link to the project and the GPL-3 license. It opens from a new header menu, which also groups
"Preferences" (formerly a gear button). The new strings are translated into English.

## 0.1.5 (2026-10-02)

Internal cleanup, nothing visible: `ui/markdown_toolbar.py`, a module the app did not use, is removed.

## 0.1.4 (2026-10-01)

"Save draft" no longer carries a style class that Mint-Y does not define: the button stays neutral,
"Publish"/"Schedule" keep the primary-action color and "Delete" stays red.

## 0.1.3 (2026-10-01)

The editor buttons are colored by weight: "Save draft" and "Publish"/"Schedule" stand out, "New entry" and
"Revert to draft" stay neutral, "Delete" is red.

## 0.1.2 (2026-10-01)

The left pane (entry list) no longer grows to half the window when maximized: all the extra space goes to
the editor.

## 0.1.1 (2026-10-01)

Fixes two issues found after publishing 0.1.0:

- The "Apply and restart" button in Preferences didn't restart the installed app (it closed and had to
  be reopened by hand); the chosen language and theme were still saved correctly.
- The "Schedule publication" switch was barely visible in dark theme (Mint-Y-Dark); it changes from a
  checkbox to a switch.

## 0.1.0 (2026-10-01)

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
- **Language and theme preferences**: System/Español/English and System/Light/Dark selectors, applied by
  restarting the app.
- **Packaging**: a `.deb` with dependencies resolved via `apt` (no `pip` or virtual environment at
  runtime).

See also: [Troubleshooting](en-01-7-troubleshooting).
