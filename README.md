# tirgum-models

Public mirror of Mozilla's translation models used by the tirgum Chrome extension
(Hebrew → English 1.0, English → Russian 2.1 and 2.0). The files are Mozilla's, unchanged,
under the Mozilla Public License 2.0 (`LICENSE`); they come from Firefox Translations
(Remote Settings collection `translations-models`).

Each release holds the model files, `manifest.json` (type, version, size, SHA-256, source of every
file) and `SHA256SUMS`. The extension downloads only on the user's request and checks every file
by SHA-256 before it keeps it.

This repository holds no code. Firefox and Mozilla are trademarks of the Mozilla Foundation;
this project is not affiliated with or endorsed by Mozilla.
