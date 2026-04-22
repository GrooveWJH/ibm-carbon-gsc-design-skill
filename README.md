# IBM Carbon GSC Design Skill

面向 Codex/Agent 的专业 Skill，用于把无人机地面站（GCS）界面设计和实现严格约束在 IBM Carbon Design System v11 与工业级、航空航天级控制台逻辑之内。

这个 Skill 的目标不是“做一套好看的 Carbon 风格 UI”，而是强制代理在处理 GCS 任务时遵守一套严肃的设计与交互纪律：

- 贴紧 Carbon token、组件和层级系统
- 保持工业控制台的信息密度、可扫描性和操作安全性
- 避免消费级玩具风、游戏 HUD 风、赛博朋克风和营销大卡片风格
- 对危险动作、状态锁定、通知升级和 OTA 流程施加明确约束

## 适用场景

- 生成或重构 GCS 桌面 UI 代码
- 设计遥测监控、任务规划、参数配置、日志回放、载荷控制、OTA 升级界面
- 评审 Figma、原型、截图、PR、组件 API
- 判断一个方案是否偏离 IBM Carbon 与工业控制台规范

## 不适用场景

- 营销官网或品牌展示页
- 游戏化 cockpit 概念稿
- 明确要求偏离 Carbon 的视觉探索
- 与操作员界面无关的纯后端任务

## 安装

把仓库克隆到 Codex 技能目录，例如：

```bash
git clone https://github.com/GrooveWJH/ibm-carbon-gsc-design-skill.git \
  "${CODEX_HOME:-$HOME/.codex}/skills/ibm-carbon-gsc-design"
```

如果本地已经有目录，也可以直接把仓库内容同步到现有 Skill 目录。

## 使用

在任务中显式调用：

```text
Use $ibm-carbon-gsc-design to design, implement, or review a UAV ground control station UI with strict IBM Carbon v11, aerospace-console safety logic, and zero consumer-style drift.
```

## 目录结构

```text
ibm-carbon-gsc-design/
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    ├── anti-patterns.md
    ├── carbon-component-mapping.md
    ├── review-checklist.md
    └── state-and-notification-rules.md
```

## 核心内容

- `SKILL.md`
  定义触发条件、适用范围、核心约束、执行顺序和默认实现立场。

- `references/carbon-component-mapping.md`
  定义 Carbon 原生组件如何映射到 GCS 业务场景，以及哪些扩展允许、哪些绝对禁止。

- `references/state-and-notification-rules.md`
  规定状态分级、通知升级、飞行状态锁定、危险动作互锁和 OTA 运维级流程。

- `references/anti-patterns.md`
  明确列出不可接受的视觉与交互反模式，并解释其对可扫描性和安全性的破坏。

- `references/review-checklist.md`
  作为代理自检和代码评审门禁使用。

## 设计立场

这个 Skill 强制以下方向：

- 双主题必须从底层支持
- 主界面必须采用严格分屏布局，而不是 floating panels
- 关键遥测和跳变数字必须使用 `IBM Plex Mono`
- 红黄绿语义色只能用于真正安全状态
- 高风险动作必须两步验证
- 日常参数编辑必须进入右侧 `SidePanel` 或 `Tearsheet`
- 动画必须克制，优先生产力而非装饰

## 仓库说明

这个仓库是 Skill 发布仓库，因此包含 `README.md` 以便公开说明，但 Skill 本体仍保持精简，核心规则集中在 `SKILL.md` 与 `references/` 中。
