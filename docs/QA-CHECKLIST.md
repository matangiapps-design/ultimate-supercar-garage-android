# Supercar Garage QA checklist

## Current prototype checks

- [ ] Open the HTML entry point in Chrome with internet access.
- [ ] Confirm the Three.js scene renders and the loading overlay disappears.
- [ ] Switch through all eight demo vehicle profiles.
- [ ] Change each paint swatch and confirm only the body paint changes.
- [ ] Drag to orbit and scroll/pinch to zoom.
- [ ] Test WASD controls on desktop.
- [ ] Test touch controls on an Android device.
- [ ] Rotate/recreate the Android activity and confirm the WebView restores safely.
- [ ] Background and resume the app; confirm animation resumes without duplicated loops.
- [ ] Test on a low-memory Android device and check frame rate/thermal behaviour.

## Release blockers

- [ ] Replace CDN scripts with pinned, locally bundled dependencies.
- [ ] Add 200 verified vehicle records and source references.
- [ ] Add rights-cleared, optimised GLB/GLTF assets and thumbnails.
- [ ] Implement actual vehicle physics; do not treat the current speed display as real physics.
- [ ] Add offline handling and asset download integrity checks.
- [ ] Generate Gradle wrapper and CI build.
- [ ] Build debug APK and run physical-device tests.
- [ ] Configure release signing outside source control.
- [ ] Complete privacy, store listing, billing, and crash reporting review.
