# Changelog

All notable changes to Feles Theme are listed here, newest first. Versions before 2.0.0 were released as Gatito Nightly.

## 2.5.2 - 2026-12-20

- The status bar follows the selected activity bar icon: hovering an item shows a faint accent tint with accent text, and the whole bar takes that look while debugging instead of a solid accent.
- Highlighted status bar items use the same accent tint and text, and switched-on toggles, such as Match Case in search, have accent-colored symbols.

## 2.5.1 - 2026-12-20

- Shortened the Marketplace description. No theme changes.

## 2.5.0 - 2026-12-20

- Fixed the sidebars in VS Code 1.149's modern UI: the primary and secondary sidebars, and their tabs, have no outlines again.
- The active editor and terminal tabs match in VS Code's modern UI, in both tab styles. Connected tabs take the background of the editor or panel they open, and pill tabs share one gray fill.
- The active editor tab no longer has an accent underline in the modern UI, so it joins the editor the way the terminal tab joins its panel. In the classic UI, the accent line moves to the top of the active editor tab.
- The connected tab rows in VS Code's modern UI use the window color, so the sidebar tabs blend into their sidebar.
- Hovering a tab in VS Code's modern UI brightens its text without a box behind it, and the active tab doesn't change. Connected editor tabs ignore a theme's hover color, so the extension sets it as a default that only applies to Feles themes.
- Status bar items hover in neutral gray instead of a shade of the accent, and stay readable while debugging.
- Selected text in the editor and terminal is neutral gray in every theme instead of a tint of the accent. Selected list rows keep the accent.
- The README recommends pill tabs for the modern UI, with a second setting that keeps the active pill filled on hover.

## 2.4.0 - 2026-10-31

- Status bar items hover in a solid shade of the accent instead of gray: one step darker in the dark themes and a pale tint in the light themes. The hover stays visible and readable on the accent-colored status bar while debugging.
- The README lists each coat's accent colors, shows its previews under its description, has shorter install steps for Windows and Mac, and recommends the same settings the previews use.
- The Marketplace page header uses the theme's dark background.
- Added this changelog.

## 2.3.0 - 2026-10-18

- Notebook outputs now share the editor background, and hovered or selected cells no longer show the output as a separate rectangle.

## 2.2.0 - 2026-10-18

- Feles is now its own Marketplace listing, Feles Theme (`TaouMou.feles-theme`), separate from Gatito Nightly. Pick a Feles theme again after installing it.
- Added three new coats, each in Dark and Light: Lilac (Catppuccin Mocha and Latte code colors), Chartreux (Everforest) and Tuxedo (Alabaster).
- All fourteen themes now go by their Feles labels in the theme picker, without the old Gatito theme IDs.
- The editor and panel now share one surface, and in the dark themes the frame (title bar, activity bar, sidebar, status bar) is a step darker so they stand out from it.
- Light accents now match the hue of their dark counterparts: Russian Blue Light is teal, and Siamese Light uses a deeper blue.
- List hover is a neutral gray instead of an accent tint, so notification toasts no longer turn red or blue.
- Hovering a tab no longer hides the active tab's underline, and the active tab no longer has an outline.
- Removed the stray lines beside the terminal scrollbar and before its tab list, and the grip dots on resizable edges in the floating layout.
- Input, dropdown and checkbox outlines use the divider color, and the panel gets the same outline as the editor in the floating layout.
- Cinnamon Dark's buttons and badges use a deeper red.
- Git graph labels are readable in Siamese Dark and Cinnamon Dark.
- New extension icon: a paw print with one toe bean per coat.
- New framed preview screenshots of every theme in the README.

## 2.0.0 - 2026-10-18

- Renamed to Feles. The themes are now four cat coats, each in Dark and Light: Cinnamon (formerly Gatito Nightly Red), Russian Blue (formerly Gatito Nightly Blue), Siamese and Marmalade.
- All coats share one low-contrast, JetBrains-inspired UI and the same italics, and differ only in accent and code colors.
- Siamese uses JetBrains Islands Dark and IntelliJ Light code colors, and Marmalade uses Ayu Dark and Ayu Light.

## 1.4.0 - 2026-10-17

- Added Gatito Daylight Red and Gatito Daylight Blue light themes.
- Reworked Gatito Nightly Red and Blue while keeping their subtle look.
- The red themes use a Cherrywood accent, so the UI accent no longer matches the keyword color.
- Theme colors now cover the side bar, panels, terminal, command palette, menus, popups and Settings controls, plus newer VS Code parts such as the modern UI, chat, the source control graph, debugging and testing.
- Consistent italics: functions, built-in types, `this`/`self` and comments are italic; JSON keys, CSS properties and JSX components are not.
- Every syntax color reaches at least 4.5:1 contrast against the editor background.
- Flatter borders: removed the focus outline around the selected file and the separator lines between sidebar and panel sections.

## 1.3.3 - 2026-02-24

- Fixed the status bar color in Gatito Nightly Red.
- Updated the README preview images.

## 1.3.2 - 2026-01-15

- No theme changes.

## 1.3.1 - 2026-01-15

- Renamed the original theme to Gatito Nightly Red.
- New background colors with better contrast in both themes.
- Fixed the selection background looking too dim, along with other small color fixes.

## 1.2.3 - 2023-07-02

- Added a homepage link and more search keywords to the Marketplace listing.

## 1.2.2 - 2023-07-02

- Color tweaks to Gatito Nightly Blue.
- Added a preview of Gatito Nightly Blue to the README.

## 1.2.1 - 2023-05-10

- Fixed an issue that stopped the original Gatito Nightly theme from working.

## 1.2.0 - 2023-05-10

- Added a new theme, Gatito Nightly Blue.

## 1.1.0 - 2023-02-10

- Fixed the status bar colors.

## 1.0.4 - 2023-02-10

- Expanded syntax highlighting.

## 1.0.3 - 2023-02-09

- Added an activity bar border color.

## 1.0.2 - 2023-02-04

- Updated the README.

## 1.0.1 - 2023-02-04

- Color changes.

## 1.0.0 - 2023-02-04

- First release of Gatito Nightly, a dark theme forked from Gatito Theme, with a logo and a README preview.
