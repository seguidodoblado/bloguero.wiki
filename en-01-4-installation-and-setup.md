# Installation & setup

## 1. Google Cloud project (required)

Blogger doesn't offer a public app: **every person needs their own Google Cloud project and their own desktop
OAuth client**. Bloguero doesn't ship any, so the credentials file (`client_secret.json`) is always required.
Steps 1 to 4 are done once; step 5 is optional but recommended.

1. Create a project in [Google Cloud Console](https://console.cloud.google.com/projectcreate) and enable
   the **Blogger API** (API library).
2. Set up the OAuth consent screen (Google Auth Platform): **External** type (a regular personal account can't
   use "Internal", which requires Google Workspace), with your e-mail as contact and as a test user, and add the
   `https://www.googleapis.com/auth/blogger` scope (the manage-Blogger one, not `.readonly`).
3. Create an OAuth client of type **Desktop app** and click **Download JSON**. The client secret is only
   shown when it is created, so download the file then.
4. Save it with exactly that name and protect it:

   ```bash
   mkdir -p ~/.config/bloguero
   mv ~/Downloads/client_secret_*.json ~/.config/bloguero/client_secret.json
   chmod 600 ~/.config/bloguero/client_secret.json
   ```

   If it is missing, Bloguero says so when you try to connect; see
   [Troubleshooting](en-01-7-troubleshooting).
5. **Publish the app (optional, recommended).** Publishing is a separate step and **does not replace the JSON
   file**: it only stops the token from expiring. While consent is in *Testing* mode (the default), the token
   expires after 7 days and you must sign in again. For stable use, in Google Auth Platform → "Audience"
   click **Publish app**. After publishing, the test user is no longer needed. The app stays in production
   **unverified**: when signing in you will see "Google hasn't verified this app", accepted with **Advanced** →
   **Go to Bloguero (unsafe)**. There is no need to submit it for verification: it is a personal-use app with
   your own client.

If you were already signed in when you published, the previous token still expires after 7 days: sign out (or
delete the token from the keyring) and connect again to get a new one.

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

A plain `pytest` never opens windows on your desktop or touches your data: the interface tests (`tests/gui/`)
are launched by `tests/test_gui.py` in an isolated process, with no network and a temporary X server, D-Bus bus and
`HOME`. They also need `xvfb`, `xauth`, `dbus-daemon` and unprivileged namespaces; if something is missing they are
skipped (with `BLOGUERO_REQUIRE_GUI=1`, as in CI, that is a failure).

GitHub CI runs those same checks (tests under `xvfb-run`, since some create GTK widgets, and the interface tests
in their own job) and builds the `.deb`.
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
