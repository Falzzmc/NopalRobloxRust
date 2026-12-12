# Nopal Roblox Engine

A small, original Rust-based 3D sandbox-engine prototype for Android. This project is an independent implementation and does not contain Roblox proprietary source code or assets.

## Current prototype

- Rust 2021 application
- wgpu 0.19 with the Vulkan backend selected
- winit Android NativeActivity window/event loop
- WGSL vertex and fragment shaders
- Perspective camera and depth buffer
- Procedural block mesh (ground + player placeholder)
- Basic lower-left touch movement input
- GitHub Actions ARM64 APK build

## Build on GitHub

1. Open the **Actions** tab.
2. Select **Build Nopal Roblox Engine APK**.
3. Press **Run workflow** on the `main` branch.
4. When the job completes, open its run summary.
5. Download the artifact named `NopalRobloxEngine-Android-ARM64`.

The workflow targets `aarch64-linux-android` (ARM64). It uses Android NDK 27.2.12479018 and cargo-apk.

## Important status

This is an early rendering prototype, not a Roblox-compatible client or a complete game engine. Vulkan availability depends on the Android device and driver. The build workflow has been committed but the APK must still be built and tested by GitHub Actions.

## Repository layout

```
assets/shaders/world.wgsl
src/main.rs
Cargo.toml
rust-toolchain.toml
.github/workflows/android.yml
```

## License

MIT
