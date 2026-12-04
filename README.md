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
open it, and drag **Panono Stitcher** to **Applications**. A ZIP download is also
provided. Both formats support Apple Silicon and Intel Macs running
**macOS 14 Sonoma or later**. See each release's notes for its testing details.

If the app appears to be missing from an older DMG, download version **1.0.3 or
later**. A packaging error hid the app in Finder; version 1.0.3 fixes this.

This is the download and documentation repository for a closed-source app.
Choose the DMG or app ZIP under **Assets**. GitHub's automatic **Source code**
archives contain the documentation and artwork, not the application.

## Getting started

1. Choose **Open Capture** and select a UPF file or an extracted capture folder.
2. Follow the stitching progress bar, current processing stage and elapsed time
   while the panorama is created.
3. Adjust **Horizon (pitch)**, **Roll**, and **Midpoint**. The grid helps you align
   the horizon.
4. Choose **Export JPEG** to save the finished panorama.

You can also use **Open Panorama** to adjust an existing equirectangular image.
The **Compass heading** field sets the direction of the exported center; it is
not read automatically from the camera metadata.

Image processing stays on your Mac. Keep your original captures so you can
return to them later.

## Current limitations

Single-set captures labelled `UNDEFINED` are supported from version 1.0.2.
Captures with several image sets still need a declared HDR or standard mode;
the app reports an error when that relationship is unspecified.

HDR captures that change ISO, analog gain, aperture, camera geometry or the color
matrix between brackets are not supported yet. The app reports these captures
instead of producing an incorrectly calibrated panorama. White-balance changes
between brackets are supported.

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
