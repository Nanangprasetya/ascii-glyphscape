# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.1.2] - 2026-12-31

### Fixed

- The rendered themes reach Orca again, and "Open editor" opens its tab again, on Orca 1.4.324 and
  newer. Orca 1.4.307 changed the program that runs plugin workers, so the plugin no longer found
  Orca's command line. It now runs the command that Orca names in `ORCA_CLI_COMMAND`. On Orca
  1.4.307 to 1.4.323, which name no command, the message asks you to update Orca.

## [1.1.1] - 2026-12-31

### Changed

- The light theme's default accent is blue (`#007acc`) instead of pink, matching the dark theme's
  cyan. It colours Orca's buttons, links, tab indicator and sidebar tint, and the glow of the motion
  effects. Existing renders are refreshed once so the new colour shows up without touching anything.
- The accent setting now says which colour an empty value gives.

### Fixed

- macOS: rendering no longer stops with "No monospace font was found". Menlo, which comes with macOS,
  is the default font there, and a family name in the font setting is looked up in the macOS font
  folders when `fc-match` is not installed
  ([#1](https://github.com/Nanangprasetya/ascii-glyphscape/issues/1)).
- A font collection (`.ttc`) is drawn with its bold face when it has one, instead of its first face.

## [1.1.0] - 2026-11-26

### Removed

- The bundled sample picture, the two starting wallpapers and the "Use the sample picture" command.
  The plugin ships no picture any more: choose your own picture or video in the editor or with
  "Choose image or video". Until then nothing is rendered, the status bar says so, and a one-time
  notification points to the editor.

### Changed

- The plugin is about a quarter of its former size (2.4 MB instead of 10.8 MB): the README's
  animation and looks comparison moved to the `media` branch, and the cover and screenshots are
  compressed further.
- The starting themes are colours only, without a wallpaper.
- The renderer tests draw their own test picture instead of reading a bundled one.

## [1.0.0] - 2026-11-24

### Added

- ASCII Glyphscape Dark and ASCII Glyphscape Light themes, with terminal themes of the same names,
  rendered from any picture or video and delivered by the companion ASCII Glyphscape Output plugin,
  which is reinstalled after every render so Orca always shows the newest wallpaper.
- Renderer with four looks (Real, Blue, Dark, Mesh), colour grading (saturation, contrast,
  brightness, grain), a subject isolator, an ink tint, background and accent colours, and top and
  bottom shade, held to stored reference answers by a golden test.
- Fifteen character sets: ASCII, Detailed, Blocks, Letter tiles, Sparse, Binary, Braille, Dots,
  Dither, Bricks, Particle, Film, Drift, Code and Custom, with an effect strength and a drift
  direction.
- Looping motion for pictures (hover glow, ripple, scanline, glitch, breathe) and ASCII video
  wallpapers from video sources, kept within Orca's media limits (pictures up to 2 MB, videos up to
  8 MB and 1920 x 1200).
- Live preview editor served on 127.0.0.1 and opened in a tab of Orca's browser, with dark and
  light previews, a 1:1 detail lens, a motion preview, a character set gallery, uploads, drag and
  drop, apply and revert.
- Sidebar tone and tint settings that match Orca's solid sidebars to the wallpaper, with every
  generated colour checked against Orca's contrast and opacity rules.
- Settings page with 40 settings, an ASCII status bar item that shows render progress, and
  commands to open the editor, choose media, render, cancel, go back to the sample picture, reset
  settings and show the setup checklist.
- Plugin icon, cover and screenshots for Orca's plugin page.
- Credit for the sample picture, from Wuthering Waves (© Kuro Games), which stays outside the MIT
  license.
- Node and Python test suites.

[Unreleased]: https://github.com/Nanangprasetya/ascii-glyphscape/compare/v1.1.2...HEAD
[1.1.2]: https://github.com/Nanangprasetya/ascii-glyphscape/compare/v1.1.1...v1.1.2
[1.1.1]: https://github.com/Nanangprasetya/ascii-glyphscape/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/Nanangprasetya/ascii-glyphscape/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/Nanangprasetya/ascii-glyphscape/releases/tag/v1.0.0
