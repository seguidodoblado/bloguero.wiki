# User interface

## Login screen

A single centered screen with the app name and a **Connect with Google** button. If there's already a
saved token from a previous session, Bloguero skips this screen and connects silently in the background
(with a brief loading screen in the meantime); if the token failed or there's none, it comes back here
with an error message.

## Main window

The header shows the app name and, on the right, a menu button ("Main menu", three-line icon) with two
entries:

- **Preferences**: a Language selector (System/Español/English) and a Theme selector
  (System/Light/Dark), which follow the system's by default. Changes are saved to
  `~/.config/bloguero/settings.json` and applied by restarting the app.
- **About Bloguero**: the standard GNOME About window. *About* shows the logo, the version, the
  description, the repository link and GTK's standard license notice (GPL-3.0 or later, with a link to the
  full text); *Credits* shows the authorship (with the e-mail as a link), third-party services
  (Blogger/Google and Catbox) and, with the interface in English, who translated it.

Below that, the window is split into two panes:

### Left pane

- **Blog selector**: a dropdown with every blog in your Google account.
- **Status filters**: three buttons (Published / Drafts / Scheduled), on by default, that filter the
  list without asking the server for anything new.
- **Entry list** for the selected blog and statuses.

### Right pane (editor)

- **Title** and **Labels** (comma-separated).
- **Schedule publication**: check box + date/time picker (popover calendar). When active, the "Publish"
  button is relabeled "Schedule".
- **Body**, with a rich-formatting toolbar right above the text area:

  | Button | Action |
  |---|---|
  | Bold / Italic / Underline / Strikethrough | Applies the format to the selected text |
  | H | Cycles the current line's heading between H1, H2 and normal text |
  | Bulleted list / Numbered list / Task list | Turns the selected lines into a list; in a task list each item has a check box (☐/☑) you tick with a click |
  | Quote | Applies quote indentation to the selected lines |
  | `<>` (terminal icon) | Marks the selected text as code |
  | Link | Opens a box for the URL and applies it to the selected text |
  | Text color | Opens the system's color picker |
  | Insert image | Uploads an image (JPG, JPEG, PNG or GIF, up to 200 MB) to Catbox and inserts `<img>` at the cursor with a local preview |

  While no entry is selected and no text has been typed, the body shows the app's icon centered, as an
  empty-state placeholder.

  Clicking an already-inserted image opens a popover with its size (Small, Large, Extra large or
  Original), its alignment (Left, Center or Right, as icon buttons), a caption field and an alt-text
  field; changes apply instantly. Each uploaded image's preview is kept in the local cache, so it still
  shows when you reopen the entry offline.

- **Action buttons**: *New entry*, *Save draft*, *Publish* (or *Schedule*, *Revert to draft* if the entry
  is already published or scheduled) and *Delete* (always asks for confirmation).

## Offline banner

If there's no network (or sign-in fails because of a connectivity issue), a banner appears above the list
warning that it's showing locally saved data. The app stays usable: you can keep viewing and editing
cached entries, although saving to Blogger requires a connection.

If what's missing is the session (there is no saved token, for example after deleting it) but there is cached
data, the banner says "You are not signed in" and has a **Connect with Google** button to sign in without leaving
the window (since 0.1.9). If the attempt fails for lack of network, the button stays there to retry.

See also: [Usage Guide](en-01-5-usage-guide).
