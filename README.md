# GTAVI-IV · 自由城 / Liberty City

[中文](#zh) · [English](#en) · [实机画廊 / Gallery](#gallery)

![跨海桥与海岸天际线 / The crossing and the coastal skyline](docs/images/crossing.png)

**by.LCPD拉灯/LCPD15** · [LCPD15/GTAVI-IV](https://github.com/LCPD15/GTAVI-IV)

<a id="zh"></a>
## 中文

GTAVI-IV 是一个面向《GTA VI》的非官方自由城地图模组。沿海岸公路驶上双塔斜拉桥，就能一路开进自由城。从海面上看见的第一排高楼，到高架桥下排队等红灯的汽车，都在同一个可驾驶的世界里。

### 从海岸到时代广场

1. 在原地图的海岸公路上找通往 **Liberty City** 的岔路。使用坐标工具时，可以把 `-544, -3016` 当作桥头附近的参考点。
2. 沿约 **1.42 公里** 的双向桥面驶过主航道。进入自由城的一端接在临水街道，约在 `109, -4186`。出桥时留意横向来车。
3. 向南开到阿尔冈昆的时代广场（Star Junction），约在 `156, -5626`。试试日落前后走同一条街，从楼上的窗光看到路口的灯牌。

自由城目前开放两座岛屿的街区。车辆和行人沿街道分批出现，路口有信号灯，桥上有双向车流。建筑窗光随游戏时间变化，远处的街灯使用分组灯点，近处的路灯照亮路面。

### 启动与操作

以下入口适用于已经配好运行环境的本地测试版。首次进入时保留启动窗口，等左下角出现「自由城 · 加载完毕」再上桥。

| 入口或小键盘按键 | 用途 |
| --- | --- |
| `Play_16.cmd` | 以 3840 × 2160 启动高密度版 |
| `Play_16_66.cmd` | 同一张地图，较低的人车密度 |
| `Test_16_2K.cmd` | 以 2560 × 1440 检查场景 |
| `Check_16.cmd` / `Status_16.cmd` | 启动前校验文件 / 查看加载进度 |
| `+` / `−` | 游戏时间前进 / 后退一小时 |
| `8` / `9` | 降低 / 提高自由城的间接光强度 |
| `*` | 在两套外观和原主角之间切换 |

### 测试状态

目前仍在开发中，仓库中的说明与截图供预览，当前说明适用于已配置好的本地版本。快速驶入新街区时，集中补车和加载行人可能引起掉帧。桥上车流由模组管理，原地图的导航可能不会规划这条跨海路线。远处灯光的实际可见距离受天气、楼宇遮挡和视角影响。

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

### Launch and controls

These shortcuts are for a configured local test build. Leave the launcher open and wait for the lower-left loading banner to reach 100% before heading onto the bridge.

| Launcher or numpad key | Action |
| --- | --- |
| `Play_16.cmd` | Start at 3840 × 2160 with the higher traffic target |
| `Play_16_66.cmd` | Use the same map with fewer vehicles and pedestrians |
| `Test_16_2K.cmd` | Inspect the map at 2560 × 1440 |
| `Check_16.cmd` / `Status_16.cmd` | Verify files before launch / check loading progress |
| `+` / `−` | Move the clock forward / back one hour |
| `8` / `9` | Decrease / increase indirect lighting in Liberty City |
| `*` | Cycle between two outfits and the original player character |

### Testing notes

The README and screenshots preview a build in development. The controls above apply to an existing local installation. Entering a district at speed can cause frame drops while vehicles and pedestrians load. The mod manages bridge traffic and the original GPS may miss the new crossing. Visibility at night depends on weather, intervening buildings and camera angle.

To [report an issue](https://github.com/LCPD15/GTAVI-IV/issues), include the location, direction of travel, in-game time, resolution and traffic preset. For flickering, two screenshots taken from the same spot at different angles are particularly helpful. Remove personal paths and account information from logs before posting.

---

本项目为非官方玩家作品，与 Rockstar Games 或 Take-Two Interactive 无隶属关系。游戏及相关商标归各自权利人所有。

This unofficial fan project is independent of Rockstar Games and Take-Two Interactive. Game titles and trademarks belong to their respective owners.
