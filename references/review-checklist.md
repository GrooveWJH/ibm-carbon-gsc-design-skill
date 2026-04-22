# Review Checklist

任何 UI 代码、设计稿、PR、截图评审，在输出结论前都要过这份清单。只要有 `Critical` 项未满足，就不得通过。

## A. 适用性与结构

- [ ] `Critical` 当前任务确实属于 GCS/operator-facing UI，而不是营销页或概念秀。
- [ ] `Critical` 主界面是否采用 `Strict Grid Split`，而不是 floating panels over map/video。
- [ ] `Critical` 全局顶栏是否常驻且紧凑，是否持续展示 link、RTK、battery、mode、arm、failsafe 摘要。
- [ ] 是否先搭壳层，再填内容，而不是先堆卡片再补导航。
- [ ] live operations、maintenance、planning、payload 等场景是否被清晰区分。

## B. Carbon 一致性

- [ ] `Critical` 是否优先使用 `@carbon/react` 原生组件，而不是自造一个“像 Carbon”的外观层。
- [ ] `Critical` 是否以 Carbon tokens 驱动主题与配色，而不是散落的 hex 常量。
- [ ] 是否保持 `background -> layer-01 -> layer-02 -> layer-03` 的清晰层级。
- [ ] 是否保留 Carbon 的焦点可见性、disabled state、error state、spacing rhythm。
- [ ] 是否避免厚阴影、透明玻璃、漂浮深度堆叠。

## C. Theme / Token 适配

- [ ] `Critical` light 和 dark 是否都可工作，且不是“只在一种主题下好看”。
- [ ] `Critical` 是否覆盖 `white/g10/g90/g100` 的语义选择。
- [ ] 是否统一使用 `$background`, `$layer-*`, `$text-*`, `$border-*`, `$focus`, `$support-*` 等语义 token。
- [ ] 若仓库仍使用 `$ui-background` 等旧 token，是否保持语义映射清晰。
- [ ] 亮色强光场景下对比度是否足够；暗色控制室场景下是否避免灰黑糊成一片。

## D. Typography 与数值稳定性

- [ ] `Critical` 遥测、经纬度、姿态角、时间戳、版本号、日志码是否使用 `IBM Plex Mono`。
- [ ] `Critical` 会持续跳变的数字是否避免宽度抖动。
- [ ] 是否对高频数据使用 monospace 列或 tabular numerals。
- [ ] 是否仍用 `IBM Plex Sans` 承载普通标签、段落、导航与操作文本。
- [ ] 是否避免在高密度数据区混入花哨字体或装饰性数字。

## E. 语义色纪律

- [ ] `Critical` 红色是否只用于真正 `Danger`。
- [ ] `Critical` 黄色是否只用于真正 `Warning` 或 `degraded`。
- [ ] `Critical` 绿色是否只用于真正 `Success`、`healthy` 或 `verified`。
- [ ] 是否避免用红黄绿装饰 tabs、图标、卡片底色、普通 CTA。
- [ ] 是否保证所有状态都同时有文字，不依赖纯颜色识别。

## F. 组件映射正确性

- [ ] `Critical` 航点、日志、设备、批处理数据是否优先用 `DataTable` 或 `StructuredList`，而不是营销卡片。
- [ ] 参数树、机架树、节点树是否优先用 `TreeView`。
- [ ] 选中对象、航点、设备的精细设置是否进入右侧 `SidePanel` 或 `Tearsheet`。
- [ ] 是否避免把普通配置塞进中心 `Modal`。
- [ ] `Tooltip` 是否只承载补充说明，而不是关键状态或唯一前提条件。

## G. 危险动作与防误触

- [ ] `Critical` `Arm`, `Takeoff`, `Return`, `Kill`, `Emergency stop`, `Flash firmware`, `Factory reset` 是否都有两步验证。
- [ ] `Critical` 是否展示动作对象、后果、前置条件、执行回执，而不是只弹一个“确认吗”。
- [ ] `Critical` 是否区分 `command sent`, `ack received`, `executed`, `timed out`, `rejected`。
- [ ] 是否把危险动作与普通动作分区，避免并列等权。
- [ ] 是否避免 icon-only danger action。

## H. 状态锁定与通知升级

- [ ] `Critical` 飞行中是否锁定固件刷写、校准、机架切换、危险参数写入、设备解绑等不应开放的写操作。
- [ ] `Critical` 失联时是否只保留重连、failsafe 查看、最后轨迹与紧急处置，而不是继续暴露普通写操作。
- [ ] `Critical` OTA 升级中是否锁定导航离开、退出应用、参数编辑、飞行操作等干扰行为。
- [ ] `ToastNotification` 是否只用于低风险可恢复事件。
- [ ] `InlineNotification` 是否持久贴近问题源，而不是自动消失。
- [ ] `Modal` 或 `L4 takeover` 是否只用于真正高危状态和不可逆确认。

## I. OTA 专项

- [ ] `Critical` OTA 是否显式展示版本对比、板卡兼容性、签名或校验、供电条件、备份状态。
- [ ] `Critical` 是否使用 `ProgressIndicator` + `ProgressBar` 展示完整阶段，而非后台静默更新。
- [ ] `Critical` 刷写开始后是否禁止误导性的随意取消与窗口关闭。
- [ ] 失败时是否给出恢复分支、日志入口、recovery mode 指引。
- [ ] 刷写结束后是否有 `post-upgrade health check`，而不是只显示“成功”。

## J. Motion 与性能

- [ ] `Critical` 动画是否控制在功能性范围内，通常不超过 `200ms`。
- [ ] 是否避免 bounce、spring、overshoot、parallax、装饰性 scale。
- [ ] 高频数据刷新是否稳定，不造成布局抖动和焦点跳变。
- [ ] 地图、视频、遥测本身已足够动态时，外围 UI 是否保持安静克制。

## K. 代码级检查

- [ ] 是否从 `@carbon/react` 导入组件，而不是复制 Carbon DOM 结构做伪造样式。
- [ ] 是否使用 `Theme` 或统一 token 注入，而不是每个组件自己判断深浅色。
- [ ] 是否明确实现禁用态、锁定原因、读写状态，而不是只改按钮颜色。
- [ ] 是否把关键状态和通知接入统一状态机，而不是零散 local state 拼贴。
- [ ] 是否为高危流程、状态锁定、通知升级写了可验证逻辑，而不是只靠视觉约定。

## L. 最终裁定

- [ ] `Critical` 整体观感是否像严肃工业或航空航天地面站，而不是消费级玩具或游戏 UI。
- [ ] `Critical` 操作者能否在 3 秒内识别当前状态、关键风险和可执行动作。
- [ ] `Critical` 若出现故障，界面是否能让人知道发生了什么、影响什么、下一步做什么。
- [ ] `Critical` 若当前输出需要上线或合并，是否可以向审查者清晰解释其 Carbon 合规依据。
