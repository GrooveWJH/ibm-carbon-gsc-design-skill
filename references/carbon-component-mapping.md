# Carbon Component Mapping For GCS

以 Carbon 原生组件为默认语言。只有在 Carbon 无法表达飞控或载荷专业交互时，才做受控扩展。

## 组件映射总表

| Carbon 原生组件 | GCS 业务映射 | 允许的专业化扩展 | 绝对禁止改动或误用 |
| --- | --- | --- | --- |
| `Theme` | 全局 `white/g10/g90/g100` 切换 | 把飞控链路、地图、视频、参数区统一接到同一 token 系统 | 组件级硬编码 hex；地图区自成一套暗色；按钮和通知脱离主题 |
| `Header` + `HeaderGlobalBar` | 全局顶栏，承载 Link、RTK、Battery、Mode、Arm、Failsafe 摘要 | 紧凑放置 `Tag`、`Tooltip`、`IconButton`、单行 monospace 遥测摘要 | 透明玻璃顶栏；加高成 marketing hero；把关键状态塞进二级菜单 |
| `SideNav` | 非 live critical 的模块导航，如 Mission、Fleet、Maintenance、Logs | 支持图标、分组、未处理告警计数 | 把实时飞行关键状态做成需要展开 SideNav 才看得见 |
| `Content` + `Grid` + `Column` | 主操作台的 strict split 骨架 | 持久化列宽、上下分割比例、可恢复 workspace | 自由漂浮面板；任意拖拽遮挡地图；破坏栅格的绝对定位大卡片 |
| `Tabs` | 地图、3D、任务、载荷、参数、日志的上下文切换 | 未保存变更点、告警计数、只读状态说明 | 把危险状态仅隐藏在某个 tab；用彩虹标签强调普通 tab |
| `DataTable` | 航点批量编辑、任务队列、日志流、设备列表、参数差异对比 | sticky header、sticky first column、单位后缀、单元格验证、monospace 数值列、行级状态 `Tag` | 把行做成低密度卡片；大面积自定义渐变背景；飞行中对危险字段 blur 即提交 |
| `TreeView` | 机架层级、PID/高级参数树、节点拓扑 | 搜索、高亮 dirty state、节点级 `Tag`、参数来源标记 | hover 才出现核心编辑入口；隐藏已锁定节点原因；彩色霓虹树 |
| `StructuredList` | 固件版本对比、参数 diff、兼容性矩阵 | 增加 checksum、board id、依赖版本、只读对比标记 | 把关键兼容性结果只做成图标不写文字 |
| `SidePanel` / 右锚定 `Tearsheet` | 选中航点、设备、目标对象的精细设置 | 分组段落、局部校验、变更摘要、Apply/Discard 区域、只读 live telemetry strip | 浮动在地图中央；支持随意拖拽；用于全局导航；承载致命告警 |
| `Accordion` | 右侧参数抽屉中的分组，如 Basic、Advanced、Safety、Calibration | 记忆展开状态、组级错误数、组级 dirty state | 把致命状态、主安全提示、飞行关键链路信息放进默认折叠组 |
| `TextInput` / `NumberInput` | 参数编辑、阈值设置、航点字段 | 单位前后缀、实时范围校验、只读锁定、dirty indicator | 飞行中暴露不应可写参数；用 placeholder 替代 label；隐藏单位 |
| `Dropdown` / `ComboBox` | 飞行模式选择、设备绑定、任务模板选择 | 状态锁定、兼容性过滤、二次确认前置说明 | 用于高风险即刻执行动作；选中即执行危险操作 |
| `Button` / `ButtonSet` | 常规命令、任务控制、确认区 | 主次操作清晰分离、危险按钮隔离、附带状态说明 | icon-only danger；把 `Danger` 当普通主按钮；把 `Return` 与 `Open Logs` 并排等权 |
| `Slider` | 云台或机械臂角度、变焦、曝光、速度限制、模拟杆轴 | center snap、deadband、步进刻度、fine/coarse 模式、单位标签 | 单独承担不可逆高危确认；弹性动画；没有“一键回中” |
| `Toggle` | 非高危二值设置，如显示图层、辅助线、仿真模式 | 与 `InlineNotification` 联动说明影响范围 | 直接控制具有物理风险的动作；默认开启高风险模式 |
| `Tag` | Mode、Link、RTK、Battery health、Mission state、Param lock | 图标前缀、monospace 值、固定宽度状态位 | 用红黄绿表示非安全语义；把 `Tag` 做成可点击主按钮 |
| `InlineNotification` | 局部阻塞问题，如校验失败、参数冲突、设备离线、兼容性不满足 | `ActionableNotification` 式重试或查看详情、持久显示直到解除 | 自动消失；用于仅记录日志；视觉上做成赛博警报条 |
| `ToastNotification` | 常规日志、导出完成、任务保存成功、低风险后台事件 | 时间戳、对象名、跳转日志链接 | 承载失联、飞控故障、刷写失败等高危状态；高危信息自动消失 |
| `Modal` | 不可逆最终确认、致命故障阻断、强制 operator acknowledgement | 风险摘要、对象上下文、后果说明、typed confirm 或 slider confirm | 日常参数调节；持续占用主界面编辑；多个 modal 叠罗汉 |
| `ProgressIndicator` | OTA 固件刷写、节点校准、预飞 checklist、恢复流程 | step 级失败原因、可回看日志、板卡兼容性校验摘要 | 静默后台跑；隐藏关键步骤；不显示当前阶段锁定原因 |
| `ProgressBar` | 刷写进度、日志导出、地图缓存预处理 | 分阶段颜色、速度或剩余时间、checksum verify 阶段标记 | 用彩虹渐变；不给错误恢复路径；刷写中可任意关闭窗口 |
| `Tooltip` | 次要定义解释、单位说明、专业术语解释 | 带 keyboard focus、短句解释 | 承载核心告警、唯一的安全前提说明、唯一的模式定义 |
| `OverflowMenu` | 非高频低风险操作，如导出、复制 ID、打开详情 | 与行级对象绑定、权限过滤 | 放危险动作；把 `Kill`、`Factory reset`、`Flash` 塞进三点菜单 |
| `Tile` / `ClickableTile` / `ExpandableTile` | 仅可用于非 live mission 的总览页或维护首页摘要 | 简短摘要、跳转入口、只读 KPI | live 操作页的大卡片拼贴；悬浮盖住地图；营销式大圆角厚阴影 |

