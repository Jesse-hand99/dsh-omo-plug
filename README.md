# dsh-oh-my-agent

> 把 oh-my-openagent（OmO）的核心能力复刻进 DeepSeek Harness（DSH）的插件。

`@dsh-external/dsh-oh-my-agent` 是 DSH 的第三方插件包，不是独立应用：没有自己的服务端和入口页面，全部价值体现在改变 DSH 本身的行为——提示词注入、工具守卫、模型路由、计划审批，以及一层可观测的落盘状态。

包内分两半：Host 半（`src/*.ts` → `lib/`，注册工具、技能与 HTTP 接口）和 Client 半（`src/client/index.ts`，往 Web 端注入设置面板与会话模式下拉）。

## 它解决什么问题

长任务里模型最容易坏在四件事上：不规划就动手、规则看完就忘、声称完成却没验证、上下文一长就丢进度。这个插件把每一件都做成机制，而不是提醒。

| 问题 | 机制 |
| --- | --- |
| 不规划就动手 | `/omo-ulw-plan` 进规划模式，写入门关闭，只允许写计划产物；`/omo-start-work` 再开闸执行 |
| 规则看完就忘 | rules 引擎扫描 AGENTS.md 类文件，按会话 + 按块记账，只注入一次，支持子目录作用域 |
| 虚假完工 | Ultrawork Oracle 验证门在 pre-step 抓未验证的完成声明，反复要求独立验证 |
| 进度丢失 | boulder 笔记本按 SECTION 分区落盘，跨轮次、跨会话可续 |

## 设计取向

1. **状态全部落盘**：agent 可见的持久化统一写在 `<workspace>/.omo/`，沿用 OmO 的约定。
2. **机制优先于提示**：能做成 guard 的，就不写成叮嘱。
3. **单次投递**：规则与通知带账本和块指纹，避免每轮重复刷屏。
4. **失败可观测**：`omo_status` 与 `/api/status` 暴露 rules 条数、boulder 计数、monitor 列表。

## 架构

| 文件 / 字段 | 作用 |
| --- | --- |
| `cordis.patch.yml` | bundle patch：往 web profile 的插件名册 insert 一行 `@dsh-external/dsh-oh-my-agent` |
| `package.json` → `dsh.bundle.patch` | 声明 patch 入口 |
| `package.json` → `dsh.client` | 声明客户端注入 `@deepseek-ai/dsh-client-ui-slots`，平台 `web` |

Host 侧注入四个 Cordis 服务：`tools`、`skills`、`webServer`、`systemPrompt`（最后一个可选，缺失时降级加载）。

## 安装

```bash
# 作为插件装进 web profile
dsh plugin --profile web add /path/to/dsh-oh-my-agent

# 开发期热注入（dsh-super-injector）
dev_inject_plugin /path/to/dsh-oh-my-agent
```

需要能解析 peer 依赖：`@deepseek-ai/cordis`（>=4.0.0-rc <5）、`dsh-tools`、`dsh-llm`、`dsh-client-ui-slots`（>=0.0.1-rc <2）、`schemastery`。

## 构建

Host 与 Client 分开编译：

```bash
npm run build          # scripts/build.sh：src -> lib
npm run build:client   # scripts/build-client.sh：src/client -> lib/client.js
```

`build.sh` 不依赖源码 checkout：按序探测 `~/.dsh/profiles/node_modules` 与 `/usr/lib/node_modules/@deepseek-ai/dsh/node_modules`，把类型依赖软链进本地 `node_modules`，再用全局 `tsc` 编译。`wrap-client.mjs` 负责把客户端产物包成可注入形态。

## 配置

配置经 URL/插件声明传入，由 schemastery 校验：

| 字段 | 类型 | 默认 | 说明 |
| --- | --- | --- | --- |
| `defaultWorkspace` | string | `''` | 取不到会话 cwd 时的兜底工作区 |
| `workspaceHints` | string[] | `[]` | 工作区提示（多根场景） |
| `delegateProvider` | string | 内置默认 | 委派通道的 provider |
| `delegateFlashRoute` | string | 内置默认 | 轻量档路由 |
| `delegateHeavyRoute` | string | 内置默认 | 重型档路由 |
| `mainPrompt` | `off` / `sisyphus` / `custom` | `sisyphus` | 主会话系统提示附加段 |
| `customPromptSection` | string | `''` | `mainPrompt=custom` 时的段落文本 |
| `goalGuardOn` | boolean | `true` | 派发后台子代理期间暂停 goal 自动续跑 |

工作区解析优先级：执行 agent 的 session cwd → 环境变量 `OMO_WS` → 进程 cwd。

## 工具（22 个）

