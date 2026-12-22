# Bloguero

Desktop application (GTK 4 + PyGObject, interface in Spanish and English) to manage a Blogger blog:
entries, drafts, scheduling and a rich visual editor, all without going through the browser.

---

## 🚀 Overview

Bloguero signs in with your Google account (your own OAuth client, created by you in Google Cloud) and
lets you list, create, edit, publish and delete entries from any of your blogs. It keeps a local SQLite
cache for instant loading and continued offline work, and warns if an entry changed on Blogger elsewhere
before letting you overwrite it. It's a personal tool: no server, no shared account, everything happens
on your machine with your own credentials.

---

## 🌟 Key features

- **Rich editor (WYSIWYG)** native in GTK: bold, italic, underline, strikethrough, headings, lists
  (bulleted, numbered and task lists), quote, code, links, text color and **images** (uploaded to Catbox,
  with adjustable size, alignment and caption) — no WebKit or Markdown involved.
- **Scheduled publication**: pick a date and time; Blogger publishes the entry itself once it arrives.
- **Local cache and offline work**, with conflict detection if the entry changed elsewhere.
- **Status filters** (published / drafts / scheduled) and a blog selector if you have more than one.
- **Interface in Spanish and English**, with the translation workflow documented to add more languages,
  and **configurable language and theme (light/dark)** from Preferences.

---

## 📘 Documentation

1. [Product Description](en-01-1-product-description)
2. [User Interface](en-01-2-user-interface)
3. [Technical Specifications](en-01-3-technical-specifications)
4. [Installation & Setup](en-01-4-installation-and-setup)
5. [Usage Guide](en-01-5-usage-guide)
6. [File Structure](en-01-6-file-structure)
7. [Troubleshooting](en-01-7-troubleshooting)
8. [Glossary](en-01-8-glossary)
9. [Version History](en-01-9-version-history)

---

## 🛠️ Getting started

1. **Google Cloud**: create your OAuth client first, it's required — see
   [Installation & Setup](en-01-4-installation-and-setup).
2. **Installation**: the rest of the setup, on the same page.
3. **Basic usage**: see the [Usage Guide](en-01-5-usage-guide).

---

## 🤝 Contributing

The project is personal, but the code is public. Bug reports and proposals can be opened as
[issues on GitHub](https://github.com/seguidodoblado/bloguero/issues).

---

## 📄 License

This project is distributed under the GNU General Public License, version 3 or later (`COPYING` in the
repository).

---

## ❓ Need help?

1. Check [Troubleshooting](en-01-7-troubleshooting).
2. Review the [Glossary](en-01-8-glossary) for technical terms.
3. Open an issue in the repository if you can't find an answer.

---

## 📅 Version history

See [Version History](en-01-9-version-history) or the repository's full `CHANGELOG.md`.

---

**Last updated**: 2026-12-22
