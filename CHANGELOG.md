# Changelog

All notable changes to DockSpark are documented in this file.

## [0.5.2] - 2026-12-10

- Fixed Settings so the gear button opens the settings window instead of a blank page.
- Restored undo, redo, and standard text-editing shortcuts in text fields.
- Improved Safari profile switching, license recovery after reconnecting, and Dock hover positioning.
- Fixed Chromium profile binding and free-profile limits, including older profile folders. Corrected translations.

## [0.5.1] - 2026-11-08

- Improved Dock hover responsiveness and popover dismissal across Dock positions.
- Made Safari profile switching more reliable, especially when Safari is still starting up.
- Fixed offline license migration from older versions and license recovery after reconnecting.
- Profile edits now save when the field loses focus. Improved label contrast and corrected several translations.

## [0.5.0] - 2026-10-28

### Added and Improved

- Full localization for Simplified Chinese, Traditional Chinese, English, Japanese, Korean, German, French, and Spanish, following the macOS app language; includes UI, error messages, and system permission strings
- When an update is available, the menu bar shows a one-time “Install Update” entry; clicking it opens the update window. The same build number is not shown twice
- The hover popover icon and label text now scale together with the actual Dock icon size (including Dock magnification), read once per pop-up without polling or window scanning
- ESC and ⌘W close the hover popover directly, and the popover cleans up its session so the same icon can be shown again
- General Settings adds an anonymous-usage-analytics switch (on by default); turning it off blocks custom events, SDK automatic stats, and pending sends, and the next launch does not initialize the SDK
- Deleting the currently selected profile now selects the adjacent one instead of leaving the editor blank
- Safari hover menu shortcut numbering now matches the visible items; hidden items still keep their number and Private items do not take a slot


### Notes

- Anti-rollback metadata now uses the Keychain. Upgrading from older plaintext
  metadata requires one online verification to restore offline licensing;
  the license key does not need to be entered again.
- Signed with Developer ID and notarized by Apple; requires macOS 14.0 or later.

## [0.4.0] - 2026-09-18

### Added

- Left and right Docks now show a compact vertical hover list, positioned
  against the visible Dock and icon bounds so the popover is not pushed back
  onto the Dock
- Right-clicking or Control-clicking a Dock icon immediately closes the hover
  popover so it does not overlap the system Dock menu
- On macOS 26 or later, General settings can enable native Liquid Glass for the
  hover popover (off by default). On macOS 27, clarity and blur follow the
  Liquid Glass slider in Appearance settings; macOS 26 uses the system standard
  glass

### Fixed

- Side padding of the hover popover on a bottom Dock
- Dock orientation and auto-hide detection so left and right Docks are no
  longer misread as bottom

### Notes

- The Liquid Glass option appears only on macOS 26 or later and is off by
  default
- Activating, refreshing, or deactivating a license requires an internet
  connection; a verified Pro license continues to work through its validity
  and offline grace periods
- Firefox support currently targets the standard Firefox release, not Firefox
  Developer Edition or Nightly
- Firefox profile discovery may require Full Disk Access; if no profile metadata
  can be read, refresh after granting access and reopening DockSpark
- Other supported Chromium browsers are not enabled in the sidebar by default;
  add installed browsers from the app list in the lower-left corner
- If both the menu bar and Dock icons are hidden, reopen DockSpark from Launchpad
  or Applications after closing its window

## [0.3.2] - 2026-09-07

### Added

- DockSpark Free and Pro licensing: the Free plan supports 1 browser with up to
  3 named profiles; built-in Private Browsing and Incognito entries do not
  count toward the profile limit
- Pro removes browser and profile limits; activate, refresh, or deactivate this
  Mac under Settings → License, with links to purchase or recover a license
- Existing browser and profile configurations are preserved when Free limits
  are reached; over-limit items are clearly marked and become available again
  after disabling another item or activating Pro
- A Show in Dock switch for each named profile, so it can be hidden from the
  hover menu without being deleted

### Fixed

- Content being clipped at the bottom of Settings, and aligned English and
  Chinese labels for Dock visibility, Free limits, and device plans
