# Game lighting and recovery

## UMIGURI

With **Set up UMIGURI lighting automatically** enabled on Paths, starting
UMIGURI:

1. Checks the selected shim and game configuration and checks that port 7124
   is not owned by another process.
2. Records the previous lighting settings and whether the selected shim was
   running. It stops only that selected shim, waits for it to exit, and changes
   its `ledMode` to `umgr-websocket` and `ledUmgrWebsocketPort` to `7124`.
   Other shim options, including device, output, serial port, and color
   correction, are preserved.
3. Temporarily enables `devices.led_controller` and sets its port to `7124`
   in UMIGURI's `core\config\game.json`.
4. Restarts the selected shim and checks that its process owns the listening
   TCP port, then starts the UMIGURI launcher. In UMIGURI, click **LAUNCH**.
   The route is the UMIGURI client to the shim websocket on port 7124, followed
   by the shim's configured hardware output.
5. Tracks the launcher and its child process tree. After all tracked processes
   exit, it restores the prior lighting fields and previous shim running state.

Save unsaved settings in slidershim before launching: changing modes restarts
the selected shim. Airslider must remain running during the handoff; closing it
normally is blocked until UMIGURI exits. This launcher checks the listener, not
whether the serial port, physical LEDs, color order, or UMIGURI packets actually
work. The shim's websocket server listens on network interfaces; use appropriate
firewall controls on untrusted networks.

Airslider preserves other configuration fields and refuses to overwrite a
conflicting change to its lighting fields. If a handoff is interrupted or
restoration fails, close UMIGURI and choose **Controller → Recover lighting**.
The recovery record is kept under `%APPDATA%\Airslider-Ain1`; it contains local
file paths. A conflict requires resolving the changed fields before retrying;
the app will not silently discard them. Back up files before manual repair.

Disable automatic lighting if you want to configure the route yourself, or if
your UMIGURI installation does not have the expected `core\config\game.json`.
The app does not download drivers or game content.

## CHUNITHM

Airslider launches the configured CHUNITHM profile without changing shim or
game settings. Its batch file must handle any required serial-port handoff,
server startup, and cleanup. A shim and game cannot safely own the same
physical serial port simultaneously. Do not assume successful port opening
proves correct LED colors or audible game sound.
