# Abstraction Example

This example shows how an interface defines the essential behavior of a motor, while each FB provides its own implementation.

### Key points
- `I_Motor` specifies the required operations (`mStart`, `mStop`, `mSetSpeed`).
- `FB_MotorA` to `FB_MotorE` implement the same interface with different internal logic.
- External code uses all motors in the same way, regardless of implementation differences.

### Files
- `I_Motor.xml` — Interface defining the required motor behavior.
- `FB_MotorA.xml` — Motor implementation.
- `FB_MotorB.xml` — Motor implementation.
- `FB_MotorC.xml` — Motor implementation.
- `FB_MotorD.xml` — Motor implementation.
- `FB_MotorE.xml` — Motor implementation.
- `MAIN_Abstraction.xml` — Program using different motors through the interface.

