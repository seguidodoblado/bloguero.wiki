# Glossary

**Blogger API v3**
: Google's official REST API for managing Blogger blogs, posts, pages and comments. It's the only way
Bloguero talks to Blogger: no scraping, no unofficial access.

**Desktop OAuth client**
: Credential (`client_secret.json`) created in Google Cloud Console, specific to each user, that
identifies Bloguero to Google for the authentication flow. It's not shipped with the app: each person
creates their own.

**Loopback flow**
: OAuth authentication method for desktop apps: the system browser opens for consent and the
authorization code is received back on `http://localhost:<port>`. It replaced the old method of manually
copying and pasting the code (OOB), which Google has since retired.

**Refresh token**
: Long-lived credential that lets access be renewed without asking for login every time. Stored in
libsecret, never in a file.

**Testing mode (Google Auth Platform)**
: The default state of the OAuth consent screen in Google Cloud. The refresh token expires after 7 days
while the app is in this mode. Moving to "Production" (without full verification, fine for personal use)
removes that expiry.

**`dirty`**
: A flag in the local cache marking that an entry has unsaved changes relative to Blogger. While it's
set, a background refresh won't overwrite the local content with the server's.

**WYSIWYG**
: *What You See Is What You Get*: Bloguero's editor applies formatting visually as you type (bold shows
up bold, not as `**text**`), instead of using a markup syntax like Markdown.

**`Gtk.TextTag`**
: GTK's native mechanism for applying formatting (bold, color, size…) to runs of text inside a
`Gtk.TextBuffer`. Bloguero's rich editor builds the final HTML from these tags, without going through an
external HTML rendering engine.

**Scheduled entry**
: An entry with a future publication date (`publishDate`). Blogger publishes it automatically itself once
that date arrives; it doesn't require Bloguero to be open at that moment.

**Conflict**
: A situation where an entry's `updated` timestamp on the server doesn't match the one you had when you
opened it — a sign it changed somewhere else while you were editing. Bloguero warns before overwriting
instead of saving silently.

**Catbox**
: External file-hosting service (`catbox.moe`) used by Bloguero to upload images (JPG, JPEG, PNG and GIF,
up to 200 MB) and insert them by their public URL inside an `<img>` tag.

See also: [Technical Specifications](en-01-3-technical-specifications).
