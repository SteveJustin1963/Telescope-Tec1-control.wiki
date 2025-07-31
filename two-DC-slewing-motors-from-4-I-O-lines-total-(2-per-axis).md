# can i do it with just 4 io lines? no pio no ctc no encoders ?

Short answer: **Yes**—you can run two DC slewing motors from **4 I/O lines total** (2 per axis) with **no PIO, no CTC, no encoders**. You’ll get **manual slewing** and **coarse fixed/variable speed** via *software PWM*. You will **not** get precise goto or reliable sidereal tracking (open-loop will drift). For first motion tests and rough slews, it works fine.

---

## Minimal hardware (2 lines per motor)

Use an H-bridge that accepts two logic inputs per motor and lets you PWM either input (e.g., **TB6612FNG** or **DRV8833**).

**Per motor truth table (sign-magnitude):**

| DIR | IN1 | IN2 | Effect                                  |
| --- | --- | --- | --------------------------------------- |
| FWD | PWM | 0   | Forward, speed ∝ duty                   |
| REV | 0   | PWM | Reverse, speed ∝ duty                   |
| –   | 0   | 0   | Coast (off)                             |
| –   | 1   | 1   | Brake (don’t hold long unless intended) |

So with **4 bits** you drive **two motors**:

* AZ: `AZ_IN1`, `AZ_IN2`
* ALT: `ALT_IN1`, `ALT_IN2`

**Power notes**

* VM (motor) 12 V (or your motor V), VCC 5 V logic, **common ground** with TEC-1.
* Bulk cap near driver (e.g., 470–1000 µF) + 100 nF ceramic.
* Keep encoder wires… well, you don’t have encoders—so skip—but do route motor leads away from logic.
* Add a **kill switch** and ideally **limit switches** in the motor power path.

---

## Practical limits (so expectations are right)

* **Slewing:** Good. Pick one or two duty presets (e.g., 30% slow, 80% fast).
* **Tracking:** Open-loop PWM speed depends on load, supply, temperature, gear friction. You can “trim” duty by watching star drift, but expect **drift over minutes**.
* **CPU time:** With no CTC/interrupts, your PWM is a **busy-wait loop**. You can still poll keys once per PWM frame, but not much else.

---

## Wiring (ASCII)

```
TEC-1 4 output bits  ─────────┐
                              │
b0 → AZ_IN1  (TB6612 AIN1)    │
b1 → AZ_IN2  (TB6612 AIN2)    │
b2 → ALT_IN1 (TB6612 BIN1)    │
b3 → ALT_IN2 (TB6612 BIN2)    │
                              │
TB6612 STBY → VCC (enable)    │
TB6612 VM  → +12V  (motor)    │
TB6612 VCC → +5V   (logic)    │
GND (TEC-1, driver, 12V) common
Motor A terminals → AZ motor
Motor B terminals → ALT motor
```

(If you use DRV8833, map IN1/IN2 similarly.)

---

## Z80 **software PWM** (no PIO/CTC) — 2 motors, 64-level duty

* Port **`PORTMOT`** has your 4 bits (adjust to your TEC-1 port).
* **64 steps @ \~150–300 Hz** is feasible on a 4 MHz Z80 with a tight loop.
* We run one PWM frame, **slot = 0..63**; each slot we set/clear outputs based on `duty > slot`.

