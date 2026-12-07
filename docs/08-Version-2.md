---
title: Version 2.0
---

# Version 2.0

The final prototype shows that the three boards work together: the force board counts repetitions and ends a set, the motor board drives to a setpoint and releases on command, and the UI board starts sets and gives audible feedback. It is still a set of bare boards, so most of the product requirements that involve the hand, the mechanism and the clinic are not yet met (see Section 4.7, Final Prototype Status, on the [Product Requirements](04-Product-Requirements.md#47-final-prototype-status) page). A Version 2.0 would make six changes, listed in the order we would do them.

## 1. Build the resistance mechanism and the enclosure

The prototype's motor turns freely, so the "resistance level" is only a motor position. Version 2.0 would add the mechanism from the selected concept: a lead screw that sets the preload of a return spring on the handle, a manual quick-release lever, and a hand-sized enclosure with the load cell in the force path between the handle and the frame. This is what turns the electronics into a grip trainer, and it is required by the hardware and safety requirements HW-01 to HW-05 and SF-02 to SF-03 that the prototype could not address. The limit switches would then be real microswitches pressed by the mechanism at each end of travel, instead of the toggle switches we used in the demonstration, which stayed in the "pressed" position and stopped the motor from reaching its setpoint.

## 2. Measure the motor position instead of timing it

The motor board estimates position from drive time (300 ms per kilogram of setpoint). This drifts with motor load and supply voltage, and it cannot tell whether the mechanism actually moved. Version 2.0 would use a gear motor with a quadrature encoder read on interrupt pins, and close the loop on the measured grip force as SW-01 originally asked: drive toward the setpoint, then trim the position until the force at the end of each squeeze matches the prescribed level.

## 3. Bring back a display and the prescription settings

Removing the 16 × 2 LCD kept the UI board within the scope of the course, but the user can only follow a set by sound, and the live force and repetition count are visible only on a laptop terminal. Version 2.0 would add a small display (an I2C OLED needs only two pins) to show the level, the repetition count and the live force (UX-02, UX-03). With a display, the UI could also offer the therapist settings from the original concept: target repetitions, a maximum authorized level and a progression step (CU-01, CU-02, CU-05), sent to the force board in additional text messages that follow the structure on the [Block Diagram page](06-team-block-diagram.md#9-message-structure-design-decisions).

## 4. Simplify and protect the power supply

Each board has its own barrel jack, regulator and wall adapter, so the system needs three adapters, and the motor board has no fuse. During testing, the motor board reset whenever the motor started on a current-limited supply, and one UI board lost its power LED and fuse to a short. Version 2.0 would power the system from one adapter on the motor board, add a resettable fuse and reverse-polarity protection there, add bulk capacitance near the motor driver, and pass a regulated supply to the other boards over the ribbon cable with enough ground wires to carry it.

## 5. Store sessions and adapt the training

The prototype forgets everything at power-off. Version 2.0 would save each completed set (date, level, repetitions and peak force) to the PIC18F57Q43's non-volatile memory and let the force board raise or lower the next session's level from the measured performance, which are the requirements SW-03, SW-05 and CU-03 that the prototype did not implement.

## Summary

| Change | Requirements it addresses | Board(s) |
|---|---|---|
| Resistance mechanism, enclosure, real limit switches | HW-01 to HW-05, SF-02, SF-03 | Motor, mechanical |
| Encoder and force-based position control | SW-01 | Motor, force |
| Display and therapist settings | UX-02, UX-03, CU-01, CU-02, CU-05 | UI, force |
| Single protected power input | MF-04, safety of the electronics | All |
| Session storage and progression | SW-03, SW-05, CU-03 | Force |

## AI Use Disclosure

Generative AI (Claude) was used by Zice Sun to generate ideas for possible improvement on the project.

Full query text:

1. What are some potential improvements we can make in a future version 2?