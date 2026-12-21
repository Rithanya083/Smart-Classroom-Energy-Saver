# Smart Classroom Energy Saver Using Arduino UNO

**FUSION 2026 · 24-Hours Hardware Hackathon**  
Theme 1 – Smart Campus and Buildings | Problem SC01: “Lights and fans run in empty classrooms”

A hardware prototype intended to reduce avoidable electricity consumption by controlling classroom lights and fans according to human-presence detection.

## Project details

| Field | Details |
|---|---|
| Institution | KPR Institute of Engineering and Technology (Autonomous) |
| Team | VICTORA |
| Controller | Arduino UNO |
| Current prototype scope | Single classroom; non-zone-wise control |
| Event dates | 04–05 December 2026 |

## Problem

Classroom lights and fans can remain switched on after occupants leave, resulting in unnecessary electricity use.

## Proposed solution and working

The Arduino UNO reads the human-presence sensing unit and controls connected demonstration loads through a relay module. When presence is detected, the controller can switch the configured loads on. When the room remains unoccupied for the configured delay, it switches them off. An LDR can be used to check ambient brightness before switching on lighting.

## Hardware listed in the project plan

- Arduino UNO
- HLK-LD2410B mmWave human-presence sensor
- Light Dependent Resistor (LDR)
- Relay module
- Demonstration LED light / DC load and DC fan
- Suitable power supply and wiring accessories

Confirm the final list, pin mapping, thresholds and wiring against the actual assembled prototype before treating them as final specifications.

## Repository folders

- `circuit-diagram/` – verified block and wiring diagrams
- `components/` – bill of materials and specifications
- `docs/` – report and event documents
- `images/` – genuine prototype photographs
- `source-code/` – final Arduino IDE sketch

## Team – VICTORA

- **Team Leader:** Rithanya M – AIML
- Santhosh S – AIML
- Kamal Anand R – ECE
- Rohith S R – CSE
- Deepshika M A – CSE

## Validation status

Add the final sketch, circuit diagram, prototype photos and test observations when available. No energy-saving percentage is claimed; actual savings should be established through measurement.

## Future scope

Energy monitoring, optional wireless monitoring, expansion to multiple classrooms and zone-wise control in a future version.

**Event:** FUSION 2026 – 24-Hours Hardware Hackathon, 04–05 December 2026, KPR Institute of Engineering and Technology (Autonomous).
