# Encapsulation Example

This example shows how an FB protects its internal data using a private variable and a controlled setter method.

### Key points
- `fInternalSpeed` is an internal variable (`VAR`) and cannot be modified from outside the FB.
- External code provides the desired value through the method input (`fSpeed` in `mSetSpeed`).
- The method validates the value (min/max rules) before assigning it to the internal variable.
- This ensures all writes go through the FB’s logic and no invalid values reach the internal state.

### Files
- `I_Motor.xml` — Interface defining the common motor behavior.
- `FB_MotorA.xml` — Encapsulated motor FB.
- `FB_MotorB.xml` — Encapsulated motor FB.
- `FB_MotorC.xml` — Encapsulated motor FB.
- `FB_MotorD.xml` — Encapsulated motor FB.
- `FB_MotorE.xml` — Encapsulated motor FB.
- `MAIN_Encapsulation.xml` — Example program using A and B.
