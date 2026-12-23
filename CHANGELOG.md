# Changelog

<!-- <START NEW CHANGELOG ENTRY> -->

## [1.0.112] - 2026-12-23

### Changed

- Upgrade to extension template v4.7.0 and Makefile 1.50; the theme is built and tested with JupyterLab 4.7

### Fixed

- Terminals in JupyterLab 4.7 no longer show the second scrollbar that xterm.js draws beside the browser's own scrollbar. The mouse wheel and Shift+PageUp scroll the terminal history; dragging a scrollbar does not

## [1.0.110] - 2026-12-03

### Fixed

- Menu group dividers draw the reference divider's colour, the 1px rgb(64, 75, 84) border rule the file browser header uses, with normal blending, in place of the near-black line that JupyterLab's core `mix-blend-mode: multiply` rule produced

## [1.0.109] - 2026-11-03

### Changed

- Released with the other Stellars themes and no style change: the theme already draws one line between a docked panel's title band and its first section band

## [1.0.108] - 2026-10-31

### Changed

- Require Python 3.12

## [1.0.107] - 2026-10-31

### Changed

- Apply the template files and packages the upgrade left out

### Fixed

- Keep package-lock.json out of prettier

## [1.0.105] - 2026-10-31

### Changed

- Upgrade to extension template v4.6.5 and Makefile 1.46

### Fixed

- Take the scoped @stellarshenson/galaxalabs-jupyterlab-steel-dark-theme npm name

<!-- <END NEW CHANGELOG ENTRY> -->

## [1.0.102] - 2026-10-14

### Fixed

- The file browser row under a dragged file is readable: white text and icons on the darker brand blue with a dashed outline, in place of grey text on pale blue (1.75:1 → 4.6:1)
- The drag image of a file uses the sidebar colour with the main text colour and an accent border, in place of a half-transparent fill under grey text

## [1.0.99] - 2026-10-07

### Changed

- Scrollbars are thin. Every scrolling area in JupyterLab now draws the narrow scrollbar that the MOTD tab of `jupyterlab_galaxahub_motd_extension` uses: 10px wide in Chrome, where it was 15px. The thumb and track colours are unchanged

## [1.0.97] - 2026-09-07

### Changed

- No functional change. Released alongside the light siblings so all four Galaxa themes carry a release from the same date. The colourful-tab dark palette is unchanged in this round and the theme never overrode it

## [1.0.96] - 2026-09-07

### Changed

- No functional change. Released alongside the light siblings so all four Galaxa themes carry a release from the same date. Colourful-tab accents verified on screen and by computed style to render identically to stock JupyterLab Dark - the tab bar sits within 3 CIELAB L\* of stock's, so no palette override is needed here

## [1.0.95] - 2026-09-06

### Changed

- Renamed into the galaxalabs family: the GitHub repository is now `jupyterlab_galaxalabs_steel_dark_theme` and the npm and PyPI distributions are `galaxalabs_jupyterlab_steel_dark_theme`. The previous distribution `stellars_jupyterlab_sublime_theme` is frozen at 1.0.94 and receives no further releases; installations of it must be replaced rather than upgraded

## [1.0.94] - 2026-09-05

### Changed

- Theme menu entry renamed to `Galaxa Dark Theme - Steel`, which groups the four sibling themes into one contiguous block in the theme picker. Only the display name registered with `IThemeManager` changes - the repository, the npm package and the PyPI distribution keep their identifiers, so existing installations keep working

## [1.0.93] - 2026-09-05

### Changed

- Theme menu entry renamed to `Steel Dark Theme`. Only the display name registered with `IThemeManager` changes - the repository, the npm package and the PyPI distribution keep their identifiers, so existing installations keep working

## [1.0.92] - 2026-07-02

### Fixed

- Suppressed the stuck pressed-state box-shadow on file browser toolbar buttons - JupyterLab leaves the Upload button at `aria-pressed="true"` after a file upload, which rendered a permanent inset shadow

### Changed

- Updated build `Makefile` to canonical v1.32 - build now uses a project-local `.nodeenv/` instead of overwriting the Python prefix
- Added `.nodeenv/` to `.gitignore`
