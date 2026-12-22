# Usage guide

## First launch

1. Click **Connect with Google**.
2. Your browser opens for the OAuth consent. If the Google Cloud project is in *Testing* mode, you'll
   see a "Google hasn't verified this app" warning: click **Advanced** → **Go to Bloguero** to continue
   (that's normal and expected, see [Installation & Setup](en-01-4-installation-and-setup)).
3. Back in the app, the first blog in your account loads with its entries. On later launches, Bloguero
   connects on its own — no need to repeat this step.

## Choosing a blog and filtering

Use the dropdown at the top to switch blogs (if you have more than one). The three buttons below
(Published / Drafts / Scheduled) filter the list; turn any of them off to hide that status.

## Creating a new entry

1. Click **New entry** (clears the editor if another entry was open).
2. Type the title, labels (comma-separated) and body, using the formatting toolbar for bold, lists,
   links, **images**, etc.
3. **Save draft** saves it to Blogger as a draft (you can keep editing it later).
4. **Publish** publishes it right away. If you checked **Schedule publication** with a future date, the
   same button (now labeled **Schedule**) leaves it scheduled instead of publishing immediately.

## Inserting images

Click the **Insert image** button on the formatting toolbar and choose a JPG, JPEG, PNG or GIF file (up
to 200 MB). The image is uploaded to [Catbox](https://catbox.moe/) in the background and inserted at the
cursor as an `<img>` tag with an immediate local preview. Keep in mind that uploaded images are hosted on
an external service and subject to its terms of use; when opening an entry that already contains external
images, a compact placeholder is shown without downloading them automatically.

Click any already-inserted image to open its settings: size (Small, Large, Extra large or Original),
alignment (Left, Center or Right — the image gets text wrapped around it on the blog, though not in the
editor), caption and alt text. Each uploaded image's preview is saved in the local cache, so it still
shows when you reopen the entry offline.

## Editing an existing entry

Select it from the list: the editor fills in with its content. Changes are saved locally instantly as
you type (see [Technical Specifications](en-01-3-technical-specifications)), but aren't uploaded to
Blogger until you click **Save draft** or **Publish**.

## Reverting to draft

If an entry is published or scheduled, the "Publish" button is replaced with **Revert to draft**: it
unpublishes it and leaves it editable as a draft again.

## Deleting an entry

The **Delete** button always asks for confirmation before acting. Deletion is immediate and permanent on
Blogger: there's no trash can.

## If the entry changed on Blogger while you were editing

When saving, if someone (or you, from somewhere else) edited that same entry on Blogger after you opened
it here, a dialog appears with both versions summarized so you can choose: use Blogger's version
(discards your local changes) or keep yours (overwrites Blogger's).

## Offline work

Without a connection, the app still shows the list and content saved in the local cache, and any edits
are kept all the same. Saving to Blogger (draft, publish, delete...) requires a connection; if you try
without one, you're warned and the changes stay safe on your machine for when you're back online.

See also: [User Interface](en-01-2-user-interface), [Troubleshooting](en-01-7-troubleshooting).
