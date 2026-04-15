# Das Keyboard 3.0 Ultimate — ZMK Controller Upgrade
**Project summary — custom nRF52840 BLE controller build**

---

## Project overview

Replacing the original controller on a Das Keyboard 3.0 Ultimate (Cherry MX Blue switches) with a custom BLE-capable controller based on the Pro Micro nRF52840 v2.0, running ZMK firmware. The keyboard connects over Bluetooth while retaining USB hub functionality via the original Type-C port.

**PCB identification:** CSI-104-DAS Mother PCB Ver 4.0, 2008-06-20  
**Layout:** Full 104-key (ANSI, K45 ISO position unpopulated)  
**Matrix type:** `row2col` (diode anode at switch; cathode to column — columns pulled down 10 kΩ to GND, rows driven active-high)  
**Diode type:** Through-hole, one per switch position

---

## Bill of materials

| # | Part | Source | Notes |
|---|------|--------|-------|
| 1 | Probots Pro Micro nRF52840 v2.0 | Probots | Nice!Nano compatible |
| 1 | Adafruit CH334F Mini 2-Port USB Hub Breakout | Robu.in | USB hub IC |
| 2 | SmartElex USB Type-A Female Breakout | SmartElex | One per hub downstream port |
| 1 | TP4056 Type-C module with protection | — | Onboard Type-C left unused inside case |
| 1 | WLY394058 3.7V 1000mAh LiPo | Robu.in | Confirmed fits case |
| 1 | Adafruit MAX17048 STEMMA QT | Adafruit | Fuel gauge, JST + Qwiic |
| 1 | DFRobot Fermion 0.91" 128×32 I²C OLED | Robu.in | SSD1306 confirmed |
| 3 | Blue LED indicator module | — | 470Ω resistor onboard |
| 1 | Probots WS2812B 1-bit RGB | Probots | Status indicator |
| 2 | CJMCU-2317 MCP23017 breakout | Robu.in | GPIO expansion for matrix |
| 1 | USB Type-C female header/breakout | — | Main external port |
| 1 | Female IDC 26-pin ribbon cable | Owned | Keyboard shield connector |
| 1 | Perfboard 10×15cm minimum | Robu.in | Controller board base |
| — | Male + female pin headers 2.54mm | Robu.in | For socketing all modules |
| — | Jumper wires assorted | Robu.in | Point-to-point wiring |
| 2 | JST PH 2-pin connector (DL20040-PHM-2Y) | — | Battery interconnects |
| — | Solder wire 63/37 | Amazon India | — |
| — | Heat shrink tubing assorted | Amazon India | Battery wire insulation |
| 1 | Slide switch SPDT | Robu.in | Hardware power cutoff |
| 1 | 100µF electrolytic capacitor | Robu.in | 3.3V rail bulk capacitance |
| 1 | Muse Lab nanoDLA Logic Analyzer | Amazon India | I²C/SPI debugging |

---

## Architecture decisions