| 工具 | 说明 |
| --- | --- |
| `omo_status` | 插件与会话状态总览（rules 条数、boulder 计数、monitors 列表） |
| `omo_rules` | 规则引擎：扫描 / 查询 / 刷新 |
| `omo_scan` 系列 | 由 `api/scan` 触发规则扫描 |
| `omo_note` | boulder 笔记本的追加、更新、列举 |
| `omo_memory` | 跨会话记忆读写 |
| `omo_hashline_lines` | 读取带行哈希的行（编辑前定位用） |
| `omo_hashline_edit` | 基于行哈希提交精确编辑，避免行号漂移 |
| `omo_code_search` | ast-grep 结构化代码搜索与 AST 改写 |
| `omo_comment_check` | 注释与文档注释检查 |
| `omo_monitor` | 后台监控任务的注册与查询 |
| `omo_ultrawork` | ultrawork 计划建立与波次推进 |
| `omo_handoff` | 生成交接文档 |
| `omo_team_task` | 团队任务表读写 |
| `omo_skills` | 动态 SKILL.md 的加载与列举 |
| `omo_model_route` | 模型路由配置（分类 → 模型链） |
| `omo_session_model` | 手动切换会话模式（模式命令的兜底） |
| `omo_hooks` | hooks 自省与配置 |
| `omo_agents` | 角色名册与 brief 生成 |
| `omo_docs` | context7 文档检索 |
| `omo_look_at` | 多意图查看编排 |
| `omo_codegraph` | 代码图谱 |
| `omo_lsp` | LSP 服务管理与诊断 |
| `omo_jsonc` | JSONC 解析与编辑 |

## 技能（18 个）

| 技能 | 用途 |
| --- | --- |
| `omo-ultrawork` | 启动 ultrawork 全流程 |
| `omo-ulw-plan` | 只做规划，产出可审批的计划 |
| `omo-start-work` | 从计划进入执行 |
| `omo-cancel-ultrawork` | 取消流程并回默认模式 |
| `omo-sisyphus` | 编排纪律主控 |
| `omo-rules` | 规则扫描与查询 |
| `omo-handoff` | 生成交接文档 |
| `omo-memory` | 记忆读写 |
| `omo-model-routing` | 模型路由配置 |
| `omo-subagent-roles` | 子代理角色与 brief |
| `omo-deliver` | 交付整理 |
| `omo-hyperplan` | 深度规划 |
| `omo-refactor` | 重构流程 |
| `omo-remove-ai-slops` | 清理 AI 味代码与文案 |
| `omo-debugging` | 调试流程 |
| `omo-review-work` | 自查与评审 |
| `omo-init-deep` | 生成深层项目约定 |
| `omo-git-master` | git 操作规范 |

## 会话模式

| 命令 | 模式 | 行为 |
| --- | --- | --- |
| `/omo-ulw-plan` | Prometheus 规划 | 切到 prometheus 角色路由；写入门关闭，只允许写计划产物 |
| `/omo-start-work` | Atlas 执行 | 切到 atlas 角色路由；注入执行纪律段；写入门打开 |
| `/omo-ultrawork` | 自动退出规划 | 由 ultrawork 接管流程 |
| `/omo-sisyphus` | 回默认 | 撤销模式，不切 agent |
| `/omo-cancel-ultrawork` | 回默认 + 清理 | 额外清掉 boulder 的 activePlan 水位 |

模式状态写独立状态文件，`/api/status` 按 sessionId 回读；client 的模式下拉读写的就是这份投影。工具 `omo_session_model` 是手动兜底。

## 核心机制

### rules 引擎与投递账本
扫描 AGENTS.md 类规则文件，支持子目录作用域与 glob 匹配。注入按「会话 × 来源」记账，并带块指纹门：同一块内容不会每轮重发。相关：`rules.ts`、`projectContext.ts`、`hooks.ts`。

### nested-delegation-guard
禁止子代理继续套娃委派，把 workflow / ralph 这类通道也纳入封禁，同时保留 `extra_tools` 逃生口，守卫按 agent 作用域生效。

### goal-guard
派发后台子代理期间临时解除 goal 自动续跑，结算后恢复，避免两套循环互相抢轮次。判活走 `listDescendants` + `countRunningChildren`。

### Ultrawork Oracle 验证门
pre-step 检测会话日志里遗留的完成声明（`<promise>…</promise>` 且未标 VERIFIED），持续注入「必须独立验证」的提示，直到 VERIFIED 清除。

### hashline 精确编辑
用行内容哈希定位而不是行号，避免多次编辑后行号漂移：`omo_hashline_lines` 取带哈希的行，`omo_hashline_edit` 按哈希提交改动。

