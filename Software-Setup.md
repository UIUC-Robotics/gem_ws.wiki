# Software Setup
In this section, students will be briefed on the  configuration the software drivers of the above
devices, including ROS2 driver installations and tests with hardware devices launched through ROS2 drivers. During the training, potential issues regarding device launch will be discussed, and solutions will
be provided as a references.

## 1. ROS Setup of PACMod and Joystick Controller (Logitech F310)

**Interface:** USB-to-CAN converter (PACMod), USB2.0 (Joystick)

The PACMod ROS driver installation
```
$ sudo apt install ros-humble-pacmod2
$ sudo apt install ros-humble-pacmod2-game-control
```

The joystick controller (Logitech F310) ROS driver installation
```
$ sudo apt install ros-humble-joy
```

> [!NOTE]
> The ROS humble driver of PACMod and joystick controller is already installed. The PACMod is connected to the computer through the USB-to-CAN converter. The joystick controller is connected to the computer through a USB port.

### PACMod-Joystick demo

 1. The can_start.sh script will be run on boot automatically.

> [!NOTE]
> The can_start.bash will enable two CAN bus channels. The first channel is for PACMod, and the second channel is for the radar sensor.

The following are the implementations of two referenced bash scripts:

  **can_start.sh**
  ```bash
  #!/bin/bash
  sudo ip link set can0 up type can bitrate 500000
  ```

  **can_stop.sh**
  ```bash
  #!/bin/bash
  sudo ip link set can0 down
  ```

2. Copy the demo_ws folder to ~/
```
  $ cd gem_ws && colcon_build --symlink-install
  $ source install/setup.bash
  $ ros2 launch basic_launch dbw_joystick.launch.py
```

> [!NOTE]
> The warning that couldn't not set gain on joystick force feedback is OK. The warning is because this type of controller does not have the force feedback sensor which will not be used at all.

### FAQs of launching PACMod-Joystick demo

**Q1:** 

<!-- <p align="center">
  <img src="images/software1.png" width="80%" />
</p> -->

**Q2:** If one of the five emergency buttons is engaged, it will show errors as below when you launch
dbw_joystick.launch.

<p align="center">
  <img src="images/software2.png" width="80%" />
</p>

**Q3:** ROS topics related to PACMod and joystick controller

<p align="center">
  <img src="images/software3.png" width="80%" />
</p>

**Q4:** Everything has gone well, but still the PACMod cannot be enabled, and we cannot take control of the
car with the joystick controller. Run `$ rostopic echo /pacmod/parsed_tx/brake_rpt_detail_1`. Make sure the
position value is between 3 to 4.3. If not, we need to manually rotate the motor shaft of the brake pedal
until the position value is within the above range (3 to 4.3).

### Quizzes
1. What programs are launched by using dbw_joystick.launch?
2. Where is the motor shaft of the brake pedal?

## 2. ROS Setup of Ouster O1-128 LiDAR

**Interface:** Ethernet cable

The Ouster O1-128 LiDAR ROS driver is provided with source code in `/src/hardware_drivers`

### Network connection setup

Power on the Top LiDAR sensor first on the PDS control panel. Connect the Ethernet cable of the LiDAR
sensor to an Ethernet port of a computer, configure that Ethernet port as below.

<p align="center">
  <img src="images/ouster_setup.png" width="80%" />
</p>

### Top LiDAR point cloud visualization

To launch the top LiDAR sensor, the command is as below in the sensor_init.launch file.
```
<include file="$(find ouster_ros)/launch/driver.launch" />
```

```
$ cd demo_ws && catkin_make
$ source devel/setup.bash
$ roslaunch basic_launch sensor_init.launch
```

### Quizzes
1. How to power on/off the front LiDAR sensor?
2. Which ROS topic is publishing the point clouds of the LiDAR sensor and how often is it published?

**ROS Topics:**
- /ouster/imu
- /ouster/metadata
- /ouster/nearir_image
- /ouster/os_nodelet_mgr/bond
- /ouster/points
- /ouster/range_image
- /ouster/reflec_image
- /ouster/scan
- /ouster/signal_image

