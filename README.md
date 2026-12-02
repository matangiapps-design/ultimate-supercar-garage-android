# Supercar Garage — Android 3D showroom

A landscape Android app with a WebView-hosted Three.js showroom prototype.

## Current prototype

- Procedural sample vehicle rendered with Three.js
- Eight demo vehicle profiles and paint swatches
- Orbit camera, zoom, keyboard controls and mobile touch controls
- Android immersive full-screen presentation
- WebView JavaScript and DOM storage support

The eight profiles are demo data, not a verified 200-car production catalogue. The current car geometry is procedural and is not a licensed or photorealistic vehicle model.

## Open the showroom

The entry point is `app/src/main/assets/index.html`. Open it in a browser with internet access, or run the Android app from Android Studio. This prototype loads Three.js and OrbitControls from public CDNs, so the 3D engine currently requires internet access.

## Build in Android Studio

1. Open this repository in Android Studio.
2. Install the Android SDK platform specified by `compileSdk` in `app/build.gradle`.
3. Sync Gradle.
4. Run on an Android device or emulator with WebGL support.

A Gradle wrapper is not currently committed. Use Android Studio's installed Gradle integration, or generate and commit a wrapper before setting up command-line CI.

## Production roadmap

1. **Showroom foundation:** complete the responsive 3D viewer, Android WebView lifecycle, and interaction QA.
2. **Real vehicle catalogue:** add a sourced, rights-cleared catalogue of 200 vehicles with manufacturer, model, year, verified specs, thumbnails, and 3D asset status. Do not present demo entries as real vehicle data.
3. **Vehicle assets:** replace procedural geometry with optimised GLB/GLTF models. Confirm licensing/redistribution rights for every model and texture.
4. **Driving mode:** implement a real-time physics layer, collision, suspension, steering, camera modes, and sound. Current speed/steering are visual prototype controls only.
5. **Offline performance:** bundle Three.js and required assets locally, compress models, add loading/progress and low-memory fallbacks.
6. **Release:** add privacy disclosures, analytics only with consent, payment flow, signing configuration, automated build, and physical-device testing.

## Android package

- Application ID: `com.manassupercar.garage`
- Minimum SDK: 24
- Compile SDK: 34
- Target SDK: 34

No signed APK or device-test result is included in this repository change.
