# CRYPText
[![Deployed App](https://img.shields.io/badge/app-link-9d82c4.svg)](https://akhilsudh.github.io/CRYPText/) ![Platform](https://img.shields.io/badge/platform-web%20platform-orange.svg) [![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

CRYPText is a tool for writing notes and saving them as a single, self-sufficient, encrypted `.html` file. Open that file later, enter the password, edit the content and save it again as a new encrypted file, or start a fresh document. Everything runs locally in the browser; nothing is uploaded.

There are three versions in this repo:

| File | What it is |
|---|---|
| **`index.html`** | Current version (v3): an encrypted notebook with many notes, folders, tags and search. |
| `cryptext-v2.html` | Previous version (v2): a single encrypted rich-text document. Kept as a backup. |
| `cryptext-legacy.html` | Legacy (original) version: plain text/image, CryptoJS AES. Kept for reference. |

## CRYPText v3 (`index.html`)

### What's new
- **Many notes in one file**: the notebook grows as you add notes; everything (titles, content, folders, tags) is encrypted together as one unit.
- **Folders and tags**: each note lives in one folder and can have any number of tags. The sidebar lists both with counts; click one to see only its notes. Folders and tags can be renamed or deleted from the list header.
- **Search**: searches titles, content, folders and tags across all notes. Add `#tag` words to filter by tag (prefix match, e.g. `#fin`). Search runs in memory after unlocking; no index is stored in the file.
- **Save in place or as a new file**: *Save* (Ctrl/Cmd+S) asks for a password (new or the same) and re-encrypts everything. In Chrome / Edge you pick the file to overwrite (choose the one you opened); later saves in the same session overwrite it directly. Other browsers, or a failed overwrite, download a new file instead.
- **Import**: bring notes in from another CRYPText file, either a v3 notebook or a v2 single-document file (it becomes one note). Asks for that file's password.
- Same encryption, rich-text editor, tables, safe paste and themes as v2 (see below).

Files made by v2 open in the v2 app embedded in them, not in v3. Use *Import* in v3 to move their content over.

## CRYPText v2 (`cryptext-v2.html`)

### Features
- **Rich text editing**: headings, bold / italic / underline / strikethrough, bulleted and numbered lists (nestable), quotes, code blocks, links, horizontal rules, clear formatting, undo / redo.
- **Tables**: insert a table with a chosen size and optional header row. While the cursor is in a table, a tool bar lets you add or delete rows and columns, or delete the table. `Tab` / `Shift+Tab` move between cells, and `Tab` in the last cell adds a row.
- **Self-replicating file**: saving produces a new copy of the whole app with your content encrypted inside it. Share one file; the recipient only needs a browser and the password.
- **Save confirmation**: *Save changes* asks for confirmation first. The file you opened is never modified; a new file is downloaded.
- **Safe paste**: pasted content keeps its structure (lists, tables, bold) but scripts, images, styles and unsafe links are stripped.
- **Light / dark / auto theme**: button in the header; the choice is remembered in the browser. Not stored in the generated files.
- **Self-contained and offline**: one HTML file with no external dependencies. A Content-Security-Policy in the file blocks network access.
- **Password strength hint** when choosing a password (minimum 8 characters).

### How to use
**Create an encrypted file**
1. Open `cryptext-v2.html` in a browser. It opens straight into an empty editor.
2. Write your content using the tool bar.
3. Under *Save changes*, enter a password and confirm it, then click **Save changes** and confirm.
4. A new `cryptext-<timestamp>.html` file is downloaded.

**Open, edit and re-save**
1. Open the encrypted `.html` file. It asks for the password.
2. After unlocking, edit the content. The browser warns you if you try to close the tab with unsaved edits.
3. Enter a password (the same or a new one) and click **Save changes** to download an updated file.
4. Use **New document** (or *Start a new document instead* on the password screen) to start from scratch.

> There is no password recovery. If the password is lost, the content cannot be decrypted.

### Security design
- **Encryption**: AES-256-GCM (WebCrypto), authenticated, so a wrong password or a modified file is detected and reported as an error. A fresh random salt and IV are used on every save.
- **Key derivation**: scrypt (RFC 7914, ~128 MiB, memory-hard) built on WebCrypto PBKDF2-SHA256. The parameters are stored in the file and authenticated; values read from a file are bounds-checked before use.
- **Quantum resistance**: only symmetric cryptography is used, which Shor's algorithm doesn't break. Grover's algorithm leaves AES-256 with roughly 128-bit strength. No post-quantum key exchange (e.g. ML-KEM) is used, since it needs public keys and doesn't apply to password-only encryption.
- **Content handling**: all HTML passes through an allow-list sanitiser when pasted, loaded and saved.

**Limitations**
- Your password is the weakest link. Use a long passphrase; anyone with the file can guess passwords offline.
- Only the content is encrypted, not the app code around it. A tampered file could steal your password when you unlock it, so only open files from sources you trust.
- Not hidden: that the file is a CRYPText file, and roughly how large the content is.
- Table insertion and row / column edits are not part of the browser's undo history.
- Password and decrypted text stay in browser memory until the tab is closed.

### Requirements
A current browser with WebCrypto: Chrome, Edge, Firefox or Safari, on desktop or mobile. WebCrypto needs a secure context (`https://`, `localhost` or a local file); the app shows an error otherwise. The key derivation needs about 128 MiB of memory, which very low-end phones may not have. Opening local `.html` files can be awkward on phones: open the file from within the browser rather than a file previewer or in-app viewer.

---

## Legacy version (`cryptext-legacy.html`)
The first version supports plain text (and images) and uses <a href="https://en.wikipedia.org/wiki/Advanced_Encryption_Standard">AES</a> through <a href="https://code.google.com/archive/p/crypto-js/">CryptoJS</a> with a password. It has no integrity check, so a wrong password isn't always detected, and its key derivation is weak by modern standards. Use `index.html` (v3) for anything important.

Just clone this repo and open `cryptext-legacy.html`. Select the option to encrypt text or a picture:
![Options](Screenshots/Options.png)

- Enter the content in the edit box and specify the password to encrypt it. This generates another `.html` file that you can share. </br> ![EncryptText](Screenshots/EncryptText.png)

- This `.html` file prompts for a password </br> ![Intro_Screen](Screenshots/Intro.png)

- Upon entering it, the contents of the encrypted file come up like this:</br> ![DecryptText](Screenshots/DecryptText.png)

## License
MIT. See [LICENSE](LICENSE).
