# 只在本机使用 DeepTutor 网页版

在图书馆接入共享 Wi-Fi 时，你可能希望在自己的电脑上看书、做题，而只允许这台电脑访问学习网页。这个 fork 为完整 Web 启动器增加了 `--local-only`，让 Next.js 前端和 Uvicorn 后端都监听 IPv4 回环地址 `127.0.0.1`。参数控制入站监听范围。模型服务是否会联网，仍取决于你选择的提供商。

## 从本 fork 安装

以下是在 Windows PowerShell 中从干净目录运行的示例。准备 Python 3.11 和 Node.js 22 LTS。

```powershell
git clone https://github.com/chaser-y-jh/DeepTutor.git
cd DeepTutor
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements/full.txt
.\.venv\Scripts\python.exe -m pip install -e . --no-deps
Push-Location web
npm.cmd ci --legacy-peer-deps
Pop-Location
```

## 启动和核验

```powershell
$env:DEEPTUTOR_HOME = Join-Path $env:LOCALAPPDATA 'DeepTutorStudy'
.\.venv\Scripts\deeptutor.exe init
.\.venv\Scripts\deeptutor.exe start --local-only --detach --no-browser
```

初始化时可以选用本地 Ollama 模型。首次从源码启动时需要构建网页。看到服务就绪后，打开启动日志里显示的前端地址。使用默认端口时，地址是 <http://127.0.0.1:3782>。

在另一个 PowerShell 窗口查看两个进程的监听地址。如果初始化时改过端口，请替换下面的数字。

```powershell
Get-NetTCPConnection -State Listen -LocalPort 3782,8001 |
    Select-Object LocalAddress, LocalPort, OwningProcess
Invoke-RestMethod http://127.0.0.1:8001/health/ready
```

两条监听记录的 `LocalAddress` 应该都是 `127.0.0.1`。健康检查应返回 `ready`。回到启动时的窗口，执行以下命令停止后台实例。

```powershell
.\.venv\Scripts\deeptutor.exe stop
```

在 Windows 上，启动器先请求进程退出。如果强制退出命令也超时，它会通过本次启动时保留的进程句柄清理剩余服务。停止后可以再次运行同一组端口检查。如果两个测试端口已释放，命令不会列出监听记录。

```powershell
Get-NetTCPConnection -State Listen -LocalPort 3782,8001 -ErrorAction SilentlyContinue
```

开发前端时也可以使用 `deeptutor start --dev --local-only`。如果这个工作目录已经启动了常规后台实例，或源码目录里有正在运行的 Next.js 开发服务，先从原终端停止它，再切换监听模式。

## 实现位置

[CLI 入口](../deeptutor_cli/main.py) 接收参数，[运行时启动器](../deeptutor/runtime/launcher.py) 将它应用到两个服务，并透传给后台工作进程。[更新器](../deeptutor/services/app_update.py) 在重启时保留选项。上游项目与许可证见 [HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor) 和 [Apache License 2.0](../LICENSE)。

## Windows 验证记录

在独立工作目录用后台模式启动了前端与后端。两个端口均只出现在 `127.0.0.1` 的监听列表中，首页、后端 `/health/ready` 和经前端代理的 `/api/settings/ui` 均返回 HTTP 200。执行 `stop` 后，启动器、后端和前端三个进程均已退出，两个端口均已释放。

此次运行的启动器、更新器和 CLI 相关回归测试在 Windows 上 153 项通过，5 项 POSIX 专用测试按平台跳过。测试覆盖了开发前端的启动参数、后台转发、已有服务的模式冲突，以及 Windows 强制退出命令超时后的清理。参见[启动器回归测试](../tests/runtime/test_launcher.py)和[进程管理测试](../tests/runtime/test_launcher_lifecycle.py)。
