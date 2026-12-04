# Desk Battery releases

Signed builds of Desk Battery, a macOS menu-bar app (macOS 14 or newer, Apple silicon or Intel) that shows the
battery of a Keychron M6 mouse and an IQUNIX MQ80 keyboard. This repository holds releases only; the source is
private.

Each release has the app as a zip and a `manifest.json` with the zip's SHA-256 and an Ed25519 signature. The app
checks the latest release every 6 hours and installs a newer build only if both verify against the public key built
into it.

Install (no admin rights; installs to `~/Applications` and turns on Open at Login):

```
curl -fsSL https://github.com/bsparks-git/desk-battery-releases/releases/latest/download/install-work-mac.sh | zsh
```
