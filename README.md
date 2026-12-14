# WiFi Commander 2.1.0

Windows desktop utility for Android ADB-over-Wi-Fi and scrcpy.

## Repository layout
- `wfc2/package.json` — Electron and electron-builder project configuration.
- `wfc2/.gitignore` — generated files and local secrets exclusions.
- `wfc2/tools/README.txt` — setup instructions for ADB and scrcpy.
- `.github/workflows/build-windows.yml` — Windows installer build and tagged-release workflow.

**Source status:** the application implementation files from the fixed ZIP (the `src/` and `public/` code, plus the icon and build script) have not yet been added to this repository. The workflow will not produce a working installer until those files are committed.

See [the project folder](wfc2/) for the current committed files.