- Sparkle updates prompting for the login Keychain password; license files now
  live in Application Support, and the device identifier and refresh token use
  the Keychain's default access rules
- Launching without an activated license no longer touches the Keychain

### Improved

- Protected hover path now stays active only while the pointer continues toward
  the popover, exits sooner when moving away, and ignores minor pointer jitter
- Hardened local license storage, signature verification, background refresh,
  and offline grace handling; background maintenance failures no longer
  interrupt you with an alert
- After a successful activation, leftover full redemption keys from older
  builds are removed; already activated users do not need to activate again

### Notes

- Activating, refreshing, or deactivating a license requires an internet
  connection; a verified Pro license continues to work through its validity
  and offline grace periods
- Firefox support currently targets the standard Firefox release, not Firefox
  Developer Edition or Nightly
- Firefox profile discovery may require Full Disk Access; if no profile metadata
  can be read, refresh after granting access and reopening DockSpark
- Other supported Chromium browsers are not enabled in the sidebar by default;
  add installed browsers from the app list in the lower-left corner
- If both the menu bar and Dock icons are hidden, reopen DockSpark from Launchpad
  or Applications after closing its window

## [0.2.0] - 2026-08-25

### Added

- Protected hover path so moving diagonally from a Dock icon into the popover
  no longer causes an accidental switch or dismissal when the pointer briefly
  crosses a neighboring icon
- Versioned data migration to reduce repeated startup work and provide a
  consistent upgrade path for existing browser and profile data
- Anonymous product analytics for installation and session information, plus
  successful profile additions, switches, and private-window actions; custom
  events include only the browser category, never profile names, directories,
  paths, UUIDs, or raw error text

### Fixed

- Firefox Private item label
- Spacing in the hover profile list

### Improved

- Launch responsiveness by moving browser discovery and analytics
  initialization out of the initial window-display path, while reusing cached
  browser installation status
- Chromium and Firefox now verify the bundle identifier and then launch through
  the exact resolved application path, so the app that was checked is the one
  that opens
- Hardened Chromium and Firefox profile metadata reads by rejecting
  symbolic-link paths and unexpectedly large files
- Safari profile shortcuts are now sent only to the foreground Safari process,
  reducing the chance of acting on the wrong process

### Notes

- Firefox support currently targets the standard Firefox release, not Firefox
  Developer Edition or Nightly
- Firefox profile discovery may require Full Disk Access; if no profile metadata
  can be read, refresh after granting access and reopening DockSpark
- Other supported Chromium browsers are not enabled in the sidebar by default;
  add installed browsers from the app list in the lower-left corner
- If both the menu bar and Dock icons are hidden, reopen DockSpark from Launchpad
  or Applications after closing its window

## [0.1.0] - 2026-08-21

### Added

- Firefox profile switching and global Private Browsing from the Dock hover
  popover
- Firefox profile detection from legacy `profiles.ini` and current Profile Group
  metadata, with custom display names kept separate from the real profile path
- New installations show Safari plus installed copies of Google Chrome and
  Firefox in the sidebar by default

### Fixed

- Content changes unexpectedly resizing the main window
- Development and Release builds running at the same time and competing for Dock
  hover events

### Improved

- Refreshed sidebar and browser list with clearer selection states, rounded app
  icons, subtle borders, and installed browsers shown first
- Chromium profile selection now defaults to the first available profile,
  removes the empty selection, and preserves customized display names when
  profile metadata is refreshed
- Browsers that are not running now use their system app icon consistently in
  the hover popover
- Simplified Chinese and English profile labels and guidance

### Notes

- Firefox support currently targets the standard Firefox release, not Firefox
  Developer Edition or Nightly
- Firefox profile discovery may require Full Disk Access; if no profile metadata
  can be read, refresh after granting access and reopening DockSpark
- Other supported Chromium browsers are not enabled in the sidebar by default;
  add installed browsers from the app list in the lower-left corner
- If both the menu bar and Dock icons are hidden, reopen DockSpark from Launchpad
  or Applications after closing its window

