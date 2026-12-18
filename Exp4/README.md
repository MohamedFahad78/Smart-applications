# Experiment 4: OpenPLC Ladder Logic for Basic Control

**Name:** Mohamed Fahad S  
**Register Number:** 212224080037

## Aim
To implement NO/NC contacts, AND/OR logic, latch control, and a simple motor permissive rung in OpenPLC Ladder Logic.

## Learning Objectives
- Create Boolean variables and location mappings.
- Build AND and OR logic.
- Use a Start/Stop latch.
- Understand normally-open (NO) and normally-closed (NC) contacts.

## Required Components & Software
- PC/laptop with OpenPLC Editor and Runtime
- Optional digital I/O trainer or simulator

## Connection / Tag Table

| Point | Connection / Tag | Purpose |
| :--- | :--- | :--- |
| START | Input `%IX0.0` | NO contact |
| STOP | Input `%IX0.1` | NC contact in logic |
| MOTOR | Output `%QX0.0` | Coil |
| PERMISSIVE | Input `%IX0.2` | Safety / interlock condition |

## Procedure
1. Create Boolean variables `START`, `STOP`, `PERMISSIVE`, `MOTOR_ENABLE`, and `MOTOR` in OpenPLC Editor.
2. Map the inputs and outputs according to your selected target configuration.
3. Build the Start/Stop self-hold (latch) rung and the permissive interlock rung.
4. Compile/build the project and run it on the Runtime target.
5. Test `START`, `STOP`, and `PERMISSIVE` states and verify latching/unlatching behavior.
6. Verify that `MOTOR` cannot energize when `PERMISSIVE` is false.

## Program / Logic

```text
Rung 1 - Start/Stop Latch (Self-Hold)
       STOP         START         MOTOR
---[ / ]--+-----[   ]---------(   )---
          |
          +-----[ MOTOR ]---+

Rung 2 - Permissive Interlock
    PERMISSIVE    MOTOR_ENABLE
---[   ]---------------------(   )---
```

## Output

<img width="1920" height="1028" alt="e8a" src="https://github.com/user-attachments/assets/375923d9-249b-4d9d-8edd-6fba17982e1a" />

<img width="1920" height="1030" alt="e8b" src="https://github.com/user-attachments/assets/397f07d7-ae81-46c7-ae6a-63da20038fe5" />

<img width="1920" height="1028" alt="e8c" src="https://github.com/user-attachments/assets/0ef97f2d-f983-469d-a8e4-db49c4be8954" />




## Result
A basic OpenPLC ladder control with start/stop and permissive logic is implemented and tested.


