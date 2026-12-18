# Experiment 9: OpenPLC Timers and Counters

**Name:** Mohamed Fahad S  
**Register Number:** 212224080037

## Aim
To use PLC timers and counters for delayed actuation and production counting.

## Learning Objectives
- Use a `TON` (on-delay) timer for delayed output.
- Use a `CTU` (up-counter) for counting events.
- Reset the counter and timer using control conditions.

## Required Components & Software
- PC/laptop with OpenPLC Editor and Runtime
- Push button / digital simulator inputs
- Optional lamps or simulator outputs

## Connection / Tag Table

| Point | Connection / Tag | Purpose |
| :--- | :--- | :--- |
| START | `%IX0.0` | Timer trigger |
| RESET | `%IX0.1` | Counter reset |
| SENSOR | `%IX0.2` | Count pulse |
| DELAYED_OUT | `%QX0.0` | Timer-controlled output |
| FULL | `%QX0.1` | Count-reached indication |

## Procedure
1. Create a `TON` timer `T1` with preset time `PT = T#5s`.
2. Use `T1.Q` to control the output lamp `DELAYED_OUT`.
3. Create a `CTU` counter `C1` with preset value `PV = 10`.
4. Pulse `SENSOR` ten times and observe `FULL` (`C1.Q`).
5. Use `RESET` to clear the counter back to zero.

## Program / Logic

IEC 61131-3 Structured Text example for the same concept:

```iecst
VAR
  START       : BOOL;
  RESET       : BOOL;
  SENSOR      : BOOL;
  DELAYED_OUT : BOOL;
  FULL        : BOOL;
  T1          : TON;
  C1          : CTU;
END_VAR

T1(IN := START, PT := T#5s);
DELAYED_OUT := T1.Q;

C1(CU := SENSOR, R := RESET, PV := 10);
FULL := C1.Q;
```

*(For Ladder Logic, place the `TON` and `CTU` function blocks on rungs and wire the same signals.)*

##Output

<img width="1917" height="1028" alt="e9a" src="https://github.com/user-attachments/assets/fbc41793-0b9e-4da3-8a46-243361391c8d" />

<img width="1917" height="1032" alt="e9b" src="https://github.com/user-attachments/assets/fbd9e087-0495-4671-931b-c27eedd054e2" />


<img width="1920" height="1031" alt="e9c" src="https://github.com/user-attachments/assets/595aab10-6872-4d4f-8e7b-c9c8703f43d5" />



## Result
Timer and counter functions are implemented and verified through simulated input events.
