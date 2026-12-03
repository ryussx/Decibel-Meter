# Decibel Meter

Sound level meter for Android, built with Capacitor. The whole app is `www/index.html`.

- Live level in dB with A, C or Z (flat) frequency weighting and Fast / Slow response
- Min, average (Leq), max and peak, with a 60-second history chart
- Live spectrum with the loudest frequency
- Calibration trim (saved on the phone), or match to a known reference level
- NIOSH daily exposure limit for the measured average
- Nothing is recorded, stored or sent anywhere

Phone microphones are not calibrated instruments: readings are estimates until you
calibrate against a real sound level meter, and most phone mics overload somewhere above
100 dB.

## Get the APK

Every push to `main` builds a signed APK with GitHub Actions.

- **Releases → latest → `Decibel-Meter.apk`**, or
- **Actions → latest run → Artifacts → `Decibel-Meter-apk`**

Builds are signed with the same fixed key each time, so a new APK installs over the old one.
