# withdrawal-selfie-check

![Android 7+](https://img.shields.io/badge/Android-7.0%2B-3DDC84) ![on-device](https://img.shields.io/badge/inference-on--device-orange)

## What's new

**0.1.0** — first cut

- One reference photo against one live capture
- Liveness is checked before the match
- Clear reason when it fails
- No gallery, no database

**Unreleased** — planned

- Show the reason as a coloured chip instead of plain text
- Optional second attempt before failing
- Export the last result as JSON
- Compare against the front-camera preview instead of a still

## About

Compares a live capture with one reference photo for the trader and says pass or fail, with the reason. Adds a liveness-gated selfie to withdrawals above a limit.

The biometric part is the FaceOnLive on-device SDK (https://github.com/FaceOnLive/Face-Recognition-SDK-Android); this repo is the app around it.

## Getting started

Download the Android SDK from the FaceOnLive repo (https://github.com/FaceOnLive/Face-Recognition-SDK-Android) and copy the aar files into `app/libs/`. Licence: ask FaceOnLive for a key for your machine code, then set `face.license=` in `local.properties`. Open the folder in Android Studio (Hedgehog or newer, JDK 17) and let Gradle sync. Plug in an arm64 phone and run the `app` configuration. Pick a reference photo and a live photo; the result shows up under the buttons.

## Links

Need the document step as well? See [idv-agent](https://github.com/faceonlive/idv-agent), an identity-verification agent from FaceOnLive that runs document, liveness and face match as one flow.