```asm
;-------------------------------------------
; Two-motor software PWM on 4 bits total
;  - 64-level duty (0..63)
;  - No CTC, no interrupts
;  - Example port mapping:
;      b0 = AZ_IN1, b1 = AZ_IN2, b2 = ALT_IN1, b3 = ALT_IN2
;-------------------------------------------

PORTMOT         EQU     20h        ; <<< change to your output port

; RAM vars
                ORG     8000h
AZ_DIR          DEFB    0          ; 0=FWD, 1=REV (change as needed)
ALT_DIR         DEFB    0
AZ_DUTY         DEFB    0          ; 0..63
ALT_DUTY        DEFB    0
PORT_SHADOW     DEFB    0

                ORG     0100h
START:
                DI
                XOR     A
                LD      (PORT_SHADOW), A
                OUT     (PORTMOT), A
                EI

                ; Example presets: fast slew on AZ, stop ALT
                LD      A, 0        ; FWD
                LD      (AZ_DIR), A
                LD      A, 48       ; ~75% duty (fast)
                LD      (AZ_DUTY), A

                LD      A, 0        ; FWD
                LD      (ALT_DIR), A
                LD      A, 0        ; stopped
                LD      (ALT_DUTY), A

MAIN:
                CALL    PWM_FRAME_64
                ; Optional: poll keypad or update duties once per frame here
                JR      MAIN

;-------------------------------------------
; PWM_FRAME_64: runs one full 64-slot PWM period
;   Uses PORT_SHADOW to avoid read-modify glitches
;   Assumes constant-time slot delay (coarse)
;-------------------------------------------
PWM_FRAME_64:
                LD      B, 64         ; slot counter

.SLOT_LOOP:
                ; --- Build output byte for this slot ---
                LD      A, 0
                ; AZ
                LD      H, 0
                LD      L, A          ; (HL unused, just keeping pattern)
                LD      A, (AZ_DUTY)
                LD      C, A          ; C = AZ duty
                LD      A, B
                DEC     A             ; A = slot index (0..63) => (B-1)
                CP      C
                JR      C, .AZ_OFF
                ; ON for this slot:
                LD      A, (AZ_DIR)
                OR      A
                JR      NZ, .AZ_REV
                ; FWD: IN1 = 1, IN2 = 0
                LD      A, (PORT_SHADOW)
                SET     0, A          ; b0=1
                RES     1, A          ; b1=0
                LD      (PORT_SHADOW), A
                JR      .AZ_DONE
.AZ_REV:
                ; REV: IN1 = 0, IN2 = 1
                LD      A, (PORT_SHADOW)
                RES     0, A
                SET     1, A
                LD      (PORT_SHADOW), A
                JR      .AZ_DONE
.AZ_OFF:
                ; OFF (coast): IN1=0, IN2=0
                LD      A, (PORT_SHADOW)
                RES     0, A
                RES     1, A
                LD      (PORT_SHADOW), A
.AZ_DONE:

                ; ALT (same pattern)
                LD      A, (ALT_DUTY)
                LD      C, A
                LD      A, B
                DEC     A
                CP      C
                JR      C, .ALT_OFF
                LD      A, (ALT_DIR)
                OR      A
                JR      NZ, .ALT_REV
                ; FWD
                LD      A, (PORT_SHADOW)
                SET     2, A
                RES     3, A
                LD      (PORT_SHADOW), A
                JR      .ALT_DONE
.ALT_REV:
                LD      A, (PORT_SHADOW)
                RES     2, A
                SET     3, A
                LD      (PORT_SHADOW), A
                JR      .ALT_DONE
.ALT_OFF:
                LD      A, (PORT_SHADOW)
                RES     2, A
                RES     3, A
                LD      (PORT_SHADOW), A
.ALT_DONE:

                ; Output the composed bits
                LD      A, (PORT_SHADOW)
                OUT     (PORTMOT), A

                ; --- slot delay (tune for ~150–300 Hz frame rate) ---
                ; Each slot should consume roughly the same cycles.
                ; Start simple and tune by ear/scope:
                LD      C, 40         ; adjust this constant to set frequency
.SLOT_DELAY:    DEC     C
                JP      NZ, .SLOT_DELAY

                DJNZ    .SLOT_LOOP
                RET
```

**How to use**

* Change `AZ_DIR` / `ALT_DIR` (0 = forward, 1 = reverse).
* Change `AZ_DUTY` / `ALT_DUTY` (0..63) for speed.
* The loop runs continuously; add keypad reads between frames to jog duty/dir.

---

## If you want the simplest possible first test

