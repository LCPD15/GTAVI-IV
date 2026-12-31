# GTAVI-IV · AI 助手安装与使用指南 / AI installation and usage guide

[中文](#zh) · [English](#en) · [文件清单 / File checklist](#files) · [README](README.md)

<a id="zh"></a>
## 中文

**玩家可以把这段话发给 AI 助手**

> 请按这份指南帮我安装并验证 GTAVI-IV。完整模组包在「填写路径」，我使用「填写启动器和版本」。请先检查文件和兼容性，保留现有模组与存档。完成后告诉我哪些功能经过实机验证、哪些还没测试，以及如何撤回本次安装。

### 安装前先核对

1. 确认玩家提供了完整双岛模组包。GitHub 仓库只含文档和截图。若只有仓库下载的 ZIP，请说明缺少模组本体并询问完整包的位置。
2. 作者只在 **Vodka** 上实测过。其他启动器理论上也可能支持本模组，但尚未实测。先确认其是否支持所需的 ASI 插件、分目录加载地图资源，以及配套的场景初始化流程。无法确认时，列出缺少的条件，别猜测安装路径。
3. 确认游戏已退出。记录目标目录和已有的同名文件，备份存档及可能被替换的文件。优先使用独立目录，保留原游戏和其他模组。

### 安装与实机验证

**建筑投影检查**　使用 Vodka 时，保留光追太阳阴影的游戏默认值，避免调到高于 `Low` 的档位。若白天建筑没有投影，按 `F10` 将 **Ray-traced sun shadows** 恢复为 `Default`，再将普通 **Sun shadow quality** 换一档并调回，保持同一视角复查。

1. 在支持硬链接的磁盘上解压完整包，保留目录结构和地图硬链接。定位包内的 `player/mods/`，对照[文件清单](#files)逐项核对。使用同一版本的配套配置。只有插件或地图文件时，无法完成场景初始化。
2. 使用完整包提供的模组入口进入单人模式。若玩家只授权安装，就在文件核对后停下，并将实机验证标为待测。
3. 保持角色步行站稳。等左下角出现 **自由城 · 加载完毕**。若未出现，检查本次运行的 `FirstHomeMount.log`，参照[日志示例](#logs)定位加载停在哪一步。不要使用上一局的成功记录判断本局。
4. 从原海岸公路约 `-544, -3016` 或自由城北岸约 `109, -4186` 上桥。检查桥面碰撞和双向车流。在时代广场约 `156, -5626` 用小键盘 `+` / `−` 每次调整一小时，观察入夜后的窗光、招牌和街灯。测试完恢复原来的游戏时间。
5. 下车站稳并关闭菜单，逐次按小键盘 `*`，等待每次切换完成。预期顺序为 **原主角 → Niko 运动夹克套装 → Niko 飞行夹克套装 → 原主角**。小键盘 `8` / `9` 分别降低和提高间接光，测试后恢复原值。

**交付与撤回**　报告实际使用的启动器、文件核对结果、游戏内验证结果和未测项目。若需撤回，退出游戏，按安装记录恢复备份，移走本次新增的模组文件。保留玩家的存档和其他模组。

<a id="files"></a>
## 文件清单 / File checklist

以下为当前双岛测试版的主要文件，路径相对于 `player/mods/`。若其他版本附带清单，请按该版本核对。

These are the main files in the current two-island test build, relative to `player/mods/`. For a different build, follow its own manifest.

| 文件或目录 / Path | 预期内容 / Expected contents |
| --- | --- |
| `FirstHomeMount.asi` | 场景与交通 / Scene and traffic |
| `Bounce16.asi` | 间接光 / Indirect lighting |
| `HourKeys.asi` | 时间调整 / Clock controls |
| `NikoCycle.asi` | Niko 两套服装与原主角 / Both Niko outfits and the original protagonist |
| `loose/fhtest/stream/` | 237 × `.zdr` · 双岛地图 / Map |
| `loose/city17/stream/` | 2 × `.zdr` · 信号灯组件 / Traffic signal parts |
| `loose/city19/stream/` | 17 × `.zdr` · 3 个桥段和 14 组远景灯光 / 3 bridge sections and 14 distant light groups |

<a id="logs"></a>
### 日志示例 / Log examples

下表截取自一次成功加载。它们可以帮助定位问题，仍需进游戏确认实际表现。

These excerpts from a successful session help diagnose loading. Verify gameplay separately.

| `FirstHomeMount.log` | 含义 / Meaning |
| --- | --- |
| `LC19 arrays active deck=3 distant=14` | 桥段与远景灯组已激活 / Bridge and distant lights active |
| `R202 mount16 complete core=195 detail=42 props=72` | 主地图加载完成 / Map load complete |
| `R202 near ready` | 近处街具已就绪 / Nearby street props ready |

<a id="en"></a>
## English

**A prompt players can send to their AI assistant**

> Please use this guide to install and verify GTAVI-IV. My complete mod package is at [path] and I use [launcher and version]. Check the files and compatibility first. Preserve my existing mods and saves. Tell me what you verified in-game, what remains untested and how to undo the installation.

### Before installation

1. Locate the complete two-island mod package. This GitHub repository contains only documentation and screenshots. If the player only has the repository ZIP, explain what is missing and ask where the full build is located.
2. The author tested **Vodka** only. Other launchers may work in principle but remain untested. Check support for the required ASI plugins, separate map streaming directories and the build’s scene initialization process. If uncertain, identify the missing requirements before choosing an install location.
3. Confirm that the game is closed. Record the destination and any matching files already there. Back up saves and any files that may be replaced. Prefer a separate folder and preserve the original game and other mods.

### Install and verify

**Building shadows**　In Vodka, keep ray-traced sun shadows at the game default and avoid levels above `Low`. If buildings cast no shadows in daylight, open `F10`, set **Ray-traced sun shadows** to `Default`, then change **Sun shadow quality** by one step and back. Check again from the same viewpoint.

1. Extract the complete build to a volume that supports hard links. Preserve the directory structure and map hard links. Find `player/mods/` and use the [file checklist](#files). Keep the matching configuration. Plugins or map assets alone cannot initialize the scene.
2. Use the mod entry point supplied with the complete build to enter single-player. If the player authorized installation only, stop after checking the files and mark gameplay as untested.
3. Stand still on foot. Wait for **自由城 · 加载完毕** (Liberty City loaded) in the lower left. If it never appears, compare the current session’s `FirstHomeMount.log` with the [log examples](#logs). Check the timestamps to avoid reading a previous session.
4. Approach the bridge from the original coast near `-544, -3016` or the Liberty City waterfront near `109, -4186`. Check deck collision and two-way traffic. At Star Junction near `156, -5626`, use numpad `+` / `−` to change time in one-hour steps. Check windows, signs and streetlights after dark, then restore the original time.
5. Stand still on foot and close all menus. Press numpad `*` once per change and wait for each transition. Expect **original protagonist → Niko in a track jacket → Niko in a bomber jacket → original protagonist**. Numpad `8` / `9` decrease and increase indirect lighting. Restore the original setting after testing.

**Report and rollback**　List the launcher used, files checked, in-game results and anything untested. To roll back, quit the game, restore the backed-up files and move aside only the files added during installation. Preserve the player’s saves and other mods.
