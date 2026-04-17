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
- 18 columns + 8 rows = 26 GPIO lines, fits within 2× MCP23017 (32 total GPIO) + 2 nRF52840 direct GPIO

### I²C bus devices

| Device | Address | Purpose |
|--------|---------|--------|
| SSD1306 OLED | 0x3C | Display |
| MAX17048 | 0x36 | Fuel gauge + ALRT interrupt |
| MCP23017 #0 | 0x20 | All 16 matrix columns C0–C15 (input, INT-driven) |
| MCP23017 #1 | 0x21 | All 8 matrix rows R0–R7 (output only) |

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
- Wiring: 3.3V → 470Ω (onboard) → LED → nRF52840 direct GPIO (current-sink, `GPIO_ACTIVE_LOW`)
- GPIO LOW = LED ON; GPIO HIGH = LED OFF
- Driven directly from nRF52840 **D7/P0.11** (Num), **D8/P1.04** (Caps), **D9/P1.06** (Scroll)
- All LED GPIOs are on nRF52840 directly; MCP0 is a pure 16-column input chip

---

## IDC connector pin map

**Connector:** 26-pin IDC, 2×13, 2.54mm pitch  
**Pin 1:** Red stripe side of ribbon cable  
**Numbering:** Odd pins top row, even pins bottom row, left to right

### Column pins (18 columns) — physical IDC routing to MCP0

MCP23017 #0 carries **16 column inputs** following the physical IDC wiring (scrambled MCP pin order).
C12 and C15 connect directly to nRF52840 GPIO with ext. 10 kΩ pull-down + `GPIO_PULL_DOWN`.

**MCP23017 #0 (0x20) — IDC pins for C0–C11, C13, C14, C16, C17:**