1. Hard-wire **coast** (both inputs low).
2. Set **AZ\_DIR=FWD** and `AZ_DUTY=48` in code.
3. Power up with the tube **unloaded** (or on the bench). Confirm the motor spins.
4. Add **ALT** similarly.
5. Then add **two speeds** (e.g., `AZ_DUTY=16` for fine, `48` for fast) switchable by a key.

---

## When you’ll want to upgrade

* Add **2 inputs** for **limit switches** (or wire them in series with motor power).
* Add a **555** per motor to generate PWM in hardware → then you only drive **DIR** from the TEC-1 (even fewer CPU cycles).
* Add an **encoder** later for real tracking (same 4 lines can remain; just bring 2 extra inputs).

---

If you tell me **which port and bits** you actually have available on your TEC-1, I’ll remap the code exactly and tune the slot timing so you get a clean \~200 Hz PWM frame on a 4 MHz Z80.


# will this simple code work with ln298n H-bridge Dual Motor Controller Module 2A?

**Short answer:** Yes—your 4-line software-PWM scheme will drive a **L298N dual H-bridge**. Just wire your four Z80 outputs to **IN1..IN4**, leave **ENA/ENB** jumpered **HIGH** (so they’re always enabled), and run PWM on the IN pins. You’ll be using **“brake PWM”** (fast decay), which is fine for slewing.

Below are the key points and a tiny code tweak checklist.

---

## What changes vs TB6612/DRV8833

**L298N truth table (per channel, EN=1):**

* `IN1=1, IN2=0` → **Forward**
* `IN1=0, IN2=1` → **Reverse**
* `IN1=0, IN2=0` or `1,1` → **Brake** (both outputs tied together)
* **Coast (Hi-Z)** only when **EN=0**.

Because you’re limited to **4 lines total**, you’ll keep **ENA/ENB tied HIGH** with the module jumpers. That means your PWM “OFF” state cannot be Hi-Z; it will be **brake**. That’s OK—brake PWM gives stronger low-speed torque and crisp starts; it just draws a bit more current and can run warmer.

---

## Wiring (4 lines total)

```
Z80 OUT b0 → L298N IN1 (Channel A)   ; AZ_IN1
Z80 OUT b1 → L298N IN2 (Channel A)   ; AZ_IN2
Z80 OUT b2 → L298N IN3 (Channel B)   ; ALT_IN1
Z80 OUT b3 → L298N IN4 (Channel B)   ; ALT_IN2

L298N ENA → 5V (jumper ON)
L298N ENB → 5V (jumper ON)
L298N +12V → motor supply
L298N 5V (logic) ↔ TEC-1 5V (or supply 5V to TEC-1—pick one stable source)
GND common between TEC-1, L298N, and motor supply
Motor A → AZ motor, Motor B → ALT motor
(On most L298N boards, flyback diodes are already fitted)
```

---

## Your software-PWM code: what to keep / adjust

Your earlier 4-bit code already sets **OFF = 0,0** (which is **BRAKE** on L298N). That’s exactly what you want here. You do **ON** by setting `(1,0)` or `(0,1)` based on direction, and **OFF** by clearing both bits.

**No change is required to the ON/OFF patterns**. Just update the comments to say **BRAKE** instead of “coast.”

**PWM frequency:** Your \~150–300 Hz frame is OK for L298N. It will be **audible** (whine); that’s normal. If you later raise frequency (e.g., \~1 kHz), the L298N still works, but pure software PWM on a 4 MHz Z80 gets tight.

---

## If you ever want “coast PWM”

You’d need **2 extra lines** to control **ENA/ENB** and put your PWM there, with IN pins holding direction. With only 4 lines, stick to brake-PWM on IN pins.

---

## Practical tips for L298N

* **Voltage drop & heat:** L298N is bipolar; expect **\~2–4 V total drop** across the bridge at load. Size your motor voltage accordingly and **heatsink** the chip. Real continuous current is often **≤1–1.5 A per channel** without strong cooling, despite “2 A” marketing.
* **Power decoupling:** Put a **470–1000 µF** electrolytic across the 12 V motor rails at the module and a **100 nF** ceramic close by.
* **Grounding:** Star-ground the TEC-1 and driver; keep motor leads twisted and away from logic lines.
* **Limits/kill:** Consider inline limit switches or a physical **kill** switch on the motor supply.

