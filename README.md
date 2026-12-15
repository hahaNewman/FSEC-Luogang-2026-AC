<div align="center">

# FSEC 2026 · Hefei Luogang Park (`v6.6 Slalom 16`)

**Assetto Corsa 赛道模组 · 合肥骆岗公园 FSEC 2026 高速避障 & 耐久赛双布局**

[![Release](https://img.shields.io/github/v/release/hahaNewman/FSEC-Luogang-2026-AC?label=Latest%20Release&color=00B894)](https://github.com/hahaNewman/FSEC-Luogang-2026-AC/releases/latest)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Assetto Corsa](https://img.shields.io/badge/Assetto%20Corsa-CSP%20Track%20Scripts-orange.svg)](#安装与使用--installation)

<p>
  <a href="https://github.com/hahaNewman/FSEC-Luogang-2026-AC/releases/download/v6.6-Slalom16/FSEC_Luogang_2026_v6_6_Slalom16_CM.zip">直接下载赛道包</a> •
  <a href="#-赛道布局与亮点--features">赛道亮点</a> •
  <a href="#-16-米绕桩与-ai-工程校验--slalom--ai">绕桩与 AI 校验</a> •
  <a href="#-实景测绘与图集--gallery">图集</a> •
  <a href="#-安装与使用--installation">安装指南</a> •
  <a href="https://github.com/hahaNewman/FSEC-E18X-Ultra-AC">配套 E18X Ultra 赛车仓库</a>
</p>

<img src="assets/images/track_endurance.png" alt="FSEC 2026 Hefei Luogang Endurance Preview" width="92%" />

</div>

---

## 📦 下载安装包 / Download

由于赛道完整 Content Manager 安装包超过 GitHub 单文件 100 MB 的 Git 推送限制，完整压缩包托管在本仓库的 **[GitHub Releases](https://github.com/hahaNewman/FSEC-Luogang-2026-AC/releases/latest)** 中：

| 赛道包 | 文件名 | 版本 | 赛道 ID | 大小 | 下载 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **FSEC 2026 合肥骆岗赛道** | `FSEC_Luogang_2026_v6_6_Slalom16_CM.zip` | `v6.6 Slalom 16` | `fsec_luogang_2026_v6_6` | ~238.6 MB | [直接下载 ZIP](https://github.com/hahaNewman/FSEC-Luogang-2026-AC/releases/download/v6.6-Slalom16/FSEC_Luogang_2026_v6_6_Slalom16_CM.zip) |

> 🏎️ **配套赛车模组**：推荐搭配独立开源仓库 **[UNNC Speeduck · E18X Vespera Ultra (`0.10.7X-Ultra`)](https://github.com/hahaNewman/FSEC-E18X-Ultra-AC)** 同场测试与圈速对比。

---

## 🏁 赛道布局与亮点 / Features

**`fsec_luogang_2026_v6_6`** 基于 2026 中国大学生电动方程式大赛（FSEC）合肥骆岗公园场地路线、实地徒步 GPS 轨迹与车手手绘赛车线联合重构，提供 **Autocross（高速避障）** 与 **Endurance（耐久赛）** 两个独立布局：

<div align="center">
  <img src="assets/images/track_autocross.png" alt="Autocross Preview" width="49%" />
  <img src="assets/images/track_endurance.png" alt="Endurance Preview" width="49%" />
</div>

### 核心规格

| 参数 | 数值 / 说明 |
| :--- | :--- |
| **地点 / 坐标** | 中国 · 合肥骆岗公园 (`31.7754984, 117.3048027`) |
| **方向 / 赛道宽度** | 逆时针 (`counter-clockwise`) · 约 `4.5 m` |
| **参考线 / AI 线长度** | 主线参考长 `1,055.0 m` · 优化 AI 走线长 `1,041.5 m` |
| **发车位 / 维修位** | 两布局均支持 **8 个发车位 + 8 个维修位** |
| **绕桩配置** | 三段开放式 16 米绕桩，共 `4 + 5 + 4` 根黄桩（桩桶无固定碰撞） |

### 双模式说明

- **Autocross（高速避障）**：Flying-lap 赛道模式，包含第一次发车与第二次发车引导环线。
- **Endurance（耐久赛）**：保留车手更换通道（Driver Change Loop）与 **3 处左侧蓝旗让车区**；配合 CSP 脚本实现动态 AI 引导、蓝旗判罚与最低 `2.1 s` 放行等待检查，确认后方来车安全再并回主线。

<div align="center">
  <img src="assets/images/layout_autocross.png" alt="Autocross Schematic" width="49%" />
  <img src="assets/images/layout_endurance.png" alt="Endurance Schematic" width="49%" />
</div>

---

## 📐 16 米绕桩与 AI 工程校验 / Slalom & AI

- **16 米绕桩几何**：黄桩可从任一侧起绕并逐根交替，进出口按首尾黄桩到边桩门中点在绕桩轴线上的投影测量：
  - **绕桩 01（去程）**：4 根黄桩，间距 `16 m`，入口 `11.57 m` / 出口 `11.42 m`
  - **绕桩 02（去程）**：5 根黄桩，间距 `16 m`，入口 `23.89 m` / 出口 `23.89 m`
  - **绕桩 03（回程）**：4 根黄桩，间距 `16 m`，入口 `27.13 m` / 出口 `27.13 m`
- **工程导出数据**：各布局 `ui` 目录内置 `cones.csv`（桩位）、`centerline.csv`（参考线）、`ai_line.csv`（导出走线及 DRe24 离线规划速度），以及 `clearances.csv`（护栏净距）。
- **日志速度复核**：AI 完成一圈后，可在 `Documents\Assetto Corsa\logs\custom_shaders_patch.log` 中搜索 `LG66_S16`，查看各段 `min_kmh`、`avg_kmh` 与 `max_kmh`（DRe24 干地桩间规划速度约 `54 km/h`）。

<div align="center">
  <img src="assets/images/track_slalom_analysis.png" alt="Slalom 16 and AI Line Analysis" width="94%" />
  <br /><br />
  <img src="assets/images/track_base_map.png" alt="Track Annotation Base Map" width="94%" />
</div>

---

## 📸 实景测绘与图集 / Gallery

<div align="center">
  <img src="assets/images/track_gps_walk.jpg" alt="GPS Walk Record at Luogang Park" width="38%" />
  &nbsp;&nbsp;
  <img src="assets/images/team_luogang_2026.jpg" alt="UNNC Speeduck at FSEC 2026" width="56%" />
  <p><em>左：合肥骆岗公园 1.05 km 实地步行 GPS 轨迹测绘 · 右：UNNC Speeduck 车队 2026 FSEC 合影</em></p>
</div>

---

## 🛠️ 安装与使用 / Installation

1. 前往 **[GitHub Releases](https://github.com/hahaNewman/FSEC-Luogang-2026-AC/releases/latest)** 下载 [`FSEC_Luogang_2026_v6_6_Slalom16_CM.zip`](https://github.com/hahaNewman/FSEC-Luogang-2026-AC/releases/download/v6.6-Slalom16/FSEC_Luogang_2026_v6_6_Slalom16_CM.zip)。
2. **安装方式（二选一）**：
   - **Content Manager（推荐）**：直接将 `.zip` 拖入 Content Manager 安装，搜索 `v6.6 Slalom 16`，选择 `Autocross` 或 `Endurance` 即可。
   - **手动安装**：将压缩包内的 `content/` 目录解压合并至 Assetto Corsa 游戏根目录。
3. **版本兼容性**：`v6.6` 使用独立目录 `fsec_luogang_2026_v6_6`，与 `v6.5` 互不冲突，**无需叠加 Pace 1 补丁**。
4. **CSP 设置**：请开启 **CSP 赛道脚本（Track Scripts）** 并允许离线物理控制，以启用动态 AI 引导、蓝旗让车与绕桩计时功能。
5. 更多细节可查看 [`docs/Track_Luogang_v6.6_Readme_CN.txt`](docs/Track_Luogang_v6.6_Readme_CN.txt)。

---

## 📂 仓库结构 / Repository Structure

```text
FSEC-Luogang-2026-AC/
├── assets/
│   └── images/                  # 赛道预览图、Autocross/Endurance 示意图、绕桩校验图、GPS 测绘与合影
├── docs/
│   ├── Track_Luogang_v6.6_Readme_CN.txt  # 赛道安装、16m 绕桩与日志复核说明
│   ├── ui_track_autocross.json  # Autocross 布局元数据
│   └── ui_track_endurance.json  # Endurance 布局元数据
├── LICENSE                      # MIT License
└── README.md
```

---

## 致谢与许可 / Credits & License

- **FSEC 2026 骆岗布局适配、16m 绕桩与 AI/脚本工程**：UNNC Speeduck / CDD'S STUDIO（[`hahaNewman`](https://github.com/hahaNewman)）
- **底层赛道环境与原始素材**：Base environment by **S.Victor** · Additional textures by **Studio 397** · Original AC base by **Berlin, Kimi and Pyplant / NRTFSAE**
- **开源协议**：本仓库文档、配置及自研脚本部分采用 [MIT License](LICENSE) 开源；底层场景素材版权归原作者所有。