### boulder 笔记本
按 SECTION 分区的进度记忆，支持新建、检查点、追加与更新条目，是跨轮次续做的锚点。

### 模型路由
按分类（category）配置模型链，支持角色路由与「工作区 / 用户」两级配置层，client 面板可直接改。

## 状态目录

```
<workspace>/.omo/
├── ...   boulder 笔记本
├── ...   monitors 注册表
├── ...   模型路由层（工作区级）
├── ...   团队任务表
└── ...   会话模式状态 + rules 投递账本
```

具体文件名由各模块自行管理。写入统一走 `writeState`（临时文件 + rename），读取走 `readJson`（缺失或损坏返回 null），保证原子性与容错。

## HTTP API

挂在 DSH web server 上，供 client 面板读取：

| 路径 | 用途 |
| --- | --- |
| `/dsh-oh-my-agent/api/status` | 汇总状态：rules、boulder、monitors、会话模式 |
| `/dsh-oh-my-agent/api/scan` | 触发规则扫描 |
| `/dsh-oh-my-agent/api/boulder` | 读 boulder |
| `/dsh-oh-my-agent/api/monitors` | 读监控列表 |
| `/dsh-oh-my-agent/api/note` | 写笔记 |
| `/dsh-oh-my-agent/api/modelroutes` | 读写模型路由 |
| `/dsh-oh-my-agent/api/goalguard` | goal-guard 诊断计数 |

## 目录结构

```
.
├── cordis.patch.yml          # bundle patch（插件名册 insert）
├── package.json              # dsh.bundle / dsh.client 声明
├── scripts/
│   ├── build.sh              # Host 编译（软链部署依赖树 + 全局 tsc）
│   ├── build-client.sh       # Client 编译
│   └── wrap-client.mjs       # 客户端产物包装
├── src/
│   ├── index.ts              # 主入口：注册工具 / 技能 / API、会话模式、提示词段
│   ├── rules.ts              # 规则扫描与状态
│   ├── projectContext.ts     # 规则上下文组合（子目录作用域）
│   ├── hooks.ts              # pre/post execute、守卫、规则注入通道
│   ├── hashline.ts           # 行哈希精确编辑
│   ├── codeSearch.ts         # ast-grep 结构化搜索与改写
│   ├── commentCheck.ts       # 注释检查
│   ├── boulder.ts            # 进度笔记本
│   ├── memory.ts             # 记忆
│   ├── monitor.ts            # 后台监控注册表
│   ├── ultrawork.ts          # ultrawork 计划与波次
│   ├── handoff.ts            # 交接文档
│   ├── teamTask.ts           # 团队任务表
│   ├── sessionModel.ts       # 会话模式与投影
│   ├── modelRoute.ts         # 分类 / 角色路由
│   ├── delegate.ts           # 委派通道与角色路由
│   ├── agents.ts             # 角色名册与 brief
│   ├── goalGuard.ts          # goal 续跑治理
│   ├── planReview.ts         # 计划校验与审批卡
│   ├── lsp.ts                # LSP 服务管理
│   ├── codegraph.ts          # 代码图谱
│   ├── docs.ts               # context7 文档
│   ├── lookAt.ts             # 多意图查看编排
│   ├── dynamicSkills.ts      # SKILL.md 动态注册
│   ├── omoconfig.ts          # 分层配置
│   ├── atlasPrompt.ts        # 执行模式系统提示段
│   ├── prometheusPrompt.ts   # 规划模式系统提示段
│   ├── sisyphusPrompt.ts     # 默认编排纪律段
│   └── client/index.ts       # 客户端面板与模式下拉
└── test/                     # node:test 风格测试
```

## 兼容性

- 目标 DSH：0.1.x，含 0.1.7 的两处适配（消息来源 kind 声明、client 挂载点改 `settings.plugins.tab`）
- Cordis 4.x（rc 系列）
- 宿主插件跑在真实 DSH 进程内，直接使用 `node:fs`
- 外部二进制依赖：`@ast-grep/cli`（结构化搜索）、`typescript-language-server`（LSP）

## 开发与测试

```bash
npm run typecheck         # Host 类型检查
npm run typecheck:client  # Client 类型检查
npm run build             # 编译 Host
npm run build:client      # 编译 Client
node --test test/         # 跑测试
```

现有覆盖：delegationGuard、goalGuard、planReview、projectContext、rules、rulesHooks、statusTools、ultraworkBoulder。

## 关于文档

这个仓库是 **source-only**：`README.md`、`AGENTS.md`、`docs/`、`.agent-notes/` 默认被 `.gitignore` 排除，文档只在本地维护、不随仓库发布。本文件即本地维护的那一份。

## License

BSD-3-Clause