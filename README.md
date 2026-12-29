# On Goolco

A native macOS photo editor with film-inspired looks, precise masks and Claude built in.

**[Download the latest version](https://github.com/wojtiman/on-goolco/releases/latest)**

- **Color**: exposure, curves (including hue vs hue, hue vs sat and more), color mixer, color slice with skin protection, skin tone tools
- **Looks**: film-inspired looks, camera-inspired looks, your own LUTs, realistic film grain
- **Masks**: click an object or describe it. Shapes and hair edges are computed on your Mac
- **Retouching and backgrounds**: spot removal, skin cleanup, background replacement
- **Film scans**: faded slide restoration, dust removal, mount cropping
- **Claude**: ask for changes in plain language, search photos by description, keep a series consistent
- **Compare**: turn any panel section off with one click, before/after split, side by side
- **Keyboard**: rating, tools and zoom from the keyboard, with a searchable shortcut list (⌘/)
- **Workflow**: culling, albums, tethered capture (beta), client galleries, detailed export options, photo on a second display

Your original files are never changed.

## Requirements

- macOS 15 or later on a Mac with Apple silicon. Intel Macs get simpler masks, and this version hasn't been tested on one yet.
- For Claude features: your own API key from [platform.claude.com](https://platform.claude.com). Everything else works without it.

## Install

1. Download the DMG and open it.
2. Drag On Goolco to Applications.

The app is signed and notarized by Apple. It checks this page for new versions and installs them with one click.

## Privacy

Photos are edited on your Mac. When you use Claude, a reduced preview of the photo is sent to Anthropic. Background search sends only your search words to image libraries.

## Credits

Masks use [SAM 2.1](https://github.com/facebookresearch/sam2) by Meta and [ViTMatte](https://github.com/hustvl/ViTMatte) by HUST Vision Lab, both under the Apache License 2.0 and converted to Core ML. The license is included in the app.

Looks named after camera and film brands are our own interpretations. They aren't official and aren't affiliated with those companies.
