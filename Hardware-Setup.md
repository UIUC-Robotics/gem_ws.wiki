# Hardware Setup
In this section, the TAs or researchers will be trained to become familiar with the hardware devices,
including cable connections, hardware interfaces, power connections, etc. Some previous issues with the
hardware device will also be discussed, and solutions will be provided as a reference.
## 1. Power Distribution System(PDS)
    The PDS includes three parts:
      1. the power switch for the computer and sensors,
      2. the power distribution box with fuses and relays,
      3. the touchscreen control panel. 

<p align="center">
  <img src="images/pds1.png" width="30%" />
  <img src="images/pds2.png" width="30%" />
  <img src="images/pds3.png" width="30%" />
</p>

**Power switch:** It is used for powering on/off the computer and sensors (not the vehicle itself). 
**Power distribution box:** Serves to protect devices from power irregularities via fuses and relays. 
**Power touch screen control panel:** It is used to power on/off corresponding devices. 

**Note:** In default, the LiDAR sensor is set to be not powered on. This is because the cable of the LiDAR sensor and one of the cables of the GPS antennas are routed together. To avoid cross-talk between cables, we must first wait to get a sufficient satellite signal from the GNSS antennas, and only then should we power on the LiDAR sensor.
### Operation tests
1. Power on the computer and sensors. 
2. Set the LiDAR sensor to be off and the other sensors to be on at default. 

## 2. Platform Actuation and Control Module(PACMod)

**Interface:** USB-to-CAN converter 
The PACMod device was developed by AutonomouStuff Inc. It is used for interfacing the vehicle CAN bus network with ROS commands, which can be used to control the steering wheel, gas pedal, and brake pedal.
![Pacmod System](images/pacmod1.png)
The PACMod device is mounted internally in the vehicle by AutonomouStuff (under the dashboard in front of the passenger seat). A USB-to-CAN converter is used to connect PACMod to the computer which runs ROS. 
<p align="center">
  <img src="images/pacmod2.png" width="30%" />
</p>

For safety purposes, there are one emergency button and 1 click button on top of the brake pedal. Pressing any one of these buttons results in severing the connection between the computer and the PACMod, meaning that commands sent from the computer will not be able to control the vehicle. Note that these buttons do not stop the vehicle; to stop the vehicle, the safety driver needs to use the brake pedal.

<p align="center">
  <img src="images/pacmod3.png" width="45%" />
  <img src="images/pacmod4.png" width="45%" />
</p>

### Operation tests
1. Find where the USB-to-CAN converter is on the vehicle.
2. Find where the one emergency button is on the vehicle.
3. Find where the click button of the brake pedal is on the vehicle.

## 3. Joystick Controller (Logitech F310) 10 mins
**Interface:** USB2.0
The Joystick controller is used to control the vehicle through ROS2 commands to the PACMod interface.
<p align="center">
  <img src="images/joy1.png" width="60%" />
</p>

**Note:** There is a small slide switch on the back of the joystick controller. That slide switch has to be put on the X mode. Also, when using the joystick controller, the LED has to be set off.

### Operation tests
1. Find where the logitech joystick controller is on the vehicle.
2. Find where the LED is on the joystick controller. 
3. Find where the small slide switch is on the back of the joystick controller. 
4. Remember the functionalities on the buttons that are used to control the vehicle. 

## 4. Ouster O1-128 LiDAR 10 mins

**Interface:** Ethernet cable
The 3D LiDAR sensor is used for object detection, recognition and tracking. The LiDAR sensor is connected to the computer through an Ethernet cable. 

<p align="center">
  <img src="images/ouster1.png" width="45%" />
</p>

**Maximum Range:** 200 m  
**Minimum Range:** 0.5 m (to be reduced in FW 3.1)  
**Vertical Resolution:** 128 channels  
**Horizontal Resolution:** 512, 1024, or 2048 (configurable)  
**Rotation Rate:** 10 or 20 Hz (configurable)  
**Field of View: Vertical:** 45° (+22.5° to -22.5°) **Horizontal:** 360°  
**Angular Sampling Accuracy: Vertical**: ±0.01° / **Horizontal:** ±0.01°  
**False Positive Rate:** 1/10,000  
**Range Resolution:** 0.1 cm  
**Number of Returns:** 2 (strongest, second strongest)  
**Speed:** Ethernet @ 1 Gbps  

**Note:** The Ouster OS1-16 LiDAR is a 3D LiDAR with 128 rings.  

### Operation tests
1. Find where the LiDAR sensor is on the vehicle.
2. Find where the Ethernet cable of the LiDAR sensor that connects the computer is on the vehicle.

