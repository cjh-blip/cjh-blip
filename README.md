### cjh-blip

光学仿真与照明计算自动化，以及定向越野工具链。

#### 光枢 / OptiFlow
`DXF 图纸 / 3D 房间` → `空间与灯位识别` → `选灯与离线光度预估` → `DIALux 批量换型计算` → `GB/T 50034 合规报告`

* **[optiflow-app](https://github.com/cjh-blip/optiflow-app)**（[在线官网 & 3D 沙盒](https://cjh-blip.github.io/optiflow-app/)）：WebView2 桌面端、Room3D 离线房间设计、多模态视觉审图与零依赖 `.exe` 打包链
* **[optiflow](https://github.com/cjh-blip/optiflow)**：统一语义 IR、国标条文 RAG、离线 IES/DALI 调光、在线网关与断点续跑
* **[dialux-compiler](https://github.com/cjh-blip/dialux-compiler)**：DXF 解析、STF 导出与 UIA 驱动无 API 的 DIALux evo
* **[dialux-furniture-catalog](https://github.com/cjh-blip/dialux-furniture-catalog)**：家具目录元数据清单（494 条家具 + 594 条 UI 条目）

#### 定向越野 / Orienteering
`地图解析与定线` → `.ppen / IOF XML 3.0 / O-SIM 导出` → `轨迹对齐 / PK 复盘` → `三脚架锁定 MP4 视频`

* **[O-Replay](https://github.com/cjh-blip/O-Replay)**（[在线使用](https://cjh-blip.github.io/O-Replay/)）：100% 本地浏览器端定向越野轨迹复盘、多人 PK 对比、DP 自动吸点与三脚架锁定 H.264 MP4 导出
* **[orienteering-course-setter](https://github.com/cjh-blip/orienteering-course-setter)**：锦标赛级定向越野路线设计 skill（ISOM/ISSprOM 地图解析、IOF 2024/2018 检查点说明、`.ppen` / IOF XML 3.0 / O-SIM 导出）

`Zemax` · `DIALux evo` · `AutoCAD / DXF` · `Python` · `PowerShell / UIA` · `JavaScript / Canvas`
