> **⏸️ Paused** · Last commit: 2026-04-14 (about 5 months ago)
>
> The localized strings depend on Microsoft's upstream `vscode-loc` glossary; updates will follow once upstream entries change.

<div align="center">

# 🔥 Cursor IDE Simplified Chinese Language Pack 🔥

**Full localization coverage — a treat for the detail-obsessed**

Built on Microsoft's [`vscode-loc`](https://github.com/microsoft/vscode-loc) community language pack · adapted for Cursor's exclusive features

![Cursor](https://img.shields.io/badge/Cursor-IDE-brightgreen?style=flat-square) ![Language](https://img.shields.io/badge/Language-简体中文-red?style=flat-square) ![VS Code Compat](https://img.shields.io/badge/VS%20Code%20Compat-100%25-blue?style=flat-square) ![Entries](https://img.shields.io/badge/翻译条目-1982%2B-gold?style=flat-square)

[简体中文](README.md) · **English**

</div>

---

## ✨ Highlights

| Feature | Notes |
|---------|-------|
| **100% compatible** | Built on a VS Code language pack, so every VS Code feature is covered |
| **Cursor-specific adaptation** | Cursor-only surfaces are fully translated: the Agent panel, Glass UI, Composer, Cursor Blame, MCP tooling, and more |
| **1982+ translation entries** | All 1982 missing keys in the latest version have been filled in |
| **Kept up to date** | New content is translated continuously as Cursor releases new versions |
| **Works out of the box** | Restart Cursor after installing, or run the "Configure Display Language" command to switch |

## 📦 Installation

### Option 1: Install from VSIX (recommended)

Download the `.vsix` file from the repository, then in Cursor:

```bash
# Command palette (Ctrl+Shift+P) → type:
Extensions: Install from VSIX...
```

> If the repository ships no `.vsix`, build it yourself using option 2.

### Option 2: Build from source

```bash
# Clone this repository
git clone https://github.com/Fish-under-sea/Cursor-IDE-zh-hans.git
cd Cursor-IDE-zh-hans

# Install dependencies (Node.js required)
npm install

# Package as a VSIX
npx vsce package

# Install
# Command palette → Extensions: Install from VSIX... → pick the generated .vsix
```

### Option 3: Link locally (for development and debugging)

```bash
# Run inside the repository directory
# Link this directory into Cursor's extensions folder; changes take effect immediately
```

### Switching the language

Once installed:

1. **Restart Cursor**, or
2. Open the command palette (`Ctrl+Shift+P`) and run `Configure Display Language` → choose **中文（简体）**

## 🌐 Translation coverage

This language pack is built on Microsoft's [`vscode-loc`](https://github.com/microsoft/vscode-loc) community translation project, and **adds a large amount of translation for Cursor-exclusive features** on top of it.

### Module types covered

| Module | What is covered |
|--------|-----------------|
| **Editor core** | Editor options, context keys, inline completion, inline diff |
| **Cursor Glass UI** | Agent panel, file tree, terminal, sidebar components |
| **Cursor Agent** | Agent layout, agent actions, chat actions |
| **Chat features** | Copilot settings, chat editing, AI configuration, prompt syntax |
| **Composer** | Composer editor, browser components |
| **Cursor Blame** | Git Blame integration, hover view |
| **MCP integration** | MCP commands, configuration, services |
| **Extension management** | Extension installation, monitoring, profiling |
| **Terminal** | Shell integration, prompt bar, completion configuration |
| **Workspace** | Workspace configuration, trust settings |
| **Window management** | Electron window operations, dialogs |

### Translation principles

| Principle | Meaning |
|-----------|---------|
| **Accuracy first** | Make sure the translation conveys **exactly** the same meaning as the source |
| **Conciseness preferred** | Use concise Chinese phrasing once accuracy is assured |
| **Terminology consistency** | Keep the same English term translated the same way everywhere |
| **Placeholder protection** | Placeholders in the form `{N}`, `$(icon)`, `{key}` are **kept verbatim** |
| **Punctuation conventions** | Chinese uses full-width punctuation |
| **Brand names untranslated** | Cursor, VS Code, Git, GitHub, and similar names stay as they are |

## 🔧 Hard-coded string repair script

Some Cursor features (such as the "Add Symbol to Chat" menu items) have strings **hard-coded in the source**, bypassing the i18n system, so a language pack cannot translate them.

To handle that, `cursor_menu_translate.py` is provided; it edits Cursor's compiled JS files directly:

```bash
# Run the script (administrator privileges required)
python cursor_menu_translate.py
```

**What it does**:

- `Add Symbol to Current Chat...` → `将符号添加到当前聊天...`
- `Add Symbol to New Chat...` → `将符号添加到新聊天...`

> ⚠️ **Note**:
> - **Re-run this script after every Cursor update**
> - **Run it as administrator** (it writes into Cursor's installation directory)

## 🛠️ Tech stack and project info

| Item | Details |
|------|---------|
| Extension name | `cursor-language-pack-zh-hans` |
| Display name | Chinese (Simplified) (简体中文) Language Pack for cursor |
| Version | **1.111.2** |
| Publisher | `Fish-under-sea` |
| Language pack files | `translations/main.i18n.json` + `translations/extensions/` (92 extension language packs) |
| Run script | `npm run update` |
| Minimum VS Code version | `^1.0.0` |

## 📁 Project structure

```text
cursor-language-pack-zh-hans/
├── translations/
│   ├── main.i18n.json              # Main language pack (core translations)
│   └── extensions/                 # Language packs per extension (92 of them)
├── cursor_menu_translate.py        # Localization script for hard-coded strings
├── package.json                    # Extension configuration
├── README.vscode.md                # Notes specific to VS Code
├── CHANGELOG.md                    # Changelog
├── languagepack.png                # Icon
└── .vscodeignore
```

## 🔄 Translation workflow

After each Cursor release, an analysis script **compares the English source files against the existing Chinese pack** to find newly missing keys automatically; the translations are then filled in and merged back into the main file.

## 🙏 Acknowledgements

This project is built on the **Microsoft [`vscode-loc`](https://github.com/microsoft/vscode-loc) community language pack**.

`vscode-loc` is Microsoft's official open-source localization project for VS Code, maintained by community volunteers worldwide. The VS Code translation portion of this project comes directly from it — **thanks to every contributor who has worked on vscode-loc translations**.

Particular thanks to [Joel Yang](https://github.com/jeasonstudio) and other early contributors, who translated a large number of new strings (over 40,000 characters) after the project opened up to the community.

## ⚠️ Known situation

| Item | Notes |
|------|-------|
| **License** | An **MIT LICENSE** has been added (root `LICENSE`). `package.json` still says "SEE MIT LICENSE IN LICENSE.md", a filename that does not match reality; change it to `LICENSE` if you want to |
| **Two paths in the docs do not exist** | The original project structure listed `README.cursor.md` and `.cursor/rules/`; in practice these are `README.vscode.md` and **nonexistent** (this README has been corrected against what is actually there) |

---

<p align="center">

**Enjoy! May there never again be an English-only interface!** 🎉

</p>