### Power path
- Single USB Type-C female header as the only external port
- VBUS from Type-C header wired directly to TP4056 VIN pad (bypassing TP4056's onboard Type-C)
- TP4056 protection module handles overcharge, overdischarge, overcurrent, and reverse polarity
- MAX17048 on I²C bus provides accurate fuel gauge (coulomb counting vs SAADC voltage estimate)
- Schottky diode not required — TP4056 protection module covers all battery protection needs

```
USB Type-C header
    VBUS ──→ CH334F VBUS
         ──→ TP4056 VIN pad
    D+/D− ──→ CH334F D+/D−
    GND   ──→ Common GND

TP4056 OUT+ ──→ LiPo BAT+
            ──→ MAX17048 VBAT
            ──→ nRF52840 VCC
```

### USB hub
- CH334F handles upstream (host PC) + 2× downstream Type-A ports
- Both Type-A female breakouts connect to CH334F downstream ports
- nRF52840 connects to CH334F upstream as USB HID device

### GPIO expansion
- 2× MCP23017 (I²C address 0x20 and 0x21) replace shift registers
- MCP23017 chosen over 74HC165/595 for I²C simplicity, ZMK native support, and easier hand-wiring
- 18 columns + 8 rows = 26 GPIO lines, fits within 2× MCP23017 (32 total GPIO)

### I²C bus devices

| Device | Address | Purpose |
|--------|---------|---------|
| SSD1306 OLED | 0x3C | Display |
| MAX17048 | 0x36 | Fuel gauge + ALRT interrupt |
| MCP23017 #0 | 0x20 | Matrix columns C0–C9 + lock LEDs |
| MCP23017 #1 | 0x21 | Matrix columns C10–C17 + rows R0–R7 |

Pull-up resistors: 4.7kΩ on SDA and SCL to 3.3V (check if OLED module already includes them before adding external ones).

### MAX17048 ALRT interrupt

- ALRT pin is open-drain, active-low — assert when SoC falls below threshold
- Wire ALRT → D0 / P0.08 (nRF52840 gpio0 pin 8)
- **No external pull-up needed** — Adafruit STEMMA QT board has 10 kΩ to VIN onboard
- ZMK overlay: `alert-gpios = <&gpio0 8 (GPIO_ACTIVE_LOW | GPIO_PULL_UP)>`
- `alert-low-percent-threshold = <4>` → fires below 4% SoC (CONFIG register ATHD field)
- Driver writes `ATHD = 32 − 4 = 28` on init; edge-falling GPIO interrupt wakes nRF from sleep

### Status RGB LED
- WS2812B single addressable LED
- Red = low battery
- Blue = charging
- Green = fully charged
- Driven from nRF52840 GPIO via single DIN line

### Lock LEDs
- 3× blue LED modules (470Ω onboard) for Num Lock, Caps Lock, Scroll Lock
- Driven from MCP23017 #0 GPB2/3/4 (GPIO expansion, not nRF52840 direct pins)

---

## IDC connector pin map

**Connector:** 26-pin IDC, 2×13, 2.54mm pitch  
**Pin 1:** Red stripe side of ribbon cable  
**Numbering:** Odd pins top row, even pins bottom row, left to right

### Column pins (18 columns) — optimized MCP↔IDC assignment

Pins are assigned so each MCP23017's GPIO pins map to IDC pins in ascending order, eliminating ribbon-cable crossings within each chip's wiring group.

**MCP23017 #0 (0x20) covers IDC pins 1–10 (cols only):**

| IDC Pin | MCP0 GPIO | ZMK Col index | Column | Keys |
|---------|-----------|---------------|--------|------|
| 1  | GPA0 (idx 0) | C4  | 4  | F6, 8, I, K, ,, =+, ]} |
| 2  | GPA1 (idx 1) | C7  | 7  | Print Screen, Scroll Lock, LAlt, RAlt |
| 3  | GPA2 (idx 2) | C5  | 5  | F7, F8, 9, O, L, ., APPS |
| 4  | GPA3 (idx 3) | C9  | 9  | 6, 7, Y, U, H, J, N, M |
| 5  | GPA4 (idx 4) | C8  | 8  | 4, 5, R, T, F, G, V, B |
| 6  | GPA5 (idx 5) | C2  | 2  | F2, F3, F4, 3, E, D, C |
| 7  | GPA6 (idx 6) | C1  | 1  | F1, 2, W, S, X, Caps Lock |
| 8  | GPA7 (idx 7) | C0  | 0  | ESC, `, Tab, 1, Q, A, Z |
| 9  | GPB0 (idx 8) | C3  | 3  | F5, Pause, LCtrl, RCtrl |
| 10 | GPB1 (idx 9) | C6  | 6  | F9, F10, F11, F12, BkSpc, \, Enter |

MCP0 GPB2 (idx 10) = Num Lock LED, GPB3 (idx 11) = Caps Lock LED, GPB4 (idx 12) = Scroll Lock LED.

**MCP23017 #1 (0x21) covers IDC pins 11–26 (remaining cols + all rows):**

| IDC Pin | MCP1 GPIO | ZMK assignment | Column/Row | Notes |
|---------|-----------|----------------|------------|-------|
| 11 | GPB0 (idx  8) | R0 | row-gpios[0] | ESC, F4, F6, F11, LAlt, Space, H, G, ", Up, Num 0, Num . |
| 12 | GPB1 (idx  9) | R1 | row-gpios[1] | PrtSc, F10, 0, 9, 8, 7, F5, 4, 3, 2, 1, PgDn, End |
| 13 | GPA0 (idx  0) | C14 | col-gpios[14] | Insert, Right, Num 0, Num 2, Num 5, Num 8, Num / |
| 14 | GPA1 (idx  1) | C10 | col-gpios[10] | 0, -, P, [{, ", ;, /? |
| 15 | GPA2 (idx  2) | C11 | col-gpios[11] | Space, Num Lock, Num 7, Num 4, Num 1, Down, Del |
| 16 | GPB2 (idx 10) | R2 | row-gpios[2] | PgUp, Home, Delete, Insert, =+, -_, F9, F8, 6, 5, F2, F1, `, LCtrl |
| 17 | GPB3 (idx 11) | R3 | row-gpios[3] | Num Enter, Num 3, Num 2, Num 1, RShift, RWin, \, ;, L, K, J, F, D, S, A |
| 18 | GPB4 (idx 12) | R4 | row-gpios[4] | Num 5, Num 6, Num 4, BkSpc, ]}, [{, F7, T, Y, F3, Tab, Caps Lock, LShift, LWin |
| 19 | GPB5 (idx 13) | R5 | row-gpios[5] | Num 9, Num +, Num 8, Num 7, Pause, Scroll Lock, P, O, I, U, R, E, W, Q |
| 20 | GPA3 (idx  3) | C16 | col-gpios[16] | PgUp, PgDn, Num *, Num 9, Num 6, Num 3, Num ., Num - |
| 21 | GPB6 (idx 14) | R6 | row-gpios[6] | Num /, Num Lock, Num *, RCtrl, V, C, X, Z, M, ,, ., Enter |
| 22 | GPB7 (idx 15) | R7 | row-gpios[7] | Num -, Right, Down, Left, APPS, /?, RAlt, N, B, F12 |
| 23 | GPA4 (idx  4) | C17 | col-gpios[17] | R Win |
| 24 | GPA5 (idx  5) | C13 | col-gpios[13] | L Win |
| 25 | GPA6 (idx  6) | C12 | col-gpios[12] | LShift, RShift |
| 26 | GPA7 (idx  7) | C15 | col-gpios[15] | Home, End, Up, Left, Num +, Num Enter |

---

## nRF52840 GPIO pin allocation

| nRF Pin | Pro Micro | Function |
|---------|-----------|----------|
| P0.06 | D1 | WS2812B DIN (SPI3 MOSI) |
| P0.08 | D0 | MAX17048 ALRT interrupt (GPIO_ACTIVE_LOW; 10 kΩ pull-up onboard Adafruit board) |
| P0.17 | D2 | I²C SDA |
| P0.20 | D3 | I²C SCL |
| P0.22 | D4 | Boot button (active-low, internal pull-up) |
| P0.24 | D5 | MCP23017 #0 INTB (open-drain, 4.7 kΩ ext. pull-up) |
| P1.00 | D6 | MCP23017 #1 INTB (open-drain, 4.7 kΩ ext. pull-up) |

---

## ZMK shield overlay skeleton

```dts
#include <dt-bindings/zmk/matrix_transform.h>

/ {
    chosen {
        zmk,kscan = &kscan0;
        zmk,matrix_transform = &default_transform;
    };

    default_transform: keymap_transform_0 {
        compatible = "zmk,matrix-transform";
        columns = <18>;
        rows = <8>;
        map = <
            /* Full RC() map to be completed */
        >;
    };

    kscan0: kscan {
        compatible = "zmk,kscan-gpio-matrix";
        diode-direction = "row2col";  /* row2col: rows driven high, columns sensed low via ext. 10 kΩ pull-down */

        col-gpios
            = <&mcp23017_20 7 GPIO_ACTIVE_HIGH>   /* C0  - IDC pin  8  MCP0.GPA7 */
            , <&mcp23017_20 6 GPIO_ACTIVE_HIGH>   /* C1  - IDC pin  7  MCP0.GPA6 */
            , <&mcp23017_20 5 GPIO_ACTIVE_HIGH>   /* C2  - IDC pin  6  MCP0.GPA5 */
            , <&mcp23017_20 8 GPIO_ACTIVE_HIGH>   /* C3  - IDC pin  9  MCP0.GPB0 */
            , <&mcp23017_20 0 GPIO_ACTIVE_HIGH>   /* C4  - IDC pin  1  MCP0.GPA0 */
            , <&mcp23017_20 2 GPIO_ACTIVE_HIGH>   /* C5  - IDC pin  3  MCP0.GPA2 */
            , <&mcp23017_20 9 GPIO_ACTIVE_HIGH>   /* C6  - IDC pin 10  MCP0.GPB1 */
            , <&mcp23017_20 1 GPIO_ACTIVE_HIGH>   /* C7  - IDC pin  2  MCP0.GPA1 */
            , <&mcp23017_20 4 GPIO_ACTIVE_HIGH>   /* C8  - IDC pin  5  MCP0.GPA4 */
            , <&mcp23017_20 3 GPIO_ACTIVE_HIGH>   /* C9  - IDC pin  4  MCP0.GPA3 */
            , <&mcp23017_21 1 GPIO_ACTIVE_HIGH>   /* C10 - IDC pin 14  MCP1.GPA1 */
            , <&mcp23017_21 2 GPIO_ACTIVE_HIGH>   /* C11 - IDC pin 15  MCP1.GPA2 */
            , <&mcp23017_21 6 GPIO_ACTIVE_HIGH>   /* C12 - IDC pin 25  MCP1.GPA6 */
            , <&mcp23017_21 5 GPIO_ACTIVE_HIGH>   /* C13 - IDC pin 24  MCP1.GPA5 */
            , <&mcp23017_21 0 GPIO_ACTIVE_HIGH>   /* C14 - IDC pin 13  MCP1.GPA0 */
            , <&mcp23017_21 7 GPIO_ACTIVE_HIGH>   /* C15 - IDC pin 26  MCP1.GPA7 */
            , <&mcp23017_21 3 GPIO_ACTIVE_HIGH>   /* C16 - IDC pin 20  MCP1.GPA3 */
            , <&mcp23017_21 4 GPIO_ACTIVE_HIGH>   /* C17 - IDC pin 23  MCP1.GPA4 */
            ;

        /* row2col: rows are active-high driven outputs; col inputs use ext. 10 kΩ pull-down to GND (MCP23017 has no internal pull-down) */
        row-gpios
            = <&mcp23017_21  8 GPIO_ACTIVE_HIGH>  /* R0 - IDC pin 11  — driven output */
            , <&mcp23017_21  9 GPIO_ACTIVE_HIGH>  /* R1 - IDC pin 12  — driven output */
            , <&mcp23017_21 10 GPIO_ACTIVE_HIGH>  /* R2 - IDC pin 16  — driven output */
            , <&mcp23017_21 11 GPIO_ACTIVE_HIGH>  /* R3 - IDC pin 17  — driven output */
            , <&mcp23017_21 12 GPIO_ACTIVE_HIGH>  /* R4 - IDC pin 18  — driven output */
            , <&mcp23017_21 13 GPIO_ACTIVE_HIGH>  /* R5 - IDC pin 19  — driven output */
            , <&mcp23017_21 14 GPIO_ACTIVE_HIGH>  /* R6 - IDC pin 21  — driven output */
            , <&mcp23017_21 15 GPIO_ACTIVE_HIGH>  /* R7 - IDC pin 22  — driven output */
            ;
    };
};

&i2c0 {
    status = "okay";
    /* SDA → P0.17 (D2), SCL → P0.20 (D3) — defined in board's i2c0_default pinctrl */

    mcp23017_20: mcp23017@20 {
        compatible = "microchip,mcp230xx";
        reg = <0x20>;
        gpio-controller;
        #gpio-cells = <2>;
        int-gpios = <&gpio0 24 GPIO_ACTIVE_LOW>;  /* INTB → D5/P0.24; 4.7kΩ ext. pull-up */
    };

    mcp23017_21: mcp23017@21 {
        compatible = "microchip,mcp230xx";
        reg = <0x21>;
        gpio-controller;
        #gpio-cells = <2>;
        ngpios = <16>;
        int-gpios = <&gpio1 0 GPIO_ACTIVE_LOW>;   /* INTB → D6/P1.00; 4.7kΩ ext. pull-up */
    };

    ssd1306: ssd1306@3c {
        compatible = "solomon,ssd1306fb";
        reg = <0x3c>;
        width = <128>;
        height = <32>;
        segment-offset = <0>;
        page-offset = <0>;
        display-offset = <0>;
        multiplex-ratio = <31>;
        prechargep = <0x22>;
        com-invdir;
    };

    max17048: max17048@36 {
        compatible = "zmk,maxim-max17048";
        reg = <0x36>;
        /* ALRT open-drain → D0/P0.08; 10 kΩ pull-up to VIN already on Adafruit board */
        alert-gpios = <&gpio0 8 (GPIO_ACTIVE_LOW | GPIO_PULL_UP)>;
        alert-low-percent-threshold = <4>;
    };
};
```

---

## ZMK Kconfig fragment

```kconfig
CONFIG_ZMK_KEYBOARD_NAME="Das Keyboard 3"
CONFIG_ZMK_DISPLAY=y
CONFIG_ZMK_WIDGET_BATTERY_STATUS=y
CONFIG_ZMK_WIDGET_OUTPUT_STATUS=y
CONFIG_ZMK_BLE=y
CONFIG_BT_DEVICE_NAME="Das Keyboard 3"
CONFIG_ZMK_USB=y
CONFIG_I2C=y
CONFIG_GPIO=y
CONFIG_GPIO_MCP230XX=y
CONFIG_GPIO_MCP230XX_INTERRUPT=y
CONFIG_ZMK_HID_INDICATORS=y
CONFIG_ZMK_PM_SOFT_OFF=y
```

---

## zmk-config repository structure

```
zmk-config/
├── config/
│   ├── das_keyboard3.conf
│   ├── das_keyboard3.keymap
│   └── boards/
│       └── shields/
│           └── das_keyboard3/
│               ├── das_keyboard3.zmk.yml
│               ├── das_keyboard3.overlay
│               └── Kconfig.shield
└── build.yaml
```

### build.yaml
```yaml
---
include:
  - board: nice_nano_v2
    shield: das_keyboard3
```

---

## Next steps

1. Fork ZMK at github.com/zmkfirmware/zmk
2. Create `zmk-config` repository on GitHub
3. Complete the `RC()` matrix transform map in the overlay
4. Write the keymap file with all 104 key assignments
5. Enable GitHub Actions and trigger first build
6. Flash `.uf2` file to nRF52840 via USB
7. Test matrix with logic analyzer on I²C bus if keys misbehave

---

## Key decisions log

| Decision | Chosen | Reason |
|----------|--------|--------|
| Shift registers vs GPIO expander | MCP23017 | I²C simplicity, ZMK native support, easier hand-wiring |
| Fuel gauge method | MAX17048 | Li-Po flat discharge curve defeats SAADC voltage mapping |
| OLED driver | SSD1306 | ZMK native support confirmed, SH1106 would need extra config |
| Build environment | GitHub Actions | No local toolchain needed |
| Battery protection | TP4056 module (built-in) | Covers all protection, Schottky diode not needed |
| Charge current | 500mA (2kΩ Rprog) | Conservative for 1000mAh cell longevity |
| Matrix direction | row2col | Diode anode at switch; cathode to column — re-confirmed by testing; columns have external 10 kΩ pull-down to GND, rows driven active-high |
| IDC↔MCP wiring | Optimized ascending-pin order | Each MCP's GPIO pins map to IDC pins in ascending order, no ribbon crossings within per-chip group |
| MAX17048 ALRT | GPIO edge interrupt on P0.08 | Open-drain ALRT → nRF P0.08; 10 kΩ pull-up already on Adafruit board; threshold=4% SoC; wakes nRF from ZMK sleep |
| Lock LED drive | MCP23017 #0 GPB2-4 | Frees nRF52840 direct GPIO pins; co-located on MCP0 which is already I²C-polled |

---

*Document generated from build planning conversation.*  
*PCB: CSI-104-DAS Mother PCB Ver 4.0 — 2008-06-20*
