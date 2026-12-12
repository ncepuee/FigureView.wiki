# 故障排查

| 现象 | 检查步骤 |
| --- | --- |
| 设置中没有 Figure View | 检查是否误下 Source code，或解压成双层 `fig-view/fig-view/`。对照[安装目录](Installation)后重载。 |
| 阅读视图只显示代码 | 确认围栏语言为 `fig-view`。若是 `rich-view`，检查[兼容开关](Configuration-Guide)。 |
| 找不到文件或打开了同名文件 | 在 `file=` 中填写从库根开始的完整路径，确认扩展名和目录。 |
| 一直显示内置预览 | 检查是否在 Windows、Office 桌面程序是否能独立打开文档、是否关闭原生预览或写了 `render=builtin`。 |
| 编辑后没有刷新 | 先确认保存的是库内同一份文件。若另存到其他位置，请切换引用。重新打开该图块核对状态。 |
| 文件标签页无法打开 | 查看文件类型注册提示，停用冲突插件后重载。可先使用代码块。 |
| 复杂内容显示有差异 | 对同一页比较内置与原生预览，记录具体差异。检查字体和 draw.io 形状库。 |

仍能复现时，提交 [问题反馈](https://github.com/ncepuee/FigureView/issues/new?template=bug_report.yml)，说明平台、版本、预览模式和最小复现步骤。请先脱敏。
