# AnaLog Metadata

A small Mac app that writes the frame data you logged in **AnaLog** into your scanned film
files — shot date, aperture, shutter speed, ISO, GPS, the film camera, a title, your note and
keywords — so your scans carry the moment you took the photograph instead of the moment you
scanned it.

**[Download the latest version](https://github.com/alekperez/AnaLog-Metadata/releases/latest)**

Requires macOS 13 (Ventura) or later. Nothing else — ExifTool is included.

## Installing

1. Download the zip and unzip it
2. Drag **AnaLog Metadata** into your Applications folder
3. Open it

The app is signed and notarised by Apple, so it opens normally the first time.

## Using it

1. In AnaLog on your iPhone, open a roll and tap **Export for Mac**
2. Get the `.analog` file onto your Mac — AirDrop is the quickest
3. Open it with AnaLog Metadata, or drop it on the window
4. Drop the folder with your scans
5. Choose what should happen to your files, and run it

You choose at the Mac, once you can see the folder. The app asks whether you are giving it RAW
scans or finished JPEGs and TIFFs, because the answer changes what is possible — and if the
folder says otherwise, it switches and tells you.

## RAW scans

- **Sidecars only** — your files are not touched. Lightroom and Capture One take the title,
  caption and keywords from the `.xmp` files.
- **Archive & copy** — originals move to `Original RAWs`, and dated copies carrying the full
  shot data go in `AnaLog Capture Date RAWs`.
- **Overwrite RAWs** — writes into the RAW files, keeping an `_original` copy of each first.

## Finished JPEGs and TIFFs

From a lab, or your own exports out of DaVinci Resolve, Lightroom or any other editor.
Everything goes into the photographs: the shot data, the film camera, a title, your note as the
caption, and keywords for the roll, the film and the camera.

- **Write into the files** — changes the photographs in place.
- **Write into copies, keep the originals** — originals move to `Original Photos`, copies with
  the data go in `AnaLog Photos`.

Exports that keep the scan's name (`DSC06613.tif`, `DSC06613.jpg`) are matched by name, so a
TIFF and a JPEG of the same frame both get the data, and the export you made for the RAWs works
for them unchanged. Exports that were renamed are matched by the capture date written into the
RAW on the first run.

Running it again on the same folder is safe: keywords are not doubled, the original scan date
is kept, and a caption you wrote yourself stays on any frame without a note in AnaLog.

## Camera make and model

On JPEG and TIFF files, your film camera is written into the camera fields. On RAW files it is
deliberately **not**: `Make` and `Model` in a RAW file are the key raw editors use to pick a
decoder. Writing a film camera into them leaves the file structurally perfect and unopenable in
Lightroom, because no film camera has a RAW profile. In a RAW, the film camera travels as a
keyword instead, and the file keeps naming the camera that actually produced it.

## Privacy

Everything happens on your Mac. The app makes no network connections and sends nothing
anywhere.

## Credits

Metadata is written using **[ExifTool](https://exiftool.org) by Phil Harvey**, bundled
unmodified and redistributed under the same terms as Perl itself.

## Support

Questions and problems: **[alekperez.github.io/analog/support.html](https://alekperez.github.io/analog/support.html)**

---

© 2026 Alek Pérez. AnaLog Metadata is distributed as a compiled application; the source is not
published.
