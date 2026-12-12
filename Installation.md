# 安装与升级

1. 使用 Obsidian 桌面版 1.8.7 或更新版本。Windows 原生预览还需要 Windows PowerShell 和对应的桌面版 Visio 或 PowerPoint。
2. 在 [Release](https://github.com/ncepuee/FigureView/releases/tag/v1.0.0) 的 Assets 下载 `fig-view-1.0.0.zip`。GitHub 自动生成的 Source code 需要先编译。
3. 关闭旧版 Figure View 或 Rich View，备份原有设置。把解压得到的 `fig-view` 目录放在库内的 `.obsidian/plugins/`，保留随包附带的声明。
4. 确认目录层级如下。重载 Obsidian，在「设置 → 第三方插件」启用 **Figure View**。

```text
.obsidian/plugins/fig-view/
├── main.js
├── manifest.json
├── styles.css
├── LICENSE
└── THIRD-PARTY-NOTICES.txt
```

升级时先停用插件，备份自己的 `data.json` 和自定义形状库。覆盖安装包内文件，保留本地配置，再重新启用。若加载失败，停用新版并恢复备份。

旧笔记仍用 `rich-view` 时见 [兼容设置](Configuration-Guide)。安装后可按 [第一个示例](Quick-Start) 验证。
