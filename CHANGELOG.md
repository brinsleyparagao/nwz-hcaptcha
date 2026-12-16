# Changelog

All notable changes to NIBWOZ hCaptcha. Versions follow the `Version` header of the plugin.

## [1.3.13] - 2026-12-16
### Changed
- The installation package attached to each GitHub release is built automatically from the tagged version, with the same files as the tested package.

## [1.3.12] - 2026-12-16
### Changed
- Tested up to WordPress 7.2.
- The LICENSE file holds the unmodified text of the GNU General Public License v2.

### Fixed
- The Cloudflare mark and NIBWOZ wordmark SVG files in the repository carried embedded metadata; they match the files of the installation package again.

## [1.3.11] - 2026-12-06
### Added
- LICENSE file with the GNU General Public License v2.

## [1.3.9] - 2026-11-30
### Changed
- Interface updated to the NIBWOZ UI 1.4.0 kit: the About section is built by the kit and is the same in every NIBWOZ plugin.

## [1.3.8] - 2026-11-30
### Changed
- Interface updated to the NIBWOZ UI 1.3.0 kit, which includes the protected field styles and the blue-border focus. No visual change.

## [1.3.7] - 2026-11-30
### Changed
- Focused settings fields show only the blue border, without the extra outer outline.

## [1.3.6] - 2026-11-30
### Fixed
- Settings fields and help texts keep their look when the theme, other plugins or the hosting environment add their own form styles.

## [1.3.5] - 2026-11-30
### Changed
- All text, password, number and select fields share the same border, font, height and focus outline; the Site key no longer uses a monospace font.
- Field help texts use a single style, including the Secret key notes.

## [1.3.4] - 2026-11-25
### Fixed
- The "Settings saved" confirmation always appears after saving, even when the browser or another plugin requests the page more than once.

## [1.3.3] - 2026-11-24
### Fixed
- The Secret key field has the same rounded border as the other fields.
- When the key is hidden automatically after switching windows, the status message says so.

## [1.3.2] - 2026-11-23
### Changed
- The Secret key field has a visible Show/Hide secret key button next to it.
- The login screen loads nothing from hCaptcha when the visitor is exempt (whitelisted IP or logged-in administrator).
- The legacy PHP configuration file is read only once per request.
- About screen without the repeated brand banner.

## [1.3.1] - 2026-11-23
### Changed
- Confirmations appear as a temporary message in the center of the screen, and buttons show an update icon while busy.

### Fixed
- Reloading the page no longer repeats a confirmation.

## [1.3.0] - 2026-11-22
### Added
- New interface with sidebar navigation, a single Save button, an unsaved-changes indicator, and brand colors and fonts served locally.
- Diagnostics section with environment, protection and network checks.

### Changed
- The Home summary shows translated widget values.
- readme.txt in the WordPress.org format; license declared in the plugin header.

## [1.2.34] - 2026-11-20
### Changed
- Source strings in English with a complete Brazilian Portuguese translation.

[1.3.13]: ../../releases/tag/v1.3.13
[1.3.12]: ../../releases/tag/v1.3.12
[1.3.11]: ../../releases/tag/v1.3.11
[1.3.4]: ../../releases/tag/v1.3.4
