# 🔐 Caesar Cipher — Version 4.0

A desktop encryption tool built with Python and tkinter, implementing the classic Caesar Cipher — extended beyond the standard alphabet to cover the full range of printable ASCII characters including symbols, digits, punctuation and spaces.

---

## Table of Contents

- [A Brief History](#a-brief-history)
- [Features](#features)
- [Requirements](#requirements)
- [How to Run](#how-to-run)
- [How the Cipher Works](#how-the-cipher-works)
- [Importing & Exporting](#importing--exporting)
- [Project Structure](#project-structure)
- [Editing the Help Content](#editing-the-help-content)
- [Caesar Shift Guidelines](#caesar-shift-guidelines)
- [Limitations](#limitations)
- [Changelog](#changelog)
- [License](#license)

---

## A Brief History

The Caesar Cipher is one of the oldest and simplest encryption techniques known to exist. It takes its name from Julius Caesar, who used it in his private correspondence around 58 BC to protect military communications from enemies who might intercept his messages. The Roman historian Suetonius documented its use, noting that Caesar would shift each letter of the alphabet by three positions — so **A** became **D**, **B** became **E**, and so on.

Despite its simplicity, the cipher was reportedly effective at the time, as many of Caesar's enemies were illiterate and those who weren't had no familiarity with cryptography. The technique was later adapted by Augustus Caesar, who used a shift of one, and it continued to see use in various forms throughout the medieval period.

Today the Caesar Cipher is considered trivially breakable — there are only 25 possible shifts to try — but it remains one of the most important ciphers in history. It laid the groundwork for more sophisticated substitution ciphers, and it is still widely used as an introduction to the principles of cryptography and information security.

This app extends the classical Caesar Cipher beyond letters to encompass the full printable ASCII character set, making it significantly harder to crack by eye.

---

## Features

- Encrypts and decrypts **letters, symbols, digits, punctuation and spaces**
- Extended shift range of **-94 to 94** covering the full printable ASCII pool
- **🎲 Random Caesar Shift generator** — pick an unpredictable key at the click of a button
- **Import and export** encrypted messages as timestamped text files
- **Automatic Caesar Shift detection** on import and paste — a hidden constant embedded in exported files allows the app to detect and apply the Caesar Shift automatically, with no key information stored openly in the file
- **1,000 character limit** with a live character counter that warns as you approach the limit
- **Mode-selection splash screen** on launch — choose Encrypt or Decrypt before you begin
- **Web 2.0 dark-mode UI** with glossy custom buttons and smooth hover effects
- **Toast notifications** — subtle fade-in/fade-out confirmations for copy, export and Caesar Shift detection
- **Editable help file** (`help.txt`) — update the help content without touching any Python
- Fully **modular codebase** — clean separation of concerns across seven focused modules

---

## Requirements

- Python **3.8** or later
- **pyperclip** — for persistent clipboard support (`pip install pyperclip`)

> pyperclip is optional. If not installed, the app will fall back to tkinter's built-in clipboard, which clears when the app is closed.

---

## How to Run

1. Place all project files in the same folder
2. Optionally install the recommended dependency:

```bash
pip install pyperclip
```

3. Open a terminal in that folder and run:

```bash
python caesar_cipher.py
```

4. Choose **Encrypt** or **Decrypt** from the splash screen
5. Set a Caesar Shift value, or click **🎲 Random** to generate one
6. Type or paste your message and click the action button

---

## How the Cipher Works

Each character in your message is shifted along its character pool by the Caesar Shift value:

| Character type | Shift pool | Example (Caesar Shift: 3) |
|---|---|---|
| Uppercase letters | A – Z (26 chars) | `A` → `D`   `Z` → `C` |
| Lowercase letters | a – z (26 chars) | `a` → `d`   `z` → `c` |
| Symbols, digits, spaces | Full printable ASCII (95 chars) | `!` → `$`   `?` → `B` |

The shift wraps around within its pool, so no character is ever lost. To decrypt, the recipient uses the same Caesar Shift in reverse.

> ⚠️ Both sender and recipient **must** use the same Caesar Shift to communicate successfully.

---

## Importing & Exporting

Encrypted messages can be saved to and loaded from plain text files.

**Exporting** saves the cypher text to a `.txt` file with a timestamped default name, for example `caesar_cipher_21-apr-2026-1430.txt`. A hidden constant is embedded at the top of the file — it carries no obvious meaning to a casual reader, but allows the app to detect the Caesar Shift automatically when the file is imported.

**Importing** opens a file dialog and asks which panel to load the text into — Plain Text or Cypher Text. If the file was exported by this app, the Caesar Shift will be detected and applied automatically. Files that were not exported by this app are loaded as plain text with no shift detection attempted.

**Paste** also supports automatic shift detection — if you paste a message exported by this app, the Caesar Shift will be detected and set automatically.

---

## Project Structure

```
caesar_cipher/
│
├── caesar_cipher.py   ← Entry point — run this to launch the app
├── main_window.py     ← Main UI layout, buttons and action logic
├── splash.py          ← Mode-selection splash screen
├── help_window.py     ← Help popup and help.txt file reader
├── widgets.py         ← GlossyButton widget and colour utilities
├── cipher.py          ← Core encryption and decryption logic
├── constants.py       ← Colour palette, fonts and limit definitions
│
├── help.txt           ← Help content (plain text, edit freely)
└── README.md          ← This file
```

### Module Dependencies

```
caesar_cipher.py  →  constants, cipher, widgets, help_window, splash, main_window
main_window.py    →  constants, cipher, widgets, help_window
splash.py         →  constants, widgets, help_window
help_window.py    →  constants, widgets
widgets.py        →  tkinter only
cipher.py         →  pure Python, no imports
constants.py      →  pure Python, no imports
```

---

## Editing the Help Content

Open `help.txt` in any text editor. The format is straightforward:

- The **opening block** (before any `[SECTION]` tag) is the intro paragraph
- `[SECTION] Your Title` starts a new section with a styled heading
- `[EXAMPLE] Some text` renders in a dimmed italic style — use for cipher examples
- Any other line renders as normal body text

Changes take effect immediately the next time the Help window is opened — no restart required.

---

## Caesar Shift Guidelines

- The Caesar Shift accepts any value from **-94 to +94**.
- A shift of **0** is not permitted as it would leave the message unchanged.
- Any value outside this range is rejected with an error.
- Use the **🎲 Random** button to generate an unpredictable Caesar Shift — make sure you share the resulting number with your recipient before sending.

---

## Limitations

- The Caesar Cipher is **not secure** by modern cryptographic standards. It should not be used to protect sensitive information.
- The 1,000 character limit is intentional — this tool is designed for short messages.
- The Caesar Shift is essentially a shared password. Anyone who knows it can decrypt the message in seconds.

---

## Changelog

### Version 4.0
**New features**
- Import messages from a plain text file into either the Plain Text or Cypher Text panel
- Export encrypted messages to a timestamped text file (e.g. `caesar_cipher_21-apr-2026-1430.txt`)
- Automatic Caesar Shift detection on both import and paste — a hidden constant embedded in exported files allows the app to identify and apply the correct Caesar Shift with no key information stored openly in the file
- 🎲 Random Caesar Shift generator — generates an unpredictable non-zero Caesar Shift at the click of a button

**Changes**
- Added optional **pyperclip** dependency for persistent clipboard support — copied text now survives the app being closed. Falls back gracefully to tkinter's clipboard if pyperclip is not installed
- Main window width reduced by 25% for a more compact footprint
- Caesar Shift label moved inline beside the spinbox
- Import and Export buttons added to the main panel button rows alongside Copy, Paste and Undo
- Random shift button given a distinct amber colour to stand out from other controls
- Version number now displayed on the splash screen

### Version 3.0
- Initial release

---

## License

This project is released for educational and personal use.
