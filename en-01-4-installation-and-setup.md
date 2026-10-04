# Installation & setup

## 1. Google Cloud project (required)

Blogger doesn't offer a public app: every person needs their own desktop OAuth client.

1. Create a project in [Google Cloud Console](https://console.cloud.google.com/projectcreate) and enable
   the **Blogger API** (API library).
2. Set up the OAuth consent screen: **External** type (a regular personal account can't use "Internal",
   which requires Google Workspace), with your own account as a test user, and add the
   `https://www.googleapis.com/auth/blogger` scope.
3. Create an OAuth client of type **Desktop app** and download the credentials JSON.
4. Save it as `~/.config/bloguero/client_secret.json`.

While consent is in *Testing* mode (the default), the token expires after 7 days; for stable use,
publish the app from "Audience" → "Publish app" in Google Auth Platform (manually accepting the
"unverified app" warning, since full Google verification isn't required for personal use).

## 2. DEB package (recommended)

```bash
git clone https://github.com/seguidodoblado/bloguero.git
cd bloguero
./build-deb.sh
sudo apt install ./bloguero_<version>_all.deb
```

`apt` resolves runtime dependencies automatically: GTK 4/PyGObject, the Google clients
(`python3-googleapi`, `python3-google-auth`, `python3-google-auth-oauthlib`), `python3-keyring`,
`python3-markdown` and `python3-html2text`. No `pip` or virtual environment is needed to use the
installed app. The package installs the code in `/usr/share/bloguero` (up to 0.1.7, in `/opt/bloguero`),
with its `copyright`, the `changelog` and manual pages in English and Spanish (`man bloguero`).

## 3. Development environment

PyGObject doesn't install well with `pip` in an isolated virtual environment; it needs to inherit the
system packages:

```bash
sudo apt install python3-gi gir1.2-gtk-4.0 gettext
python3 -m venv --system-site-packages .venv
source .venv/bin/activate
pip install -e ".[dev]"
```

Run from source:

```bash
python -m bloguero.app
```

## 4. Checks (for contributing)

```bash
pytest
ruff check .
./build-deb.sh && lintian --fail-on error ../bloguero_<version>_all.deb
```

GitHub CI runs those same checks (tests under `xvfb-run`, since some create GTK widgets) and builds the `.deb`.
When a `vX.Y.Z` tag is pushed, the CD workflow runs CI on that commit and, only if it passes, checks that the tag
matches `debian/changelog` and leaves the release as a draft with that same `.deb` (it doesn't build it again), the
notes and its SHA-256, for you to review and publish from GitHub.

## 5. Translations

```bash
./i18n-extract.sh   # regenerates po/bloguero.pot and updates po/*.po with new strings
# translate new or "fuzzy"-marked strings by hand in po/<language>.po
./i18n-compile.sh   # compiles to .mo
LANGUAGE=en python -m bloguero.app   # try it out
```

`build-deb.sh` already calls `i18n-compile.sh` automatically before packaging; there's no need to compile
by hand before generating the `.deb`. More detail in
[`po/README.md`](https://github.com/seguidodoblado/bloguero/blob/main/po/README.md) in the repository.

See also: [Usage Guide](en-01-5-usage-guide), [File Structure](en-01-6-file-structure),
[Troubleshooting](en-01-7-troubleshooting).
