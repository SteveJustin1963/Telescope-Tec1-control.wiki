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


# menu driven from hex padGot it — we’ll treat the **4-digit number as minutes of angle (arcminutes)**, not time.

Because you’re running **open-loop DC motors with no encoders**, the only way to “count down arcminutes” is to **calibrate each axis’ angular rate** (arcmin/second) at your chosen drive (here: full ON through the L298N). The program below:

* Runs from **0x0900** under JMON (TEC-1).
* Menu: press **A** for **ALT**, **B** for **AZ** → enter **0000–9999 arcminutes** → press **+** or **–** for direction → it **runs the motor** and **decrements the displayed arcminutes** toward **0000** using your **per-axis calibrated arcmin/s**.
* You can **RESET** any time to abort (JMON reset).
* Uses JMON’s keypad & display hooks:

  * **Key scan** via `RST 0x20` (Z=1 means no key).&#x20;
  * Latest **key code** is stored at **`0x0820`**.&#x20;
  * The **4-digit display** is refreshed by JMON from a buffer pointed to **`(0x082C)`**; we just write those 4 bytes.&#x20;
  * The **7-segment font table** (0–F) is at **`0x07D0`**; we reuse it for digits.&#x20;
* **Key codes**: JMON treats **0x10, 0x11, 0x13** as special keys in multiple spots (commonly used for **‘+’**, **‘–’**, **ENTER**); the code includes a one-shot **KeyTest** to confirm on your ROM and lets you set the `KEY_*` equates. &#x20;

---

## Calibrate once (per axis), then it’s “enter arcminutes → run”

1. With your telescope mounted and balanced, command a **test run** for (say) **30 s** at **full ON** and measure the **degrees moved** on that axis.
2. Convert: **arcmin/sec = (degrees × 60) / seconds**.
3. Put that value (scaled as **Q8.8**, i.e., ×256) into the **`AZ_RATE_Q8_8`** / **`ALT_RATE_Q8_8`** constants below.

   * Example: 12.5 arcmin/s → `12.5 × 256 = 3200 ≈ 0x0C80`.

The program subtracts that **arcmin/sec** once per second (with 1/256-arcmin fractional resolution), updates the **remaining arcminutes** on the display, and stops at **0000**.

> ⚠️ **Open-loop caveat:** real angular rate drifts with load, voltage, temperature. For accurate slews you’ll eventually want encoders. Until then, keep to short slews and re-calibrate if you change anything mechanical/electrical.

---

## Z80 program @ **0x0900** (L298N on ports 10..13)

* **Ports:** `10,11` = **AZ IN1/IN2**, `12,13` = **ALT IN1/IN2** (ENA/ENB strapped **HIGH**).
* **Units:** Input is **arcminutes** (0000–9999).
* **Rate:** per-axis **arcmin/sec** in **Q8.8** (`*_RATE_Q8_8`).

