# Bookish Anne’s Library

Personal edition of a mobile-friendly, local-first physical book catalog. The app requires no sign-in; collection records are stored in the browser on the device, not in this repository. Never commit personal collection backups. Export a JSON backup before clearing browser data or migrating to another device. There is no automatic synchronization.

On Android Chrome, barcode scanning uses the native BarcodeDetector and camera APIs if supported. HTTPS and camera permission are required; otherwise type an ISBN. Book metadata and ISBN covers use Open Library and Google Books when accessible. Title/author cover suggestions are selectable because editions may differ. Users can capture or upload a compressed JPEG cover locally, or paste an image URL. Photos are included in backups and count toward browser storage limits. Existing version 1 collections and backups retain the same storage key and format. The offline shell is cached via a service worker after a successful first visit; online lookups and cover loading need internet.

This is a personal prototype, not the planned commercial service.
