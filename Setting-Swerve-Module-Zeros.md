Whenever you add new modules or otherwise change the position of the CANcoder magnet, you need to reset the zeros of the modules.
---
# What you need
1. TunerX
2. Driver station and a controller 
3. WPIlib
4. Python (or another way of doing modulos)
5. GDB (God Damn Beam. A large straightedge to square the wheels) 

# Steps
(Note on notation: $$P$$ is the position as recorded in TunerX. % is used for modulo.
1. Set all angle offsets to zero in code and deploy
2. Square modules via GDB with all gears facing to the robot's right. Then plot the `Position` variable using TunerX and record for all CANcoders. Replace existing offsets with this.
3. Negate the values of the modules on the right side or the modules where $$|P|<0.5$$ (these were the same when creating the procedure. Your experience may vary)
4. Set values of modules of the left side or the modules where $$|P|>0.5$$ to |P% -0.5| (`P%-0.5` and discard sign in python)
5. Subtract 0.5 on modules spinning backwards