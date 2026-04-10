# Rebuild notes: Apollo / moonlight-noir compatibility (v1.5.2)

## Why this was needed

The `libmoonlight-common.so.4` shipped in v1.5.1 was built from
`XK9274/moonlight-embedded-miyoo` against `third_party/moonlight-common-c`
commit **d457fbb** (Oct 2023, Sunshine-0.20 era). That build version-gates
encryption with `encryptedControlStream = APP_VERSION_AT_LEAST(7, 1, 431)`,
which is always true against any Sunshine build, and uses a legacy 16-byte
AES-GCM IV with `iv[0] = seq & 0xFF` and zero direction bytes.

Apollo (ClassicOldSong's Sunshine fork) is based on Sunshine 0.22+ and
advertises **`SS_ENC_CONTROL_V2`**. It expects a **12-byte AES-GCM IV** with
direction bytes (`iv[10] = 'C' or 'H'`, `iv[11] = 'C'`) derived from server
feature flags. The Miyoo v1.5.1 client doesn't know that flag exists, so
every control packet ends up with a bad auth tag on one side or the other
and the RTSP → control-stream handshake silently stalls. Closing the server
is the only thing that unwedges the client, which matches the reported
symptom exactly (freeze until server close, then a clean "disconnect").

## Fix

Rebuild `libmoonlight-common.so.4` and `libgamestream.so.4` from the
ClassicOldSong **moonlight-noir** fork of moonlight-common-c and drop them
into `moonlight/lib/`. The existing `bin/moonlight` ELF stays as-is because
nothing in its public `Li*` / `gs_*` symbol surface changed, and the noir
structs were ABI-shimmed (see below) to keep the d457fbb-era layout that
`bin/moonlight` was compiled against.

## Source tree

```
git clone https://github.com/XK9274/moonlight-embedded-miyoo
cd moonlight-embedded-miyoo
git submodule update --init --recursive
cd third_party/moonlight-common-c
git remote add noir https://github.com/ClassicOldSong/moonlight-common-c
git fetch noir
git checkout noir/master       # noir HEAD at the time of v1.5.2 was c999436
git submodule update --init --recursive
```

## Patches applied outside this repo

All patches are against `third_party/moonlight-common-c/src/` on top of
`noir/master` (`c999436`) except the last one which is in `libgamestream/`:

1. **`Limelight.h` — STREAM_CONFIGURATION ABI pad.** Restore two `int`
   placeholders (`miyooAbiPad0`, `miyooAbiPad1`) where the noir fork had
   removed `hevcBitratePercentageMultiplier` and
   `av1BitratePercentageMultiplier`, so that `clientRefreshRateX100`,
   `colorSpace`, `colorRange`, `encryptionFlags`, `remoteInputAesKey` and
   `remoteInputAesIv` land at the same byte offsets the d457fbb-era
   `bin/moonlight` expects.

2. **`Limelight.h` — CONNECTION_LISTENER_CALLBACKS ABI pad.** Drop the
   noir-added `setAdaptiveTriggers` field from the end of the struct. Noir
   grew the struct from 48 to 52 bytes (on 32-bit ARM), which would cause
   `fixupMissingCallbacks()` to read/write past the end of the 48-byte
   `connection_callbacks` global in the shipped `bin/moonlight` binary.
   The Miyoo has no DualSense adaptive triggers anyway.

3. **`ControlStream.c` — drop the adaptive-triggers call site.** Turn the
   `case IDX_DS_ADAPTIVE_TRIGGERS:` dispatch into a silent no-op (no call to
   the removed field). Matches the struct change in (2).

4. **`FakeCallbacks.c` — drop the adaptive-triggers fallback.** Remove the
   `fakeClSetAdaptiveTriggers` function, its slot in `fakeClCallbacks`, and
   the `fixupMissingCallbacks` path that assigns it. Matches (2) and (3).

5. **`libgamestream/client.c` — append `&corever=1` to the `/launch` URL.**
   Call `LiGetLaunchUrlQueryParameters()` and concatenate the returned
   string onto the `gs_start_app` URL. This is the flag that enables
   Sunshine/Apollo to negotiate the encrypted control stream with us.

After those patches, the ABI (struct sizes, field offsets, exported
`Li*`/`gs_*` symbols, `DT_SONAME`) is a byte-for-byte match to d457fbb on
32-bit ARM — verified with a `qemu-arm-static sizeof_probe` against both
header states. The only deliberate behavioural difference is the encryption
path, which is the whole point of the rebuild.

## Cross-compile environment

- `gcc-arm-linux-gnueabihf` 13.3.0 (Ubuntu 24.04 noble).
- Dedicated sysroot at `/opt/miyoo-sysroot` populated with **focal (20.04)**
  armhf packages so we link against glibc 2.31 (matching the Miyoo's
  roughly-2.28 runtime libc) and OpenSSL 1.1.1f (matching the shipped
  `libcrypto.so.1.1` / `libssl.so.1.1`):
  - `libc6_2.31-0ubuntu9.18_armhf.deb`
  - `libc6-dev_2.31-0ubuntu9.18_armhf.deb`
  - `libc-dev-bin_2.31-0ubuntu9.18_armhf.deb`
  - `linux-libc-dev_5.4.0-218.238_armhf.deb`
  - `libssl1.1_1.1.1f-1ubuntu2.24_armhf.deb`
  - `libssl-dev_1.1.1f-1ubuntu2.24_armhf.deb`
  - `libcurl4_7.68.0-1ubuntu2.25_armhf.deb`
  - `libcurl4-openssl-dev_7.68.0-1ubuntu2.25_armhf.deb`
  - `libexpat1_2.2.9-1ubuntu0.8_armhf.deb` + matching `-dev`
  - `libuuid1_2.34-0.1ubuntu9_armhf.deb` + `uuid-dev`
  - `libavahi-common3_0.7-4ubuntu7.3_armhf.deb` + `-dev`
  - `libavahi-client3_0.7-4ubuntu7.3_armhf.deb` + `-dev`
  - Plus a hand-copied
    `opt/miyoo-sysroot/usr/include/openssl/opensslconf.h`
    (flattened from the arm-linux-gnueabihf multiarch path so the 1.1.x
    headers self-include correctly).

- `glibc_compat.c` force-included in every translation unit to pin pthread
  symbols to their pre-2.34 versions via `.symver` directives:
  ```
  .symver pthread_create,           pthread_create@GLIBC_2.4
  .symver pthread_join,             pthread_join@GLIBC_2.4
  .symver pthread_detach,           pthread_detach@GLIBC_2.4
  .symver pthread_attr_setstacksize, pthread_attr_setstacksize@GLIBC_2.4
  .symver pthread_setname_np,       pthread_setname_np@GLIBC_2.12
  ```
  This is needed because Ubuntu noble's cross libc (which `gcc-cross` finds
  before the sysroot for `libc.so.6`) merged libpthread into libc.so.6 and
  bumped the default pthread symbol version to `GLIBC_2.34`. Without the
  shim the resulting `.so` references `pthread_create@GLIBC_2.34` and
  refuses to load on the Miyoo.