## 3. ROS Setup of Livox HAP LiDAR

**Interface:** Ethernet cable (via network switch)

The Livox HAP LiDAR ROS driver is provided with source code in `/src/hardware_drivers`

### Network connection setup of network switch

Power on the Front LiDAR sensor first on the PDS control panel. Connect the Ethernet cable of the LiDAR
sensor to a network switch. Another Ethernet cable is used for the connection between the network switch
and computer. The IP address of the front LiDAR is 192.168.1.100.

<p align="center">
  <img src="images/livox_setup.png" width="80%" />
</p>

### Front LiDAR point cloud visualization

To launch the front LiDAR sensor, the command is as below in the sensor_init.launch file.
```
<include file="$(find livox_ros_driver2)/launch/HAP.launch" />
```

```
$ cd demo_ws && catkin_make
$ source devel/setup.bash
$ roslaunch basic_launch sensor_init.launch
```

### Quizzes
1. How to power on/off the front LiDAR?
2. Which ROS topic is publishing the point clouds of the LiDAR sensor and how often is it published?

**ROS Topics:**
- /livox/imu
- /livox/lidar

## 4. ROS Setup of Lucid Corner Camera

**Interface:** PoE Ethernet cable

The corner cameras are connected to the computer through 4 PoE Ethernet ports. FL camera stands for
front left camera. FR camera stands for front right camera. RR camera stands for rear right camera. RL
camera stands for rear left camera.

### Network connection setup

**RR Camera (Ethernet: enp3s0)**

<p align="center">
  <img src="images/camera_rr.png" width="80%" />
</p>

**RL Camera (Ethernet: enp4s0)**

<p align="center">
  <img src="images/camera_rl.png" width="80%" />
</p>

**FL Camera (Ethernet: enp5s0)**

<p align="center">
  <img src="images/camera_fl.png" width="80%" />
</p>

**FR Camera (Ethernet: enp6s0)**

<p align="center">
  <img src="images/camera_fr.png" width="80%" />
</p>

### Corner camera image visualization

To launch the corner cameras, the command is as below in the sensor_init.launch file.
```
<include file="$(find arena_camera)/launch/arena_camera_node_multi_device.launch" />
```

```
$ cd demo_ws && catkin_make
$ source devel/setup.bash
$ roslaunch basic_launch sensor_init.launch
```

### Quizzes
1. Which ROS topics are publishing images of the corner cameras and how often are they published?

**ROS Topics:**
- /camera_fl/arena_camera_node/camera_info
- /camera_fl/arena_camera_node/grab_images_raw/cancel
- /camera_fl/arena_camera_node/grab_images_raw/feedback
- /camera_fl/arena_camera_node/grab_images_raw/goal
- /camera_fl/arena_camera_node/grab_images_raw/result
- /camera_fl/arena_camera_node/grab_images_raw/status
- /camera_fl/arena_camera_node/image_raw
- /camera_fl/arena_camera_node/image_raw/compressed
- /camera_fr/arena_camera_node/camera_info
- /camera_fr/arena_camera_node/grab_images_raw/cancel
- /camera_fr/arena_camera_node/grab_images_raw/feedback
- /camera_fr/arena_camera_node/grab_images_raw/goal
- /camera_fr/arena_camera_node/grab_images_raw/result
- /camera_fr/arena_camera_node/grab_images_raw/status
- /camera_fr/arena_camera_node/image_raw
- /camera_fr/arena_camera_node/image_raw/compressed
- /camera_rl/arena_camera_node/camera_info
- /camera_rl/arena_camera_node/grab_images_raw/cancel
- /camera_rl/arena_camera_node/grab_images_raw/feedback
- /camera_rl/arena_camera_node/grab_images_raw/goal
- /camera_rl/arena_camera_node/grab_images_raw/result
- /camera_rl/arena_camera_node/grab_images_raw/status
- /camera_rl/arena_camera_node/image_raw
- /camera_rl/arena_camera_node/image_raw/compressed
- /camera_rr/arena_camera_node/camera_info
- /camera_rr/arena_camera_node/grab_images_raw/cancel
- /camera_rr/arena_camera_node/grab_images_raw/feedback
- /camera_rr/arena_camera_node/grab_images_raw/goal
- /camera_rr/arena_camera_node/grab_images_raw/result
- /camera_rr/arena_camera_node/grab_images_raw/status
- /camera_rr/arena_camera_node/image_raw
- /camera_rr/arena_camera_node/image_raw/compressed

