<div align="center">

<img src="assets/banner.jpg" alt="MI-BCI Hero Banner" width="100%" />

# MI-BCI

**开源运动想象脑电（Motor Imagery EEG）上位机 Agent 与可复现 BCI 研究工作台**

集脑电采集、运动想象实验、离线模型训练、在线硬件闭环控制与 AI 辅助研究于一体的项目级可审计平台。

![Python](https://img.shields.io/badge/Python-%E2%89%A53.11-000000?style=flat-square&logo=python&logoColor=white)
![GUI](https://img.shields.io/badge/Desktop-PySide6-000000?style=flat-square)
![ML](https://img.shields.io/badge/Decoding-FBCSP%2BLDA%20%7C%20EEGNet-00d4aa?style=flat-square)
![Agent](https://img.shields.io/badge/AI%20Agent-LangGraph%20%2B%20Read--Only%20MCP-000000?style=flat-square)
![Storage](https://img.shields.io/badge/Audit-SQLite%20%2B%20BIDS--Compatible-000000?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-Windows-000000?style=flat-square)

[宣传视频](#宣传视频) · [核心能力](#核心能力) · [界面与效果](#界面与效果) · [快速运行](#快速运行) · [安全与治理边界](#安全与治理边界) · [目录结构](#目录结构)

</div>

---

## 宣传视频

<div align="center">

[![观看 MI-BCI 32 秒宣传视频](assets/video/cover.png)](assets/video/mi-bci-promo.mp4)

[▶ 观看 32 秒宣传视频 (`assets/video/mi-bci-promo.mp4`)](assets/video/mi-bci-promo.mp4)

</div>

---

## 核心能力

| 模块 | 核心技术与工程实现 |
| --- | --- |
| **项目管理与审计** | 项目级可追溯工作流；SQLite 权威存储配置修订、采集块（逐块独立提交）、模型元数据、控制记录与审计日志 |
| **多源信号采集与回放** | 支持模拟 EEG、CSV / EDF / BDF（MNE-Python）、LSL（`pylsl`）、串口 / 蓝牙串口（`pyserial`）与 TCP 信号源；实时波形、NumPy FFT 频谱、通道健康监测与历史回放 |
| **运动想象实验协议** | 左右手视觉提示范式，精准记录准备、提示、想象、休息与停止事件标记 |
| **离线解码与模型训练** | 基于本地校准数据或 BCI Competition IV-2a 数据训练 **FBCSP + LDA** / **EEGNet**（`scikit-learn` / `scipy` / `torch`），支持模型激活与版本回退 |
| **在线闭环控制** | 支持虚拟 STM32、串口或 TCP 外设连接；内置指令确认、冷却窗口、故障熔断与参考 C 控制协议（`firmware/stm32_reference/`） |
| **AI 辅助研究 Agent** | 基于 `LangGraph` 与只读 `MCP` 服务；支持导入研究资料与 PDF（`pypdf`），提供带来源引用的实验分析、训练建议与设备诊断，所有建议需研究者审核 |
| **数据治理与去标识** | `sourcedata` 保留原始文件与哈希；支持去标识打包导出与 BIDS 兼容衍生文件 |

---

## 闭环系统架构与安全边界

<img src="assets/system_architecture.svg" alt="MI-BCI 系统架构图" width="100%" />

- **Fail-Safe 在线熔断**：低置信度、信号退化、时间戳异常、预测失败、设备 ACK 错误或连接断开时，系统自动阻止控制输出并尝试发送 `STOP`，故障后须显式复位。
- **STM32 参考协议**：`firmware/stm32_reference/` 提供 ACK 应答、重复命令去重、输出看门狗与断链安全边界的 C 参考实现（非特定开发板可直接烧录的镜像，真实外设须在目标硬件完成独立验收）。

---

## 界面与效果

### 研究工作台（6 屏核心视图）

| 项目管理 | 设备连接 |
| :---: | :---: |
| ![项目管理](assets/screenshots/01-project.png) | ![设备连接](assets/screenshots/02-device-connection.png) |

| 采集与回放 | 离线训练 |
| :---: | :---: |
| ![采集与回放](assets/screenshots/03-acquisition-replay.png) | ![离线训练](assets/screenshots/04-offline-training.png) |

| 在线控制 | AI 工作区 |
| :---: | :---: |
| ![在线控制](assets/screenshots/05-online-control.png) | ![AI 工作区](assets/screenshots/06-ai-workspace.png) |

### 运动想象实验与模型配置

![实验与模型](assets/screenshots/07-experiment-training.png)

---

## 快速运行

### 环境要求

- **操作系统**：Windows（桌面端工作流）
- **Python**：`>= 3.11`（核心数据层仅依赖标准库，其余能力按可选依赖组安装）

### 1. 安装依赖并启动桌面工作台

```powershell
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install -e '.[desktop,acquisition,research,ai]'
$env:PYTHONPATH = 'src'
.\.venv\Scripts\python.exe -m mi_bci.workbench
```

仅启动采集监视器：

```powershell
.\.venv\Scripts\python.exe -m mi_bci.desktop
```

### 2. 运行测试与模拟闭环验证

```powershell
# 核心单元测试（完整 AI / 桌面测试需安装对应 extras）
$env:PYTHONPATH = 'src'
py -m unittest discover -s tests -v

# 模拟闭环与最终 STOP 验证
.\.venv\Scripts\python.exe release/validate_simulation.py
```

### 3. Python 核心 API 示例

```python
from pathlib import Path
from mi_bci import Project, ReplaySource, SyntheticSource

project = Project.create(Path("study"), "MI study", subject="01")
source = SyntheticSource(event_samples={100: "left", 300: "right"})
source.start()

blocks = []
while (block := source.read()) is not None:
    blocks.append(block)
recording_id = project.record("synthetic", blocks)

replay = ReplaySource(project, recording_id)
replay.start()
while (block := replay.read()) is not None:
    print(block.timestamps[0], block.events)

project.export_deidentified("study-export.zip")
project.close()
```

---

## 安全与治理边界

- **去标识导出边界**：导出包会移除原始来源、身份元数据、项目名、绝对时间起点与非标准自由文本标签；其中的伪名仅为本地项目标识，不等同于参与者知情同意或 EEG 波形完全匿名化。
- **AI 与凭据隔离**：默认仅在本地做证据摘录；切换至 Ollama 或 OpenAI 兼容接口发送问题与证据前需显式确认，API 密钥存入操作系统凭据库（`keyring`），绝不写入项目文件。
- **只读 MCP 权限**：MCP 服务（`src/mi_bci/ai_mcp.py`）仅开放项目、模型、报告与日志的只读查询，**不提供任何设备控制指令工具**。
- **验证边界**：真实脑电硬件、CUDA 加速及打包安装器（`release/build.ps1` / `release/installer.nsi`）的启动与卸载仍需在目标硬件环境独立验收。

---

## 目录结构

```text
mi-bci/
├── pyproject.toml                  # 包配置 (mi-bci-platform) 与 4 组可选依赖
├── src/mi_bci/                     # 核心源码（项目、采集、训练、在线控制、PySide6 工作台、LangGraph/MCP）
├── firmware/stm32_reference/       # STM32 C 控制协议与看门狗参考实现
├── release/                        # Windows 打包脚本 (build.ps1)、NSIS 安装器与模拟闭环验证
├── tests/                          # 单元测试（核心、采集、研究、在线、AI、桌面）
└── assets/                         # 宣传视频与 7 张界面截图
```

---

## 许可证

本仓库当前未附带开源许可证文件；对外分发或协作前请补充 `LICENSE` 及第三方依赖合规核查。
