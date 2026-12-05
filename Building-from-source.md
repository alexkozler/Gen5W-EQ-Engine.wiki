The build runs on Linux x86_64, on Windows with WSL, or in Docker. It was built and tested on Ubuntu
24.04 with OpenJDK 21.

**With Docker** (Windows or macOS): `tools/build-env/Dockerfile` has everything except the NDK.
Keep the NDK in a Docker volume:

```sh
docker build -t eqengine-build tools/build-env
docker volume create eqengine-ndk
docker run --rm -v eqengine-ndk:/opt/ndk eqengine-build sh -c 'cd /opt/ndk && curl -sSLO https://dl.google.com/android/repository/android-ndk-r25c-linux.zip && echo "53af80a1cce9144025b81c78c8cd556bff42bd0e  android-ndk-r25c-linux.zip" | sha1sum -c - && unzip -q android-ndk-r25c-linux.zip && rm android-ndk-r25c-linux.zip'
docker run --rm -v "$PWD:/src" -v eqengine-ndk:/opt/ndk eqengine-build sh build.sh
```

The checksum is Google's published SHA-1 for that file. Run the tests below the same way, with
`bash -c '...'` after `eqengine-build`.

**What it needs:**
- The Android NDK r25c for Linux (`NDK=`, default `~/ndk/android-ndk-r25c`) and a JDK (`javac`,
  `keytool`).
- python3 with numpy, unicorn and Pillow; gcc with AddressSanitizer; zip, unzip, git, dash and
  mksh.
- `devtools/` (not in git): aapt2 8.13.2, `android-4.1.1.4.jar`, r8 8.13.25 and apksig 8.13.2.
- `car-files/` (not in git): `framework-res.apk`, `audio_effects.conf`, `audio_policy.conf` and
  `audio.primary.tcc803x.so`, copied from your own head unit. They are the car maker's files: never
  commit or publish them. The app is linked against the car's `framework-res.apk`, and the tests
  use the others.
- `keys/eqengine.keystore` (not in git): the app's signing key. `build.sh` stops if it is missing.
  `EQE_NEW_KEY=1` makes a new one, but an app signed with a new key cannot update one signed with
  another.

`EQE_TOOLS` and `EQE_CAR` can point to `devtools/` and `car-files/` elsewhere. The zips are named
with the version from `pkg/NEMESIS.data`; the build stops if any other file says otherwise. Besides
the two stick zips it writes `eqengine-<version>.zip`, the package on its own (the file for the
NEMESIS Package Store, the same bytes as `packages/eqengine.zip` on the install stick). The zips
are reproducible: every file gets one fixed time (`SOURCE_DATE_EPOCH`, or 2020-01-01 UTC), its mode
is set by the build and the files go in a sorted order, so the same source always gives the same
package.

```sh
sh build.sh                                   # native code, app, package and the zips
for s in dash bash mksh; do bash tests/boot/run.sh $s; bash tests/act/run.sh $s; bash tests/install/run.sh $s; done
bash vhq/host/run.sh 40 9                     # converter tables against Android's converter code, and Android's stock linear converter
gcc -O1 -g -fsanitize=address,undefined -fno-sanitize-recover=undefined -I tests -I native \
    -o tests/host_test tests/host_test.c -lm -ldl -lpthread && ./tests/host_test   # after vhq/host
sh native/cpwtest/run.sh                      # EQ on CarPlay against stand-ins of the CarPlay libraries
python3 native/cpwtest/exports_test.py native/out/eqe_cpwatch.so \
    $NDK/toolchains/llvm/prebuilt/linux-x86_64/bin/llvm-readelf
sh native/drvtest/run.sh                      # driver watch against a stand-in driver
bash tests/shot/run.sh                        # eqe_shot (Screenshot to USB) against a stand-in kernel
bash tests/lab/run.sh                         # eqe_lab: link rates, Android's settings, symbol tables
python3 native/drvtest/tramp_test.py native/out/eqe_drvwatch.so \
    $NDK/toolchains/llvm/prebuilt/linux-x86_64/bin/llvm-readelf native/drvwatch_exports.txt
python3 tests/meta/check_meta.py pkg/NEMESIS.data
python3 tests/lang/check_lang.py .            # the app's texts in every language
```

**Shell scripts** run on the head unit's `/system/bin/sh` (mksh) with toolbox only, so they use
shell builtins rather than printf, grep, sed, awk, head or tail. The tests run them under dash,
bash and mksh, with printf missing as on the car.

## Repository layout

The paths are from the repository's top level.

| Path | What |
|---|---|
| `native/eqengine.c` | the audio filter, loaded by Android's audio server (and, without its audio-effect parts, by EQ on CarPlay) |
| `native/cpwatch.c`, `native/cpeq.h` | EQ on CarPlay: the library laid over the CarPlay app's JNI library, and the files it shares with the app |
| `vhq/` | EQ Engine's converter tables: the design script, the generated tables and their tests, and the measurement of Android's stock linear converter |
| `native/eqe_lab.c` | root helper: the links' real rate, Android's run-time settings, symbol tables for the report, EQ on CarPlay's check before use |
| `native/eqe_shot.c` | Screenshot to USB from the display's own write-back, on the kernel builds it was tested on (else screencap) |
| `native/drvwatch.c`, `native/gen_tramp.py` | a driver watch for troubleshooting (not in the app's screens since 0.7.5) |
| `native/aosp44/`, `third_party/aosp-af/` | Android 4.4.2 headers and audio code, for building and testing |
| `pkg/` | the NEMESIS package: `NEMESIS.data`, its icon (`favicon.png`), the boot step (`bin/boot.sh`), the app's root actions and the 48 kHz keeper (`bin/act.sh`), install scripts, and the effects list overlay |
| `app/` | the Android app (Java, no Gradle), and `Hold.java`, the 48 kHz switch's helper |
| `app/res/` | the app's texts: `values/` in English, `values-ko/`, `values-fr/` and `values-es/` (`strings.xml` and `strings_ui.xml`: what the screens say; `said.xml`: what the scripts and the engine say, matched whole). A language is added with a folder of its own, an entry in `CODES` and `NAMES` in `L.java`, and one in `LANGS` in `tests/lang/check_lang.py` |
| `rescue/` | the rescue stick |
| `stick/README-EQENGINE.txt` | the README that goes on the install stick |
| `tests/`, `native/cpwtest/`, `native/drvtest/` | boot step, actions, install and uninstall scripts, filter, EQ on CarPlay, screenshots, effects-list parsing, package metadata and language tests (`tests/lang/check_lang.py`, run by the build: every language has every text and the same placeholders, and no text is left in the code) |
| `tools/` | the signing helper, the package icon's generator (`tools/icon/`), the Loudness presets' calculation (`tools/loudness/`), and the Docker build environment |
| `images/` | screenshots for the README and the wiki (`position.png`, `loudness.png` and `settings.png`: pages drawn on real screenshots in the car's own letters; the others are 0.7.4 screenshots with the rail redrawn, and Expert's Width row drawn as 0.8.6 has it) |
