# kunjika-releases

Signed APKs of the Anaesthesia Pre-Assessment app, and `version.json`, which installed
release builds check on start to offer an update.

- Download the latest APK from [Releases](https://github.com/mahme05/kunjika-releases/releases/latest).
- Every APK is signed with the same release key (certificate SHA-256
  `59:73:F3:E6:CC:08:95:7D:4F:71:FC:F4:C5:E9:FE:34:65:61:B3:A6:5E:E3:93:73:08:56:39:99:4E:07:F0:52`).
  Android only installs an update if the key matches.
- Published from the app repo with `scripts/publish_release.py`; don't edit `version.json` by hand.