| IDC Pin | MCP0 GPIO      | ZMK Col | Keys |
|---------|----------------|---------|------|
|  1 | GPA0 (idx  0) | C4  | F6, 8, I, K, ',', =+, ]} |
|  2 | GPA1 (idx  1) | C7  | Print Screen, Scroll Lock, LAlt, RAlt |
|  3 | GPA2 (idx  2) | C5  | F7, F8, 9, O, L, ., APPS |
|  4 | GPA3 (idx  3) | C9  | 6, 7, Y, U, H, J, N, M |
|  5 | GPA4 (idx  4) | C8  | 4, 5, R, T, F, G, V, B |
|  6 | GPA5 (idx  5) | C2  | F2, F3, F4, 3, E, D, C |
|  7 | GPA6 (idx  6) | C1  | F1, 2, W, S, X, Caps Lock |
|  8 | GPA7 (idx  7) | C0  | ESC, `, Tab, 1, Q, A, Z |
|  9 | GPB0 (idx  8) | C3  | F5, Pause, LCtrl, RCtrl |
| 10 | GPB1 (idx  9) | C6  | F9, F10, F11, F12, BkSpc, \, Enter |
| 13 | GPB2 (idx 10) | C14 | Insert, Right, Num 0, Num 2, Num 5, Num 8, Num / |
| 14 | GPB3 (idx 11) | C10 | 0, -, P, [{, ', ;, /? |
| 15 | GPB4 (idx 12) | C11 | Space, Num Lock, Num 7, Num 4, Num 1, Down, Del |
| 20 | GPB5 (idx 13) | C16 | PgUp, PgDn, Num *, Num 9, Num 6, Num 3, Num ., Num - |
| 23 | GPB6 (idx 14) | C17 | R Win |
| 24 | GPB7 (idx 15) | C13 | L Win |

> All MCP0 columns use ext. 10 kΩ pull-down to GND. INTB → D5/P0.24 (4.7 kΩ ext. pull-up). IOCON.MIRROR=1.

**MCP23017 #1 (0x21) — row outputs only (GPB0–7 = R0–7, GPA0–7 unused):**

| IDC Pin | MCP1 GPIO | ZMK Row | Keys |
|---------|-----------|---------|------|
| 11 | GPB0 (idx  8) | R0 | ESC, F4, F6, F11, LAlt, Space, H, G, ’, Up, Num 0, Num . |
| 12 | GPB1 (idx  9) | R1 | PrtSc, F10, 0, 9, 8, 7, F5, 4, 3, 2, 1, PgDn, End |
| 16 | GPB2 (idx 10) | R2 | PgUp, Home, Del, Ins, =+, -_, F9, F8, 6, 5, F2, F1, `, LCtrl |
| 17 | GPB3 (idx 11) | R3 | Num Ent, Num 3-1, RShift, RWin, \, ;, L, K, J, F, D, S, A |
| 18 | GPB4 (idx 12) | R4 | Num 5/6/4, BkSpc, ]}, [{, F7, T, Y, F3, Tab, Caps, LShft, LWin |
| 19 | GPB5 (idx 13) | R5 | Num 9/+/8/7, Pause, ScLk, P, O, I, U, R, E, W, Q |
| 21 | GPB6 (idx 14) | R6 | Num /, NumLk, Num *, RCtrl, V, C, X, Z, M, ',', ., Enter |
| 22 | GPB7 (idx 15) | R7 | Num -, Right, Down, Left, APPS, /?, RAlt, N, B, F12 |

> MCP1 GPA0–7 are n/c (unused). No INT line needed on MCP1.

**nRF52840 direct GPIO — C12, C15 (ext. 10 kΩ pull-down + nRF internal pull-down):**

| IDC Pin | nRF52840 | Pro Micro | ZMK Col | Keys |
|---------|----------|-----------|---------|------|
| 25 | P1.00 | D6 | C12 | LShift, RShift |
| 26 | P0.09 | D10 | C15 | Home, End, Up, Left, Num +, Num Enter |

---

## nRF52840 GPIO pin allocation

| nRF Pin | Pro Micro | Function |
|---------|-----------|----------|
| P0.06 | D1 | WS2812B DIN (SPI3 MOSI) |
| P0.08 | D0 | MAX17048 ALRT interrupt (GPIO_ACTIVE_LOW; 10 kΩ pull-up onboard Adafruit board) |
| P0.09 | D10 | **C15** column input (IDC 26, `GPIO_ACTIVE_HIGH | GPIO_PULL_DOWN`) |
| P0.11 | D7 | **Num Lock LED** (3.3V→470Ω→LED→GPIO, GPIO_ACTIVE_LOW — current-sink) |
| P0.17 | D2 | I²C SDA |
| P0.20 | D3 | I²C SCL |
| P0.22 | D4 | Boot button (active-low, internal pull-up) |
| P0.24 | D5 | MCP23017 #0 INTB (open-drain, 4.7 kΩ ext. pull-up) |
| P1.00 | D6 | **C12** column input (IDC 25, `GPIO_ACTIVE_HIGH | GPIO_PULL_DOWN`) |
| P1.04 | D8 | **Caps Lock LED** (3.3V→470Ω→LED→GPIO, GPIO_ACTIVE_LOW — current-sink) |
| P1.06 | D9 | **Scroll Lock LED** (3.3V→470Ω→LED→GPIO, GPIO_ACTIVE_LOW — current-sink) |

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
        diode-direction = "row2col";

        col-gpios
            /* C0-C11, C13, C14: MCP0 (scrambled routing to match IDC physical wiring) */
            = <&mcp23017_20  7 GPIO_ACTIVE_HIGH>   /* C0  - IDC  8  MCP0.GPA7 */
            , <&mcp23017_20  6 GPIO_ACTIVE_HIGH>   /* C1  - IDC  7  MCP0.GPA6 */
            , <&mcp23017_20  5 GPIO_ACTIVE_HIGH>   /* C2  - IDC  6  MCP0.GPA5 */
            , <&mcp23017_20  8 GPIO_ACTIVE_HIGH>   /* C3  - IDC  9  MCP0.GPB0 */
            , <&mcp23017_20  0 GPIO_ACTIVE_HIGH>   /* C4  - IDC  1  MCP0.GPA0 */
            , <&mcp23017_20  2 GPIO_ACTIVE_HIGH>   /* C5  - IDC  3  MCP0.GPA2 */
            , <&mcp23017_20  9 GPIO_ACTIVE_HIGH>   /* C6  - IDC 10  MCP0.GPB1 */
            , <&mcp23017_20  1 GPIO_ACTIVE_HIGH>   /* C7  - IDC  2  MCP0.GPA1 */
            , <&mcp23017_20  4 GPIO_ACTIVE_HIGH>   /* C8  - IDC  5  MCP0.GPA4 */
            , <&mcp23017_20  3 GPIO_ACTIVE_HIGH>   /* C9  - IDC  4  MCP0.GPA3 */
            , <&mcp23017_20 11 GPIO_ACTIVE_HIGH>   /* C10 - IDC 14  MCP0.GPB3 */
            , <&mcp23017_20 12 GPIO_ACTIVE_HIGH>   /* C11 - IDC 15  MCP0.GPB4 */
            /* C12: nRF direct GPIO (ext. 10kΩ pull-down + GPIO_PULL_DOWN) */
            , <&gpio1 0 (GPIO_ACTIVE_HIGH | GPIO_PULL_DOWN)>  /* C12 - IDC 25  D6/P1.00  */
            , <&mcp23017_20 15 GPIO_ACTIVE_HIGH>   /* C13 - IDC 24  MCP0.GPB7 */
            , <&mcp23017_20 10 GPIO_ACTIVE_HIGH>   /* C14 - IDC 13  MCP0.GPB2 */
            /* C15: nRF direct GPIO (ext. 10kΩ pull-down + GPIO_PULL_DOWN) */
            , <&gpio0 9 (GPIO_ACTIVE_HIGH | GPIO_PULL_DOWN)>  /* C15 - IDC 26  D10/P0.09 */
            , <&mcp23017_20 13 GPIO_ACTIVE_HIGH>   /* C16 - IDC 20  MCP0.GPB5 */
            , <&mcp23017_20 14 GPIO_ACTIVE_HIGH>   /* C17 - IDC 23  MCP0.GPB6 */
            ;

        row-gpios
            = <&mcp23017_21  8 GPIO_ACTIVE_HIGH>  /* R0 - IDC 11 */
            , <&mcp23017_21  9 GPIO_ACTIVE_HIGH>  /* R1 - IDC 12 */
            , <&mcp23017_21 10 GPIO_ACTIVE_HIGH>  /* R2 - IDC 16 */
            , <&mcp23017_21 11 GPIO_ACTIVE_HIGH>  /* R3 - IDC 17 */
            , <&mcp23017_21 12 GPIO_ACTIVE_HIGH>  /* R4 - IDC 18 */
            , <&mcp23017_21 13 GPIO_ACTIVE_HIGH>  /* R5 - IDC 19 */
            , <&mcp23017_21 14 GPIO_ACTIVE_HIGH>  /* R6 - IDC 21 */
            , <&mcp23017_21 15 GPIO_ACTIVE_HIGH>  /* R7 - IDC 22 */
            ;
    };
};

