# greycard Android

Port of greycard (native Rust/Slint raw photo editor) to Android.

Status: scaffold. The desktop editor is the reference; not all pieces
are ported yet. See `docs/notes/007-frontend.md` for the frontend
choices, and the project plan for the Android roadmap.

What is ported
- The pipeline crates are shared: `greycard-core`, `greycard-edit`,
  `greycard-render`, `greycard-ai`, `greycard-lens`, `greycard-library`,
  `greycard-engine`, `greycard-gpu`, `greycard-match`.
- Crates that are platform-specific (UI, window) are not ported yet.

What is not ported yet
- The Slint UI: the desktop layout (right-hand panels, filmstrip,
  window chrome) does not fit a phone/tablet touch screen. A new
  compact UI (tabs, bottom sheets, gesture zoom/crop) is needed.
- Vulkan/WGSL render path: needs validation on Android GPUs
  (Adreno/Mali/Snapdragon), not just lavapipe.
- ONNX Runtime: the `ort` integration must be rebuilt forAndroid
  targets (aarch64/x86_64-linux-android). CPU fallback is fine for
  early builds.

What the emulator can check
- APK install, launch, crash, and layout sanity.
- Touch interaction and viewport sizing.

What the emulator cannot check
- Snapdragon/8 GB RAM performance. No 1:1 mapping; only functional
  and layout tests.