## 5. Livox HAP LiDAR 10 mins
**Interface:** Ethernet cable
The 3D LiDAR sensor is used for object detection, recognition and tracking. The LiDAR sensor is connected to the computer through an Ethernet cable.

<p align="center">
  <img src="images/livox.png" width="45%" />
</p>

**Detection Range:** 150 m  
**Field of View:** 120° (Horizontal) ×25° (Vertical)  
**Angular Resolution:** 0.23° (Vertical) × 0.18° (Horizontal)  
**Point Rate:** 452,000 points/s (first or strongest return)  
**Speed:** Ethernet @ 100 Mbps  

### Operation tests
1. Find where the Livox LiDAR sensor is on the vehicle.

## 6. OAK-D LR Front Stereo Camera / Lucid Corner Camera 
**Interface:** USB3.1 (OAK-D LR Stereo Camera)
**Interface:** Ethernet cable (Lucid Camera)

The front stereo camera and corner cameras are used for vision perception.

<p align="center">
  <img src="images/oak.png" width="60%" />
</p>

**Sensor Model:** Triple AR0234 2.3MP  
**Shutter Type:** Global  
**Three Stereo Baselines:** 5cm, 10cm, and 15cm  
**Camera Spacing:** {right} {middle} {left}  
**Resolution:** 1280 x 800  
**Framerate:** 23 FPS @ 1280 x 800  
**Speed:** USB3.1 @ 5 Gbps  

### 7. Lucid Corner Camera 10 mins
<p align="center">
  <img src="images/lucid.png" width="60%" />
</p>

**Sensor Model:** Sony IMX392 CMOS  
**Shutter Type:** Global  
**Sensor Size:** 7.9 mm (Type 1/2.3″)  
**Resolution:** 1920 x 1200 px, 2.3 MP  
**Framerate:** 48.3 FPS @ 2.3 MP  
**Speed:** Ethernet @ 1 Gbps  

### Operation tests
1. Find where the OAK-D LR and Lucid cameras are on the vehicle.

## 8. Septentrio AsteRx SBi3 Pro+ (GNSS & INS) 10 mins

**Interface:** USB2.0 cable

The ProPak 6 is a GNSS device integrated with an IMU to provide both GNSS and INS information on ROS. To enable the GNSS RTK functionality, the device uses the USB over Ethernet interface for accessing Internet services, such as SmartNet. 

<p align="center">
  <img src="images/gnss.png" width="60%" />
</p>

**GPS:** L1C/A, L1PY, L2C, L2P, L5  
**GLONASS:** L1CA, L2CA  
**BeiDou:** B1I, B2I, B3I  
**Galileo:** E1, E5a, E5b, E5 AltBoc  
**SBAS:** EGNOS, WAAS, GAGAN, MSAS, SDCM  
**QZSS:** L1C/A, L2C, L5  
**Standalone:** horizontal 1.2m  
**SBAS:** horizontal 0.6m, vertical 0.8m  

### Operation tests
1. Find where the GNSS device is on the vehicle.
2. Find where the IMU marker is on the vehicle.

9. Smartmicro 152 Radar 10 mins
Interface: Automotive Ethernet cable 

The Smartmicro 152 Radar is a 4D radar used for object detection and tracking. The Radar sensor detects the relative speed of the object with respect to the vehicle.

<p align="center">
  <img src="images/radar.png" width="45%" />
</p>

**Detection Range Min/Max:** 0.33/66 m  
**Range Separation:** ≤ 0.66 m  
**Range Accuracy:** ≤ 0.16 m  
**Speed Min/Max:** -400/+200 km/h  
**Speed Separation:** < 0.26 m/s  
**Speed Accuracy:** < 0.07 m/s  
**Field of View Azimuth:** -50°/+50°  
**Field of View Elevation:** -10°/+10°  
**Angle Accuracy Azimuth:** ≤ 0.5°  
**Angle Accuracy Elevation:** ≤ 0.5°  
**Speed:** Automotive Ethernet @ 100 Mbps  

### Operation tests
1. Find where the Radar sensor is on the vehicle.
2. Find where the automotive Ethernet converter is on the vehicle.

# Overview of Connections of Vehicle Computer 10 mins

The connection setups of devices or sensors are shown below. 

<p align="center">
  <img src="images/connections1.png" width="95%" />
  <img src="images/connections2.png" width="95%" />
</p>

**Top LiDAR sensor:** Ethernet cable  
**Front LiDAR sensor:** Ethernet cable  
**Front Radar sensor**: Ethernet cable  
**Corner cameras:** Ethernet cable  
**Front camera:** USB3.1 cable  
**USB-to-CAN converter (PACMod):** USB2.0  
**GNSS/INS:** USB2.0  