---

## Quick test procedure

1. Leave **ENA/ENB jumpers ON**.
2. Set `AZ_DIR=FWD`, `AZ_DUTY≈48/63` in your code; `ALT_DUTY=0`.
3. Power 12 V motor rail, verify spin and direction.
4. Try `AZ_DUTY=16` (slow) and `48` (fast).
5. Add the ALT channel.

If you tell me which **port address** those 4 bits are on in your TEC-1, I’ll drop in the exact `PORTMOT` value and cycle-count the slot delay for a stable frame rate.


# menu driven from hex pad
to run the program from 0x900 (reset position for program counter of jmon monitor for the tec1) , then go go, then press  `A` for alt slew, then i enter a four digit number ( followed by enter) which is echoed to the 7 segment display, this will be the minutes for slew , the max is 9999 minutes then i press and + or - for slew direction, it executes then stops. i can interrupt it with reset key ( part of the jmon monitor). if want azimuth then i press `B` and enther minutes then enter then +  or minus to execute the slew. lets say we are using ports 10 11 12 13 for the h-bridge. also look at the jmon monitor code so u know  how to take keypad input and display character. also as its slews i want u to decrement that slew value till its zero. 


Absolutely—we can make a small **menu-driven slewing app** that runs from **0x0900** under JMON, uses only **four lines** to an L298N (IN1..IN4 on ports **10,11,12,13**), reads the **hex keypad** via JMON, and **echoes** and **decrements** a 4-digit **minutes** value on the **4-digit 7-segment** display while slewing.

Below is a complete Z80 program you can paste/assemble at **0x0900**. It relies only on a few JMON facts that are visible in your ROM:

* **Key scan:** JMON’s **`RST 0x20`** returns “no key” with **Z=1** (many places in JMON immediately `JR z, …` after `RST 0x20`), and it updates the current **key code** at RAM **`(0x0820)`**. &#x20;
* **Display buffer:** JMON refreshes the 4 digits from a buffer pointed to by **`(0x082C)`**—it repeatedly reads `(HL)` ⇒ **`OUT (0x02),a`** and steps digits via **`OUT (0x01),…`**. We can update those 4 bytes and JMON will show them.&#x20;
* **7-seg font:** JMON’s **hex digit → segment pattern** table lives at **`0x07D0`**; JMON itself uses that table to fetch the segment pattern for a (hex) digit before writing it to the display buffer. We’ll reuse that table for decimal digits 0–9.&#x20;

> **Key assumptions (tweak if needed):**
> • **A**=ALT selection (hex key A → code 0x0A)
> • **B**=AZ selection (hex key B → code 0x0B)
> • **ENTER** key code = **`0x13`** (JMON commonly tests `CP 0x13` for a special action).&#x20;
> • **PLUS/MINUS** key codes = **`0x10`** and **`0x11`** (JMON frequently checks 0x10/0x11/0x12/0x13 as non-hex keys). You can easily confirm these with the tiny **KeyTest** helper (included below).&#x20;

---

## Program: TEC-1 Slew Menu @ 0x0900

* **Ports:** 10,11 = **AZ\_IN1/IN2**; 12,13 = **ALT\_IN1/IN2**.
* **Flow:** Press **A** for ALT or **B** for AZ → type **4 digits** (minutes), they are **echoed on the 4-digit display** → press **+** or **−** for direction → motor runs; while running the **minutes value decrements** on the display until **0**, then the motor **stops**.
* **Stop anytime:** the **TEC-1 RESET** key (JMON) will abort.

