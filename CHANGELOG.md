# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [v0.11.0](https://github.com/ivmartel/dwv-vue/compare/v0.11.0) - 30/11/2026

The viewer is now published as an npm library, `@ivmartel/dwv-vue`, providing
the `DwvViewer` component; the demo app uses it like any other consumer.

### Added

- `DwvViewer` library build (`dist/dwv-vue-lib/`) with generated type
  declarations; `vue` and `vuetify` are peer dependencies.
- Viewer properties: `uri`, `urls`, `loadFromWindowLocation` and
  `showLegend`. The data inputs are checked in that order and `uri` / `urls`
  are watched.
- `@ivmartel/dwv-vue/vite-plugin`: Vite plugin serving and emitting the dwv
  web workers from the installed dwv package.
- Support for several viewers on the same page (per viewer id, services and
  state).
- Right panel with an annotation list: navigate to, inspect, edit,
  highlight annotations and save a group as DICOM SR.
- Window level presets and draw shape selection [#36](https://github.com/ivmartel/dwv-vue/issues/36).
- Info overlay [#811](https://github.com/ivmartel/dwv-vue/issues/811).
- Design specs for the components (`doc/design/`) and `AGENTS.md`.
- Test coverage.

### Changed

- Renamed the package to `@ivmartel/dwv-vue` and `DicomView` to `DwvViewer`.
- Moved the demo app into its own `demo/` folder.
- Split the viewer into components (header, content, footer...) backed by
  `DwvAppService` and `AnnotationService`, shared with provide / inject.
- Use Yarn 4 [#773](https://github.com/ivmartel/dwv-vue/issues/773).
- Updated to dwv 0.37.0 and Vuetify 4.

### Fixed

- Drag and drop and DICOM tags table.

## [v0.10.0](https://github.com/ivmartel/dwv-vue/releases/tag/v0.10.0) - 07/07/2025

### Changed

- Updated to dwv 0.35: decoders are replaced by web workers.

## [v0.9.0](https://github.com/ivmartel/dwv-vue/releases/tag/v0.9.0) - 25/11/2024

### Changed

- Migrated to Vue 3, Vuetify 3 and Vite [#313](https://github.com/ivmartel/dwv-vue/issues/313).
- Updated to dwv 0.34.0.

### Added

- Navigation of existing numbers [#499](https://github.com/ivmartel/dwv-vue/issues/499).

## [v0.8.0](https://github.com/ivmartel/dwv-vue/releases/tag/v0.8.0) - 27/03/2024

### Added

- File input [#410](https://github.com/ivmartel/dwv-vue/issues/410).

### Changed

- Updated to dwv 0.32.4.

### Fixed

- Non DICOM data support.

## [v0.7.0](https://github.com/ivmartel/dwv-vue/releases/tag/v0.7.0) - 08/05/2023

### Added

- Orientation toggle [#374](https://github.com/ivmartel/dwv-vue/issues/374).
- Dark / light theme support [#373](https://github.com/ivmartel/dwv-vue/issues/373).
- Button titles.

### Changed

- Replaced the tool menu by icons [#372](https://github.com/ivmartel/dwv-vue/issues/372).
- Updated to dwv 0.31.2.

## [v0.6.1](https://github.com/ivmartel/dwv-vue/releases/tag/v0.6.1) - 04/01/2022

### Changed

- Updated to dwv 0.30.8.

## [v0.6.0](https://github.com/ivmartel/dwv-vue/releases/tag/v0.6.0) - 30/12/2021

### Changed

- Updated to dwv 0.30: the drop box is inside the layer group.

## [v0.5.0](https://github.com/ivmartel/dwv-vue/releases/tag/v0.5.0) - 29/03/2021

### Changed

- Better tool availability filtering according to the data.
- Moved CI from Travis to GitHub Actions [#170](https://github.com/ivmartel/dwv-vue/issues/170).
- Updated to dwv 0.28.1.

### Fixed

- Drop box logic.

## [v0.4.0](https://github.com/ivmartel/dwv-vue/releases/tag/v0.4.0) - 29/03/2020

### Added

- Drag and drop.

### Changed

- Updated to dwv 0.27.0 (new method names, events and handlers).

## [v0.3.0](https://github.com/ivmartel/dwv-vue/releases/tag/v0.3.0) - 28/05/2019

### Changed

- Updated to Vue CLI 3 [#41](https://github.com/ivmartel/dwv-vue/issues/41) and the Material theme.
- Updated to dwv 0.26.0, with the RLE decoder.

## [v0.2.0](https://github.com/ivmartel/dwv-vue/releases/tag/v0.2.0) - 25/08/2018

### Added

- Progress bar [#9](https://github.com/ivmartel/dwv-vue/issues/9).
- Simple draw [#7](https://github.com/ivmartel/dwv-vue/issues/7).
- DICOM tags table [#22](https://github.com/ivmartel/dwv-vue/issues/22).
- Reset button [#24](https://github.com/ivmartel/dwv-vue/issues/24).

### Changed

- Activated the dwv decoders [#6](https://github.com/ivmartel/dwv-vue/issues/6).
- Updated to dwv 0.24.0.

## [v0.1.0](https://github.com/ivmartel/dwv-vue/releases/tag/v0.1.0) - 25/03/2018

- First release, based on dwv 0.23.3.
