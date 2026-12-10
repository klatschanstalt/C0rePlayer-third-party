# C0rePlayer LGPL-Quellen

[English](README.en.md)

Windows und Android enthalten in beiden Releases dieselben nativen Bibliotheken. Die Buildinfos, ursprünglichen Quellen, Skripte und Lizenztexte liegen unter `windows/` und `android/`. `SHA256SUMS` erfasst alle Dateien im Archiv außer sich selbst. Führe im ausgepackten Archiv `sha256sum -c SHA256SUMS` aus. Die Drittkomponenten behalten ihre jeweiligen Lizenzen, darunter LGPL-2.1-or-later für FFmpeg und den hier ausgelieferten libmpv-Build.

Für die beiliegenden Build- und Austauschskripte gilt die MIT-Lizenz in `LICENSE-build-tools.txt` im Archiv.

## Downloads

- [v2.20.4 – Quellarchiv und SHA-256-Prüfsummen](https://github.com/klatschanstalt/C0rePlayer-third-party/releases/tag/sources-v2.20.4)
- [v2.20.5 – Verweis auf dasselbe Quellarchiv](https://github.com/klatschanstalt/C0rePlayer-third-party/releases/tag/sources-v2.20.5)

Prüfe vor dem Entpacken den Download mit `sha256sum -c SHA256SUMS`. Das Quellangebot gilt für mindestens drei Jahre ab Veröffentlichung und solange die jeweiligen Binärpakete vertrieben werden. Die Quellen-Releases sind dauerhaft angelegt und von der Löschroutine für Produkt-Releases ausgenommen.

## Windows (x86-64)

Öffne eine MSYS2-UCRT64-Shell auf Windows. Installiere die Werkzeuge und anschließend die beiliegenden UCRT64-Pakete in einem separaten MSYS2-Setup.

```sh
cd windows
pacman -S --needed zip unzip diffutils make patch pacman-contrib \
  mingw-w64-ucrt-x86_64-{binutils,pkgconf,nasm,ntldd}
pacman -U ucrt64/*.pkg.tar.zst
bash build-libmpv-windows-lgpl.sh
```

Das Skript baut FFmpeg statisch und installiert die Archive (`.a`), Header und `pkg-config`-Dateien unter `libmpv-build-work/prefix`. Meson linkt diese mit den mpv-Objekten und den UCRT64-Linkbibliotheken in `libmpv-2.dll`. Für Änderungen bearbeite `libmpv-build-work/ffmpeg` oder `libmpv-build-work/mpv` und starte dasselbe Skript erneut. Der ausführliche Linkaufruf steht danach in `libmpv-build-work/mpv-link.log`. Die originalen Parameter und Paketversionen stehen in `BUILDINFO.txt`. Die mitgelieferten `sources/*.src.tar.zst` enthalten die UCRT64-Abhängigkeitsquellen, MSYS2-Rezepte und deren Patches. Die MSYS2-Pakete liefern außerdem die verwendbaren statischen und Importbibliotheken. mpv und FFmpeg selbst wurden ohne Quellpatches gebaut.

Beende C0rePlayer. Sichere `app/resources/libmpv-2.dll` relativ zur EXE im entpackten portablen Paket bzw. im Installationsordner. Entnimm dem neuen ZIP in `out/` die DLL und ersetze die gesicherte Datei am ursprünglichen Pfad. Wenn der Neubau zusätzliche oder neu gebaute Laufzeit-DLLs benötigt, kopiere auch diese nach `app/resources/`. Starte die App und prüfe die Wiedergabe. Die Ersatz-DLL muss weiterhin die libmpv-Client-API für diese Anwendung und die x86-64-Architektur bereitstellen. Auf Linux übernimmt die Distribution libmpv.

## Android

Verwende Linux x86-64, JDK 21, Android SDK Platform 36 und die Android SDK Build Tools 35.0.0 für die APK-Werkzeuge. FFmpeg wird mit NDK 26.1.10909125 (r26b) für API-Level 21 kompiliert. Media3/AGP baut die JNI-Bibliothek mit NDK 28.2.13676358. Installiere beide NDKs und CMake 3.22.1 im SDK. Der Gradle Wrapper im Media3-Archiv verwendet Gradle 9.1.0, das Projekt AGP 9.0.1.

```sh
cd android
NDK_PATH="$ANDROID_HOME/ndk/26.1.10909125" bash build-ffmpeg-extension.sh
```

Das Skript verwendet alle vier ABIs (`arm64-v8a`, `armeabi-v7a`, `x86`, `x86_64`) und die in `BUILD-INFO.txt` dokumentierten Decoder. Es baut `libavutil.a`, `libswresample.a` und `libavcodec.a`. Die originale `CMakeLists.txt` linkt diese mit `ffmpeg_jni.cc` zu `libffmpegJNI.so`. Für diese Releases gab es keine zusätzlichen CMake-Patches. Ändere die entpackten Quellen unter `ffmpeg-build-work/` und starte das Skript für einen erneuten Link. Das neue AAR liegt unter `ffmpeg-build-out/`.

Verwende eine Kopie der APK, die du ursprünglich erhalten hast. Das Skript ersetzt ausschließlich die vier `lib/<ABI>/libffmpegJNI.so`-Einträge und entfernt die ältere Signatur. Richte die APK aus und signiere sie mit deinem eigenen Schlüssel. Bewahre ihn für spätere Aktualisierungen deiner Fassung auf.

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

Android akzeptiert eine andere Signatur nicht als Update. Exportiere die App-Daten, bevor du die offizielle Fassung deinstallierst, oder verwende ein separates Gerät, auf dem diese Paket-ID noch nicht installiert ist. Die Deinstallation löscht die lokalen App-Daten. Stelle nach der Installation die exportierten Daten wieder her und prüfe die FFmpeg-Anzeige unter den Wiedergabediagnosen sowie die Tonwiedergabe mit einem der aufgeführten Decoder. Eine spätere Fassung mit demselben eigenen Schlüssel kannst du mit `adb install -r` installieren.
