# Keymapp Live View & Oryx Visual Mirror (`AWDDG`)

This repository uses a **mixed workflow** so you get both custom QMK firmware features (`hrm.c`, symmetric Layer 4 Mod-Alpha tri-layer, per-key tap/hold tuning) **and** Keymapp's live animated layout display:

- **Firmware source of truth (always flash this):** `AWDDG/` compiled locally for Moonlander **Rev A** (`zsa/moonlander/reva:AWDDG` → `../qmk_firmware/zsa_moonlander_reva_AWDDG.bin`).
- **Visual legend mirror (never flash this):** ZSA Oryx layout [`AWDDG/lbWlxb`](https://configure.zsa.io/moonlander/layouts/AWDDG/lbWlxb/0).

---

## How Keymapp Live View Works with Custom QMK

1. `AWDDG/keymap.json` enables the `zsa/oryx` community module, which speaks Keymapp's raw HID protocol.
2. When Keymapp connects, the keyboard reports `#define SERIAL_NUMBER "AWDDG/lbWlxb"` from `AWDDG/config.h`.
3. Keymapp fetches the visual layout legends for that exact Oryx revision (`AWDDG/lbWlxb`) and animates key presses and active layers in real time — while the keyboard executes our custom local QMK binary.

> **Never flash from Oryx ("Save to my keyboard" / "Download firmware").** Oryx builds stock QMK without `hrm.c` or `update_tri_layer_state(1, 2, 4)`, so flashing Oryx's binary breaks home-row mods and causes holding both primary thumbs to stay on Layer 2 instead of Layer 4.

---

## Why `layer_state_set_oryx_user()` Is Required for Layer 4

In QMK's `quantum/action_layer.c`, module hooks run **before** keyboard/user hooks:

```c
state = layer_state_set_modules(state); // calls zsa/oryx -> sends ORYX_EVT_LAYER to Keymapp
state = layer_state_set_kb(state);      // calls layer_state_set_user()
```

If `update_tri_layer_state(state, 1, 2, 4)` only runs in `layer_state_set_user()`, then when Layers 1 and 2 are both active (`0b00000110`), `zsa/oryx` sees highest layer `2` and sends **Layer 2** to Keymapp — never notifying Keymapp once `layer_state_set_user()` enables Layer 4 afterwards.

To keep Keymapp in sync, `AWDDG/keymap.c` runs `update_tri_layer_state(state, 1, 2, 4)` inside **`layer_state_set_oryx_user()`** (guarded by `#ifdef COMMUNITY_MODULE_ORYX_ENABLE`) in addition to `layer_state_set_user()`. Because `oryx.c` invokes `layer_state_set_oryx_kb()` → `layer_state_set_oryx_user()` *before* computing `get_highest_layer()`, Keymapp immediately switches to **Layer 4 (`Mod-Alpha`)**.

---

## Updating Legends (Syncing Oryx Mirror + Rebuilding)

Whenever key legends change in `AWDDG/keymap.c`:

1. **Edit `AWDDG` in place on Oryx** (`Modify layout`, never clone/fork) to mirror the visual legends across Layers 0–4.
   - Layer 0 home-row keys show plain QWERTY letters (`A S D F` / `J K L ;`, mapped by macOS virtual Colemak).
   - Layer 1 left home-row and Layer 2 right home-row show modifier legends (`Ctrl`, `Opt`, `Cmd`, `Shift`).
   - Layer 1 right primary thumb is `LT(2, KC_0)`.
   - **Check Advanced view (`#advanced`)** before compiling: verify momentary layer keys are `MO(...)` and **not** `LM(...)` (Layer + Mod sits next to Momentary Layer in Oryx's picker).
2. **Compile in Oryx without flashing** to mint a new revision hash `<rev>`.
3. **Sync `AWDDG/config.h`**: set `#define SERIAL_NUMBER "AWDDG/<rev>"`.
4. **Test, build Rev A, and verify the embedded serial number**:
   ```bash
   cd /Users/jankopanski/Moonlander/oryx-with-custom-qmk && ./test.sh
   make -C /Users/jankopanski/Moonlander/qmk_firmware zsa/moonlander/reva:AWDDG
   strings /Users/jankopanski/Moonlander/qmk_firmware/zsa_moonlander_reva_AWDDG.bin | grep "AWDDG/<rev>"
   ```
5. **Flash the local binary in Keymapp**: open Keymapp's **Flash** screen and select `/Users/jankopanski/Moonlander/qmk_firmware/zsa_moonlander_reva_AWDDG.bin`.

*(Agents in this workspace can run this end-to-end via the `sync-oryx-keymapp-mirror` skill in `.agents/skills/sync-oryx-keymapp-mirror/SKILL.md`.)*

---

## Quick Troubleshooting

| Symptom | Likely Cause | Fix |
| :--- | :--- | :--- |
| Keymapp fails with `[DFU] no valid firmware data found for pid 57105` | Built `zsa/moonlander/revb` (PID `0x2003`) instead of **Rev A** (`stm32-dfu`, PID `0xDF11` / `57105`) | Build `make -C ../qmk_firmware zsa/moonlander/reva:AWDDG` and flash `zsa_moonlander_reva_AWDDG.bin` |
| Holding Layer 1 + Layer 2 thumbs shows Layer 2 instead of Layer 4 | Either flashed Oryx's stock binary instead of the local `.bin`, or `layer_state_set_oryx_user()` is missing | Flash local `zsa_moonlander_reva_AWDDG.bin` and verify `layer_state_set_oryx_user()` calls `update_tri_layer_state(state, 1, 2, 4)` |
| Auto Shift stops working on Layer 0 | Right red thumb (`AS_TOGG`) was tapped — it silently toggles Auto Shift off for all keys (including HRM keys) with no LED indicator | Tap the right red thumb once to toggle Auto Shift back on (or replug/reflash) |
| Keymapp displays old legends after flashing | `SERIAL_NUMBER` in `AWDDG/config.h` still points to an older Oryx revision | Update `SERIAL_NUMBER` to match the compiled Oryx revision, rebuild Rev A, and reflash |
