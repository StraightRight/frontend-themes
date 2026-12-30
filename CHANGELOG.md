# Change Log

All notable changes to the Frontend Themes extension are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.1.0] - 2026-12-30

### Added

- Source Control graph colors (`scmGraph.*`) for every theme.

### Fixed

- Built-in TypeScript types (such as `string` and `number`) now use the type color instead of the keyword color.
- `new`, `typeof` and `instanceof` use the keyword color.
- Files modified in git are shown in amber instead of the accent color.
- Angular Dark accent text uses a lighter red (`#FF2757`) to meet 4.5:1 contrast.
- React Light accent text uses a darker blue (`#297B94`) to meet 4.5:1 contrast.
- Classic and Pastel themes use VS Code's default terminal blue instead of the accent color.

## [1.0.0] - 2026-08-16

### Added

- Initial release.
- 26 themes across 4 frameworks (Angular, React, Vue, Svelte), each in light,
  dark, pastel light/dark and high contrast light/dark, plus Angular Gradient
  Light/Dark.
- Syntax palettes keep every pair of token colours distinguishable under normal,
  protanopic and deuteranopic vision; light themes hold perceptual lightness
  floors (L\* >= 28, >= 18 for high contrast) so no colour collapses toward black.
- High contrast variants register as native `hc-light` / `hc-black` and meet
  WCAG AAA (7:1).
- Attributes follow the variable colour, avoiding a functions-vs-attributes
  collision.

[Unreleased]: https://github.com/StraightRight/frontend-themes/compare/v1.1.0...HEAD
[1.1.0]: https://github.com/StraightRight/frontend-themes/releases/tag/v1.0.0
[1.0.0]: https://github.com/StraightRight/frontend-themes/releases/tag/v1.0.0
