# Pocket Eng Releases

Signed + notarized desktop-app binaries for [plexe-ai/pocketeng](https://github.com/plexe-ai/pocketeng).

Source code lives in the main repo (currently private). This repo exists so end users can download the binaries without GitHub authentication, and so `electron-updater` can fetch `latest-mac.yml` for auto-update.

## Download

Head to the [latest release](https://github.com/plexe-ai/pocketeng-releases/releases/latest) and grab the `.dmg` for your Mac.

## Auto-update

The running app checks this repo's releases on launch and every 2 hours, downloads updates silently, and prompts once to restart.
