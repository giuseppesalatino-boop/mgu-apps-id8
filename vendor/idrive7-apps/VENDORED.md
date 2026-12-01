# idrive7-apps (vendored)

The runtime, GPU renderer, emulator and installer of
[idrive7-apps](https://github.com/cauliflowermossgrape/idrive7-apps) by cauliflowermossgrape (MIT, see LICENSE),
at commit `5555ef3bd2195aae15a8cec6803beeb40ca16456` (2026-11-18), shared by the three apps of this repository.
This version of the kit builds the iDrive 8 screen description (`uiDescriptions/ID8`) and places the drawing on
iDrive 8's 2880 x 960 screen (`kit/runtime/display.js`, `HMI8`).

Left out to keep the repository small: the kit's own apps (`apps/`, where each app's `tools/setup.js` links its
`app/` on a PC and the build copies it), its documentation (`docs/`), Doom's sources (`third_party/`), the
translated READMEs and the translated diagnostic texts (`kit/localization/diagnostic-full.*.json`), none of which
these apps use.

Backported from idrive7-apps of 2026-11-30 (da1207c, c20d65f, 6d175d6) for the collection's new look, as in mgu-apps:
tabs, page buttons, status labels and badges in normal case (`nameCase`), the chosen tab and a primary button lit
from below, buttons with 6 px corners, a pressed button lit with a ring spreading from it (`display.js`, `_press`).
The rest of the newer kit (segments, chips, glyphs) is not taken. The background start and app.json `"autostart"`
DPF Monitoring 1.2.0 needs are already in this kit (5555ef3).

The patches in `../../patches/idrive7-apps/` are applied:
- `emulator-windows-and-diagnostics.patch`: the emulator on Windows and its diagnostics hook (as in mgu-apps);
- `id8-wide-page-emulator-manifest.patch` (this repository's): on iDrive 8 a screen with `"wide": true` gets a page as
  wide as the area allows (about 2200 x 520 logical px instead of 1600 x 520, read with `ctx.pageWidth()`; the
  settings sheet follows it); `build.py` writes app.json's `mguHmi`, `needs` and `requires` into the package's
  `package.json` (`mguHmi`, `mguNeeds`, `mguRequires`); the emulator takes `--id8` (a 2880 x 960 screen with iDrive
  8's status and climate bars, the app area 0,76 2880x764, no controller gate).
