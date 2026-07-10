# Rosmaster Web 遥控系统

基于 Flask 的 Rosmaster 机器人网页遥控系统，将原本的 Tkinter 桌面应用改造为**浏览器可访问的 Web 应用**。通过 PC、平板或手机浏览器即可实时遥控小车、查看摄像头画面、监控传感器数据。

---

## 目录

- [功能特性](#功能特性)
- [系统架构](#系统架构)
- [系统要求](#系统要求)
- [快速开始](#快速开始)
- [配置说明](#配置说明)
- [API 参考](#api-参考)
- [项目结构](#项目结构)
- [依赖说明](#依赖说明)
- [常见问题](#常见问题)

---

## 功能特性

### 运动控制
- **方向控制**: 前进 / 后退 / 左转 / 右转 / 左前 / 右前 / 左后 / 右后 / 平移
- **速度调节**: 7 档速度 (10% ~ 100%)
- **安全看门狗**: 0.5 秒无新指令自动停车
- **键盘 + 触屏**: PC 用 WASD/Q/E，手机用屏幕按钮

### 实时视频
- MJPEG 流实时传输摄像头画面
- 支持 USB 摄像头和 CSI 摄像头

### 传感器监控
- 温度、湿度、气压、电池电压、IMU（加速度/陀螺仪/角度）、编码器
- 0.5 秒轮询间隔，实时更新

### RGB 灯带
- 7 种颜色快捷切换
- 6 种灯效: 流水灯、跑马灯、呼吸灯、渐变灯、星光、电量指示

### 语音控制
- **语音识别**: 基于科大讯飞 WebSocket API，将中文语音转为文字指令
- **智能语音**: 语音 → STT 转文字 → DeepSeek LLM 规划 → 执行动作 → TTS 语音回复

### AI 功能
- **火焰检测**: 通过 TCP 连接 AI 服务器，实时框出画面中的火焰
- **手势控制**: 基于 MediaPipe 的手势识别（ARM64 平台，如 Jetson）

### 音频播放
- 上传 / 播放 / 删除音频文件
- 支持蜂鸣器和 MP3 播放

### 舵机与机械臂
- PWM 舵机角度控制
- UART 机械臂关节控制（单关节 / 姿态数组）

---

## 系统架构

```
┌─────────────────────────────────────────────────────────────┐
│                     浏览器 (PC / 平板 / 手机)                  │
│              static/index.html + app.js + style.css           │
└──────────────────────┬──────────────────────────────────────┘
                       │  HTTP REST API + MJPEG Stream
                       │  port 8765
┌──────────────────────┴──────────────────────────────────────┐
│                     web/routes.py                            │
│                  Flask Blueprint (28 个接口)                  │
└──────────────────────┬──────────────────────────────────────┘
                       │
┌──────────────────────┴──────────────────────────────────────┐
│                   service/ (业务逻辑层)                        │
│  motion / light / sensor / voice / tts / llm / fire / gesture │
└──────────────────────┬──────────────────────────────────────┘
                       │
┌──────────────────────┴──────────────────────────────────────┐
│                    driver/ (硬件驱动层)                        │
│   serial_driver / camera_driver / tts_driver / llm_driver     │
└─────────────────────────────────────────────────────────────┘
        │              │              │              │
   ┌────┴────┐   ┌────┴────┐   ┌────┴────┐   ┌────┴────┐
   │  MCU    │   │ 摄像头   │   │ 科大讯飞 │   │ DeepSeek │
   │ (串口)  │   │ (OpenCV) │   │  (WebSocket) │  (HTTP)  │
   └─────────┘   └─────────┘   └─────────┘   └─────────┘
```

### 设计要点

| 层 | 职责 |
|---|------|
| `driver/` | 硬件 I/O 封装: 串口通信(`Rosmaster_Lib`)、摄像头(`OpenCV`)、TTS/STT(`科大讯飞 WebSocket`)、LLM(`DeepSeek HTTP`) |
| `service/` | 业务逻辑: 运动看门狗、传感器轮询线程、语音识别流水线、火焰检测 TCP 客户端 |
| `web/` | HTTP 接口层: Flask Blueprint，单一职责——接收请求，调用 service，返回 JSON |
| `static/` | 前端: 原生 HTML/CSS/JS，无框架依赖，fetch 轮询 + MJPEG 视频流 |

---

## 系统要求

### 上位机（机器人上的电脑）

| 项目 | 要求 |
|------|------|
| 硬件 | 树莓派 4B+ / Jetson Nano 或同等 ARM 板 |
| 系统 | Linux (Raspberry Pi OS / Ubuntu 18.04+) |
| Python | 3.7+ |
| 摄像头 | USB 摄像头或 CSI 摄像头 (`/dev/video0`) |
| 串口 | USB 转串口连接 MCU 单片机 |
| 音频 | 麦克风 + 扬声器（语音功能需要） |

### 遥控端

| 项目 | 要求 |
|------|------|
| 浏览器 | Chrome / Edge / Firefox / Safari 最新版 |
| 网络 | 与上位机在同一局域网 |
| 输入 | 物理键盘（PC）或触屏（手机/平板） |

---

## 快速开始

### 1. 安装依赖

```bash
cd rosmaster_web
pip install -r requirements.txt
```

### 2. 配置环境变量（可选）

语音和 AI 功能需要配置第三方 API 密钥，详见[配置说明](#配置说明)。基础遥控功能无需额外配置。

### 3. 启动服务

```bash
# 使用默认串口 /dev/myserial，默认车型 X3
python main.py

# 指定串口和车型
python main.py /dev/ttyUSB0 1

# 车型代码: 1=X3, 2=X3 Plus, 4=X1, 5=R2
python main.py /dev/ttyUSB0 2
```

### 4. 打开遥控面板

在浏览器中访问 `http://<上位机IP>:8765`，例如 `http://192.168.1.100:8765`。

---

## 配置说明

所有配置通过环境变量覆盖，定义在 `config.py` 中。

### 基础配置

| 环境变量 | 默认值 | 说明 |
|----------|--------|------|
| `ROSMASTER_PORT` | `/dev/myserial` | MCU 串口设备路径 |
| `ROSMASTER_CAR_TYPE` | `1` | 车型: 1=X3, 2=X3 Plus, 4=X1, 5=R2 |
| `ROSMASTER_WEB_PORT` | `8765` | Web 服务器端口 |
| `ROSMASTER_CAMERA_ID` | `0` | 摄像头编号: 0=/dev/video0, 1=/dev/video1 |
| `ROSMASTER_SENSOR_INTERVAL` | `0.5` | 传感器轮询间隔（秒） |
| `ROSMASTER_SOUND_DIR` | `/home/jetson/sound` | 音频文件目录 |

### 科大讯飞 STT（语音识别）

| 环境变量 | 说明 |
|----------|------|
| `XUNFEI_APP_ID` | 讯飞应用 ID |
| `XUNFEI_API_KEY` | 讯飞 API Key |
| `XUNFEI_API_SECRET` | 讯飞 API Secret |

### 科大讯飞 TTS（语音合成）

| 环境变量 | 说明 |
|----------|------|
| `TTS_APP_ID` | TTS 应用 ID |
| `TTS_API_KEY` | TTS API Key |
| `TTS_API_SECRET` | TTS API Secret |

### DeepSeek LLM

| 环境变量 | 说明 |
|----------|------|
| `LLM_API_KEY` | DeepSeek API Key |
| `LLM_BASE_URL` | API 地址（默认 `https://api.deepseek.com`） |
| `LLM_MODEL` | 模型名称（默认 `deepseek-chat`） |

### 语音采集

| 环境变量 | 默认值 | 说明 |
|----------|--------|------|
| `VOICE_ALSA_DEVICE` | `plughw:2,0` | 录音 ALSA 设备 |

---

## API 参考

基础路径: `http://<host>:8765`

### 传感器

| 方法 | 路径 | 说明 |
|------|------|------|
| `GET` | `/api/sensors` | 获取全部传感器数据 |

### 运动控制

| 方法 | 路径 | 请求体 | 说明 |
|------|------|--------|------|
| `POST` | `/api/motion` | `{vx, vy, vz}` | 速度矢量控制 |
| `POST` | `/api/direction` | `{direction}` | 方向控制 (forward/backward/left/right/...) |
| `POST` | `/api/motor` | `{m1, m2, m3, m4}` | 独立电机 PWM |
| `POST` | `/api/speed` | `{value}` | 速度百分比 (10-100) |

### 灯带

| 方法 | 路径 | 请求体 | 说明 |
|------|------|--------|------|
| `POST` | `/api/light` | `{enable}` | 开关灯 |
| `POST` | `/api/rgb` | `{r, g, b}` | RGB 颜色 |
| `POST` | `/api/rgb_effect` | `{effect, speed}` | 灯效 (0=流水灯, 1=跑马灯, 2=呼吸灯, 3=渐变灯, 4=星光, 5=电量指示) |

### 蜂鸣器

| 方法 | 路径 | 请求体 | 说明 |
|------|------|--------|------|
| `POST` | `/api/beep` | `{enable}` | 开关蜂鸣器 |
| `POST` | `/api/buzzer` | `{time}` | 蜂鸣器定时 (ms) |

### 循线

| 方法 | 路径 | 请求体 | 说明 |
|------|------|--------|------|
| `POST` | `/api/follow_line` | `{enable}` | 开关循线模式 |

### 视频

| 方法 | 路径 | 说明 |
|------|------|------|
| `GET` | `/video_feed` | MJPEG 实时视频流 |

### 火焰检测

| 方法 | 路径 | 说明 |
|------|------|------|
| `POST` | `/api/fire_check` | 开关火焰检测 |
| `GET` | `/api/fire_check` | 查询火焰检测状态与告警 |

### 手势控制

| 方法 | 路径 | 说明 |
|------|------|------|
| `POST` | `/api/hand_ctrl` | 开关手势控制 |
| `GET` | `/api/hand_ctrl` | 查询手势控制状态 |

### 舵机与机械臂

| 方法 | 路径 | 请求体 | 说明 |
|------|------|--------|------|
| `POST` | `/api/servo` | `{id, angle}` | PWM 舵机控制 |
| `POST` | `/api/arm` | `{id, angle, time}` | UART 机械臂单关节 |
| `POST` | `/api/arm_array` | `{angles, time}` | 机械臂姿态数组 |

### 音频

| 方法 | 路径 | 说明 |
|------|------|------|
| `GET` | `/api/sounds` | 列出音频文件 |
| `POST` | `/api/sound` | 播放音频 `{id}` |
| `POST` | `/api/sound/upload` | 上传音频 (multipart) |
| `POST` | `/api/sound/delete` | 删除音频 `{id}` |

### 语音

| 方法 | 路径 | 说明 |
|------|------|------|
| `POST` | `/api/voice/start` | 开始录音 |
| `POST` | `/api/voice/stop` | 停止录音并识别 |
| `GET` | `/api/voice` | 查询识别状态 |

### 智能语音

| 方法 | 路径 | 说明 |
|------|------|------|
| `POST` | `/api/smart/start` | 开始智能语音录音 |
| `POST` | `/api/smart/stop` | 停止录音 → STT → LLM → TTS |

---

## 项目结构

```
rosmaster_web/
├── main.py                  # 启动入口：初始化驱动/服务，启动 Flask
├── config.py                # 配置常量（环境变量覆盖）
├── requirements.txt         # Python 依赖
├── README.md                # 本文件
├── 使用文档.md               # 详细使用文档（中文）
│
├── driver/                  # 硬件驱动层
│   ├── serial_driver.py     # 串口驱动（Rosmaster_Lib 封装 + 音频播放）
│   ├── camera_driver.py     # 摄像头驱动（OpenCV 采集 + 帧处理流水线）
│   ├── tts_driver.py        # TTS 驱动（科大讯飞 WebSocket → PCM → aplay）
│   └── llm_driver.py        # LLM 驱动（DeepSeek Chat API，OpenAI 兼容）
│
├── service/                 # 业务逻辑层
│   ├── motion_service.py    # 运动控制（看门狗超时自动停车）
│   ├── light_service.py     # RGB 灯带控制
│   ├── sensor_service.py    # 传感器轮询（8 传感器 + IMU + 编码器）
│   ├── voice_service.py     # 语音识别（arecord + 科大讯飞 WebSocket）
│   ├── tts_service.py       # TTS 服务封装
│   ├── llm_service.py       # LLM 任务规划
│   ├── fire_service.py      # AI 火焰检测（TCP 连接 AI 服务器）
│   └── gesture_service.py   # 手势识别（ARM64 .so 依赖）
│
├── web/                     # HTTP 接口层
│   ├── routes.py            # Flask Blueprint（28 个 REST 接口）
│   └── ws_handler.py        # WebSocket 处理器（遗留，HTTP 模式下不使用）
│
├── static/                  # 前端
│   ├── index.html           # 遥控面板页面
│   ├── app.js               # 前端逻辑（原生 JS，~27KB）
│   └── style.css            # 深色主题样式（~8KB）
│
└── utils/
    └── logger.py            # 日志工具（按大小轮转，5MB × 3 文件）
```

---

## 依赖说明

### Python 包

| 包 | 版本 | 用途 |
|----|------|------|
| `flask` | ≥2.3 | Web 框架、REST API、静态文件服务、MJPEG 流 |
| `opencv-python` | ≥4.5 | 摄像头采集、JPEG 编码、帧处理 |
| `pyserial` | ≥3.5 | 串口通信（Rosmaster_Lib 底层依赖） |
| `flask-sock` | ≥0.6 | WebSocket 支持（遗留 `ws_handler.py` 用） |
| `gevent` | ≥23.0 | WSGI 服务器（遗留，MJPEG + WebSocket 共存方案） |

### 外部库

| 库 | 说明 |
|----|------|
| **Rosmaster_Lib** | 官方 Rosmaster 串口协议库，需放在 `../py_install_V3.3.1/Rosmaster_Lib/` 或系统 Python 路径下 |
| **handGesture** | 手势识别编译库 `.cpython-38-aarch64-linux-gnu.so`，仅 ARM64 + Python 3.8 |

### 外部 API

| 服务 | 用途 | 配置方式 |
|------|------|----------|
| 科大讯飞 WebSocket API | 语音识别 (STT) + 语音合成 (TTS) | 环境变量 `XUNFEI_*` / `TTS_*` |
| DeepSeek Chat API | LLM 任务规划与对话 | 环境变量 `LLM_*` |

---

## 常见问题

### 串口无法打开

```bash
# 查看串口设备
ls /dev/tty*

# 检查权限
sudo chmod 666 /dev/ttyUSB0

# 或创建 udev 规则创建软链接 /dev/myserial
```

### 摄像头无画面

```bash
# 确认摄像头设备存在
ls /dev/video*

# 指定其他摄像头编号
ROSMASTER_CAMERA_ID=1 python main.py
```

### 语音功能不可用

语音功能依赖科大讯飞 API 密钥，需在[讯飞开放平台](https://www.xfyun.cn/)注册应用后，设置对应环境变量。

### 手势控制不可用

手势识别依赖编译好的 `handGesture` ARM64 `.so` 文件，仅在 Jetson 等 ARM64 平台上可用。启动时若检测不到会自动跳过，不影响其他功能。

### 日志查看

```bash
tail -f logs/rosmaster.log
```

---

## License

本项目基于 Rosmaster 官方示例代码 (`app_sim2.py`) 改造，仅供学习和研究使用。
