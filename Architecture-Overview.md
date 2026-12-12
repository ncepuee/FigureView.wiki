# 架构与数据流

1. 插件入口注册代码块和文件标签页。参数解析器计算文件路径、指定页和预览偏好。
2. 查看器从笔记库读取源文件。图纸与幻灯片分别处理，视图组件负责工具栏、页签和状态反馈。
3. Windows 原生流程串行导出临时副本。Visio 按页面 ID 导出 300 DPI PNG，PowerPoint 按页码导出长边 3200 像素的 PNG。相同内容的预览可复用内存缓存。
4. 原生导出不可用时，查看器回退到内置解析。draw.io 使用本地解析和图形库。
5. 编辑按钮通过独立入口启动应用打开原件。文件修改事件触发重新读取与刷新，尽量保留当前页。

[源码模块索引](https://github.com/ncepuee/FigureView/blob/main/ARCHITECTURE.md) · [文件访问边界](Security-and-Isolation)
