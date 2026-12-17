# Fork notes (Boxkun)

Forked from [HoshinoChika/VRPhoneScreenOverlay](https://github.com/HoshinoChika/VRPhoneScreenOverlay).

This fork keeps the phone-to-SteamVR functionality but removes behavior that
anti-malware heuristics reasonably treat as malware-shaped:

## Removed / changed

- **Hidden exit monitor removed.** The app no longer copies
  `VRPhoneScreenOverlay.Maintenance.exe` into
  `%LOCALAPPDATA%\VRPhoneScreenOverlay\diagnostics\...\monitor.exe` and starts
  it hidden to watch the main process.
- **Hidden debugger observer removed.** The app no longer launches a second
  process that attaches with `DebugActiveProcess` / `WaitForDebugEvent` and calls
  `MiniDumpWriteDump` on the main process.
- **Memory dumps and memory-upload UI removed.** The diagnostics bundle contains
  only text/structured in-process records; the About page no longer offers
  "enable automatic capture", "export memory" or "attach memory to upload".
- **RunOnce persistence removed.** Update recovery no longer writes a
  `HKCU\Software\Microsoft\Windows\CurrentVersion\RunOnce` value. If an update is
  interrupted, the recovery instructions file still explains the manual
  `--recover-update` command.
- **Usage heartbeat is opt-in.** The 60-second heartbeat now requires
  `VRPSO_USAGE_HEARTBEAT=1`; by default the client never opens that connection.
- **In-app auto-update disabled in this fork's config.** `service.config.fork.json`
  (copied to `service.config.json`) sets `UpdateManifestUri` to null, so the
  upstream update server cannot reinstall the original diagnostics behavior over
  this fork. The fork's repository link points at this fork instead.
- **Diagnostics remain local and manual.** Upload still only happens after the
  user explicitly submits the diagnostic report.

## Still present (by design)

- The update/maintenance code still exists in the source tree, but the shipped
  fork config leaves the manifest URL null so it is not used.
- Bundled Google platform-tools `adb.exe` (Authenticode-signed by Google) and
  the scrcpy server; ADB is required for connecting to the phone.
- SteamVR overlay/manifest and startup setting writes needed for the VR overlay.
- Local structured logs and a manual diagnostic-upload button.

## Build

The solution targets .NET 10. `global.json` in this fork allows the locally
installed .NET SDK 10.0.103 (upstream pinned 10.0.400).

```powershell
dotnet build VRPhoneScreenOverlay.slnx -c Release
```
