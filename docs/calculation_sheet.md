# 주변장치 레지스터 및 클럭 계산 근거 시트

모든 계산은 **식 → 대입 → 결과 → 사용한 레지스터/설정값** 순서로 정리하였습니다.

---

## 1. 시스템 및 주변장치 클럭 (`SYSCLK`, `APB1`, `APB2`, `ADCCLK`)
* **식:**
  $$\text{SYSCLK} = f_{\text{HSE}} \times \text{PLLMUL}, \quad \text{PCLK1} = \frac{\text{HCLK}}{\text{APB1\_DIV}}, \quad \text{PCLK2} = \frac{\text{HCLK}}{\text{APB2\_DIV}}, \quad \text{ADCCLK} = \frac{\text{PCLK2}}{\text{ADC\_DIV}}$$
* **대입:**
  - $f_{\text{HSE}} = 8\text{ MHz}$ (ST-LINK MCO Bypass), $\text{PLLMUL} = 9$, $\text{AHB\_DIV} = 1$, $\text{APB1\_DIV} = 2$, $\text{APB2\_DIV} = 1$, $\text{ADC\_DIV} = 6$
  - $\text{SYSCLK} = 8\text{ MHz} \times 9$, $\text{PCLK1} = 72\text{ MHz} / 2$, $\text{PCLK2} = 72\text{ MHz} / 1$, $\text{ADCCLK} = 72\text{ MHz} / 6$
* **결과:**
  - $\text{SYSCLK} = 72\text{ MHz}$, $\text{HCLK} = 72\text{ MHz}$, $\text{PCLK1} = 36\text{ MHz}$ ($f_{\text{TIM3}} = 72\text{ MHz}$), $\text{PCLK2} = 72\text{ MHz}$ ($f_{\text{TIM1}} = 72\text{ MHz}$), $\text{ADCCLK} = 12\text{ MHz}$ ($\le 14\text{ MHz}$ 충족)
* **사용한 레지스터/설정값:**
  - `RCC->CR` (`HSEON=1`, `HSEBYP=1`, `PLLON=1`), `RCC->CFGR` (`PLLSRC=1`, `PLLMULL=0111` [×9], `PPRE1=100` [/2], `PPRE2=000` [/1], `ADCPRE=10` [/6]), `FLASH->ACR` (`LATENCY=010` [2 Wait states])

---

## 2. TIM3 트리거 타이머 (1 kHz 샘플링 주기)
* **식:**
  $$f_{\text{TRGO}} = \frac{f_{\text{TIM3}}}{(\text{PSC} + 1)(\text{ARR} + 1)}, \quad T_s = \frac{1}{f_{\text{TRGO}}}$$
* **대입:**
  - $f_{\text{TIM3}} = 72\text{ MHz}$, $\text{PSC} = 71$, $\text{ARR} = 999$
  - $f_{\text{TRGO}} = \frac{72 \times 10^6}{(71 + 1)(999 + 1)} = \frac{72 \times 10^6}{72 \times 1000}$
* **결과:**
  - $f_{\text{TRGO}} = 1000\text{ Hz} = 1\text{ kHz}$, 샘플링 주기 $T_s = 1\text{ ms}$
* **사용한 레지스터/설정값:**
  - `TIM3->PSC = 71`, `TIM3->ARR = 999`, `TIM3->CR2` (`MMS[2:0] = 010`, Update 이벤트를 `TRGO`로 출력)

---

## 3. ADC1 변환 시간 및 디지털 코드 환산
* **식:**
  $$T_{\text{conv}} = \frac{N_{\text{sample}} + 12.5}{f_{\text{ADCCLK}}}, \quad D_{\text{ADC}} = \left\lfloor \frac{V_{\text{in}}}{V_{\text{DDA}}} \times (2^{12} - 1) \right\rfloor$$
* **대입:**
  - $N_{\text{sample}} = 55.5\text{ cycles}$, $f_{\text{ADCCLK}} = 12\text{ MHz}$, $V_{\text{DDA}} = 3.3\text{ V}$, $V_{\text{in}} = 1.65\text{ V}$
  - $T_{\text{conv}} = \frac{55.5 + 12.5}{12 \times 10^6} = \frac{68}{12 \times 10^6}$, $D_{\text{ADC}} = \left\lfloor \frac{1.65}{3.3} \times 4095 \right\rfloor$
* **결과:**
  - $T_{\text{conv}} \approx 5.67\ \mu\text{s}$ (샘플링 주기 $1000\ \mu\text{s}$의 $0.57\%$), $1.65\text{ V}$ 입력 시 $D_{\text{ADC}} = 2047$ ($0.806\text{ mV/LSB}$)
* **사용한 레지스터/설정값:**
  - `ADC1->SMPR2` (`SMP0[2:0] = 101`, 55.5 cycles), `ADC1->CR2` (`EXTSEL[2:0] = 100` [`TIM3_TRGO`], `EXTTRIG = 1`, `DMA = 1`, `ALIGN = 0`)

---

## 4. TIM1 PWM 주파수 (20 kHz) 및 듀티 제어
* **식:**
  $$f_{\text{PWM}} = \frac{f_{\text{TIM1}}}{(\text{PSC} + 1)(\text{ARR} + 1)}, \quad \text{CCR1} = \left\lfloor \frac{D_{\text{ADC}} \times (\text{ARR} + 1)}{4095} \right\rfloor$$
* **대입:**
  - $f_{\text{TIM1}} = 72\text{ MHz}$, $\text{PSC} = 0$, $\text{ARR} = 3599$, $D_{\text{ADC}} = 2047$
  - $f_{\text{PWM}} = \frac{72 \times 10^6}{(0 + 1)(3599 + 1)} = \frac{72 \times 10^6}{3600}$, $\text{CCR1} = \left\lfloor \frac{2047 \times 3600}{4095} \right\rfloor$
* **결과:**
  - $f_{\text{PWM}} = 20000\text{ Hz} = 20\text{ kHz}$ ($T_{\text{PWM}} = 50\ \mu\text{s}$, 듀티 분해능 $1/3600 \approx 11.81\text{ bit}$), 50% 입력 시 $\text{CCR1} = 1799$ ($49.97\%$)
* **사용한 레지스터/설정값:**
  - `TIM1->PSC = 0`, `TIM1->ARR = 3599`, `TIM1->CCR1 = pulse` ($0 \sim 3599$), `TIM1->CCMR1` (`OC1M[2:0] = 110`, PWM Mode 1), `TIM1->CCER` (`CC1E = 1`), `TIM1->BDTR` (`MOE = 1`)

---

## 5. USART2 통신 보율 (115200 bps)
* **식:**
  $$\text{USARTDIV} = \frac{f_{\text{PCLK1}}}{16 \times \text{BaudRate}}$$
* **대입:**
  - $f_{\text{PCLK1}} = 36\text{ MHz}$, $\text{BaudRate} = 115200\text{ bps}$ → $\text{USARTDIV} = \frac{36 \times 10^6}{16 \times 115200}$
* **결과:**
  - $\text{USARTDIV} = 19.53125$ → $\text{Mantissa} = 19\ (\text{0x13})$, $\text{Fraction} = \text{round}(0.53125 \times 16) = 9\ (\text{0x9})$, 실제 보율 $115016\text{ bps}$ (오차율 $0.16\%$)
* **사용한 레지스터/설정값:**
  - `USART2->BRR = 0x0139`, `USART2->CR1` (`UE = 1`, `TE = 1`, `RE = 1`, `M = 0`, `PCE = 0`), `USART2->CR2` (`STOP[1:0] = 00`)