## [0.0.9] - 2026-08-17

### Added

- **Menu Bar Icon** and **Dock Icon** toggles in General settings
- Website, release notes, documentation, and **Send Feedback…** actions in the
  Help menu, including a localized, prefilled feedback form
- Website and X/Twitter links on the About page, plus a version badge
- A notarized DMG for drag-to-Applications installation

### Fixed

- Incognito label movement when switching profiles

### Improved

- Grouped General settings layout and a Settings window that resizes for the
  current page
- Simplified Chinese and English localization coverage
- Settings window behavior when the Dock icon is hidden

### Notes

- The main-window sidebar currently lists only Safari and Google Chrome; other
  supported browsers remain available via Dock hover
- If both the menu bar and Dock icons are hidden, reopen DockSpark from Launchpad
  or Applications after closing its window

## [0.0.8] - 2026-08-13

### Added

- **Check for Updates…** on the menu bar status item, so updates can be checked
  without opening Settings
- Confirmation before deleting a profile, with restore if deletion fails
- An explanation before opening System Settings when Full Disk Access is needed
  to read Chromium profiles

### Fixed

- Leftover hover popovers after the mouse leaves a Dock icon

### Improved

- Error messages when Chromium profile refresh fails
- Simplified Chinese localization coverage
- Distinct Debug and Release app icons so development builds are easier to tell
  apart from the installed release app

### Notes

- The main-window sidebar currently lists only Safari and Google Chrome; other
  supported browsers remain available via Dock hover

## [0.0.7] - 2026-08-12

### Added

- Dock profile switching for Chromium, Microsoft Edge, Brave, Vivaldi, Opera,
  Opera GX, and Arc
- Manual **Check for Updates…** action in Settings

### Improved

- Chrome profile detection and sync, including directory vs display names and
  renamed-profile caching
- Accessibility permission recovery and Dock hover observation rebuild
- Lower latency from Dock hover to popover presentation
- Separate Debug and Release app identities so development builds do not
  interfere with the installed release app

### Notes

- The main-window sidebar currently lists only Safari and Google Chrome; other
  supported browsers remain available via Dock hover

## [0.0.6] - 2026-08-10

### Fixed

- Corrected Safari installation-status detection for more accurate browser-list
  results

### Changed

- Completed missing Simplified Chinese and English interface translations
- Removed obsolete Firefox translation entries

## [0.0.5] - 2026-08-07

### Added

- Dock hover popover for switching browser profiles
- Profile switching support for Safari and Google Chrome
- Browser and profile management interface
- English and Simplified Chinese localization
- Permission onboarding for Accessibility and Automation
- Sparkle-based in-app update checks

### Distribution

- Signed with a Developer ID Application certificate
- Notarized by Apple with a stapled ticket
- Supports macOS 14.0 or later on Apple silicon and Intel Macs

[0.5.2]: https://github.com/DockSpark/DockSpark/releases/tag/v0.5.2
[0.5.1]: https://github.com/DockSpark/DockSpark/releases/tag/v0.5.1
[0.5.0]: https://github.com/DockSpark/DockSpark/releases/tag/v0.5.0
[0.4.0]: https://github.com/DockSpark/DockSpark/releases/tag/v0.4.0
[0.3.2]: https://github.com/DockSpark/DockSpark/releases/tag/v0.3.2
[0.2.0]: https://github.com/DockSpark/DockSpark/releases/tag/v0.2.0
[0.1.0]: https://github.com/DockSpark/DockSpark/releases/tag/v0.1.0
[0.0.9]: https://github.com/DockSpark/DockSpark/releases/tag/v0.0.9
[0.0.8]: https://github.com/DockSpark/DockSpark/releases/tag/v0.0.8
[0.0.7]: https://github.com/DockSpark/DockSpark/releases/tag/v0.0.7
[0.0.6]: https://github.com/DockSpark/DockSpark/releases/tag/v0.0.6
[0.0.5]: https://github.com/DockSpark/DockSpark/releases/tag/v0.0.5
