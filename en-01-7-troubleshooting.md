# Troubleshooting

## "Desktop OAuth client missing at ~/.config/bloguero/client_secret.json"

You haven't created (or placed) the desktop OAuth client. Follow the steps in
[Installation & Setup](en-01-4-installation-and-setup) to create it in Google Cloud Console and save it
at that exact path.

## "The saved token is no longer valid, sign in again"

The refresh token stopped working. The most common causes:

- The Google Cloud project is in *Testing* mode and more than 7 days have passed since the last sign-in
  (a Google limitation, not Bloguero's). Publish the app in Production mode to avoid this (see
  [Installation & Setup](en-01-4-installation-and-setup)).
- You manually revoked access from your Google account.

Either way, Bloguero deletes the invalid token on its own and returns to the login screen: click
**Connect with Google** again.

## "Google hasn't verified this app" warning

This is the normal warning for an unverified personal-use app, in both *Testing* and *In production* mode.
Click **Advanced** → **Go to Bloguero (unsafe)** to continue. Full Google verification isn't required for
personal use.

## "Offline, and no local data saved"

Shows up if you've never signed in successfully on this machine (nothing in the cache yet) and there's
also no network right now. Connect to the Internet and click **Connect with Google**.

## The icon doesn't show up after upgrading a previous install

Reinstall the package to force a refresh of the icon cache:

```bash
sudo apt install --reinstall ./bloguero_<version>_all.deb
```

## "GTK 4/PyGObject is not installed" (when running from source)

```bash
sudo apt install python3-gi gir1.2-gtk-4.0
```

## The view doesn't reflect a recent change on Blogger

The list refreshes in the background when switching blogs or filters, and after any save action. If you
edited the same entry from somewhere else, trying to save here will show the conflict dialog (see
[Usage Guide](en-01-5-usage-guide)) instead of silently overwriting it.

## Accents stay floating in text fields

With IBus 1.5.29 and GTK4 the dead key was not committed and the accent stayed loose. From the next
version, if the session uses `GTK_IM_MODULE=ibus`, Bloguero uses GTK's built-in input method, which
composes dead keys correctly. Trade-off: inside Bloguero, IBus engines that compose characters
(Japanese, Chinese, Korean…) do not work.

## Image upload fails

The insert-image button shows the exact reason: an unsupported format (only JPG, JPEG, PNG or GIF), a
file over 200 MB, a failure reading the local file, or a connection/response failure from
[Catbox](https://catbox.moe/) (an external service outside Bloguero's control). Either way, the entry is
left unchanged: you can retry.

## Other known limitations

- There's no comment or static-page management for Blogger.
- The rich editor's link action asks for the URL in a separate box; there's no autocomplete or
  validation that the URL actually exists.

See also: [Technical Specifications](en-01-3-technical-specifications), [Glossary](en-01-8-glossary).
