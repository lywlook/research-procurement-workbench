# 校企科研采购助手 · Windows x64（DSF 复孔三列版）

校企科研采购助手将靶点文献调研、DSF 筛选与库存核对、IAR 灰度定量和抗体/抗原询价整合在 Windows 桌面工作台中。

[前往最新版本下载程序和轻量源码包](https://github.com/lywlook/research-procurement-workbench/releases/latest)

## 直接运行 Windows 版

1. 在本次 Release 页的 **Assets** 下下载 `ResearchProcurementWorkbench.exe`。
2. 在 64 位 Windows 上双击运行。EXE 已包含 Python、ImageJ 和所需运行库。
3. 首次使用可在「项目主页」点击「打开 DSF 演示」，再点「运行工作流」。打开三列 Excel，第 1 组两孔的 ΔTm 应分别为 1.050 和 1.150 ℃。

## 从轻量源码 ZIP 运行

轻量源码包包含程序、工作流、依赖清单及项目说明。首次安装需要联网下载依赖。请使用 Windows x64 和 64 位 Python 3.12。

1. 解压项目提供的源码 ZIP。在解压后的文件夹中找到并列的 `local_agent` 和 `最新` 两个目录，在这一层打开 PowerShell。
2. 创建项目专用环境、安装依赖并准备 ImageJ 与 Java：

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r .\local_agent\requirements.txt
.\local_agent\imagej_runtime.ps1
```

若已安装 Python 3.12 但系统没有 `py` 启动器，可先用 `python --version` 核对版本，再将第一行换成 `python -m venv .venv`。若单位电脑限制 PowerShell 脚本执行，可使用上面的 EXE 版本。

3. 在同一目录中启动：

```powershell
.\.venv\Scripts\python.exe -m local_agent.app
```

以后的日常使用，在同一目录执行启动命令即可。DSF 与 IAR 的本地计算可直接使用；文献与报价检索需要联网。使用云模型进行对话或摘要翻译时，请在「模型设置」填写本人获授权的服务地址、模型名和 API Key。详细步骤见源码内 `local_agent/使用说明.md`。

## Windows 可执行文件校验

文件大小为 150,565,157 字节，SHA-256 为 `935892d32a88cab637dd3fabeedb910b5aff2c696a6f720dcdc20af17b5f9169`。可在下载目录执行 `Get-FileHash .\ResearchProcurementWorkbench.exe -Algorithm SHA256` 进行比对。
