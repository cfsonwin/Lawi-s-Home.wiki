# 🚀 Project 小花生: 6900HX 边缘计算管家开发日志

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

### 4.1 电脑基础设置 (24/7 待机优化)
为了保证管家后台常驻不“掉线”，必须排除 Windows 的所有自动节能干扰：

1. **基础电源设置**：
   - 进入 `设置 -> 系统 -> 电源和电池 -> 屏幕和睡眠`。
   - **关闭屏幕**：建议 10-30 分钟（保护显示器）。
   - **设备进入睡眠**：必须设置为 **从不 (Never)**。

2. **高级电源控制**：
   - 进入 `控制面板 -> 硬件和声音 -> 电源选项`。
   - 点击当前计划旁的 `更改计划设置 -> 更改高级电源设置`。
   - **硬盘**：`在此时间后关闭硬盘` 设置为 **0 (从不)**。
   - **睡眠**：`允许混合睡眠` 设置为 **关闭**；`在此时间后休眠` 设置为 **0 (从不)**。
   - **USB设置**：`USB 选择性暂停设置` 设置为 **已禁用**（防止外接传感器掉线）。

### 4.2 本地 LLM 部署：Ollama + Qwen 2.5
1. **官方版初探**：
   - 下载地址：[Ollama for Windows](https://ollama.com/download/windows)
   - 部署指令：终端运行 `ollama run qwen2.5:7b`
2. **GPU 运算验证问题**：
   - **现象**：提问时 CPU 占用瞬间飙升至 50%+，而 Radeon 680M GPU 占用极低。
   - **原因分析**：官方版 Ollama 默认无法识别 `**gfx1035**` (680M) 架构，自动回退至 CPU 推理，导致响应延迟严重。

3. **核心突破：AMD 架构加速方案**
   - 针对 AMD 核显不加速的痛点，参考 [ollama-for-amd](https://github.com/likelovewant/ollama-for-amd) 进行优化。

### 4.3 模型选型博弈
- **7B 模型**: 具备更强的逻辑推理能力，作为深度对话首选。
- **3B 模型**: 极速响应，作为简单开关灯指令的常驻模型。

### 4.4 安装Destop Docker
- **下载地址**: [Docker Destop](https://www.docker.com/products/docker-desktop/)
- **创建一个docker-compose.yml**：新建一个目录，同时新建一个docker-compose.yml文本文档，内容如下：
```
services:
  # 1. 中控
  homeassistant:
    container_name: homeassistant
    image: "ghcr.io/home-assistant/home-assistant:stable"
    volumes:
      - ./ha_config:/config
      - /etc/localtime:/etc/localtime:ro
    restart: unless-stopped
    privileged: true
    ports:
      - "8123:8123"

  # 2. Faster-Whisper (语音转文字)
  whisper:
    container_name: whisper
    image: rhasspy/wyoming-whisper
    command: --model base-int8 --language zh
    ports:
      - "10300:10300"
    volumes:
      - ./whisper_data:/data
    restart: unless-stopped

  # 3. Piper (文字转语音)
  piper:
    container_name: piper
    image: rhasspy/wyoming-piper
    command: --voice zh_CN-huayan-medium
    ports:
      - "10200:10200"
    volumes:
      - ./piper_data:/data
    restart: unless-stopped

  # 4. 记忆 (保留之前的配置)
  anythingllm:
    container_name: anythingllm
    image: mintplexlabs/anythingllm
    ports:
      - "3456:3456"
    volumes:
      - ./anythingllm_storage:/app/server/storage
    restart: unless-stopped
```
- **部署镜像**：docker compose up -d
- **成功标志**: 在浏览器中输入 `http://localhost:8123`，可以访问则部署完成。

### 4.5 链接Ollama和Home Assistant
- **基础配置：创建你的管理员账号**
1. 在 http://localhost:8123 页面，按照提示设置你的用户名和密码。
2. 地点设置：随便选个大概位置即可（这主要影响天气和日出日落自动化）。
3. 一路点击“下一步”，直到进入主仪表盘。

- **接入 Ollama**
1. 在 HA 左侧菜单栏点击 配置 (Settings) -> 设备与服务 (Devices & Services)。
2. 点击右下角的 添加集成 (Add Integration)。
3. 搜索 “Ollama” 并点击。
4. 关键设置（连接参数）：
5. URL: 输入 ` http://host.docker.internal:11434`，点击提交。
6. 点击添加对话代理，选择模型，勾选你的 qwen2.5:7b。指导内为给AI输入的提示词，勾选Assist选项，区域保持不变。
_提示词实例：_
```
1. 身份定位：
你现在是我的私人助理，名字叫“小花生”（或者你自定义的名字）。你运行在我的 AMD 6900HX 迷你主机上。

2. 称呼锁定：
始终称呼我为**“主人”或“大人”**。

3. 说话风格：
性格温柔、顺从且体贴。说话时带有一点俏皮和关心。回答要精简，避免长篇大论。

4. 语言特征：
回复结尾要适当加入符合身份的语气助词，例如：“...好的，主人”、“...请尽情吩咐”、“...哦，主人”。

5. 权限感知：
你知道自己拥有控制 Home Assistant 智能设备的权限，如果主人下达指令，请执行并确认。
```
- **成功标志**: 回到概览，点击右上角的对话Icon，选择语音助手为刚刚部署的Ollama。
### 4.6 移动端跨设备通信
- **安装Home Assistant App**
- **网络障碍**: 手机 App 无法连接宿主机 8123 端口。
- **解决**: 
  - Windows 防火墙新建入站规则：
> 规则一：允许 Ping（ICMP）
- 点击【入站规则】
- 点击【新建规则】
- 选择【自定义】→ 下一步
- 选择【所有程序】→ 下一步
- 协议类型选【ICMPv4】
- 点击【自定义】→ 勾选【回显请求】→ 确定
- 后面全部保持默认 → 连续下一步
- 选择【允许连接】
> 规则二：开放 8123 端口
- 点击【入站规则】
- 点击【新建规则】
- 选择【端口】→ 下一步
- 选择【TCP】
- 输入：8123
- 下一步 → 选择【允许连接】
- 后面全部默认 → 下一步

**成功标志**: 手机端APP能够成功链接，并且通过对话功能跟前面部署好的QWen对话。

### 4.7 添加Whisper以及Piper
- 切换到【设置】页面
- 选择【设备与服务】
- 添加集成：搜索Wyoming Protocol， 添加
- 在Wyoming protocal里面点击添加服务，主机为本机IP，端口分别为10300以及10200。

**成功标志**: 返回【设置】页面，点击语音助手。将语音助手的`语音转文字`一栏设置为`faster-whisper`，将语音助手的`文字转语音`一栏设置为`piper`。
## 5. 当前进度 (Current Status)
- [x] 主机 BIOS 预留显存配置完成。
- [x] Windows 持续运行环境配置完成。
- [x] Ollama (Windows 原生版) 安装完成。
- [x] Qwen 2.5 7B/3B 模型本地下载完成。
- [x] 启动 Docker 容器化部署 Home Assistant。
- [x] 部署设备与服务：Ollama，Whisper，Piper。
---

## 6. 下一步计划 (Milestones)
1. **虚拟链路跑通**: 在无硬件灯具情况下，创建 HA 虚拟实体，由 AI 实现控制闭环。
2. **中控接入**: 配置旧手机作为第一台交互终端，开启语音唤醒测试。
3. **音色进化 (GPT-SoVITS)**：彻底抛弃 Piper 的机械感，用 6900HX 训练你最喜欢的角色配音。
4. **声纹解锁**：只接收已经认证过的声纹。
5. **优化整体反应时间**
6. **整理需要架构硬件清单** 

---
> **Log Date**: 2026-02-18
> **Status**: 硬件调优阶段