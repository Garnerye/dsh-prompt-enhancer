# 插件市场投稿说明（awesome-dsh-plugin）

本目录记录按 [贡献指南](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin/blob/main/contributing.md) 准备的市场投稿材料。

## 投稿条目

草稿位于 [`data/plugins/Garnerye__dsh-prompt-enhancer-plus.yml`](../data/plugins/Garnerye__dsh-prompt-enhancer-plus.yml)，已作为单个文件提交至市场 PR：<https://github.com/awesome-dsh-plugin/awesome-dsh-plugin/pull/28246>（README 由脚本生成，未手工编辑）。

```yaml
url: https://github.com/Garnerye/dsh-prompt-enhancer-plus
name: Garnerye/dsh-prompt-enhancer-plus
category: tools
description:
  en: Adds an Enhance Prompt button to the left of the composer model picker that rewrites the draft using the original WorkBuddy prompt, streams the result into the input, and restores the original text with one click.
  zh: 在输入框模型选择器左侧增加增强提示词按钮，使用 WorkBuddy 原版提示词改写草稿，流式写入结果并支持一键恢复原文。
icon: https://raw.githubusercontent.com/Garnerye/dsh-prompt-enhancer-plus/main/assets/icon-180.png
tarball: https://github.com/Garnerye/dsh-prompt-enhancer-plus/releases/download/v1.0.15/dsh-prompt-enhancer-plus-1.0.15.tgz
```

## 合规核对清单

- [x] `package.json` 声明 `dsh.bundle.patch`（`./cordis.patch.yml`）与 `dsh.client`（`platform: web`）
- [x] `engines.dsh` 为 `>=0.4.0-rc.1 <0.5.0-0`，覆盖当前运行版本 `0.4.0-rc.2`
- [x] 本地化 `meta.title` / `meta.description` / `meta.detail` 使用纯文本，中英齐备，详情单图指向本地 `docs/preview.webp`
- [x] `./icon` 与 `icon` 导出 `assets/icon-180.png`（180×180 PNG，32.8 KiB，小于 256 KiB）
- [x] `screenshots.json` 声明 2 张仓库内相对路径截图（1–8 张）
- [x] GitHub 仓库已重命名为 `Garnerye/dsh-prompt-enhancer-plus`，并已添加 `dsh-plugin` topic
- [x] 仓库创建于 2026-12-29，已满足 1 天年龄门槛（真实可安装与维护活跃由市场 CI 与维护者核验）
 - [x] 不发布 npm；已由 GitHub Actions 在 GitHub Release `v1.0.15` 附加预构建 `dsh-prompt-enhancer-plus-1.0.15.tgz`，并在投稿条目中声明 `tarball:`

## 已完成与后续事项

1. [x] GitHub 仓库已重命名为 `dsh-prompt-enhancer-plus`，投稿 `url`、`name`、YAML 文件名、`icon` 链接与 GitHub Pages 演示地址均已与新仓库一致。
2. [x] `dsh-plugin` topic 已添加。
3. [x] 不发布 npm；改用 GitHub Actions 自动打包的 GitHub Release 预构建包（`tarball:` 指向固定 tag `v1.0.15`，避免 `latest/download/` 带版本号链接失效）。如需本地验证安装，可在干净 profile 执行 `dsh plugin --profile <name> add github:Garnerye/dsh-prompt-enhancer-plus`。
