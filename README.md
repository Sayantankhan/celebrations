# FRAME — Camera Field Guide

A local-first, browser-based photography learning tool. The GitHub Pages site runs without an application backend, account, database, API key, or image upload service.

## What is included

- Scene presets: Bengali wedding, wedding/event, group portrait, portrait, landscape, wildlife, sports/action, street, night, product, and architecture.
- Shooting conditions: available light, subject movement, and number of people/subjects.
- Seven camera controls: focal length, aperture, shutter speed, ISO, exposure compensation, white balance, and a variable-strength ND filter (1–10 stops, ND2–ND1000). ND attenuation feeds the exposure estimate and suggested settings.
- Live exposure-triangle estimate relative to each scene's baseline.
- Rule-based recommendations that adapt to scene and shooting conditions, including stop-based ND compensation.
- Teaching overlays for depth of field, motion blur, ISO noise, white balance, and exposure.
- Local JPEG/PNG/WebP photo preview and EXIF inspection.
- Browser-side RAW decoding through LibRaw WebAssembly (CR2, NEF, ARW, DNG and other formats supported by the LibRaw build).
- Non-destructive workflow: original files are never overwritten. Export creates a separate PNG preview.

## Run

Open index.html through a local static server or visit the GitHub Pages deployment. No build step is required.

## Privacy and dependencies

Photographs are read and processed in the browser. They are not sent to a FRAME backend. The first use of EXIF inspection and RAW decoding loads the relevant open-source JavaScript/WebAssembly packages from jsDelivr; this requires an internet connection. The scene reference photographs are also loaded from Unsplash.

## Important accuracy and quality notes

- The camera engine is a learning model, not a manufacturer-specific camera/lens simulator. The live preview effects are illustrative.
- Exposure estimates are relative to the selected scene baseline, not a calibrated light-meter reading. ND strength is modeled in full stops; the variable-density slider represents idealised filter transmission.
- Focal length changes the displayed setting and recommendation; perspective depends on camera position, and the preview does not yet re-render optical field of view.
- Depth of field depends on sensor size, focal length, aperture, focus distance, and subject distance. The current teaching overlay is intentionally approximate.
- If EXIF is missing, the original camera settings cannot be reliably reconstructed from pixels alone. Any suggested settings are estimates.
- RAW files are decoded locally with LibRaw into an 8-bit browser preview. The original RAW is preserved, but this version does not write edited RAW files or export 16-bit TIFF. PNG export is a separate preview copy, not a replacement for a RAW development workflow.
- Export currently applies the exposure preview adjustment to a new PNG copy. It does not bake every teaching overlay or recreate the original RAW processing pipeline.

## Design and interaction

The interface is responsive, keyboard accessible, and supports reduced-motion preferences. The original source image remains unchanged; clear the selected image to return to the scene simulator.
