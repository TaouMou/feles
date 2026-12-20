# Feles

Feles is a set of soft, dark and light themes in seven cat coats:

| Coat | Color | Dark | Light |
|---|---|---|---|
| **Cinnamon** | Red | `#bc5f5e` | `#9c3639` |
| **Russian Blue** | Teal | `#8abbaf` | `#377263` |
| **Siamese** | Blue | `#3574f0` | `#2b62d9` |
| **Marmalade** | Gold | `#d7a54b` | `#9a6700` |
| **Lilac** | Lavender | `#a895db` | `#7651c2` |
| **Chartreux** | Sage | `#a7c080` | `#5f7d2e` |
| **Tuxedo** | Silver | `#b4b9c2` | `#5a6372` |

To install:
  1.  Open Extensions (Ctrl+Shift+X, or ⇧⌘X on Mac) and search for **Feles Theme**.
  2.  Click **Install**.
  3.  Click **Set Color Theme**, or press Ctrl+K Ctrl+T (⌘K ⌘T on Mac), and pick a Feles theme, for example `Feles Siamese Dark`.

To switch between the dark and light version with your system theme, add this to your settings:

```json
"window.autoDetectColorScheme": true,
"workbench.preferredDarkColorTheme": "Feles Siamese Dark",
"workbench.preferredLightColorTheme": "Feles Siamese Light"
```

### For the full look

These settings go well with any Feles theme:

```json
"editor.fontFamily": "JetBrains Mono",
"editor.fontSize": 14,
"editor.lineHeight": 2.5,
"editor.cursorBlinking": "solid",
"workbench.tree.indent": 20
```

If you use VS Code's modern UI, Feles looks best with pill tabs. The tab rows are flat, and the editor and terminal tabs match. Add both settings, because without the second one the active editor tab loses its fill while you hover it:

```json
"workbench.experimental.modernUIEditorTabStyle": "pill",
"workbench.colorCustomizations": {
  "[Feles Cinnamon Dark][Feles Russian Blue Dark][Feles Siamese Dark][Feles Marmalade Dark][Feles Lilac Dark][Feles Chartreux Dark][Feles Tuxedo Dark]": {
    "modernEditorTab.activeHoverBackground": "#2a2e35"
  },
  "[Feles Cinnamon Light][Feles Russian Blue Light][Feles Siamese Light][Feles Marmalade Light][Feles Lilac Light][Feles Chartreux Light][Feles Tuxedo Light]": {
    "modernEditorTab.activeHoverBackground": "#dfe1e5"
  }
}
```

VS Code's default connected tabs need no settings. The editor and terminal tabs also match there, on a slightly darker row (light gray in the light themes). Remove the second setting if you go back to them. The tab style setting is experimental, so VS Code may rename or remove it.

### Cinnamon

Cinnamon pairs its red accent with code colors based on Gatito Theme.

![Feles Cinnamon Dark](./images/preview-cinnamon-dark.png "Feles Cinnamon Dark")

![Feles Cinnamon Light](./images/preview-cinnamon-light.png "Feles Cinnamon Light")

### Russian Blue

Russian Blue pairs its teal accent with code colors based on Nord.

![Feles Russian Blue Dark](./images/preview-russian-blue-dark.png "Feles Russian Blue Dark")

![Feles Russian Blue Light](./images/preview-russian-blue-light.png "Feles Russian Blue Light")

### Siamese

Siamese pairs its blue accent with code colors based on JetBrains.

![Feles Siamese Dark](./images/preview-siamese-dark.png "Feles Siamese Dark")

![Feles Siamese Light](./images/preview-siamese-light.png "Feles Siamese Light")

### Marmalade

Marmalade pairs its gold accent with code colors based on Ayu.

![Feles Marmalade Dark](./images/preview-marmalade-dark.png "Feles Marmalade Dark")

![Feles Marmalade Light](./images/preview-marmalade-light.png "Feles Marmalade Light")

### Lilac

Lilac pairs its lavender accent with code colors based on Catppuccin.

![Feles Lilac Dark](./images/preview-lilac-dark.png "Feles Lilac Dark")

![Feles Lilac Light](./images/preview-lilac-light.png "Feles Lilac Light")

### Chartreux

Chartreux pairs its sage accent with code colors based on Everforest.

![Feles Chartreux Dark](./images/preview-chartreux-dark.png "Feles Chartreux Dark")

![Feles Chartreux Light](./images/preview-chartreux-light.png "Feles Chartreux Light")

### Tuxedo

Tuxedo pairs its silver accent with code colors based on Alabaster.

![Feles Tuxedo Dark](./images/preview-tuxedo-dark.png "Feles Tuxedo Dark")

![Feles Tuxedo Light](./images/preview-tuxedo-light.png "Feles Tuxedo Light")

### Coming from Gatito Nightly

Feles used to be called Gatito Nightly. Its Red and Blue themes are now Cinnamon and Russian Blue. Feles is a separate extension.

### Credits

Thank you to Paweł Grzybek for [Gatito Theme](https://github.com/pawelgrzybek/gatito-theme), where Feles began, and to everyone behind [Nord](https://github.com/nordtheme/visual-studio-code), [JetBrains](https://github.com/JetBrains/intellij-community), [Ayu](https://github.com/ayu-theme/vscode-ayu), [Catppuccin](https://github.com/catppuccin/vscode), [Everforest](https://github.com/sainnhe/everforest-vscode) and [Alabaster](https://github.com/tonsky/sublime-scheme-alabaster) for the color schemes these themes are built on.

**Enjoy!**
