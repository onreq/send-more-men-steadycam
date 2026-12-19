<img align="right" src="cover.jpg" width="180" alt="SteadyCam · F8">

# 稳镜 · SteadyCam

接管远程单位后，想把准星往远处挪一点，又怕看不见自己脚下？稳镜会让镜头跟着角色走，转身时在前方留一点空，方便同时看清自己和目标。

## 下载

Windows · Steam · 单机战斗 · [English](#english)

**1.12.0 还需要稳镜吗？** 原版现在已经能在鼠标停下时停止平移。平时只看两军对战，或只想解决鼠标贴边后画面继续移动的问题，可以直接用原版。想在远处瞄准时看见自己，或把镜头拉得更远，可以试试稳镜。接管单位后按 **F8** 对比两种镜头。

Steam **1.12.0** 请下载 **v1.2.8**。开启稳镜时，瞄准沿用平时的缩放倍率。按 **F8** 切回原版，瞄准时会使用游戏单独设置的倍率。退出游戏后用新版安装器按 **1** 安装或更新。联网对战保留原版镜头。

| Steam 游戏版本 / Game version | 下载 / Download | 校验 / Checksum |
| --- | --- | --- |
| **1.12.0** | [SteadyCam-v1.2.8.zip](https://github.com/onreq/send-more-men-steadycam/raw/main/downloads/v1.2.8/SteadyCam-v1.2.8.zip) | [SHA-256](https://github.com/onreq/send-more-men-steadycam/raw/main/downloads/v1.2.8/SteadyCam-v1.2.8.zip.sha256) |
| 1.11.11 | [SteadyCam-v1.2.7.zip](https://github.com/onreq/send-more-men-steadycam/raw/main/downloads/v1.2.7/SteadyCam-v1.2.7.zip) | [SHA-256](https://github.com/onreq/send-more-men-steadycam/raw/main/downloads/v1.2.7/SteadyCam-v1.2.7.zip.sha256) |
| 1.11.8 | [SteadyCam-v1.2.6.zip](https://github.com/onreq/send-more-men-steadycam/raw/main/downloads/v1.2.6/SteadyCam-v1.2.6.zip) | [SHA-256](https://github.com/onreq/send-more-men-steadycam/raw/main/downloads/v1.2.6/SteadyCam-v1.2.6.zip.sha256) |
| 1.11.7 | [SteadyCam-v1.2.4.zip](https://github.com/onreq/send-more-men-steadycam/raw/main/downloads/v1.2.4/SteadyCam-v1.2.4.zip) | [SHA-256](https://github.com/onreq/send-more-men-steadycam/raw/main/downloads/v1.2.4/SteadyCam-v1.2.4.zip.sha256) |
| 1.11.5 | [SteadyCam-v1.2.3.zip](https://github.com/onreq/send-more-men-steadycam/raw/main/downloads/v1.2.3/SteadyCam-v1.2.3.zip) | [SHA-256](https://github.com/onreq/send-more-men-steadycam/raw/main/downloads/v1.2.3/SteadyCam-v1.2.3.zip.sha256) |
| 1.11.4 | [SteadyCam-v1.2.2.zip](https://github.com/onreq/send-more-men-steadycam/raw/main/downloads/v1.2.2/SteadyCam-v1.2.2.zip) | [SHA-256](https://github.com/onreq/send-more-men-steadycam/raw/main/downloads/v1.2.2/SteadyCam-v1.2.2.zip.sha256) |
| 1.11.3 | [SteadyCam-v1.2.1.zip](https://github.com/onreq/send-more-men-steadycam/raw/main/downloads/v1.2.1/SteadyCam-v1.2.1.zip) | [SHA-256](https://github.com/onreq/send-more-men-steadycam/raw/main/downloads/v1.2.1/SteadyCam-v1.2.1.zip.sha256) |

## 安装

1. 安装 [Node.js](https://nodejs.org/) 22 或更高版本，完全退出游戏。
2. 完整解压安装包。打开 `SteadyCam` 文件夹，保留里面的 `src` 和 `tools`。
3. 双击 `Install-or-Restore.cmd`，按 **1** 安装。找不到游戏时，把含有 `SendMoreMen.exe` 的游戏文件夹拖到这个脚本上。
4. 进入单机战斗，接管一个单位。滚轮拉近、拉远，按 **F8** 在两种镜头间切换。重启游戏后稳镜默认开启。

退出游戏后再次运行脚本，按 **2** 只卸载稳镜，按 **3** 仅检查兼容性。安装器会修改游戏的 `resources/app.asar`，请保留同目录下的原版备份和模组登记表。游戏更新后请先检查兼容性。

## 画面还会动吗？

会。快速调头时，镜头会往面朝的方向让出一点空间，人物也会偏离正中。贴墙或经过高低差较大的地方，镜头仍会抬高。如果你希望人物始终钉在正中间，这一版可能不合适。

- 用滚轮拉近后，右键瞄准再松开，画面会保持刚才的远近。
- 初始距离为 42，最近为 8，中型地图最远为 360，大型地图最远为 576。
- 小幅转向时镜头会稍等一下，连续微调方向时画面更容易保持稳定。

## English

**Do I still need SteadyCam?** In Steam 1.12.0, the default camera stops when your mouse stops, even at the edge of the screen. If you mainly watch battles, you can skip this mod. Use SteadyCam if you want to keep your unit in view while aiming far away or zoom out farther. Press **F8** while controlling a unit to compare both cameras.

**Windows · Single-player only.** For Steam **1.12.0**, download **v1.2.8** from the [table above](#下载). SteadyCam keeps your normal zoom level when aiming. Press **F8** to switch back to the game’s separate aim zoom setting. Run the new installer after updating the game.

1. Install [Node.js](https://nodejs.org/) 22 or later and close the game.
2. Extract the entire ZIP. Keep `src` and `tools` next to `Install-or-Restore.cmd`.
3. Run `Install-or-Restore.cmd` and press **1**. If detection fails, drag the game folder containing `SendMoreMen.exe` onto the script.
4. Take control of a unit in a single-player battle. Scroll to zoom. **F8** switches between cameras until you restart the game.

Zoom stays at the same distance when you release the right mouse button. Turning leaves more room ahead of your unit, so it can move off-center. The camera can still rise near walls and uneven ground. Multiplayer uses the original camera.

Close the game and run the script again. Press **2** to remove SteadyCam or **3** to check compatibility without modifying the game. The installer patches `resources/app.asar`. Keep the backup and mod registry in that folder. Check compatibility after a game update.

---

非官方玩家模组，制作过程中使用了 AI 辅助。  
An unofficial player-made mod created with AI assistance.
