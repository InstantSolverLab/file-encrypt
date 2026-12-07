# File Lock

**Encrypt and decrypt files and messages with a password, right in your browser. AES-256. Works offline. Nothing is uploaded.**

👉 **Use it now:** https://instantsolverlab.github.io/file-encrypt/

No install, no account, no sign-up. Open the link and lock a file in under a minute. Everything happens on your own computer: your files and your password are never sent anywhere.

---

## Features

- **Lock any file**, of any type, with a password (AES-256-GCM)
- **Lock several files at once**, or pack them all into **one locked file**
- **Unlock** files with the same page. Drop a locked file in and it switches to Unlock mode automatically
- **Lock short messages** into text you can paste into an email or chat, and unlock them again
- **Detects tampering.** A wrong password or a changed file gives you an error and nothing else, never a damaged copy
- **Hides the file name and type.** They are encrypted inside the locked file
- **Strong password generator** and a password strength meter
- **OpenSSL-compatible option** (`.enc`), so someone can open the file with the standard `openssl` command instead of this page
- **Works offline.** Once the page has loaded you can turn off your internet and it keeps working
- **One single HTML file**, with no server, tracking or outside requests

## How to use

### Lock a file
1. Open https://instantsolverlab.github.io/file-encrypt/
2. On the **Files** tab, make sure **Lock** is selected.
3. Drag your files onto the box, or click **Choose files**.
4. Type a password and type it again, or click **Make a strong password for me**.
5. Choose a format (Standard `.lock` is recommended).
6. Optional: with more than one file, tick **Put all files in one locked file** and give it a name.
7. Click **Lock**. A single locked file downloads automatically. With several, download them one by one or click **Download all** to get a zip.

### Unlock a file
1. Drop the `.lock` (or `.enc`) file onto the same box. The page switches to **Unlock** mode by itself.
2. Type the password and click **Unlock**.
3. The original file comes back with its real name and type.

### Lock or unlock a message
1. Open the **Messages** tab.
2. Type your message, add a password and click **Lock message**.
3. Copy the locked text, or save it as a `.txt` file, and send it anywhere.
4. To read it, paste the whole block (including the `BEGIN` and `END` lines) into the same box, type the password and click **Unlock message**.

> **Tip:** Send the password a different way from the file. For example, email the locked file and send the password by text message.

## Use it fully offline

You can keep your own copy and never depend on a website:

- **Save the page:** open the link and press `Ctrl + S` (`⌘ + S` on Mac), or
- **Download** `index.html` from this repository.

Then open the saved file in any modern browser (Chrome, Edge, Firefox, Safari), with or without an internet connection.

## File formats

### Standard `.lock` (recommended)
- The key comes from your password via **PBKDF2-SHA256, 600,000 rounds**, with a random 16-byte salt, so every file gets a different key even with the same password.
- The file is encrypted with **AES-256-GCM in 1 MB chunks**. Every chunk is authenticated, so any change to the file, a truncated file or a wrong password is detected.
- The original file name, type and size are stored in an **encrypted** metadata block.

<details>
<summary>Layout (version 1, integers big-endian)</summary>

| Offset | Size | Field |
|---|---|---|
| 0 | 6 | Magic `OFLENC` |
| 6 | 1 | Version = 1 |
| 7 | 1 | Flags = 0 |
| 8 | 1 | KDF id (1 = PBKDF2-SHA256) |
| 9 | 4 | Iterations |
| 13 | 16 | Salt |
| 29 | 4 | Chunk size |
| 33 | 8 | Nonce prefix |
| 41 | 4 | Metadata length |
| 45 | n | Metadata: AES-GCM(JSON), nonce = prefix ‖ `FFFFFFFF`, AAD = bytes 0–44 |
| 45+n | … | Chunks: AES-GCM(data), nonce = prefix ‖ u32 index, AAD = bytes 0–44 ‖ (1 if last chunk, else 0) |

</details>

### OpenSSL-compatible `.enc`
Uses **AES-256-CBC** with the key from **PBKDF2-SHA256, 600,000 rounds**. Open it without this app:

```sh
openssl enc -d -aes-256-cbc -pbkdf2 -iter 600000 -md sha256 -in file.enc -out file
```

Files made with `openssl enc -aes-256-cbc -pbkdf2 -md sha256` (10,000 or 600,000 rounds) also open in File Lock.

This format **can't detect** whether a file was changed, and works on files up to 1.5 GB in the browser. Use the standard format when you can.

## Good to know

- **There is no way to recover a forgotten password.** Nobody, including the people who made this, can unlock a file without it. Keep it somewhere safe.
- **Locking makes a new copy.** Your original file is not changed or deleted; delete it yourself if you only want the locked version.
- **Large files are processed in your browser's memory.** Files of a few GB work on most computers.
- **Browser requirement:** a modern browser with the Web Crypto API. The page works over `https://` or opened directly from your computer (`file://`).

## Privacy and security

- All encryption uses your browser's built-in **Web Crypto API**.
- The page has a strict Content Security Policy (`default-src 'none'`), so it **cannot make network requests**. Nothing is uploaded, logged or stored.
- No cookies, analytics or third-party scripts.
- The code is all in one file, so you can read it yourself.

## Credits

- Zip bundling uses [fflate](https://github.com/101arrowz/fflate) by Arjun Barrett (MIT), which is included inline.

## License

[MIT](LICENSE) © 2026 Instant Solver Lab
