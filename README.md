<h1 align="center">Skylum Luminar AI - AI Photo Editor on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2ea44f?style=flat&labelColor=24292e" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-4c9a2a?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-e11d48?style=flat&labelColor=24292e" alt="Version 2026.1"></p>

<p align="center"><i>Skylum Luminar AI - AI photo editor, automatic masking, portrait retouching, sky replacement, RAW editing</i></p>
​
<p align="center"><img src="./assets/cover.png" alt="Skylum Luminar AI on Windows, reference page banner" width="100%"></p>

<h2 align="center">🚀 One-Click Setup</h2>

<p align="center">
  <a href="https://john-brown2.github.io/skylum-luminar-ai/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added an improved Skin AI pass that now detects facial regions under glasses and heavy shadow and applies smoothing only to skin pixels.
* Fixed an export failure when saving 16-bit TIFF files to a folder path containing non-Latin characters.
* Improved RAW decoding speed for Canon CR3 and Nikon NEF files, cutting load time by roughly 30 percent on a typical library import.
* Removed the legacy Texture sliders from the Edit panel and consolidated them under the new Surface section.
* Updated the bundled camera profiles and the Apple ProRAW metadata parser to the current vendor specification.
​
## Recent releases
​
| Version | Date | Highlights |
| --- | --- | --- |
| 2026.2 | 2026-02-11 | Skin AI detection fix, 16-bit TIFF export fix, faster RAW load |
| 2026.1 | 2025-12-03 | Sky AI relighting, Surface panel, CR3 profile update |
| 2025.4 | 2025-09-18 | Batch catalog import, new Lens Correction data, mask export fix |
| 2025.3 | 2025-06-24 | Portrait AI body detection, XMP sidecar write fix |
| 2025.2 | 2025-03-07 | RAW pipeline rewrite, Atmosph AI haze, JPEG XL preview |

## Core features

* Edit images with AI-driven adjustments that detect subjects, sky, faces, and bodies without manual masking.
* Apply Sky AI and Atmosph AI to replace skies and add depth or haze to a scene.
* Run Portrait AI for face, eye, and skin retouching across multiple detected faces in one image.
* Work with RAW files from major camera makers alongside JPEG, PNG, TIFF, and HEIC input.
* Organize photos in Luminar's catalog with ratings, flags, keywords, and saved looks.
* Export to JPEG, TIFF, PNG, PSD, and color-managed output profiles.
* Use the mask brush, gradient, and AI mask layers to refine any effect locally.
* Open a photo as a plug-in from Adobe Photoshop and Lightroom Classic on Windows.

## Migration from previous versions

The 2026 line moves the settings and looks storage to `%APPDATA%\Luminar AI\2026`, and the older 2025 folder is no longer read at startup. Looks saved in 2025 remain on disk but must be re-imported before they appear in the Looks panel. The legacy Texture sliders are gone from the Edit panel, and any 2025 catalog containing edits that used them will show those edits as unapplied history steps rather than active adjustments.

Before updating, open your 2025 catalog and export any custom Looks as `.lmn` files, then copy the whole `%APPDATA%\Luminar AI` folder to a backup location. Install 2026, run it once so the new settings directory is created, then import your `.lmn` files from the Looks panel and point the catalog browser at your existing photo folders.

## FAQ

### Does Luminar AI write edits back into the original RAW file?

No. Original files are never modified. Edits live in the catalog database, and on export you can optionally write an XMP sidecar next to the source file so other editors can read the adjustments.

### Can I move a catalog between two Windows machines?
​
Yes. Close Luminar AI, copy the catalog folder and the `%APPDATA%\Luminar AI` directory to the second machine, then open the catalog from its new path. Keep the photo folder structure unchanged so links resolve.

### What happens to my Looks when I open a 2025 catalog in 2026?

The catalog opens and history is preserved, but Looks stored in the old locations are not loaded automatically. Re-import them from the Looks panel after the first launch.

### Does the Photoshop plug-in work with the current version of Photoshop?

The plug-in installs into the shared Skylum plug-in folder during setup and appears under Filters in Photoshop. If it is missing after an update, rerun the installer and choose the plug-in component only.

## Notes

Luminar AI is developed and published by Skylum Software. Windows, Adobe Photoshop, and Lightroom Classic are trademarks of their respective owners. Version numbers, dates, and feature details listed here describe the releases referenced above and may differ from builds distributed through other channels.

<!-- m:0dcc7c0e37 -->

