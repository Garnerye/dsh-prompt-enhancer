# dsh-prompt-enhancer-plus

DeepSeek Harness（DSH）提示词增强插件：在对话输入框**模型选择器左侧**添加一个仅图标的「✦」按钮，使用 WorkBuddy 5.11.3 原版提示词改写当前草稿，结果流式写回输入框，并支持一键恢复原文。

- 当前版本：`1.0.15`
- 适用宿主：`engines.dsh: >=0.4.0-rc.1 <0.5.0-0`（已在 DSH `0.4.0-rc.2` 验证）
- 许可证：[MIT](LICENSE)

## 项目简介

插件由 Host 与 Client 两部分组成，无需构建步骤：

- **Host**（[index.js](index.js)）：通过 Cordis 补丁挂载同源路由，调用 DSH 的 `llm.stream()` 完成提示词增强，支持一次性 JSON 与 SSE 流式两种响应。
- **Client**（[client.js](client.js)）：通过 `window.__ModuleLoader__` 注册浏览器模块，向 `conversation.input.right` 槽位注入输入框按钮，并向 `plugins.bundle.config` 槽位贡献设置表单。

提示词系统提示词 `Ur` 与用户模板 `Wr` 逐字取自 WorkBuddy 5.11.3 的 `server.js`，未做改动；按钮位置、Host 架构与交互状态机参考了两个 MIT 开源 DSH 插件（见[贡献与致谢](#贡献与致谢)）。

## 核心功能

- **输入框快捷按钮**：模型选择器左侧的 26×26 恒宽图标按钮（槽位 id `prompt-enhancer`、order 20），不显示文案与胶囊边界；空闲、增强中、成功、恢复原文及错误状态通过图标形态、动效与 `aria-label` / `title` 区分。
- **流式写回**：请求体带 `stream: true` 时由 `POST /api/prompt-enhancer/v2` 以 SSE（`text/event-stream`）推送累计可显示文本，客户端逐帧平滑写入输入框；不带 `stream` 的请求仍返回一次性 JSON。
- **取消与恢复**：增强中点击按钮可中止请求并保留已写入的部分结果；成功态展示 1.5 秒后切为撤回箭头，可一键恢复改写前原文，手动改动草稿后恢复入口自动失效。
- **内容漂移保护**：等待或写入期间若手动编辑草稿，立即停止写入并提示「草稿已改动，已停止写入」，绝不覆盖新内容；写入失败时还原原文并提示错误。
- **增强模型配置**：在插件设置中选择「沿用当前窗口模型」或「指定模型」，后者可从运行时目录逐级选择 Provider、模型与思考等级；选项来自 `POST /api/prompt-enhancer/v2/options`，仅转发展示所需元数据，不透传凭据。
- **路由回显**：增强接口的成功与失败响应均回显实际使用的 `route`（`provider`、`model`，非空时含 `reasoningEffort`），便于确认请求所用的模型配置。
- **同源门禁**：增强与选项接口共用 `connection.admit()` 同源检查，仅接受 `POST`；认证依赖在注入 `connection:authentication` 的 Cordis 子作用域内解析，随插件一起激活与卸载。
- **主题与可访问性**：颜色继承宿主 `--dsw-alias-*` token，自适应亮/暗主题；`prefers-reduced-motion: reduce` 下关闭动效并跳过流式、一次性写入完整结果；提供 `aria-busy` 与常驻 `role=status` 播报。

## 目录结构

```text
.
├── README.md                              # 项目说明（本文件）
├── CHANGELOG.md                           # 版本变更记录
├── LICENSE                                # MIT 许可证
├── package.json                           # DSH bundle / client 清单、导出与 npm 脚本
├── cordis.patch.yml                       # Cordis 插件行插入补丁（id: prompt-enhancer）
├── screenshots.json                       # 市场截图声明（2 张相对路径图片）
├── index.js                               # Host 插件：同源路由、提示词与增强逻辑
├── client.js                              # Client 插件：输入框按钮、设置表单与交互样式
├── .gitignore                             # 忽略本地依赖、IDE 元数据与开发草稿
├── assets/
│   ├── icon-180.png                       # 180×180 位图，插件与市场卡片图标（导出 ./icon）
│   └── icon-plus.svg                      # 图标矢量源文件
├── locale/
│   ├── en.json                            # 英文插件展示元数据（meta.title / description / detail）
│   └── zh.json                            # 中文插件展示元数据
├── docs/
│   ├── DETAIL.md                          # 插件详情页单图（英文）
│   ├── DETAIL.zh.md                       # 插件详情页单图（中文）
│   ├── GUIDE.md                           # 完整功能、交互状态机与流式实现说明
│   ├── MARKET.md                          # 插件市场投稿与合规核对清单
│   ├── index.html                         # GitHub Pages 站点首页（产品展示与演示入口）
│   ├── preview.webp                       # 详情预览图
│   ├── demo/index.html                    # 可交互演示页源码
│   └── screenshots/                       # 市场截图与交互演示动图
│       ├── 02-interactive-demo.png
│       └── interactive-demo.gif
├── data/plugins/
│   └── Garnerye__dsh-prompt-enhancer-plus.yml  # awesome-dsh-plugin 投稿条目草稿
└── test/
    ├── host.test.mjs                      # Host 路由、配置、流式与选项接口测试（10 项）
    └── client.test.mjs                    # 设置表单与输入框交互效果测试（9 项）
```

## 环境要求

| 项目 | 要求 |
| --- | --- |
| DeepSeek Harness | `>=0.4.0-rc.1 <0.5.0-0`，且需启用 Web 客户端界面（`dsh.client.platform: web`） |
| 宿主依赖注入 | Client 声明 `inject: ["@deepseek-ai/dsh-client-ui-conversation"]`；Host 惰性获取 `llm`、`webServer`、`connection`、`agentDefaultModel` 等服务 |
| 运行插件 | 由 DSH 运行时加载，无需单独构建；运行时依赖 `@deepseek-ai/schemastery@~3.21.0` |
| 开发 / 测试 | Node.js 与 npm；`devDependencies` 含 `react` 与 `react-test-renderer` 供组件测试使用 |

## 安装与运行

本插件**不发布到 npm**，通过 GitHub Release 预构建包或 GitHub 仓库安装。Release 安装包由 GitHub Actions 在推送版本 tag 时自动生成（详见[自动打包发布](#自动打包发布)）。以下命令以 `desktop` profile 为例，可替换为实际 profile 名称：

```sh
# 方式一：安装 GitHub Release 上的预构建包（推荐，无需从源码构建）
 dsh plugin --profile desktop add https://github.com/Garnerye/dsh-prompt-enhancer-plus/releases/download/v1.0.15/dsh-prompt-enhancer-plus-1.0.15.tgz

# 方式二：从 GitHub 仓库安装
dsh plugin --profile desktop add github:Garnerye/dsh-prompt-enhancer-plus

# 方式三：本地开发，安装当前目录
dsh plugin --profile desktop add /path/to/dsh-prompt-enhancer-plus
```

也可以在 DSH 界面「设置 → 插件 → 添加插件」中选择本地目录安装。安装后在「设置 → 插件」中确认「增强提示词按钮 Plus」已启用，即可在对话输入框看到 ✦ 按钮；按需前往其设置页配置增强模型。

## 自动打包发布

仓库通过 [release.yml](.github/workflows/release.yml) 自动生成可直接安装的 Release 包：

- **触发方式**：推送 `v<version>` tag（如 `v1.0.15`），或在 GitHub Actions 中手动运行「打包并发布 DSH 插件」并填写同名 tag。
- **发布流程**：校验 tag 与 `package.json` 版本一致 → `npm install` → `npm test` → `npm pack` → 校验包内必需文件 → 上传 `dsh-prompt-enhancer-plus-<version>.tgz` 到对应 GitHub Release（同时提供 Actions Artifact 下载）。
- **发版步骤**：先同步更新 `package.json`、`README.md`、`CHANGELOG.md` 及 `data/plugins/Garnerye__dsh-prompt-enhancer-plus.yml` 中的版本号，再创建并推送同名 tag；版本不一致时工作流会失败，避免产出错版安装包。
- **安装地址**：固定为 `https://github.com/Garnerye/dsh-prompt-enhancer-plus/releases/download/v<version>/dsh-prompt-enhancer-plus-<version>.tgz`，可直接用于 `dsh plugin add` 与插件市场 `tarball:` 字段。

## 配置说明

进入「设置 → 插件 → 增强提示词按钮 Plus → 设置」可配置增强模型。设置表单对应 Host 的 `Config`（[index.js](index.js)），默认值由 [cordis.patch.yml](cordis.patch.yml) 声明，字段均为 `volatile`，保存后立即生效，无需重启插件。

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `mode` | `current` | `custom` | `current` | `current` 沿用当前窗口模型；`custom` 使用下方指定模型 |
| `provider` | string | `""` | 指定模型的 Provider，仅 `mode=custom` 时生效 |
| `model` | string | `""` | 指定模型的 Model ID，仅 `mode=custom` 时生效 |
| `reasoningEffort` | string | `""` | 思考等级，仅 `mode=custom` 时生效；空字符串表示不覆盖模型默认值 |

说明：

- `mode=current` 时设置页隐藏下拉框，增强请求跟随当前窗口所选模型，且不传 `reasoningEffort`。
- `mode=custom` 时通过 `POST /api/prompt-enhancer/v2/options` 按 Provider → 模型 → 思考等级联动加载选项；旧配置中已不在当前目录的值会保留展示，不会被静默清空。
- 每次点击增强按钮消耗一次模型请求额度；提示词原版面向通用任务，客户端与服务端仅对模型输出做外层代码围栏、包裹引号与标签行的防御性清理，不改动提示词本身。

## 常用命令

```sh
# 安装开发 / 测试依赖
npm install

# 运行全部单元测试
npm test

# 预检打包文件清单（不生成 .tgz）
npm pack --dry-run

# 安装 / 卸载插件（<pkg> 可为上面的 Release tarball、GitHub 仓库或本地目录）
dsh plugin --profile desktop add <pkg>
dsh plugin --profile desktop remove dsh-prompt-enhancer-plus
```

`dsh plugin` 会将后续参数转发给 profile 目录中的 pnpm；更多用法见 `dsh plugin --help`。

## 测试方式

执行 `npm test`（即 `node --test`），共 19 项测试，无需启动 DSH：

- [test/host.test.mjs](test/host.test.mjs)（10 项）：`Config` 默认值、自定义模型与思考等级透传、JSON/SSE 响应与 `route` 回显、选项接口脱敏与错误处理、同源门禁与认证作用域注入。
- [test/client.test.mjs](test/client.test.mjs)（9 项）：设置表单联动加载、失效旧值保留、失败重试、`current` 模式、保存校验，以及输入框边框反馈与取消清理。

## 演示与文档

- 插件 Website 首页：<https://garnerye.github.io/dsh-prompt-enhancer-plus/>（源码见 [docs/index.html](docs/index.html)）。站点由 `.github/workflows/pages.yml` 将 `docs/` 发布到 GitHub Pages，首次启用需在仓库 Settings → Pages 中将 Source 设为 GitHub Actions（或直接使用 `main` 分支的 `/docs` 目录）。
- 可交互演示（无需安装，支持亮/暗主题、减少动态效果与失败模拟）：<https://garnerye.github.io/dsh-prompt-enhancer-plus/demo/>，源码见 [docs/demo/index.html](docs/demo/index.html)。
- 完整功能与实现说明：[docs/GUIDE.md](docs/GUIDE.md)。
- 插件详情单图：[docs/DETAIL.md](docs/DETAIL.md)（中文：[docs/DETAIL.zh.md](docs/DETAIL.zh.md)）。
- 市场投稿与合规核对：[docs/MARKET.md](docs/MARKET.md)。

![交互演示](docs/screenshots/interactive-demo.gif)

## 插件市场规范

项目按 DSH 插件规范与 awesome-dsh-plugin 贡献指南组织：

- [package.json](package.json) 声明 `dsh.bundle.patch`（`./cordis.patch.yml`）、`dsh.client`（`platform: web`）与 `engines.dsh`，`exports` 暴露 `.`、`./client`、`./locale/*.json`、`./package.json` 与 `./icon`；`files` 已包含补丁、本地化、详情文档、图标与运行时文件。
- [locale/en.json](locale/en.json) 与 [locale/zh.json](locale/zh.json) 提供纯文本 `meta.title` / `meta.description` / `meta.detail`，详情文档均为单图并指向仓库内 `docs/preview.webp`。
- [assets/icon-180.png](assets/icon-180.png) 为 180×180 PNG（约 32.8 KiB，小于 256 KiB），同时用于 Host 图标导出与市场卡片图标；[screenshots.json](screenshots.json) 声明 2 张仓库内相对路径截图。
 - 投稿条目位于 [data/plugins/Garnerye__dsh-prompt-enhancer-plus.yml](data/plugins/Garnerye__dsh-prompt-enhancer-plus.yml)，`category: tools`，`tarball` 指向固定 Release tag `v1.0.15`；市场 README 由脚本生成，投稿 PR 只添加/修改该 YAML 文件，勿手工编辑市场 README。

## 从旧版迁移

本包由 `dsh-prompt-enhancer-workbuddy` 更名而来。为保证既有配置与热重载兼容，以下内部标识保持不变：

- Cordis 插件行 id、Client 槽位 id、设置命名空间：`prompt-enhancer`
- Client 模块 id 与设置表单 key：`dsh-prompt-enhancer-plus`（随包名更新）
- 同源接口：`POST /api/prompt-enhancer/v2` 与 `POST /api/prompt-enhancer/v2/options`

卸载旧包后安装本包即可沿用既有配置。

## 贡献与致谢

欢迎通过 Issue 或 PR 反馈问题、改进功能；更新市场收录时请只改动自己的 `data/plugins/<owner>__<repo>.yml` 条目，并遵守 [awesome-dsh-plugin 贡献指南](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin/blob/main/contributing.md)。仓库已添加 `dsh-plugin` topic。

- **提示词原文**：系统提示词 `Ur` 与用户模板 `Wr` 逐字取自 WorkBuddy 5.11.3 的 `server.js`（含原始缩进与示例），处理规则（`{input}` 替换、去首尾引号、空结果判定）同样保留。
- **其余实现**：Host 架构、按钮位置与交互状态机参考以下两个 MIT 许可的 DSH 插件整合：
  - [sun04222/dsh-prompt-enhance](https://github.com/sun04222/dsh-prompt-enhance)
  - [2861292267/dsh-prompt-forge](https://github.com/2861292267/dsh-prompt-forge)

## 许可证

[MIT](LICENSE) © 2026 Garnerye
