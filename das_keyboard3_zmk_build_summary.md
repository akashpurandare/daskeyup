# Das Keyboard 3.0 Ultimate — ZMK Controller Upgrade
**Project summary — custom nRF52840 BLE controller build**

---

## Project overview

Replacing the original controller on a Das Keyboard 3.0 Ultimate (Cherry MX Blue switches) with a custom BLE-capable controller based on the Pro Micro nRF52840 v2.0, running ZMK firmware. The keyboard connects over Bluetooth while retaining USB hub functionality via the original Type-C port.

**PCB identification:** CSI-104-DAS Mother PCB Ver 4.0, 2008-06-20  
**Layout:** Full 104-key (ANSI, K45 ISO position unpopulated)  
**Matrix type:** `col2row` (diode cathode faces switch hole)  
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
| MAX17048 | 0x36 | Fuel gauge |
| MCP23017 #1 | 0x20 | Matrix columns C0–C7 + rows R0–R7 |
| MCP23017 #2 | 0x21 | Matrix columns C8–C17 |

Pull-up resistors: 4.7kΩ on SDA and SCL to 3.3V (check if OLED module already includes them before adding external ones).

### Status RGB LED
- WS2812B single addressable LED
- Red = low battery
- Blue = charging
- Green = fully charged
- Driven from nRF52840 GPIO via single DIN line

### Lock LEDs
- 3× blue LED modules (470Ω onboard) for Num Lock, Caps Lock, Scroll Lock
- Driven directly from nRF52840 GPIO pins

---

## IDC connector pin map

**Connector:** 26-pin IDC, 2×13, 2.54mm pitch  
**Pin 1:** Red stripe side of ribbon cable  
**Numbering:** Odd pins top row, even pins bottom row, left to right

### Column pins (18 columns)

