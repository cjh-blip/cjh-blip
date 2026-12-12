# cjh-blip

深圳技术大学 · 光源与照明 · 24 级。做光学仿真与照明计算的自动化。

## 在做什么

**光枢 / OptiFlow** —— 把 DXF 图纸送进 DIALux 做照明计算，全链路自动化。

```
图纸（DXF） → 房间/家具/灯位识别 → 校验核对 → 驱动 DIALux 建模计算 → 合规报告
```

**当前正式发布：[v0.9.0](https://github.com/cjh-blip/optiflow-app/releases/tag/v0.9.0)** —— 独立 Windows 桌面端（WebView2 壳 + 零依赖 exe），支持图纸核对交互与暗色模式。

四个仓分工：

| 仓 | 干什么 |
|---|---|
| [optiflow-app](https://github.com/cjh-blip/optiflow-app) | 交付壳：WebView2 桌面端、HTTP 后端与 exe / 安装包打包链（tkinter 为回落） |
| [optiflow](https://github.com/cjh-blip/optiflow) | 平台层：统一语义 IR、国标判据、预估算法、工作流与报告组装 |
| [dialux-compiler](https://github.com/cjh-blip/dialux-compiler) | 解析与驱动层：DXF 解析、STF 导出，以及用 UIA 操作没有 API 的 DIALux |
| [dialux-furniture-catalog](https://github.com/cjh-blip/dialux-furniture-catalog) | 家具目录元数据清单（494 条家具 + 594 条 UI 条目） |

## 几条我认的规矩

- **不接受"看起来成功"**：预测值不写进实测字段，假状态一律堵死。
- **只决定放什么灯，不决定几盏灯**：灯位由图纸给定。
- **真机结论必须回流**：跑出来的结论变成代码默认值或测试，不停在手工链路里。

## 其他

- **[ParableHeart](https://github.com/cjh-blip/ParableHeart)** —— 把心理学论文里的抽象概念写成寓言故事。
- **[cjh-agent-skills](https://github.com/cjh-blip/cjh-agent-skills)** —— 日常在用的四个 agent skill（plan / standard-task-flow / neat-freak / prompt-forge），一套流程的四个环节。
- **[3-provinces-6-ministries-agent](https://github.com/cjh-blip/3-provinces-6-ministries-agent)** —— 用三省六部制做多 agent 协同决策的玩具。

## 工具

Zemax · Python · PowerShell/UIA · DIALux evo · AutoCAD/DXF
