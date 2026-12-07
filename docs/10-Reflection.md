---
title: Reflection
---

# Reflection

## Lessons Learned

These are the ten most important things our team learned this semester, drawn from bringing up three boards, connecting them, and the feedback we received along the way.

1. **Check every new connection before power is applied.** On the UI board's first power-up, the two leads of the power-LED resistor were touching; the LED burned out and then the fuse opened. Our pre-power checklist did not include that resistor, so we learned to add every new connection to the checklist and to measure it before the board is powered.

2. **Power a new board from a current-limited bench supply first.** The same UI board went straight onto a 9 V, 3 A wall adapter, which let the short draw enough current to cause damage. A bench supply with a low current limit would have shown the fault as a voltage drop instead.

3. **Read the microcontroller datasheet before assigning pins.** Our plan put a UART on port C, but on the 48-pin PIC18F57Q43 only UART1 can use port C for both transmit and receive. We had to reassign the links and the USB terminals in software, and we learned that the Peripheral Pin Select table belongs in the schematic stage, not the coding stage.

4. **Give every board a way to test itself.** Each board ran its own test modes and printed its state to a USB terminal every half second. When the three boards were connected, these status lines told us which board had the fault within minutes, and they were the most useful debugging tool we had.

5. **Simple, readable messages are worth more than clever ones.** We replaced the binary frames from our software proposal with one-letter text lines, because we could read and type them in a terminal. That choice made it possible to test each link with a laptop standing in for the other board.

6. **Keep safety in hardware, not in messages.** The FORCE_OK and UI_RUN lines release the motor within one 20 ms loop and also when a cable is unplugged, without depending on a UART message arriving. This is the part of the system we trusted most during the demonstration.

7. **Connectors need a key and the ground needs more than one wire.** One ribbon header had no key, and a cable plugged in rotated stopped two boards from communicating. With only one ground wire between boards, motor current shifted the ground enough that the motor board read the analog force as 11–15 kg while the real force was close to zero.

8. **Integration finds problems that unit tests do not.** A variable named DONE collided with a register name in the compiler's header, and a unit mistake made the repetition threshold ten times too high, so no squeeze counted. Neither problem appeared until the full system ran, so integration needs to start early enough to fix what it finds.

9. **Understand any substitute part before it goes into the system.** We used toggle switches in place of the limit switches. Unlike momentary switches, they stay in the last position, so the HOME input read "pressed" and the motor never reached its setpoint until we set both switches to off.

10. **Agree on scope and order parts early.** The LCD was judged too complex in November, after design work had already gone into it, and the INA125P was back-ordered when the school placed its order. Confirming the scope with the instructor early and keeping an alternate for each key part would have saved weeks.

## Recommendations for Future Students

<!-- ============================================================
     OWNER: Gabriel  |  DUE: Mon 12/7, 12:00 noon  (about 15 minutes)
     Graded item: "Recommendations for Future Students", 50 pts.

     Assignment: a numbered list of the TOP FIVE things future students
     should learn or do to prepare for this class. Each item must be at
     least one complete sentence.

     HOW TO FILL IT: replace each "TODO" below with 1-2 sentences in your
     own words: what to learn or do, and why (what went wrong for us or
     what helped). Keep the bold topic or change it. Then delete this
     comment.
     ============================================================ -->

1. **Learn MPLAB X, MCC and printf debugging on the Curiosity Nano in the first weeks.** TODO

2. **Learn basic git, GitHub and Markdown early.** TODO

3. **Agree on connector pin 1, keyed headers and ground pins with your team before layout.** TODO

4. **Order your parts as soon as your design is approved.** TODO
