# 插入图纸和幻灯片

先把文件放入当前笔记库。将光标放在空行，执行命令「Figure View → 插入图形或幻灯片」。也可以创建空的 `fig-view` 代码块，点击「导入文件」。

## 引用 Visio 指定页

```fig-view
file=Figures/电路图.vsdx|page-index=2|height=460
```

页签切换页面。平移或缩放后，点图钉把当前视图写回笔记。双击图纸可复位。

## 从一份 PPT 引用两张图

```fig-view
file=Figures/实验汇报.pptx|page-index=2
```

```fig-view
file=Figures/实验汇报.pptx|page-index=5
```

这两个图块引用同一份演示文稿。在 Windows 中点铅笔打开 PowerPoint，修改后按 **Ctrl+S**。插件收到库的修改事件后会刷新视图。若使用「另存为」，请点文件夹图标选择新文件。

## 预览 draw.io

```fig-view
file=Figures/流程图.drawio|height=360
```

若缺少图形，检查[形状库设置](Configuration-Guide)。完整参数见[代码块参数](Block-Reference)。
