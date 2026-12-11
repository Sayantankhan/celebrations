# FRAME — Camera Field Guide

FRAME is a local-first, browser-based photography learning tool. It runs as a static GitHub Pages site with no application backend, account, database, API key, or photo-upload service.

## What is included

- Camera controls for focal length, aperture, shutter speed, ISO, exposure compensation, white balance, and a variable-strength ND filter (1–10 stops).
- A live exposure-triangle estimate, relative to the sample reference or to a complete aperture / shutter / ISO EXIF baseline when one is available.
- Rule-based setup suggestions that adapt to lighting, subject movement, subject count, and ND-filter compensation.
- Illustrative preview layers for framing/zoom, depth of field, motion/camera shake, ISO noise, white balance, and exposure.
- Local JPEG, PNG, WebP, and supported camera RAW photo preview.
- EXIF inspection for supported files; RAW decoding through LibRaw WebAssembly when the browser and format are supported.
- Non-destructive export to a separate PNG preview. The original image or RAW file is never overwritten.

The former situation-picker panel has been removed. The sample composition is the starting point; users can also bring their own photograph.

## Run

Open `index.html` through a local static server or visit the GitHub Pages deployment. No build step is required.

## Privacy and dependencies

Photographs are read and processed in the browser. They are not sent to a FRAME backend. EXIF inspection and RAW decoding load open-source JavaScript/WebAssembly packages from jsDelivr, and the sample reference photograph is loaded from Unsplash; these features need an internet connection on first use. If the sample image cannot load, FRAME displays an offline fallback and keeps the camera controls usable.

## Accuracy notes

- FRAME is a learning aid, not a manufacturer-specific camera, lens, sensor, or RAW-development simulator.
- Exposure is an estimate in stops relative to a known reference. For an uploaded image, the meter uses EXIF as its baseline only when aperture, shutter speed, and ISO are all present. Otherwise it uses the sample reference and says so.
- Focal length changes the preview framing as an illustration. A single flat photograph cannot reconstruct the additional scene information a wider lens would capture; perspective also depends on camera position.
- Depth-of-field and motion effects are visual teaching approximations. Real depth of field depends on sensor size, focal length, aperture, focus distance, and subject distance; real motion blur depends on camera and subject movement.
- ND strength is modeled in idealised full stops. Actual variable ND filters can have uneven transmission, colour casts, and cross-pattern artefacts.
- RAW files are decoded locally into an 8-bit browser preview. Export creates a separate PNG preview, not an edited RAW or a full-quality 16-bit development.

## Interaction and recovery

- Camera sliders, dropdowns, toggles, reset, recommendations, and export are synchronised.
- Large files are rejected before decoding to avoid exhausting browser memory. The current in-browser import limit is 120 MB.
- If EXIF or RAW libraries cannot load, the photo preview remains available where the browser can decode the image; the file metadata panel explains the limitation.
- If a sample image fails to load, a local visual fallback is shown. Users can still explore settings or select their own photograph.
- The interface supports responsive layouts, keyboard focus, and reduced-motion preferences.