| Column | IDC Pin | Keys |
|--------|---------|------|
| C0 | 8 | ESC, `, Tab, 1, Q, A, Z |
| C1 | 7 | F1, 2, W, S, X, Caps Lock |
| C2 | 6 | F2, F3, F4, 3, E, D, C |
| C3 | 9 | F5, Pause, LCtrl, RCtrl |
| C4 | 1 | F6, 8, I, K, ,, =+, ]} |
| C5 | 3 | F7, F8, 9, O, L, ., APPS |
| C6 | 10 | F9, F10, F11, F12, BkSpc, \, Enter |
| C7 | 2 | Print Screen, Scroll Lock, LAlt, RAlt |
| C8 | 5 | 4, 5, R, T, F, G, V, B |
| C9 | 4 | 6, 7, Y, U, H, J, N, M |
| C10 | 14 | 0, -, P, [{, ", ;, /? |
| C11 | 15 | Space, Num Lock, Num 7, Num 4, Num 1, Down, Del |
| C12 | 25 | LShift, RShift |
| C13 | 24 | L Win |
| C14 | 13 | Insert, Right, Num 0, Num 2, Num 5, Num 8, Num / |
| C15 | 26 | Home, End, Up, Left, Num +, Num Enter |
| C16 | 20 | PgUp, PgDn, Num *, Num 9, Num 6, Num 3, Num ., Num - |
| C17 | 23 | R Win |

### Row pins (8 rows)

| Row | IDC Pin | Keys |
|-----|---------|------|
| R0 | 11 | ESC, F4, F6, F11, LAlt, Space, H, G, ", Up, Num 0, Num . |
| R1 | 12 | Print Screen, F10, 0, 9, 8, 7, F5, 4, 3, 2, 1, PgDn, End |
| R2 | 16 | PgUp, Home, Delete, Insert, =+, -_, F9, F8, 6, 5, F2, F1, `, LCtrl |
| R3 | 17 | Num Enter, Num 3, Num 2, Num 1, RShift, RWin, \, ;, L, K, J, F, D, S, A |
| R4 | 18 | Num 5, Num 6, Num 4, BkSpc, ]}, [{, F7, T, Y, F3, Tab, Caps Lock, LShift, LWin |
| R5 | 19 | Num 9, Num +, Num 8, Num 7, Pause, Scroll Lock, P, O, I, U, R, E, W, Q |
| R6 | 21 | Num /, Num Lock, Num *, RCtrl, V, C, X, Z, M, ,, ., Enter |
| R7 | 22 | Num -, Right, Down, Left, APPS, /?, RAlt, N, B, F12 |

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
        diode-direction = "col2row";

        col-gpios
            = <&mcp23017_0 0 GPIO_ACTIVE_HIGH>   /* C0  - IDC Pin 8  */
            , <&mcp23017_0 1 GPIO_ACTIVE_HIGH>   /* C1  - IDC Pin 7  */
            , <&mcp23017_0 2 GPIO_ACTIVE_HIGH>   /* C2  - IDC Pin 6  */
            , <&mcp23017_0 3 GPIO_ACTIVE_HIGH>   /* C3  - IDC Pin 9  */
            , <&mcp23017_0 4 GPIO_ACTIVE_HIGH>   /* C4  - IDC Pin 1  */
            , <&mcp23017_0 5 GPIO_ACTIVE_HIGH>   /* C5  - IDC Pin 3  */
            , <&mcp23017_0 6 GPIO_ACTIVE_HIGH>   /* C6  - IDC Pin 10 */
            , <&mcp23017_0 7 GPIO_ACTIVE_HIGH>   /* C7  - IDC Pin 2  */
            , <&mcp23017_1 0 GPIO_ACTIVE_HIGH>   /* C8  - IDC Pin 5  */
            , <&mcp23017_1 1 GPIO_ACTIVE_HIGH>   /* C9  - IDC Pin 4  */
            , <&mcp23017_1 2 GPIO_ACTIVE_HIGH>   /* C10 - IDC Pin 14 */
            , <&mcp23017_1 3 GPIO_ACTIVE_HIGH>   /* C11 - IDC Pin 15 */
            , <&mcp23017_1 4 GPIO_ACTIVE_HIGH>   /* C12 - IDC Pin 25 */
            , <&mcp23017_1 5 GPIO_ACTIVE_HIGH>   /* C13 - IDC Pin 24 */
            , <&mcp23017_1 6 GPIO_ACTIVE_HIGH>   /* C14 - IDC Pin 13 */
            , <&mcp23017_1 7 GPIO_ACTIVE_HIGH>   /* C15 - IDC Pin 26 */
            , <&mcp23017_0 8 GPIO_ACTIVE_HIGH>   /* C16 - IDC Pin 20 */
            , <&mcp23017_0 9 GPIO_ACTIVE_HIGH>   /* C17 - IDC Pin 23 */
            ;

        row-gpios
            = <&mcp23017_1 8  (GPIO_ACTIVE_HIGH | GPIO_PULL_DOWN)>  /* R0 - IDC Pin 11 */
            , <&mcp23017_1 9  (GPIO_ACTIVE_HIGH | GPIO_PULL_DOWN)>  /* R1 - IDC Pin 12 */
            , <&mcp23017_1 10 (GPIO_ACTIVE_HIGH | GPIO_PULL_DOWN)>  /* R2 - IDC Pin 16 */
            , <&mcp23017_1 11 (GPIO_ACTIVE_HIGH | GPIO_PULL_DOWN)>  /* R3 - IDC Pin 17 */
            , <&mcp23017_1 12 (GPIO_ACTIVE_HIGH | GPIO_PULL_DOWN)>  /* R4 - IDC Pin 18 */
            , <&mcp23017_1 13 (GPIO_ACTIVE_HIGH | GPIO_PULL_DOWN)>  /* R5 - IDC Pin 19 */
            , <&mcp23017_1 14 (GPIO_ACTIVE_HIGH | GPIO_PULL_DOWN)>  /* R6 - IDC Pin 21 */
            , <&mcp23017_1 15 (GPIO_ACTIVE_HIGH | GPIO_PULL_DOWN)>  /* R7 - IDC Pin 22 */
            ;
    };
};

&i2c0 {
    status = "okay";
    sda-pin = </* your SDA GPIO */>;
    scl-pin = </* your SCL GPIO */>;

    mcp23017_0: mcp23017@20 {
        compatible = "microchip,mcp230xx";
        reg = <0x20>;
        gpio-controller;
        #gpio-cells = <2>;
    };

    mcp23017_1: mcp23017@21 {
        compatible = "microchip,mcp230xx";
        reg = <0x21>;
        gpio-controller;
        #gpio-cells = <2>;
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
    };

    max17048: max17048@36 {
        compatible = "maxim,max17048";
        reg = <0x36>;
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
| Matrix direction | col2row | Diode cathode faces switch hole — confirmed by probing |

---

*Document generated from build planning conversation.*  
*PCB: CSI-104-DAS Mother PCB Ver 4.0 — 2008-06-20*
