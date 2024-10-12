# What you need
1. Phoenix Tuner X
2. Driver Station and a controller
3. WPILib VS Code
4. A text editor (to write down values)
5. GDB (God Damn Beam. A large straightedge to square the wheels)

# Steps
1. First, set the robot on top of a cart so it can't move.
2. Align the modules on each side with **GDB**. The gears should be facing **RIGHT**.
3. For each **CANCoder**, follow these steps:
    1. In **Phoenix Tuner X**, go to `Config` > `Magnet Configs` and set the `Magnet Offset` to `0`.
    2. Flash the config.
    3. Plot the `AbsolutePosition` and write down that value.
    4. In `Constants.h` (namespace `DRIVE`), set the *last* value (`offset`) of the `ModuleConfig` corresponding to the wheel you're working on (`FR`, `FL`, `BR`, or `BL`) to the **inverse** (*-1) of the value from **Step iii**. Make sure it's in **turns** (`_tr`).
    5. Deploy the code, enable the robot, and drive forward. If the wheel you're working on spins the opposite direction, add or subtract `0.5_tr` from the `offset` that you set in **Step iv**.
4. The swerve modules should be correctly zeroed. If not, try repeating the above procedure.