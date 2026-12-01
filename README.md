# Spacemacs for Orca

Classic **Spacemacs Dark** and **Spacemacs Light** themes for [Orca](https://orca.dev), covering the application interface, editor syntax highlighting, diffs, chat panels, and the integrated terminal.

## Included themes

### Application themes (`Settings → Appearance`)
- **Spacemacs Dark** (`dark`) — warm charcoal surfaces (`#292b2e`, `#212026`, `#100a14`) with signature Spacemacs purple (`#bc6ec5`), blue (`#4f97d7`), and teal (`#2d9574`) accents.
- **Spacemacs Light** (`light`) — warm cream surfaces (`#fbf8ef`, `#efeae9`, `#e3dedd`) with deep plum (`#6c3163`), slate-purple foreground (`#655370`), and blue (`#3a81c3`) accents.

### Terminal themes
- **Spacemacs Dark** — matching dark 16-color ANSI terminal palette.
- **Spacemacs Light** — matching light 16-color ANSI terminal palette.

## Installation

### Install from a local directory
```bash
orca plugin install /path/to/spacemacs-orca-theme
```

### Load in development mode
```bash
orca plugin dev load /path/to/spacemacs-orca-theme
```

Then open **Settings → Appearance** in Orca and select **Spacemacs Dark** or **Spacemacs Light** (along with the matching terminal theme).

## Validation

```bash
orca plugin validate .
orca plugin inspect .
```

## Attribution

Color palettes inspired by the official [`nashamri/spacemacs-theme`](https://github.com/nashamri/spacemacs-theme) by Nasser Alshammari, adapted for Orca's UI tokens and WCAG contrast requirements.
