# Product description

## What is it?

Bloguero is a Linux desktop app (GTK 4 + PyGObject) that manages a Blogger blog without going through the
browser: sign in, list entries, create/edit/publish/delete, schedule publication and work offline, all
from a single window. It's built for personal use: there's no server of its own, each user creates their
own OAuth client in Google Cloud, and credentials are stored on the local machine (libsecret), never on a
third-party server.

## Target audience

People with a Blogger blog who'd rather use a native desktop editor — with a local cache, offline work
and a visual (WYSIWYG) editor — than write directly on blogger.com.

## Problem it solves

Blogger's web editor needs a permanent connection, saves nothing locally, and won't warn you if an entry
changed somewhere else while you were editing it. Bloguero:

- Loads the entry list instantly from a local SQLite cache, and refreshes it in the background.
- Keeps unsaved changes even if you close the app or lose connection.
- Warns you if the entry changed on Blogger from somewhere else before letting you overwrite it.
- Lets you schedule publication by date and time, instead of having to be present to publish.
- Offers a native GTK rich editor (bold, italic, lists, links, text color, images uploaded to
  Catbox…) with no need to write HTML by hand.

## What it does NOT do

- It doesn't manage comments or Blogger's static pages.
- It doesn't host images itself or automatically download external images when opening entries: to
  upload an image it uses the external service [Catbox](https://catbox.moe/), since the Blogger API
  offers no endpoint for uploading them.
- It has no server of its own and doesn't share credentials between users: each person needs their own
  Google Cloud project and OAuth client (see
  [Installation & Setup](en-01-4-installation-and-setup)).
- It doesn't translate entry content: the interface is available in Spanish and English, but whatever you
  write in the body gets published as-is.

See also: [Technical Specifications](en-01-3-technical-specifications), [Glossary](en-01-8-glossary).
