## ROS2 Build Tips

Using symlink-install you can avoid rebuilding each time you make changes to a python file/ launch file. Always build with symlink-install
```
colcon build --symlink-install
```

To build specific packages only
```
colcon build --symlink-install --packages-select <pkg1> <pkg2>
```

To skip specific packages

```
colcon build --symlink-install --packages-skip <pkg1> </pkg1>
```

## PACMod-Joystick
1. If the joystick controller is not connected to the computer, it will show errors as below when you launch `dbw_joystick.launch.py`. Try reconnecting the joystick if you see this.
  

```
[ERROR] [1699317360.769809029] Couldn't open joystick /dev/input/js0. Will retry every second.
```

2. If one of the five emergency buttons is engaged, it will show errors as below when you launch `dbw_joystick.launch.py`

  ```
  [socket_can_sender_node_exe-2] [WARN] [1761598700.931881033] [pacmod.socket_can_sender]: Error sending CAN message: can0 - No buffer space available
  ```

3. To check if joystick node is running
  ```
  $ ros2 node list
  # you should see pacmod.socket_can_sender

  $ ros2 topic list 
  # you should see topics starting with /pacmod
  ```

4. The `can_start.sh` script will be run on boot automatically. If can bus is not working try to restart it. 
The can_start.bash will enable two CAN bus channels. The first channel is for PACMod, and the second channel is for the radar sensor.
The following are the implementations of two referenced bash scripts: 

can_start.sh
  ```bash
  #!/bin/bash
  sudo ip link set can0 up type can bitrate 500000
  ```
can_stop.sh
  ```bash
  #!/bin/bash
  sudo ip link set can0 down
  ```
5. If the car does not move forward after starting Drive by wire `dbw_joystick.py` check to see if parking brake is disengaged and you are in Forward gear(`LT+A`)

## Ouster Lidar (Top Lidar)

1. to check it the lidar nodes are running
```
ros2 node list
# you should see /ouster_driver

ros2 topic list
# you should see topics starting with /ouster

ros2 topic echo /ouster/points
# you should see pointcloud data logs
```