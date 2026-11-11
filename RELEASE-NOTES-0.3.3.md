## Fixed

- Importing several EQ presets over USB stored the last preset in every slot. Stores now run
  one after the other (0.5 s each).
- Volume knob in the window stuck after being turned against a volume limit.
- A setup loaded through the app is held to the volume limit; its values show at once.
- A limit lowered during a rise ramp ends the ramp at the new limit.
- GNOME volume keys: app paths with spaces or quotes; a failed key setup is reported.
- A dialog opened while another was open closed itself.
- EQ presets page: *Listen on* target after Store, A/B with Dual, stale editor contents;
  *Edit* asks before replacing unsaved changes.
- Window shortcuts act on the same output as the volume keys.
- Mouse wheel: touchpad swipes count by distance; the EQ curve follows the wheel setting.
- Settings: limits follow a profile switched in the tray; a rejected change reverts.
- ADI-2-Pi: echoes of replaced values ignored; preset stores carry bands and Bass/Treble only;
  IPv6 `Host` header.
- Headphone EQ: Slow filter compensation uses Band 5 as high shelf when Bass/Treble is unused.
- Settings file is written user-only; step and rise speed are clamped on load.
- A second instance no longer removes the first one's command socket.

Source references: RME MIDI table 1.2 (30.10.26).
