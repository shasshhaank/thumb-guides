# Thumb guides

This repository holds one locked file, `thumb-guides.locked`. It opens only with the password you were given.

## 1. Download

Click the green **Code** button above, then **Download ZIP**, and unzip it.

## 2. Unlock

**In your browser (Mac or Windows, nothing to install)**

1. Open `unlock.html` from the folder you just unzipped.
2. Choose `thumb-guides.locked`, type the password and click **Unlock**.
3. `thumb-guides.zip` downloads. Unzip it.

**Or in Terminal (Mac)**, from the unzipped folder:

```bash
openssl enc -d -aes-256-cbc -pbkdf2 -iter 600000 -md sha256 -in thumb-guides.locked -out thumb-guides.zip
```

Type the password when asked, then unzip `thumb-guides.zip`.

## What's inside

- `START HERE - for Claude.md`: the full brief, the rules and how to make new versions
- A guidelines deck that opens in any browser, with no internet needed
- Every slide as an image, and every thumbnail at full size
- An editable kit: source photos, cut-outs, layouts and a one-command renderer for making new thumbnails
- The fonts and reference images the deck uses

## Using it with Claude

Unlock it first. Then open the unzipped folder in Claude (for example Claude Code or the Claude desktop app) and ask it to read `START HERE - for Claude.md` before anything else. It will also publish the deck as a private, editable copy in your own Claude.

## Or let Claude Code do everything

Paste this into Claude Code and give it the password when it asks:

```text
Download https://github.com/shasshhaank/thumb-guides, unlock thumb-guides.locked with the password I'll give you (the Terminal command is in its README), and unzip the result. Then read "START HERE - for Claude.md" in the unzipped folder in full and follow it, including publishing the deck as a private, editable artifact in my Claude. Give me the link when it's ready.
```

---

The file is encrypted with AES-256. Without the password it can't be opened.
