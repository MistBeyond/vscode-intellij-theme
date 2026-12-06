# PyCharm Islands Theme

**[English](README.md) | 简体中文**

[![许可证：MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE.md)

一款面向 Python 开发的 Visual Studio Code 深色主题，配色灵感来自 PyCharm
Islands。本项目基于
[IntelliJ IDEA Islands Theme](https://github.com/kern0x1b/vscode-intellij-theme)
改编，并针对 Python 开发调整了配色和语法高亮。
目前只完成了 Dark（深色）主题。

## 功能特性

- 受 PyCharm 启发的编辑器与工作台配色
- 针对 Python 的语义高亮，覆盖函数与方法声明、类、参数、属性、装饰器、
  魔术方法、`self`/`cls`、关键字和内置常量
- 语义高亮不可用时，使用 TextMate 标记配色作为回退
- 风格统一的深色界面，适合长时间编写 Python 代码

## 安装

### 从源码安装

1. 克隆或下载本仓库。
2. 将项目复制到 VS Code 扩展目录下新建的
   `mistbeyond.vscode-pycharm-theme` 文件夹中：
   - **Windows：** `%USERPROFILE%\.vscode\extensions`
   - **macOS：** `~/.vscode/extensions`
   - **Linux：** `~/.vscode/extensions`
3. 重启 VS Code。
4. 打开命令面板（`Ctrl+Shift+P` / `Cmd+Shift+P`），选择
   **Preferences: Color Theme（首选项：颜色主题）**。
5. 选择 **Islands Dark**。

如需本地开发，也可以在 VS Code 中打开本仓库并按 `F5`，启动已加载此主题的
扩展开发宿主窗口。

## 推荐的 Python 配置

为获得更好的 Python 高亮效果，建议安装
[Python 扩展](https://marketplace.visualstudio.com/items?itemName=ms-python.python)
和 [Pylance](https://marketplace.visualstudio.com/items?itemName=ms-python.vscode-pylance)，
并在 `settings.json` 中启用语义高亮。以下是我在 Windows 1080p 分辨率、
100% 缩放环境下，为模仿 PyCharm 编辑器效果而推荐的一套不错的设置。
为更接近 PyCharm 的显示效果，其中也关闭了 VS Code 的彩虹括号配色：

```json
{
  "editor.semanticHighlighting.enabled": true,
  "editor.bracketPairColorization.enabled": false,
  "editor.fontSize": 13,
  "editor.fontWeight": "300",
  "editor.letterSpacing": 0.15,
  "editor.lineHeight": 1.7,
  "editor.fontLigatures": true,
  "editor.fontFamily": "JetBrains Mono, Consolas, 'Courier New', monospace"
}
```

## 参与贡献

欢迎提交问题、调整配色或改进 Python 语法高亮。反馈高亮问题时，请通过
[GitHub Issues](https://github.com/MistBeyond/vscode-intellij-theme/issues)
提交截图和可复现问题的最小 Python 示例代码。

版本历史请参阅 [CHANGELOG.md](CHANGELOG.md)。

## 作者与致谢

- **衍生改编与维护：** [MistBeyond](https://github.com/MistBeyond)
- **原作者：** [kern0x1b](https://github.com/kern0x1b)
- **原项目：**
  [vscode-intellij-theme](https://github.com/kern0x1b/vscode-intellij-theme)

原项目采用 MIT 许可证，其版权与许可声明已保留在
[LICENSE.md](LICENSE.md) 中。本衍生项目与原作者不存在隶属关系，也未获得
原作者背书。

## 开源协议

本项目基于 [MIT 许可证](LICENSE.md) 开源。许可文件中同时保留了原项目的
版权声明和本衍生项目的版权声明。

---

**本项目与 JetBrains 或 PyCharm 不存在隶属关系。**
PyCharm 和 JetBrains 商标归其各自所有者所有。
