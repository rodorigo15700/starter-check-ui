# starter-check-ui

## The problem

HR matches a new starter to the photo they supplied during onboarding. Passport and ID photos are often years old. Expect a lower score than a fresh selfie and review borderline cases by eye.

## What this does

A small Compose app that walks a hire through pick, check and result, with the state held in one ViewModel.

`CheckViewModel` exposes a `StateFlow<CheckState>` (Idle, Working, Passed, Failed). The Compose screen renders each state, and the engine call runs on `FaceEngine.worker`, posting back to the flow.

FaceOnLive provides the engine ([Android](https://github.com/FaceOnLive/Face-Recognition-SDK-Android), [liveness](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Android)); this project is the use-case code on top of it.

## Try it

1. The SDK is not in this repo. Get it from FaceOnLive (https://github.com/FaceOnLive/Face-Recognition-SDK-Android) and put the aar in `app/libs/`.
2. Request a licence with your device's machine code (`FaceSdk.machineCode(context)`), then add `face.license=...` to `local.properties`.
3. Import the project in Android Studio. It builds with compileSdk 34 and minSdk 24.
4. Deploy to a phone, not an emulator.
5. Pick a photo of someone already enrolled (enrol with the gallery project first, or add records another way).

## FAQ

**Where does the ID document come in?**
This app only does the face. For the document and liveness steps together, see the idv-agent repo linked below.

**Why Compose for something this small?**
Mostly so the state handling is easy to read. The same ViewModel works with Views.

## More from FaceOnLive

This app only does the face. For a full ID verification flow, take a look at https://github.com/faceonlive/idv-agent. More on-device and server SDKs are at https://solutions.faceonlive.si.
