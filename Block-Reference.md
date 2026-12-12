# 代码块参数

围栏语言为 `fig-view`。参数之间用竖线或换行分隔，页码从 1 开始。

```fig-view
file=Figures/控制器.vsdx
page=主回路
page-index=2
height=480
zoom=125
offset=180,30
render=builtin
```

| 参数 | 说明 |
| --- | --- |
| `file` | 库内路径或可解析的文件名。有重名时写全路径。 |
| `page` | Visio 或 draw.io 页名，匹配成功时优先于序号。 |
| `page-index` | 页或幻灯片的序号，默认 1。 |
| `height` | 图块高度，默认 400 像素。 |
| `zoom` | 初始缩放百分数，省略时自动适配。 |
| `offset` | 图纸横向与纵向偏移量。 |
| `render` | `builtin` 使用内置预览。可按文件类型选 `native`、`visio`、`powerpoint`。全局禁用原生导出后，单个代码块不能重新开启。 |

[操作示例](Quick-Start) · [设置](Configuration-Guide)
