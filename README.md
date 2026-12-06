# Broadcast AR – Android AR camera (Unity)

An Android camera app that:

1. **Shows live AR graphics** driven by your Python graphics server (same graphic IDs,
   same TAKE / OUT, same data), or by built-in sample data in demo mode.
2. **Streams the clean AR picture over NDI** into vMix, OBS, TriCaster, or any NDI receiver.
   The operator buttons appear only on the phone and are never in the stream.

```
 Python server ──WebSocket──▶  Phone (ARCore tracking + AR templates)
 (control panel, APIs)              │
                                    ├─▶ phone screen (with operator UI)
                                    └─▶ NDI "BroadcastAR Phone" ──▶ vMix / OBS / switcher
```

## Sample AR templates included

| Server template | AR version on the phone | Fields |
|---|---|---|
| `ar_logo` | Spinning 3D logo block on a pedestal, with a title plate | title, subtitle |
| `scorebug` | 3D score board with depth; scores flash when they change | home, home_score, away, away_score, clock |
| `lower_third` | Floating name strap with a wipe-on animation | name, title |
| `fullscreen` | Virtual screen that unfolds, with a headline and stat rows | headline, subtitle, rows |

In **demo mode** (the default the first time you open the app), all four appear at once.
The match clock ticks and a goal is scored every 20 seconds, so you can see live updates
without a server.

---

## Build the APK

**You need:** Unity **6 LTS (6000.0.x)** with the **Android Build Support** module (it includes
the OpenJDK, SDK & NDK option; tick all three in Unity Hub), plus an
[ARCore-supported phone](https://developers.google.com/ar/devices).

1. Unity Hub ▸ **Add ▸ Add project from disk**, then pick this `BroadcastAR-Unity` folder and open it.
   First import takes a few minutes. It installs AR Foundation, ARCore and KlakNDI automatically.
   If Unity asks to **enable the new Input System backends**, click **Yes**; Unity then restarts.
2. In the menu bar, click **Broadcast AR ▸ 1. Set Up Project**. This:
   - switches the build platform to Android (ARM64, IL2CPP, OpenGL ES 3, min API 24, landscape)
   - enables ARCore in XR Plug-in Management
   - creates the scene `Assets/BroadcastAR/BroadcastAR.unity` with the NDI sender wired up
   - allows plain-http/ws to the server on your local network
   If the dialog says to restart Unity, restart before building.
3. Click **Broadcast AR ▸ 2. Build APK**. The APK is saved to `Builds/BroadcastAR.apk`.
   To install it directly, plug in the phone with USB debugging on and use
   **File ▸ Build Profiles ▸ Android ▸ Build And Run** instead.

To change the app name or package ID, edit the top of `Assets/BroadcastAR/Editor/ProjectSetup.cs`.

## Using it on set

1. Start the graphics server on a PC that is on the **same Wi-Fi/LAN** as the phone:
   `python -m uvicorn server.main:app --host 0.0.0.0 --port 8000`
   (Allow it through the Windows firewall on first run.)
2. Open the app, tap **SERVER**, and enter the PC's address, for example `192.168.1.20:8000`.
   The app remembers it.
3. Move the phone slowly until white surface patches appear, then **tap a floor or table** to place the stage.
   If no surface is found, use **PLACE AHEAD**, which puts the stage about 2 m in front of you.
   - **Pinch** to scale, **twist** with two fingers to rotate, and tap **MOVE** to re-place.
     Surface patches are shown only while placing, so they never go to air.
4. Tap **NDI: OFF** to start streaming; the button turns red and reads **NDI ON AIR**.
   - **vMix:** Add Input ▸ NDI / Desktop Capture ▸ `BroadcastAR Phone`
   - **OBS:** install the DistroAV (NDI) plugin ▸ add an NDI Source
   - **Hardware switchers:** use an NDI-to-SDI converter, or route it through vMix/OBS.
5. TAKE and OUT work from the server's control panel, from the API, or from the list on the phone.
   All of them stay in sync.
6. **HIDE UI** gives a clean monitor view; tap the small dot in the corner to bring the UI back.

**Tips:** use 5 GHz Wi-Fi or a USB-C Ethernet adapter for NDI. Lock the phone on a
gimbal or tripod head. Keep it cool and powered: long AR and NDI sessions get hot.

## Adding your own AR templates

1. Copy `Scripts/Templates/ARLowerThird.cs`. Build the look in `Build()`, fill the fields in
   `Apply()`, and animate in `Animate(t)` (t goes from 0 to 1).
2. Register it in `GraphicsRenderer.cs` ▸ `Layout` with a template name and stage position.
3. Add the same template name and fields to `SCHEMA` in the server's `control/index.html`
   (and an HTML version in `templates/` if you also want it on 2D outputs).

To use your real 3D logo, import the FBX and replace the cube in `ARLogo.cs`. You can also
make the template a prefab and instantiate it from `Resources`.

## Files

```
Assets/BroadcastAR/
  Scripts/AppBootstrap.cs        builds AR rig, output texture, NDI, UI at runtime
  Scripts/GraphicsClient.cs      WebSocket + REST link to the server; demo data
  Scripts/GraphicsRenderer.cs    maps server templates → AR templates on the stage
  Scripts/ARStage.cs             tap-to-place, pinch/twist, plane display
  Scripts/OperatorUI.cs          on-phone controls (not in the NDI stream)
  Scripts/Templates/*.cs         the four sample AR templates
  Editor/ProjectSetup.cs         "Broadcast AR" menu: setup + build
  Editor/NdiManifestPatch.cs     adds Wi-Fi multicast permissions NDI needs
Packages/manifest.json           AR Foundation 6, ARCore 6, KlakNDI 2.1.6, Newtonsoft JSON
```

## Troubleshooting

- **A package fails to resolve on first open:** open Window ▸ Package Manager and install
  *AR Foundation* and *Google ARCore XR Plugin* using the version it recommends for your editor.
- **Black camera on the phone:** make sure ARCore is ticked under Project Settings ▸ XR Plug-in Management ▸ Android,
  and that "Google Play Services for AR" is installed and up to date on the phone.
- **Phone can't reach the server:** use the PC's LAN IP (not `localhost`), check the firewall,
  and open `http://PC-IP:8000/control/` in the phone's browser to test.
- **NDI source not visible:** the phone and the receiver must be on the same subnet.
  Some guest Wi-Fi networks block multicast.
- **Picture shape:** the stream follows the phone's screen shape (for example, 2400×1080 on a 20:9 phone).
  Crop or scale it to 16:9 in vMix or OBS, or lower `outputHeight` on the App object if Wi-Fi is weak.

## Cloud build (no Unity install)

1. Create a free GitHub repo and push this folder to it (branch `main`).
2. Add a free **Unity Personal** license: follow GameCI's activation guide
   (game.ci/docs/github/activation) and save three repo secrets under
   Settings ▸ Secrets and variables ▸ Actions: `UNITY_LICENSE`, `UNITY_EMAIL`, `UNITY_PASSWORD`.
3. Actions tab ▸ **Build Android APK** ▸ Run workflow. After ~20-40 min, open the finished run
   and download the **BroadcastAR-apk** artifact (a zip containing `BroadcastAR.apk`).
4. Copy the APK to the phone and open it (allow "install unknown apps").

`ProjectSettings/ProjectVersion.txt` pins the Unity version (6000.0.40f1). If the build says that
version has no GameCI image, change it to a current 6000.0.x version.
The APK is debug-signed, which is fine for installing on your own phone.
