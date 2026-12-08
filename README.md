# ESP32 Firmware Deploy Skill

一个面向 ESP-IDF 项目的 Claude Code skill：帮助开发者安全地检查环境、配置目标、编译、烧录并验证 ESP32 固件启动情况。

> 本仓库提供的是 skill 和配置指南，**不包含 ESP-IDF、固件源码、预编译固件或 USB 驱动**。它不会替用户自动安装工具链，也不会自动烧录设备。

## 仓库内容

- [`SKILL.md`](SKILL.md)：可复用的 ESP32 / ESP-IDF 构建和部署工作流。
- 本 README：面向 Windows 新手的 Claude Code skill 安装方法，以及从零配置 ESP-IDF、编译和烧录的入门路线。

## 一、安装 Claude Code skill

### 前置条件

需要已安装并能正常启动 [Claude Code](https://code.claude.com/docs/en/overview)。这个用户级 skill 安装在本机 `%USERPROFILE%\.claude\skills`，可供本机的 Claude Code CLI 跨项目使用；不会自动同步到其他电脑或 Claude 网页版/Cowork。如果你只需要 ESP-IDF 配置说明，可以直接阅读本 README，不必安装 skill。更多格式说明见 [Claude Code Skills 官方文档](https://code.claude.com/docs/en/skills)。

### 方法 A：Git 克隆（推荐）

1. 安装 [Git for Windows](https://git-scm.com/download/win)（若电脑尚未安装）。
2. 打开 PowerShell，执行以下命令：

```powershell
$repo = Join-Path $env:TEMP "esp32-firmware-deploy"
git clone https://github.com/AAAzhengdianmoney/esp32-firmware-deploy.git $repo
$skillDir = Join-Path $env:USERPROFILE ".claude\skills\esp32-firmware-deploy"
New-Item -ItemType Directory -Force $skillDir | Out-Null
Copy-Item (Join-Path $repo "SKILL.md") (Join-Path $skillDir "SKILL.md") -Force
```

3. Claude Code 会监测用户 skill 目录的变化；如果新 skill 没出现，输入 `/reload-skills` 刷新。然后在对话中输入：

```text
/esp32-firmware-deploy
```

也可以直接描述需求，例如“检查这个 ESP-IDF 项目的构建环境”，或“构建并烧录到我已连接的 ESP32-S3”。烧录会改写板上现有固件；调用时务必选对目标板和串口。

### 方法 B：下载 ZIP

1. 在本仓库 GitHub 页面点击 **Code → Download ZIP**。
2. 解压 ZIP。
3. 把其中的 `SKILL.md` 复制到：

```text
%USERPROFILE%\.claude\skills\esp32-firmware-deploy\SKILL.md
```

如果目录不存在，先在资源管理器中创建 `esp32-firmware-deploy` 文件夹。如果 Claude Code 没有自动发现新 skill，输入 `/reload-skills` 刷新，然后输入 `/esp32-firmware-deploy`。

### 更新 skill

再次运行上面的 `git clone` 命令会因目录已存在而失败。更新时在 PowerShell 中执行：

```powershell
$repo = Join-Path $env:TEMP "esp32-firmware-deploy"
git -C $repo pull
$skillDir = Join-Path $env:USERPROFILE ".claude\skills\esp32-firmware-deploy"
Copy-Item (Join-Path $repo "SKILL.md") (Join-Path $skillDir "SKILL.md") -Force
```

## 二、Windows 从零安装 ESP-IDF

### 先确认项目和芯片

在安装前先阅读你要编译的**固件项目**的 README、安装说明和 `idf_component.yml`（如果有），确认：

- 项目支持的 ESP32 芯片型号（例如经典 ESP32、ESP32-S3、ESP32-C3 等）；
- 项目要求的 ESP-IDF 版本；
- 所需外设或板卡驱动，以及推荐的构建和烧录方式。

**不要默认“最新版 ESP-IDF 一定能编译旧项目”。** 本 skill 的案例项目 README 写明其原始目标是经典 ESP32、开发时使用 ESP-IDF 4.1；本次 ESP32-S3 移植则使用 ESP-IDF 5.5.6，并做了项目兼容性调整。该案例不意味着其它板卡或版本可以直接照搬。若只是学习新建项目，可使用官方当前稳定版；若编译已有项目，应优先选择该项目要求的版本。

### 1. 安装 Espressif Installation Manager（EIM）

EIM 会安装 ESP-IDF 及对应工具链。推荐 Windows 新手使用官方图形界面安装器：

1. 打开 [Espressif Installation Manager 下载页](https://dl.espressif.com/dl/eim/)，下载 Windows GUI 安装程序并安装。
2. 启动 **ESP-IDF Installation Manager**。
3. 新电脑通常会进入 **New Installation**，点击 **Start Installation**。
4. 如果项目适配最新版，选择 **Easy Installation → Start Easy Installation**，在 **Ready to Install** 页面点击 **Start Installation**。
5. 等待显示 **Installation Complete**。EIM 会检查依赖并提示缺少的前置组件。
6. 如果项目要求指定 IDF 版本或安装位置，选择 **Custom Installation**，按项目文档选择版本和路径，不要为了“试试看”直接升级现有项目。

官方 Windows 安装指南：[ESP-IDF Windows Setup](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/get-started/windows-setup.html)。如果是旧版 ESP-IDF 项目或 EIM 中找不到它需要的版本，请使用项目文档和对应版本的 Espressif 官方安装说明；不要混用不同版本的环境变量和工具链。

### 2. 安装 VS Code 扩展并选择环境

1. 安装 [Visual Studio Code](https://code.visualstudio.com/)。
2. 在 VS Code 的扩展面板搜索 **ESP-IDF**，安装 Espressif 官方扩展（扩展 ID：`espressif.esp-idf-extension`）。
3. 按 `Ctrl+Shift+P` 打开命令面板，运行 **ESP-IDF: Open ESP-IDF Installation Manager**，确认已安装所需版本。
4. 运行 **ESP-IDF: Select Current ESP-IDF Version**，选择刚安装的 ESP-IDF 设置。
5. 运行 **ESP-IDF: Doctor Command** 检查配置；如诊断失败，先按诊断信息修复环境，再开始项目构建。
6. 使用 **File → Open Folder...** 打开固件项目根目录（通常能看到 `CMakeLists.txt`）。按扩展提示设置目标芯片和串口。

扩展官方说明：[Espressif VS Code ESP-IDF Extension](https://github.com/espressif/vscode-esp-idf-extension)。扩展也提供 **Build Your Project**、**Flash Your Project** 和 **Monitor Device** 命令/状态栏操作。

> 不要同时混用多个 ESP-IDF 安装的 Python、CMake、Ninja 和环境脚本。VS Code 扩展应选择与当前项目对应的一个安装设置。

### 3. 连接板子并确认串口

1. 使用可传输数据的 USB 线连接开发板；仅能充电的线不会枚举串口。
2. 打开 Windows **设备管理器 → 端口（COM 和 LPT）**，记下新出现的 `COMx`。可拔插开发板观察哪个端口消失、恢复。
3. 如果没有串口，先查板卡说明，确认板上是原生 USB 还是 CP210x、FTDI、CH340 等 USB-UART 芯片，再从芯片/板卡厂商的官方网站安装对应驱动。不要从不明下载站安装驱动。
4. 烧录连接失败时，先确认 COM 口没有被串口监视器等程序占用。部分开发板需要手动进入下载模式：按住 **BOOT**，按一下 **RESET**，然后松开 **BOOT**，再重试。

Espressif 官方串口说明：[Establish Serial Connection with ESP32](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/get-started/establish-serial-connection.html)。实际按钮名称和 USB 接口因开发板而异，以板卡手册为准。

### 4. 配置目标、编译、烧录和查看日志

#### 使用 VS Code 操作

在已打开的 ESP-IDF 项目中，按项目提示选目标芯片和串口，然后依次使用扩展提供的：

1. **Build Your Project**：编译固件。
2. **Flash Your Project**：将固件写入板子。
3. **Monitor Device**：打开串口日志，观察启动信息。

每个项目的 target 和配置可能不同；如果扩展提示选择目标，不要只按模块外壳上的文字猜测。

#### 使用 ESP-IDF 终端操作

在 ESP-IDF 已激活的终端中，进入包含顶层 `CMakeLists.txt` 的项目目录。下面以 ESP32-S3 和 `COM7` 为**示例**，请换成项目要求的 target 和设备管理器中看到的实际串口：

```powershell
idf.py set-target esp32s3
idf.py build
idf.py -p COM7 flash monitor
```

- `set-target`：选择芯片目标；更换 target 可能重新生成项目配置。
- `build`：编译项目。
- `flash monitor`：烧录并连接串口监视器。也可拆分为 `idf.py -p COM7 flash` 和 `idf.py -p COM7 monitor`。
- 串口监视器通常用 `Ctrl+]` 退出。

**烧录会覆盖板上正在运行的应用。** 烧录前核实芯片 target、COM 口、镜像和项目分区配置；不要在不了解影响时运行擦除 Flash 的命令。编译成功、烧录成功和功能运行正常是不同的验证阶段。

官方入门教程：[Build Your First Project](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/get-started/start-project.html)。

### 5. 常见问题

| 现象 | 优先检查 |
|---|---|
| `idf.py` 找不到 | 当前终端可能没有加载 ESP-IDF 环境；在 VS Code 中选择正确的 ESP-IDF 安装，使用扩展工作流/终端，再运行 Doctor。 |
| VS Code 显示工具缺失 | 先读 Doctor 和安装器日志；确认选中的 IDF 版本、Python 环境与项目要求相符，不要随意安装另一套工具链覆盖它。 |
| 设备管理器没有 COM 口 | 更换数据线和 USB 接口；查看板卡手册确认 USB-UART 芯片并安装其官方驱动；确认连的是板子的 USB 数据口。 |
| 烧录提示无法连接 | 检查 COM 口、串口占用、USB 线和板卡下载模式；部分板卡需按 BOOT/RESET 组合键。不要首先尝试擦除 Flash。 |
| 编译提示头文件或组件缺失 | 检查当前 ESP-IDF 版本、组件依赖声明和项目文档。旧项目在新 IDF 下可能需要移植；不要盲目复制其它项目的兼容补丁。 |
| 构建成功但板子没有预期行为 | 查看完整串口启动日志、板卡/芯片兼容性和配置。构建通过只证明编译完成，不证明所有硬件功能已验证。 |

## 安全与适用范围

本 skill 用于授权设备上的 ESP-IDF 环境检查、固件构建、烧录和启动诊断。它不提供 Wi-Fi 干扰、强制断连、拒绝服务或相关功能的操作方法。只有在明确授权的设备与网络中开展合法测试；未经验证的功能应标注为未验证。

## 官方资料

- [ESP-IDF Windows Setup](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/get-started/windows-setup.html)
- [ESP-IDF VS Code Extension](https://github.com/espressif/vscode-esp-idf-extension)
- [Build Your First Project](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/get-started/start-project.html)
- [Establish Serial Connection](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/get-started/establish-serial-connection.html)
- [ESP-IDF Programming Guide](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/)
