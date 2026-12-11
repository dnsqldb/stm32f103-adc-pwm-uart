# STM32F103 기반 ADC-DMA-PWM 실시간 제어 및 UART 모니터링 시스템

가변저항 아날로그 전압($0 \sim 3.3\text{ V}$)을 **1 kHz** 주기로 정밀 샘플링(`TIM3 TRGO` + `ADC1` + `DMA1`)하여 **20 kHz PWM**(`TIM1`) 듀티비를 실시간 제어하고, 시스템 상태(`GPIO PB0`) 및 계측 수치(`USART2`, **115200 bps**)를 직렬 통신으로 출력하는 임베디드 시스템입니다.

---

## 1. 시스템 스펙 및 사용 주변장치 (총 5종)

### Target MCU 및 클럭 구성
* **실보드 (`Nucleo-F103RB`, LQFP64):** `SYSCLK = 72 MHz` (`HSE 8 MHz Bypass × 9`), `HCLK = 72 MHz`, `APB1 = 36 MHz` (`TIM3 = 72 MHz`), `APB2 = 72 MHz` (`TIM1 = 72 MHz`), `ADCCLK = 12 MHz`
* **시뮬레이션 (`Proteus STM32F103C8`, LQFP48):** `SYSCLK = 64 MHz` (`HSI 8 MHz / 2 × 16`), `HCLK = 64 MHz`, `APB1 = 32 MHz` (`TIM3 = 64 MHz`), `APB2 = 64 MHz` (`TIM1 = 64 MHz`), `ADCCLK = 10.67 MHz`

### 주변장치 구성 (필수 3종 + 후보 2종)
| 구분 | 주변장치 | 핀 / 채널 | 핵심 설정값 및 역할 |
| :--- | :--- | :--- | :--- |
| **필수 1** | **ADC (`ADC1`)** | `PA0` (`ADC1_IN0`) | 12-bit 우측 정렬(`0~4095`), `55.5 Cycles`, `TIM3 TRGO` 외부 트리거 기반 **1 kHz** 샘플링 |
| **필수 2** | **PWM (`TIM1`)** | `PA8` (`TIM1_CH1`) | `PSC = 0`, `ARR = 3599` → **20 kHz** ($T = 50\ \mu\text{s}$, 분해능 $11.81\text{ bit}$) 가변 듀티 출력 |
| **필수 3** | **UART (`USART2`)** | `PA2` (`USART2_TX`) | **115200 bps**, `8-N-1` (`BRR = 0x0139`), `100 ms` 주기로 `"ADC=xxxx PWM=xxxx\r\n"` 송신 |
| **후보 1** | **DMA (`DMA1`)** | `DMA1 Channel 1` | `ADC1->DR` 변환 결과를 CPU 개입 없이 전역 변수 `adcValue`로 자동 전송 (`Circular` 모드) |
| **후보 2** | **GPIO (`GPIOB`)** | `PB0` (`Output PP`) | `HAL_ADC_ConvCpltCallback()` 내 핀 토글($1\text{ ms}$ 샘플링 주기 검증) 및 임계값(`>= 2048`) 상태 출력 |
| **트리거** | **Timer (`TIM3`)** | 내부 `TRGO` | `PSC = 71`, `ARR = 999`, `MMS = Update` → **1 kHz** ($T = 1\text{ ms}$) 주기 트리거 생성 |

---

## 2. 동작 요약

### 데이터 흐름 블록도
```text
[가변저항 (0~3.3V)] ──▶ (PA0) ADC1 (12-bit) ◀── [TIM3 TRGO (1 kHz 주기 트리거)]
                              │
                              ▼ (변환 완료 하드웨어 요청)
                       DMA1 Channel 1 (Circular)
                              │
             ┌────────────────┴────────────────┐
             ▼ (변환 완료 인터럽트)             ▼ (전역 변수 adcValue 갱신)
   HAL_ADC_ConvCpltCallback()            Main Loop (while(1), 100 ms 주기)
             │                                 │
             ▼                                 ├──▶ 듀티 환산: pulse = (adcValue × 3600) / 4095
   PB0 핀 레벨 토글 (1 kHz 검증용)             │      └──▶ TIM1 CH1 (PA8): 20 kHz PWM 출력
                                               ├──▶ 임계값 판별 (adcValue >= 2048): PB0 상태 반영
                                               └──▶ USART2 (PA2, 115200 bps): "ADC=xxxx PWM=xxxx" 전송
```

