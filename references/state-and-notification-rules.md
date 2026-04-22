# State And Notification Rules

本文件定义 GCS 中状态分级、通知升级、控件锁定和 OTA 专业流程。目标是让 UI 在高强度作业下可扫描、可审计、可恢复，而不是“看起来活跃”。

## 1. 状态分级与通知组件映射

| 等级 | 适用场景 | Carbon 组件 | 是否自动消失 | 操作员是否必须响应 | 典型位置 |
| --- | --- | --- | --- | --- | --- |
| `L0 State-in-place` | 持续状态，如 `Arm`, `Mode`, `Link`, `RTK`, `Battery`, `Mission` | `Tag`、header status strip、read-only field | 否 | 不一定 | Header、side panel、object row |
| `L1 Event log` | 常规成功或低风险失败，如导出完成、缓存刷新完成、任务保存成功 | `ToastNotification` | 是，通常 4-6s | 否 | 右上或右下角固定区域 |
| `L2 Degraded / Blocking-local` | 局部阻塞、兼容性失败、参数校验失败、设备离线、载荷异常 | `InlineNotification` 或 `ActionableNotification` | 否，直至解除或显式关闭 | 通常是 | 受影响区域上方或 panel 顶部 |
| `L3 Critical decision` | 不可逆确认、飞前互锁未满足、风险动作最终确认 | `Modal` | 否 | 是 | 居中阻断，仅在执行前使用 |
| `L4 Fatal takeover` | 飞行中失联、刷写中断、致命飞控或供电故障、地理围栏强风险 | route-level 全屏接管或 full-screen fault view | 否 | 是 | 覆盖整个工作区，保留最少必要 live context |

## 2. 核心规则

- `ToastNotification` 只承载“知道即可”的事件，不承载需要用户立即决策的事件。
- `InlineNotification` 必须紧贴受影响对象或受影响流程，避免让用户在整屏寻找错误来源。
- `Modal` 只用于不可逆最终确认和高危决策；不要把普通配置编辑塞进 modal。
- `L4 Fatal takeover` 必须比普通通知拥有更高的持续性、更清晰的下一步动作、更完整的上下文。
- 任何高危故障都必须写入可回溯日志流；通知消失不等于事件消失。
- 高危状态不得只靠颜色表达，必须同时有文字、图标、对象名、时间和影响范围。

## 3. 通知文案格式

统一采用：

`[对象] [状态变化] [影响] [下一步]`

示例格式：

- `Vehicle 03 link degraded. RC backup active. Check primary radio and antenna path.`
- `Firmware v1.16.0-beta package failed compatibility check. Board FMUv6X requires bootloader >= 6.0. Update bootloader or choose another package.`

文案要求：

- 先说对象，再说状态，不要只写“失败了”。
- 对版本号、序列号、经纬度、错误码、校验值，使用 `IBM Plex Mono`。
- 不写营销式安慰语，不写拟人化语气，不写含糊词如“可能有点问题”。

## 4. Live State Lock Matrix

| 运行状态 | 必须常驻可见 | 必须禁用或锁定 | 允许但必须明确回执 | 通知升级要求 |
| --- | --- | --- | --- | --- |
| `Preflight / 未起飞` | Link、GNSS/RTK、Battery、Arm gate、Sensor health、Mission readiness | 与当前机型不兼容的参数页、未通过前置检查的 `Arm` 或 `Takeoff` | 参数编辑、校准、任务上传、载荷测试 | 前置检查失败用 `InlineNotification`，最终起飞确认用 `Modal` |
| `In-flight / 飞行中` | Flight mode、Arm、Battery、Link、EKF/GNSS health、Mission progress、Failsafe state | 固件刷写、传感器校准、机架切换、PID 批量导入、存储格式化、FCU 重启、USB 模式切换、设备解绑、危险参数即时写入 | `Return`, `Land`, `Pause mission`, 安全载荷动作、受控任务更新 | 任何链路或电源风险至少 `L2`，若威胁飞行安全升级至 `L4` |
| `Link degraded / 链路退化` | Link quality、last valid update age、backup link state、failsafe policy | 大多数写操作默认锁定；直接云台控制和高频载荷命令应受限 | 查看日志、切备链、请求低频状态刷新 | 持续 `InlineNotification`，不自动消失 |
| `Link lost / 失联` | Last known telemetry、timestamp of loss、failsafe mode、expected autonomous action | 参数写入、任务上传、校准、云台直接驱动、普通 `Arm/Disarm`、设备重启 | 只允许重连、查看 failsafe、查看最后轨迹、进入紧急处置流程 | 若飞行中失联，必须 `L4` 全屏接管；地面失联至少 `L2` |
| `RTL / Auto landing` | Current autonomous mode、estimated landing site、battery、link、obstacle status | 与自主返航或降落冲突的手工配置写入 | `Take manual control`、`Abort RTL` 仅在链路和权限满足时放行 | 保持持续状态条；若返航失败或偏差过大，升级 `L4` |
| `Maintenance lock / 维护锁定` | Device identity、firmware version、power source、maintenance owner | 飞行相关动作、武装、任务执行 | OTA、日志导出、参数同步、校准 | 维护失败用 `InlineNotification`；刷写或恢复故障用 `Modal` 或 `L4` |

