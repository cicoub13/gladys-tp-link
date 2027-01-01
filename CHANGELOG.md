# Changelog

All notable changes to this integration are documented here. This project
follows [Semantic Versioning](https://semver.org/) and the
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) format.

## [Unreleased]

## [1.4.2] - 2027-01-01

### Security

- The `ws` WebSocket library is updated to 8.23.4, which fixes two denial of
  service vulnerabilities (GHSA-rx28-c24h-x234, GHSA-w7p6-25gg-jppr).

## [1.4.1] - 2026-12-18

### Security

- The Docker image is now based on Alpine 3.25, which fixes the BusyBox and
  OpenSSL vulnerabilities of the previous base image.
- The `ws` WebSocket library is updated to 8.23, which fixes a memory-exhaustion
  denial of service (GHSA-37g9-w4hg-h9qr).
- BusyBox is upgraded in the Docker image, which fixes a heap buffer overflow
  in `wget` (CVE-2026-124747).

## [1.4.0] - 2026-11-30

### Added

- **Multi-outlet power strips (HS300, HS107, KP303, KP400).** A scan now lists
  each outlet of a strip as its own device, named after the outlet in the Kasa
  app. Each outlet is switched on and off on its own and shows its own state.

## [1.3.3] - 2026-10-31

### Documentation

- **Some Kasa plugs disappear from the scan after a firmware update.** The
  documentation now names a concrete case — the **EP10P4**, whose firmware
  **1.1.1** (installed from version **1.0.5**) switches it to the unsupported
  KLAP protocol — and explains that the firmware should not be updated if the
  device is to keep working with Gladys.

## [1.3.2] - 2026-10-28

### Changed

- **Requires Gladys 4.86 or later.** The integration now declares its catalog
  category (Lighting) itself, a field older Gladys releases do not accept.

## [1.3.1] - 2026-10-13

### Fixed

- **Device states are now refreshed at the configured interval.** Gladys never
  actually polled the created devices, so a plug or bulb switched by hand, from
  the Kasa app or by its own schedule kept showing its old state in Gladys, and
  the Refresh interval setting had no effect. The integration now polls every
  created device itself, every N seconds as the setting says (every minute by
  default). Changing the interval applies right away to all devices, already
  created ones included: no new scan is needed.
- **A deleted then re-created device now shows its state right away**, instead
  of staying blank until the plug or bulb was switched.

## [1.3.0] - 2026-09-23

### Fixed

- **A command on a slow plug is no longer reported as failed.** A command made
  four round-trips to the plug, each allowed 2 s: on a slow Wi-Fi plug Gladys
  stopped waiting after 5 s and showed "failed" although the relay had
  switched. A command now makes three round-trips within 4 s, and a missing
  read-back no longer fails it.
- **A state switched by hand is no longer lost when Gladys briefly refuses a
  publish.** The new value was remembered as sent even when Gladys refused it
  (429, restart), so Gladys kept showing the old state until the relay changed
  again. A refused publish is now retried at the next poll.
- **The integration waits for Gladys when it starts before it.** If Gladys was
  still booting and refused the token, the process exited. It now logs the
  refusal and keeps retrying.
- **An unexpected error is logged before the integration restarts**, instead of
  ending the process with a raw trace outside the integration logs.

## [1.2.3] - 2026-09-23

### Changed

- Maintenance release: integration SDK 0.14.0 and a smaller, hardened Docker
  image. No functional change.

## [1.2.2] - 2026-08-14

### Removed

- **The `/data` volume ownership workaround.** The fix introduced in 1.2.1 is
  no longer needed — the underlying permission issue is now handled by Gladys
  Core.

## [1.2.1] - 2026-08-01

### Fixed

- **The data volume is now writable at runtime.** Declaring `/data` left its
  directory owned by root while the container runs as an unprivileged user,
  causing a permission error on the one location the image documents as
  writable. The directory is now created and owned by the runtime user.

## [1.2.0] - 2026-08-01

### Added

