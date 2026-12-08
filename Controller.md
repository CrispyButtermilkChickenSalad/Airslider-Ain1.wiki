# Controller navigation and diagnostics

On the Play tab, the default **OpeNITHM / Tasoller** keyboard mapping uses
the left six slider zones for previous, the middle four for start, and the
right six for next. The Yuancon preset uses its documented 32-zone keyboard
layout. These presets describe emitted keys, not automatic hardware detection;
select the preset matching the controller or shim output.

On **Controller**, capture one key for each action to use a custom mapping.
An action key cannot be assigned twice. Arrow keys and Enter remain reserved
for keyboard navigation. Previous, Next, and Start buttons support a mouse.
Navigation runs only while Airslider is focused on Play; it never installs a
global keyboard hook. A short debounce avoids repeated actions from multiple
touches. Gamepad-only shim output is not supported: use a keyboard-output
layout or the keyboard and mouse.

The Controller tab displays focused key-down and key-up events. It labels the
six expected OpeNITHM digital-air keys and the possible analog-air keys. These
labels are diagnostic hints, not proof of sensor wiring or physical behavior.
Use **Open slidershim settings** to configure device selection, output,
sensitivity, and lighting in the existing shim; Airslider does not create a
second shim instance when it sees one already running.

Airslider itself does not read serial ports or send LED test frames. Observe
the actual slider LEDs using the shim's own settings. Reactive lighting reacts
to input and is not game-driven lighting.
