# dsh-prompt-enhancer-plus

DeepSeek Harness 插件：在输入框**模型选择器左侧**增加「✦ 增强提示词」按钮，使用 WorkBuddy 原版提示词改写草稿，结果流式写入输入框，并支持一键恢复原文。

## 功能

- 输入框模型选择器左侧的 ✦ 图标按钮，仅图标、宽度恒定；悬停、按压、增强中、成功与恢复状态均有独立动效与 `aria-label` 提示
- 增强结果通过 SSE 流式写入输入框；等待或写入期间手动改稿会触发内容漂移保护，自动丢弃结果或停止写入，不覆盖新内容
- 点击取消可中止请求并保留已写入的部分结果；成功态 1.5 秒后切换为撤回箭头，可一键恢复改写前原文
- 适配亮/暗主题与 `prefers-reduced-motion`：关闭动效时跳过流式，一次性写入完整结果
- 在「设置 → 插件 → 增强提示词按钮 Plus → 设置」中选择沿用当前窗口模型，或从运行时选项指定 Provider、模型与思考等级
- 写入失败时把结果复制到剪贴板兜底；响应回显实际使用的 `provider` / `model` / `reasoningEffort`

## 安装

```sh
# 通过 npm 包（发布后可用）
dsh plugin --profile desktop add dsh-prompt-enhancer-plus

# 或从 GitHub 安装
dsh plugin --profile desktop add github:Garnerye/dsh-prompt-enhancer-plus
```

安装后在「设置 → 插件」确认已启用，并可按需配置增强模型。

## 演示

- 可交互演示（无需安装，支持亮/暗主题、减少动态效果与失败模拟）：<https://garnerye.github.io/dsh-prompt-enhancer-plus/demo/>
- 演示页源码：[docs/demo/index.html](docs/demo/index.html)
- 效果动图：

![交互演示](docs/screenshots/interactive-demo.gif)

## 使用与详细说明

- 完整功能、交互状态机、流式写入与同源门禁说明见 [docs/GUIDE.md](docs/GUIDE.md)。
- 插件详情单图见 [docs/DETAIL.md](docs/DETAIL.md)（中文：[docs/DETAIL.zh.md](docs/DETAIL.zh.md)）。
- 市场投稿条目与校验清单见 [docs/MARKET.md](docs/MARKET.md)。
- 本次市场适配的已调整项与待确认项汇总见 [docs/ADAPTATION.md](docs/ADAPTATION.md)。

## 与 WorkBuddy 的关系

- **提示词原文**：系统提示词 `Ur`、用户模板 `Wr` 逐字取自 WorkBuddy 5.11.3 的 `server.js`（2986 / 3010 字符，原样保留，含缩进与示例）。处理规则（`{input}` 替换、去首尾引号、空结果判定）同样原样保留。
- **其余部分**：Host 架构、按钮位置与交互状态机参考两个 MIT DSH 插件整合：
  - [sun04222/dsh-prompt-enhance](https://github.com/sun04222/dsh-prompt-enhance)
  - [2861292267/dsh-prompt-forge](https://github.com/2861292267/dsh-prompt-forge)

## 说明

- 每次点击消耗一次模型请求额度。
- 原版提示词面向通用任务；个别通用模型可能在结果里带出额外文字，插件做了防御性清理（去外层代码块/标签行），不改动提示词本身。
- 升级自 `dsh-prompt-enhancer-workbuddy` 时，内部插件行 id、设置命名空间与同源路由保持不变；卸载旧包后安装本包即可沿用既有配置。
- 第三方来源均为 MIT，署名与许可见本仓库。

## License

MIT
