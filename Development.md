# Building, tests, and integration

Build with:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\build.ps1
```

The build uses the Windows .NET Framework compiler and produces
`Airslider.exe`; no third-party packages are bundled.

- `tests.ps1` builds and checks mappings, missing paths, and harmless batch
  startup with a working directory containing spaces.
- `test-gui.ps1` uses a separate settings file and harmless temporary batch to
  exercise slider, keyboard, mouse, and minimize behavior on an interactive
  Windows desktop.
- `test-lighting.ps1` builds isolated mock shim and game executables. It checks
  the websocket handoff, listener ownership, tracked child lifetime, restoration,
  conflicting edits, and failed setup. It does not use a controller or game.

The launcher is independent of [slidershim](https://github.com/4yn/slidershim)
(MIT license) and [ChuniLauncher](https://github.com/dumcatt/ChuniLauncher)
(no upstream license was identified during integration). It invokes installed
programs rather than bundling their source or binaries. UMIGURI and its data
remain subject to their own terms.

The UMIGURI integration uses the shim's `umgr-websocket` mode and the
[UMIGURI LED controller protocol](https://gist.github.com/inonote/00251fed881a82c9df1e505eef1722bc).
The shim reads saved settings at startup; editing its JSON while it is running
does not apply them. There is no supported external live mode-switch API.
