# Installation and launch

1. Download `Airslider.exe` from the repository's Releases page.
2. Run it on Windows. The .NET Framework 4.x runtime is required.
3. Open **Paths**, browse to your installed executables or batch files, and
   select **Save paths**. Existing files are not downloaded.
4. On **Play**, select CHUNITHM or UMIGURI and start it. The launcher minimizes
   so it does not intercept game input; restore it from the taskbar.

The sample defaults point to `D:\Chuni\NewPlus\Play.bat`,
`D:\Program Files\UMIGURI_NEXT\UMIGURI.exe`, `D:\Chuni\slidershim.exe`, and
`D:\Chuni\Launcher\publish-chuni\ChuniLauncher.Net.exe`. They are editable and
may not exist on your machine. UMIGURI's entry point is its launcher; use its
own **LAUNCH** button to start the game. Each entry starts in its own directory.
Batch files are run through `cmd.exe`, preserving their own startup and cleanup.

The local NewPlus batch script may own server startup and shim/serial handoff.
Airslider does not duplicate its lifecycle or terminate game processes. Opening
ChuniLauncher is optional: its own configuration controls its serial devices,
and two applications must not claim the same controller port.

Airslider stores its own configuration in
`%APPDATA%\Airslider-Ain1\settings.xml`. A missing or malformed program path is
reported rather than silently replaced. If its settings XML is invalid, the app
does not overwrite it; fix or move it before restarting.
