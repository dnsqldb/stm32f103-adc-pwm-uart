# 하드웨어 배선 및 핀 매핑 가이드

## 1. 실보드 (`Nucleo-F103RB` + `Analog Discovery 2` + 가변저항)
| 연결 대상 | 신호 역할 | Nucleo-F103RB 핀 | 헤더 위치 | AD2 / 외부 소자 연결 |
| :--- | :--- | :--- | :--- | :--- |
| **가변저항** | 아날로그 입력 ($0 \sim 3.3\text{ V}$) | `PA0` (`ADC1_IN0`) | `CN8` (`A0`) | 가변저항 가운데 단자 (양 끝은 `CN6` `3V3`, `GND`) |
| **PWM 출력** | $20\text{ kHz}$ 가변 듀티 출력 | `PA8` (`TIM1_CH1`) | `CN9` (`D7`) | AD2 `Scope Ch1` (`1+`, `1-`는 `GND`) |
| **GPIO 출력** | $1\text{ ms}$ 샘플링 완료 토글 | `PB0` (`GPIO_Output`) | `CN8` (`A3`) | AD2 `Scope Ch2` (`2+`, `2-`는 `GND`) |
| **UART 송신** | `115200 bps` 모니터링 TX | `PA2` (`USART2_TX`) | `CN3` (`RX`) | AD2 `Digital DIO 0` (`Protocol` / `Logic`) |
| **공통 접지** | 기준 전위 (`0 V`) | `GND` | `CN6` / `CN8` | AD2 `GND` (검은선) 공통 연결 |

## 2. 시뮬레이션 (`Proteus STM32F103C8`, 48핀)
| MCU 핀 번호 | 핀 이름 | 연결 소자 및 계측기 | 비고 |
| :---: | :--- | :--- | :--- |
| **8** | `VSSA` | `GROUND` | 아날로그 접지 레일 연결 |
| **9** | `VDDA` | `POWER` (`+3.3V`) | 아날로그 전원 레일 (`VCC/VDD = 3.3 V`) |
| **10** | `PA0-WKUP` | `POT-HG` 와이퍼 단자 | 가변저항 양 끝은 `+3.3V` 및 `GROUND` |
| **12** | `PA2` | `VIRTUAL TERMINAL` `RXD` | 통신 속도 `115200 bps`, `8-N-1` 설정 |
| **18** | `PB0` | `OSCILLOSCOPE` `Channel B` | 샘플링 완료 콜백 토글 관측 |
| **29** | `PA8` | `OSCILLOSCOPE` `Channel A` | PWM 출력 파형 관측 |
| **44** | `BOOT0` | `GROUND` | 메인 플래시 메모리 부팅 고정 |
