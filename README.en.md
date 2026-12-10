# C0rePlayer LGPL sources

[Deutsch](README.md)

Both releases contain the same native libraries on Windows and Android. See `windows/` and `android/` for the build information, original sources, scripts, and license texts. `SHA256SUMS` covers every file in the bundle except itself. Run `sha256sum -c SHA256SUMS` after extracting the archive. Third-party components retain their own licenses, including LGPL-2.1-or-later for FFmpeg and the distributed libmpv build.

The accompanying build and replacement scripts are distributed under the MIT license in `LICENSE-build-tools.txt` in the archive.

## Downloads

- [v2.20.4 – source bundle and SHA-256 checksums](https://github.com/klatschanstalt/C0rePlayer-third-party/releases/tag/sources-v2.20.4)
- [v2.20.5 – link to the same source bundle](https://github.com/klatschanstalt/C0rePlayer-third-party/releases/tag/sources-v2.20.5)

Verify the downloaded archive with `sha256sum -c SHA256SUMS` before extracting it. The source offer lasts at least three years after release and for as long as the corresponding binaries are distributed. Source releases are kept indefinitely and are outside the product release retention policy.

## Windows (x86-64)

Open an MSYS2 UCRT64 shell on Windows. Use a separate MSYS2 installation to install the tools and the bundled UCRT64 packages.

```sh
cd windows
pacman -S --needed zip unzip diffutils make patch pacman-contrib \
  mingw-w64-ucrt-x86_64-{binutils,pkgconf,nasm,ntldd}
pacman -U ucrt64/*.pkg.tar.zst
bash build-libmpv-windows-lgpl.sh
```

The script builds static FFmpeg and installs its archives (`.a`), headers, and `pkg-config` files under `libmpv-build-work/prefix`. Meson links these inputs with the mpv object files and UCRT64 link libraries into `libmpv-2.dll`. Edit `libmpv-build-work/ffmpeg` or `libmpv-build-work/mpv` and rerun the same script to relink. `libmpv-build-work/mpv-link.log` records the resulting link command. `BUILDINFO.txt` records the original parameters and package versions. The bundled `sources/*.src.tar.zst` contain the UCRT64 dependency sources, MSYS2 recipes, and patches. The MSYS2 packages also supply the static and import libraries. The mpv and FFmpeg sources were used without patches.

Exit C0rePlayer. Back up `app/resources/libmpv-2.dll` relative to the EXE in the extracted portable ZIP or installation folder. Replace the original file with the DLL from the new ZIP under `out/`. If the rebuild needs new or rebuilt runtime DLLs, copy them into `app/resources/` as well. Restart the app and check playback. The replacement DLL must support the app's libmpv client API and x86-64. On Linux, libmpv is supplied by the distribution.

## Android

Use Linux x86-64, JDK 21, Android SDK Platform 36, and Android SDK Build Tools 35.0.0 for the APK tools. FFmpeg is compiled for API level 21 using NDK 26.1.10909125 (r26b). Media3/AGP builds the JNI library with NDK 28.2.13676358. Install both NDKs and CMake 3.22.1 in the SDK. The Media3 archive pins Gradle 9.1.0 in its wrapper and uses AGP 9.0.1.

```sh
cd android
NDK_PATH="$ANDROID_HOME/ndk/26.1.10909125" bash build-ffmpeg-extension.sh
```

The script builds all four ABIs (`arm64-v8a`, `armeabi-v7a`, `x86`, `x86_64`) and the audio decoders documented in `BUILD-INFO.txt`. It builds `libavutil.a`, `libswresample.a`, and `libavcodec.a`. The original `CMakeLists.txt` links them with `ffmpeg_jni.cc` to form `libffmpegJNI.so`. These releases used the upstream CMake file without extra patches. Edit the extracted sources under `ffmpeg-build-work/` and rerun the script to relink. The rebuilt AAR is in `ffmpeg-build-out/`.

Work from a copy of the APK you received. The script replaces the four `lib/<ABI>/libffmpegJNI.so` entries and drops the original APK signature. Align the resulting APK and sign it with your own key. Keep that key to update your custom installation later.

```sh
TOOLS="$ANDROID_HOME/build-tools/35.0.0"
python3 replace-ffmpeg.py C0rePlayer-android.apk \
  ffmpeg-build-out/media3-decoder-ffmpeg-1.11.1.aar unsigned.apk
"$TOOLS/zipalign" -P 16 -v 4 unsigned.apk aligned.apk
keytool -genkeypair -keystore own-release.p12 -alias c0re-local -keyalg RSA -keysize 3072 -validity 3650
"$TOOLS/apksigner" sign --ks own-release.p12 --ks-key-alias c0re-local --out C0rePlayer-local.apk aligned.apk
"$TOOLS/apksigner" verify --verbose C0rePlayer-local.apk
"$TOOLS/zipalign" -c -P 16 -v 4 C0rePlayer-local.apk
adb install C0rePlayer-local.apk
```

Android requires a matching signature for updates. Export your app data before uninstalling the official build, or use another device without this package installed. Uninstalling deletes local app data. After installation, restore the export, check the FFmpeg status in playback diagnostics, and play audio using one of the listed decoders. Use `adb install -r` for later updates signed with your own key.
