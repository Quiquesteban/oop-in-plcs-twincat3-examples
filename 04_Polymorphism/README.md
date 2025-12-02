# Polymorphism Example

This example shows how different FB implementations can be controlled through the same interface using a single generic loop.

### Key points
- All FBs implement the same interface (`I_Motor`).
- The MAIN program stores all instances as `I_Motor` in one array.
- The loop calls the same methods (`mStart`, `mSetSpeed`) on each element.
- Each FB executes its own implementation automatically.

### Files
- `I_Motor.xml` — Common motor interface.
- `FB_MotorBase.xml` — Base behavior inherited by all motors.
- `FB_MotorA.xml` — Motor variant.
- `FB_MotorB.xml` — Motor variant.
- `FB_MotorC.xml` — Motor variant.
- `FB_MotorD.xml` — Motor variant.
- `FB_MotorE.xml` — Motor variant.
- `MAIN_Polymorphism.xml` — Generic loop calling the same methods on all motors.
