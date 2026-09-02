# AnaLog Metadata

A small Mac app that writes the frame data you logged in **AnaLog** into your scanned film
files — shot date, aperture, shutter speed, ISO and GPS — so your scans carry the moment you
took the photograph instead of the moment you scanned it.

**[Download the latest version](https://github.com/alekperez/AnaLog-Metadata/releases/latest)**

Requires macOS 13 (Ventura) or later. Nothing else — ExifTool is included.

## Installing

1. Download the zip and unzip it
2. Drag **AnaLog Metadata** into your Applications folder
3. Open it

The app is signed and notarised by Apple, so it opens normally the first time.

## Using it

1. In AnaLog on your iPhone, open a finished roll and choose **Export XMP**
2. Save the zip, and get it onto your Mac
3. Unzip it **into the folder with your scans**, so the export files sit beside them
4. Drag that folder onto AnaLog Metadata — the window, or its icon
5. Import the result into Lightroom or Capture One

The export files have to sit *with* your scans, not in a folder of their own. If they don't,
the app will tell you rather than doing something surprising.

## What it does to your files

It writes metadata into the scan files, and **it always keeps your originals** — either in an
`Original RAWs` folder or as `_original` copies beside each file, depending on which export
mode you chose in AnaLog. Nothing is deleted.

Everything happens on your Mac. The app makes no network connections and sends nothing
anywhere.

## Camera make and model

On JPEG and TIFF scans, your film camera is written into the camera fields. On RAW files it is
deliberately **not**, and that is not a limitation to work around: `Make` and `Model` in a RAW
file are the key Adobe uses to pick a decoder. Writing a film camera into them leaves the file
structurally perfect and unopenable in Lightroom, because no film camera has a RAW profile.
Your film camera reaches Lightroom as a keyword instead, and the RAW keeps naming the camera
that actually produced the file.

## Credits

Metadata is written using **[ExifTool](https://exiftool.org) by Phil Harvey**, bundled
unmodified and redistributed under the same terms as Perl itself.

## Support

Questions and problems: **[alekperez.github.io/analog/support.html](https://alekperez.github.io/analog/support.html)**

---

© 2026 Alek Pérez. AnaLog Metadata is distributed as a compiled application; the source is not
published.
