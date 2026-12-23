```
# STM32F103C8T6 + R60ABD1 毫米波雷达 非接触心率呼吸监测
STM32F103C8T6 + R60ABD1 Millimeter Wave Radar Non-contact Heart & Respiration Monitor

> Click below to switch language | 点击切换文档语言
<details open>
<summary>🇨🇳 中文文档</summary>

## 项目简介
本项目基于 **STM32F103C8T6** + **R60ABD1 60GHz 生物毫米波雷达**，实现非接触式心率、呼吸率监测。
R60ABD1 检测人体胸腔微动，通过串口输出生命体征数据；STM32 使用串口中断 + 环形缓冲区接收并解析雷达协议，最终将心率、呼吸率实时显示在 I2C OLED 屏幕上。

- 非接触式检测，无需佩戴传感器
- 串口中断接收雷达数据流
- 环形缓冲区 + 自定义协议解析
- I2C OLED 实时显示心率、呼吸率
- 无新有效数据时显示 `---`
- 定时刷新屏幕，降低总线占用
- 使用 STM32 HAL 库 + STM32CubeMX 配置

## ✨ 功能清单
- [x] USART2 中断接收 R60ABD1 数据包
- [x] 环形缓存接收流数据，雷达协议解析（`radar_parse.h / radar_parse.c`）
- [x] 实时读取：心率、呼吸率、人体存在、人体微动状态
- [x] 数据更新标志，区分有效数据 / 等待数据
- [x] I2C OLED 界面展示标题、心率 HR、呼吸 BR
- [x] 可配置 OLED 刷新间隔（默认 500 ms）
- [x] Keil MDK-ARM 工程

## 📁 项目目录结构
```

R60ABD1-Health-Monitor/
├── Core/
│   ├── Inc/
│   └── Src/
│       ├── gpio.c
│       ├── i2c.c
│       ├── main.c
│       ├── stm32f1xx_hal_msp.c
│       ├── stm32f1xx_it.c
│       ├── system_stm32f1xx.c
│       └── usart.c
├── Drivers/                 # STM32F1 HAL 库
├── MDK-ARM/                 # Keil 工程文件
├── OLED/                    # OLED 驱动代码（oled.c/oled.h）
├── .mxproject
├── qwe.ioc                  # STM32CubeMX 配置文件
└── README.md

