# Changelog

All notable changes to this project will be documented in this file.

This project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.2.0] - 2026-12-17

### Added

- Alternate IDs are now shown in the title bar.
-
### Changed

- Updated Bootstrap, ChartJS, and FontAwesome dependencies.

## [1.1.0] - 2026-05-09

### Added

- Support for 6th edition characters.
- New Points block.

## [1.0.0] - 2025-09-25

### Added

- New 9x16 layout for 16:9 monitors turned sideways.

### Changed

- Updated Bootstrap, ChartJS, and FontAwesome dependencies.

### Fixed

- Fixed a bug that caused automatic theme detection to fail when there was no character portrait.

## [0.9.0] - 2025-08-31

### Added

- The page header now includes the layout that was used to generate it.

### Changed

- The theme now automatically switches to light/dark mode based on the user's browser preference.
- The version number in the page header is now parsed automatically from the changelog file.

## [0.8.0] - 2025-04-12

### Added

- Equipment tab.

### Changed

- The powers and disads tabs now appear only when not empty.

## [0.7.0] - 2025-04-02

### Added

- Targeting modifiers block.
- New combat tab for the 16x9 layout.

## [0.6.0] - 2025-03-31

### Added

- Hit location roller.

### Changed

- Split CSS and JS to separate files so they can be processed separately and minimized.
- Leading whitespace is now stripped from the generated HTML file.

## [0.5.0] - 2025-03-26

### Added

- Die roller for skill checks.
- Standard combat maneuvers block.

## [0.4.0] - 2025-03-23

### Changed

- All blocks are now collapsible.
- Portrait images are now directly embedded in the HTML. The export process still writes a separate image file, but it is not needed.
- The Characteristics block now shows both primary and secondary values. The `Total` column has been shifted left and renamed `Value`. The previous `Value` column has been removed, it was useless.
- Cost columns, where present, are now on the right end of each block.

## [0.3.0] - 2025-03-16

### Changed

- Background fields are now separated into discrete blocks.

## [0.2.0] - 2025-03-14

### Added

- Hit Locations block.

### Changed

- Switched from expecting JSON metadata to expecting raw CSS because that just makes way more sense. This allows far more customization to the resulting output and is significantly clearer for designers.

## 0.1.0 - 2025-03-13

- Initial version.

[1.2.0]: https://github.com/AlexHowansky/ork-hero-templates/compare/1.1.0...1.2.0
[1.1.0]: https://github.com/AlexHowansky/ork-hero-templates/compare/1.0.0...1.1.0
[1.0.0]: https://github.com/AlexHowansky/ork-hero-templates/compare/0.9.0...1.0.0
[0.9.0]: https://github.com/AlexHowansky/ork-hero-templates/compare/0.8.0...0.9.0
[0.8.0]: https://github.com/AlexHowansky/ork-hero-templates/compare/0.7.0...0.8.0
[0.7.0]: https://github.com/AlexHowansky/ork-hero-templates/compare/0.6.0...0.7.0
[0.6.0]: https://github.com/AlexHowansky/ork-hero-templates/compare/0.5.0...0.6.0
[0.5.0]: https://github.com/AlexHowansky/ork-hero-templates/compare/0.4.0...0.5.0
[0.4.0]: https://github.com/AlexHowansky/ork-hero-templates/compare/0.3.0...0.4.0
[0.3.0]: https://github.com/AlexHowansky/ork-hero-templates/compare/0.2.0...0.3.0
[0.2.0]: https://github.com/AlexHowansky/ork-hero-templates/compare/0.1.0...0.2.0