&i2c0 {
    status = "okay";
    /* SDA → P0.17 (D2), SCL → P0.20 (D3) — defined in board's i2c0_default pinctrl */

    mcp23017_20: mcp23017@20 {
        compatible = "microchip,mcp23017";
        reg = <0x20>;
        gpio-controller;
        #gpio-cells = <2>;
        int-gpios = <&gpio0 24 GPIO_ACTIVE_LOW>;  /* INTB → D5/P0.24; 4.7kΩ ext. pull-up */
    };

    mcp23017_21: mcp23017@21 {
        compatible = "microchip,mcp23017";
        reg = <0x21>;
        gpio-controller;
        #gpio-cells = <2>;
        /* No int-gpios — output-only chip */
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
# CONFIG_ZMK_DISPLAY=y                 # TEMPORARILY DISABLED — OLED physically disconnected
# CONFIG_ZMK_WIDGET_BATTERY_STATUS=y
# CONFIG_ZMK_WIDGET_OUTPUT_STATUS=y
CONFIG_ZMK_BLE=y
CONFIG_BT_DEVICE_NAME="Das Keyboard 3"
CONFIG_ZMK_USB=y
CONFIG_I2C=y
CONFIG_GPIO=y
CONFIG_GPIO_MCP230XX=y
CONFIG_GPIO_MCP230XX_INTERRUPT=y  # enables MCP INT → nRF GPIO ISR → kscan wake
# CONFIG_ZMK_KSCAN_MATRIX_POLLING is NOT set — interrupt-driven kscan.
# Both MCPs have int-gpios wired (MCP0 → D5/P0.24, MCP1 → D6/P1.00).
# Pressing any key asserts the relevant MCP INT, waking the nRF from sleep.
# A cosmetic "Spurious interrupt" log from the MCP work-handler is possible
# when kscan reads REG_GPIO (clearing INTF) before the handler reads INTF;
# this is harmless — key detection is correct.
CONFIG_ZMK_HID_INDICATORS=y
CONFIG_ZMK_PM_SOFT_OFF=y
CONFIG_ZMK_USB_LOGGING=y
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
| Lock LED drive | Direct nRF52840 GPIO D7/D8/D9 (current-sink, GPIO_ACTIVE_LOW) | Frees MCP0 GPB2-4 making MCP0 all-input; enables MCP0 INT line for interrupt kscan; 3.3V→470Ω→LED→GPIO wiring |

---

## Complete key → IDC row/column pin map

Derived from `das_kbd3_ultm.overlay` RC() matrix transform.  
**Row IDC pin** = IDC connector pin carrying that row's drive line (from MCP23017 #1 GPB bank).  
**Col IDC pin** = IDC connector pin carrying that column's sense line (from MCP23017 #0 or #1 GPA bank).

### IDC reference (quick look-up)

| Signal | IDC pin | | Signal | IDC pin |
|--------|---------|---|--------|---------|
| C4     | 1       | | C14    | 13      |
| C7     | 2       | | C10    | 14      |
| C5     | 3       | | C11    | 15      |
| C9     | 4       | | R2     | 16      |
| C8     | 5       | | R3     | 17      |
| C2     | 6       | | R4     | 18      |
| C1     | 7       | | R5     | 19      |
| C0     | 8       | | C16    | 20      |
| C3     | 9       | | R6     | 21      |
| C6     | 10      | | R7     | 22      |
| R0     | 11      | | C17    | 23      |
| R1     | 12      | | C13    | 24      |
|        |         | | C12    | 25      |
|        |         | | C15    | 26      |

### Per-key table (all 104 keys)

| Key         | RC()   | Row | Row IDC | Col | Col IDC |
|-------------|--------|-----|---------|-----|---------|
| **— Function row —** |||||
| ESC         | RC(0,0)  | R0 | 11 | C0  | 8  |
| F1          | RC(2,1)  | R2 | 16 | C1  | 7  |
| F2          | RC(2,2)  | R2 | 16 | C2  | 6  |
| F3          | RC(4,2)  | R4 | 18 | C2  | 6  |
| F4          | RC(0,2)  | R0 | 11 | C2  | 6  |
| F5          | RC(1,3)  | R1 | 12 | C3  | 9  |
| F6          | RC(0,4)  | R0 | 11 | C4  | 1  |
| F7          | RC(4,5)  | R4 | 18 | C5  | 3  |
| F8          | RC(2,5)  | R2 | 16 | C5  | 3  |
| F9          | RC(2,6)  | R2 | 16 | C6  | 10 |
| F10         | RC(1,6)  | R1 | 12 | C6  | 10 |
| F11         | RC(0,6)  | R0 | 11 | C6  | 10 |
| F12         | RC(7,6)  | R7 | 22 | C6  | 10 |
| PrtSc       | RC(1,7)  | R1 | 12 | C7  | 2  |
| Scroll Lock | RC(5,7)  | R5 | 19 | C7  | 2  |
| Pause/Break | RC(5,3)  | R5 | 19 | C3  | 9  |
| **— Number row —** |||||
| `           | RC(2,0)  | R2 | 16 | C0  | 8  |
| 1           | RC(1,0)  | R1 | 12 | C0  | 8  |
| 2           | RC(1,1)  | R1 | 12 | C1  | 7  |
| 3           | RC(1,2)  | R1 | 12 | C2  | 6  |
| 4           | RC(1,8)  | R1 | 12 | C8  | 5  |
| 5           | RC(2,8)  | R2 | 16 | C8  | 5  |
| 6           | RC(2,9)  | R2 | 16 | C9  | 4  |
| 7           | RC(1,9)  | R1 | 12 | C9  | 4  |
| 8           | RC(1,4)  | R1 | 12 | C4  | 1  |
| 9           | RC(1,5)  | R1 | 12 | C5  | 3  |
| 0           | RC(1,10) | R1 | 12 | C10 | 14 |
| -           | RC(2,10) | R2 | 16 | C10 | 14 |
| =           | RC(2,4)  | R2 | 16 | C4  | 1  |
| Backspace   | RC(4,6)  | R4 | 18 | C6  | 10 |
| **— QWERTY row —** |||||
| Tab         | RC(4,0)  | R4 | 18 | C0  | 8  |
| Q           | RC(5,0)  | R5 | 19 | C0  | 8  |
| W           | RC(5,1)  | R5 | 19 | C1  | 7  |
| E           | RC(5,2)  | R5 | 19 | C2  | 6  |
| R           | RC(5,8)  | R5 | 19 | C8  | 5  |
| T           | RC(4,8)  | R4 | 18 | C8  | 5  |
| Y           | RC(4,9)  | R4 | 18 | C9  | 4  |
| U           | RC(5,9)  | R5 | 19 | C9  | 4  |
| I           | RC(5,4)  | R5 | 19 | C4  | 1  |
| O           | RC(5,5)  | R5 | 19 | C5  | 3  |
| P           | RC(5,10) | R5 | 19 | C10 | 14 |
| [{          | RC(4,10) | R4 | 18 | C10 | 14 |
| ]}          | RC(4,4)  | R4 | 18 | C4  | 1  |
| \           | RC(3,6)  | R3 | 17 | C6  | 10 |
| **— Home row —** |||||
| Caps Lock   | RC(4,1)  | R4 | 18 | C1  | 7  |
| A           | RC(3,0)  | R3 | 17 | C0  | 8  |
| S           | RC(3,1)  | R3 | 17 | C1  | 7  |
| D           | RC(3,2)  | R3 | 17 | C2  | 6  |
| F           | RC(3,8)  | R3 | 17 | C8  | 5  |
| G           | RC(0,8)  | R0 | 11 | C8  | 5  |
| H           | RC(0,9)  | R0 | 11 | C9  | 4  |
| J           | RC(3,9)  | R3 | 17 | C9  | 4  |
| K           | RC(3,4)  | R3 | 17 | C4  | 1  |
| L           | RC(3,5)  | R3 | 17 | C5  | 3  |
| ;           | RC(3,10) | R3 | 17 | C10 | 14 |
| '           | RC(0,10) | R0 | 11 | C10 | 14 |
| Enter       | RC(6,6)  | R6 | 21 | C6  | 10 |
| **— Shift row —** |||||
| Left Shift  | RC(4,12) | R4 | 18 | C12 | 25 |
| Z           | RC(6,0)  | R6 | 21 | C0  | 8  |
| X           | RC(6,1)  | R6 | 21 | C1  | 7  |
| C           | RC(6,2)  | R6 | 21 | C2  | 6  |
| V           | RC(6,8)  | R6 | 21 | C8  | 5  |
| B           | RC(7,8)  | R7 | 22 | C8  | 5  |
| N           | RC(7,9)  | R7 | 22 | C9  | 4  |
| M           | RC(6,9)  | R6 | 21 | C9  | 4  |
| ,           | RC(6,4)  | R6 | 21 | C4  | 1  |
| .           | RC(6,5)  | R6 | 21 | C5  | 3  |
| /?          | RC(7,10) | R7 | 22 | C10 | 14 |
| Right Shift | RC(3,12) | R3 | 17 | C12 | 25 |
| **— Bottom row —** |||||
| Left Ctrl   | RC(2,3)  | R2 | 16 | C3  | 9  |
| Left Win    | RC(4,13) | R4 | 18 | C13 | 24 |
| Left Alt    | RC(0,7)  | R0 | 11 | C7  | 2  |
| Space       | RC(0,11) | R0 | 11 | C11 | 15 |
| Right Alt   | RC(7,7)  | R7 | 22 | C7  | 2  |
| Right Win   | RC(3,17) | R3 | 17 | C17 | 23 |
| Apps/Menu   | RC(7,5)  | R7 | 22 | C5  | 3  |
| Right Ctrl  | RC(6,3)  | R6 | 21 | C3  | 9  |
| **— Navigation cluster —** |||||
| Insert      | RC(2,14) | R2 | 16 | C14 | 13 |
| Home        | RC(2,15) | R2 | 16 | C15 | 26 |
| Page Up     | RC(2,16) | R2 | 16 | C16 | 20 |
| Up Arrow    | RC(0,15) | R0 | 11 | C15 | 26 |
| Delete      | RC(2,11) | R2 | 16 | C11 | 15 |
| End         | RC(1,15) | R1 | 12 | C15 | 26 |
| Page Down   | RC(1,16) | R1 | 12 | C16 | 20 |
| Left Arrow  | RC(7,15) | R7 | 22 | C15 | 26 |
| Down Arrow  | RC(7,11) | R7 | 22 | C11 | 15 |
| Right Arrow | RC(7,14) | R7 | 22 | C14 | 13 |
| **— Numpad —** |||||
| Num Lock    | RC(6,11) | R6 | 21 | C11 | 15 |
| Num /       | RC(6,14) | R6 | 21 | C14 | 13 |
| Num *       | RC(6,16) | R6 | 21 | C16 | 20 |
| Num -       | RC(7,16) | R7 | 22 | C16 | 20 |
| Num 7       | RC(5,11) | R5 | 19 | C11 | 15 |
| Num 8       | RC(5,14) | R5 | 19 | C14 | 13 |
| Num 9       | RC(5,16) | R5 | 19 | C16 | 20 |
| Num +       | RC(5,15) | R5 | 19 | C15 | 26 |
| Num 4       | RC(4,11) | R4 | 18 | C11 | 15 |
| Num 5       | RC(4,14) | R4 | 18 | C14 | 13 |
| Num 6       | RC(4,16) | R4 | 18 | C16 | 20 |
| Num 1       | RC(3,11) | R3 | 17 | C11 | 15 |
| Num 2       | RC(3,14) | R3 | 17 | C14 | 13 |
| Num 3       | RC(3,16) | R3 | 17 | C16 | 20 |
| Num Enter   | RC(3,15) | R3 | 17 | C15 | 26 |
| Num 0       | RC(0,14) | R0 | 11 | C14 | 13 |
| Num .       | RC(0,16) | R0 | 11 | C16 | 20 |

---

## Distinguishing row vs column headers on the PCB

The Das Keyboard 3.0 Ultimate PCB (CSI-104-DAS Ver 4.0) uses standard keyboard matrix wiring. Here is how to tell them apart before you ever pick up a multimeter.

### Visual identification

**Column traces** run **vertically** down the PCB (parallel to the columns of keys). Each column trace connects the cathode legs of all diodes in that vertical group to a single header pin. Because diodes are present, current can only flow **one way** across a column line.

**Row traces** run **horizontally** across the PCB. Each row trace connects directly to the anode side of the diode (or to the switch pad that leads to the anode). No diodes on the row side — the row is a plain copper trace.

**Physical clues:**  
- Connectors at the left or top edge of the PCB with a higher pin count and fine pitch are almost always the matrix connector.  
- The PCB silkscreen often labels the connector with a part number or directional arrow. Pin 1 of an IDC connector is the end nearest to the red stripe on the ribbon cable.  
- Columns will typically share a common bus trace that is thinner and runs long distances across the board. Rows will be shorter stubs connecting a row of switch pads.

### Diode orientation rule (row2col)

This board uses **row2col** polarity: diode **anode** at the switch, **cathode** to the column. This means:

```
Switch pad ──[anode|DIODE|cathode]──▶── Column trace ── (10 kΩ pull-down to GND)
Row trace ──────────────────────────────────────────── Switch pad (other leg)
```

- If you probe with your multimeter in **diode mode** from a header pin to a switch pad and get a forward drop (~0.6 V for 1N4148), that pin is a **column** (you are measuring through the diode cathode→anode, i.e., the meter's + lead on the header pin will show a drop only in one direction).  
- If you get continuity (near 0 Ω / beep) directly to a switch pad with no diode drop, that pin is a **row**.

---

## Multimeter probing guide — verify the IDC map from scratch

### Equipment
- Digital multimeter in **continuity / beep mode** (preferred) or **resistance / diode mode**
- Two test probes
- Keyboard PCB with ribbon cable disconnected from any controller
- Printed copy of the IDC pin map above

### Step 1 — Identify pin 1 on the IDC connector

The IDC ribbon connector has a polarising notch or red stripe. With the ribbon cable plugged in, pin 1 is at the **red-stripe end**. On the PCB-side header, confirm pin 1 with a continuity probe against any known reference if the silkscreen is legible.

### Step 2 — Identify column pins (10 kΩ to GND)

1. Set meter to **resistance (Ω) mode**.
2. Place the **black** probe on a bare GND pad (chassis screw hole or power connector ground).
3. Touch the **red** probe to each IDC pin in sequence.
4. A reading of **~10 kΩ** means this is a **column pin** — that's the pull-down resistor you installed.  
   A reading of **0 Ω (or near zero)** means a row pin, LED line, or GND.  
   An **open circuit (OL)** means the pin is unused or not yet wired.

> **Expected column IDC pins:** 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 13, 14, 15, 20, 23, 24, 25, 26  
> **Expected row IDC pins:** 11, 12, 16, 17, 18, 19, 21, 22  
> **LED pins (IDC side is open, connects to MCP0 GPB2-4, not IDC):** not present on IDC

### Step 3 — Confirm which column a pin belongs to

1. Switch meter to **continuity mode**.
2. Place one probe on the IDC pin under test (e.g., IDC pin 8 = C0).
3. With the other probe, tap the **cathode leg** (the leg with the band) of each diode in the suspected column.  
   Continuity confirms this diode's cathode is on that column trace.
4. Cross-reference with the per-key table above: all keys listed under C0 should show continuity on IDC pin 8 via their diode cathode legs. 
   - C0 (IDC 8): ESC, \`, Tab, 1, Q, A, Z

### Step 4 — Confirm which row a pin belongs to

1. Stay in **continuity mode**.
2. Place one probe on the IDC pin under test (e.g., IDC pin 11 = R0).
3. Tap the **switch pad** (the pad that connects to the row trace — the leg without a diode, i.e., the non-cathode leg of the diode or the direct row-side switch pad).  
   Continuity confirms that switch is on that row.
4. Cross-reference with the per-key table: all keys listed under R0 should show continuity on IDC pin 11 via their row-side switch pads.  
   - R0 (IDC 11): ESC, F4, F6, F11, LAlt, Space, G, H, ', Up, Num 0, Num .

### Step 5 — Verify a complete key (both row and column)

For any key, e.g. **ESC**:
1. Locate the ESC switch pads on the PCB.
2. Verify IDC pin 11 (R0) shows continuity to the **row-side** pad of ESC.
3. Verify IDC pin 8 (C0) shows continuity to the **column-side** (diode cathode) pad of ESC.
4. Verify diode **polarity** in diode mode: meter + on IDC pin 8, meter − on IDC pin 11 → should show **~0.6 V** (diode forward drop through the switch). Swap probes → should show **OL** (reverse biased).

If all three checks pass for ESC, the wiring for that key is correct.

### Step 6 — Systematic scan (all 104 keys)

Work row by row using the per-key table:
1. Fix the **black probe on the row IDC pin** (e.g., IDC 11 for R0).
2. Walk the red probe to each key's **row-side switch pad** for that row.
3. All keys in R0 should beep: ESC, F4, F6, F11, LAlt, Space, G, H, ', Up, Num 0, Num .
4. Move to the next row IDC pin and repeat.

Then rotate: fix the **red probe on each column IDC pin** and verify diode continuity (forward drop, not beep) to each key's diode cathode pad in that column.

### Common mistakes to watch for

| Symptom | Likely cause |
|---------|-------------|
| Key never registers | Row IDC or Col IDC mis-wired; diode in backwards |
| Entire row dead | Row IDC pin open (unsoldered wire or wrong IDC pin) |
| Entire column dead | Column IDC pin open, or the 10 kΩ pull-down to GND missing |
| Key registers even when not pressed | Row and column IDC pins swapped for that key's switch |
| Phantom keys in a column | Diode missing or bridged — diode is essential to prevent ghosting |

---

*Document generated from build planning conversation.*  
*PCB: CSI-104-DAS Mother PCB Ver 4.0 — 2008-06-20*
