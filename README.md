# FRAME — Camera Field Guide

FRAME is a local-first photography learning tool. It runs as a static GitHub Pages site with no application backend, account, database, API key, or photo-upload service.

## Camera model

- Exposure is calculated in EV100 from the selected approximate scene-light level, aperture, shutter time, ISO, exposure compensation and ND attenuation.
- The exposure meter reports the difference between the selected light estimate and the camera settings. One stop of aperture, shutter, ISO, exposure compensation or ND has the corresponding one-stop effect.
- Recommendations choose an aperture for the subject count, enforce a shutter guideline based on focal length / APS-C crop and subject movement, then solve ISO to balance exposure. Where the available ISO/aperture range cannot fully compensate, the residual is shown.
- Depth of field is calculated with the thin-lens hyperfocal equations, using an APS-C reference profile (1.5x crop, 0.019 mm circle of confusion), focal length, aperture and a selectable focus distance. Near focus, far focus and hyperfocal distance are displayed.
- Focal length crops tighter relative to the source frame. A single flat photograph cannot reveal additional scene area at a wider focal length, and perspective changes only when camera position changes.
- Shutter speed is evaluated against a reciprocal-focal-length guideline and a movement guideline (still, moderate, fast). A static image cannot show actual motion blur.
- White-balance and ISO-grain preview treatments are illustrative. They are not sensor-accurate RAW processing or a calibrated colour pipeline.

## Photo workflow

- Local JPEG, PNG, WebP and supported camera RAW preview.
- EXIF inspection for supported files; RAW decoding through LibRaw WebAssembly when browser and format support allow it.
- Uploaded-photo focal framing is referenced to the EXIF focal length when available.
- Non-destructive export to a separate PNG preview. The original image or RAW file is never overwritten.
- Depth-of-field and motion are presented as calculated guidance, not fabricated blur over a flat photograph.

## Run

Open `index.html` through a local static server or visit the GitHub Pages deployment. No build step is required.

## Privacy and dependencies

Photographs are read and processed in the browser. They are not sent to a FRAME backend. EXIF inspection and RAW decoding load open-source JavaScript/WebAssembly packages from jsDelivr, and sample reference photographs load from Unsplash; these features need an internet connection. If a sample image cannot load, FRAME displays an offline fallback and keeps the camera controls usable.

## Accuracy limitations

- Scene-light EV100 values are practical estimates selected by the user, not readings from a physical light meter or image histogram.
- Depth-of-field results depend on the selected APS-C circle-of-confusion assumption and simplified lens model. Real-world results vary with sensor, lens design, focus calibration, output size and viewing distance.
- The simulator is a teaching model, not a manufacturer-specific camera/lens emulator or RAW developer.
- RAW files are decoded locally into an 8-bit browser preview. PNG export is not a full-quality 16-bit RAW development workflow.
- ND attenuation is idealised in full stops; real variable ND filters can introduce uneven transmission, colour casts and cross-pattern artefacts.

## Interaction and recovery

- Camera sliders, dropdowns, toggles, reset, recommendations and export are synchronised.
- Large files are rejected before decoding to avoid exhausting browser memory. The in-browser import limit is 120 MB.
- If EXIF or RAW libraries cannot load, the image preview remains available where the browser can decode the image; the metadata panel explains the limitation.
- The interface supports responsive layouts, keyboard focus and reduced-motion preferences.
