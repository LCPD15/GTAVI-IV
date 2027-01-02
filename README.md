# GTAVI-IV · 自由城 / Liberty City

![VI:IV · 重返自由城，海湾夜景、幸福女神像和 Niko / Return to Liberty City, with the bay, the Statue of Happiness and Niko](docs/images/vi-iv-cover.jpg)

**by.LCPD拉灯/LCPD15** · [LCPD15/GTAVI-IV](https://github.com/LCPD15/GTAVI-IV) · [VI:IV 标志 / Logo](docs/images/vi-iv-logo.png)

[实机画廊 / Gallery](#gallery) · [中文](#zh) · [手动安装](#install-zh) · [English](#en) · [Manual installation](#install-en)

[给 AI 助手的安装与使用说明](AI-INSTALL.md#zh) · [Installation and usage for AI assistants](AI-INSTALL.md#en)

> 本仓库提供模组说明、标志和实机截图，暂无可安装的地图包。
>
> This repository contains the guide, logo and in-game screenshots. No playable build is included.

<a id="gallery"></a>
## 实机画廊 / Gallery

![自由城的高楼与悬索桥，海湾对岸是罪恶都市的灯光 / Liberty City’s illuminated towers and suspension bridge with Vice City across the bay](docs/images/two-skylines.jpg)

**隔海相望 · Two skylines**　近处是自由城，远处是罪恶都市。 / Liberty City in the foreground, Vice City across the bay.

| 跨海大桥 · The crossing | 幸福岛上空 · Clouds over Happiness Island |
| :--- | :--- |
| ![车辆驶过蓝绿色海面上的双塔斜拉桥 / Traffic on the cable-stayed bridge above turquoise water](docs/images/coastal-bridge.jpg) | ![逆光下的幸福女神像与层层积云 / Sunlit clouds behind the Statue of Happiness](docs/images/happiness-island.jpg) |
| **过山车下 · The Screamer** | **高架列车 · The elevated train** |
| ![蓝色敞篷车身映出过山车的白色钢架，路面上落着斜影 / White coaster beams reflected in a blue convertible as it crosses the shadows](docs/images/screamer.jpg) | ![夕阳照在弯曲的铁轨和银色车厢上 / Sunset glints on the curving rails and silver train](docs/images/broker-rails.jpg) |
| **日落时分 · Broker Bridge** | **华灯初上 · Star Junction** |
| ![桥塔下的 Niko 和人行道上拉长的影子 / Niko walks through long shadows beneath the bridge towers](docs/images/broker-bridge.jpg) | ![时代广场的霓虹灯与湿路面上的车灯反光 / Neon signs and headlights reflected on the wet street at Star Junction](docs/images/star-junction-night.jpg) |

<sub>以上实机画面来自开发版录屏，已将 HDR 转为 SDR 以便网页显示。点击图片可查看大图。 / In-game frames from a development build, converted from HDR to SDR for the web. Open an image for a closer look.</sub>

<a id="zh"></a>
## 中文

GTAVI-IV 是一个面向《GTA VI》的非官方自由城地图模组。沿海岸公路驶上双塔斜拉桥，就能一路开进自由城。从海面上看见的第一排高楼，到高架桥下排队等红灯的汽车，都在同一个可驾驶的世界里。

我花了两周多把《GTA IV》的自由城地图移植到《GTA VI》，还建了一座连接两座城市的跨海大桥。我用六代里已有的自由城素材替换了部分模型和贴图，用六代原生物件替换了一批街边设施。模组负责调度行人和车辆。我也补了部分室内场景，调整了夜间灯光。

**测试进度**　我还没跑完全图，预计仍有不少 Bug。欢迎在 [Issues](https://github.com/LCPD15/GTAVI-IV/issues) 留下出问题的地点和复现步骤，也欢迎提交修复。

### 从海岸到时代广场

1. 在原地图的海岸公路上找通往 **Liberty City** 的岔路。使用坐标工具时，可以把 `-544, -3016` 当作桥头附近的参考点。
2. 沿约 **1.42 公里** 的双向桥面驶过主航道。进入自由城的一端接在临水街道，约在 `109, -4186`。出桥时留意横向来车。
3. 向南开到阿尔冈昆的时代广场（Star Junction），约在 `156, -5626`。试试日落前后走同一条街，从楼上的窗光看到路口的灯牌。

自由城目前开放两座岛屿的街区。车辆和行人沿街道分批出现，路口有信号灯，桥上有双向车流。建筑窗光随游戏时间变化，远处的街灯使用分组灯点，近处的路灯照亮路面。

<a id="install-zh"></a>
### 手动安装模组

**启动器兼容性**　我们只在 **Vodka** 上实测过本模组。其他启动器如果支持相同的插件、地图资源加载和场景初始化流程，理论上也能使用，但我们尚未测试。

以下步骤适用于已取得完整双岛测试包的玩家。需要 AI 协助时，把[安装与使用说明](AI-INSTALL.md#zh)和完整包的位置一起发给它。

1. 退出游戏，备份存档和已有的模组。将完整测试包解压到独立目录，保留原有文件夹结构和地图文件的硬链接。
2. 打开测试包内的 `player/mods/`，按下表核对模组文件。地图、插件和配套配置应来自同一版本。只复制插件或把三组地图文件混到同一目录会导致加载失败。
3. 通过完整包配套的模组入口进入单人模式后，让角色下车站稳。等左下角显示 **自由城 · 加载完毕** 再上路。如果已经在自由城，可以沿北岸街道找到桥头，反向过桥。

| 相对于 `player/mods/` 的位置 | 内容 |
| --- | --- |
| `FirstHomeMount.asi` | 加载地图、碰撞、街具与人车路网 |
| `Bounce16.asi`、`HourKeys.asi` | 调节间接光、调整游戏时间 |
| `NikoCycle.asi` | 切换游戏中 Niko 的两套服装，也可切回原主角 |
| `loose/fhtest/stream/` | 237 个双岛地图区块 |
| `loose/city17/stream/` | 2 个信号灯组件 |
| `loose/city19/stream/` | 3 个桥段和 14 组远景灯光 |

### 游戏内操作

| 数字小键盘 | 功能 |
| --- | --- |
| `+` / `−` | 游戏时间前进 / 后退一小时 |
| `8` / `9` | 降低 / 提高自由城的间接光强度 |
| `*` | 依次切换为 Niko 的第一套服装 → Niko 的第二套服装 → 原主角 |

**Niko 换装**　下车站稳，关闭菜单后按数字小键盘 `*`。第一套是运动夹克、Polo 衫和工装裤，第二套是短款飞行夹克、高领衫和牛仔裤。每次切换完成后再按下一次。

### 测试状态

**建筑没有投影？** 在 Vodka 中，按 `F10` 将 **Ray-traced sun shadows（光追太阳阴影）** 调到高于 `Low` 的档位，可能会让自由城建筑的投影消失。建议保留 `Default`（游戏原值），或调回 `Low`。只改这一项，画面可能不会立即刷新。再把普通 **Sun shadow quality（太阳阴影质量）** 切换到另一档，等画面刷新后调回原来的画质。

快速驶入新街区时，集中补车和加载行人可能引起掉帧。桥上车流由模组管理，原地图的导航可能不会规划这条跨海路线。远处灯光的实际可见距离受天气、楼宇遮挡和视角影响。

如果遇到问题，请在 [Issues](https://github.com/LCPD15/GTAVI-IV/issues) 里附上模组版本、位置、行驶方向、游戏内时间和复现步骤。两张相同位置、不同视角的截图尤其有助于定位闪烁。分享日志前请去掉个人路径和账号信息。

<a id="en"></a>
## English

GTAVI-IV is an unofficial map mod for GTA VI that connects the original coastline to Liberty City. Drive across the bay, follow the waterfront into town and head south toward Star Junction. The skyline across the water and the traffic waiting under the elevated tracks are part of the same drive.

I spent a little over two weeks porting Liberty City from GTA IV to GTA VI and building a bridge between the two cities. I replaced some models and textures with Liberty City assets found in GTA VI, swapped in native street props and added mod-controlled pedestrians and traffic. I also worked on a few interiors and the city’s nighttime lighting.

**Testing is ongoing.** I haven’t covered the whole map yet, so there are likely still plenty of bugs. Please [report issues](https://github.com/LCPD15/GTAVI-IV/issues) with the location and steps to reproduce them. Fixes are welcome too.

### Take the crossing

1. Look for the **Liberty City** turnoff on the coastal highway. If you use a coordinate viewer, the approach is near `-544, -3016`.
2. Cross the shipping channel on a **1.42 km** cable-stayed bridge with one lane in each direction. Watch for cross traffic where it meets the waterfront street near `109, -4186`.
3. Continue south to **Star Junction** in Algonquin, near `156, -5626`. Try the same drive around sunset to see the windows and signs light up.

The current build covers districts on two islands. Vehicles and pedestrians stream in along local streets, with working signals at intersections and traffic in both directions on the bridge. Window lighting follows the in-game clock. Groups of distant lights trace the street network while nearby lamps illuminate the road.

<a id="install-en"></a>
### Manual mod installation

**Launcher compatibility**　We tested this mod only with **Vodka**. Other launchers may work in principle if they support the same plugins, map streaming and scene initialization. We have not tested them.

These steps apply to players who already have the complete two-island test build. For AI-assisted setup, share the [installation and usage guide](AI-INSTALL.md#en) and the location of your complete build with your assistant.

1. Quit the game and back up your saves and existing mods. Extract the complete build to a separate folder, preserving the folder structure and map file hard links.
2. Open `player/mods/` in the test build and check the files against the table below. Use the map, plugins and configuration from the same build. Keep the three stream folders separate. The plugins alone cannot load the city.
3. Use the complete build’s mod entry point to enter single-player. Stand still on foot. Wait for **自由城 · 加载完毕** (Liberty City loaded) in the lower left before driving. If you arrive in Liberty City, follow the northern waterfront to cross back to the original coast.

| Path under `player/mods/` | Contents |
| --- | --- |
| `FirstHomeMount.asi` | Map, collision, street furniture, traffic and pedestrian routes |
| `Bounce16.asi`, `HourKeys.asi` | Indirect lighting and time controls |
| `NikoCycle.asi` | Switch between Niko’s two in-game outfits and return to the original protagonist |
| `loose/fhtest/stream/` | 237 map chunks across both islands |
| `loose/city17/stream/` | 2 traffic signal components |
| `loose/city19/stream/` | 3 bridge sections and 14 groups of distant lights |

### In-game controls

| Numpad | Action |
| --- | --- |
| `+` / `−` | Move the clock forward / back one hour |
| `8` / `9` | Decrease / increase indirect lighting in Liberty City |
| `*` | Niko in outfit A → Niko in outfit B → original protagonist |

**Niko’s outfits**　Stand still on foot, close any menus and press `*` on the numeric keypad. Outfit A pairs a track jacket and polo shirt with cargo pants. Outfit B pairs a bomber jacket and turtleneck with jeans. Wait for each change to finish before pressing the key again.

### Testing notes

**Missing building shadows?** In Vodka, setting **Ray-traced sun shadows** above `Low` in the `F10` menu can make Liberty City buildings stop casting shadows. Leave it at `Default` (the game setting) or switch back to `Low`. The change may take effect only after a refresh. Switch **Sun shadow quality** to a different level, wait for the shadows to update, then restore your preferred quality.

Entering a district at speed can cause frame drops while vehicles and pedestrians load. The mod manages bridge traffic and the original GPS may miss the new crossing. Visibility at night depends on weather, intervening buildings and camera angle.

To [report an issue](https://github.com/LCPD15/GTAVI-IV/issues), include the mod version, location, direction of travel, in-game time and steps to reproduce it. For flickering, two screenshots taken from the same spot at different angles are particularly helpful. Remove personal paths and account information from logs before posting.

---

本项目为非官方玩家作品，与 Rockstar Games 或 Take-Two Interactive 无隶属关系。游戏及相关商标归各自权利人所有。

This unofficial fan project is independent of Rockstar Games and Take-Two Interactive. Game titles and trademarks belong to their respective owners.
