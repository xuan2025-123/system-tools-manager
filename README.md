# 系统管理工具集

Windows 系统管理相关的两个桌面工具，均为免安装的可执行程序，双击即可运行。

## 最新版下载（按编程语言分类）

下表为本仓库各产品的最新版下载直链。每个发布页都保留了历史版本，点击「发布页」可下载旧版。

### C++（原生 Win32）

| 工具 | 最新版 | 下载 | 发布页 |
|---|---|---|---|
| 右键菜单管理 C++ v1.0.0 | ctxmenu-cpp-v1.0.0 | [contextmenu_cpp_v1.0.0.exe](https://github.com/xuanhhx/system-tools-manager/releases/download/ctxmenu-cpp-v1.0.0/contextmenu_cpp_v1.0.0.exe) | [releases](https://github.com/xuanhhx/system-tools-manager/releases) |

### Python（PyInstaller 单文件）

| 工具 | 最新版 | 下载 | 发布页 |
|---|---|---|---|
| 右键菜单管理 v1.2.0 | ctxmenu-v1.2.0 | [contextmenu_v1.2.0_final.exe](https://github.com/xuanhhx/system-tools-manager/releases/download/ctxmenu-v1.2.0/contextmenu_v1.2.0_final.exe) | [releases](https://github.com/xuanhhx/system-tools-manager/releases) |

### C# / .NET（WinForms）

| 工具 | 最新版 | 下载 | 发布页 |
|---|---|---|---|
| 开机自启动管理器 v2.0.0（23 语言） | startup-v2.0.0 | [StartupManager_v2.0.0_multilang_slim.exe](https://github.com/xuanhhx/system-tools-manager/releases/download/startup-v2.0.0/StartupManager_v2.0.0_multilang_slim.exe) | [releases](https://github.com/xuanhhx/system-tools-manager/releases) |
| 开机自启动管理器 v1.1.0 | startup-v1.1.0 | [startup_manager_v1.1.0_slim.exe](https://github.com/xuanhhx/system-tools-manager/releases/download/startup-v1.1.0/startup_manager_v1.1.0_slim.exe) | [releases](https://github.com/xuanhhx/system-tools-manager/releases) |

> 全仓库、全语言的最新版汇总见 [weo 仓库 README](https://github.com/xuanhhx/weo#最新版下载按编程语言分类)。

## 包含的工具

| 文件 | 说明 |
|---|---|
| `开机自启动管理器.exe` | Windows 启动项管理器。自动扫描开机启动项，支持手动添加、删除与管理。基于 C# WinForms + .NET 8 开发，v2.0.0 起支持 23 种 BCP 47 语言/地区变体（含 ar-SA 从右向左布局）。 |
| `右键菜单管理.exe` | 右键菜单管理工具，用于管理 Windows 文件/文件夹的右键上下文菜单项。基于 Python 3.13 + tkinter + winreg 开发。 |

## 使用方式

直接双击对应的 `.exe` 文件运行，无需安装或额外依赖。

> 提示：部分操作可能需要管理员权限。修改启动项或右键菜单前建议先了解各项用途。

## 关于右键菜单管理工具的两个版本

| 版本 | 位置 | 说明 |
|---|---|---|
| Python 版 | 仓库根目录 `右键菜单管理.exe` | tkinter 界面，13.6 MB |
| C++ 版 | `右键菜单管理_cpp/右键菜单管理_cpp.exe` | 原生 Win32 重写，1.6 MB |

两者功能一致：扫描 8 类右键菜单注册表位置、删除前自动备份、已删除列表可恢复、
彻底删除、导入导出备份。**备份文件格式互相兼容**（都存于
`%APPDATA%\ContextMenuManager\backup.json`），可在两个版本间共用备份。

C++ 版源码见 `右键菜单管理_cpp/右键菜单管理.cpp`，构建脚本见
`cpp-env-check/build_contextmenu.sh`。