### 단계별 동작 설명
1. **1 kHz 주기 트리거 및 ADC 변환:** `TIM3`가 $1\text{ ms}$마다 `TRGO` 이벤트를 발생시키면 `ADC1`이 `PA0` 핀에 인가된 아날로그 전압($0 \sim 3.3\text{ V}$)을 12비트 디지털 코드(`0~4095`)로 변환합니다.
2. **DMA 자동 전송 및 샘플링 주기 검증:** 변환 완료 즉시 `DMA1 Channel 1`이 결과값을 SRAM 변수 `adcValue`에 적재하고, 전송 완료 콜백(`HAL_ADC_ConvCpltCallback`)에서 `PB0` 핀을 반전시켜 오실로스코프로 $1\text{ kHz}$ 샘플링 주기를 외부 파형으로 검증할 수 있습니다.
3. **실시간 PWM 제어 및 UART 모니터링:** 메인 루프는 최신 `adcValue`를 비례식 `pulse = (adcValue * 3600) / 4095`로 환산해 `TIM1 CCR1` 레지스터에 반영함으로써 `PA8` 핀의 20 kHz PWM 듀티비를 가변하고, 동시에 `USART2`(`PA2`)를 통해 현재 `ADC` 원시값과 `PWM` 펄스 폭 수치를 PC 터미널로 보고합니다.

---

## 3. 시연 동영상 링크

* **Proteus 시뮬레이션 구동 영상:** https://youtu.be/rsIZ9pHB1M4?si=tRodSQwEqVcaqOBA
* **Nucleo-F103RB 실보드 + AD2 계측 영상:** https://youtu.be/u_F-vJi_UlI?si=8wLUm5qbCHmHKg2D
* **공개 방식:** 비공개 업로드 후 `sckim@hknu.kr` 계정 공유 완료

---

## 4. 시뮬레이션(`STM32F103C8`) 및 실보드(`STM32F103RB`) 비교 및 한계 분석

### 시뮬레이션 불가 및 차이 사유
1. **MCU 모델 및 핀 구성 차이:** Proteus 8 VSM 라이브러리에 64핀 `STM32F103RB` 모델이 부재하여 동일 레지스터 구조를 갖는 48핀 `STM32F103C8`을 사용하였습니다. 48핀 패키지에 없는 `PC0~PC12`, `PD2` 대신 양쪽 모두 지원하는 `PA0`, `PA2`, `PA8`, `PB0` 핀으로 설계하여 호환성을 확보하였습니다.
2. **클럭 소스 차이:** 실보드는 ST-LINK 외부 클럭(`HSE Bypass`, $72\text{ MHz}$)을 사용하나, Proteus 가상 모델은 외부 바이패스 입력을 지원하지 않아 내부 오실레이터(`HSI 64 MHz`)로 동작하였습니다. 이에 따라 동일 레지스터 기준 타이머 출력 주파수가 클럭 비($64/72$)만큼 비례 조정됩니다.

