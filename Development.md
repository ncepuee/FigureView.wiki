# 开发与发布

使用 Node.js 24，在[主仓库](https://github.com/ncepuee/FigureView)根目录依次运行下列命令。

```sh
npm ci
npm run lockfile:check
npm audit
npm run lint
npm test
npm run package
npm run verify
```

用独立测试库安装 `dist/fig-view/`。分别验证图块与独立标签页，以及 Office 保存后的自动刷新。云端检查覆盖构建和测试，原生 Office 功能需要在 Windows 桌面复验。

`manifest.json` 是版本来源。[CI](https://github.com/ncepuee/FigureView/actions/workflows/ci.yml) 覆盖 Windows 和 Linux，检查版本、标签、README 与 ZIP 内容。发布资产使用标签工作流产物。在 [Release](https://github.com/ncepuee/FigureView/releases) 下载 ZIP 和同版 SHA256SUMS 文件，逐项比对，避免误装源代码归档。

[贡献指南](https://github.com/ncepuee/FigureView/blob/main/CONTRIBUTING.md) · [发版清单](https://github.com/ncepuee/FigureView/blob/main/RELEASE-CHECKLIST.md)
