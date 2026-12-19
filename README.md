# kunjika-releases

Signed APKs of the Anaesthesia Pre-Assessment app, and `version.json`, which installed
release builds check on start to offer an update.

- Download the latest APK from [Releases](https://github.com/mahme05/kunjika-releases/releases/latest).
- Every APK is signed with the same release key; Android only installs an update if the key matches.
- Published from the app repo with `scripts/publish_release.py`; don't edit `version.json` by hand.
