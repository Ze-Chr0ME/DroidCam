<p align="center"><img src="assets/icon.png" width="88" alt="CameraBridge icon"></p>

# CameraBridge

Use your Android phone as a Windows webcam over Wi-Fi. Scan the pairing code,
then choose **CameraBridge** as the camera in Discord, Zoom, or another video app.

Video stays on your local network and travels over TLS with certificate pinning.
There is no audio stream or recording; use your PC microphone for sound.

## Screenshots

**Pairing** — scan the QR code from the phone app to connect.

![Windows receiver on the Pair phone tab, waiting for a phone to connect](docs/screenshots/windows-pairing.png)

**Camera settings** — resolution, lens, frame rate, bitrate, mirroring, and preview controls.

![Windows receiver on the Settings tab, showing camera and preview controls](docs/screenshots/windows-settings.png)

Captured from the Windows app using a temporary pairing profile. No phone was
connected during these captures; the QR code belongs to the discarded profile.

## What you need

- A 64-bit Windows PC, with administrator access for the initial webcam and firewall setup.
- An ARM64 Android phone running Android 8.0 or later.
- Both devices on the same local network, with permission to reach each other.
  Guest Wi-Fi with client isolation will prevent a connection.

## Set up

Build the apps using the commands below. The generated packages live in `dist/`
and are not tracked in this repository.

1. Extract `CameraBridge-Windows-Rust.zip` and open `CameraBridge.exe` inside
   `CameraBridge-Rust`. Keep the `third_party` folder beside the executable.
2. Click **Set up Windows webcam** and approve the administrator prompt.
   Restart your video app after this first setup.
3. Install `CameraBridge-Android.apk` on your phone and allow camera access.
4. On the PC, open **Pair phone**. On the phone, tap **Scan PC pairing code**
   and scan the QR code. You can also copy and paste the pairing text.
5. Choose **CameraBridge** as the camera in your video app.

After building locally, you can also run
`dist/CameraBridge-Rust/CameraBridge.exe` directly.

If the PC displays the wrong network address, enter its LAN IPv4 address and
click **Update** before scanning. Keep pairing codes private: they grant access
to control the phone camera.

## Camera controls

The Windows app controls capture with **Start camera** and **Stop camera**.
In **Settings**, choose the rear or front lens, 360p/540p/720p resolution,
15/20/24/30 fps, and a bitrate from 1–8 Mb/s, then click **Apply changes**.
Horizontal and vertical mirroring, steady frame rate, and phone preview are
also available. You can lower the PC preview frame rate or turn it off.

Sharing continues when you switch phone apps or lock the screen. **Stop camera**
pauses capture while leaving PC control enabled. To end the session, use
**Stop sharing** in the phone app or its notification. Swiping the phone app
away from recent apps also ends sharing; reopen it and tap **Enable PC control**
to reconnect.

## Build from source

On Windows, install Rust stable, Visual Studio C++ build tools with the Windows
SDK, JDK 17+, and Python 3.12+. The current Windows build was checked with
Rust 1.99.1. Run these commands from the repository root:

```powershell
powershell -NoProfile -File scripts/build_windows.ps1
python scripts/build_android.py
python scripts/package_release.py
```

The Android builder downloads the SDK, NDK, and ZXing into `.tools` on its first
run. Keep `.tools/camerabridge-local.jks` private and backed up: future APKs need
the same signing key to update an existing installation.

The packaged outputs are:

- `dist/CameraBridge-Windows-Rust.zip`
- `dist/CameraBridge-Android.apk`
- `dist/SHA256SUMS-Rust.txt`

The Windows package includes webcam setup scripts, third-party notices, and a
`VALIDATION.json` self-test report. The APK supports ARM64 only.

### Development checks

```powershell
cargo test --locked --workspace
cargo clippy --workspace --all-targets -- -D warnings
powershell -NoProfile -File scripts/check_jni.ps1
powershell -NoProfile -File scripts/check_rust_ui.ps1
```

Phone capture, prolonged screen lock, and compatibility with video apps still
need real-device testing.

To refresh the screenshots, close the Windows receiver and run
`powershell -NoProfile -File scripts/capture_screenshots.ps1` after building it.
The script captures both tabs with a temporary profile and removes that profile
afterward. To regenerate the app icons, install Pillow and run
`python scripts/generate_icons.py`.

## Troubleshooting

| Problem | What to check |
| --- | --- |
| Phone cannot connect | Confirm the PC address, Windows Firewall rules, VPN routing, and that the router allows devices to communicate. |
| CameraBridge is missing from your video app | Run **Set up Windows webcam**, then restart the video app. |
| Streaming stops when the phone locks | Allow unrestricted battery use and background activity for CameraBridge. |
| High PC CPU usage | Decoding currently uses OpenH264 software decoding. Try a lower resolution or frame rate, or turn off PC preview. |

See the [architecture notes](docs/ARCHITECTURE.md),
[third-party components and licenses](THIRD_PARTY.md), and
[legacy Python receiver documentation](docs/LEGACY_README.md) for more detail.

The repository is named DroidCam; the apps are named CameraBridge. This project
is independent of the commercial DroidCam product.
