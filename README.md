# clay.codex

Codex CLI 的 Clay 暗色和亮色主题。配色取自 `clay.nvim` 的 `lua/clay/palette.lua`，沿用默认的 `restrained` 模式。函数定义用陶土色 `#d97757`，函数调用与语言结构用中性灰，字符串和行内代码用暖灰。Diff 的新增和删除行用深浅不同的灰色背景区分。[Clay 设计规范](https://github.com/DefectingCat/clay.nvim/blob/master/design/clay-design-system.md)

## 安装

在项目根目录运行以下命令即可安装两个主题。

```sh
theme_dir="${CODEX_HOME:-$HOME/.codex}/themes"
mkdir -p "$theme_dir"
cp themes/clay-dark.tmTheme themes/clay-light.tmTheme "$theme_dir/"
```

在 Codex CLI 中输入 `/theme`，选择 `clay-dark` 或 `clay-light`。Codex 会将选择保存到 `config.toml` 的 `tui.theme`。也可以手动编辑 `config.toml`。如果已有 `[tui]` 段，在其中添加 `theme` 即可。

```toml
[tui]
theme = "clay-dark"
```

## 终端配色

暗色按 `#121212` 底色设计，亮色按 `#f6f6f6` 底色设计。终端模拟器控制窗口底色、默认前景和光标，搭配同一明暗变体的 Clay 终端主题可获得预期的对比度。

Codex CLI 0.174.0 会从 `.tmTheme` 读取代码高亮、部分 Markdown 元素和 Diff 新增、删除行背景。Diff 的 `+`、`-` 仍由 Codex 使用终端 ANSI 色绘制，行号区使用 Codex 自己的样式。代码高亮中的注释斜体由 `.tmTheme` 声明，Codex 在渲染代码时会省略斜体。
