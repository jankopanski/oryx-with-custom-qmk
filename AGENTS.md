# Moonlander (`AWDDG`) Workspace Rules

## Hardware & Build Target (Critical)

- **Always build for Moonlander Rev A (`zsa/moonlander/reva`)**:
  ```bash
  cd /Users/jankopanski/Moonlander/oryx-with-custom-qmk && ./test.sh
  make -C /Users/jankopanski/Moonlander/qmk_firmware zsa/moonlander/reva:AWDDG
  ```
  Output binary for Keymapp: `/Users/jankopanski/Moonlander/qmk_firmware/zsa_moonlander_reva_AWDDG.bin`.
- **Never build `zsa/moonlander/revb`**: Rev A uses the `stm32-dfu` bootloader (PID `0xDF11` / `57105`), while Rev B stamps a custom bootloader suffix (PID `0x2003`) that Keymapp rejects with `[DFU] no valid firmware data found for pid 57105`.

## Source of Truth & Verification Workflow

- `oryx-with-custom-qmk/AWDDG/` is the **single source of truth** for the layout — do not assume Oryx syncing or edit directly inside `qmk_firmware/keyboards/zsa/moonlander/keymaps/AWDDG/`.
- **Mixed Keymapp/Oryx workflow**: Oryx (`AWDDG`) is maintained only as a visual mirror so Keymapp's animated layout matches custom firmware (use the `sync-oryx-keymapp-mirror` skill when legends change). **Never** flash Oryx's own compiled `.bin` ("Save to my keyboard" / "Download firmware"), because it omits custom `hrm.c` and the Layer 4 tri-layer.
- Always run `/Users/jankopanski/Moonlander/oryx-with-custom-qmk/test.sh` (syncs sources and runs the full QMK Google Test suite) and compile `zsa/moonlander/reva:AWDDG` with zero warnings in `AWDDG/` after firmware changes.
- Keep living docs (`README.md`, `docs/layout_analysis.md`, `docs/HOME_ROW_MODS.md`, `docs/hrm_test_plan.md`, `docs/KEYMAPP_ORYX_SYNC.md`) in sync with layout/HRM changes, and feel free to create new focused docs in `docs/` (linked from `README.md`) when documenting a new workflow or feature.

## Host Setup & QMK Constraints

- **macOS virtual Colemak**: Firmware emits QWERTY keycodes; macOS maps them to Colemak (`HRM_A..HRM_SCLN` = `A R S T N E I O`, `KC_P` = `;`). Account for `KC_SCLN` (`O`) and `KC_P` (`;`) in any QMK feature (Auto Shift, Caps Word, Combos, Repeat Key).
- **Primary workload**: AI chat, English prose, and Markdown (not dense IDE coding).
- **Do not enable `FLOW_TAP_TERM`**: Because the symbol layer lives on the right `Space` thumb (`LT(2, KC_SPACE)`), Flow Tap breaks rapid prose-to-symbol typing (`word)`, `wow!`, `follow-up`).
- **Tri-layer quirks (`update_tri_layer_state` & Keymapp live view)**:
  - To open Layer 4 (`L1 + L2`) when Left Thumb is pressed first, Layer 1's right Space thumb must hold for **Layer 2** (`LT(2, KC_0)`), not Layer 4 directly.
  - QMK calls `layer_state_set_modules()` (`zsa/oryx`) **before** `layer_state_set_user()`. Always run `update_tri_layer_state(state, 1, 2, 4)` inside `layer_state_set_oryx_user()` (guarded by `#ifdef COMMUNITY_MODULE_ORYX_ENABLE`) in addition to `layer_state_set_user()`, or Keymapp will report Layer 2 instead of Layer 4.
  - Keep `#define SERIAL_NUMBER` in `AWDDG/config.h` synced with the Oryx visual mirror revision (currently `AWDDG/lbWlxb`) whenever layout legends change so Keymapp's live layout matches the custom firmware.
- **Silent `AS_TOGG` state**: Tapping the right red thumb (`AS_TOGG`) toggles Auto Shift off/on for all Layer 0 keys (including HRM keys) with no LED feedback — check this first if Auto Shift stops working during manual testing.

## Ergonomics & Communication Preferences

- **Use plain-English physical key descriptions** (e.g., "right middle thumb", "left of `H`", "beside `\`") and visual maps when discussing layouts — **never** refer to keys by raw matrix coordinates like `[11,5]` or `[8,0]`.
- **Minimize left-pinky load**: Avoid assigning frequent taps or holds to the left pinky column.
- **No mid-typing keys on red thumb keys**: Moonlander's red thumb keys are hard to reach while typing; reserve them for rare/out-of-band actions (`MO(3)`, `AS_TOGG`).
- **No same-thumb chords**: Never propose holding one thumb key while tapping another key on the same thumb.
- **Keep established anchors unless asked**: `ESC` stays top-left (hit with middle finger), `Mute / Vol+ / Vol-` stay left of `6 / J / H`, `LCtrl` / `LAlt` stay on inner thumbs for macOS Spaces/arrows, and RGB LEDs stay solid white across layers.
- **Keep Layer 3 (`Nav 3`) minimal ("1 column = 1 direction")**: Preserve the clean right-hand directional grid (`Opt+←/←/Cmd+←`, `↓/PgDn`, `↑/PgUp`, `Opt+→/→/Cmd+→`) and left-hand `Prev/Play/Next` over `Ctrl/Opt/Cmd` without duplicating Layer 0 volume/mute/toggle keys onto Nav 3.
