<p align="center">
  <img alt="Frontend Themes logo" src="assets/frontend.png" width="128">
</p>

<h1 align="center">Frontend Themes</h1>

<p align="center">
  <b>26 VS Code themes built from the brand colors of Angular, React, Vue and Svelte.</b><br>
  Classic, Pastel and native High Contrast variants, with every palette checked for color-blind safety.
</p>

Each theme is built from one framework accent color, which is applied to the
editor interface and the syntax tokens. The High Contrast themes define the full
terminal ANSI palette, the Angular Gradient themes set a few of its colors, and
the other variants keep VS Code's defaults. If you switch from an Angular project
to a React one, you can switch your editor colors to match.

## Themes

| Framework | Accent | Classic | Pastel | High Contrast |
| --------- | ------ | ------- | ------ | ------------- |
| **Angular** | `#DD0031` | Angular Dark, Angular Light | Angular Pastel Dark, Angular Pastel Light | Angular High Contrast Dark, Angular High Contrast Light |
| **React** | `#61DAFB` | React Dark, React Light | React Pastel Dark, React Pastel Light | React High Contrast Dark, React High Contrast Light |
| **Vue** | `#42B883` | Vue Dark, Vue Light | Vue Pastel Dark, Vue Pastel Light | Vue High Contrast Dark, Vue High Contrast Light |
| **Svelte** | `#FF3E00` | Svelte Dark, Svelte Light | Svelte Pastel Dark, Svelte Pastel Light | Svelte High Contrast Dark, Svelte High Contrast Light |

There are also two bonus themes based on Angular's current brand gradient
(`#F637E3`, `#8514F5`, `#E90464`):

- **Angular Gradient Dark**
- **Angular Gradient Light**

Classic Light and Pastel Light variants use a darker shade of the accent for
keywords (for example `#8B1A29` for Angular) to keep contrast on a light
background.

### Choosing a variant

| Variant | Background | Best for |
| ------- | ---------- | -------- |
| **Classic** | `#1e1e1e` / `#ffffff` | The usual VS Code background with your framework's color, at full saturation in the dark themes. |
| **Pastel** | Tinted neutrals (e.g. `#251D1F`, `#FDF9FA`) | Long sessions. Accents are desaturated and the background is slightly tinted toward the brand color, which is easier on tired eyes. |
| **High Contrast** | `#000000` / `#FFFFFF` | Bright rooms, projectors and readers who need more contrast. Registered as `hc-black` / `hc-light`, with borders on every control. |
| **Angular Gradient** | `#0F0F11` / `#FFFFFF` | People who prefer Angular's current magenta and violet colors to the classic red. |

## Install

From the Marketplace, search `Frontend Themes` in the Extensions
view (`Ctrl+Shift+X` / `Cmd+Shift+X`) and click Install.

From Quick Open, press `Ctrl+P` / `Cmd+P` and run:

```
ext install StraightRight.frontend-themes
```

From the command line:

```bash
code --install-extension StraightRight.frontend-themes
```

## Pick a theme

1. `Ctrl+K Ctrl+T` (`Cmd+K Cmd+T` on macOS)
2. Type your framework: `angular`, `react`, `vue`, `svelte`
3. Use the arrow keys to preview each result, then press `Enter`

You can also set the theme in your `settings.json`:

```jsonc
{
  "workbench.colorTheme": "Vue Pastel Dark"
}
```

The High Contrast variants are registered as `hc-black` and `hc-light`. To have
VS Code use one when your system's high contrast setting is on, enable
`window.autoDetectHighContrast` and select the theme in
`workbench.preferredHighContrastColorTheme` (dark) or
`workbench.preferredHighContrastLightColorTheme` (light).

## Accessibility

The palettes were designed around the following rules:

- Syntax token colors remain distinguishable from one another with normal,
  protanopic and deuteranopic vision. A red-green color-blind reader can still
  tell keywords from strings.
- Light themes keep a perceptual lightness of at least L\* 28 (18 for High
  Contrast), so token colors don't fade into near-black.
- High Contrast variants meet the WCAG AAA ratio of 7:1. They also style every
  border, focus ring and control outline that the `hc-*` base themes expect.

## Settings

Comments are italic by default. To turn this off, add the following to your
settings:

```jsonc
{
  "editor.tokenColorCustomizations": {
    "textMateRules": [
      { "scope": "comment", "settings": { "fontStyle": "" } }
    ]
  }
}
```

You can also change a single color without forking the theme. Scope the
customization to the theme name:

```jsonc
{
  "workbench.colorCustomizations": {
    "[Svelte Dark]": {
      "editor.background": "#191919"
    }
  }
}
```

## Development

The themes are plain JSON files, so there is no build step.

```bash
git clone https://github.com/StraightRight/frontend-themes frontend-themes
code frontend-themes
```

Press `F5` to launch the Extension Development Host, then `Ctrl+K Ctrl+T` in the
new window to try your changes. Edits to any file in `themes/` apply live.

To package a `.vsix` locally:

```bash
npx @vscode/vsce package
```

## Contributing

Issues and pull requests are welcome, especially for:

- Contrast or color-blindness regressions you spot in practice
- Workbench colors that a theme hasn't styled yet
- New frameworks worth adding

If you change a color, please keep the accessibility rules above and list the
variants you checked in the PR.

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

## License

Released under the [MIT License](LICENSE).

<p align="center">
  If you like these themes, a
  <a href="https://marketplace.visualstudio.com/items?itemName=StraightRight.frontend-themes&ssr=false#review-details">review on the Marketplace</a>
  helps other people find them.
</p>
