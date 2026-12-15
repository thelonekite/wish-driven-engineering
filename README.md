# Wish-Driven Engineering

一套面向代码代理的“高质量许愿式编程”工程规范 Skill，同时兼容 **Claude Code** 与 **Antigravity**（CLI、App、IDE）。

核心理念很直接：你只管提出需求、拍板用户体验并确认高风险边界；技术选型、实现、真实环境验证和独立审阅由代理按分级规范自主完成，最后交付可运行、可试用的结果。

## 规范结构

本 Skill 采用渐进式按需加载：会话开始时仅暴露 `SKILL.md` 的名称与简介，命中后再按任务规模读取 `references/` 中对应的专项规范，避免无关规则挤占上下文。

```text
wish-driven-engineering/
├── .antigravity-plugin/
│   └── plugin.json                        # Antigravity 插件清单
├── .claude-plugin/
│   ├── plugin.json                        # Claude Code 插件清单
│   └── marketplace.json                   # Claude Code 插件市场配置
└── skills/
    └── wish-driven-engineering/
        ├── SKILL.md                       # 入口路由与任务分级
        └── references/
            ├── requirements.md            # 需求澄清（一轮问清、高风险单列、需求冻结）
            ├── baseline.md                # 工程基线（工作目录、仓库笔记、盲测决策、契约、全栈走通与独立审阅）
            ├── naming.md                  # 命名规范与术语表
            ├── bootstrap.md               # 新项目 0 到 1 底座清单
            ├── backend-formal.md          # 跨步骤并发与异步状态流转的形式化建模与故障注入
            ├── frontend.md                # 前端方向稿、视觉标准、交互规格与响应式检查
            ├── migration.md               # 兼容式在线数据库迁移、回填与对账
            └── production.md              # 生产可靠性、可观测性、资源边界与安全检查
```

编码、调试和验证由当前主代理直接完成，不拆分编码子代理；只在**关键技术决策盲测**、**前端方向稿推荐**和**零实现上下文的独立审阅**时拉起独立子代理。所有子代理默认沿用当前模型与当前推理强度，显式指定或环境另行配置时除外。

## 安装方式

### 一、在 Claude Code 中安装

#### 方式 1：通过插件市场安装（推荐）

在 Claude Code 会话中依次运行：

```text
/plugin marketplace add thelonekite/wish-driven-engineering
/plugin install wish-driven-engineering@wish-driven-engineering
```

#### 方式 2：使用通用 Agent Skills CLI 安装

```bash
# 默认仅对当前项目生效；加上 -g 可全局安装
npx skills add thelonekite/wish-driven-engineering
```

#### 方式 3：手动安装为本地 Skill

将 `skills/wish-driven-engineering` 目录复制到以下任一位置即可生效：

- 全局生效（所有项目）：`~/.claude/skills/wish-driven-engineering/`
- 仅当前项目生效：`<项目根目录>/.claude/skills/wish-driven-engineering/`

```bash
rm -rf /tmp/wish-driven-engineering ~/.claude/skills/wish-driven-engineering
git clone --depth 1 https://github.com/thelonekite/wish-driven-engineering.git /tmp/wish-driven-engineering
mkdir -p ~/.claude/skills
cp -r /tmp/wish-driven-engineering/skills/wish-driven-engineering ~/.claude/skills/
```

Windows PowerShell：

```powershell
Remove-Item -Recurse -Force -ErrorAction SilentlyContinue "$env:TEMP\wish-driven-engineering", "$HOME\.claude\skills\wish-driven-engineering"
git clone --depth 1 https://github.com/thelonekite/wish-driven-engineering.git "$env:TEMP\wish-driven-engineering"
New-Item -ItemType Directory -Force -Path "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse -Force "$env:TEMP\wish-driven-engineering\skills\wish-driven-engineering" "$HOME\.claude\skills\"
```

---

### 二、在 Antigravity 中安装

#### 方式 1：通过 Antigravity CLI 插件命令安装（推荐）

安装后会在 Antigravity CLI、App 和 IDE 之间自动同步：

```bash
agy plugin install https://github.com/thelonekite/wish-driven-engineering
```

验证安装状态：

```bash
agy plugin list
```

#### 方式 2：使用通用 Agent Skills CLI 安装（务必加 `--copy`）

```bash
# 默认仅对当前项目生效；加上 -g 可全局安装
npx skills add thelonekite/wish-driven-engineering --copy
```

> **注意**：`npx skills add` 默认会把实体文件放在 `.agents/skills/`（加 `-g` 全局安装时放在 `~/.agents/skills/`），并在各目标代理目录中建软链接。在启用了系统保护边界的 Antigravity 环境中，全局安装产生的软链接指向 `~/.agents/` 时，`read_file` 解析软链接会被拦截（`Matches hardcoded system protection boundary rule`），导致代理无法读取 `SKILL.md` 和 `references/` 正文。加上 `--copy` 直接写入实体目录即可避免该问题。

#### 方式 3：手动复制为本地实体 Skill

请直接复制实体文件，不要软链到 `~/.agents/skills/`。将 `skills/wish-driven-engineering` 目录复制到以下任一发现路径：

- 全局生效（Antigravity App、CLI、IDE 通用）：`~/.gemini/config/skills/wish-driven-engineering/`
- 仅当前项目生效（可随项目提交共享给团队）：`<项目根目录>/.agents/skills/wish-driven-engineering/`

macOS / Linux：

```bash
rm -rf /tmp/wish-driven-engineering ~/.gemini/config/skills/wish-driven-engineering
git clone --depth 1 https://github.com/thelonekite/wish-driven-engineering.git /tmp/wish-driven-engineering
mkdir -p ~/.gemini/config/skills
cp -r /tmp/wish-driven-engineering/skills/wish-driven-engineering ~/.gemini/config/skills/
```

Windows PowerShell：

```powershell
Remove-Item -Recurse -Force -ErrorAction SilentlyContinue "$env:TEMP\wish-driven-engineering", "$HOME\.gemini\config\skills\wish-driven-engineering"
git clone --depth 1 https://github.com/thelonekite/wish-driven-engineering.git "$env:TEMP\wish-driven-engineering"
New-Item -ItemType Directory -Force -Path "$HOME\.gemini\config\skills" | Out-Null
Copy-Item -Recurse -Force "$env:TEMP\wish-driven-engineering\skills\wish-driven-engineering" "$HOME\.gemini\config\skills\"
```

在运行中的 Antigravity CLI 会话里，安装完成后执行 `/skills reload` 即可无需重启立即加载。

## 使用方法

- **显式调用**：在 Antigravity 或通过手动、`npx skills` 安装的 Claude Code 中，输入 `/wish-driven-engineering` 后接需求描述；在通过插件市场安装的 Claude Code 中，斜杠命令带插件命名空间，为 `/wish-driven-engineering:wish-driven-engineering`。
- **自动触发**：直接用自然语言描述新项目、新功能、页面改造或数据库迁移需求，代理会根据 `SKILL.md` 的触发说明按需加载规范，并在第一条回复中说明本次任务的分级与加载清单。
- **回复确认**：进入需求澄清后，查看需求说明草稿、推荐项和单列的高风险确认项，直接回复“按推荐”或指出修改意见即可冻结需求并转入自主实现。
- **交付后微调**：试用后对间距、文案或交互细节有调整时直接提出，代理会沿用原分支与任务工作目录快速迭代，无需重走需求澄清。

## 许可证

本项目基于 [MIT](./LICENSE) 许可证开源。
