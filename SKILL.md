---
name: ibm-carbon-gsc-design
description: 严格约束 UAV ground control station 的 IBM Carbon Design System v11 风格、工业控制台布局、状态建模、通知策略和安全交互。Use when Codex needs to 生成或重构桌面级 GCS UI 代码、设计主控台信息架构、评审设计稿/截图/PR、实现遥测面板/任务规划/参数配置/OTA 升级/告警流程，或判断某个方案是否偏离 Carbon 与航空航天级控制台规范。
---

# IBM Carbon GSC Design

Treat Carbon as mandatory operating law, not loose inspiration.

## Read Order

- 在提出任何视觉方向前，先读 `references/anti-patterns.md`。
- 在选择组件、布局骨架、面板组织方式前，先读 `references/carbon-component-mapping.md`。
- 只要涉及飞行状态、链路、OTA、风险指令、通知升级、控件锁定，就读 `references/state-and-notification-rules.md`。
- 在输出 UI 代码、评审设计稿、提交 review 结论前，必须跑 `references/review-checklist.md`。

## Apply This Skill To

- 设计或实现 GCS 的桌面主控台、任务规划、遥测监控、机队总览、参数维护、日志回放、载荷控制、OTA 升级。
- 评审 Figma、截图、原型、组件 API、PR，判断是否真正符合 IBM Carbon v11 与工业控制台逻辑。
- 把已有 UI 从消费级、游戏化、玩具化、营销化风格，纠偏回严肃、可扫描、可操作、可审计的控制台体系。
- 为 React、Electron、Qt WebEngine 或其他桌面壳层定义统一的 Carbon token、布局壳层、状态语义和危险动作防误触机制。

## Do Not Apply This Skill To

- 营销官网、品牌宣传页、插画型 onboarding、展会概念演示页。
- 纯后端任务，且结果不会影响操作员界面与控制流程。
- 明确要求偏离 Carbon 的品牌探索、赛博朋克视觉实验、游戏 HUD 风格概念稿。
- 以手势和娱乐体验为主的移动 companion app；此类产品不应机械继承主 GCS 的全部约束。

## Non-Negotiable Contract

1. 从架构层支持 `Light` 与 `Dark` 双主题，不得后补。
2. 亮色模式优先 `white` / `g10`，暗色模式优先 `g90` / `g100`，适配户外强光与暗光控制室。
3. 必须使用 Carbon Design Tokens，不得用即兴 `#hex` 颜色替代语义 token。
4. 优先使用 `$background`, `$background-inverse`, `$layer-01`, `$layer-02`, `$layer-03`, `$text-primary`, `$text-secondary`, `$border-subtle-01`, `$border-strong-01`, `$focus`, `$link-primary`, `$support-error`, `$support-warning`, `$support-success`。若仓库仍使用 `$ui-background` 等旧别名，保持语义等价，不得混用自造变量。
5. 主布局必须是 `Strict Grid Split`：左/中为地图或 3D situational view，右为对象、任务、参数控制，底部为日志、时间线或次级诊断。禁止用浮动卡片遮挡核心视野。
6. 全局顶栏必须紧凑、常驻，持续显示链路质量、GNSS/RTK、电量、飞行模式、Arm 状态、任务或失效保护摘要。
7. `IBM Plex Sans` 用于一般 UI 文本；`IBM Plex Mono` 强制用于遥测、经纬度、姿态角、时间戳、版本号、ID、日志码、会跳动的数字；如技术栈支持，再叠加 tabular numerals。
8. `Danger`、`Warning`、`Success` 只用于飞行器物理健康与安全语义，不得拿来装饰导航、tabs、普通按钮、普通图表。
9. 高风险动作必须两步验证并带状态互锁。`Arm`, `Takeoff`, `Land`, `Return`, `Kill`, `Emergency stop`, `Reboot FCU`, `Flash firmware`, `Factory reset` 均禁止单击即执行。
10. 参数编辑必须落在右侧 `SidePanel` 或右锚定 `Tearsheet`，不得用中心 `Modal` 作为日常配置容器。
11. 动画总时长通常不超过 `200ms`，只服务状态反馈、面板进出、确认回执，严禁弹性、漂浮、缩放秀、视差和装饰性过场。
12. 先用 Carbon 原生组件建模，再做专业化扩展。扩展必须服从 Carbon，不得反客为主。
13. 若用户要求与 Carbon 或工业安全逻辑冲突，不要默许漂移。明确指出冲突，并改写成 Carbon 合规方案。

## Operating Procedure

1. 先把当前任务归类为 `live operations`、`mission planning`、`maintenance`、`payload control`、`fleet monitoring` 或 `post-flight analysis`。
2. 识别哪些信息必须常驻可见，哪些命令可逆，哪些命令不可逆。
3. 先搭 `Header`、`HeaderGlobalBar`、`Content`、`Grid`、`Column`、`SideNav` 的壳层，再填局部组件。
4. 任何主要交互先映射到 Carbon 原生组件，再判断是否需要专业化扩展。
5. 在视觉打磨前先写清控件锁定、通知升级、危险动作确认链路。
6. 同时验证 light/dark 双主题、数字排版稳定性、语义色克制和键盘焦点可见性。
7. 用 `references/review-checklist.md` 作为阻塞门；未通过不得宣称完成。

## Implementation Defaults

- 优先使用 `@carbon/react` 与 Carbon 官方 token/theme 机制，不要复制一个“长得像 Carbon”的私有组件库。
- 若输出原生 DOM/CSS，优先沿用 Carbon class family：`cds--header`, `cds--header__global`, `cds--content`, `cds--grid`, `cds--row`, `cds--col-*`, `cds--tabs`, `cds--side-panel`, `cds--data-table`, `cds--tag`, `cds--inline-notification`, `cds--modal`, `cds--progress`。
- 推荐壳层：`Theme` + `Header` + `HeaderGlobalBar` + `Content` + `Grid` + `Column` + `Tabs` + `SidePanel` 或 `Tearsheet`。
- 推荐状态表达：`Tag` 表示 concise state，`InlineNotification` 表示局部阻塞或降级，`ToastNotification` 表示可恢复的完成或日志提示，`Modal` 或 route-level takeover 表示致命故障或不可逆确认。
- 推荐数据工作面：`DataTable` 用于航点、日志、设备、参数 diff；`TreeView` 用于层级参数树；`StructuredList` 用于版本与兼容性对比；`ProgressIndicator` + `ProgressBar` 用于 OTA 和校准流程。
- 推荐控制件：`Slider` 用于连续轴控制，支持 deadband、center snap、fine/coarse 标尺；危险动作按钮与常用按钮分组隔离。
- 关键状态不得只靠 hover、tooltip、popover 暴露；关键控件不得只在 hover 时出现。
- 层级尽量浅：`background -> layer-01 -> layer-02 -> layer-03`。避免重阴影、多层玻璃和悬浮深度堆叠。

## Review Posture

Reject any output that:

- 看起来像游戏 HUD、赛博朋克面板、消费级无人机玩具 App、营销大卡片仪表板。
- 把 live mission 主界面做成悬浮窗拼贴。
- 滥用红黄绿和炫光，把普通状态伪装成高危状态。
- 把飞行安全状态塞进 accordion、tooltip、tab 二级页或 hover 层。
- 允许危险动作单击执行，或在飞行中暴露不该开放的写操作。
- 把 `Modal` 当作普通参数抽屉使用。
- 在 light/dark 主题下对比度不一致，或数字换位时产生明显视觉抖动。
