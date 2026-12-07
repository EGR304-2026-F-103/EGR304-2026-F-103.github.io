---
title: Block Diagram, Process Diagram, and Message Structure
---

# Block Diagram, Process Diagram, and Message Structure

<!-- ============================================================
     HOW TO WORK ON THIS PAGE
     (HTML comments do not appear on the published page or in the PDF.
     No need to delete them when you are done.)

     DUE: Team: Block Diagram — Canvas, Fri 10/2 (confirm the time on
     Canvas). Submit BOTH: (1) the working URL of this page and (2) a PDF
     exported from the LIVE page.
     Points: 50 initial (completeness) + 150 External Design Review
     (quality, 10/26–10/30) + 50 final report = 250.

     WHAT THE ASSIGNMENT GRADES (Design Checklist on the course site)
       - Page is easy to find (linked from the landing page)      -> index.md
       - Each teammate's role is clear, sensors/actuators marked  -> §2, §4
       - Each subsystem: sufficient complexity, unique, has at
         least one sensor OR actuator                             -> §2, §6.2
       - Each microcontroller well-marked; every IC has
         Manufacturer + Part # (unknown = yellow highlight)       -> §4 figure
       - Wires use directional arrows + labels; lines tidy        -> §4 figure
       - >= 1 ribbon connector per teammate; class standard used
         (pins 1–5 digital, 6–7 analog, 8 GND)                    -> §5
       - Every used ribbon pin is mapped to a SPECIFIC MCU pin,
         never straight to a sensor/actuator                      -> §5
       - Individual block diagrams (due 10/5) match this one       -> §7
       - Spelling correct; image legible on the website           -> all

     OWNERSHIP
       Zice    — §1, §3, §5 Zice-side columns, §6, §7, AI disclosure;
                 master draw.io file (layout, connectors, cable arrows,
                 force board), PNG export, landing-page link, build,
                 PDF export, Canvas submission
       Gabriel — Motor board: his group in the draw.io file, his row in
                 Table 1, the Gabriel column of Table 3, spelling pass
                 on the finished diagram
       Duotao  — UI board: his group in the draw.io file, his row in
                 Table 1, the Duotao column of Table 2, Design Checklist
                 review of the live page before PDF export
       Everyone — the Step 1 meeting (topology + pin map decisions);
                 review §6 answers before export

     HARD RULES
       1. Ribbon pins connect to the teammate's MICROCONTROLLER pins only.
          A sensor or actuator never sits directly on a ribbon pin.
       2. Pin 8 = GND on every connector. Do NOT pass +5 V or 9 V through
          the ribbon — every board has its own barrel jack + 5 V regulator.
       3. Do not use RF0/RF1 (USB CDC serial = UART1, keep for debugging),
          RF3 (on-board LED0) or RB4 (on-board SW0) for team signals.
       4. UART TX/RX pins are chosen with PPS. Pick them in MCC Pin Grid
          View (it only offers legal pins) and copy the result here.
       5. The diagram is embedded as a PNG in this repo, and the .drawio
          source is committed next to it. Never link to a live Google
          Drive / draw.io file as the content of this page.
       6. Keep tables narrow (<= 6 short columns) for the PDF export.
     ============================================================ -->

## 1. Overview

<!-- OWNER: Zice. 3–5 sentences. What this page is, what the three
     boards are, and how to read the rest of the page. Report tone. -->

This page defines how the three subsystem boards of Team 103's prescription-based grip trainer connect and communicate. Each team member designs one board around a Microchip PIC18F57Q43 Curiosity Nano, and the boards are joined by 8-wire ribbon cables that follow the class connector standard. The force board sits in the middle of a daisy chain: it measures the grip force, runs the training session, and exchanges messages with the UI board on connector J1 and with the motor board on connector J2. Figure 1 shows the complete system, and Tables 2 and 3 map every ribbon-cable pin to a specific microcontroller pin on both ends of each link.

## 2. Subsystem Roles

