# 🏡 My Cozy Vault

A cute, colourful, password-locked personal space. It feels like a little home where you keep your documents, photos, diary and notes.

> ⚠️ This app runs as a **Claude artifact**. It stores data with Claude's artifact storage (`claude.use("db")` and `claude.use("assets")`), so it only works when opened inside Claude. Opened from GitHub Pages or as a plain file, it shows "Can't reach your home".
> This repository has **only the code**. It holds no personal data, photos, files or passwords.

## ✨ Features

- **🔐 Password lock:** the whole vault opens only with your password. It auto-locks after a few minutes of no use.
- **🚪 Room locks:** every room (Cupboard, Photo Wall, Diary, Trash) asks for the password again.
- **🗂️ My Cupboard:** colourful folders with emoji icons. Upload, open, rename, move, favourite and delete files. Supports sorting, grid or list view, and multi-select.
- **🔑 Separate passwords:** every folder and album can have its own password.
- **📸 Photo Wall:** albums for each friend, trip or memory, shown as small polaroid thumbnails. You can select many photos at once to move or delete them.
- **📕 Built-in viewer:** PDFs (via pdf.js), images, videos and text files open right on the page, with zoom and next/previous.
- **📔 Dear Diary:**
  - Emoji picker.
  - Coloured text and highlights.
  - Paper colours, stickers, moods and a handwriting font.
  - Every page is **encrypted** (AES-GCM).
- **📝 Sticky Notes:** colourful notes with headings and clickable link chips. Also encrypted.
- **🧺 Trash:** restore anything, or empty the trash for good.
- **👭 Share with friends:** share one album or folder with its own friend password. The shared list is encrypted.
- **🌈 7 animated worlds:** Candy, Sunset, Ocean, Garden, Night, Sakura and Galaxy.

## 🔒 How security works

- Your password is never stored. The vault keeps only a random salt and an encrypted check value.
- A key is derived with **PBKDF2-SHA256 (210,000 rounds)**. Diary pages and sticky notes are encrypted with **AES-GCM-256** before they are saved.
- Database rules let only the artifact owner read or write the data.
- Folder and album passwords lock the door in the app. Uploaded files themselves are not encrypted.
- If you forget your main password, the diary and notes cannot be recovered.

## 🛠️ Built with

Plain HTML, CSS and JavaScript in a single `index.html` file. It also uses:

- Web Crypto API
- [pdf.js](https://mozilla.github.io/pdf.js/)
- [DOMPurify](https://github.com/cure53/DOMPurify)
- Google Fonts: Fredoka, Nunito and Caveat
