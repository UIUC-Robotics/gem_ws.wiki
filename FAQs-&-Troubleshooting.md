## PACMod-Joystick
1. If the joystick controller is not connected to the computer, it will show errors as below when you launch `dbw_joystick.launch.py`. Try reconnecting the joystick if you see this.
  <span style="color:red">
  ```
  [ERROR] [1699317360.769809029] Couldn't open joystick /dev/input/js0. Will retry every second.
  ```
  </span>

2. If one of the five emergency buttons is engaged, it will show errors as below when you launch `dbw_joystick.launch.py`
  <span style="color:yellow">
  ```
  [socket_can_sender_node_exe-2] [WARN] [1761598700.931881033] [pacmod.socket_can_sender]: Error sending CAN message: can0 - No buffer space available
  ```
  </span>

3. To check if joystick node is running
  ```
  $ ros2 node list
  # you should see pacmod.socket_can_sender

  $ ros2 topic list 
  # you should see topics starting with /pacmod
  ```
