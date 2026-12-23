<img src="PanonoStitcher.png" width="128" alt="Panono Stitcher icon">

# Panono Stitcher

<sub>by ilmojensankari</sub>

The Panono is a 360° camera with **36 lenses**. Panono Stitcher turns its
UPF files into spherical panoramas on your Mac. You can straighten the
horizon, choose the center of the image, and export a JPEG with 360° panorama
metadata.

To stitch overlapping photos from a phone or another camera, use
[Widefold](https://github.com/ilmojensankari/Widefold).

Stitcher works offline with UPF files already on your Mac. If your photos
are still on the camera, use Panono Rescue to download them.

## Download and install

### Panono Stitcher for Mac

Download the Universal DMG from the [latest Stitcher release](https://github.com/ilmojensankari/Panono-stitcher/releases/latest),
open it, and drag **Panono Stitcher** to **Applications**. The ZIP contains the
same app. Both support Apple silicon and Intel Macs running **macOS 14 Sonoma
or later**.

This is the download and documentation repository for a closed-source app.
Choose the DMG or app ZIP under **Assets**. GitHub's automatic **Source code**
archives contain the documentation and artwork, not the application.

### Panono Rescue

- [Download the latest Panono Rescue for Mac](https://github.com/ilmojensankari/Panono-rescue/releases/latest).
- [Join the Panono Rescue beta for iPhone and iPad on TestFlight](https://testflight.apple.com/join/M8fmXjeq).

On iPhone or iPad, open **Library → Downloaded** in Rescue and tap
**Share original** to send a UPF file to your Mac.

## Getting started

1. Choose **Open Capture** and select a UPF file or an extracted capture folder.
2. Follow the stitching progress bar, current processing stage and elapsed time
   while the **4K preview** is created.
3. Click **Auto Straighten** under **Orientation** to level the panorama. You
   can click **Undo** or fine-tune **Horizon (pitch)** and **Roll**. Adjust
   **Midpoint** to choose the center.
4. Set **Export size** to **4K**, **12K (suggested)** or **16K**, then choose
   **Export JPEG**. The 12K (12,288 × 6,144) and 16K (16,384 × 8,192)
   options render from the original camera images with your orientation edits.

If an older stitch only offers 4K, reopen its UPF or capture folder with
**Open Capture** to enable high-resolution export.

To apply the improved close-range alignment to an older stitch, open its
original UPF again.

## Inspect and correct seams

Switch between **Flat** and **360°** to look around without changing the
export orientation. Click a numbered seam marker or Option-click a spot
to open **12K Detail**.

Choose **Correct Seam**, click the spot and compare the camera previews.
Select a camera and brush over the seam. Use **Auto** to erase a correction.
Your edits carry over to 4K, 12K and 16K exports.

## Orientation

You can also use **Open Panorama** to adjust an existing equirectangular image.
Auto Straighten can use visible lines in the image. Stitching from the UPF
also lets it use the camera’s gravity readings when available. If it can’t
find a reliable level, it leaves your settings unchanged.

Set **Compass heading** manually for the direction of the exported center.
Auto Straighten preserves both midpoint and heading.

Image processing stays on your Mac. Keep your original captures so you can
return to them later.

## Templates and Batch Export

Choose **Templates → Save Template…** after stitching a capture. Apply the
template to other captures from the same camera. **Adaptive** fits each
capture individually. **Lock layout and seams** reuses the saved alignment
and seams for repeat shots from a fixed position.

Choose **File → Batch Export…** to export selected UPFs or a folder,
including its subfolders. Choose a destination and a size of **4K**, **12K**
(default) or **16K**. You can apply a template and Auto Straighten each shot.
Existing JPEGs are kept and the new file gets a numbered name.

With the app in Applications, run this from the folder containing `captures`.

```sh
"/Applications/Panono Stitcher.app/Contents/Helpers/panono-stitch" batch \
  ./captures --output ./panoramas --size 12k --auto-straighten
```

You can also pass individual UPF paths or use `--files-from captures.txt`
with one path per line, relative to the list. Use `--template file.panotemplate`
to apply a template and add `--template-mode locked` to lock its seams.
Run the command with `--help` for all options.

## Current limitations

Single-set captures labelled `UNDEFINED` are supported from version 1.0.2.
Captures with several image sets still need a declared HDR or standard mode;
the app reports an error when that relationship is unspecified.

Version 1.0.4 supports HDR brackets captured at different ISO settings or
analog gains. White balance can also vary between exposures. Each camera
needs the same aperture, image dimensions, geometry, gamma and color matrix
across the bracket.

Check seams and nearby objects before using an export. Some captures can still
show alignment or blending artifacts.

## Support development

Both apps are free to use. If they help you keep your Panono camera in use,
you can support development with a donation. Thank you.

### Monero (XMR)

```text
8C6LRW2iD14HB7XT4VjM8BYQUA8jG8H1Xd5utWVkoTQTBu2gQoknfRjjWqawMCTThW4AmKHKNUQ9qhZbFiQ6K2dm8LZXyma
```

### Bitcoin (BTC)

```text
bc1qyhy8dfel5j2r4kpjfnqgswp4hkn6vfwvckzwpw
```

### Ko-fi

[Support ilmojensankari on Ko-fi](https://ko-fi.com/ilmojensankari)

The same addresses work for both apps. You can also open **Support Panono Stitcher**
in the app to scan a QR code or copy an address. Donations are always optional.

## Privacy and license

See [Privacy](PRIVACY.md), [License](LICENSE.txt), and
[Third-party notices](ThirdPartyNotices.txt).

Panono Stitcher is an independent utility by ilmojensankari and is not affiliated
with Panono. Copyright © 2026 ilmojensankari. All rights reserved.