- `-D_TIME_BITS=32 -D_FILE_OFFSET_BITS=64` in `CFLAGS` to avoid Ubuntu's
  default time64 transition pulling in `__clock_gettime64@GLIBC_2.34` etc.

- `-static-libgcc` to avoid a new `libgcc_s.so.1` DT_NEEDED entry.

- Compile flags mirror the Miyoo v1.5.1 build:
  `-Os -marm -mtune=cortex-a7 -mfpu=neon-vfpv4 -march=armv7ve+simd
  -mfloat-abi=hard -ffunction-sections -fdata-sections` with
  `-Wl,--gc-sections -Wl,-O1` at link time.

## Build command

```
rm -rf build && mkdir build && cd build
cmake .. \
  -DCMAKE_TOOLCHAIN_FILE=../toolchain.cmake \
  -DCMAKE_BUILD_TYPE=Release
cmake --build . -j
arm-linux-gnueabihf-strip --strip-unneeded \
  libmoonlight-common.so.2.6.1 libgamestream.so.2.6.1
```

A minimal standalone `CMakeLists.txt` that only builds the two libraries
(skipping the full moonlight-embedded tree's Opus/SDL/ffmpeg/libevdev
dependencies) is used for this rebuild — see the session working directory
at `/tmp/build-tree/standalone-build/` during reproduction.

## Verification

- `file libmoonlight-common.so.4` — ELF 32-bit LSB ARM EABI5, hard-float.
- `readelf -d` SONAMEs: `libmoonlight-common.so.4`, `libgamestream.so.4`.
- `readelf -d` NEEDED entries match (or are a subset of) the Miyoo shipped
  libs in `moonlight/lib/`.
- `nm -D --with-symbol-versions` shows glibc tags only at 2.4 / 2.7 / 2.12
  / 2.17 / 2.25 / 2.28, all of which the Miyoo's system libc provides (the
  shipped `libcurl.so.4` references up to GLIBC_2.28).
- `strings libmoonlight-common.so.4 | grep -E 'SS_ENC_CONTROL_V2|encryptionSupported|encryptionRequested|corever|LiGetLaunchUrlQueryParameters|LiSendExecServerCmd'`
  returns the noir-only strings, confirming the fix landed.
- `nm -D` of the built libs still exports every `Li*`/`gs_*` symbol the
  existing `bin/moonlight` ELF imports.
- ARM-side `sizeof` probe (under `qemu-arm-static`) confirms
  `sizeof(STREAM_CONFIGURATION) = 88`, `sizeof(CONNECTION_LISTENER_CALLBACKS)
  = 48`, and every field offset matches the d457fbb reference byte-for-byte.

## Device test

1. Copy this `moonlight/` directory to `/mnt/SDCARD/App/moonlight/` on the
   Miyoo Mini Plus (or just `moonlight/lib/libmoonlight-common.so.4` and
   `moonlight/lib/libgamestream.so.4` if the rest is already installed).
2. Reboot or relaunch MainUI.
3. Launch Moonlight, pair with Apollo if not already paired. The pairing
   flow is unchanged.
4. Pick an app and Stream. The client should reach the
   desktop/game instead of hanging on a black screen.
5. Check Apollo's server log: the RTSP `SETUP`/`PLAY` sequence should be
   followed by `CLIENT CONNECTED` instead of the silent stall.
6. Exit via Select+Menu and confirm the session tears down cleanly.
