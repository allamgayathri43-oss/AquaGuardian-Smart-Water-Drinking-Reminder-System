# AquaGuardian-Smart-Water-Drinking-Reminder-System
An ARM7/LPC2148 embedded system for scheduled water-drinking reminders, daily intake tracking, configurable hydration targets, and real-time user feedback. 

## Table of Contents

- [1. Project Story](#1-project-story)
- [2. System Overview](#2-system-overview)
- [3. System Architecture](#3-system-architecture)
- [4. Hardware](#4-hardware)
- [5. Pin Mapping](#5-pin-mapping)
- [6. User Interface](#6-user-interface)
- [7. Firmware Behavior](#7-firmware-behavior)
- [8. Software Architecture](#8-software-architecture)
- [9. Repository Structure](#9-repository-structure)
- [10. Building with Keil µVision](#10-building-with-keil-µvision)
- [11. GCC / GNU Arm Toolchain](#11-gcc--gnu-arm-toolchain)
- [12. Programming the LPC2148](#12-programming-the-lpc2148)
- [13. Proteus Simulation](#13-proteus-simulation)
- [14. Testing and Validation](#14-testing-and-validation)
- [15. Results and Current Status](#15-results-and-current-status)
- [16. Engineering Notes and Known Gaps](#16-engineering-notes-and-known-gaps)
- [17. Conventional Commits](#17-conventional-commits)
- [18. GitHub Development Workflow](#18-github-development-workflow)
- [19. Future Enhancements](#19-future-enhancements)
- [20. Viva / One-Minute Explanation](#20-viva--one-minute-explanation)
- [21. Conclusion](#21-conclusion)

# 1. Project Story

## 1.1 The Problem

During work, study, travel, or long periods of concentration, people can forget to drink water at regular intervals.

A simple alarm can provide a reminder, but an embedded hydration system can go further by allowing the user to:

- Record water intake.
- Maintain a daily hydration target.
- Display the remaining glasses.
- Count missed reminders.
- Provide configurable operation.

The engineering problem is therefore:

```text
How can a small embedded controller provide
reliable time-based hydration reminders while
also tracking user input and daily progress?
```

## 1.2 The AquaGuardian Solution

AquaGuardian addresses the problem with a compact LPC2148-based embedded system.

The system combines:

- An **LPC2148 ARM7 microcontroller**.
- The LPC2148 **on-chip RTC** for timekeeping.
- A **16×2 LCD** for status and user messages.
- A **4×4 matrix keypad** for configuration.
- A **manual water switch** for recording intake.
- An **external interrupt switch** for entering configuration mode.
- **Yellow, green and red LEDs** for status indication.
- A **buzzer** for audible reminders.

The resulting story is:

```text
                    THE PROBLEM
                        │
                        ▼
              User forgets to drink
                        │
                        ▼
                 AQUAGUARDIAN
                        │
          ┌─────────────┼─────────────┐
          ▼             ▼             ▼
       KEEP TIME     TRACK INTAKE   REMIND USER
          │             │             │
         RTC        Water counter   LCD + LED
          │                        + Buzzer
          └─────────────┼─────────────┘
                        ▼
                  DAILY STATUS
                        │
             ┌──────────┼──────────┐
             ▼          ▼          ▼
          Monitor    Configure    Respond
             │          │          │
             └──────────┼──────────┘
                        ▼
                    TEST + VERIFY
```

## 1.3 Repository Story

The repository is intentionally organized so that a reviewer can follow the engineering process from the problem to the result:

```text
Problem
   ↓
AquaGuardian solution
   ↓
Hardware
   ↓
Software architecture
   ↓
Source code
   ↓
Logical flow
   ↓
Testing
   ↓
Results
```

That sequence is the main design principle of this README.

# 2. System Overview

## 2.1 What the System Does

The current firmware provides the following core behavior:

1. Initializes the LPC2148 GPIO, LCD, keypad, RTC and external interrupt.
2. Maintains time using the LPC2148 RTC.
3. Displays the current time and hydration status on the LCD.
4. Maintains a configurable daily glass target.
5. Allows the user to record a glass using the manual water switch.
6. Decrements the remaining glass count after a valid water event.
7. Restarts the reminder countdown after water is recorded.
8. Generates a drinking reminder when the configured interval expires.
9. Uses the yellow LED and buzzer during the reminder alert.
10. Accepts water intake during the reminder window.
11. Records a missed reminder when the reminder window expires without intake.
12. Uses the red LED/buzzer for the missed-reminder indication.
13. Uses the green LED for successful water logging and goal completion.
14. Provides keypad-based configuration for time, reminder interval and target.
15. Detects a new RTC day and resets daily runtime counters automatically.

## 2.2 Default Operating Values

| Parameter | Current Value |
|---|---|
| Microcontroller | LPC2148 ARM7 |
| Default daily target | 8 glasses |
| Valid target range | 1–20 glasses |
| Normal reminder interval | 3600 s / 1 hour |
| Demo reminder interval | 15 s |
| Reminder alert window | 5 s |
| RTC peripheral clock assumption | 15 MHz |
| RTC starting time in source | 17:24:00 |
| RTC starting date in source | 31/07/2026 |
| `DEMO_MODE` default | `0` |

> **Important:** These values describe the current source implementation, not a generic product specification.

# 3. System Architecture

## 3.1 High-Level Architecture

AquaGuardian is organized into three practical software layers.

```text
┌──────────────────────────────────────────────────────────────┐
│                    APPLICATION LAYER                          │
│                                                              │
│  Main loop • application coordination • UI • configuration   │
│  reminder policy • daily reset sequencing                    │
├──────────────────────────────────────────────────────────────┤
│                      DOMAIN LAYER                             │
│                                                              │
│  WaterTaken • TotalGlass • RemainingGlass • MissCount        │
│  goal_done • reminder countdown                              │
├──────────────────────────────────────────────────────────────┤
│                       DRIVER LAYER                            │
│                                                              │
│  LCD • Keypad • RTC • GPIO • EINT0 • Delay                   │
├──────────────────────────────────────────────────────────────┤
│                    LPC2148 / ARM7                             │
│                                                              │
│  GPIO • RTC • VIC/EINT • clock • memory                      │
└──────────────────────────────────────────────────────────────┘
```

### Separation of Concerns

- **Application Layer:** Decides the sequence of system operations.
- **Domain Logic:** Maintains hydration state and reminder-related data.
- **Drivers:** Isolate low-level hardware access.
- **Interrupt Code:** Handles the external configuration event and returns control to the main application.

This separation makes the codebase easier to understand and reduces the amount of hardware-specific code exposed to application logic.

## 3.2 Hardware Signal Flow

```text
                    ┌──────────────────┐
                    │     LPC2148      │
                    │      ARM7        │
                    └────────┬─────────┘
                             │
       ┌─────────────────────┼─────────────────────┐
       │                     │                     │
       ▼                     ▼                     ▼
     INPUTS              TIME BASE              OUTPUTS
       │                     │                     │
 ┌─────┴──────┐             RTC            ┌──────┼─────────┐
 │            │              │              │      │         │
 ▼            ▼              ▼              ▼      ▼         ▼
Water       Config       Reminder        LCD     LEDs      Buzzer
Switch      EINT0        countdown
       │                     │
       └──────────┬──────────┘
                  ▼
          Hydration State
                  │
        ┌─────────┼─────────┐
        ▼         ▼         ▼
     Consumed  Remaining   Misses
```

# 4. Hardware

## 4.1 Hardware Specification

| Component | Specification | Purpose |
|---|---|---|
| MCU | **LPC2148 ARM7** | Main controller |
| Display | **16×2 character LCD** | Time, hydration status, prompts and alerts |
| Input | **4×4 matrix keypad** | Configuration and numeric entry |
| Water Input | Push-button / switch | Records water intake |
| Configuration Input | External interrupt switch | Requests configuration mode |
| Indicators | Yellow, green, red LEDs | Reminder, successful/goal, missed status |
| Audible Output | Buzzer | Reminder and alert feedback |
| Time Base | LPC2148 on-chip RTC | Real-time clock and daily reset detection |
| Programming Interface | USB-UART / DB-9-compatible arrangement | Firmware programming/debug workflow |
| Development | Keil µVision | Primary build environment |
| Simulation | Proteus | Hardware simulation |

## 4.2 Supplied Circuit Diagram

The circuit diagram illustrates the hardware connections between the LPC2148 microcontroller and the peripheral components used in the AquaGuardian system.

## Circuit Diagram

![AquaGuardian Circuit Diagram](https://github.com/jnaneswarakalyan/AquaGuardian/raw/main/Images/Circuit_diagram.jpg)



**Figure 1 — Supplied AquaGuardian Circuit / Proteus Reference Diagram.**

> **Engineering Note:** The supplied circuit image visibly labels the MCU as **LPC2138** and uses an earlier pin arrangement. The current working firmware is explicitly written for **LPC2148** and uses the pin map in Section 5. The image is therefore retained as the supplied schematic reference, while Section 5 is the firmware baseline. These must be reconciled before treating the schematic as a release-validated Proteus design.

## 4.3 Supplied Logical-Flow / Block-Flow Diagram

The project documentation also contains a complete logical-flow illustration of the AquaGuardian system.

### Logical Flow Diagram

![AquaGuardian Logical Flow Diagram](https://github.com/jnaneswarakalyan/AquaGuardian/raw/main/Images/Block_diagram.jpg)

**Figure: AquaGuardian Logical Flow Diagram**
**Figure 2 — Supplied AquaGuardian logical-flow diagram.**

> The supplied logical-flow graphic is useful as a system-design artifact. Some labels describe design intent that is broader than the current firmware implementation. For release documentation, the executable firmware remains the source of truth for actual behavior.

![AquaGuardian Logical Flow](https://github.com/jnaneswarakalyan/AquaGuardian/raw/main/Images/logical_flow.jpg)

## 4.4 Hardware Design Principles

For physical hardware:

- LEDs should use suitable current-limiting resistors.
- A buzzer requiring more current than an LPC2148 GPIO can safely provide should use an appropriate transistor/driver stage.
- Supply, ground, reset and oscillator connections must be verified for the actual LPC2148 board.
- Programming/ISP connections must not conflict with application GPIO assignments.
- The Proteus component, Keil target and physical MCU part number must represent the same final hardware revision.

---

# 5. Pin Mapping

## 5.1 Current Firmware Pin Map — Source of Truth

The working firmware defines the following logical assignments.

| **Function** | **LPC2148 Port** | **Bit** | **Direction** | **Active Behavior** |
|---|---|---:|---|---|
| Buzzer | P0.0 | 0 | Output | Alert output |
| Configuration switch / EINT0 | P0.1 | 1 | Input | Active-low external interrupt |
| LCD D0 | P0.8 | 8 | Output | LCD data |
| LCD D1 | P0.9 | 9 | Output | LCD data |
| LCD D2 | P0.10 | 10 | Output | LCD data |
| LCD D3 | P0.11 | 11 | Output | LCD data |
| LCD D4 | P0.12 | 12 | Output | LCD data |
| LCD D5 | P0.13 | 13 | Output | LCD data |
| LCD D6 | P0.14 | 14 | Output | LCD data |
| LCD D7 | P0.15 | 15 | Output | LCD data |
| LCD RS | P0.16 | 16 | Output | LCD control |
| LCD RW | P0.17 | 17 | Output | LCD control |
| LCD EN | P0.18 | 18 | Output | LCD control |
| Manual water switch | P0.20 | 20 | Input | Active-low |
| Yellow LED | P0.21 | 21 | Output | Reminder indication |
| Green LED | P0.22 | 22 | Output | Successful intake / goal |
| Red LED | P0.23 | 23 | Output | Missed-reminder indication |
| Keypad Row 0 | P1.16 | 16 | Matrix I/O | Row scan |
| Keypad Row 1 | P1.17 | 17 | Matrix I/O | Row scan |
| Keypad Row 2 | P1.18 | 18 | Matrix I/O | Row scan |
| Keypad Row 3 | P1.19 | 19 | Matrix I/O | Row scan |
| Keypad Column 0 | P1.20 | 20 | Matrix I/O | Column scan |
| Keypad Column 1 | P1.21 | 21 | Matrix I/O | Column scan |
| Keypad Column 2 | P1.22 | 22 | Matrix I/O | Column scan |
| Keypad Column 3 | P1.23 | 23 | Matrix I/O | Column scan |

### Firmware Wiring Summary

```text
LPC2148
│
├── P0.0   ─────────── Buzzer
├── P0.1   ─────────── Configuration switch / EINT0
│
├── P0.8   ─────────── LCD D0
├── P0.9   ─────────── LCD D1
├── P0.10  ─────────── LCD D2
├── P0.11  ─────────── LCD D3
├── P0.12  ─────────── LCD D4
├── P0.13  ─────────── LCD D5
├── P0.14  ─────────── LCD D6
├── P0.15  ─────────── LCD D7
├── P0.16  ─────────── LCD RS
├── P0.17  ─────────── LCD RW
├── P0.18  ─────────── LCD EN
│
├── P0.20  ─────────── Manual water switch
├── P0.21  ─────────── Yellow LED
├── P0.22  ─────────── Green LED
├── P0.23  ─────────── Red LED
│
├── P1.16  ─────────── Keypad Row 0
├── P1.17  ─────────── Keypad Row 1
├── P1.18  ─────────── Keypad Row 2
├── P1.19  ─────────── Keypad Row 3
├── P1.20  ─────────── Keypad Column 0
├── P1.21  ─────────── Keypad Column 1
├── P1.22  ─────────── Keypad Column 2
└── P1.23  ─────────── Keypad Column 3
```

## 5.2 Schematic Alignment Requirement

The supplied circuit diagram and current firmware do **not** represent the same pin assignment baseline.

For example, the supplied schematic shows the LCD control signals on an earlier P0.5/P0.6/P0.7 arrangement, whereas the current firmware uses:
For LCD control signals, the current firmware uses the following pin assignments:

```c
LCD RS = P0.16
LCD RW = P0.17
LCD EN = P0.18
```

Similarly, the current firmware uses:

```c
Configuration switch = P0.1 / EINT0
Water switch         = P0.20
```
```c
Configuration switch = P0.1 / EINT0
Water switch         = P0.20
```

Therefore, the following condition must be satisfied before a final hardware/simulation release is declared:

```text
FINAL HARDWARE
      =
PROTEUS SCHEMATIC
      =
KEIL TARGET
      =
STARTUP CONFIGURATION
      =
FIRMWARE PIN DEFINITIONS
```

Do not change the working firmware pin definitions simply to hide a schematic mismatch. Reconcile the engineering artifacts deliberately.

---

# 6. User Interface

## 6.1 4×4 Keypad Layout

The firmware uses the following logical keypad map:

```text
┌─────┬─────┬─────┬─────┐
│  1  │  2  │  3  │  a  │
├─────┼─────┼─────┼─────┤
│  4  │  5  │  6  │  b  │
├─────┼─────┼─────┼─────┤
│  7  │  8  │  9  │  c  │
├─────┼─────┼─────┼─────┤
│  C  │  0  │  e  │  d  │
└─────┴─────┴─────┴─────┘
```

| **Key** | **Meaning in Configuration** |
|---|---|
| `0–9` | Numeric entry |
| `C` | Backspace / delete |
| `e` | Enter / confirm |
| `d` | Skip / cancel |

The keys `a`, `b`, and `c` are part of the physical keypad map; their use depends on the corresponding configuration workflow in the current firmware.

## 6.2 Normal Dashboard

During normal operation, the LCD provides the current time and hydration status.

The runtime state includes:

```c
TotalGlass       = Daily target
WaterTaken       = Glasses consumed
RemainingGlass   = Target - consumed
MissCount        = Missed reminder count
goal_done        = Goal completion state
```

### Runtime Variable Description

| **Variable** | **Description** |
|---|---|
| `TotalGlass` | Total daily water intake target |
| `WaterTaken` | Number of glasses consumed |
| `RemainingGlass` | Number of glasses remaining to reach the target |
| `MissCount` | Number of missed reminders |
| `goal_done` | Indicates whether the daily hydration goal has been completed |

These variables are used by the application to maintain and display the user's daily hydration progress.

## 6.3 Configuration Entry

The dedicated configuration switch is connected to P0.1/EINT0.

The intended user sequence is:

```text
Normal Monitoring
       │
       ▼
Configuration Switch
       │
       ▼
CONFIG MODE
PRESS 'e' TO SET
       │
       ▼
1:TIME  2:INT
3:TARGET
       │
       ├──────────┬──────────┐
       ▼          ▼          ▼
      TIME     INTERVAL    TARGET
       │          │          │
       └──────────┴──────────┘
                  ▼
          Return to Monitoring
```

## 6.4 Time Configuration

The current firmware allows the user to enter:

```text
HH
MM
SS
```

### Time Validation

```text
Hour   : 0–23
Minute : 0–59
Second : 0–59
```

These values are validated before updating the RTC time.

## 6.5 Reminder-Interval Configuration

The reminder interval is entered in hours, minutes and seconds. It is then converted into a total number of seconds used by the countdown logic.

A zero interval is handled by the current implementation with its defined fallback behavior.

## 6.6 Daily Target Configuration

The daily water intake target is constrained to:

```text
1–20 glasses
```

Changing the target resets the relevant daily runtime counters according to the current firmware behavior.

# 7. Firmware Behavior

## 7.1 Initialization

At startup, the firmware performs the following high-level sequence:

```text
Start
  │
  ├── Initialize Keypad
  ├── Configure GPIO Directions
  ├── Configure EINT0
  ├── Configure VIC
  ├── Configure RTC
  ├── Initialize LCD
  ├── Load Custom LCD Character
  ├── Set Initial RTC Values
  ├── Initialize Hydration State
  └── Enter Main Loop
```

## 7.2 Main Loop

The main loop repeatedly performs application-level checks.

```text
┌──────────────────────────────┐
│           Main Loop          │
└──────────────┬───────────────┘
               ▼
        New RTC Day?
          │       │
         Yes      No
          │       │
          ▼       │
     Reset Daily  │
        State     │
          │       │
          └───┬───┘
              ▼
       Water Switch?
          │       │
         Yes      No
          │       │
          ▼       │
       Log Water  │
          │       │
          └───┬───┘
              ▼
     RTC Second Changed?
              │
              ▼
      Update Time/Display
              │
              ▼
      Update Countdown
              │
              ▼
        Reminder Due?
          │       │
          │       ▼
          │   Reminder()
          │       │
          └───────┤
                  ▼
       Goal Completed?
                  │
                  ▼
      Configuration Mode?
                  │
                  ▼
              Repeat
```

## 7.3 Water Logging

When the manual water switch is detected, the firmware follows this sequence:

```text
Check Switch
    ↓
Debounce
    ↓
Is Goal Already Complete?
    ↓
   No
    ↓
Increment WaterTaken
    ↓
Update RemainingGlass
    ↓
Restart Reminder Countdown
    ↓
Update LCD
```

The water count is not allowed to continue beyond the configured daily target.

## 7.4 Reminder Behavior

The current firmware reminder sequence is:

```text
Reminder Due
    ↓
Display "DRINK WATER NOW!"
    ↓
Display "PRESS SWITCH"
    ↓
Yellow LED + Buzzer
    ↓
5-Second Alert Window
    │
    ├── Water Switch Pressed
    │       ↓
    │   WaterTaken++
    │       ↓
    │   "GOOD JOB!"
    │       ↓
    │   "WATER LOGGED"
    │       ↓
    │   Green Indication
    │
    └── No Water Input
            ↓
        MissCount++
            ↓
        "REMINDER MISSED!"
            ↓
        "MISS COUNT: xx"
            ↓
        Red LED + Buzzer
```

### Important Implementation Detail

The current firmware uses a **5-second reminder alert window**. It does not keep a reminder active indefinitely until acknowledgement.

This distinction is documented deliberately so that the README does not overstate the current implementation.

## 7.5 Goal Completion

When the following condition is satisfied:

```c
WaterTaken >= TotalGlass
```

the application marks the daily hydration goal as complete.

The green LED is used for the goal-completed indication, and normal reminder processing is stopped for that day.

## 7.6 Daily Reset

The firmware compares the current RTC day against the previously observed day.

When the day changes, the following runtime variables are reset:

```c
WaterTaken     = 0;
RemainingGlass = TotalGlass;
MissCount      = 0;
goal_done      = 0;
```

The reminder countdown is restarted, and status outputs are cleared.

The configured target remains in the runtime configuration.

---

# 8. Software Architecture

## 8.1 Why Modularization Matters

The original application was developed as a single C source file. It was reorganized into functional modules so that:

- Low-level drivers are separated from application logic.
- Responsibilities are easier to identify.
- Source files are smaller and easier to review.
- Interfaces are defined through header files.
- Future changes have less impact on unrelated modules.
- The repository can be understood without reading one very large source file.
- Test cases can be mapped to functional areas.

## 8.2 Source Module Responsibilities

| **Module** | **Responsibility** |
|---|---|
| `main.c` | Firmware entry point and main application execution |
| `app.c` | Application-level coordination |
| `lcd.c` | LCD low-level interface |
| `keypad.c` | 4×4 matrix keypad scanning |
| `rtc.c` | RTC-related handling |
| `gpio.c` | GPIO setup and hardware control |
| `interrupt.c` | EINT0 configuration and ISR |
| `ui.c` | LCD dashboard and user-interface rendering |
| `hydration.c` | Hydration state and target handling |
| `reminder.c` | Reminder sequence and alert behavior |
| `config.c` | Configuration menu and input processing |
| `delay.c` | Delay routines |
| `aquaguardian.h` | Common project definitions and shared declarations |

## 8.3 Interface Principle

A module should expose only what other modules need.

For example:

```text id="d7j2q4"
             Application
                  │
       ┌──────────┼──────────┐
       ▼          ▼          ▼
 Hydration API  Reminder API  UI API
       │          │          │
       └──────────┼──────────┘
                  │
          Configuration API
                  │
                  ▼
           Hardware Drivers
                  │
             ┌────┼────┐
             ▼    ▼    ▼
            LCD Keypad RTC
```

The goal is to avoid scattering direct register manipulation throughout application code.

---

# 9. Repository Structure

```text id="k7v2m1"
AquaGuardian/
│
├── README.md
├── LICENSE
├── .gitignore
│
├── src/
│   ├── main.c
│   ├── app.c
│   ├── lcd.c
│   ├── keypad.c
│   ├── rtc.c
│   ├── gpio.c
│   ├── interrupt.c
│   ├── ui.c
│   ├── hydration.c
│   ├── reminder.c
│   ├── config.c
│   └── delay.c
│
├── inc/
│   ├── aquaguardian.h
│   ├── app.h
│   ├── lcd.h
│   ├── keypad.h
│   ├── rtc.h
│   ├── gpio.h
│   ├── interrupt.h
│   ├── ui.h
│   ├── hydration.h
│   ├── reminder.h
│   ├── config.h
│   └── delay.h
│
├── docs/
│   ├── AquaGuardian_Project_Report.pdf
│   ├── logical_flow.png
│   └── images/
│       ├── logical_flow.png
│       └── circuit_diagram.png
│
├── tests/
│   └── test_cases.md
│
└── legacy/
    └── AquaGuardian-1.c
```

## 9.1 Directory Ownership

### `src/`

Contains the production firmware implementation files.

### `inc/`

Contains public module interfaces, declarations and shared definitions.

### `docs/`

Contains the project report, supplied logical-flow documentation and hardware/schematic documentation.

### `tests/`

Contains functional test cases and validation records.

### `legacy/`

Contains the original monolithic `AquaGuardian-1.c` file, retained as a reference baseline.

---

# 10. Building with Keil µVision

Keil µVision is the primary build environment for the current LPC2148 firmware.

## 10.1 Project Setup

1. Create or open the Keil µVision project.
2. Select the **LPC2148** target used by the working firmware.
3. Add the source files from the following directory:

```text id="7k2f1a"
src/
```

Add the `.c` files to the appropriate source group in the Keil project.

The header files in the following directory:

```text id="5w8q2n"
inc/
```

do not need to be compiled as source files, but the directory must be visible to the compiler through the include path.

## 10.2 Configure the Include Path

Open the following menu in Keil µVision:

```text id="2y6n8p"
Project
    → Options for Target
        → C/C++
            → Include Paths
```

Add the appropriate relative include path.

**If the µVision project file is in the repository root:**

```text id="9j3m5k"
.\inc
```

**If the µVision project is inside a subdirectory such as `Keil/`:**

```text id="4p8v1s"
..\inc
```

This prevents header-file errors such as:

```text id="6c2x9r"
cannot open source input file "app.h"
```

## 10.3 Configure the Target

Verify the following settings in Keil µVision:

- MCU selection
- Target crystal configuration
- Compiler settings
- Startup code
- Linker/memory configuration
- Output directory
- HEX-file generation
- Debug configuration

The startup file and linker configuration must correspond to the actual LPC2148 target.

## 10.4 Build

Use the following menu option:

```text
Project → Build Target
```

Or press:

```text
F7
```

A release-oriented build should finish with:

```text
0 Error(s), 0 Warning(s)
```

Warnings should be investigated rather than ignored.

## 10.5 HEX Generation

Enable the following option:

```text
Options for Target
    → Output
        → Create HEX File
```

The resulting HEX file can then be used by the programming workflow or loaded into a compatible Proteus MCU model.

## 10.6 Known Successful Build Baseline

The current project has been reported to build successfully in Keil with:

```text
0 Error(s), 0 Warning(s)
```

The target executable and HEX output were also generated.

---

# 11. GCC / GNU Arm Toolchain

## 11.1 Current Status

The current firmware is **Keil-oriented and is not a drop-in GCC project**.

The source contains toolchain-specific elements and uses the vendor header:

```c
#include <LPC21xx.h>
```

The interrupt implementation also uses Keil-specific ARM interrupt syntax.

Therefore, GCC support should be treated as a **porting task**, not as an already-validated build path.

## 11.2 What a Production GCC Port Requires

A proper GCC port should provide the following structure:

```text
toolchain/
├── startup.s
├── linker.ld
└── compiler abstraction
```

The port must resolve the following requirements:

1. ARM7 reset/vector startup.
2. Linker memory regions.
3. IRQ/vector handling.
4. LPC2148 register definitions.
5. Compiler-specific interrupt attributes.
6. Runtime/library assumptions.
7. Final clock/startup configuration.

## 11.3 Typical GCC Structure

Once the port is complete, the build can follow an architecture such as:

**Compile and link:**

```bash
arm-none-eabi-gcc \
    -mcpu=arm7tdmi-s \
    -mthumb-interwork \
    -O2 \
    -Wall \
    -Wextra \
    -Iinc \
    -Ttoolchain/lpc2148.ld \
    startup.s \
    src/*.c \
    -o build/aquaguardian.elf
```

**Generate HEX file:**

```bash
arm-none-eabi-objcopy \
    -O ihex \
    build/aquaguardian.elf \
    build/aquaguardian.hex
```

> **Note:** These commands describe the intended GCC port structure. They are not a claim that the current repository is already GCC-build validated.

## 11.4 GCC Acceptance Criteria

A GCC port should not be considered complete until it passes the following validation sequence:

```text
Compile
   ↓
Link
   ↓
HEX Generation
   ↓
Flash / Program
   ↓
Hardware Smoke Test
   ↓
Functional Test Suite
```

The completed GCC port must maintain the same pin map and functional behavior as the validated Keil build.

# 12. Programming the LPC2148

After a successful build:

1. Verify that the correct LPC2148 target is selected.
2. Generate the HEX file.
3. Connect the programming interface used by the board.
4. Put the device into the required ISP/programming state.
5. Program the HEX image.
6. Reset the MCU.
7. Verify LCD initialization.
8. Verify the keypad and switches.
9. Verify LED and buzzer behavior.
10. Execute the functional test cases.

The programming method depends on the actual LPC2148 board and programmer/interface being used.

---

# 13. Proteus Simulation

## 13.1 Simulation Objective

Proteus should reproduce the same electrical interface used by the firmware.

The fundamental rule is:

```text
Proteus Wiring
      ↓
Must Match
      ↓
Firmware Pin Definitions
```

The schematic should be aligned with the firmware pin definitions, rather than changing working firmware definitions simply to match an older schematic.

## 13.2 Required Firmware Connections

```text
LPC2148
│
├── LCD
│   ├── D0–D7 → P0.8–P0.15
│   ├── RS    → P0.16
│   ├── RW    → P0.17
│   └── EN    → P0.18
│
├── Keypad
│   ├── Rows → P1.16–P1.19
│   └── Cols → P1.20–P1.23
│
├── Buzzer → P0.0
├── Config/EINT0 Switch → P0.1
├── Water Switch → P0.20
├── Yellow LED → P0.21
├── Green LED → P0.22
└── Red LED → P0.23
```

## 13.3 Proteus Setup Sequence

### Step 1 — Place Components

At minimum, place the following components:

- LPC2148 microcontroller
- 16×2 LCD
- 4×4 matrix keypad
- Water push-button/switch
- Configuration switch
- Yellow LED
- Green LED
- Red LED
- Buzzer
- Required oscillator, reset and power components

### Step 2 — Wire the MCU

Use the pin table in Section 5 as the firmware interface baseline.

Verify that the actual component pin numbers and package connections correspond to the selected LPC2148 device.

### Step 3 — Configure the LCD

Connect the LCD in 8-bit mode:

```text
D0 → P0.8
D1 → P0.9
D2 → P0.10
D3 → P0.11
D4 → P0.12
D5 → P0.13
D6 → P0.14
D7 → P0.15
RS → P0.16
RW → P0.17
EN → P0.18
```

### Step 4 — Configure the Keypad

```text
Rows    : P1.16–P1.19
Columns : P1.20–P1.23
```

Verify that the physical keypad orientation corresponds to the firmware lookup table.

### Step 5 — Configure Switches

```text
P0.20 → Water Input
P0.1  → Configuration/EINT0 Input
```

### Step 6 — Configure Indicators

```text
P0.21 → Yellow LED
P0.22 → Green LED
P0.23 → Red LED
P0.0  → Buzzer
```

### Step 7 — Load the HEX File

1. Open the LPC2148 component properties.
2. Locate the program file or HEX-file setting.
3. Select the HEX output generated by the current firmware build.
4. Verify the configured clock settings.
5. Apply the changes.

### Step 8 — Run a Smoke Test

Verify the following sequence:

```text
Power-Up
   ↓
LCD Initializes
   ↓
RTC Advances
   ↓
Water Switch Works
   ↓
Configuration Switch Works
   ↓
Keypad Responds
   ↓
LEDs Respond
   ↓
Buzzer Responds
   ↓
Reminder Appears in Demo Mode
```

## 13.4 Fast Reminder Testing

For demonstration, enable:

```c
#define DEMO_MODE 1
```

This uses a 15-second reminder interval.

For normal operation, disable demonstration mode:

```c
#define DEMO_MODE 0
```

This uses the 1-hour default interval.

> **Important:** Do not accidentally commit a demonstration build as the production configuration. Verify the selected mode before creating a release build.

## 13.5 Proteus Troubleshooting Checklist

If physical hardware works but Proteus does not, verify the following:

- [ ] Confirm the MCU model and part number.
- [ ] Confirm that the correct HEX file is loaded.
- [ ] Confirm main oscillator wiring.
- [ ] Confirm reset wiring.
- [ ] Confirm power and ground.
- [ ] Confirm LCD D0–D7 connections.
- [ ] Confirm LCD RS/RW/EN connections.
- [ ] Confirm all eight keypad lines.
- [ ] Confirm P0.20 water switch.
- [ ] Confirm P0.1/EINT0 configuration switch.
- [ ] Confirm all three LED pins.
- [ ] Confirm buzzer connection.
- [ ] Confirm switch polarity.
- [ ] Confirm keypad orientation.
- [ ] Confirm `DEMO_MODE` when testing reminders.
- [ ] Confirm that the schematic has been reconciled with the firmware pin map.

# 14. Testing and Validation

## 14.1 Test Philosophy

Testing should connect every requirement to observable evidence through the following process:

```text
Requirement
    ↓
Implementation
    ↓
Build
    ↓
Hardware / Proteus
    ↓
Test Case
    ↓
Expected Result
    ↓
Actual Result
    ↓
Pass / Fail
    ↓
Evidence
```

## 14.2 Functional Test Matrix

| **ID** | **Test** | **Procedure** | **Expected Result** |
|---|---|---|---|
| TC01 | Power-up | Reset/power the controller | LCD and application initialize |
| TC02 | RTC | Observe the displayed clock | Time advances correctly |
| TC03 | Water input | Press manual water switch | Intake count increments |
| TC04 | Remaining target | Record water | Remaining glasses decrease |
| TC05 | Button debounce | Rapidly toggle/press switch | One intended event is recorded |
| TC06 | Reminder | Enable `DEMO_MODE=1` and wait | Reminder message appears |
| TC07 | Reminder indication | Observe reminder | Yellow LED and buzzer activate |
| TC08 | Reminder acknowledgement | Press water switch during alert | Water is logged and success indication occurs |
| TC09 | Missed reminder | Do not press water switch during alert | Miss counter increments and missed indication occurs |
| TC10 | Goal completion | Reach configured target | Goal-complete indication occurs |
| TC11 | Keypad | Enter valid menu values | Values are accepted |
| TC12 | Invalid time | Enter invalid hour/minute/second | Input is rejected |
| TC13 | Target limits | Enter values outside 1–20 | Value is constrained/rejected according to implementation |
| TC14 | Interval | Configure a new interval | Countdown uses the configured interval |
| TC15 | EINT0 | Activate configuration switch | Configuration mode is entered |
| TC16 | Daily reset | Advance RTC across day boundary | Daily counters reset |
| TC17 | Post-goal behavior | Continue pressing water input after goal | Normal goal-complete behavior remains protected |
| TC18 | Display update | Change hydration state | LCD reflects current state |

## 14.3 Test Record Template

For every release candidate, record the following information:

```text
Test ID:
Firmware Revision:
Build Configuration:
Toolchain:
Date:
Hardware / Proteus:
Procedure:
Expected Result:
Actual Result:
Pass / Fail:
Evidence:
Notes:
```

## 14.4 Validation Levels

### Level 1 — Build Validation

```text
Compile
   ↓
Link
   ↓
HEX Generation
```

**Acceptance criteria:**

```text
0 Errors
0 Warnings
```

### Level 2 — Driver Validation

Test the following hardware drivers:

- LCD
- Keypad
- GPIO
- RTC
- Interrupt

### Level 3 — Application Validation

Test the following application functions:

- Water logging
- Reminder scheduling
- Missed reminders
- Target completion
- Configuration
- Daily reset

### Level 4 — System Validation

Run the complete user scenario:

```text
Power On
   ↓
Monitor
   ↓
Reminder
   ↓
Drink
   ↓
Track Progress
   ↓
Configure
   ↓
Continue Monitoring
   ↓
Reach Goal
   ↓
New Day Reset
```

---

# 15. Results and Current Status

## 15.1 Current Implementation Status

| **Area** | **Status** |
|---|---|
| Modular source organization | Implemented |
| LPC2148 firmware | Implemented |
| LCD driver | Implemented |
| Keypad scanning | Implemented |
| RTC handling | Implemented |
| Hydration tracking | Implemented |
| Reminder functionality | Implemented |
| Configuration workflow | Implemented |
| EINT0 configuration entry | Implemented |
| Daily reset logic | Implemented |
| Keil build | Successfully reported |
| Build result | 0 errors / 0 warnings |
| Physical hardware operation | Working as expected |
| GCC build | Requires toolchain port |
| Proteus schematic alignment | Requires reconciliation |
| Automated host-side unit tests | Future enhancement |

## 15.2 Engineering Result

The project demonstrates the integration of the following embedded-system components and concepts:

```text
ARM7 MCU
  +
GPIO
  +
LCD
  +
Matrix Keypad
  +
RTC
  +
External Interrupt
  +
Switch Debounce
  +
Countdown Scheduling
  +
Hydration State Management
  +
Visual Indication
  +
Audible Indication
  +
Configuration UI
```

The important result is not only that the firmware runs, but also that the repository now presents the system as a set of understandable engineering layers.

## 16. Engineering Notes and Known Gaps

A production-grade README should distinguish implemented behavior from project-document intent.

### 16.1 Reminder Persistence

The project report describes reminders continuing until acknowledgement.

The current firmware instead implements a **5-second alert window**:

```text
Reminder starts
      ↓
5-second alert window
      ↓
Acknowledged? 
   ↙       ↘
 Yes        No
  ↓         ↓
Log water   Count miss
```

Therefore, the README documents the actual 5-second implementation rather than the behavior described in the original project report.

### 16.2 Date Configuration

The current configuration menu allows the user to edit:

- Hours (HH)
- Minutes (MM)
- Seconds (SS)

It does not provide a complete user-facing date-editing menu.

The RTC date is still used for detecting a new day and resetting daily hydration counters.

### 16.3 Hydration Percentage

The current dashboard tracks:

- Consumed water
- Remaining water
- Missed reminders

It also uses a custom glass/progress character.

A dedicated numeric hydration-percentage field is not part of the current dashboard implementation.

### 16.4 Non-Volatile Target Storage

The current daily water target is maintained in runtime variables.

The current firmware does not implement explicit EEPROM or Flash persistence for the target across a power cycle.

### 16.5 Supplied Schematic Mismatch

The supplied circuit image identifies an **LPC2138** and an earlier pin assignment, while the working firmware identifies an **LPC2148** and uses the Section 5 pin mapping.

This is an engineering artifact mismatch that should be resolved before a final release.

The correct release process is:

```text
Choose final MCU
       ↓
Choose final pin map
       ↓
Update schematic
       ↓
Verify firmware
       ↓
Verify Keil target/startup
       ↓
Verify Proteus
       ↓
Run test suite
       ↓
Release
```

### 16.6 Why These Limitations Are Documented

These notes are not defects hidden from the reviewer. They provide engineering traceability.

A trustworthy embedded repository should clearly distinguish:

- **Implemented** – Functionality currently present in the firmware.
- **Designed** – Functionality described in the project design.
- **Tested** – Functionality verified through testing.
- **Planned** – Functionality intended for future development.

---

## 17. Conventional Commits

The team should use **Conventional Commits** so that Git history communicates the engineering intent of every change.

### 17.1 Commit Format

```text
<type>(<scope>): <description>
```

Example:

```text
feat(reminder): add configurable reminder interval
```

### 17.2 Recommended Commit Types

| Type | Meaning | Example |
|---|---|---|
| `feat` | New functionality | `feat(keypad): add target configuration` |
| `fix` | Bug fix | `fix(rtc): correct daily reset detection` |
| `refactor` | Code restructuring without intended behavior change | `refactor(lcd): isolate display driver` |
| `docs` | Documentation-only changes | `docs(readme): update hardware pin map` |
| `test` | Tests or validation changes | `test(reminder): add missed-alert case` |
| `build` | Build or toolchain changes | `build(keil): add inc include path` |
| `ci` | Continuous-integration changes | `ci: add firmware build workflow` |
| `perf` | Performance or resource improvement | `perf(keypad): reduce scan overhead` |
| `style` | Formatting or style-only changes | `style(src): normalize indentation` |
| `chore` | Maintenance that does not change application behavior | `chore: update gitignore` |
| `revert` | Revert a previous commit | `revert: revert reminder refactor` |

### 17.3 Scope Examples

Use scopes that describe the affected module:

- `lcd`
- `keypad`
- `rtc`
- `gpio`
- `interrupt`
- `ui`
- `hydration`
- `reminder`
- `config`
- `app`
- `build`
- `docs`
- `tests`
- `proteus`

### 17.4 Good Commit Examples

```text
feat(reminder): add 15 second demo interval

fix(keypad): guard row and column lookup bounds

refactor(hydration): move water state into dedicated module

docs(readme): document LPC2148 pin assignments

test(config): add invalid time input cases

build(keil): configure inc include path
```

### 17.5 Commit Message Rules

**Prefer:**

```text
feat(lcd): add dashboard status rendering
```

**Avoid:**

```text
update code
```

**Prefer:**

```text
fix(reminder): reset countdown after water logging
```

**Avoid:**

```text
fixed bug
```

Keep the commit subject:

- Imperative
- Concise
- Specific
- Free of unnecessary punctuation
- Focused on one logical change

### 17.6 Breaking Changes

For an incompatible interface change, add an exclamation mark after the scope:

```text
refactor(lcd)!: change LCD driver interface
```

Alternatively, include a footer:

```text
BREAKING CHANGE: LCD initialization now requires a configuration structure.
```

### 17.7 Recommended Team Workflow

```text
Create branch
      ↓
Make one logical change
      ↓
Build
      ↓
Run relevant tests
      ↓
Commit using Conventional Commits
      ↓
Review
      ↓
Merge
```

Example branch names:

```text
feature/keypad-config
fix/rtc-reset
refactor/hydration-module
docs/readme-update
test/reminder-cases
```
# 18. GitHub Development Workflow

## 18.1 Branch Strategy

A lightweight embedded-team workflow can use the following branch structure:

```text
main
 │
 ├── feature/*
 ├── fix/*
 ├── refactor/*
 ├── test/*
 └── docs/*
```

Keep the `main` branch buildable and stable.

Use separate branches for new features, bug fixes, refactoring, testing, and documentation updates.

## 18.2 Pull Request Checklist

Before merging a pull request, verify the following:

- [ ] Code compiles successfully.
- [ ] Build has zero errors.
- [ ] Compiler warnings have been reviewed.
- [ ] Relevant functional tests pass.
- [ ] Pin mapping is unchanged or properly documented.
- [ ] Documentation matches the actual firmware behavior.
- [ ] Proteus changes are tested when applicable.
- [ ] Commit messages follow Conventional Commits.
- [ ] No generated build artifacts are accidentally committed.
- [ ] No unrelated changes are included.

## 18.3 Release Checklist

Follow this sequence before creating a release:

```text
Source
  ↓
Build
  ↓
0 errors / 0 warnings
  ↓
HEX generated
  ↓
Hardware smoke test
  ↓
Functional test matrix
  ↓
Proteus verification
  ↓
Documentation review
  ↓
Git tag / release
```

A release should be created only after the required build, testing, and documentation checks are completed.

---

# 19. Future Enhancements

The following items are suitable for future engineering development:

1. EEPROM/Flash persistence for the daily water target.
2. Persistent hydration history.
3. Full RTC date and time configuration.
4. Numeric hydration-percentage display.
5. Timestamp logging for water intake events.
6. Reminder behavior that remains active until acknowledgement, if required by the final specification.
7. More non-blocking reminder handling.
8. Low-power sleep between events.
9. Daily and weekly hydration statistics.
10. Fully reconciled Proteus project matching the final LPC2148 firmware.
11. Automated unit tests for validation and calculation logic.
12. GCC/GNU Arm build support.
13. CI-based build and static-analysis checks.
14. Versioned hardware revisions and pin-map documents.

Future features should be introduced through the same engineering traceability chain:

```text
Requirement
    ↓
Design
    ↓
Implementation
    ↓
Test
    ↓
Evidence
    ↓
Documentation
```

Each enhancement should have a clearly defined requirement, implementation plan, validation method, and corresponding documentation update.

# 20. Viva / One-Minute Explanation

> **AquaGuardian is an LPC2148 ARM7-based smart water-drinking reminder system. The LPC2148 RTC provides the time reference for scheduling reminders and detecting a new day. A 16×2 LCD displays the current time and hydration status, while a 4×4 keypad allows the user to configure the reminder interval, clock time and daily water target. A manual water switch records each glass consumed. When the reminder interval expires, the system activates the yellow LED and buzzer and displays a drinking reminder. If water is recorded during the alert, the hydration counters are updated and a green indication is provided. If the alert expires without intake, the missed-reminder counter is incremented and the red indication is used. At a new RTC day, the daily runtime counters are reset while the configured target remains active. The firmware has been modularized into LCD, keypad, RTC, GPIO, interrupt, UI, hydration, reminder, configuration and application modules for maintainability and clear separation of responsibilities.**

## Key Viva Questions

### 1. Why LPC2148?

Because the project requires GPIO, RTC, interrupt capability and sufficient processing resources in a single ARM7 microcontroller platform.

### 2. Why use the RTC?

The RTC provides the time reference needed for displaying time, scheduling the reminder interval and detecting the beginning of a new day.

### 3. Why use a keypad?

The keypad provides a compact user interface for entering numeric configuration values.

### 4. Why use an external interrupt?

The configuration switch is connected to EINT0 so that the application can request configuration mode through an interrupt event.

### 5. What happens when water is recorded?

The firmware increments `WaterTaken`, updates `RemainingGlass`, updates the display and restarts the reminder countdown.

### 6. What happens when a reminder is missed?

`MissCount` is incremented and the missed-reminder indication is displayed using the red LED and buzzer.

### 7. What happens when the goal is reached?

`goal_done` is set and the green LED is used for the goal-completion indication. Normal reminder processing is stopped for the day.

### 8. How can the reminder be demonstrated quickly?

Set the following configuration:

```c
#define DEMO_MODE 1
```

The demonstration interval is 15 seconds instead of the normal 3600-second interval.

---

# 21. Conclusion

AquaGuardian demonstrates how several fundamental embedded-system concepts can be integrated into one application:

```text
LPC2148 ARM7
    +
RTC timekeeping
    +
GPIO
    +
LCD driver
    +
4×4 keypad
    +
External interrupt
    +
Debounced switch input
    +
Reminder scheduling
    +
Hydration state management
    +
LED / buzzer feedback
    +
Configuration interface
    +
Daily reset
```

The repository is intentionally structured to tell a complete engineering story:

```text
┌───────────────────────────────────────────────┐
│                    PROBLEM                    │
│        User forgets regular water intake      │
└────────────────────────┬──────────────────────┘
                         ▼
┌───────────────────────────────────────────────┐
│                AQUAGUARDIAN                   │
│     RTC + tracking + reminders + feedback     │
└────────────────────────┬──────────────────────┘
                         ▼
┌───────────────────────────────────────────────┐
│                   HARDWARE                    │
│       LPC2148 • LCD • Keypad • LEDs • Buzzer  │
└────────────────────────┬──────────────────────┘
                         ▼
┌───────────────────────────────────────────────┐
│             SOFTWARE ARCHITECTURE             │
│      Application • Domain • Drivers • IRQ     │
└────────────────────────┬──────────────────────┘
                         ▼
┌───────────────────────────────────────────────┐
│                  SOURCE CODE                  │
│                   src/ + inc/                 │
└────────────────────────┬──────────────────────┘
                         ▼
┌───────────────────────────────────────────────┐
│                 LOGICAL FLOW                  │
│        RTC → decision → reminder → input      │
└────────────────────────┬──────────────────────┘
                         ▼
┌───────────────────────────────────────────────┐
│                    TESTING                    │
│       Build + hardware + Proteus + cases      │
└────────────────────────┬──────────────────────┘
                         ▼
┌───────────────────────────────────────────────┐
│                    RESULTS                    │
│       Firmware implementation and testing     │
└───────────────────────────────────────────────┘
```

The central engineering principle is simple:

> **Document what the firmware actually implements, verify what the hardware actually executes, and keep the schematic, source code, build configuration, tests and documentation synchronized.**