- **Unreachable devices are flagged in Gladys** and switch back to `local`
  automatically once they respond again.
- **Multi-outlet power strips (HS300, HS107, KP303, KP400) are detected and
  skipped** with a clear message, instead of appearing as a single switch that
  would turn the whole strip off at once.
- **Failures are logged**, and raw driver errors are turned into short,
  actionable messages before they reach the user.
- **Test coverage thresholds are enforced in CI**, which also runs on Node 20,
  22 and 24 and audits production dependencies.

### Changed

- **State is published only when it actually changes**, cutting redundant
  history rows, websocket events and trigger re-evaluations.
- **A command reports the state the device confirmed**, not merely the one
  requested, so a command that was not applied cannot show a false state.
- **A poll started before a command can no longer overwrite its result** and
  make the switch visibly flip back in the UI.
- **Commands respond faster** (2 s driver timeout), so they fit the
  acknowledgement window and requests stop piling up on unresponsive devices.
- **The Docker image always builds from the lockfile**, no longer falling back
  to `npm install`.

### Fixed

- **Scans always report their result.** A rate-limited scan (one every 10 s), a
  refused capture or a network error used to fail silently; the cause is now
  logged and shown through the connection status.
- **The right device is always controlled.** The serial number was stored but
  never verified, so after a DHCP lease change a poll or command could act on
  another device. Identity is now checked before every read and every command.
- **An invalid refresh interval now falls back to the 60-second default**
  instead of polling every second.
- **`'1'` as a string no longer turns a device off.** Values are coerced, and
  anything that is neither 0 nor 1 is rejected.
- **The release workflow no longer breaks CI** — the manifest is now formatted
  before committing.
- **The manifest declares the correct minimum Gladys version** (`>=4.84.0`).
- **The catalog cover is now a real PNG**, not a JPEG with a `.png` extension.

## [1.1.0] - 2026-07-23

### Added

- **Discovery without IP addresses.** The IP-list configuration is replaced by
  Gladys' mediated `udp-active-broadcast` scan: the integration finds Kasa
  devices on the local network automatically, with no address to enter.
- **User documentation** in English and French.

## [1.0.1] - 2026-07-22

### Fixed

- **Scanning now works out of the box.** The refresh interval was sent in the
  wrong unit, so Gladys silently rejected every discovered device and the
  Discovery tab stayed empty. The interval is now expressed correctly.

### Changed

- **The refresh interval is now a fixed set of choices** (1, 2, 10, 15, 30 or
  60 seconds) instead of a free number field.

[Unreleased]: https://github.com/cicoub13/gladys-tp-link/compare/v1.4.2...HEAD
[1.4.2]: https://github.com/cicoub13/gladys-tp-link/compare/v1.4.1...v1.4.2
[1.4.1]: https://github.com/cicoub13/gladys-tp-link/compare/v1.4.0...v1.4.1
[1.4.0]: https://github.com/cicoub13/gladys-tp-link/compare/v1.3.3...v1.4.0
[1.3.3]: https://github.com/cicoub13/gladys-tp-link/compare/v1.3.2...v1.3.3
[1.3.2]: https://github.com/cicoub13/gladys-tp-link/compare/v1.3.1...v1.3.2
[1.3.1]: https://github.com/cicoub13/gladys-tp-link/compare/v1.3.0...v1.3.1
[1.3.0]: https://github.com/cicoub13/gladys-tp-link/compare/v1.2.3...v1.3.0
[1.2.3]: https://github.com/cicoub13/gladys-tp-link/compare/v1.2.2...v1.2.3
[1.2.2]: https://github.com/cicoub13/gladys-tp-link/compare/v1.2.1...v1.2.2
[1.2.1]: https://github.com/cicoub13/gladys-tp-link/compare/v1.2.0...v1.2.1
[1.2.0]: https://github.com/cicoub13/gladys-tp-link/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/cicoub13/gladys-tp-link/compare/v1.0.1...v1.1.0
[1.0.1]: https://github.com/cicoub13/gladys-tp-link/releases/tag/v1.0.1
