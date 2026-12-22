# File structure

## User data

- **OAuth credentials** (desktop client downloaded from Google Cloud): `~/.config/bloguero/client_secret.json`.
- **Refresh token**: libsecret (Secret Service), via `keyring` — never stored in plaintext on disk.
- **Preferences** (language and theme): `~/.config/bloguero/settings.json`.
- **Cache**: `~/.cache/bloguero/bloguero.db` (SQLite; blogs, entries, `dirty` state).
- **Image previews**: `~/.cache/bloguero/images/` (a reduced PNG copy of each image uploaded to Catbox, keyed by the hash of its URL).
- **Error log**: `~/.cache/bloguero/bloguero.log` (rotated, 200 KB; only the error type and its traceback, without the content of your posts or credentials).

## Source code (repository)

```
src/bloguero/
├── __init__.py        # __version__ and, if the session uses GTK_IM_MODULE=ibus, switches it to "simple" before GTK starts (floating accents)
├── app.py              # GTK application (Gtk.Application), entry point
├── auth.py              # Desktop OAuth (loopback) + libsecret
├── api.py                # BloggerClient: Blogger API v3 client
├── catbox.py             # Image uploads to Catbox (JPG, JPEG, PNG, GIF; up to 200 MB)
├── imagecache.py          # Local reduced-size preview of each uploaded image, keyed by its Catbox URL
├── models.py              # Blog, Post
├── store.py                # SQLite cache (blogs, posts, dirty, mark_dirty, prune_posts)
├── logsetup.py              # Error log in ~/.cache/bloguero/bloguero.log
├── convert.py               # HTML -> Markdown (only for the readable diff in the conflict dialog)
├── settings.py               # Reads/writes ~/.config/bloguero/settings.json (language, theme)
├── session.py                  # Which screen is shown at startup depending on a saved token and cached data
├── theme.py                   # Derives the light/dark GTK theme name, preserving the accent
├── assets/
│   └── bloguero.svg          # App icon, also used as the empty-body placeholder
├── i18n/
│   └── __init__.py            # install() + _() (gettext, "bloguero" domain)
└── ui/
    ├── __init__.py             # UI package
    ├── window.py               # MainWindow: login/loading/main view, header menu and About window, save/conflict logic
    ├── login.py                 # Login screen
    ├── post_list.py              # Blog selector, status filters, entry list
    ├── editor.py                  # Title, labels, scheduling, action buttons
    ├── rich_text.py                # RichTextEditor: WYSIWYG editor (TextTag <-> HTML)
    └── preferences.py               # Preferences window: language and theme, applied by restarting
```

## Tests and quality

```
tests/                 # pytest: API client, Catbox, image cache, conversion, i18n, input method, error log, rich text editor, settings, cache, theme and startup state
├── test_gui.py        # launches the interface tests in an isolated process
└── gui/               # conftest.py (scaffolding), fakes.py (fake Blogger and keyring) and test_flows.py
pyproject.toml         # dependencies, pytest (pythonpath=src) and ruff (line length 100, Python 3.11)
.github/workflows/
├── ci.yml             # ruff, pytest (under xvfb), interface tests and .deb + lintian; also reusable (workflow_call)
└── cd.yml             # when a vX.Y.Z tag is pushed: runs CI and, if it passes, publishes the CI's .deb as a draft
```

## Packaging

```
build-deb.sh          # builds the .deb (checks version consistency, compiles i18n)
debian/                # control, rules, changelog, copyright, postinst, .desktop, launcher and manual pages (bloguero.1, bloguero.es.1)
i18n-extract.sh        # regenerates po/bloguero.pot and updates po/*.po
i18n-compile.sh        # compiles po/*.po to src/bloguero/i18n/<language>/LC_MESSAGES/*.mo
po/                     # po/bloguero.pot, po/en.po, po/README.md
```

See also: [Technical Specifications](en-01-3-technical-specifications).
