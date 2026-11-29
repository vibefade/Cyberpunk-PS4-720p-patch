# Cyberpunk 2077 – PS4 60 FPS + fixed 720p patches

GoldHEN game patches for Cyberpunk 2077 v1.61 that unlock **60 FPS** and lock the internal render resolution to **720p** on the **PS4 Pro** and on the **base and Slim PS4**, which frees up GPU time for the higher frame rate.

| | |
|---|---|
| Game | Cyberpunk 2077 |
| Title ID | CUSA16596 |
| Game version | 01.61 |
| Console | PS4 Pro, base PS4, PS4 Slim |
| Requires | Jailbroken PS4 with GoldHEN and the `game_patch.prx` plugin |

> The patches have only been checked against the CUSA16596 v1.61 executable. Other regions or versions may have different addresses.

The file contains three separate toggles in GoldHEN's patch menu. Turn on **60 FPS unlock** plus the **720p toggle for your console**. Each 720p toggle only changes the values the game uses on that console, so the wrong one does nothing.

## 1. 60 FPS unlock (by iyaz32)

The game sets the PS4 display flip rate once at startup: 30 Hz on PS4 and PS4 Pro, 60 Hz when it detects a PS5. This patch makes it always choose 60 Hz.

| Address | Original bytes | Patched bytes | Change |
|---|---|---|---|
| `0x03e77fd5` | `400f95c6` | `31f69090` | `setne sil` → `xor esi, esi; nop; nop` |

On its own, this raises the frame rate limit but not the GPU headroom, so gains are small. Use it together with one of the 720p patches below.

## 2. PS4 Pro: fixed 720p render (by vibefade)

At startup the game picks hard-coded resolution settings for the console it's running on. On a PS4 Pro it renders for a 2560×1440 target, with a default render scale of 0.834 and dynamic resolution kept between 900p and 1440p, aiming for 30 fps. Because of that 30 fps target, the dynamic resolution never drops far enough to reach 60 fps.

This patch changes the PS4 Pro values:

| Setting | Original | Patched |
|---|---|---|
| Default render scale | 0.834 (about 1200p) | 0.5 (720p) |
| Dynamic resolution, minimum height | 900 | 720 |
| Dynamic resolution, middle value | 1200 | 720 |
| Dynamic resolution, maximum height | 1440 | 720 |
| Dynamic resolution, target fps | 30 | 60 |

| Address | Original bytes | Patched bytes |
|---|---|---|
| `0x0330547b` | `176c553f` | `0000003f` |
| `0x03305482` | `176c553f` | `0000003f` |
| `0x04584a20` | `84030000b0040000a00500001e000000` | `d0020000d0020000d00200003c000000` |

This patch has no effect on a base or Slim PS4, which uses a different set of resolution values.

## 3. Base/Slim PS4: fixed 720p render (by vibefade)

On a base or Slim PS4 the game renders for a 1920×1080 target, with a default render scale of 0.834 (about 900p) and dynamic resolution between 720p and 1080p, aiming for 30 fps.

| Setting | Original | Patched |
|---|---|---|
| Default render scale | 0.834 (about 900p) | 0.667 (720p) |
| Dynamic resolution, minimum height | 720 | 720 |
| Dynamic resolution, middle value | 900 | 720 |
| Dynamic resolution, maximum height | 1080 | 720 |
| Dynamic resolution, target fps | 30 | 60 |

| Address | Original bytes | Patched bytes |
|---|---|---|
| `0x03305424` | `ad73553f` | `02c92a3f` |
| `0x0330542b` | `ad73553f` | `02c92a3f` |
| `0x04584a30` | `d002000084030000380400001e000000` | `d0020000d0020000d00200003c000000` |

The 0.667 scale is the value the game itself uses for the base Xbox One. This patch has no effect on a PS4 Pro.

**Not yet tested on a base or Slim PS4.** Those consoles have a much slower GPU and CPU than the Pro, so expect a smaller gain, and frame rates well below 60 in many areas.

All addresses include GoldHEN's `0x400000` load base.

## Installation

1. Install the [GoldHEN plugins](https://github.com/GoldHEN/GoldHEN_Plugins_Repository/releases) and copy `game_patch.prx` to `/data/GoldHEN/plugins/`.
2. Add it to `/data/GoldHEN/plugins.ini`:
   ```
   [default]
   /data/GoldHEN/plugins/game_patch.prx
   ```
3. Copy `patches/xml/CUSA16596.xml` to `/data/GoldHEN/patches/xml/` on the console. This replaces any existing `CUSA16596.xml`, so back that file up first if you have one.
4. In GoldHEN's Plugin Settings, turn on **Enable Plugins Loader** and **Enable Game Patch Plugin**.
5. In the patch menu, turn on **60 FPS unlock** and the 720p toggle for your console: **PS4 Pro: fixed 720p render** or **Base/Slim PS4: fixed 720p render**.
6. Fully close and restart the game. GoldHEN should show a notification that the patches were applied.

To undo, turn the patches off in GoldHEN's patch menu or delete the file.

## Results

- **PS4 Pro** (60 FPS + Pro 720p): there's a clear frame rate increase, with indoor areas often above 50 fps. Busy outdoor areas still vary a lot, because the PS4 Pro's CPU is the limit there. Expect a softer image than stock.
- **Base/Slim PS4:** not tested yet.

## Disclaimer

Unofficial and unsupported. Use at your own risk, and back up your saves. This repository contains only patch files and documentation. No game files are included.

## Credits

- **60 FPS unlock:** iyaz32 ([snowyspider98/patch](https://github.com/snowyspider98/patch)), originally published for CUSA16579 v1.61.
- **PS4 Pro and base/Slim PS4 720p patches:** vibefade.
- **GoldHEN and the game patch plugin:** the GoldHEN team.