### 계측 결과 비교 (가변저항 50% / 1.65 V 기준)
| 비교 항목 | 이론 계산값 (72 MHz) | Proteus 시뮬레이션 (64 MHz) | 실보드 AD2 실측 (72 MHz) |
| :--- | :---: | :---: | :---: |
| **시스템 클럭 (`SYSCLK`)** | $72.00\text{ MHz}$ | $64.00\text{ MHz}$ | $72.00\text{ MHz}$ |
| **PWM 주파수 (`PA8`)** | $20.00\text{ kHz}$ ($50.0\ \mu\text{s}$) | $17.78\text{ kHz}$ ($56.25\ \mu\text{s}$) | **$20.00\text{ kHz}$ ($50.0\ \mu\text{s}$)** |
| **샘플링 주기 (`PB0` 토글)** | $1.00\text{ ms}$ ($1000\text{ Hz}$) | $1.125\text{ ms}$ ($888.9\text{ Hz}$) | **$1.00\text{ ms}$ ($1000\text{ Hz}$)** |
| **50% 입력 시 `ADC` 코드** | `2047` | `2047` | `2014 ~ 2063` |
| **50% 입력 시 `PWM` (`CCR1`)** | `1799` ($49.97\%$) | `1799` ($49.97\%$) | `1770 ~ 1813` |
| **UART 보율 (`PA2`)** | `115200 bps` | `115200 bps` | `115200 bps` |

---

## 5. 저장소 디렉터리 구조

```text
├── README.md                                  # 프로젝트 요약, 스펙, 동작 설명 및 시연 영상 링크
├── .gitignore                                 # 빌드 산출물, 임시 백업, 동영상 및 PDF 제외
├── docs/                                      # 계산 근거 시트 및 AD2·Proteus 검증 캡처 이미지
│   ├── calculation_sheet.md                   # 타이머·ADC·PWM·UART 레지스터 계산 근거 시트
│   ├── fig4_1_cubeide_download_uart.png       # STM32CubeIDE 다운로드 및 UART 수신 화면
│   ├── fig5_1_ad2_trigger_offset.png          # AD2 Scope 트리거 및 채널 오프셋 분리 화면
│   ├── fig5_2_ad2_pwm_uart_sync.png           # 실보드 20 kHz PWM + 115200 bps UART 동시 계측
│   ├── fig5_3_ad2_pb0_1ms_toggle.png          # PB0 1 ms 샘플링 완료 토글 파형
│   ├── fig5_4_ad2_uart_logic_decoding.png     # AD2 Logic Analyzer UART 프레임 디코딩
│   ├── fig6_1_ad2_pwm_duty_49.png             # 실보드 PWM 듀티비 49.053% 계측
│   ├── fig6_2_ad2_pwm_duty_52.png             # 실보드 PWM 듀티비 52.609% 계측
│   ├── fig6_3_ad2_wavegen_1v65.png            # AD2 Wavegen 1.65 V DC 인가 실측
│   ├── fig6_5a_proteus_50pct.png              # Proteus 시뮬레이션 (가변저항 50%)
│   ├── fig6_5b_proteus_75pct.png              # Proteus 시뮬레이션 (가변저항 75%)
│   ├── fig6_5c_proteus_25pct.png              # Proteus 시뮬레이션 (가변저항 25%)
│   └── fig8_1_main_loop_code.png              # 메인 루프 PWM 갱신 및 UART 송신 코드
├── firmware/                                  # STM32CubeIDE 프로젝트 (.ioc 및 사용자 소스)
│   ├── STM32_ADC_PWM_Project.ioc              # (사용자 프로젝트 폴더에서 복사)
│   ├── Inc/                                   # (사용자 프로젝트 폴더에서 복사)
│   └── Src/
│       └── main.c                             # 72 MHz 실보드 구동용 메인 소스 코드
├── proteus/                                   # Proteus 시뮬레이션 파일
│   └── stm32_adc_pwm.pdsprj                   # (사용자 Proteus 폴더에서 복사)
└── schematic/                                 # 회로도 및 하드웨어 핀 매핑 문서
    ├── hardware_wiring_guide.md               # Nucleo-F103RB + AD2 + 가변저항 하드웨어 배선표
    ├── proteus_stm32f103c8_pinout.png         # Proteus STM32F103C8 (48핀) 핀 배치도
    └── proteus_circuit_schematic.png          # Proteus 전체 시뮬레이션 회로도
```
