# BTAudio4 Enhanced — PS4 Bluetooth Audio (**any** firmware)

Homebrew for a **jailbroken PS4** running GoldHEN. Sends game audio from the console's built-in Bluetooth radio straight to Bluetooth Classic audio devices (headphones, earbuds, speakers, soundbars)—no dongle or PC in the audio path. Output only (no microphone).

> **Stable for daily use** (bugs and rough edges may still exist). Discovers kernel symbols and patch offsets dynamically at runtime instead of using hardcoded firmware tables (verifies unique kernel instruction signatures before patching and aborts cleanly on mismatches). Patches live in RAM only and disappear on reboot. **Tested on firmware v14.02, v14.00, v13.52, v12.50, v12.00, v11.00, and v9.00.** Tested on PS4 Pro (firmware 14.02) and verified working in GTA V and NFS Rivals on JBL Tune 770NC.

## Download

Get the latest release from [GitHub Releases](https://github.com/Pulok-Akibuzzaman/btaudio4Enhanced/releases/latest).

Current release: [**v3.1.2**](https://github.com/Pulok-Akibuzzaman/btaudio4Enhanced/releases/tag/v3.1.2)

- [BTAudio4-3.1.2.pkg](https://github.com/Pulok-Akibuzzaman/btaudio4Enhanced/releases/download/v3.1.2/BTAudio4-3.1.2.pkg) — home-screen app package (recommended)
- [BTAudio4-3.1.2.bin](https://github.com/Pulok-Akibuzzaman/btaudio4Enhanced/releases/download/v3.1.2/BTAudio4-3.1.2.bin) — flat payload for BinLoader
- [BTAudio4-3.1.2.elf](https://github.com/Pulok-Akibuzzaman/btaudio4Enhanced/releases/download/v3.1.2/BTAudio4-3.1.2.elf) — PIE ELF payload for GoldHEN PayLoader / `elfldr`

This release includes the **deferred Bluetooth link widening** fix for speakers that refused every audio send and relinked in a loop, the **version mismatch** URL fix (both described below), and the v3.1.1 **Bluetooth audio stopping after a few seconds** fix. See [CHANGELOG.md](CHANGELOG.md) for the full history.

## Install

Requirements: jailbroken PS4, **GoldHEN** with **FTP (port 2121)** and **BinLoader (port 9090)** enabled.

### Option A: Home-screen app (PKG)

`BTAudio4-3.1.2.pkg` installs **BTAudio4** (`BTAD00001`) and bundles the payload.

1. Download `BTAudio4-3.1.2.pkg` from the [v3.1.2 release](https://github.com/Pulok-Akibuzzaman/btaudio4Enhanced/releases/tag/v3.1.2) and copy it to `/data/pkg/BTAudio4-3.1.2.pkg` via FTP (or install from USB).
2. On the PS4, open **GoldHEN → Debug Settings → Package Installer** and install the PKG. If asked whether you want to continue installing, select **Yes**.
3. Ensure **BinLoader (port 9090)** is enabled, then launch **Bluetooth Audio** from the home screen.

On launch, the app checks the running payload via `GET /api/version` and replaces a different release with its bundled payload. The swap briefly stops Bluetooth audio and requires an available BinLoader slot. To update the payload GoldHEN loads at boot, use the AutoRun install below.

The payload checks GitHub for release metadata at startup and every minute, and sends a PS4 notification when it detects a newer release. The app reads the metadata from the payload and checks GitHub itself only if the payload is unreachable. Press **R2** in the app when a package is available, then install it through GoldHEN Package Installer.

### Option B: Payload only

Send the flat payload directly from your PC (do not open a bare connection to port 9090, as BinLoader only accepts one payload per jailbreak):

```powershell
python tools/deploy/payload.py build/BTAudio4-3.1.2.bin --host <PS4_IP> --connect
```

Optional GoldHEN AutoRun install:

```powershell
python tools/deploy/autorun.py --host <PS4_IP> --payload build/BTAudio4-3.1.2.bin
python tools/deploy/autorun.py --host <PS4_IP> --disable-autorun   # undo
```

## Usage

Put your audio device in pairing mode, then pair and connect using either:
- **Home-screen app:** `Triangle` scan/disconnect, `D-pad` select, `X` connect/start service, `Square` toggle TV sound, `L2` unload/start payload, `Circle` close app (service stays running).
- **Web UI:** `http://<PS4_IP>:8097/` from any browser on your local network (no authentication—use on a trusted network only).

**Tips:**
- If a device connects with no sound, try reconnecting or toggling **Joint Stereo** off per device in the web UI.
- If a pair won't appear in scans, remove it in **Settings → Devices → Bluetooth Devices** first, then put it back in pairing mode.
- Runtime state and logs live in `/data/bta_audio/` (check `/data/bta_audio/app.log` if the service fails to start).

## Fix: Bluetooth audio refused / relink loop and version mismatch (v3.1.2)

**Symptoms.** On some Bluetooth speakers (including GTS-1468 / `BT SPEAKER`), the app announced the device as connected and then showed "The PS4 stopped accepting audio for BT SPEAKER. Reconnecting..." and retried in 3 seconds. The app/web UI also showed a **Version mismatch** notice.

**Root cause (refusal/relink).** In `src/payload/worker.c`, the link-widening pass (`bt_prepare_diag`: HCI packet-type/policy `0x40f`/`0x3c18`, LPS, role switch) ran in connection phase 1 immediately after the link came up, before the A2DP stream had opened. Some controllers/devices never open the stream after that pre-stream 3-slot widening; every audio send (`0x80206216`) then returns `0` (refused). After 4 seconds of continuous refusal the worker runs `relink()`, drops the link, reconnects, applies the same premature widening, and repeats.

**Root cause (version mismatch).** Release checks and download links in `src/common/version_check.h` and `src/payload/web.html` still pointed at the upstream `alexutzusoft/btaudio4` repository, whose latest release (v3.1.0) is older than this fork's v3.1.1. The app consequently classified the newer local version as `BTA_UPD_MISMATCH` and displayed **Version mismatch**.

**Fix.**
- Connection phase 1 now only waits for the link and starts the audio path on a plain link; it logs `bt_prepare: stage=deferred`.
- Once the sender reports accepted packets for 2 seconds (`flow_at` + `WIDEN_DELAY_US`, exposed as `widened` in `/api/status`), the housekeeping worker performs the one-time widening/LPS/role-switch pass (`bt_prepare: stage=after_flow`) on the open stream. It still respects `/data/bta_audio/no_widen` and reports skipped/no-widen results in the log/status. No delays, busy loops, or extra reconnect loops were added; the existing refusal/relink logic is unchanged.
- Release checks (`BTA_GITHUB_LATEST_URL`, redirect/asset URL prefixes, and the web UI download link) now point at `Pulok-Akibuzzaman/btaudio4Enhanced`, so the app/web UI compare against this fork's own releases instead of upstream's older v3.1.0 and no longer show a false **Version mismatch**.

**Verification performed.** Fresh payload `.bin`/`.elf` and PKG were built from the modified source with `tools/build/payload.ps1` and `tools/build/pkg.ps1`; the PKG passed `PkgTool.Core.exe pkg_validate` (Title ID `BTAD00001`, content ID `IV0000-BTAD00001_00-BTAUDIO000000001`, title `BTAudio4` unchanged). The web UI inline script was syntax-checked with Node. **Physical PS4 + GTS-1468 speaker testing is still unverified** (no console/speaker hardware available here); confirm the `bt_prepare: stage=deferred` -> accepted audio -> `bt_prepare: stage=after_flow` sequence in `/data/bta_audio/worker.log` on hardware.

| File | Size (bytes) | SHA-256 |
|---|---:|---|
| `build/BTAudio4-3.1.2.bin` | 246,433 | `3319DBC36CA91FB65BF38AD0A909C5E9C53B52CC27D8A409173377D6A8663E0E` |
| `build/BTAudio4-3.1.2.elf` | 263,944 | `7BCBC81D880CE45C70EC17538C8E78F3FF968DACAC629F7E6C23FD38F63CA030` |
| `build/BTAudio4-3.1.2.pkg` | 6,619,136 | `E525335728F9F048682C494D2FFE4B2F0325B4114FB67B91BE41967866390C5D` |

## Fix: Bluetooth audio stopping after a few seconds (v3.1.1)

**Symptom.** Audio plays for a few seconds after connecting a Bluetooth speaker/headphones, then goes silent even though the device stays connected and the app still shows streaming with no error.

**Root cause.** When the default **Mute TV while connected** preference is active, the payload waits 2 seconds (`PRIME_US`) for the PS4 audio mix to start filling `/shm_acap.full`, then sends the HDMI mute ioctl (`0xc0048d05`) to `/dev/hdmi`. On affected consoles/firmwares that hardware mute also stops the system audio mix feeding `/shm_acap.full`. The Bluetooth link remains up and the sender waits for capture data, but the capture ring stops advancing, so no further A2DP packets are sent. Nothing in the old stream-health path treated a muted, stalled capture ring as a fault, so playback never recovered.

**Fix.**
- After HDMI is muted, the worker watches the `/shm_acap.full` write position. If it stays frozen for 250 ms while streaming, the worker immediately unmutes HDMI, keeps the capture ring alive, logs `WARN hdmi_mute_blocks_capture`, and tells the user that TV sound stays on because muting stops Bluetooth audio.
- A 1-second verification checks that capture actually advances after unmuting. Only when that is confirmed is the preference persisted to `/data/bta_audio/mute_blocks_capture`; later connections on that console skip the unsafe mute automatically. If capture was merely idle, the workaround is not persisted.
- TV mute still works normally on consoles where HDMI mute does not stop capture. The web status now reports `hdmi_mute_blocked` and the web/app UI shows the real effective TV-mute state.
- Added stream diagnostics without hot-path spam: `hdmi_mute`, `hdmi_mute_ok`, `WARN hdmi_mute_blocks_capture`, `hdmi_mute_block_confirmed`/`unconfirmed`, and `audio_recovered` log entries plus `mute_blocked` in start/status output. No new dependencies, relink loops, or artificial delays were added; existing buffer, sender-thread, relink, and firmware paths are unchanged.

**Verification performed.** Fresh payload `.bin`/`.elf` and PKG were built from the modified source with the project scripts (`payload.ps1`, `pkg.ps1`) and the PKG passed `PkgTool.Core.exe pkg_validate` (Title ID `BTAD00001`, content ID `IV0000-BTAD00001_00-BTAUDIO000000001`, title `BTAudio4` unchanged). The web UI inline script passed a Node syntax check. No PS4 hardware was available.

| File | Size (bytes) | SHA-256 |
|---|---:|---|
| `build/BTAudio4-3.1.1.bin` | 246,433 | `7DEF3125BB11931455C9772474290823C92DA185D50A4A0A0AB92130452DB5F2` |
| `build/BTAudio4-3.1.1.elf` | 263,944 | `F35F3ECEC8B463018FE2BB23410AACD8C3E83A7C027A9268743EA29F84594974` |
| `build/BTAudio4-3.1.1.pkg` | 6,619,136 | `3B64406ED252A5FDF51BDE62B95A6D1E2CB21E0FDF0590C5687726DD6FB588BC` |

**Limitations.** Real-console playback with a GTS-1468 Bluetooth speaker could not be exercised in this build environment (no PS4 hardware available). The fix targets the HDMI-mute capture stall described above; if a specific firmware instead keeps the capture ring advancing while delivering only silence after mute, that case is not auto-detected and users can enable **Keep TV sound on** to avoid it. The per-console workaround is persisted in `/data/bta_audio/mute_blocks_capture`; delete that file over FTP after a firmware change if you want the payload to probe TV mute again. Verify on hardware with a 30+ second playback session and TV mute toggled on/off before treating the issue as closed.

## Reporting issues

If you run into a problem, open a ticket on [GitHub Issues](https://github.com/Pulok-Akibuzzaman/btaudio4Enhanced/issues). Describe your issue, include your PS4 model/firmware, the Bluetooth device name/model (for example GTS-1468), and your user ID (**UID**) from the top right of BTAudio4. Attach `/data/bta_audio/app.log` and `/data/bta_audio/worker.log` if you can reach them over FTP.

## Test update responses from a PC

Create an empty file at `/data/bta_audio/enable_update_test` on the PS4 over FTP. The payload accepts test requests from the LAN while that file exists. Replace `192.168.1.50` with your PS4's IP address.

Save a GitHub-shaped response as `release.json`. This example simulates a release without a package.

```json
{"tag_name":"v99.0.0","assets":[]}
```

```powershell
$url = 'http://192.168.1.50:8097/api/test/update'
curl.exe -H 'X-BTA-Control: 1' $url
curl.exe -H 'X-BTA-Control: 1' -H 'Content-Type: application/json' --data-binary '@release.json' $url
```

To test **R2**, include a package asset with `name`, `size` in bytes, and a real BTAudio4 GitHub asset `url` or `browser_download_url`. The app uses its normal download flow and downloads that asset. Use a distinct version tag for each notification test because the payload shows each version only once per run.

Set `X-BTA-Upstream-Status` on a POST with an empty body to simulate `404` (no release), `403` or `429` (API refusal or rate limit), any `5xx`, or `timeout` (five seconds).

```powershell
curl.exe -X POST -H 'X-BTA-Control: 1' -H 'X-BTA-Upstream-Status: timeout' $url
curl.exe -X POST -H 'X-BTA-Control: 1' "$url/reset"
```

Changes take effect on the next scheduled release check. A fixture persists across restarts until you reset it. GET reports the configured upstream status, the last check result, and the time until the next check. Read `/api/update` to see the metadata the app receives. Delete the enable file to disable the test endpoint and return to GitHub on the next check.

## Announcements

Server announcements appear in the PS4 app and the web UI. The payload also shows a PS4 system notification once per undismissed announcement ID per payload run when the PS4 app is in the background or closed. Close unlocks after three seconds. In the PS4 app, scroll longer messages with D-pad Up and Down and press **X** to close. A dismissal is shared by both interfaces on that console and persists across restarts. Each new announcement needs a new ID. See [server/README.md](server/README.md#publishing-an-announcement) for publishing and clearing announcements.

### Test announcements from a PC

Create an empty file at `/data/bta_audio/enable_announcement_test` on the PS4 over FTP. Save a UTF-8 `announcement.json` file with a unique test ID. The title and body are plain text, and the body can contain line breaks.

```json
{"id":"preview-1","title":"Service announcement","body":"This is a preview.\n\nAdd more lines to test scrolling."}
```

```powershell
$url = 'http://192.168.1.50:8097/api/test/announcement'
curl.exe -H 'X-BTA-Control: 1' -H 'Content-Type: application/json' --data-binary '@announcement.json' $url
curl.exe -H 'X-BTA-Control: 1' $url
curl.exe -X POST -H 'X-BTA-Control: 1' "$url/reset"
```

Replace `192.168.1.50` with your PS4's IP address. The payload checks at startup and every minute. GET reports the configured status, the last check result, and the time until the next check. For error previews, POST an empty body with `X-BTA-Upstream-Status` set to `404` for no announcement, `403`, `429`, a `5xx` code, or `timeout`. Reset or delete the enable file to return to the live server on the next check. Use a new test ID to preview a dismissed message again.

## Privacy

To help diagnose Bluetooth, kernel-offset, and audio-stuttering issues across different PS4 firmwares and audio devices, the BTAudio4 payload automatically sends runtime diagnostic logs to `http://bta.alexutzu.pro` (overrideable via `/data/bta_audio/diag_url` or `/data/bta_audio/diag_url.txt`).

- **What is sent:** a randomly generated anonymous `client_id` (`/data/bta_audio/client_id`), a per-run `session_id`, BTAudio4 version, PS4 system firmware version, kernel offset/patch diagnostics, selected Bluetooth audio device name/MAC, and connection/stream health counters (plus the connecting IP seen by the server). No PSN account info, game data, or audio is ever captured or sent.
- **How it is used:** Logs are stored privately with no public read endpoints and are used **strictly for debugging and fixing BTAudio4**—nothing else.

## Files

| Path | Description |
|---|---|
| `BTAudio4-3.1.2.pkg` | Release home-screen PKG (bundles `BTA-Audio.elf`); built locally to `build/` |
| `BTAudio4-3.1.2.elf` | Release PIE ELF payload (GoldHEN PayLoader / `elfldr`); built locally to `build/` |
| `BTAudio4-3.1.2.bin` | Release flat payload (raw binary loaders); built locally to `build/` |
| `src/app/` | OpenOrbis home-screen app source and PC UI harness |
| `src/assets/` | Asset generator (`generate.py`) and font/SVG sources (`art/`) |
| `src/common/` | Shared C headers (protocol, version, UID, announcements) |
| `src/payload/` | Payload source (launcher, A2DP worker, diagnostic reporter, web UI, and `kernel/` helpers) |
| `server/` | Plain-HTTP Go backend server (console UIDs, diagnostic log ingestion, and announcements; private disk storage, no public read endpoints) |
| `tools/build/` | Build scripts for the payload `.bin` and home-screen `.pkg` |
| `tools/deploy/` | FTP install, GoldHEN AutoRun, and RAM payload deploy scripts |

## Build from source

Requires Python 3.10 or newer (`pillow` and `resvg-py==0.5.0`), LLVM (`clang` / `ld.lld`), and the OpenOrbis PS4 toolchain (on Windows: `..\toolchain\llvm\bin` and `..\toolchain\OpenOrbis\PS4Toolchain` plus .NET for `PkgTool.Core`; on Linux: system `clang`/`ld.lld` or `../toolchain`, plus `OO_PS4_TOOLCHAIN` or `/opt/openorbis/OpenOrbis/PS4Toolchain` with OpenSSL 1.1 for `PkgTool.Core`):

```powershell
# Windows
python -m pip install pillow resvg-py==0.5.0
powershell -ExecutionPolicy Bypass -File tools/build/payload.ps1      # builds build/BTAudio4-3.1.2.bin and .elf
powershell -ExecutionPolicy Bypass -File tools/build/pkg.ps1          # builds build/BTAudio4-3.1.2.pkg
```

```bash
# Linux
python3 -m pip install pillow resvg-py==0.5.0
./tools/build/payload.sh                                              # builds build/BTAudio4-3.1.2.bin and .elf
./tools/build/pkg.sh                                                  # builds build/BTAudio4-3.1.2.pkg
```

## Credits & Licenses

- Maintained in [Pulok-Akibuzzaman/btaudio4Enhanced](https://github.com/Pulok-Akibuzzaman/btaudio4Enhanced).
- Built independently on the foundation of [XB-01/ps4-bt-audio](https://github.com/XB-01/ps4-bt-audio) by [XB-01](https://github.com/XB-01), with BTAudio4 enhancements by the original BTAudio4 authors and contributors.
- u/YoxScorpion for testing with QCY H3 headphones and reporting audio latency and DVD TV mute issues.
- u/Party-Chance-4125 for testing multiple Bluetooth audio devices and reporting audio dropouts in games.
- Font assets: Inter (`src/assets/art/Inter-OFL.txt`).
- AutoRun entry format: documented in [orbisRPC](https://github.com/SirHumza/orbisRPC/tree/main/installer).
- Requires [GoldHEN](https://github.com/GoldHEN/GoldHEN) (not included).
- The PKG bundles OpenOrbis sample modules (`libc.prx`, `libSceFios2.prx`, `right.sprx`) from [OpenOrbis-PS4-Toolchain](https://github.com/OpenOrbis/OpenOrbis-PS4-Toolchain).
- Project code is released under the [MIT License](LICENSE).