## 5. ROS Setup of OAK-D LR Stereo Camera

**Interface:** USB3.1

### Connection setup

The front camera is connected to the computer through a USB 3.1 cable.

### Front camera image visualization

To launch the front camera sensor, the command is as below in the sensor_init.launch file.
```
<include file="$(find depthai_ros_driver)/launch/rgbd_pcl.launch" />
```

```
$ cd demo_ws && catkin_make
$ source devel/setup.bash
$ roslaunch basic_launch sensor_init.launch
```

### Quizzes
1. Which ROS topics are publishing images of the front camera and how often are they published?

**ROS Topics:**
- /oak/imu/data
- /oak/left/camera_info
- /oak/left/image_raw
- /oak/left/image_raw/compressed
- /oak/left/image_raw/compressed/parameter_descriptions
- /oak/left/image_raw/compressed/parameter_updates
- /oak/rgb/camera_info
- /oak/rgb/image_raw # RGB images from the center camera
- /oak/rgb/image_raw/compressed
- /oak/rgb/image_raw/compressed/parameter_descriptions
- /oak/rgb/image_raw/compressed/parameter_updates
- /oak/right/camera_info
- /oak/right/image_raw
- /oak/right/image_raw/compressed
- /oak/right/image_raw/compressed/parameter_descriptions
- /oak/right/image_raw/compressed/parameter_updates
- /oak/stereo/camera_info
- /oak/stereo/image_raw # depth images generated by the right and left cameras
- /oak/stereo/image_raw/compressed
- /oak/stereo/image_raw/compressed/parameter_descriptions
- /oak/stereo/image_raw/compressed/parameter_updates
- /oak/stereo/image_raw/compressedDepth
- /oak/stereo/image_raw/compressedDepth/parameter_descriptions
- /oak/stereo/image_raw/compressedDepth/parameter_updates

## 6. ROS Setup of Septentrio AsteRx SBi3 Pro+ (GNSS & INS)

**Interface:** USB2.0

The GNSS INS device is connected to the computer through a USB cable. This USB cable uses USB over
Ethernet for Internet access.

### Network connection setup

<p align="center">
  <img src="images/gnss_setup.png" width="80%" />
</p>

### Quizzes
1. Which ROS topic is publishing latitude, longitude and heading information?
2. Which ROS topic is publishing IMU information?

**ROS Topics:**
- /septentrio_gnss/imu # IMU information
- /septentrio_gnss/insnavgeod # heading information
- /septentrio_gnss/navsatfix # GNSS information
- /septentrio_gnss/pvtgeodetic # RTK information

## 7. ROS Setup of Smartmicro 152 Radar

**Interface:** Automotive Ethernet cable (via network switch)

The front radar sensor is connected to a network switch.

### Network connection setup of network switch

Power on the Front radar sensor first on the PDS control panel. Connect the Ethernet cable of the radar
sensor to a network switch. Another Ethernet cable is used for the connection between the network switch
and computer. The IP address of the front radar is 192.168.1.50.

<p align="center">
  <img src="images/radar_setup.png" width="80%" />
</p>

### Launch the radar sensor in ROS

The front radar sensor uses ROS 2 driver instead of ROS 1 driver. A ROS 2 to ROS 1 bridge is used for publishing
radar information in ROS 1.

```
$ cd demo_ws && catkin_make
$ source devel/setup.bash
$ bash ./src/utility/radar_start.sh
```

### Quizzes
1. Which ROS topic is publishing radar point cloud information?

**ROS Topics:**
- /smart_radar/targets_0

## 8. 4G/LTE Verizon Internet

**Interface:** LTE

### Network connection

<p align="center">
  <img src="images/lte_setup1.png" width="45%" />
  <img src="images/lte_setup2.png" width="45%" />
</p>

