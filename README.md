# 🖼️ Sticker's Stash

Send animated and static stickers to WhatsApp Web directly from your browser — supports .webp, .gif, .png, .jpg, .zip, and .wastickers packs with folder batch uploads.

## ✨ Features

- **Animated Sticker Support:** Send animated .webp stickers with full animation preserved — the extension detects animated WebP (RIFF/VP8X/ANIM headers) and handles them natively.
- **GIF → Animated WebP Conversion:** Automatically converts .gif files to animated .webp format using an in-browser WASM encoder, so WhatsApp accepts them as animated stickers.
- **Batch Folder Uploads:** Select an entire folder of stickers and send them all in sequence with automatic conversion and ordering.
- **Pack Import:** Import .zip and .wastickers sticker packs with metadata (title, author) and automatic tray icon filtering.
- **Smart Format Detection:** Detects animated vs static WebP files, converts static images (jpg/png) to WebP via canvas, and preserves animation data throughout the pipeline.
- **Floating Panel:** Draggable panel that sits on top of WhatsApp Web with real-time progress logging.
- **Secure & Lightweight:** Runs entirely in-page via content scripts — no external servers, no data leaves your browser.

## 🌐 Supported Browsers

This extension is compatible with all Chromium-based browsers:

- Google Chrome
- Microsoft Edge
- Brave Browser
- Opera

> **Note:** WhatsApp Web itself must be open in the browser for the extension to function.

---

## ⚖️ License & Commercial Usage

This project is **dual-licensed**. By downloading, installing, or modifying this software, you agree to be bound by these terms:

### 1. Personal & Open-Source Use (GNU GPL v3)
For individuals, personal testing, and open-source developers, this project is licensed under the **GNU General Public License v3 (GPLv3)**.
- You may use and modify the code for free.
- **The Copyleft Requirement:** If you modify, fork, or bundle this code into another extension, software, or application, **you must open-source your entire project under the same GPL v3 license**. See the `LICENSE` file for the full legal text.

### 2. Commercial & Corporate Use (Proprietary License)
The GPL v3 license restricts closed-source corporate deployment. If your company, organization, or commercial entity wishes to:
- Deploy this extension across employee browsers
- Bundle this code into proprietary, closed-source commercial applications
- Use this extension for direct revenue-generating operations

You **cannot** use the GPL v3 version. You must purchase a separate **Commercial Proprietary License** to legally bypass the open-source requirements.

📩 **To purchase a commercial license or request enterprise deployment terms, please contact:** `itsahmedrzzaa@gmail.com`

---

## 🛠️ Installation & Local Development

### Prerequisites
- A Chromium-based browser (Chrome, Edge, Brave, or Opera)
- WhatsApp Web open at `web.whatsapp.com`

### Loading the Extension

#### For Chrome / Brave / Edge:
1. Open your browser and navigate to `chrome://extensions/`
2. Enable **Developer mode** using the toggle switch in the top right corner.
3. Click the **Load unpacked** button in the top left.
4. Select the root folder of this project.

#### For Firefox:
1. Open Firefox and navigate to `about:debugging#/runtime/this-firefox`.
2. Click **Load Temporary Add-on...**
3. Select the `manifest.json` file from this project folder.

### Using the Extension
1. Open WhatsApp Web in a tab.
2. Click the **Sticker's Stash** icon in your browser toolbar.
3. Click **📌 Open Panel in WhatsApp** in the popup.
4. A floating panel appears on the WhatsApp Web page.
5. Use **📁 Folder**, **🖼 Images**, or **📦 Pack** to load stickers.
6. Stickers are sent one by one with animated support preserved.

---

## 📁 Supported Formats

| Format | Input | Notes |
|--------|-------|-------|
| `.webp` | ✅ | Static and animated — animation detected via RIFF/VP8X/ANIM headers |
| `.gif` | ✅ | Converted to animated .webp via in-browser WASM encoder |
| `.jpg` / `.jpeg` | ✅ | Converted to static .webp via canvas |
| `.png` | ✅ | Converted to static .webp via canvas |
| `.zip` | ✅ | Sticker packs — extracts stickers, reads title.txt/author.txt |
| `.wastickers` | ✅ | WhatsApp sticker packs — same extraction as .zip |

---

## 🛡️ Security & Code Protection Note

To protect proprietary algorithms and prevent unauthorized duplication, production releases distributed on official web stores are heavily obfuscated and include environment integrity verification checks. Tampering with or reverse-engineering store builds will invalidate extension functionality.

---

## ✉️ Contact & Support

- **Bug Reports & Feature Requests:** Please open an issue on the GitHub Issues tab.
- **Commercial Licensing Inquiries:** Email `itsahmedrzzaa@gmail.com`
