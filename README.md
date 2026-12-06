<img src="PanonoStitcher.png" width="128" alt="Panono Stitcher icon">

# Panono Stitcher

<sub>by ilmojensankari</sub>

Turn Panono UPF captures into spherical panoramas on your Mac. Stitch your
captures, straighten the horizon, choose the center of the image, and export
a JPEG with 360° panorama metadata.

[Panono Rescue](https://github.com/ilmojensankari/Panono-rescue) is the companion
app for connecting to the camera and downloading its files. Stitcher works with
files already on your Mac and does not need a camera connection.

## Download and install

Download the Universal DMG from [Releases](https://github.com/ilmojensankari/Panono-stitcher/releases),
open it, and drag **Panono Stitcher** to **Applications**. The ZIP contains the
same app. Both support Apple silicon and Intel Macs running **macOS 14 Sonoma
or later**.

This is the download and documentation repository for a closed-source app.
Choose the DMG or app ZIP under **Assets**. GitHub's automatic **Source code**
archives contain the documentation and artwork, not the application.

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

You can also use **Open Panorama** to adjust an existing equirectangular image.
Auto Straighten can use visible lines in the image. Stitching from the UPF
also lets it use the camera’s gravity readings when available. If it can’t
find a reliable level, it leaves your settings unchanged.

Set **Compass heading** manually for the direction of the exported center.
Auto Straighten preserves both midpoint and heading.

Image processing stays on your Mac. Keep your original captures so you can
return to them later.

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
