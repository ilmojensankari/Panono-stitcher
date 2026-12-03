# Release notes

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
