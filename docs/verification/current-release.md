# Current release

- Status — Local package verified.
- Package — HoldTheLine 0.2.12
- Game — Super Fantasy Kingdom 0.8.071
- ZIP filename — HoldTheLine-0.2.12.zip
- ZIP SHA-256 — 0d1bfb7756473cf28799815f74c512872fb1c99237867ff4d03321198e1ba8f8
- DLL SHA-256 — 06802ad4e301a84def7ec564cbbb30184717526ca81fd4491cc0ad693ab9b4b4
- Verified on — 2026-12-01
- Evidence scope — Installed game checks, package verification and managed-code equivalence with the live-tested candidate.

## Build and package inputs

- [Build project](../../HoldTheLine.csproj), [package recipe](../../package.py), [manifest](../../thunderstore/manifest.json), [player guide](../../thunderstore/README.md), and [icon](../../thunderstore/icon.png).
- Source revision 3a1cb0aed653562e863be929a950382c1823f6f2. The package was built from an isolated clean revision against Steam build 27039786 and the BepInEx 5 loader.

## Verification

- Checked manifest, plugin name and version, archive member inventory, icon, README and license bytes.
- Compared the release DLL with the candidate. Managed signatures, method bodies, exception handlers, dependency references, and embedded resources matched after allowing for version metadata.
- The prior-version DLL loaded in the combined Human and Undead gameplay and Continue checks.
