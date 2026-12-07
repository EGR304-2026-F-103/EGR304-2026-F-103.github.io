<div align="center" markdown>

# Home

## Team 103 Embedded Systems Design Project

**Team 103**  
Duotao Gao · Gabriel Toneser Facchin · Zice Sun  

**Updated:** December 7, 2026  
**Fall 2026**  
Arizona State University  
**EGR 304**  
Instructor: Zane Reynolds  

</div>

## Project Summary

**GripRx** is a hand rehabilitation prototype designed around the idea of letting patients follow therapist-prescribed grip exercises at home. The original concept called for a therapist to set the resistance and target repetition count, with a motor adjusting the preload on a return spring and an LCD guiding the patient through each set. In the final prototype, a load cell measures grip force, pushbuttons provide user input, a speaker gives audible feedback, and a USB serial terminal displays status information. The motor board demonstrates motor control with no mechanical load. The prototype has no adjustable-resistance mechanism or enclosure. The electronics are split across three boards, each built around a Microchip PIC18F57Q43 Curiosity Nano and linked in a daisy chain by 8-pin ribbon cables. The UI board (Duotao Gao) handles buttons and feedback, the force-sensing board (Zice Sun) reads the load cell, and the motor board (Gabriel Toneser Facchin) controls the DC gear motor.

![Final GripRx prototype with the UI, force-sensing, and motor boards connected by ribbon cables](image/griprx-final-system.jpg)


## Team Introduction

Team 103 is three engineering students in EGR 304 at ASU Polytechnic. Each of us designs one board of GripRx and documents it in an individual datasheet (linked in the table below), while this team report holds the work we did together. To follow the design from the beginning, read the pages in order: who we are and how we work, what users need, the requirements we derived from those needs, how we generated and chose a concept, how the three boards connect, and how the software runs across them.

## Report Pages

1. [Team Organization](02-Team-Organization.md): team charter and product mission
2. [User Needs and Benchmarking](03-User-Needs-and%20Benchmarking.md): stakeholders, user needs and competing products
3. [Product Requirements](04-Product-Requirements.md): requirements traced to the user needs
4. [Ideation and Concept Generation](05-design-ideation.md): about 100 features, three concepts and the final design
5. [Block Diagram, Process Diagram, and Message Structure](06-team-block-diagram.md): the three boards, every ribbon-cable pin, and the final software and messages
6. [Software Proposal](07-Software%20Proposal.md): the software plan as proposed before the build (the final software is on the block diagram page)
7. [Version 2.0](08-Version-2.md): what we would change in the next version of the system
8. [Resources](09-Resources.md): photos of the final system
9. [Reflection](10-Reflection.md): lessons learned and recommendations for future students

## Team Members Datasheet links

| **Team Member**       | **Ind Datasheet Links**   |
| --------------------- | ------------------------- |
| Duotao Gao            | [duotaoga.github](https://duotaogao.github.io/duotaogao_EGR304_Fall-26-.github.io/)|
| Gabriel Toneser Facchin | [GabrielFacchin22.github](https://gabrielfacchin22.github.io/EGR304-IndividualTemplate/) |
| Zice Sun              | [empcity21.github](https://empcity21.github.io/Empcity21_EGR304_F26_Datasheet.github.io/) |