```

## 🛠️ 硬件清单
| 器件 | 说明 |
| ---- | ---- |
| STM32F103C8T6 | 主控，72MHz |
| R60ABD1 | 60GHz 生物毫米波雷达模块 |
| I2C OLED | 一般为 0.96 寸 128×64 |
| 电源 | 按模块要求提供 3.3V / 5V |
| 杜邦线 | 接线 |

## 🔌 硬件接线参考
| STM32F103C8T6 | R60ABD1 | OLED(I2C) |
| ---- | ---- | ---- |
| PA2（USART2_TX） | 雷达 RX | - |
| PA3（USART2_RX） | 雷达 TX | - |
| PB6（I2C1_SCL） | - | SCL |
| PB7（I2C1_SDA） | - | SDA |
| GND | GND | GND |
| VCC | 模块对应电源 | 对应电源 |

> 注意：R60ABD1 多为 3.3V 串口电平，注意电平匹配；OLED 有 3.3V / 5V 版本，不要接错。

## ⚙️ 软件配置
- 时钟：外部 HSE，PLL 倍频到 72 MHz
- USART2：异步串口，波特率参考 R60ABD1 手册，开启接收中断
- I2C1：I2C 主机，驱动 OLED
- 开发环境：Keil MDK-ARM + STM32CubeMX

关键参数（`main.c`）
```c
#define OLED_REFRESH_MS  500
```

- `OLED_REFRESH_MS`：OLED 刷新间隔
- 雷达解析部分：`radar_parse.h / .c`，负责从串口流中提取心率、呼吸等信息，更新全局变量

## 🚀 运行流程

1. 按接线图连接硬件，上电
2. 系统初始化：HAL、时钟、GPIO、I2C、USART
3. OLED 初始化并显示初始界面
4. 雷达解析模块初始化，开启 USART2 接收中断
5. 主循环持续喂数据给雷达解析器
6. 到达刷新时间，更新 OLED 界面
7. 雷达持续上报生命体征；没有新数据时屏幕显示 `---`

## 📺 OLED 显示

```
Health Monitor
HR : xxx bpm
BR : xxx r/m
```

- HR：心率，单位 bpm
- BR：呼吸率，单位 r/m
- 暂无有效数据：`---`

## ❗ 常见问题

1. **OLED 不显示**
   - 检查 SCL / SDA、供电、I2C 地址、OLED 驱动代码
   - 确认 CubeMX I2C 配置正确
2. **一直显示 `---`，收不到心率呼吸**
   - 核对 R60ABD1 波特率、串口接线、协议格式
   - 确认雷达已经开启心率呼吸上报（部分模块需要 AT 指令）
   - 被测人需要在雷达有效范围且尽量保持静止
3. **数据跳动不稳定**
   - 毫米波雷达对肢体晃动敏感，被测者尽量少动
   - 可在解析层增加滤波平滑
4. **屏幕刷新频繁、I2C 负载高**
   - 调大 `OLED_REFRESH_MS`

## ⚠️ 重要声明

- 本项目是学习演示项目，**不能作为医疗设备，不可用于临床诊断**。
- 毫米波雷达存在探测距离、角度、环境干扰限制，请参考模块官方文档。
- 代码仅供嵌入式、毫米波传感技术学习使用。

## 📌 扩展方向

- 在 OLED 增加人体存在、微动状态提示
- 增加串口调试打印
- 增加滤波，让心率呼吸曲线更平滑
- 增加异常心率告警（蜂鸣器）
- 增加蓝牙 / WiFi 上传数据
- 增加按键配置参数

</details><details>
<summary>🇬🇧 English Documentation</summary>## Project Introduction

This project uses **STM32F103C8T6** and **R60ABD1 60GHz biological millimeter-wave radar** for non-contact heart rate and respiration monitoring.
The R60ABD1 detects tiny chest motion and sends vital data through UART. STM32 receives the stream with UART interrupt + ring buffer, parses the radar protocol, and displays heart rate and breath rate on an I2C OLED.

- Non-contact sensing, no wearable sensor
- UART interrupt reception
- Ring buffer and custom protocol parser
- Real-time display on I2C OLED
- Show `---` when no fresh valid data
- Periodic screen refresh to reduce bus load
- Based on STM32 HAL library and STM32CubeMX

## ✨ Features

- USART2 interrupt for R60ABD1 data
- Ring buffer + radar protocol parser (`radar_parse.h / radar_parse.c`)
- Read heart rate, respiration rate, human presence and movement status
- Data update flag for valid / waiting status
- I2C OLED UI with title, HR and BR
- Configurable OLED refresh interval (default: 500 ms)
- Keil MDK-ARM project

## 📁 Project Structure

```
R60ABD1-Health-Monitor/
├── Core/
│   ├── Inc/
│   └── Src/
│       ├── gpio.c
│       ├── i2c.c
│       ├── main.c
│       ├── stm32f1xx_hal_msp.c
│       ├── stm32f1xx_it.c
│       ├── system_stm32f1xx.c
│       └── usart.c
├── Drivers/
├── MDK-ARM/
├── OLED/
├── .mxproject
├── qwe.ioc
└── README.md
```

## 🛠️ Hardware List

表格

| Component | Description |
| --- | --- |
| STM32F103C8T6 | Main MCU, 72 MHz |
| R60ABD1 | 60GHz mmWave radar for heart & breath |
| I2C OLED | Typically 0.96 inch, 128×64 |
| Power supply | 3.3V / 5V following module specs |
| Jumper wires | Connections |

## 🔌 Wiring

表格

| STM32F103C8T6 | R60ABD1 | OLED(I2C) |
| --- | --- | --- |
| PA2 (USART2_TX) | Radar RX | - |
| PA3 (USART2_RX) | Radar TX | - |
| PB6 (I2C1_SCL) | - | SCL |
| PB7 (I2C1_SDA) | - | SDA |
| GND | GND | GND |
| VCC | Module power | Module power |

> 
> Note: R60ABD1 usually uses 3.3V UART level. Check your OLED voltage version.

## ⚙️ Software Configuration

- Clock: HSE, PLL to 72 MHz
- USART2: Asynchronous UART, baud rate according to R60ABD1 datasheet, RX interrupt enabled
- I2C1: I2C master for OLED
- IDE: Keil MDK-ARM + STM32CubeMX

Key macro in `main.c`

```
#define OLED_REFRESH_MS  500
```

## 🚀 Workflow

1. Wire the hardware and power on
2. Initialize HAL, clock, GPIO, I2C, UART
3. Initialize OLED and show default UI
4. Initialize radar parser and enable USART2 RX interrupt
5. Main loop feeds bytes to radar parser
6. Refresh OLED at fixed interval
7. Radar reports vital signs; `---` is shown if no new valid data

## 📺 OLED Display

```
Health Monitor
HR : xxx bpm
BR : xxx r/m
```

- HR: Heart rate, bpm
- BR: Respiration rate, r/m
- `---`: Waiting for valid measurement

## ❗ Troubleshooting

1. **OLED blank**
   - Check SCL/SDA, power, I2C address and OLED driver code
2. **Always `---`, no heart/breath data**
   - Verify baud rate, wiring, protocol and radar output mode
   - Make sure the person is in range and stays still
3. **Unstable, jumping values**
   - The radar is sensitive to body movement. Keep still.
   - Add smoothing filter in parser
4. **Frequent OLED refresh, heavy I2C load**
   - Increase `OLED_REFRESH_MS`

## ⚠️ Disclaimer

- This project is for learning and demonstration only. **It is not a medical device and must not be used for clinical diagnosis.**
- Millimeter-wave radar has limits on range, angle and environmental interference.
- Use this code for embedded and sensor technology study only.

## 📌 Future Improvements

- Show human presence / movement status on OLED
- Add debug UART print
- Add filtering for smoother heart/breath data
- Add buzzer alarm for abnormal heart rate
- Send data via Bluetooth / WiFi
- Add button-based parameter setting

</details>
