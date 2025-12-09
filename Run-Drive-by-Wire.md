# Drive by Wire

1. source ws and start drive by wire. This will launch the joystick and pacman nodes.

```
source install/setup.bash
ros2 launch basic_launch dbw_joystick.launch.py
```

2. Hold `START+BACK` button together to enable pacmod. (`BACK` disables pacmod so make sure to let go of it first). You will hear the steering motor engage and it will become stiff.

3. Check to make sure hand brake is disengaged/down. You will hear the motors start.
<p align="center">
  <img src="https://github.com/user-attachments/assets/6f0fb7ce-58b1-49a1-806e-77e57a1215ea" width="45%" />
</p>


4. Gently hold Brake `(LT)` + `A` to engage Forward/Drive. You will see this

<p align="center">
  <img src="https://github.com/user-attachments/assets/78a73150-54ba-4eb7-8a02-78f6208c066c" width="45%" />
</p>

5. Make sure nothing is in front of the vehicle. Gently hold `RT` to accelerate.

# Note
| Gear | Joystick Command |
|-------|-------------|
|`LT + A`| Forward |
|`LT + X`| Neutral |
|`LT + B`| Reverse |
|`LT + Y`| Park |

See [Joystick Docs](https://github.com/astuff/ssc_joystick/tree/f49f6b529cfe026fec058f9623b908089ba322fb?tab=readme-ov-file#ros-ssc-joystick-application) for more information.