## 5. 危险动作互锁

以下动作必须具备两步验证，不允许单击直达：

- `Arm`
- `Takeoff`
- `Land now`
- `Return to launch`
- `Kill / Emergency stop`
- `Reboot FCU`
- `Factory reset`
- `Flash firmware`
- `Apply parameter set to active vehicle`

互锁要求：

- 先检查前置条件并可视化列出，不满足条件时只允许查看原因，不允许强行点亮按钮。
- 最终确认必须展示对象、后果、回退难度和当前状态。
- 对 `Kill / Emergency stop` 这类真正高危动作，优先 `slider-to-confirm` 或 typed confirm，而不是普通二次按钮。
- 执行后必须区分 `command sent`, `ack received`, `executed`, `timed out`, `rejected` 五种状态；不能只显示“已点击”。

## 6. OTA 升级必须采用运维级流程

### 6.1 流程骨架

使用 `ProgressIndicator` 明确展示：

1. `Package signature`
2. `Board compatibility`
3. `Battery / voltage / thermal precheck`
4. `Storage / transport health`
5. `Parameter backup / export`
6. `Exclusive lock acquired`
7. `Flash`
8. `Verify checksum`
9. `Reboot`
10. `Post-upgrade health check`

### 6.2 页面构成

- 顶部：当前设备、当前版本、目标版本、板卡型号、Bootloader 版本、兼容性结果。
- 中部：`StructuredList` 或 `DataTable` 展示版本差异、已知 breaking changes、依赖约束。
- 右侧或底部：`ProgressIndicator` + `ProgressBar` + 当前阶段日志。
- 底部固定操作区：`Start update`, `Export params`, `Cancel before flash`, `View logs`。

### 6.3 强制规则

- 不允许“后台静默更新”。OTA 必须是显式、锁定、可追踪的操作。
- 在 `Flash` 开始后，禁止普通 `Cancel`。只允许展示明确的风险提示，不给出误导性的“可以随时关闭”。
- 刷写期间锁定：导航切换、设备断开、参数编辑、飞行操作、退出应用、切换工作区。
- 刷写前必须检查供电、温度、链路稳定性、包签名、板卡兼容性、剩余空间、参数备份。
- 刷写中任何错误都必须给出恢复建议，而不是只显示 `failed`。
- 刷写结束必须执行 `Post-upgrade health check`，检查心跳、版本回读、关键传感器健康、参数迁移结果。

### 6.4 升级失败与中断

- 包不兼容：`InlineNotification` 阻止开始，并高亮失败字段。
- 刷写失败但设备仍在线：`Modal` 给出重试、恢复包、导出日志。
- 刷写中链路中断或设备无响应：直接 `L4 Fatal takeover`，显示“不要断电 / 不要拔线 / 等待恢复或进入 recovery mode”的明确指令。
- 不允许把 OTA 失败做成几秒钟就消失的 toast。

## 7. 参数编辑与飞行状态联动

- 飞行中默认只允许查看参数，不允许批量写入。
- 若业务允许极少数 in-flight parameter change，必须单独白名单、附带风险说明，并要求显式 apply，而非 field blur 自动提交。
- 未连接或链路退化时，参数页应显示锁定原因和最后同步时间，而不是继续假装可编辑。
- 右侧参数抽屉应区分 `Vehicle values`, `Pending edits`, `Preset values`，避免用户误把草稿当实值。

## 8. 颜色与状态语义

- 红色只用于 `danger`, `fault`, `stop`, `kill`, `critical battery`, `critical link`。
- 黄色只用于 `warning`, `degraded`, `precheck needed`。
- 绿色只用于 `healthy`, `verified`, `ready`, `successful completion`。
- 蓝色与中性灰用于普通交互和结构层级；不要把蓝色包装成安全结论。
- 任何状态都必须有文字标签，不得仅凭点状灯号推断。

## 9. 时间与持久性

- `ToastNotification`：通常 4-6 秒，可进入日志回看。
- `InlineNotification`：持续到问题解除或用户显式关闭；若关闭后问题仍在，应能在局部状态区持续被看见。
- `Modal`：用户必须做决定才可继续。
- `L4 Fatal takeover`：仅在故障解除、任务结束或用户进入明确恢复分支后退出。

## 10. 审计与回放

以下事件必须可审计：

- 每次危险动作的发起、确认、ACK、执行结果、操作者身份、时间戳。
- 每次 OTA 的前置检查结果、开始时间、版本差异、失败阶段、恢复动作。
- 每次链路退化与失联的开始、结束、持续时间、自动保护动作。
- 每次参数写入的来源、旧值、新值、对象、是否实际生效。
