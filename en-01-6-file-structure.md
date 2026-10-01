# File structure

## User data

- **OAuth credentials** (desktop client downloaded from Google Cloud): `~/.config/bloguero/client_secret.json`.
- **Refresh token**: libsecret (Secret Service), via `keyring` — never stored in plaintext on disk.
- **Preferences** (language and theme): `~/.config/bloguero/settings.json`.
- **Cache**: `~/.cache/bloguero/bloguero.db` (SQLite; blogs, entries, `dirty` state).

## Source code (repository)

```
src/bloguero/
├── __init__.py        # __version__
├── app.py              # GTK application (Gtk.Application), entry point
├── auth.py              # Desktop OAuth (loopback) + libsecret
├── api.py                # BloggerClient: Blogger API v3 client
├── models.py              # Blog, Post
├── store.py                # SQLite cache (blogs, posts, dirty, mark_dirty)
├── convert.py               # HTML -> Markdown (only for the readable diff in the conflict dialog)
├── settings.py               # Reads/writes ~/.config/bloguero/settings.json (language, theme)
├── theme.py                   # Derives the light/dark GTK theme name, preserving the accent
├── assets/
│   └── bloguero.svg          # App icon, also used as the empty-body placeholder
├── i18n/
│   └── __init__.py            # install() + _() (gettext, "bloguero" domain)
└── ui/
    ├── window.py               # MainWindow: login/loading/main view, save/conflict logic
    ├── login.py                 # Login screen
    ├── post_list.py              # Blog selector, status filters, entry list
    ├── editor.py                  # Title, labels, scheduling, action buttons
    ├── rich_text.py                # RichTextEditor: WYSIWYG editor (TextTag <-> HTML)
    ├── preferences.py               # Preferences window: language and theme, applied by restarting
    └── markdown_toolbar.py          # Markdown formatting toolbar (unused by the app; reference module
                                      # reusable in other projects, only depends on Gtk.TextView)
```

## Packaging

```
build-deb.sh          # builds the .deb (checks version consistency, compiles i18n)
debian/                # control, rules, changelog, postinst, .desktop, launcher
i18n-extract.sh        # regenerates po/bloguero.pot and updates po/*.po
i18n-compile.sh        # compiles po/*.po to src/bloguero/i18n/<language>/LC_MESSAGES/*.mo
po/                     # po/bloguero.pot, po/en.po, po/README.md
```

See also: [Technical Specifications](en-01-3-technical-specifications).
