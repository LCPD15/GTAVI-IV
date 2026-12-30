# GTAVI-IV · 自由城 / Liberty City

[中文](#zh) · [手动安装](#install-zh) · [English](#en) · [Manual installation](#install-en) · [实机画廊 / Gallery](#gallery)

![跨海桥与海岸天际线 / The crossing and the coastal skyline](docs/images/crossing.png)

**by.LCPD拉灯/LCPD15** · [LCPD15/GTAVI-IV](https://github.com/LCPD15/GTAVI-IV)

> 本仓库仅含说明和实机截图，暂无可安装的地图包。
>
> This repository contains the guide and in-game screenshots only. No playable build is included.

<a id="zh"></a>
## 中文

GTAVI-IV 是一个面向《GTA VI》的非官方自由城地图模组。沿海岸公路驶上双塔斜拉桥，就能一路开进自由城。从海面上看见的第一排高楼，到高架桥下排队等红灯的汽车，都在同一个可驾驶的世界里。

### 从海岸到时代广场

1. 在原地图的海岸公路上找通往 **Liberty City** 的岔路。使用坐标工具时，可以把 `-544, -3016` 当作桥头附近的参考点。
2. 沿约 **1.42 公里** 的双向桥面驶过主航道。进入自由城的一端接在临水街道，约在 `109, -4186`。出桥时留意横向来车。
3. 向南开到阿尔冈昆的时代广场（Star Junction），约在 `156, -5626`。试试日落前后走同一条街，从楼上的窗光看到路口的灯牌。

自由城目前开放两座岛屿的街区。车辆和行人沿街道分批出现，路口有信号灯，桥上有双向车流。建筑窗光随游戏时间变化，远处的街灯使用分组灯点，近处的路灯照亮路面。

<a id="install-zh"></a>
### 手动安装

本指南适用于已取得完整双岛测试包的玩家。GitHub 的 **Download ZIP** 不含地图、插件、游戏或启动环境，单独下载后无法游玩。

1. **先准备游戏。** 在 Windows 上用自己合法持有的兼容游戏和配套运行环境正常进入一次单人模式，建立本地玩家存档，退出游戏并备份存档。当前测试版使用独立的玩家目录，无需覆盖原游戏文件。
2. **解压完整测试包。** 选一个可写的 NTFS 磁盘，保留全部上级目录。地图资源约 13 GiB，首次启动建议在缓存盘另留至少 17 GiB。不要把不同版本的地图和插件混用。
3. **定位启动目录。** 打开包内的 `city14\twin16`，在资源管理器地址栏输入 `powershell` 并回车。下面的命令都在这个目录执行。下面列出的是主要文件，完整包还包含其他必需文件。

<a id="layout"></a>

```text
city14/twin16/
├── start16.py
├── runtime16.py
├── bound/layout.json
├── qa/release16.json
└── player/
    ├── vodka.exe
    └── mods/
        ├── FirstHomeMount.asi
        ├── Bounce16.asi
        ├── HourKeys.asi
        ├── NikoCycle.asi
        └── loose/
            ├── fhtest/stream/    237 × .zdr
            ├── city17/stream/      2 × .zdr
            └── city19/stream/     17 × .zdr
```

4. **准备 Python。** 本版使用 64 位 Python 3.14 测试。用下列命令安装依赖，查看测试包预设的游戏、存档模板和初始配置路径。三处都应存在。

```powershell
python -m pip install numpy pillow
python -B -c "import runtime16 as r; print(r.GAME, r.SEED, r.INI, sep=chr(10))"
```

5. **核对路径和地图文件。** 当前开发版会校验启动脚本与配置。若路径指向另一台电脑，请使用与本机路径匹配的配套包。仅在 `fhtest/stream` 缺失或为空、且完整地图源文件已就位时，执行下面一行，在同一磁盘建立 237 个硬链接。已有完整链接就跳过这一步。

```powershell
python -B -c "import runtime16 as r; r.stage(r.load(r.CATALOG))"
```

6. **检查安装。** 运行下列命令。检查通过时会显示 195 个常驻碰撞块和 42 个细节块通过核对。若提示“地图引用已变动”，解压工具可能把硬链接变成了独立副本。请在新目录按完整包说明重新解压并保留硬链接。

```powershell
python -B -X utf8 start16.py --full
```

### 启动与操作

每次游玩从以下三种模式中选一条运行。首次体验建议先试 2K。

| 模式 | 在启动目录中运行 |
| --- | --- |
| 2K · 2560 × 1440 | `python -B -X utf8 start16.py --test-2k` |
| 4K · 3840 × 2160 | `python -B -X utf8 start16.py --play` |
| 4K · 较低人车密度 | `python -B -X utf8 start16.py --light` |

进入本地玩家界面后，点一次 **PLAYER** 或右下角的「选择账户」。读档后让角色下车站稳，保持游戏在前台并保留终端。等左下角出现「自由城 · 加载完毕」再出发。若已自动抵达自由城，可直接往北岸开，反向过桥。

| 小键盘 | 功能 |
| --- | --- |
| `+` / `−` | 游戏时间前进 / 后退一小时 |
| `8` / `9` | 降低 / 提高自由城的间接光强度 |
| `*` | 在两套外观和原主角之间切换 |

**加载中断时**　在同一目录另开终端，运行 `python -B -X utf8 pulse16.py` 查看进度。仅当游戏仍在运行且原控制终端已关闭时，使用 `python -B -X utf8 start16.py --resume` 续载。若游戏已退出，重新选择启动模式。直接运行 `vodka.exe` 或只复制插件会缺少地图加载步骤。

### 测试状态

快速驶入新街区时，集中补车和加载行人可能引起掉帧。桥上车流由模组管理，原地图的导航可能不会规划这条跨海路线。远处灯光的实际可见距离受天气、楼宇遮挡和视角影响。

如果遇到问题，请在 [Issues](https://github.com/LCPD15/GTAVI-IV/issues) 里附上位置、行驶方向、游戏内时间、分辨率和人车档位。两张相同位置、不同视角的截图尤其有助于定位闪烁。分享日志前请去掉个人路径和账号信息。

<a id="gallery"></a>
## 实机画廊 / Gallery

| 海岸入口 · Coastal approach | 海峡主跨 · Main span |
| --- | --- |
| ![自由城方向的路牌 / The turnoff for Liberty City](docs/images/approach.png) | ![从车道看向主塔 / The pylons from the road](docs/images/on-deck.png) |
| **午后街景 · Afternoon traffic** | **入夜后 · After dark** |
| ![街口的行人与车辆 / Pedestrians and vehicles at street level](docs/images/street.png) | ![夜间的车灯与广告牌 / Headlights and billboards](docs/images/after-dark.png) |
| **海湾窗光 · Across the bay** | **夜间返程 · Return crossing** |
| ![对岸的窗光与悬索桥 / Illuminated towers along the waterfront](docs/images/skyline.png) | ![返回原海岸的车流 / Traffic heading back to the coast](docs/images/return.png) |

![夜幕下的时代广场 / Star Junction after dark](docs/images/star-junction.png)

<sub>开发中版本的游戏内截图。画面可能随版本更新。 / In-game captures from development builds. Details may change.</sub>

<a id="en"></a>
## English

GTAVI-IV is an unofficial map mod for GTA VI that connects the original coastline to Liberty City. Drive across the bay, follow the waterfront into town and head south toward Star Junction. The skyline across the water and the traffic waiting under the elevated tracks are part of the same drive.

### Take the crossing

1. Look for the **Liberty City** turnoff on the coastal highway. If you use a coordinate viewer, the approach is near `-544, -3016`.
2. Cross the shipping channel on a **1.42 km** cable-stayed bridge with one lane in each direction. Watch for cross traffic where it meets the waterfront street near `109, -4186`.
3. Continue south to **Star Junction** in Algonquin, near `156, -5626`. Try the same drive around sunset to see the windows and signs light up.

The current build covers districts on two islands. Vehicles and pedestrians stream in along local streets, with working signals at intersections and traffic in both directions on the bridge. Window lighting follows the in-game clock. Groups of distant lights trace the street network while nearby lamps illuminate the road.

<a id="install-en"></a>
### Manual installation

You need the complete two-island test build. GitHub’s **Download ZIP** does not include the map, plugins, game or runtime.

1. **Prepare your game.** On Windows, use your own licensed, compatible game and matching runtime. Enter single-player once to create a local save, quit, then back up your saves. The test build uses a separate player directory. Leave your original game files in place.
2. **Extract the complete build** to a writable NTFS volume. Keep all parent folders intact. The map assets take about 13 GiB. Allow at least another 17 GiB on the cache drive for a first launch. Use matching versions of the map and plugins.
3. **Open the launch directory.** Navigate to `city14\twin16` in File Explorer, type `powershell` in the address bar and press Enter. Run all commands below there. Compare your files with the [directory tree above](#layout). Under `player/mods/loose`, the three stream folders contain 237 map files, 2 signal files and 17 bridge and lighting files.
4. **Set up Python.** This build was tested with 64-bit Python 3.14. Install the dependencies and print the expected game directory, save template directory and initial configuration file. All three paths should exist.

```powershell
python -m pip install numpy pillow
python -B -c "import runtime16 as r; print(r.GAME, r.SEED, r.INI, sep=chr(10))"
```

5. **Check the paths and map files.** This development build verifies its scripts and configuration. If the paths point to another computer, obtain a build configured for your installation. Only if `fhtest/stream` is missing or empty and the original map files are present, use the following command to create 237 hard links on the same volume. Skip it if the links are already in place.

```powershell
python -B -c "import runtime16 as r; r.stage(r.load(r.CATALOG))"
```

6. **Verify the installation.** A successful check reports 195 collision blocks and 42 detail blocks. If you see “地图引用已变动”, your extractor may have made independent copies. Extract the complete build to a fresh folder with hard links preserved.

```powershell
python -B -X utf8 start16.py --full
```

### Launch and controls

Run one command per session. Start with 2K for your first drive.

| Mode | Run from the launch directory |
| --- | --- |
| 2K · 2560 × 1440 | `python -B -X utf8 start16.py --test-2k` |
| 4K · 3840 × 2160 | `python -B -X utf8 start16.py --play` |
| 4K · lighter traffic | `python -B -X utf8 start16.py --light` |

Select **PLAYER** or the account selector at the bottom right once. After loading your save, stand still on foot, keep the game in focus and leave the terminal open. Wait for **自由城 · 加载完毕** in the lower left. If you arrive in Liberty City automatically, head north to the waterfront to cross back toward the original coast.

| Numpad | Action |
| --- | --- |
| `+` / `−` | Move the clock forward / back one hour |
| `8` / `9` | Decrease / increase indirect lighting in Liberty City |
| `*` | Cycle between two outfits and the original player character |

**If loading stops**, open a second terminal in the same directory and run `python -B -X utf8 pulse16.py` to check progress. Use `python -B -X utf8 start16.py --resume` only if the game is still running and the original control terminal closed. If the game exited, start a new session. Launching `vodka.exe` directly or copying only the plugins skips the map setup.

### Testing notes

Entering a district at speed can cause frame drops while vehicles and pedestrians load. The mod manages bridge traffic and the original GPS may miss the new crossing. Visibility at night depends on weather, intervening buildings and camera angle.

To [report an issue](https://github.com/LCPD15/GTAVI-IV/issues), include the location, direction of travel, in-game time, resolution and traffic preset. For flickering, two screenshots taken from the same spot at different angles are particularly helpful. Remove personal paths and account information from logs before posting.

---

本项目为非官方玩家作品，与 Rockstar Games 或 Take-Two Interactive 无隶属关系。游戏及相关商标归各自权利人所有。

This unofficial fan project is independent of Rockstar Games and Take-Two Interactive. Game titles and trademarks belong to their respective owners.
