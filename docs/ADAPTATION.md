# 市场适配汇总：已调整项与待确认项

## 已调整项

| 类别 | 调整前 | 调整后 | 说明 |
| --- | --- | --- | --- |
| 包名 | `dsh-prompt-enhancer-workbuddy` | `dsh-prompt-enhancer-plus` | 统一为包含 plus 的新名称 |
| Cordis 补丁 | `name: dsh-prompt-enhancer-workbuddy` | `name: dsh-prompt-enhancer-plus` | 行 id `prompt-enhancer` 保持不变以兼容配置 |
| Client 模块 id / 设置 key | `dsh-prompt-enhancer-workbuddy` | `dsh-prompt-enhancer-plus` | 与新包名一致，`plugins.bundle.config` 槽位 key 同步 |
| 内部稳定标识 | `prompt-enhancer`、`/api/prompt-enhancer/v2` | 保持不变 | 槽位、设置命名空间、同源路由不改动，避免破坏核心功能与升级兼容 |
| 仓库地址 | `jyz48prsbr-netizen/dsh-prompt-enhancer` | `Garnerye/dsh-prompt-enhancer-plus` | 对齐 git origin 与 plus 命名；GitHub 实际改名见待确认项 |
| 图标 | 根目录 `icon.svg` | `assets/icon-plus.svg`（源）+ `assets/icon-180.png`（180×180 位图，6.3 KiB） | 满足市场卡片图标位图要求；`icon` 与 `./icon` 导出同步 |
| 详情文档 | 单份 `docs/DETAIL.md`（长文 + 外链） | `docs/DETAIL.md` / `docs/DETAIL.zh.md` 单图详情；长文迁至 `docs/GUIDE.md` | 遵循插件详情单图规范，保留完整技术说明 |
| 图片资源 | `docs/design/*` | `docs/preview.webp`、`docs/screenshots/02-interactive-demo.png`、`docs/screenshots/interactive-demo.gif` | 详情预览与 AppStore 风格截图 |
| 截图声明 | 无 | `screenshots.json`（2 张仓库内相对路径） | 市场详情页可控制截图顺序与内容 |
| 本地化元数据 | 旧标题与描述 | 中英 `meta.title` / `meta.description` / `meta.detail`，纯文本、说明入口与限制 | 符合展示规范 |
| README / CHANGELOG / 演示页 | 旧名称与旧路径 | 新名称、新安装命令、新图片路径、迁移说明 | 文档引用同步 |
| 投稿材料 | 无 | `data/plugins/Garnerye__dsh-prompt-enhancer-plus.yml`、`docs/MARKET.md` | 按贡献指南格式准备 |
| 本地草稿 | `docs/mock/`（未跟踪） | `dev/mock/`（.gitignore 忽略） | 避免随 npm 包发布 |

## 验证结果

- `npm test`：19/19 通过（核心功能未改动）
- `npm pack --dry-run`：包文件清单与 `exports` / `files` / `screenshots.json` / `meta.detail` 一致，无遗留草稿
- YAML 解析：`cordis.patch.yml` 与投稿条目通过 DSH 运行时 YAML 解析
- DSH 版本：当前运行 `0.4.0-rc.2`，`engines.dsh: >=0.4.0-rc.1 <0.5.0-0` 覆盖

## 待确认项

| 项目 | 当前状态 | 需要确认/执行的动作 |
| --- | --- | --- |
| GitHub 仓库名 | 远端仍为 `Garnerye/dsh-prompt-enhancer`，本地目录仍为 `dsh-prompt-enhancer` | 是否在 GitHub 重命名为 `dsh-prompt-enhancer-plus` 并同步本地目录；若不改名，投稿 `url`、`name`、YAML 文件名与 `icon` 链接需改回旧仓库名 |
| 仓库 topic | 未在本机设置 | 在 GitHub 仓库添加 `dsh-plugin` topic |
| npm 发布 | 未发布 | 是否发布 `dsh-prompt-enhancer-plus`；发布后确认 `dist-tags.latest` 与 tarball 可下载，并在干净 profile 实测 `dsh plugin --profile <name> add dsh-prompt-enhancer-plus`（新包 24 小时内需带明确版本号） |
| GitHub Pages 演示地址 | 文档指向 `garnerye.github.io/dsh-prompt-enhancer-plus/demo/` | 若仓库不改名，需改回 `garnerye.github.io/dsh-prompt-enhancer/demo/` |
| LICENSE 版权署名 | [x] 已统一为 `Copyright (c) 2026 Garnerye` | 与 `package.json` 作者一致 |
| 市场 CI 条件 | [x] 仓库创建于 2026-12-29，已满 1 天；`dsh-plugin` topic 已添加 | 投稿 PR 仅添加 `data/plugins/Garnerye__dsh-prompt-enhancer-plus.yml` 一个文件，不手工编辑市场 README |
| 内部标识是否一并加 plus | [x] 确认保持 `prompt-enhancer` | 避免既有配置迁移与热重载路由兼容风险 |
