# MySodalite

MySodalite 是一款仅支持深色模式的 [Obsidian](https://obsidian.md/) 主题。设计参考 Windows 10/11 的 Fluent 和 Mica 风格。

![MySodalite](./screenshot.png)

## 来源与许可

本项目 fork 自 [tomzorz/Sodalite](https://github.com/tomzorz/Sodalite)，基于其 v0.10.0 版本继续修改。原项目和本项目均使用 MIT 许可证，原作者的版权声明保留在 [LICENSE](./LICENSE) 中。

## 设计特点

- **放大笔记标题**：标签页下方的笔记标题使用 H1 字号。
- **状态栏位于标题栏**：为节省纵向空间，状态栏移到窗口顶部标题条的右侧。Windows、Linux 和 macOS 使用相同布局。

## 安装

在 Obsidian 中打开 **设置 → 外观 → 主题 → 管理**，搜索 **MySodalite**，然后安装并启用。

也可以手动安装：

1. 将 `theme.css` 和 `manifest.json` 复制到库目录下的 `.obsidian/themes/MySodalite/`。
2. 在 **设置 → 外观 → 主题** 中选择 **MySodalite**。

修改主题文件后，Obsidian 不会自动重新加载。请重新选择主题，或执行 **View → Force Reload**。

## 推荐设置

在 **设置 → 外观 → 高级** 中使用以下设置：

- 显示内联标题：**关闭**
- 使用原生菜单：**关闭**
- 显示标签页标题栏：**开启**
- 窗口框架样式：**隐藏（Hidden）**

主题要求 Obsidian 1.14.5 或更新版本。

## 代码片段

`snippets` 文件夹中提供以下可选 CSS 片段。将它们复制到 `.obsidian/snippets/` 后，在 **设置 → 外观 → CSS 代码片段** 中启用。

| 文件 | 说明 |
| --- | --- |
| `content-max-width-1100.css` | 正文最大宽度设为 1100px，并居中显示 |
| `content-max-width-900.css` | 正文最大宽度设为 900px，并居中显示 |
| `content-max-width-700.css` | 正文最大宽度设为 700px，并居中显示 |

## 更新记录

**1.0.0**

- macOS 隐藏边框模式下也显示 24px 标题条，状态栏放在标题条右侧，与 Windows、Linux 保持一致。
- macOS 交通灯按钮移到标题条内，窗口标题从按钮右侧开始显示。
- 修复 macOS 右侧栏开关与状态栏重叠的问题。
- 为右侧状态栏保留鼠标交互，避免同步光效将禁止拖动的区域扩展到整个标题条。
- 主题更名为 MySodalite，移除标题栏中的原作者链接。

更早版本的更新记录请查看 [原项目](https://github.com/tomzorz/Sodalite)。
