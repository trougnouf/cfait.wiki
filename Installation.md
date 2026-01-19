### **Filename: `Installation.md`**

# Installation

## 📱 Android
*   **F-Droid:** [Download via F-Droid](https://f-droid.org/packages/com.trougnouf.cfait/)
*   **APK:** Download from [Releases](https://codeberg.org/trougnouf/cfait/releases).

## 🐧 Linux
*   **Flatpak:** [Flathub](https://flathub.org/apps/com.trougnouf.Cfait)
*   **Arch Linux:** `yay -S cfait` (or `cfait-git`)
*   **Debian/Ubuntu/Mint:** Download `.deb` from [Releases](https://codeberg.org/trougnouf/cfait/releases).
*   **Generic:** Download the pre-compiled `.tar.gz` from [Releases](https://codeberg.org/trougnouf/cfait/releases).

## 🪟 Windows
Download the `.zip` archive from [Releases](https://codeberg.org/trougnouf/cfait/releases). Contains `cfait.exe` (Terminal) and `cfait-gui.exe` (Desktop).

## 🍎 macOS
*   Download pre-compiled binaries provided by Martin Stut on [static.stut.de/cfait-macos/](https://static.stut.de/cfait-macos/)

## ⚙️ Build from Source (Rust)
Requires stable Rust.

**Desktop (TUI & GUI):**
* Run in debug mode (fast compilation, slow runtime):
  * TUI: `cargo run`
  * GUI: `cargo run --bin gui --no-default-features --features gui`
* Create release binaries (slow compilation, fast runtime):
  * `cargo install cfait --features gui --bin cfait --bin cfait-gui --release`

**Android:**
Requires Android NDK and `cargo-ndk`. You might need to set their location as follow:
```
export ANDROID_NDK_HOME=/opt/android-ndk
export ANDROID_NDK_ROOT=/opt/android-ndk
```
Generate the APK:
```bash
cargo ndk -t aarch64-linux-android -o ./android/app/src/main/jniLibs build --release --lib --features mobile --platform 28
cargo run --features mobile --bin uniffi-bindgen generate --library target/aarch64-linux-android/release/libcfait.so --language kotlin --out-dir ./android/app/src/main/java --config uniffi.toml
cd android && ./gradlew assembleRelease
```
Or if you simply want to generate the shared library and build/run from Android studio (e.g. to run in an emulator or directly in your device):
```
cargo ndk -t aarch64-linux-android -t x86_64-linux-android -o ./android/app/src/main/jniLibs build --release --lib --features mobile  --platform 28
cargo run --features mobile --bin uniffi-bindgen generate --library target/debug/deps/libcfait.so --language kotlin --out-dir ./android/app/src/main/java --config uniffi.toml
```
