# Changelog

## 0.3.0 (2026-12-03)

Built on espOS 0.33.0 (ESP-IDF 6.1.1). Update over the air; settings and
pages are kept, and dark mode behaves as before until you change it.

- Dark mode: a new switch, "End at sunrise" (Pages tab under Display, or
  `display.dark_end_at_day` in Config). On, as before, daylight from Signal K
  ends dark mode. Off, it stays on until the next long press on the knob
  ([#24](https://github.com/Colug0/espos-din-meter/pull/24)).

## 0.2.1 (2026-11-29)

Built on espOS 0.33.0 (ESP-IDF 6.1.1). Update over the air; settings and
pages are kept.

- Signal K: the connection survives failed token checks, and ending a
  subscription no longer makes signalk-server close the stream.
- Less RAM for the offline buffer on chips without PSRAM, such as this one.

<!-- Release notes generated using configuration in .github/release.yml at main -->

## What's Changed
### Other
* fix: bump espOS to v0.33.0 by @github-actions[bot] in https://github.com/Colug0/espos-din-meter/pull/20

## New Contributors
* @dependabot[bot] made their first contribution in https://github.com/Colug0/espos-din-meter/pull/14

**Full Changelog**: https://github.com/Colug0/espos-din-meter/compare/v0.2.0...v0.2.1

## 0.2.0 (2026-11-18)

Built on espOS 0.29.2. Update over the air.

### Added

- **The web pages now update over the air too.** From this release on, an OTA update brings the Pages tab and the rest of the device's web page along with the firmware; no USB flash is needed for them any more.

### Fixed

- From espOS 0.29: the Config page no longer needs one large block of memory to load, Signal K messages split over several frames are read correctly, and fixes to how the device checks the Signal K server's certificate.

**Full Changelog**: https://github.com/Colug0/espos-din-meter/compare/v0.1.1...v0.2.0

## 0.1.1 (2026-11-10)

Built on espOS 0.27.0. An OTA update is enough: the web pages are unchanged.

### Fixed

- **After a power cut** the display reconnects within seconds behind routers that keep the old WiFi connection (MikroTik RouterOS 7). This now uses espOS's own setting, `wifi.fresh_assoc` under Config → WiFi; the DIN Meter turns it on unless you have set it yourself.
- **Sound** could stay silent on espOS 0.27.0; it plays again.
- From espOS 0.26.1: more network connections at once, so Signal K requests no longer fail while the web page is open.

**Full Changelog**: https://github.com/Colug0/espos-din-meter/compare/v0.1.0...v0.1.1

## 0.1.0 (2026-11-04)

First release: Signal K values on an M5Stack DIN Meter, built on espOS 0.26.0.

### Added

- **Pages** set up in the device's web UI (Pages tab): one or two Signal K values per page; turn the knob for the next page. Unit conversions (0..1 → %, m/s → kn, km/h or mph, K → °C or °F, rad → deg, Pa → hPa or bar, m → ft, m³ → L). A value that stops arriving turns grey; a value of the wrong type shows `XX`. Export and import of the page list.
- **Status on the display**: the WiFi setup network to join, the access request to approve in Signal K, and a corner dot when WiFi (red) or Signal K (amber) is lost.
- **Brightness** in even steps, and a night brightness while Signal K reports `environment.mode` night.
- **Dark mode** for night watches: a long press turns it on; the screen goes dark when unused and wakes on a turn or press. It ends when `environment.mode` turns to day.
- **Buzzer tunes** (RTTTL) at start-up and on a knob press, editable under Config → Sound.

### Notes

- Releases are signed with key `94af317c231f06ab`. A DIN Meter running another build needs one USB flash with this release before it takes OTA updates.
- An OTA update replaces the firmware but not the web UI. A release that changes the web UI needs a USB flash.

**Full Changelog**: https://github.com/Colug0/espos-din-meter/compare/v0.0.0...v0.1.0
