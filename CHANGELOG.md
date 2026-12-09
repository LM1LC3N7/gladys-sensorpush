# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [0.1.3] - 2026-12-09

### Changed

- Trademark notice completed (owner named; unofficial, not affiliated, no logo on the cover)

## [0.1.2] - 2026-12-03

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

## [0.1.1] - 2026-10-23

### Added

- Your SensorPush sensors in Gladys (HT1, HT.w, HTP.xw...), read only,
  through the official SensorPush Gateway Cloud API (a G1 Wi-Fi gateway is
  needed): the e-mail address and the password of your SensorPush account,
  every sensor of the account (fifty at most).
- One device per sensor: temperature, humidity, pressure, dew point (a
  probe, kept out of the room average), vapour pressure deficit, battery
  voltage and signal, in the units Gladys lists (°C, %, hPa, kPa).
- Read every 5 minutes by default, never faster: not by the test button, a
  reconnection, a saved configuration, the Discovery tab nor a restart (the
  instant of the last request is kept under `/data`, written at most once
  per minute). One request per read; 3 when it signs in (every 50 minutes)
  or reads the sensor list (every hour, not in the same read unless the
  list is more than 2 hours old; its battery and signal are no longer
  published past 2 hours).
- A refused e-mail or password stops the sign-ins for good, also after a
  restart, until you change them or press the test button: the account is
  never locked by repeated attempts. The same for data refused right after
  a sign-in (API access not activated). A token refused later gives one new
  sign-in, never two in a read. A 429 or 5xx pauses the reads (Retry-After,
  else 5 minutes doubling, between 1 minute and 6 hours), also across a
  restart. The e-mail, the password and the token are never written under
  `/data` nor in the logs.
- Each sample is handed to Gladys once, told apart by its own instant, also
  across a restart: a sensor that stops reporting sends nothing at all (its
  battery and signal only go with a new sample). A recent sample is current;
  one up to an hour old is published dated (no scene fires); older, never.
  Its age is measured with the clock of SensorPush.
- A connection status that names the sensors without value and why, and a
  "Test SensorPush" button that reads what is due and shows the last values
  and the time of the next possible read.

[Unreleased]: https://github.com/LM1LC3N7/gladys-sensorpush/compare/v0.1.3...HEAD
[0.1.3]: https://github.com/LM1LC3N7/gladys-sensorpush/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-sensorpush/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-sensorpush/releases/tag/v0.1.1
