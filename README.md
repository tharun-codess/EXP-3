## EXPERIMENT NO. 3 – STAIRCASE WIRING

| **Name:** |Tharun R | **Reg. No.:** |26007373 |
|---|---|---|---|
| **Date:** |8/12/26 | **Batch / Section:** |19EE305-260DJ121 |

---

## AIM

To control the status of the given lamp by using two-way switches.

## APPARATUS REQUIRED

| S. No. | Name of the apparatus | Range / Type | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Incandescent lamp | 60 W | 1 No. |
| 2 | Lamp holder | Pendant type | 1 No. |
| 3 | SPDT switch | 230 V, 5 A | 2 Nos. |
| 4 | Wires | 1/18" | As required |
| 5 | PVC pipe | 1/4" | As required |
| 6 | Wooden board | — | 1 No. |
| 7 | Round block | — | 1 No. |
| 8 | Simulation software | Proteus Design Suite | 1 |

## THEORY

- A two-way switch is installed near the first step of the stairs. The other two-way switch is installed at the upper part where the stairs end.
- The light point is provided between the first and last stair at an adequate location and height. If the light is switched on by the lower switch, it can be switched off by the switch at the top, or vice versa.
- The circuit can also be used in places like a bedroom, where the person need not walk back to the place from where the light was switched on in order to switch it off.
- Two numbers of two-way switches are used for this purpose. The supply is given to the switch at the short-circuited (common) terminal.
- The connection to the light point is taken from the similar short-circuited (common) terminal of the second switch. The other two independent terminals of each switch are connected through cables.

## PROCEDURE

1. Place the accessories on the wiring board as per the circuit diagram.
2. Place the PVC pipe and insert two wires into the PVC pipe.
3. Take one wire; connect one end to the phase side and the other end to the middle (common) point of SPDT switch 1.
4. The upper point of SPDT switch 1 is connected to the lower point of SPDT switch 2.
5. The lower point of SPDT switch 1 is connected to the upper point of SPDT switch 2.
6. Another wire is taken through the PVC pipe, and the middle (common) point of SPDT switch 2 is connected to one end of the lamp holder.
7. The other end of the lamp holder is connected to the neutral line.
8. Screw the accessories on the board and switch on the supply.
9. Test the circuit for all possible combinations of switch positions.


## A. DIRECT CONNECTION

<img width="1152" height="1304" alt="image" src="https://github.com/user-attachments/assets/f0bedb04-9415-4adc-b365-6573aa05b19c" />


### Circuit diagram

*[ <img width="1920" height="968" alt="XNOR" src="https://github.com/user-attachments/assets/71fb74e0-b361-4647-b1bb-ac406f1faa44" />]*

**Figure 1:** Staircase wiring – direct connection

### Tabulation 1: Truth table – direct connection

*Enter the switch position as UP / DOWN (or 1 / 0) and the lamp status as ON / OFF for each combination.*

| S. No. | Switch S1 position | Switch S2 position | Lamp status (ON / OFF) |
|:---:|:---:|:---:|:---:|
| 1 | OFF | OFF | ON |
| 2 | OFF | ON | OFF |
| 3 | ON | OFF | OFF |
| 4 | ON | ON | ON |

## B. CROSS CONNECTION

<img width="1599" height="1308" alt="image" src="https://github.com/user-attachments/assets/423943f1-a21a-4ce7-bbaf-e29faa71276e" />


### Circuit diagram

*[<img width="1920" height="961" alt="XOR" src="https://github.com/user-attachments/assets/e2592ea8-d596-4851-a8fb-63b9b5b2f546" />
 ]*

**Figure 2:** Staircase wiring – cross connection

### Tabulation 2: Truth table – cross connection

*Enter the switch position as UP / DOWN (or 1 / 0) and the lamp status as ON / OFF for each combination.*

| S. No. | Switch S1 position | Switch S2 position | Lamp status (ON / OFF) |
|:---:|:---:|:---:|:---:|
| 1 |  OFF| OFF | OFF |
| 2 | OFF | ON | ON |
| 3 | OFF | OFF | ON |
| 4 | ON | ON | OFF |


## RESULT

Thus, the staircase wiring was connected and tested for both direct and cross connections, and the lamp was controlled from two different places using two-way switches.
