---
name: sync-oryx-keymapp-mirror
description: >-
  Sync the ZSA Oryx web layout (AWDDG) in place as a visual-only mirror for
  Keymapp live view, then update SERIAL_NUMBER and rebuild the local Moonlander
  Rev A custom QMK firmware. Use whenever layout legends change in AWDDG/keymap.c
  or when Keymapp's displayed layout diverges from the flashed firmware.
---

# Sync Oryx Visual Mirror for Keymapp (`AWDDG`)

Keep ZSA Oryx (`AWDDG`) aligned with custom QMK firmware in `AWDDG/keymap.c` so
Keymapp's live animated layout matches the keyboard — **without** flashing Oryx's
compiled binary (which lacks custom `hrm.c` and the Layer 4 tri-layer).

## Critical Rules

1. **Edit in place only**: Open `https://configure.zsa.io/moonlander/layouts/AWDDG/latest/0`
   and click **Modify layout**. Never clone or create a new layout ID.
2. **Never flash from Oryx**: Click **Compile this layout** to mint a new
   revision hash, then stop. Do **not** click **Save to my keyboard** or download
   Oryx's firmware binary.
3. **Visual-mirror keycode mapping** (Oryx has no custom `hrm.c` or tri-layer):
   - Layer 0 home-row keys (`HRM_A..HRM_SCLN`): set plain letters `A S D F` and `J K L ;`
     (Oryx shows QWERTY positions; macOS maps them to virtual Colemak).
   - Layer 1 left home-row & Layer 2 right home-row: show the active modifiers
     (`Left Ctrl`, `Left Option`, `Left Command`, `Left Shift`).
   - Layer 1 right primary thumb: set `LT(2, KC_0)` (tap `0`, hold Momentary Layer `2`).
   - Layer 4 (`Mod-Alpha`): mirror Layer 0 letters + plain modifiers/alphas for
     visual reference; actual activation comes from `update_tri_layer_state(1, 2, 4)`
     in custom QMK.
4. **Watch the `LM` vs `MO` trap**: In Oryx's Layer key picker, `LM` (Layer + Mod)
   sits right next to `MO` (Momentary Layer). Always switch to **Advanced view**
   (`#advanced`) before compiling and confirm momentary layer keys read `MO` (not `LM`).

## Steps

1. **Delegate Oryx editing to the `browser` subagent**:
   - Open `https://configure.zsa.io/moonlander/layouts/AWDDG/latest/0`.
   - If not signed in, pause and ask the user to sign in (`jkopanski`), then resume
     in the same browser subagent session.
   - Click **Modify layout** and apply only the changed keys/layers from
     `oryx-with-custom-qmk/AWDDG/keymap.c`.
   - Verify changed layers in **Advanced view** (confirm `MO` vs `LM`, exact
     keycodes, and transparent vs explicit keys).
   - Enter a short change note and click **Compile this layout** (do **not** flash).
   - Capture the new revision ID `<rev>` from the compiled URL
     (`https://configure.zsa.io/moonlander/layouts/AWDDG/<rev>/...`).

2. **Sync `SERIAL_NUMBER` in firmware**:
   - Update `#define SERIAL_NUMBER "AWDDG/<rev>"` in
     `oryx-with-custom-qmk/AWDDG/config.h`.
   - Keep `"zsa/oryx"` enabled in `oryx-with-custom-qmk/AWDDG/keymap.json` and
     ensure `layer_state_set_oryx_user()` still runs `update_tri_layer_state(state, 1, 2, 4)`.

3. **Test, compile Rev A, and verify embedded revision**:
   ```bash
   cd /Users/jankopanski/Moonlander/oryx-with-custom-qmk && ./test.sh
   make -C /Users/jankopanski/Moonlander/qmk_firmware zsa/moonlander/reva:AWDDG
   strings /Users/jankopanski/Moonlander/qmk_firmware/zsa_moonlander_reva_AWDDG.bin | grep "AWDDG/<rev>"
   ```

4. **Hand off for flashing**:
   - Confirm zero warnings in `AWDDG/` and all unit tests passing.
   - Direct the user to flash `/Users/jankopanski/Moonlander/qmk_firmware/zsa_moonlander_reva_AWDDG.bin`
     in Keymapp (not via Oryx).
   - Update `AGENTS.md`, `README.md`, and `docs/KEYMAPP_ORYX_SYNC.md` with the new revision hash when committing.
