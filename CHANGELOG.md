# Release notes

## 1.1.2 — 21 December 2026

- GPU acceleration speeds up stitching and high-resolution exports on supported Macs.

## 1.1.1 — 19 December 2026

- Improved stitching along ceiling panels, tile edges and grout lines.

## 1.1.0 — 18 December 2026

- Look around in 360° and inspect marked seams in 12K Detail.
- Fix a seam by brushing in the camera view you prefer.
- Improved stitching around nearby objects, door frames and floorboards.

## 1.0.11 — 16 December 2026

- Reduced visible seams and doubled edges in low-light shots and around nearby objects.

## 1.0.10 — 12 December 2026

- Faster stitching and high-resolution exports with lower memory use.
- Better alignment of nearby objects, especially railings and floor joints.

## 1.0.9 — 9 December 2026

- Improved close-range stitching in the 4K preview and 12K/16K exports, especially along shelf edges, window frames and floor tiles.

## 1.0.8 — 8 December 2026

- Save and reuse stitch templates in Adaptive mode or lock the layout and seams.
- Batch export UPFs at 4K, 12K or 16K from the app or Terminal, with optional Auto Straighten.

## 1.0.7 — 7 December 2026

- Reduced visible seams in thrown shots, especially along branches, fences and doorframes.
- Auto Straighten levels steeply tilted, sideways and upside-down panoramas more reliably.
- Clarified the license for paid photography and commercial software integration.

## 1.0.6 — 6 December 2026

- Export **12K or 16K** panoramas from the original capture while editing with a **4K preview**.
- High-resolution exports have sharper detail and better alignment where ropes and other thin lines cross a seam.

## 1.0.5 — 5 December 2026

- Added **Auto Straighten** with Undo. It levels the panorama while keeping your midpoint and compass heading.
- Improved alignment across camera seams, especially along doorframes, ceiling edges, railings and deck boards.

## 1.0.4 — 4 December 2026

- Restored shadow detail in single-exposure (SDR) captures.
- Improved camera seams, including at the top and bottom of the panorama, and
  corrected small local offsets when the factory camera angles already fit.
- Added support for HDR brackets captured at different ISO settings or analog gains.

## 1.0.3 — 4 December 2026

- Fixed a packaging error that hid the app in the DMG. Finder now shows
  Panono Stitcher normally so it can be dragged to Applications.

Stitching behavior is unchanged from 1.0.2. If the app appears to be missing
from an older DMG, download 1.0.3. The app and DMG are Developer ID signed and
Apple-notarized, with tickets attached for offline verification.

## 1.0.2 — 3 December 2026

- Fixed `Unsupported imageSetUsage: UNDEFINED` for captures containing a single
  complete image set, whether opened as a UPF archive or an extracted folder.
- These captures now use standard stitching and display `STANDARD` in the app.
- Captures with multiple image sets and no declared mode receive a clearer
  error; their exposure relationship is not guessed.

15,694 native regression checks pass on Apple silicon and Intel through Rosetta.
Matching single-set test captures labelled `STANDARD` and `UNDEFINED` produce
identical output, and archive import was checked in the app. These fixtures were
derived from an existing capture; confirmation with the files reported in
[issue #1](https://github.com/ilmojensankari/Panono-stitcher/issues/1) remains
outstanding. Physical Intel hardware and macOS 14 runtime testing also remain
outstanding.

## 1.0.1 — 3 December 2026

- Added a prominent stitching progress bar with percentage, processing stage,
  camera counts and elapsed time.
- Invalid calibration tables now produce a readable error, with bounded file
  sizes and row counts preventing excessive allocations.
- Failed archive imports now remove their extracted copy, including unused
  files around nested captures, while preserving original files and folders.
- Improved error handling when opening a newly stitched panorama.

Native regression checks pass on Apple silicon and Intel through Rosetta,
including concurrency checks on Apple silicon. Import cleanup and visible
progress were exercised in the app. A real sample stitch produces identical
panorama pixels to the previous app build. Physical Intel hardware and macOS 14
runtime testing remain outstanding. Existing capture limitations still apply.

## 1.0.0 — 10 September 2026

- First public release of Panono Stitcher by ilmojensankari.
- Universal app for Apple Silicon and Intel, with a new icon.
- Local UPF import and panorama stitching, orientation controls and 360° JPEG export.
- Optional support through Monero, Bitcoin and Ko-fi.
- Developer ID signing and Apple notarization for the app and DMG.

A complete 36-camera, three-exposure HDR capture passed stitching and alignment
checks in the sandboxed app on macOS 26.6.2 on Apple Silicon. Panorama editing,
JPEG export and saved file access were also checked. Both processor architectures
are included; testing on a physical Intel Mac and on macOS 14 is still outstanding.

HDR captures with ISO, analog-gain, aperture, geometry or color-matrix changes
between brackets are not supported yet. See the README for current limitations.
