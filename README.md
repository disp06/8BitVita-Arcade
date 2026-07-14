# 8BitVita-Arcade

Kernel plugin (`.skprx`) that lets the **8BitDo Arcade Stick** work as a native
PS Vita controller over **Bluetooth** on a **PS Vita 1000** (and other
PlayStation Vita / PSTV models), in the controller's physical **S** (Switch) mode.

This is a fork of [Ibrahim778/8BitVita](https://github.com/Ibrahim778/8BitVita)
(originally an Xbox‑One / 8BitDo‑x‑input driver for the Vita). Support for the
8BitDo Arcade Stick's Switch‑mode Bluetooth identity and report format was added
here, plus a small fix so it builds with the current Vita SDK / taiHEN.

> In **S mode** the Arcade Stick emulates a **Nintendo Switch Pro Controller**
> (VID `0x057E`, PID `0x2009`) and sends the standard Switch `0x30` HID report.
> The plugin recognises that identity and maps it to a DS4, so the Vita sees the
> fightstick as a normal DualShock‑style gamepad.

---

## Controller Bluetooth identity

| Mode | Vendor ID | Product ID | Notes |
|------|-----------|------------|-------|
| **S** (Switch Pro emulation) | `0x057E` (Nintendo) | `0x2009` (Switch Pro) | Vita treats it as a DS4 |
| x‑input (original upstream) | `0x045E` (Microsoft) | `0x02E0` | unchanged from upstream |

The Arcade Stick presents **no distinct VID/PID** in S mode — it is a Switch Pro
Controller clone, so the matching lives in `src/bluetooth.c` (`is_controller()`)
against `EIGHTBITDO_ARCADE_STICK_VID` / `EIGHTBITDO_ARCADE_STICK_S_PID`
(aliases of `0x057E` / `0x2009`).

---

## Build (from source, optional)

A prebuilt `8BitVita-Arcade.skprx` is included at the repo root, so you
normally don't need to build. To rebuild:

```sh
# install Vita SDK + taiHEN (https://vitasdk.org)
export VITASDK=/path/to/vitasdk
export PATH=$VITASDK/bin:$PATH
vdpm taihen            # taiHEN kernel stubs

mkdir -p build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
make
# -> build/8BitVita-Arcade.skprx
```

Build notes: the code is compiled as `-std=gnu11` (current GCC defaults to C23,
which breaks taiHEN's `TAI_CONTINUE`); the SDK header paths
`psp2kern/kernel/aimgr.h`, `psp2kern/io/{dirent,stat}.h` and `void *` memcpy
casts were adjusted for the modern SDK. The `-std=gnu11` flags are applied
*after* `project()` via `add_compile_options()` because the Vita toolchain
resets `CMAKE_C_FLAGS` at `project()` time.

---

## Install

Copy the plugin to your Vita's `tai` folder:

```
ux0:tai/8BitVita-Arcade.skprx     (or ur0:tai/8BitVita-Arcade.skprx)
```

Add it to taiHEN's config. The config file is `ux0:tai/config.txt`
(or `ur0:tai/config.txt`).

### config.txt

```
*KERNEL
ux0:tai/8BitVita-Arcade.skprx
```

If you use `ur0:`:

```
*KERNEL
ur0:tai/8BitVita-Arcade.skprx
```

Reboot (or reload config via VitaShell) for the plugin to load.

---

## Pairing

1. On the Vita go to **Settings → Devices → Bluetooth Devices**.
2. On the 8BitDo Arcade Stick:
   * set the **mode switch to S** (Switch),
   * set the **connection switch to BT**,
   * hold the **Pair** button (≈3 s) until the status LED blinks rapidly.
3. On the Vita, select the controller in the Bluetooth list and accept the
   connection when prompted. It shows up as a **Switch Pro Controller**
   (`057E`/`2009`).
4. The fightstick now appears to the Vita as a DS4. Up to two controllers can
   be used (ports fill in connection order).

> If a "Tournament Lock" is engaged, the Pair / Star / Home / L3 / R3 / Select /
> Start inputs are disabled by the hardware — release the lock to use them.

---

## Button map

The plugin maps the Arcade Stick's Switch‑mode inputs to the Vita's DS4 layout.

| 8BitDo Arcade Stick (S mode) | Vita (DS4) |
|-------------------------------|------------|
| Arcade joystick (ball‑top)    | Left Stick |
| A | Cross (○) |
| B | Circle (×) |
| X | Square (□) |
| Y | Triangle (△) |
| L1 / R1 (bumpers) | L1 / R1 |
| ZL / ZR (top triggers) | L2 / R2 |
| L3 / R3 (stick press) | L3 / R3 |
| Select (‑) | Share |
| Start (+) | Options |
| Home | PS button |
| Capture | (unused on Vita) |

Notes:
* The Arcade Stick has **no right stick and no D‑pad** — movement is done with
  the ball‑top joystick, which is reported as the **Left Stick**. The Right Stick
  stays centered. Fighting games that expect D‑pad input should be configured to
  use the Left Stick on the Vita side.
* The eight arcade buttons map straight to the DS4 face buttons and shoulder
  buttons as shown above.
* Stick Y is inverted to match the Vita's convention. If a direction feels
  reversed on your unit, the `leftY`/`rightY` inversion in
  `patch_ctrl_data_switch()` (in `src/bluetooth.c`) is the place to adjust.

---

## Credits

* Based on [Ibrahim778/8BitVita](https://github.com/Ibrahim778/8BitVita)
  (X1Vita / ds4vita lineage).
* 8BitDo Arcade Stick S‑mode support and modern‑SDK build fixes by disp06.
* Thanks to the Vita homebrew community and the Vita SDK / taiHEN projects.
