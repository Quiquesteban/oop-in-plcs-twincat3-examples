# Inheritance Example

This example shows how several FBs reuse shared logic by inheriting from a base function block.

### Key points
- `I_Motor` defines the common motor interface.
- `FB_MotorBase` contains all common logic and implements the interface.
- `FB_MotorA` to `FB_MotorE` extend the base FB and reuse its behavior.
- Each derived FB can override only the parts that change.
- The main program calls all FBs through the common behavior defined in the base class.

### Files
- `I_Motor.xml` — Interface defining the common motor behavior.
- `FB_MotorBase.xml` — Base FB with shared logic.
- `FB_MotorA.xml` — Derived motor FB.
- `FB_MotorB.xml` — Derived motor FB.
- `FB_MotorC.xml` — Derived motor FB.
- `FB_MotorD.xml` — Derived motor FB.
- `FB_MotorE.xml` — Derived motor FB.
- `MAIN_Inheritance.xml` — Program using all derived FBs.
