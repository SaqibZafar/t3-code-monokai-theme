# Sublime Monokai for T3 Code

A Monokai theme for [T3 Code](https://github.com/pingdotgg/t3code), with neutral surfaces, the classic green, cyan, pink, orange and yellow accents, and matching dark and light versions in one file.

![Chat in the dark theme](docs/screenshots/dark-chat.webp)

[Install](#install) · [Screenshots](#screenshots) · [Colors](#colors) · [Contrast](#contrast) · [Customize](#customize)

## Install

1. Download [`sublime-monokai-spectrum.json`](sublime-monokai-spectrum.json).
2. In T3 Code, open **Settings → Appearance** and select **Add theme**.
3. Select **Choose files**, pick the JSON file, then select **Add theme**. You can also paste the JSON into the box.
4. Select **Sublime Monokai - Refined Contrast** under **Themes**.
5. Under **Color scheme**, choose **System**, **Light** or **Dark**.

<img src="docs/screenshots/import.webp" alt="The Add a theme dialog in T3 Code" width="560">

If you have the `t3` command, this publishes the theme and switches to it in one step:

```sh
t3 theme set ./sublime-monokai-spectrum.json
```

## Screenshots

Captured in T3 Code 0.1.17 nightly with a demo project and scripted replies. Select an image to see it full size.

### New thread

Neutral charcoal or warm off-white canvas, with a darker sidebar and a raised composer.

| Dark | Light |
| --- | --- |
| ![New thread, dark](docs/screenshots/dark-home.webp) | ![New thread, light](docs/screenshots/light-home.webp) |

### Chat

Your messages sit on a green tint. Code blocks, tables and quotes stay neutral.

| Dark | Light |
| --- | --- |
| ![Chat, dark](docs/screenshots/dark-chat.webp) | ![Chat, light](docs/screenshots/light-chat.webp) |

### Diff panel

The panel and its controls use the theme. Syntax and added/removed line colors come from T3 Code.

| Dark | Light |
| --- | --- |
| ![Diff panel, dark](docs/screenshots/dark-diff.webp) | ![Diff panel, light](docs/screenshots/light-diff.webp) |

### Terminal

Themed background, text, selection, scrollbar and lime cursor. The ANSI colors are T3 Code's own.

| Dark | Light |
| --- | --- |
| ![Terminal, dark](docs/screenshots/dark-terminal.webp) | ![Terminal, light](docs/screenshots/light-terminal.webp) |

### Command approval

Orange marks a request, and the stop button uses the error pink.

| Dark | Light |
| --- | --- |
| ![Command approval, dark](docs/screenshots/dark-approval.webp) | ![Command approval, light](docs/screenshots/light-approval.webp) |

### Errors

Errors use Monokai pink in dark mode and a deeper raspberry in light mode.

| Dark | Light |
| --- | --- |
| ![Errors, dark](docs/screenshots/dark-error.webp) | ![Errors, light](docs/screenshots/light-error.webp) |

### Dialogs

Destructive actions use the error color.

| Dark | Light |
| --- | --- |
| ![Dialogs, dark](docs/screenshots/dark-dialog.webp) | ![Dialogs, light](docs/screenshots/light-dialog.webp) |

### Sidebar search

A cyan focus ring, with the highlighted result in green.

| Dark | Light |
| --- | --- |
| ![Sidebar search, dark](docs/screenshots/dark-search.webp) | ![Sidebar search, light](docs/screenshots/light-search.webp) |

### Settings

The selected page is green, and the selected option has a cyan ring.

| Dark | Light |
| --- | --- |
| ![Settings, dark](docs/screenshots/dark-settings.webp) | ![Settings, light](docs/screenshots/light-settings.webp) |

## Colors

| Color | Token | Dark | Light | Used for |
| --- | --- | --- | --- | --- |
| Green | `accent` | `#A6E22E` | `#527900` | Accent, terminal cursor |
| Cyan | `focus` | `#66D9EF` | `#00758A` | Focus rings, selected options |
| Pink | `error` | `#FC618D` | `#B51D50` | Errors, stop and destructive buttons |
| Orange | `warning` | `#FD971F` | `#935300` | Warnings, approvals, current search match |
| Yellow | `searchMatchBackground` | `#E6DB74` | `#F4E68B` | Search matches |

All 61 tokens are shown below. The theme file stores them as OKLCH; the hex values here are rounded sRGB equivalents.

### Base and surfaces

![Base and surfaces: dark and light swatches](docs/palette/base.svg)

<details>
<summary>Values as text</summary>

| Token | Dark | Light |
| --- | --- | --- |
| `canvas` | `#212121` | `#F8F8F4` |
| `chrome` | `#181818` | `#ECEDE8` |
| `surface` | `#252525` | `#FFFFFC` |
| `surfaceRaised` | `#2A2A2A` | `#FFFFFF` |
| `surfaceOverlay` | `#303030` | `#FFFFFF` |
| `text` | `#F8F8F2` | `#292C26` |
| `textMuted` | `#ABABAC` | `#595E53` |
| `border` | `#535353` | `#B7BBAF` |
| `input` | `#858585` | `#858B7D` |
| `focus` | `#66D9EF` | `#00758A` |

</details>

### Toolbar

![Toolbar: dark and light swatches](docs/palette/toolbar.svg)

<details>
<summary>Values as text</summary>

| Token | Dark | Light |
| --- | --- | --- |
| `toolbar` | `#1A1A1A` | `#F0F1EC` |
| `toolbarForeground` | `#F8F8F2` | `#30332D` |
| `toolbarBorder` | `#424242` | `#C2C5BB` |
| `toolbarControl` | `#282828` | `#E3E5DD` |
| `toolbarControlForeground` | `#F8F8F2` | `#30332D` |
| `toolbarControlHover` | `#343434` | `#D5D9CD` |

</details>

### Accent and controls

![Accent and controls: dark and light swatches](docs/palette/accent.svg)

<details>
<summary>Values as text</summary>

| Token | Dark | Light |
| --- | --- | --- |
| `accent` | `#A6E22E` | `#527900` |
| `accentForeground` | `#20251A` | `#FFFFFF` |
| `accentSurface` | `#303B25` | `#E5EFCF` |
| `accentSurfaceForeground` | `#A6E22E` | `#456400` |
| `secondary` | `#2D2C2E` | `#E7E9E2` |
| `secondaryForeground` | `#F8F8F2` | `#30332D` |
| `muted` | `#2A2A2A` | `#EDEFE8` |
| `mutedForeground` | `#CCC9CF` | `#555B50` |
| `placeholder` | `#A5A4A6` | `#62685D` |
| `secondaryLabel` | `#D1CDD5` | `#4F554A` |
| `iconMuted` | `#A8A7A9` | `#60665A` |

</details>

### Status

![Status: dark and light swatches](docs/palette/status.svg)

<details>
<summary>Values as text</summary>

| Token | Dark | Light |
| --- | --- | --- |
| `error` | `#FC618D` | `#B51D50` |
| `errorForeground` | `#FC618D` | `#B51D50` |
| `errorSurface` | `#3B232D` | `#FCE6EE` |
| `warning` | `#FD971F` | `#935300` |
| `warningForeground` | `#FD971F` | `#935300` |
| `warningSurface` | `#3B3021` | `#FFF0D9` |
| `update` | `#66D9EF` | `#006D80` |
| `updateForeground` | `#66D9EF` | `#006D80` |
| `updateSurface` | `#20343A` | `#E0F3F6` |

</details>

### Messages and code

![Messages and code: dark and light swatches](docs/palette/messages.svg)

<details>
<summary>Values as text</summary>

| Token | Dark | Light |
| --- | --- | --- |
| `messageSurface` | `#343D2C` | `#E7EEDC` |
| `messageForeground` | `#F8F8F2` | `#292F23` |
| `messageAction` | `#3D4435` | `#D6E2C4` |
| `messageActionForeground` | `#E6DB74` | `#405C19` |
| `messageActionHover` | `#4B5541` | `#C4D5AA` |
| `codeBackground` | `#191919` | `#EFF0EB` |
| `codeForeground` | `#F8F8F2` | `#292C26` |

</details>

### Search

![Search: dark and light swatches](docs/palette/search.svg)

<details>
<summary>Values as text</summary>

| Token | Dark | Light |
| --- | --- | --- |
| `searchMatchBackground` | `#E6DB74` | `#F4E68B` |
| `searchMatchForeground` | `#222222` | `#292C26` |
| `searchMatchActiveBackground` | `#FD971F` | `#F9BD75` |
| `searchMatchActiveForeground` | `#222222` | `#292C26` |

</details>

### Sidebar

![Sidebar: dark and light swatches](docs/palette/sidebar.svg)

<details>
<summary>Values as text</summary>

| Token | Dark | Light |
| --- | --- | --- |
| `sidebar` | `#181818` | `#ECEDE8` |
| `sidebarForeground` | `#F4F3F0` | `#30332D` |
| `sidebarMutedForeground` | `#A7A6A8` | `#5B6155` |
| `sidebarControlSurface` | `#272727` | `#E0E3DA` |
| `sidebarRowHover` | `#2A2A2A` | `#E0E4D8` |
| `sidebarRowActive` | `#31362A` | `#D6E3C2` |
| `sidebarRowSelected` | `#404B32` | `#CADBB1` |
| `sidebarBorder` | `#4D4D4D` | `#BFC4B8` |

</details>

### Terminal

![Terminal: dark and light swatches](docs/palette/terminal.svg)

<details>
<summary>Values as text</summary>

| Token | Dark | Light |
| --- | --- | --- |
| `terminalBackground` | `#1C1C1C` | `#F0F1EB` |
| `terminalForeground` | `#F8F8F2` | `#292C26` |
| `terminalCursor` | `#A6E22E` | `#527900` |
| `terminalSelection` | `#49483E` | `#CDDDB3` |
| `terminalScrollbar` | `#3D3D3D` | `#B5BBAE` |
| `terminalScrollbarHover` | `#5C5C5C` | `#858D7D` |

</details>

## Contrast

WCAG contrast ratios, calculated from the theme file. WCAG AA asks for at least 4.5:1 for normal text.

| Text | Tokens | Dark | Light |
| --- | --- | --- | --- |
| Main text | `text` on `canvas` | 15.2:1 | 13.3:1 |
| Muted text | `textMuted` on `canvas` | 7.0:1 | 6.3:1 |
| Placeholder | `placeholder` on `surface` | 6.2:1 | 5.7:1 |
| Accent button label | `accentForeground` on `accent` | 10.1:1 | 5.1:1 |
| Your messages | `messageForeground` on `messageSurface` | 10.6:1 | 11.6:1 |
| Code | `codeForeground` on `codeBackground` | 16.4:1 | 12.4:1 |
| Sidebar text | `sidebarForeground` on `sidebar` | 16.0:1 | 10.9:1 |
| Muted sidebar text | `sidebarMutedForeground` on `sidebar` | 7.3:1 | 5.4:1 |
| Terminal text | `terminalForeground` on `terminalBackground` | 16.0:1 | 12.5:1 |
| Search match | `searchMatchForeground` on `searchMatchBackground` | 11.2:1 | 11.2:1 |
| Error text on its tint | `errorForeground` on `errorSurface` | 4.9:1 | 5.4:1 |
| Warning text on its tint | `warningForeground` on `warningSurface` | 5.9:1 | 5.4:1 |
| Update text on its tint | `updateForeground` on `updateSurface` | 7.9:1 | 5.2:1 |

## Customize

Edit the JSON file, then add it to T3 Code again.

- `colors` holds the dark values.
- `variants.light` holds the light values.
- `name` is the label shown in T3 Code.

```json
"accent": "oklch(0.841413 0.204441 127.286)"
```

The three OKLCH numbers are lightness (0 to 1), chroma (color strength) and hue (0 to 360).
