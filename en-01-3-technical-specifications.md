# Technical specifications

## Authentication

Desktop OAuth 2.0 (loopback flow: Google opens the system browser and receives the code on
`http://localhost:<port>`), with the `https://www.googleapis.com/auth/blogger` scope. The refresh token
is stored in libsecret via `keyring`, never in a plaintext file. If the saved token stops being valid
(`invalid_grant`/`RefreshError`), it's deleted automatically and the app returns to the login screen.

While the OAuth consent screen is in *Testing* mode in Google Cloud, the refresh token expires after 7
days regardless of how the app is used — that's a Google limitation, not Bloguero's. Publishing the app (*In production*, unverified) removes it. What data
the application handles and where it stores it is in the [privacy policy](https://github.com/seguidodoblado/bloguero/blob/main/PRIVACY.md#-english).

## Blogger API (v3) client

`BloggerClient` (`api.py`) wraps `google-api-python-client`:

- `list_my_blogs()` — `blogs().listByUser(userId="self")`.
- `list_posts(blog_id, statuses)` — `posts().list()`, paginated, with `fetchBodies=True` to bring back
  each entry's full HTML in the listing.
- `get_post(blog_id, post_id)` — `posts().get(..., view="AUTHOR")`; `view=AUTHOR` is required to read
  drafts and scheduled entries by ID (without it, the API returns 404 for anything not published).
- `create_post` / `update_post` / `publish_post` (accepts `publish_date` to schedule) / `revert_post` /
  `delete_post`.
- Automatic retries with increasing backoff (up to 3 attempts) on 429 and 5xx errors.

## Rich text editor (WYSIWYG)

`RichTextEditor` (`ui/rich_text.py`) is a `Gtk.TextView` with formatting applied via `Gtk.TextTag` — no
external HTML engine or WebKit involved. It serializes both ways:

- **To HTML** (`buffer_to_html`): walks the buffer line by line (using `get_slice()` to preserve image
  anchors), detects block-level tags (heading, quote, list) and, within each line, the inline-tagged runs
  (bold, italic, underline, strikethrough, code, link, color) and images (`Gtk.TextChildAnchor` serialized
  to `<img src="...">`), emitting the corresponding nested HTML.
- **From HTML** (`html_to_buffer`): a standard-library `HTMLParser` walks the tags (`<strong>`, `<em>`,
  `<u>`, `<s>`, `<code>`, `<a href>`, `<span style="color:...">`, `<img>`, `<h1>`/`<h2>`, `<blockquote>`,
  `<ul>`/`<ol>`/`<li>`) and applies the matching `Gtk.TextTag`s (or creates `Gtk.TextChildAnchor`s for
  images) while inserting the text. Purely structural whitespace between tags (indentation from "pretty"
  HTML) is ignored so it doesn't insert spurious line breaks.

The HTML going in and out of this editor is exactly what the Blogger API expects and returns: there's no
Markdown anywhere in the save flow.

## Image uploads (Catbox)

`catbox.py` uploads images directly to `https://catbox.moe/user/api.php` using a `POST`
`multipart/form-data` request (`reqtype=fileupload`, `fileToUpload`, `User-Agent: Bloguero`), following the
same model as Telegraph Writer:

- Accepts only **JPG, JPEG, PNG and GIF**, up to **200 MB**.
- The upload runs in a background thread (`threading.Thread`) so the UI never freezes; while in progress,
  the insert-image button is disabled and "Uploading image…" is shown.
- On completion, `<img src="https://files.catbox.moe/...">` (without the local filename in `alt`) is
  inserted at the cursor, showing a thumbnail with `Gtk.Picture` loaded from the local file.
- Images already present in Blogger's HTML are shown as a compact placeholder (`Image: ...`) without
  automatically downloading them from external servers.
- `imagecache.py` saves a reduced copy (longest side 1024 px, PNG) of each uploaded image in
  `~/.cache/bloguero/images/<hash of the URL>.png`, indexed by the Catbox URL. When an entry is reopened,
  that copy is used as the thumbnail without touching the network; only images without a local copy (for
  example, ones already in the entry from Blogger) show the placeholder.
- Clicking an inserted image opens a popover (reused across images) to adjust its size (Small 320 px,
  Large 640 px — the default for a new image —, Extra large 1024 px, or Original, unresized), alignment
  (left/center/right, emitted as `float` in the output HTML so the text wraps around it on the blog, not
  in the editor) and a caption (serialized as the `tr-caption-container` table Blogger uses) and alt
  text. The popover is anchored to the `Gtk.TextView`, not the image, and the click position (not the
  whole `Gtk.TextChildAnchor` area) decides whether the image menu opens or the cursor is placed.

## Local cache and offline work

SQLite (`store.py`), `blogs` and `posts` tables (columns: `id`, `blog_id`, `title`, `labels`, `status`,
`html`, `updated`, `dirty`). Behavior:

- The list is painted instantly from the cache on startup, and refreshed in the background against the
  API.
- Every change in the editor (title, labels or body, including a formatting-only change) of an already-existing entry marks `dirty=1` and
  persists the content to the local cache right away, without waiting for a "Save" click.
- If the background refresh brings back a newer server version for an entry marked `dirty`, the local
  changes are kept instead of being overwritten.
- Before saving an existing entry, the `updated` timestamp you had when you opened it is compared against
  the current one on the server; if they differ, a dialog warns you and lets you choose which version to
  keep.

## Scheduled publication

There's no separate "schedule" endpoint: `posts().publish()` is called with the `publishDate` parameter
set in the future, and Blogger puts the entry in `SCHEDULED` status and publishes it itself once that
date arrives — it doesn't require Bloguero (or the computer) to be running at that moment.

## Internationalization (i18n)

`gettext`, domain `bloguero`. The source code uses Spanish as the source language (the `msgid`s
themselves are the Spanish text); a translation catalog (`po/en.po`) is only needed for other languages.
See [Installation & Setup](en-01-4-installation-and-setup) for how to compile it.

## Preferences (language and theme)

`settings.py` reads and writes `~/.config/bloguero/settings.json` (language and `dark_mode`, both `None`
by default = follow the system). On startup, `app.py` applies the saved language by setting the
`LANGUAGE` environment variable before `i18n.install()`, and the saved theme via `Gtk.Settings` before
building the window; `theme.py` derives the light/dark GTK theme name while preserving the user's accent
(e.g. `Mint-Y-Orange` ↔ `Mint-Y-Dark-Orange`). Since the whole interface uses symbolic icons, there's no
need to swap color icons for a dark-mode equivalent.

Both settings need the app restarted to fully apply. The "Apply and restart" button in
`ui/preferences.py` spawns a genuinely new process (from `/proc/self/exe`, not `sys.executable`: the
installed launcher does `exec -a bloguero python3 ...`, which renames `argv[0]` and would fool
`sys.executable`) and quits the current one with `Gtk.Application.quit()`, instead of an exec-in-place —
that avoids the relaunched process seeing itself as a secondary instance of the already-registered app.

## Header menu and About window

`ui/window.py` builds the header's menu button (`Gtk.MenuButton`, `open-menu-symbolic` icon) with a
two-entry `Gio.Menu` that triggers actions of the `win` group: `preferences` (opens `ui/preferences.py`)
and `about`. The `about` action presents a standard `Gtk.AboutDialog` with the name, the version
(`__version__`), the theme logo (`bloguero`), the description, the repository link, the authorship and the
copyright. The license uses the predefined type `Gtk.License.GPL_3_0` (GPL-3.0 or later, the same one
`pyproject.toml` declares), with no custom text: GTK shows its standard notice with a link to the full
text. The authorship is passed as `"Name <e-mail>"` and GTK turns the e-mail into a link. A "Third-party services"
credit section is also added with Blogger (Google) and Catbox (image hosting). The translator
credits use `translator_credits=_("translator-credits")`: it is one more catalog string, and each
`po/<language>.po` puts its translators in its `msgstr`, one per line (separated by `\n`) with an
optional `<e-mail>`. If a language does not translate it (Spanish, the source language, has no catalog),
GTK hides the section. The strings go through `_()` and are translated in `po/en.po`.

See also: [File Structure](en-01-6-file-structure), [Glossary](en-01-8-glossary).
