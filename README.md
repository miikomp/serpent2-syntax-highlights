# Serpent Syntax Highlighting

A [Visual Studio Code](https://code.visualstudio.com/) extension to provide syntax highlighting for [Serpent 2](https://serpent.vtt.fi/mediawiki/index.php/Main_Page). The grammar is intended to be used with the `Dark+ (Default Dark)` theme. To use the theme only when reading Serpent files, consider [Theme by language](https://marketplace.visualstudio.com/items?itemName=jsaulou.theme-by-language).

Below is a screenshot of an example from the [Serpent 2 wiki tutorial](https://serpent.vtt.fi/mediawiki/index.php/Tutorial).

![](highlighting.png)

# Features
* Syntax highlighting
* Limited error highlighting
* Material definition snippets

# Installation

1. Clone this repository
2. Install vsce: `npm install -g @vscode/vsce`
3. Package it: `vsce package` (creates `serpent-2-syntax-highlighting-<version>.vsix`)
4. Install it: in VS Code run **Extensions: Install from VSIX...** from the command palette and pick the file or `code --install-extension serpent-2-syntax-highlighting-<version>.vsix`

On WSL, install through the GUI as above rather than `code --install-extension` from a WSL shell. That command installs into the WSL server, but a grammar-only extension is loaded from the Windows side, so it would not take effect.