# Practice-Firmware

온디바이스AI SW개발 과정의 **STM32 펌웨어 실습 코드**입니다. (2026.08.12 ~ 08.26)

CubeMX가 만든 `Core/`는 그대로 두고, 직접 작성한 코드는 `MyApp/`에 **드라이버(hw) / 응용(ap)** 계층으로 나눠 모았습니다. 실습마다 커밋을 남겨, 커밋 기록을 따라가면 배운 순서대로 볼 수 있습니다.

- 보드: STM32 NUCLEO-F411RE
- 개발 환경: STM32CubeIDE / CubeMX, CMake, VS Code
- 언어: C (HAL, CMSIS-RTOS2 / FreeRTOS)

## 실습 목록

| 날짜 | 주제 | 핵심 개념 | 코드 |
|---|---|---|---|
| 08.13 | UART 송수신 | Polling → Interrupt 수신 | `myUart.c` |
| 08.14 | UART DMA · 보드 간 채팅 | Circular 버퍼, IDLE 라인 + DMA, STM32 두 대 시리얼 통신 | `myUart.c` |
| 08.18 | 폴더 구조 리팩터링 | Core(자동 생성) / MyApp(직접 작성) 분리, CMake | `MyApp/` |
| 08.18 | ADC | Polling 단일·다중 채널 → Interrupt → DMA, 온도 센서 | `myAdc.c` |
| 08.19 | DHT11 온습도 센서 | 단선(single-wire) 프로토콜 타이밍을 직접 구현 | `myDht11.c` |
| 08.20 | I2C · LCD1602 | I2C 주소 스캔, 문자 LCD 출력 | `myI2c.c`, `myLcd1602.c` |
| 08.21 | MPU6050 · SSD1306 | 가속도·자이로 읽기, OLED 그래픽 출력 연동 | `myMpu6050.c`, `mySsd1306.c` |
| 08.24 | RTC · DS1302 | 내부 RTC 알람, 외부 RTC 모듈 시간 읽기/쓰기 | `myDs1302.c` |
| 08.24 | HC-SR04 초음파 | Trig 10µs 펄스 → Echo 펄스 폭을 µs 단위로 재서 거리 계산 | `myHcSro4.c` |
| 08.25 | Timer · PWM | 주기 인터럽트, PWM LED 밝기(breath) 제어 | `myTimer.c` |
| 08.26 | FreeRTOS | 태스크 2개의 공유 변수 경쟁 → `osMutex`, `atomic_fetch_add`로 해결 | `apMain.c` |

## 폴더 구조

```text
Core/            CubeMX 자동 생성 코드 (main.c, 주변장치 초기화)
Drivers/         ST HAL / CMSIS
Middlewares/     FreeRTOS
MyApp/
├─ ap/apMain.c   실습 시나리오 (초기화, 메인 루프, RTOS 태스크)
└─ hw/driver/    주변장치·센서 드라이버 (my*.c)
led.ioc          CubeMX 설정 파일
```

## 빌드

STM32CubeIDE에서 `led.ioc`를 열거나, CMake 프리셋으로 빌드합니다.

```bash
cmake --preset Debug
cmake --build --preset Debug
```

## 배운 점

- **동기화는 눈으로 확인해야 와닿는다:** 두 태스크가 공유 카운터를 50만 번씩 올리고 손실 개수(Loss Count)를 출력해 경쟁 상태를 확인한 뒤, 뮤텍스와 원자 연산으로 각각 해결해 비교했습니다.
- **같은 기능을 Polling → Interrupt → DMA 순서로 바꿔 보며** CPU가 기다리는 시간이 어떻게 줄어드는지 체감했습니다.
- **드라이버와 응용을 나누는 구조**를 잡아 두니 센서가 늘어나도 `apMain.c`는 초기화와 호출만 남아 읽기 쉬워졌습니다.