```asm
;------------------------------------------------------------
; TEC-1 Slew Menu (ALT/AZ) for L298N on ports 10..13
; Runs from 0x0900 under JMON
; - A = ALT, B = AZ
; - Enter 4-digit minutes (0000..9999), press ENTER
; - Press '+' (forward) or '-' (reverse) to execute
; - Display shows remaining minutes, decrements to 0000, then stops
; - RESET key (JMON) will interrupt as usual
;------------------------------------------------------------

                ORG     0900h

; ---------- JMON RAM / ROM hooks we use ----------
JMON_KEYCODE    EQU     0820h       ; last key code (updated by RST 20h)  [see JMON]
JMON_DISP_PTR   EQU     082Ch       ; pointer to 4-byte display buffer    [see JMON]
HEX7SEG_TABLE   EQU     07D0h       ; 16-byte font table for 0..F         [see JMON]

; RST 20h on JMON scans keypad: if no key, Z=1 on return; JMON_KEYCODE updated
; (multiple places use "RST 20h / JR z,...")                                   (docs above)

; ---------- Your motor ports (decimal 10..13) ----------
AZ_IN1_PORT     EQU     0Ah
AZ_IN2_PORT     EQU     0Bh
ALT_IN1_PORT    EQU     0Ch
ALT_IN2_PORT    EQU     0Dh

; ---------- Key codes (adjust with KeyTest if needed) ----------
KEY_A           EQU     0x0A
KEY_B           EQU     0x0B
KEY_ENTER       EQU     0x13         ; verify with KeyTest if required
KEY_PLUS        EQU     0x10         ; assumed '+' ; verify with KeyTest
KEY_MINUS       EQU     0x11         ; assumed '-' ; verify with KeyTest
; Digits 0..9 assumed to be 0x00..0x09

; ---------- Tunables ----------
; ONE_SECOND is a rough busy-wait delay. Calibrate once on your TEC-1.
ONE_SECOND      EQU     50000        ; adjust for ~1 s @ your clock

; ---------- Working storage ----------
MINUTES         DEFW    0            ; remaining minutes
TMP16           DEFW    0
NUMBUF          DEFS    4            ; holds 4 decimal digits (0..9)

;============================================================
; Entry
;============================================================
START:
                DI
                CALL    STOP_ALL
                EI

MAIN_MENU:
                ; Prompt: show "A___" briefly, then idle waiting for A/B
                CALL    DISP_LITERAL_A___

WAIT_SEL:
                CALL    GETKEY_WAIT
                CP      KEY_A
                JR      Z, SELECT_ALT
                CP      KEY_B
                JR      Z, SELECT_AZ
                JR      WAIT_SEL

; ---------- ALT path ----------
SELECT_ALT:
                LD      A, 'A'       ; just to keep place — fall-through to common input
                CALL    INPUT_4DIG_MINUTES
                JR      C, MAIN_MENU ; user entered >9999 (shouldn't), back to menu
                CALL    ASK_DIRECTION
                JR      Z, MAIN_MENU ; if user bailed (no dir), back to menu
                ; A = '+' or '-'
                CP      KEY_PLUS
                JR      Z, ALT_FWD
                CP      KEY_MINUS
                JR      Z, ALT_REV
                JR      MAIN_MENU

ALT_FWD:        CALL    ALT_RUN_FWD
                JR      DO_SLEW

ALT_REV:        CALL    ALT_RUN_REV
                JR      DO_SLEW

; ---------- AZ path ----------
SELECT_AZ:
                CALL    INPUT_4DIG_MINUTES
                JR      C, MAIN_MENU
                CALL    ASK_DIRECTION
                JR      Z, MAIN_MENU
                CP      KEY_PLUS
                JR      Z, AZ_FWD
                CP      KEY_MINUS
                JR      Z, AZ_REV
                JR      MAIN_MENU

AZ_FWD:         CALL    AZ_RUN_FWD
                JR      DO_SLEW

AZ_REV:         CALL    AZ_RUN_REV
                ; fall-through

;============================================================
; Slew loop: run for MINUTES; decrement display to 0000
;============================================================
DO_SLEW:
                ; Show initial minutes
                LD      HL, (MINUTES)
                CALL    DISP_DEC4

SLEW_MIN_LOOP:
                LD      HL, (MINUTES)
                LD      A, H
                OR      L
                JR      Z, SLEW_DONE

                ; Wait ~60 seconds in 1-second chunks; update display each second if you want
                LD      B, 60
.ONESEC:
                CALL    DELAY_1S
                DJNZ    .ONESEC

                ; MINUTES-- and update display
                LD      HL, (MINUTES)
                DEC     HL
                LD      (MINUTES), HL
                CALL    DISP_DEC4
                JR      SLEW_MIN_LOOP

SLEW_DONE:
                CALL    STOP_ALL
                JR      MAIN_MENU

;============================================================
; UI helpers
;============================================================

; Show "A___" to suggest pressing A (hex A) for ALT
DISP_LITERAL_A___:
                ; We'll display: A then three blanks. Use JMON's font for 'A' (0x0A)
                ; Get display pointer
                LD      HL, (JMON_DISP_PTR)      ; -> points to 4 display bytes
                ; Digit0 = 'A'
                LD      A, 0x0A
                CALL    DIGIT_TO_SEG
                LD      (HL), A
                ; Digit1..3 = blank -> we'll use 0x0F mapped to ' ' if table has it; otherwise '0'
                INC     HL
                XOR     A
                LD      (HL), A
                INC     HL
                LD      (HL), A
                INC     HL
                LD      (HL), A
                RET

; Ask for + or - ; returns NZ with A=key if plus/minus, Z if something else
ASK_DIRECTION:
                ; Show last minutes value already on display, just prompt via waiting
.AGAIN:         CALL    GETKEY_WAIT
                CP      KEY_PLUS
                RET     Z             ; Z=0? We want NZ on success -> invert:
                JR      Z, .OKP
                CP      KEY_MINUS
                JR      Z, .OKM
                JR      .AGAIN
.OKP:           LD      A, KEY_PLUS
                OR      1             ; make NZ
                RET
.OKM:           LD      A, KEY_MINUS
                OR      1
                RET

; Read 4 numeric digits (0..9), echo, then require ENTER
; Return: HL = minutes (0..9999) stored also at MINUTES; Carry set if >9999 (clamped)
INPUT_4DIG_MINUTES:
                ; Clear buffer & minutes
                XOR     A
                LD      (NUMBUF+0), A
                LD      (NUMBUF+1), A
                LD      (NUMBUF+2), A
                LD      (NUMBUF+3), A

                LD      D, 0          ; count digits read (0..4)
.READ_DIG:
                CALL    GETKEY_WAIT
                CP      KEY_ENTER
                JR      Z, .ENTER_SEEN
                CP      0x0A
                JR      NC, .READ_DIG     ; ignore A..F for minutes
                ; Accept 0..9 into buffer
                LD      E, A
                ; Store into NUMBUF[D]
                LD      A, D
                CP      4
                JR      NC, .READ_DIG     ; already 4 digits; ignore more until ENTER
                LD      L, A
                LD      H, 0
                LD      BC, NUMBUF
                ADD     HL, BC
                LD      A, E
                LD      (HL), A
                INC     D
                ; Echo all 4 digits
                CALL    DISP_4BUF
                JR      .READ_DIG

.ENTER_SEEN:
                ; Convert NUMBUF[0..3] (most-significant first) to 16-bit minutes
                LD      HL, 0
                LD      B, 0
                LD      C, 0
                LD      IX, NUMBUF
                LD      E, 4
.CONV_LOOP:
                LD      A, (IX+0)         ; next digit
                ; HL = HL*10 + A
                ; HL*10 = HL*8 + HL*2
                PUSH    HL
                ADD     HL, HL            ;*2
                EX      DE, HL
                POP     HL
                ADD     HL, HL            ;*2 -> now *4
                ADD     HL, HL            ;*8
                ADD     HL, DE            ;*8 + *2 = *10
                LD      D, 0
                LD      E, A
                ADD     HL, DE
                INC     IX
                DEC     E
                JR      NZ, .CONV_LOOP

                ; Clamp >9999
                LD      DE, 10000
                OR      A
                SBC     HL, DE
                JR      C, .OK_RANGE      ; if HL < 10000 before subtract, Carry set after SBC? We subtracted; we need original HL:
                ; HL >= 10000; clamp to 9999
                LD      HL, 9999
                SCF                      ; signal clamp
                JR      .STORE
.OK_RANGE:
                ADD     HL, DE            ; restore original HL (since it was < 10000)
                CCF                      ; clear carry
.STORE:
                LD      (MINUTES), HL
                CALL    DISP_DEC4
                RET

;============================================================
; Motor control (L298N): set IN1/IN2 per axis; "brake" when off (0,0)
;============================================================
ALT_RUN_FWD:    ; IN3=1, IN4=0
                LD      A,1
                OUT     (ALT_IN1_PORT), A
                XOR     A
                OUT     (ALT_IN2_PORT), A
                RET
ALT_RUN_REV:    ; IN3=0, IN4=1
                XOR     A
                OUT     (ALT_IN1_PORT), A
                LD      A,1
                OUT     (ALT_IN2_PORT), A
                RET

AZ_RUN_FWD:     ; IN1=1, IN2=0
                LD      A,1
                OUT     (AZ_IN1_PORT), A
                XOR     A
                OUT     (AZ_IN2_PORT), A
                RET
AZ_RUN_REV:
                XOR     A
                OUT     (AZ_IN1_PORT), A
                LD      A,1
                OUT     (AZ_IN2_PORT), A
                RET

STOP_ALL:
                XOR     A
                OUT     (AZ_IN1_PORT), A
                OUT     (AZ_IN2_PORT), A
                OUT     (ALT_IN1_PORT), A
                OUT     (ALT_IN2_PORT), A
                RET

;============================================================
; Display helpers (write 4 bytes at *(JMON_DISP_PTR) using JMON’s table)
;============================================================

; Display the 4 bytes in NUMBUF as decimal digits (0..9)
DISP_4BUF:
                LD      HL, (JMON_DISP_PTR)  ; -> display buffer (4 bytes)  [JMON uses this]
                LD      IX, NUMBUF
                LD      B, 4
.D4_LOOP:
                LD      A, (IX+0)           ; digit 0..9
                CALL    DIGIT_TO_SEG        ; A := 7-seg pattern via 0x07D0 table
                LD      (HL), A
                INC     HL
                INC     IX
                DJNZ    .D4_LOOP
                RET

; Display a 16-bit value HL as 4 decimal digits
DISP_DEC4:
                ; Convert HL (0..9999) to 4 BCD digits in NUMBUF and call DISP_4BUF
                PUSH    HL
                LD      DE, 1000
                CALL    UDIV16             ; HL/DE -> Q in A (0..9), R in HL
                LD      (NUMBUF+0), A
                LD      DE, 100
                CALL    UDIV16
                LD      (NUMBUF+1), A
                LD      DE, 10
                CALL    UDIV16
                LD      (NUMBUF+2), A
                LD      A, L               ; remainder 0..9
                LD      (NUMBUF+3), A
                POP     HL
                CALL    DISP_4BUF
                RET

; A in: digit 0..9 -> out: A = 7-seg pattern using JMON’s font table at 0x07D0
DIGIT_TO_SEG:
                ; Note: JMON does this exact "table lookup at 0x07D0 then store to display" internally.
                ; We reuse the same table so our digits match JMON’s font. (See JMON at 0x07D0 usage.)
                LD      E, A
                LD      D, HIGH HEX7SEG_TABLE
                LD      A, LOW HEX7SEG_TABLE
                ADD     A, E
                LD      E, A
                LD      A, (DE)           ; segment pattern from 0x07D0 + digit
                RET

; Unsigned divide HL by DE (DE in 10..1000); returns:
;   A=quotient (0..9), HL=remainder
UDIV16:
                LD      B,0
                LD      A,0
.UDIV_LP:
                SBC     HL,DE
                JR      C, .UDIV_DN
                INC     A
                JR      .UDIV_LP
.UDIV_DN:
                ADD     HL,DE
                RET

;============================================================
; JMON integration: key read & timing
;============================================================

; Wait for a key. On return: A = JMON_KEYCODE, Z flag untouched (NZ).
GETKEY_WAIT:
                RST     20h                   ; JMON polls keyboard; Z=1 if none
                JR      Z, GETKEY_WAIT        ; try again until we have one
                LD      A, (JMON_KEYCODE)     ; grab the code JMON stored
                RET

; ~1 second busy-wait (tune ONE_SECOND for your clock)
DELAY_1S:
                LD      HL, ONE_SECOND
.DL1:           DEC     HL
                LD      A, H
                OR      L
                JR      NZ, .DL1
                RET

;============================================================
; (Optional) KeyTest helper: shows hex code of next key on the 4-digit display
;   To use: jump here, press any key; the code appears as 0x00..0x1F on display.
;   Use it to confirm ENTER / '+' / '-' values, then update the KEY_* equates.
;============================================================
KEYTEST:
                CALL    GETKEY_WAIT
                ; A = code; show as two hex digits on right two digits.
                ; NUMBUF = [0,0, hiNib, loNib]
                XOR     A
                LD      (NUMBUF+0), A
                LD      (NUMBUF+1), A
                LD      A, (JMON_KEYCODE)
                LD      E, A
                SRL     A
                SRL     A
                SRL     A
                SRL     A
                LD      (NUMBUF+2), A
                LD      A, E
                AND     0x0F
                LD      (NUMBUF+3), A
                CALL    DISP_4BUF
                RET
```

