# ShipIt

面向开发者的文件发布工具 —— 将本地文件通过 SFTP/FTP/FTPS/FTPES/本地目录一键上传到多台服务器，集成 Git 变更与提交历史查看。

![版本](https://img.shields.io/github/v/release/huberyhe/ShipIt?label=version&sort=semver)
![平台](https://img.shields.io/badge/platform-Windows%2010+-green)

## 下载

[📥 下载最新版 ShipIt](../../releases/latest)

### 系统要求

- Windows 10 或更高版本（64 位）
- 无需安装 .NET Framework

### 安装

1. 下载 `ShipIt-vX.X.X-buildXXXXXXXX-x64.exe`
2. 双击运行安装程序
3. 选择安装目录，完成安装

## 功能特性

- **三视图切换**：文件树 / Git 未提交变更 / Git 提交历史；视图切走再回来，已展开的目录与提交保持展开
- **多目标上传**：支持 SFTP/FTP/FTPS/FTPES/本地目录，每个目标独立配置连接与目录映射；目标可复制、手动排序
- **统一事件流**：桌面优先使用 HTTP NDJSON 长连接接收队列、进度和日志，旧 SSE 端点继续兼容，断线后自动重连。
- **上传链路**：选中文件 → 确认弹窗（显示目标地址与每个文件的远端路径）→ 进度条（可取消，>1MB 的文件额外显示当前文件百分比）→ 底部日志；跳过项与失败原因可见（无映射 / 文件不存在 / 项目外路径 / **符号链接**）
- **上传后脚本**：目标上可配置一段脚本或命令，全部文件传完后在服务器执行（SFTP / 本地目录）；取消或**有文件失败**时自动跳过，避免在缺文件的目标上重启服务；执行结果写在上传日志里
- **上传安全**：符号链接与 junction 会直接跳过，不会跟随读取；映射前缀兼容 `./`、反斜杠与 Windows 大小写
- **Git 集成**：查看变更、提交历史，上传提交涉及路径的当前工作区内容；多仓库项目按仓库分组展示变更，文件差异按所属仓库读取（项目根不是仓库也能看）；提交历史读项目根仓库，根不是仓库时明确提示
- **提交多选上传**：`Ctrl/⌘+单击` 切换、`Shift+单击` 区间、`Ctrl+A` 全选、`Esc` 清空；`Ctrl+X` 上传所选提交的**文件并集**（同一路径只传一次）；单击只选中、不展开（展开走箭头 / `Enter` / 双击）
- **提交行右键菜单**：查看差异 / 复制相对/绝对路径 / 在文件树中定位 / 在资源管理器中显示；本行不支持的动作置灰并说明原因
- **键盘操作**：选中后 `Ctrl+X` 快速上传（当前目标），或 `Ctrl+Shift+X` 唤起服务器菜单（数字 `1-9/0/A-Z` 选服务器），`Enter` 确认 / `Esc` 取消
- **菜单栏**：VS Code 风格菜单（文件 / 视图 / 帮助），带快捷键提示与当前项标记
- **主题**：自动跟随系统 / 深色 / 亮色
- **无障碍**：键盘可达、焦点环、ARIA 标签
- **文件树**：`F5` 保留展开态；切回应用窗口自动刷新一次
- **多项目多窗口**：同一桌面内一个托盘、一份配置、一条上传队列；每个项目独立窗口。不同工作服务器使用独立桌面实例与托盘
- **CLI / MCP**：内置本地服务端，命令行与 AI Agent 可直接调用（9 个工具）

## Linux Server 交付说明

启动默认打开本机项目选择页。首次成功打开项目前，点击右上角服务器名称可切换工作服务器。需要同时使用另一台时，再次启动 ShipIt 打开新的桌面选择工作服务器；同一台远程服务器可由多个桌面各自独立连接（各自窗口与托盘），选择「本机」时合并到已有的本机桌面。

独立 Linux Server 使用 shipit-server amd64 deb，内置 Node 运行时、远程 API（鉴权 / HTTP 事件流，兼容 SSE）与生产依赖，与 Electron 桌面包不同；**不提供浏览器页面**，客户端为桌面版远程模式或 CLI/MCP。独立服务安装包以 Release 实际发布的资产为准。安装与运维步骤见 [Linux Server 使用说明](docs/LINUX-SERVER.md)，不能将桌面安装包当作无头服务包。

## 使用文档

- [桌面连接与故障恢复](docs/DESKTOP-REMOTE.md)
- [Linux Server 安装与升级](docs/LINUX-SERVER.md)
- [CLI 与 MCP 使用说明](docs/CLI-README.md)

## 使用说明

### 1. 打开项目

菜单 `文件 → 打开目录`（Ctrl+O）选择任意本地目录。

### 2. 配置上传目标

`文件 → 设置 → 上传目标`（Ctrl+,）添加目标：
- 选择协议（SFTP/FTP/FTPS/FTPES/本地目录）
- 填写主机、端口、用户名、密码/密钥
- 配置**目录映射**（本地前缀 → 远端路径）

### 3. 上传文件

文件树 / Git 变更中右键或点击“快速上传” → 选择目标 → 确认弹窗（可看到每个文件将写到哪）→ 上传 → 底部日志查看结果。
如果目标配了「上传后脚本」，全部文件传完后会在服务器上执行一次；**取消或有文件失败时不执行**，脚本结果同样在日志里。

也可以纯键盘操作：点击选中文件 / 目录 / 提交 → `Ctrl+X` 快速上传，或 `Ctrl+Shift+X` 选服务器 → `Enter` 确认上传。

## 快捷键

| 快捷键 | 功能 |
|--------|------|
| `Ctrl+O` | 打开目录 |
| `Ctrl+1` | 文件树视图 |
| `Ctrl+2` | Git 变更视图 |
| `Ctrl+3` | Git 日志视图 |
| `Ctrl+,` | 设置（上传目标 / 本地服务） |
| `Ctrl+W` | 关闭项目 |
| `Alt+Enter` | 只上传当前聚焦的那一行 |
| `Ctrl+X` | 快速上传选中项 |
| `Ctrl+Shift+X` | 选择服务器上传（菜单内数字/字母选择）|
| `Ctrl+Shift+=` / `Ctrl+Shift+-` | 全部展开 / 全部收起 |
| `F1` | 快捷键说明 |
| `F5` | 刷新当前视图 |
| `Esc` | 关闭弹窗 / 取消上传 |

列表内（Tab 进入内容区后）：`↑` `↓` 移动焦点，`空格` 选中当前行，`Ctrl+空格`（被输入法占用时用 `Ctrl+Enter`）加选/取消，`Ctrl+A` 全选可见行，`Esc` 清空选区。行内「快速上传」只传本行，`Ctrl+X` / 右键上传作用于整个选区。

## CLI / MCP

桌面版可作为本机（可选局域网）服务被命令行与 AI Agent 调用，执行全部在桌面版后端进程完成：

```bash
npx -y @huberyhe/shipit-mcp status                 # 服务端状态与队列
npx -y @huberyhe/shipit-mcp projects list          # 当前打开的项目
npx -y @huberyhe/shipit-mcp deploy --project . --target my_dev --wait
```

- **协议版本：`1`** —— CLI/MCP 与桌面版必须一致，不一致会返回 `PROTOCOL_MISMATCH`（升级其中一方即可）
- 前置：桌面版「设置 → 本地服务」开启服务（默认关闭）
- MCP：宿主里以 `npx -y @huberyhe/shipit-mcp mcp` 启动，暴露 9 个工具
- 独立服务可将 `shipit-server export-connection` 导出的 `shipit://` 连接串粘贴到桌面“添加服务器 → 从连接串导入”并回填，或使用 `shipit profile add dev`，CLI 和 MCP 共用 `--profile dev`。桌面本机自动化服务仍支持 JSON 连接串。
- 详见 <https://www.npmjs.com/package/@huberyhe/shipit-mcp>

## 截图

### 文件树视图
![文件树视图](screenshots/file-tree.png)
浏览项目文件结构，选择文件进行上传。

### Git 变更视图
![Git 变更视图](screenshots/git-changes.png)
查看未提交的 Git 变更，快速上传修改的文件。

### Git 提交历史
![Git 提交历史](screenshots/git-log.png)
浏览提交历史，一键上传所选提交路径在当前工作区中的内容。

## 反馈

如有问题或建议，请 [提交 Issue](../../issues)。

## 许可证

版权所有 © 2026。保留所有权利。