<!-- OWNER: each person fills their own row; Zice checks consistency.
     Every IC needs Manufacturer + Part #. If a part is not chosen yet,
     write "TBD" here AND leave it highlighted yellow in the diagram.
     Sensor/actuator column must name the item that satisfies the course
     requirement (Course Sequence Requirements page):
       Zice    — load cell + amplifier + active filter = acceptable
                 analog sensor ("Load-cells & wheatstone bridges").
       Gabriel — DC gear motor on an H-bridge driver IC = acceptable
                 actuator (bidirectional, driver IC).
       Duotao  — speaker driven by DAC/PWM through a filter + amplifier
                 stage = acceptable actuator. Display and buttons are
                 extra user interface, they do NOT count on their own. -->

**Table 1. Subsystem boards and their owners.**

| Board | Owner | Main function | Sensor / actuator | Key ICs (Manufacturer, Part #) |
|---|---|---|---|---|
| Force board (center) | Zice Sun | Measures grip force, runs the session logic, relays messages between the other two boards | Sensor: Phidgets 3135_0 (CZL635-50) 50 kg load cell; bridge output amplified by an instrumentation amplifier and an RC low-pass filter | Microchip PIC18F57Q43; Texas Instruments INA125P; STMicroelectronics L7805ABV-DG |
| Motor board | Gabriel Toneser Facchin | Receives resistance setpoints. Drives the DC gear motor (lead-screw spring preload) through an H-bridge driver, with home and end limit switches for position feedback (simulated with toggle switches in the final prototype). Reports its state. | Actuator: DFRobot FIT0492-A DC gear motor driven bidirectionally through an H-bridge driver IC; Omron D2F-01L limit switches | Microchip PIC18F57Q43; Texas Instruments DRV8871DDAR; STMicroelectronics L7805ABV-DG |
| UI board | Duotao Gao | Reads the Start/Stop, Up and Down buttons, generates sound feedback (repetition tick, completion tune, alarm), and communicates with the force sensing board | Actuator: Same Sky CMS-3652-28L200 speaker, driven by the DAC1 output through a single op-amp inverting amplifier | Microchip PIC18F57Q43; Microchip MCP6004-I/P (amplifier); STMicroelectronics L7805ABV-DG |

## 3. Connection Arrangement

<!-- OWNER: Zice. Explain the topology chosen at the Step 1 meeting and
     WHY. Points worth making (pick, do not list them all):
       - Daisy chain UI board <-> Force board <-> Motor board.
       - Force is the one quantity both other boards need, so the board
         that measures it sits in the middle; the two end boards never
         need to talk directly.
       - Every board-to-board link carries the same pattern of signals
         (UART on 1–2, a dedicated safety line on 3), so the center
         board's firmware for the two links is nearly identical.
       - Each link uses only 3–4 of the 7 signal pins, leaving spares
         for changes before the External Design Review. -->

The boards are connected in a daisy chain, with the force board in the middle: the UI board connects to connector J1 of the force board, and the motor board connects to connector J2. Grip force is the one quantity that both other boards need: the UI board reports repetitions and the end of a set from it, and the motor board limits resistance with it. Placing the board that measures force in the middle therefore lets each end board talk only to its neighbour, and the UI and motor boards never need a direct connection. Both links also use the same pattern of signals (UART on pins 1–2 and a dedicated safety line on pin 3), so the force board's firmware for J1 and J2 is nearly identical, and each link leaves several pins spare for changes before the External Design Review.

## 4. Team Block Diagram

<!-- OWNER: Zice merges; each member draws the inside of their own board.
     FILES (exact names, no spaces):
       docs/image/team-block-diagram.png     <- PNG export, transparent
       docs/image/team-block-diagram.drawio  <- draw.io source
     The PNG currently in the repo is a PLACEHOLDER. Overwrite it with
     your export using the same file name and this section updates
     itself. The .drawio link below shows a build warning until that
     file is committed — that is expected.
     draw.io export: File > Export as > PNG..., tick "Transparent
     Background", Zoom 200%, Border Width 10. Check the image is still
     readable on the live page AND in the exported PDF. -->

![Team 103 block diagram: the UI board, force board and motor board, each built around a PIC18F57Q43 Curiosity Nano, linked in a daisy chain by two 8-pin ribbon cables with every ribbon pin mapped to a microcontroller pin](image/team-block-diagram.png)
**Figure 1. Team 103 block diagram of the final system.** Arrows show signal direction and plain lines are ground. Every IC shows its manufacturer and part number. The LCD was removed from the UI board in November, and the RB3 output labeled PWM drives the H-bridge as a simple on/off direction input in the final firmware.

The editable source of Figure 1 is available as a [draw.io file](image/team-block-diagram.drawio), and the source and image files together as a [zip archive](image/team-block-diagram-source.zip).

## 5. Ribbon Cable Pin Assignments

<!-- OWNER: Zice fills the Signal / Direction / Zice-pin columns;
     Duotao fills his pin column in Table 2, Gabriel in Table 3.
     The Type column is the class standard — do not change it.
     Direction is written as source -> destination.
     MCU pin = the exact Curiosity Nano pin (e.g. "RA2 (DAC1)"), as set
     in MCC. Unused pins: Signal "Not connected", Direction "—", pin "—".
     The pin plan agreed at the Step 1 meeting goes here; the proposed
     plan is in the task guide PDF (section 3). -->

**Table 2. Connector J1: force board (Zice) to UI board (Duotao).**

| Pin | Type | Signal | Direction | Zice MCU pin | Duotao MCU pin |
|---|---|---|---|---|---|
| 1 | Digital | UART F→U | Force → UI | RC2 (U1TX) | RC3 (U1RX) |
| 2 | Digital | UART U→F | UI → Force | RC3 (U1RX) | RC2 (U1TX) |
| 3 | Digital | UI_RUN | UI → Force | RD0 (input) | RD0 (output) |
| 4 | Digital | Spare (not connected) | — | — | — |
| 5 | Digital | Spare (not connected) | — | — | — |
| 6 | Analog | Spare (not connected) | — | — | — |
| 7 | Analog | Spare (not connected) | — | — | — |
| 8 | Ground | Common ground | — | GND | GND |

**Table 3. Connector J2: force board (Zice) to motor board (Gabriel).**

| Pin | Type | Signal | Direction | Zice MCU pin | Gabriel MCU pin |
|---|---|---|---|---|---|
| 1 | Digital | UART F→M | Force → Motor | RA3 (U3TX) | RC3 (U1RX) |
| 2 | Digital | UART M→F | Motor → Force | RA4 (U3RX) | RC2 (U1TX) |
| 3 | Digital | FORCE_OK | Force → Motor | RA6 (output) | RB5 (input) |
| 4 | Digital | Spare (not connected) | — | — | — |
| 5 | Digital | Spare (not connected) | — | — | — |
| 6 | Analog | FORCE_ANA | Force → Motor | RA2 (DAC1) | RA0 (ADC, ANA0) |
| 7 | Analog | Spare (not connected) | — | — | — |
| 8 | Ground | Common ground | — | GND | GND |

The UART pins follow the Peripheral Pin Select (PPS) rules of the 48-pin PIC18F57Q43: only UART1 can use port C for both TX and RX, so both end boards use UART1 on RC2/RC3, and the force board uses UART1 for J1 and UART3 on RA3/RA4 for J2. This keeps the debugger pins RB6/RB7 free and leaves RF0/RF1 for the USB serial terminal on every board (UART3 on the end boards, UART5 on the force board). Both safety lines, UI_RUN and FORCE_OK, are active-high with a 10 kΩ pull-down at the receiving board, so an unplugged or broken cable reads as "stop" or "release resistance". No power is passed between boards; pin 8 only shares ground.

## 6. Design Decisions

<!-- OWNER: Zice writes from the Step 1 meeting notes; Gabriel and
     Duotao review. One short paragraph per question. These are the three
     questions the assignment tells the team to answer before drawing.
     Write what the TEAM decided and why, not a generic answer. -->

### 6.1 Minimizing interconnections

<!-- Question: "You only have 8-pin connectors. How do you divide
     functionality across the team in a way that minimizes
     interconnections between teammates?" -->

Each board owns a complete function — sensing, user interface or actuation — so only results cross the ribbon cables, never raw sensor or actuator signals. All data on a link travels over a single UART pair, so adding a new message later changes firmware rather than wiring. The only extra wire on each link is a dedicated safety line (UI_RUN or FORCE_OK) that stops the session or releases resistance without waiting for a UART message, plus one optional analog copy of the force signal for the motor board. As a result each link uses three or four of its seven signal pins, and the two end boards are never wired to each other.

### 6.2 Meeting the minimum requirements

<!-- Question: "Does your system layout ensure each teammate meets
     minimum project requirements?" Name each person's qualifying
     sensor/actuator and why it qualifies; say the three are different
     chips, functions and design processes, and that the team as a
     whole mixes sensing and actuation. -->

Every board has its own 5 V regulator, PIC18F57Q43 Curiosity Nano and at least one qualifying sensor or actuator. The force board's load cell produces a millivolt-level bridge signal that needs an INA125P instrumentation amplifier and a low-pass filter before the ADC, which matches the course's list of acceptable analog sensors. The motor board drives a DC gear motor in both directions through a DRV8871 H-bridge driver IC, an acceptable actuator. The UI board drives a speaker from its DAC through an op-amp amplifier stage; on the instructor's advice this is a single MCP6004 stage, with no separate buffer, low-pass filter or power amplifier. The three subsystems use different chips and design processes and do different jobs, and together the team combines sensing with two forms of actuation.

### 6.3 Risk if a teammate is lost

<!-- Question: "What are the risks to your system if you lose a
     teammate? How can you de-risk your system design by grouping and/or
     distributing similar functions between teammates?"
     Cover all three cases, including the honest one: the center board
     is the single point of failure. Say what the team does about it. -->

If the motor board were lost, the system could still measure force, count repetitions and display progress, and the UI board's speaker would keep actuation in the team. If the UI board were lost, the force board could send its data to a computer over the Curiosity Nano's USB serial port, and therapist settings could be entered from the computer. The force board is the single point of failure, because it holds both the sensor and the session logic. To reduce that risk, every link is fully specified on this page, so any Curiosity Nano wired to the same pins can stand in as the center board during testing. Each end board can also be tested on its own with a UART loopback jumper between pins 1 and 2, or with a computer serial terminal.

### 6.4 How the block diagram meets the product requirements

<!-- NEW for the EDR. -->

We structured the diagram around one rule: each board owns one complete function, and only results travel between boards. That rule decided the layout. The force board is in the center because grip force is the input to most of our "Must" requirements: it enforces the force limit (SF-01, SW-02), counts repetitions (SW-04) and tells the UI board when each repetition and each set is complete (UX-05). The motor board turns the prescribed level into spring preload (SW-01) and has its own limit switches, so the mechanism can never be driven past either end. The UI board holds everything the user touches and hears (UX-01, UX-04, UX-05). Two requirements shaped the wiring itself. SF-01 asks for release within 500 ms, so the release path is a dedicated hardware line (FORCE_OK, with UI_RUN feeding it) rather than a UART message that could be lost. MF-01 and MF-02 ask for independent testing and test access, so every board has its own power input and regulator, and every link is a plain UART that a computer terminal can stand in for.

## 7. Changes Since the External Design Review

- **UI board:** the 16 × 2 LCD was removed on the instructor's advice. Feedback now comes from the speaker, and each board prints its state on its USB terminal.
- **FORCE_OK** moved from RD1 to RA6 on the force board so that the table matches the final PCB.
- **UART assignment:** the force board's J2 link runs on UART3 (RA3/RA4) and its USB terminal on UART5, because of the PPS limits described in Section 5.
- **Limit switches:** without an enclosure or mechanism, the home and end switches were simulated with toggle switches during the demonstration.
- **FORCE_ANA:** the motor board's second over-force check is now filtered over about 50 ms, after integration showed that motor current shifted the ground between the boards (Section 10, change 5).

## 8. Final Software Design (UML)

Each board runs its own super-loop: a main loop that never ends and handles UART lines, inputs and timed messages, while interrupts collect UART bytes in the background. We kept the structure of the Software Proposal (one sequence diagram for the system and one activity diagram per board) so the two versions can be compared, and redrew every diagram from the final firmware.

![UML sequence diagram of one training set across the user, UI board, force board and motor board in the final firmware](image/software/sw-final-sequence.png){ width="760" }
**Figure 2. Final software sequence for one training set.** Numbers mark the order of events. The hardware lines UI_RUN and FORCE_OK start and stop the set; UART lines carry the level, setpoint, force, repetitions and motor state.

![UML activity diagram of the final force board main loop: tare, reading UART lines and force, the IDLE / RUNNING / DONE / FAULT session states, repetition counting and timed messages](image/software/sw-final-force.png){ width="620" }
**Figure 3. Final activity diagram: force board.** The loop runs every 20 ms (50 Hz). FORCE_OK is high only in the RUNNING state, so every other state releases the motor without a message.

![UML activity diagram of the final motor board main loop: homing, the filtered safety check, driving to the setpoint by drive time, the END limit, releasing to HOME and status messages](image/software/sw-final-motor.png){ width="620" }
**Figure 4. Final activity diagram: motor board.** Position is the motor's drive time, 300 ms per kilogram of setpoint. The safety check must fail for five loops in a row (about 50 ms) before the motor releases.

![UML activity diagram of the final UI board main loop: test-mode selection at reset, button handling, sending the level, and the response to each UART message](image/software/sw-final-ui.png){ width="620" }
**Figure 5. Final activity diagram: UI board.** Each received message has its own branch; R, D and X produce the repetition tick, the completion tune and the alarm.

The diagram sources (Mermaid text files) and images are available as a [zip archive](image/software/software-final-uml-source.zip).

## 9. Message Structure: Design Decisions

Both UART links run at 9600 baud, 8N1. Every message is one line of ASCII text: a letter for the type, a decimal number, and a newline. A receiver accepts a line only when it is the expected letter followed by digits, so a line damaged by a lost byte is dropped instead of acted on. Values that matter are sent again every second, so a dropped line is corrected within a second without acknowledgements or retries.

**Table 4. Final UART messages.**

| Message | From → to | When | Meaning |
|---|---|---|---|
| `T<kg>` | UI → force (J1) | on change and every 1 s | resistance level, 1–40 kg |
| `F<force×10>` | force → UI (J1) | every 200 ms | live force, e.g. `F123` = 12.3 kg |
| `R<reps>` | force → UI (J1) | each repetition and every 1 s | repetitions completed |
| `D<reps>` | force → UI (J1) | set complete | the UI plays the completion tune and stops the set |
| `X<code>` | force → UI (J1) | fault | 1 = over-force, 2 = motor fault |
| `S<kg>` | force → motor (J2) | on change and every 1 s | motor setpoint; `S0` = release |
| `M<state>` | motor → force (J2), forwarded to the UI (J1) | on change and every 0.5 s | 0 READY, 1 MOVING, 2 AT_SETPOINT, 3 AT_LIMIT, 4 FAULT, 5 RELEASING |

We chose this structure for three reasons. First, every message could be read and typed in a serial terminal, so each board could be tested alone with a computer standing in for its neighbour (MF-01), and during integration we could read the traffic directly on the USB terminals. Second, one letter per meaning kept each parser to a few lines, and the same line reader is used on all three boards. Third, safety never waits for a message: UI_RUN and FORCE_OK remain dedicated hardware lines with pull-downs, so the motor releases within one loop when the user stops, the force passes the limit, or a cable comes loose (SF-01). Because the force board is the center of the daisy chain, it forwards the motor state to the UI board, so the end boards never need a direct connection.

## 10. Top 5 Software Design Changes Since the Software Proposal

1. **Binary frames became ASCII text lines.** The proposal used binary frames with a 0x7E start byte, a type, a length, data and an XOR checksum. During bring-up we needed to see the traffic on a terminal, and binary frames could not be read or typed by hand. We replaced them with the one-letter text lines in Table 4, a digits-only check and a one-second resend, which gave the same protection against corrupted data with a simpler parser (Figure 2).

2. **The prescription message was split into small single-purpose messages.** The proposal sent a PRESCRIPTION frame (level, target repetitions and force limit) at Start and a combined LIVE frame back. After the LCD and the therapist menu were removed, the UI board only needs to send the level (`T`), and the force board sends force, repetitions and motor state as separate lines (`F`, `R`, `M`). Five repetitions per set and the 15 kg force limit are fixed in the force-board firmware, which shortened the UI board's loop to buttons, messages and tones (Figure 5).

3. **The motor moves by drive time and has two new states.** The proposal planned PWM speed control and left motor position as an open item. The final motor board drives the H-bridge with on/off direction signals and treats drive time as position (300 ms per kilogram), homes at power-up by reversing until the home switch or for 4 s, and releases by reversing for the time it drove plus one second. We added the AT_LIMIT and RELEASING states so the force and UI boards can see why the motor stopped (Figure 4).

4. **UART peripherals were reassigned to fit the PPS rules.** The proposal assumed any UART could use any pin. On the 48-pin PIC18F57Q43 only UART1 can use port C for both TX and RX, so the links moved to UART1 on the end boards, the force board's J2 link moved to UART3 on RA3/RA4, and the USB terminals moved to UART3 or UART5. All link UARTs became interrupt-driven with global interrupts enabled, after a printf with interrupts off hung the board and left the terminal blank.

5. **The analog force check became a filtered backup.** The proposal treated FORCE_ANA as an equal second over-force check on the motor board. During the team system test, motor current shifted the ground between the boards, and the motor board read 11–15 kg while the real force was close to zero, so the motor kept stopping before its setpoint. The motor board now releases only when FORCE_OK or FORCE_ANA stays bad for about 50 ms, and the force board's FORCE_OK line, which drops in the same 20 ms loop that detects over-force, remains the primary safety path (Figures 3 and 4).

---

## AI Use Disclosure

Generative AI (Claude) was used by Zice Sun to read and summarize the assignment requirements; propose the division of work, the daisy-chain arrangement and a draft connector pin plan for team discussion; write step-by-step draw.io guides for each member; checking the three members' draw.io files and correcting two wiring errors (a missing UI_RUN wire and a reversed UART M→F wire); suggest product names; and draft the skeleton file of this page. The board roles and connection arrangement were chosen by the team, all team members drew their own boards, Zice tidied the merged wiring by hand, and the team reviewed and edited the diagram, pin assignments and text before submission.

<!-- TODO before export: add Gabriel's and Duotao's AI use here (their full
     query text), or a sentence such as "Duotao Gao and Gabriel Toneser
     Facchin did not use generative AI for this assignment." -->

Full query text (Zice Sun, translated from Chinese):

1. I need to do the EGR 304 team assignment: assign tasks to the three team members, and produce the detailed steps and an overview as PDFs, in a Chinese and an English version. If needed, create a skeleton file like before. [team repository link; assignment link]

2. For the draw.io part, generate a detailed step-by-step PDF for each person, including which keys to press, how to place parts and a rough explanation of the principles.

3. What are the individual images for?

4. I received my teammates' results. [Gabriel's and Duotao's .drawio files attached] Check if there are any issues.

5. Give me a few product names.

6. I tidied up the wiring a little; the changes are already in the merged file. Check if there are any issues.

7. Should I upload the transparent team-block-diagram.png?

8. Give me examples for filling out table 2.

9. Provide document for changes we made on software since proposal. At least give me 7 important changes.
