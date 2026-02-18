# 🚀 Project Jarvis: 6900HX 边缘计算管家开发日志

## 1. 项目愿景 (Project Vision)
打造一个基于本地大模型（LLM）的私人 AI 管家，实现家庭设备的深度控制与主动式任务管理。
- **核心理念**：隐私本地化、感知无感化、交互拟人化。
- **硬件基座**：AMD 6900HX 迷你主机，利用其高性能核显（Radeon 680M）作为 AI 加速核心。

---

## 2. 硬件与环境配置 (Hardware & Environment)
- **主机**: NiPoGi / 类似型号 6900HX (8核16线程)
- **内存**: 16GB DDR5
- **显存设置**: BIOS 已手动分配 **4GB 专用显存 (Dedicated VRAM)**
- **操作系统**: Windows 11 + Docker Desktop
- **驱动程序**: AMD Software: Adrenalin Edition (最新版)

---

## 3. 技术架构 (Technical Architecture)
| 层级 | 核心组件 | 说明 |
| :--- | :--- | :--- |
| **大脑 (LLM)** | Ollama + Qwen 2.5 (7B/3B) | 负责自然语言理解与指令生成 |
| **指挥部 (IoT)** | Home Assistant (Docker) | 负责硬件连接、设备管理与 UI 展示 |
| **逻辑引擎** | HA Automation / Node-RED | 负责“防遗忘”逻辑与复杂工作流 |
| **通信协议** | API / MQTT | 各模块间的指令传递总线 |

---

## 4. 工程记录与关键踩坑 (Engineering Log)

### 4.1 功耗与持续性管理
- **电源策略**: 设置为“卓越性能”，关闭所有自动睡眠、混合睡眠选项。
- **USB 策略**: 禁用 USB 选择性暂停，确保外接传感器始终在线。

### 4.2 AMD 核显加速攻克 (进行中)
- **问题**: 官方版 Ollama 默认无法识别 Radeon 680M (gfx1035)，导致回退至 CPU 推理，占用率 100% 且延迟极高。
- **解决方案**: 
  - **环境变量补丁**: 强制设置 `HSA_OVERRIDE_GFX_VERSION = 10.3.0`。
  - **库文件魔改**: 计划采用 `ollama-for-amd` 分支，替换 `ROCm 6.1.2` 库文件及对应的 `gfx1035` 计算库，以激活 4GB 专用显存。

### 4.3 模型选型博弈
- **7B 模型**: 具备更强的逻辑推理能力，作为深度对话首选。
- **3B 模型**: 极速响应，作为简单开关灯指令的常驻模型。

---

## 5. 当前进度 (Current Status)
- [x] 主机 BIOS 预留显存配置完成。
- [x] Windows 持续运行环境配置完成。
- [x] Ollama (Windows 原生版) 安装完成。
- [x] Qwen 2.5 7B/3B 模型本地下载完成。
- [ ] **[当前重点]** 替换魔改版库文件，验证 GPU 硬件加速。
- [ ] 启动 Docker 容器化部署 Home Assistant。

---

## 6. 下一步计划 (Milestones)
1. **GPU 满血验证**: 通过 `ollama ps` 与任务管理器确认显存占用。
2. **虚拟链路跑通**: 在无硬件灯具情况下，创建 HA 虚拟实体，由 AI 实现控制闭环。
3. **中控接入**: 配置旧手机作为第一台交互终端，开启语音唤醒测试。

---
> **Log Date**: 2024-xx-xx  
> **Status**: 硬件调优阶段