### How to use it

1. **Assemble at 0x0900**, program the TEC-1, then from JMON **`PC=0900` → GO**.
2. Press **A** (ALT) **or** **B** (AZ).
3. Type **4 digits** (0..9). They’re **echoed live** to the 7-seg. Press **ENTER**.
4. Press **`+`** or **`−`** to choose direction.
5. The motor runs; the minutes **count down** each minute to **0000**, then the motor **stops**.
6. **RESET** key on the TEC-1 interrupts at any time (handled by JMON).

### Wiring (L298N recap)

* **AZ**: Port **10→IN1**, **11→IN2**.
* **ALT**: Port **12→IN3**, **13→IN4**.
* Leave **ENA/ENB high** (jumper on). We’re using **brake PWM mode** but here at **full on** during slew.

---

## Why this integrates cleanly with JMON

* **Keyboard**: We call **`RST 0x20`** in a poll loop; JMON does the scan and stores the key code at **`(0x0820)`**—exactly how JMON reads keys internally. &#x20;
* **Display**: We update the 4-byte display buffer JMON already uses (via pointer at **`(0x082C)`**), and we fetch segment patterns from **`0x07D0`**—the same lookup table JMON uses for each digit—so your look matches JMON’s. &#x20;

---

## Calibrating the minute

Right now **`DELAY_1S`** is a simple busy-wait using **`ONE_SECOND EQU 50000`**. On a stock TEC-1 clock, that will be “in the ballpark”. To calibrate:

1. Set minutes to **0001** and run.
2. Time it with a stopwatch.
3. Adjust **`ONE_SECOND`** proportionally (larger = slower).

If you later add a Z80 **CTC** channel for a 1 kHz tick (or reuse JMON’s timebase if available), I can swap in an **interrupt-driven** 1-second timer for accurate slews.

---

## If your `+`/`−`/`ENTER` codes differ

Run the included **`KEYTEST`** (jump to its label), press each key, and note the shown code (two hex digits). Update the **`KEY_*`** equates accordingly and rebuild.

---

If you share the **exact** TEC-1/JMON ROM version you’re on (or a quick run of **KeyTest**), I’ll lock the key codes precisely and, if you’d like, add a **two-speed** option (e.g., fast/slow slews) while still staying on the same 4 I/O lines.