```asm
;------------------------------------------------------------
; TEC-1 Slew-by-Arcminutes (ALT/AZ) for L298N on ports 10..13
; Runs from 0x0900 under JMON (RST 20h key scan, 0x0820 keycode,
; display buffer via (0x082C), 7-seg font at 0x07D0).
;------------------------------------------------------------

                ORG     0900h

; ---------- JMON hooks ----------
JMON_KEYCODE    EQU     0820h       ; last key code (JMON updates this)         ; see ROM
JMON_DISP_PTR   EQU     082Ch       ; pointer to 4-byte display buffer           ; see ROM
HEX7SEG_TABLE   EQU     07D0h       ; 16-entry font table for 0..F               ; see ROM

; ---------- Motor ports (decimal 10..13) ----------
AZ_IN1_PORT     EQU     0Ah
AZ_IN2_PORT     EQU     0Bh
ALT_IN1_PORT    EQU     0Ch
ALT_IN2_PORT    EQU     0Dh

; ---------- Key codes (confirm with KEYTEST if needed) ----------
KEY_A           EQU     0x0A
KEY_B           EQU     0x0B
KEY_ENTER       EQU     0x13         ; often ENTER on TEC-1 ROMs
KEY_PLUS        EQU     0x10         ; '+'
KEY_MINUS       EQU     0x11         ; '-'

; ---------- Calibration (arcmin/sec in Q8.8, i.e., ×256) ----------
; Measure once and update these constants:
AZ_RATE_Q8_8    EQU     0x0400       ; = 4.00 arcmin/s  → change to your measured value
ALT_RATE_Q8_8   EQU     0x0400       ; = 4.00 arcmin/s  → change to your measured value

; ---------- Timing ----------
ONE_SECOND      EQU     50000        ; busy-wait count for ~1s (calibrate on your TEC-1)

; ---------- RAM ----------
                ORG     8000h
ARCMIN_REQ      DEFW    0            ; requested arcminutes (0..9999)
REM_ARCMIN      DEFW    0            ; remaining arcminutes (integer part)
REM_FRAC        DEFB    0            ; remaining fractional (Q8.8 low byte)
RATE_Q8_8       DEFW    0            ; current axis rate (Q8.8)
NUMBUF          DEFS    4            ; 4 decimal digits (0..9) for display

;============================================================
; Entry
;============================================================
                ORG     0900h
START:
                DI
                CALL    STOP_ALL
                EI

MAIN_MENU:
                CALL    DISP_LITERAL_A___

WAIT_SEL:
                CALL    GETKEY_WAIT
                CP      KEY_A
                JR      Z, SELECT_ALT
                CP      KEY_B
                JR      Z, SELECT_AZ
                JR      WAIT_SEL

; ---------- ALT ----------
SELECT_ALT:
                LD      HL, ALT_RATE_Q8_8
                LD      (RATE_Q8_8), HL
                CALL    INPUT_4DIG_ARCMIN
                JR      C, MAIN_MENU          ; (clamp/abort)
                CALL    ASK_DIRECTION
                JR      Z, MAIN_MENU
                CP      KEY_PLUS
                JR      Z, ALT_FWD
                CP      KEY_MINUS
                JR      Z, ALT_REV
                JR      MAIN_MENU

ALT_FWD:        CALL    ALT_RUN_FWD
                JR      DO_SLEW

ALT_REV:        CALL    ALT_RUN_REV
                JR      DO_SLEW

; ---------- AZ ----------
SELECT_AZ:
                LD      HL, AZ_RATE_Q8_8
                LD      (RATE_Q8_8), HL
                CALL    INPUT_4DIG_ARCMIN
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
                ; fall through

;============================================================
; Slew loop (arcminutes): subtract RATE_Q8_8 once per second
;   - REM_ARCMIN: 16-bit integer arcminutes remaining
;   - REM_FRAC  : 8-bit fractional (Q8.8)
;   - RATE_Q8_8 : 16-bit (Hi=int arcmin/s, Lo=fraction)
;============================================================
DO_SLEW:
                ; Initialize remaining (REQ → REM, frac=0)
                LD      HL, (ARCMIN_REQ)
                LD      (REM_ARCMIN), HL
                XOR     A
                LD      (REM_FRAC), A

                ; Show initial
                CALL    DISP_DEC4_REM

SLEW_SEC_LOOP:
                ; Done?
                LD      HL, (REM_ARCMIN)
                LD      A, H
                OR      L
                JR      Z, SLEW_DONE

                ; Wait ~1 s
                CALL    DELAY_1S

                ; Subtract RATE_Q8_8 (with fractional borrow)
                ; frac := frac - rate_lo ; borrow -> carry
                LD      A, (REM_FRAC)
                LD      E, A
                LD      HL, (RATE_Q8_8)
                LD      A, L               ; rate_lo
                SUB     A                  ; OOPS guard (kept pattern)
                ; Correctly: A = E, then SUB L
                LD      A, E
                SUB     L
                LD      (REM_FRAC), A

                ; REM_ARCMIN := REM_ARCMIN - rate_hi - borrow
                LD      HL, (REM_ARCMIN)
                LD      A, H               ; preserve flags? not needed
                LD      A, (RATE_Q8_8+1)   ; rate_hi
                LD      E, A
                LD      D, 0
                SBC     HL, DE             ; includes borrow from frac SUB
                JR      NC, .store_ok
                ; underflow -> clamp to zero
                XOR     A
                LD      (REM_FRAC), A
                LD      HL, 0
.store_ok:
                LD      (REM_ARCMIN), HL

                ; Update display (REM_ARCMIN)
                CALL    DISP_DEC4_REM
                JR      SLEW_SEC_LOOP

SLEW_DONE:
                CALL    STOP_ALL
                JR      MAIN_MENU

;============================================================
; UI helpers
;============================================================

; "A___" prompt (A then three 0s for simplicity)
DISP_LITERAL_A___:
                LD      HL, (JMON_DISP_PTR)
                ; digit0 = 'A' (hex A)
                LD      A, 0x0A
                CALL    DIGIT_TO_SEG
                LD      (HL), A
                ; digits1..3 = 0
                INC     HL
                XOR     A
                CALL    DIGIT_TO_SEG
                LD      (HL), A
                INC     HL
                LD      (HL), A
                INC     HL
                LD      (HL), A
                RET

; Ask for + or -, return NZ with A=key on success; Z if bail
ASK_DIRECTION:
.AGAIN:         CALL    GETKEY_WAIT
                CP      KEY_PLUS
                JR      Z, .okp
                CP      KEY_MINUS
                JR      Z, .okm
                JR      .AGAIN
.okp:           LD      A, KEY_PLUS
                OR      1
                RET
.okm:           LD      A, KEY_MINUS
                OR      1
                RET

; Read 4 decimal digits (0..9) as ARCMIN_REQ; ENTER to accept
; Returns: C=1 if clamped/abort; else C=0 and (ARCMIN_REQ)=0..9999
INPUT_4DIG_ARCMIN:
                XOR     A
                LD      (NUMBUF+0), A
                LD      (NUMBUF+1), A
                LD      (NUMBUF+2), A
                LD      (NUMBUF+3), A
                LD      D, 0          ; count

.READ_DIG:
                CALL    GETKEY_WAIT
                CP      KEY_ENTER
                JR      Z, .CONVERT
                CP      0x0A
                JR      NC, .READ_DIG     ; ignore A..F
                ; accept digit
                LD      A, D
                CP      4
                JR      NC, .READ_DIG
                LD      L, A
                LD      H, 0
                LD      BC, NUMBUF
                ADD     HL, BC
                LD      A, (JMON_KEYCODE)
                LD      (HL), A
                INC     D
                CALL    DISP_4BUF
                JR      .READ_DIG

.CONVERT:
                ; HL = thousands
                LD      A, (NUMBUF+0)
                LD      H, 0
                LD      L, A
                LD      DE, 1000
                CALL    MUL8x16_ADD      ; HL = A*1000

                ; add hundreds
                LD      A, (NUMBUF+1)
                LD      DE, 100
                CALL    MUL8x16_ADD      ; HL += A*100

                ; add tens
                LD      A, (NUMBUF+2)
                LD      DE, 10
                CALL    MUL8x16_ADD      ; HL += A*10

                ; add ones
                LD      A, (NUMBUF+3)
                LD      E, A
                LD      D, 0
                ADD     HL, DE

                ; clamp 0..9999
                LD      DE, 10000
                OR      A
                SBC     HL, DE
                JR      C, .ok
                LD      HL, 9999
                SCF
                JR      .store
.ok:            ADD     HL, DE
                CCF
.store:
                LD      (ARCMIN_REQ), HL
                CALL    DISP_DEC4_REM
                RET

; Multiply: HL += A * DE  (DE is 16-bit, A is 0..9)
MUL8x16_ADD:
                PUSH    BC
                LD      B, A           ; count
                LD      A, 0
.mlp:           ADD     HL, DE
                DJNZ    .mlp
                POP     BC
                RET

;============================================================
; Motor control (L298N): full ON in selected dir; STOP_ALL=brake(0,0)
;============================================================
ALT_RUN_FWD:    LD      A,1
                OUT     (ALT_IN1_PORT), A
                XOR     A
                OUT     (ALT_IN2_PORT), A
                RET
ALT_RUN_REV:    XOR     A
                OUT     (ALT_IN1_PORT), A
                LD      A,1
                OUT     (ALT_IN2_PORT), A
                RET
AZ_RUN_FWD:     LD      A,1
                OUT     (AZ_IN1_PORT), A
                XOR     A
                OUT     (AZ_IN2_PORT), A
                RET
AZ_RUN_REV:     XOR     A
                OUT     (AZ_IN1_PORT), A
                LD      A,1
                OUT     (AZ_IN2_PORT), A
                RET

STOP_ALL:       XOR     A
                OUT     (AZ_IN1_PORT), A
                OUT     (AZ_IN2_PORT), A
                OUT     (ALT_IN1_PORT), A
                OUT     (ALT_IN2_PORT), A
                RET

;============================================================
; Display helpers (via JMON display buffer & font table)
;============================================================

; Show REM_ARCMIN on 4 digits
DISP_DEC4_REM:
                LD      HL, (REM_ARCMIN)
                CALL    DEC16_TO_4BUF
                CALL    DISP_4BUF
                RET

; Convert HL (0..9999) to 4 digits in NUMBUF
DEC16_TO_4BUF:
                PUSH    HL
                LD      DE, 1000
                CALL    UDIV16
                LD      (NUMBUF+0), A
                LD      DE, 100
                CALL    UDIV16
                LD      (NUMBUF+1), A
                LD      DE, 10
                CALL    UDIV16
                LD      (NUMBUF+2), A
                LD      A, L
                LD      (NUMBUF+3), A
                POP     HL
                RET

; Divide HL by DE (unsigned, DE in {1000,100,10}); A=quotient (0..9), HL=remainder
UDIV16:
                LD      A,0
.dv:            SBC     HL,DE
                JR      C, .dn
                INC     A
                JR      .dv
.dn:            ADD     HL,DE
                RET

; Write NUMBUF digits to display (using JMON table at 0x07D0)
DISP_4BUF:
                LD      HL, (JMON_DISP_PTR)
                LD      IX, NUMBUF
                LD      B, 4
.dlp:
                LD      A, (IX+0)
                CALL    DIGIT_TO_SEG
                LD      (HL), A
                INC     HL
                INC     IX
                DJNZ    .dlp
                RET

; Translate 0..9 via 0x07D0 into segment pattern (A := pattern)
DIGIT_TO_SEG:
                LD      E, A
                LD      D, HIGH HEX7SEG_TABLE
                LD      A, LOW HEX7SEG_TABLE
                ADD     A, E
                LD      E, A
                LD      A, (DE)
                RET

;============================================================
; JMON integration
;============================================================

; Wait for a key (RST 20h scan; Z=1 => no key)
GETKEY_WAIT:
                RST     20h
                JR      Z, GETKEY_WAIT
                LD      A, (JMON_KEYCODE)
                RET

; ~1 second busy-wait (tune ONE_SECOND)
DELAY_1S:
                LD      HL, ONE_SECOND
.dl:            DEC     HL
                LD      A, H
                OR      L
                JR      NZ, .dl
                RET

;============================================================
; Optional: KEYTEST — shows hex code of next key on right two digits
;============================================================
KEYTEST:
                CALL    GETKEY_WAIT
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

### How to use

1. Assemble/load at **0x0900**, then in JMON set **PC=0900** and **GO**.
2. Press **A** (ALT) **or** **B** (AZ).
3. Enter **arcminutes** (0000–9999) → **ENTER**.
4. Press **‘+’** (forward) or **‘–’** (reverse).
5. Display **counts down arcminutes** to **0000**; motor **stops**.
6. **RESET** on the TEC-1 aborts any time.

### Calibrating `*_RATE_Q8_8`

* Example: Alt axis moves **3.0°** in **30 s** at full ON → **180 arcmin / 30 s = 6.0 arcmin/s** → `6.0 × 256 = 1536 = 0x0600`. Set `ALT_RATE_Q8_8 EQU 0x0600`.
* Repeat for Az axis, set `AZ_RATE_Q8_8`.

---

If you want, I can add:

* a quick **two-speed** mode (fine/fast) on extra keys;
* a **trim** key to tweak the calibrated rate on the fly (stores a delta into `*_RATE_Q8_8`);
* a “**jog** N arcmin” mode for small nudges.

Just confirm your **‘+’ / ‘–’ / ENTER** codes with **KEYTEST** and I’ll hard-code them. (As noted above, JMON uses `RST 0x20` for key polling and stores the code at `0x0820`; the 4-digit display refreshes from the buffer pointed to `0x082C`; digits come from the font at `0x07D0`.)   &#x20;