## 允许专业化扩展

- `DataTable` 的航点编辑单元格可增加单位、范围校验、dirty 状态、锁定原因、批量应用栏。
- `TreeView` 的参数节点可增加来源标记，如 `default`、`airframe preset`、`custom override`。
- `SidePanel` 可加入 `Apply`, `Discard`, `Revert to vehicle`, `Revert to preset` 四类操作区，但层级与间距必须沿用 Carbon。
- `Slider` 可加入中位吸附、deadband 区、机械限位标记、一键回中按钮。
- `ProgressIndicator` 可加 OTA 的 `Precheck`, `Flash`, `Verify`, `Reboot`, `Health check` 专业步骤说明。
- `Tag` 可绑定小型状态 icon，但颜色仍必须服从 Carbon 语义，不得自造荧光色系。

## 绝对禁止改动

- 改写 `Header` 成透明、模糊、漂浮、带大背景图的顶部区域。
- 把 `Danger`, `Warning`, `Success` 从安全语义扩展成普通品牌色或装饰色。
- 把 `DataTable`、`StructuredList` 替换成低信息密度大卡片，尤其是在实时操作与维护批处理界面。
- 移除 Carbon 焦点描边、键盘可达性、禁用态、错误态的默认可见性。
- 把 `InlineNotification` 或 `Modal` 改成“几秒后自己消失”的高危消息。
- 让 `SidePanel` 成为地图上的漂浮检查器窗口。
- 用 `Tooltip`、`Popover`、hover-only affordance 承载关键状态或危险动作入口。
- 用自定义动效把 Carbon 的克制交互变成游戏或消费级的“爽感”反馈。
