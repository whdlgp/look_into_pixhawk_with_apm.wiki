<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [systemType](#systemtype)
- [autopilotType](#autopilottype)
- [systemMode](#systemmode)
- [customMode](#custommode)
- [systemState](#systemstate)
- [componentID](#componentid)
- [messageID](#messageid)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# systemType
###MAV_TYPE_GENERIC
* 0
* Generic micro air vehicle.

###MAV_TYPE_FIXED_WING
* 1
* Fixed wing aircraft.

###MAV_TYPE_QUADROTOR
* 2
* Quadrotor

###MAV_TYPE_COAXIAL
* 3
* Coaxial helicopter

###MAV_TYPE_HELICOPTER
* 4
* Normal helicopter with tail rotor.

###MAV_TYPE_ANTENNA_TRACKER
* 5
* Ground installation

###MAV_TYPE_GCS
* 6
* Operator control unit, ground control station

###MAV_TYPE_AIRSHIP
* 7
* Airship, controlled

###MAV_TYPE_FREE_BALLOON
* 8
* Free balloon, uncontrolled

###MAV_TYPE_ROCKET
* 9
* Rocket

###MAV_TYPE_GROUND_ROVER
* 10
* Ground rover

###MAV_TYPE_SURFACE_BOAT
* 11
* Surface vessel, boat, ship

###MAV_TYPE_SUBMARINE
* 12
* Submarine

###MAV_TYPE_HEXAROTOR
* 13
* Hexarotor

###MAV_TYPE_OCTOROTOR
* 14
* Octorotor

###MAV_TYPE_TRICOPTER
* 15
* Tricopter

###MAV_TYPE_FLAPPING_WING
* 16
* Flapping wing

###MAV_TYPE_KITE
* 17
* Kite

###MAV_TYPE_ONBOARD_CONTROLLER
* 18
* Onboard companion controller

###MAV_TYPE_VTOL_DUOROTOR
* 19
* Two-rotor VTOL using control surfaces in vertical operation in addition. Tailsitter.

###MAV_TYPE_VTOL_QUADROTOR
* 20
* Quad-rotor VTOL using a V-shaped quad config in vertical operation. Tailsitter.

###MAV_TYPE_VTOL_TILTROTOR
* 21
* Tiltrotor VTOL

###MAV_TYPE_VTOL_RESERVED2
* 22
* VTOL reserved 2

###MAV_TYPE_VTOL_RESERVED3
* 23
* VTOL reserved 3

###MAV_TYPE_VTOL_RESERVED4
* 24
* VTOL reserved 4

###MAV_TYPE_VTOL_RESERVED5
* 25
* VTOL reserved 5

###MAV_TYPE_GIMBAL
* 26
* Onboard gimbal

###MAV_TYPE_ADSB
* 27
* Onboard ADSB peripheral

###MAV_TYPE_ENUM_END
* 28
* end of systemType

# autopilotType
###MAV_AUTOPILOT_GENERIC
* 0
* Generic autopilot, full support for everything

###MAV_AUTOPILOT_RESERVED
* 1
* Reserved for future use.

###MAV_AUTOPILOT_SLUGS
* 2
* SLUGS autopilot, http://slugsuav.soe.ucsc.edu

###MAV_AUTOPILOT_ARDUPILOTMEGA
* 3
* ArduPilotMega / ArduCopter, http://diydrones.com

###MAV_AUTOPILOT_OPENPILOT
* 4
* OpenPilot, http://openpilot.org

###MAV_AUTOPILOT_GENERIC_WAYPOINTS_ONLY
* 5
* Generic autopilot only supporting simple waypoints

###MAV_AUTOPILOT_GENERIC_WAYPOINTS_AND_SIMPLE_NAVIGATION_ONLY
* 6
* Generic autopilot supporting waypoints and other simple navigation commands

###MAV_AUTOPILOT_GENERIC_MISSION_FULL
* 7
* Generic autopilot supporting the full mission command set

###MAV_AUTOPILOT_INVALID
* 8
* No valid autopilot, e.g. a GCS or other MAVLink component

###MAV_AUTOPILOT_PPZ
* 9
* PPZ UAV - http://nongnu.org/paparazzi

###MAV_AUTOPILOT_UDB
* 10
* UAV Dev Board

###MAV_AUTOPILOT_FP
* 11
* FlexiPilot

###MAV_AUTOPILOT_PX4
* 12
* PX4 Autopilot - http://pixhawk.ethz.ch/px4/

###MAV_AUTOPILOT_SMACCMPILOT
* 13
* SMACCMPilot - http://smaccmpilot.org

###MAV_AUTOPILOT_AUTOQUAD
* 14
* AutoQuad -- http://autoquad.org

###MAV_AUTOPILOT_ARMAZILA
* 15
* Armazila -- http://armazila.com

###MAV_AUTOPILOT_AEROB
* 16
* Aerob -- http://aerob.ru

###MAV_AUTOPILOT_ASLUAV
* 17
* ASLUAV autopilot -- http://www.asl.ethz.ch

###MAV_AUTOPILOT_ENUM_END
* 18
* end of autopilotType

# systemMode
###MAV_MODE_PREFLIGHT
* 0
* System is not ready to fly, booting, calibrating, etc. No flag is set.

###MAV_MODE_MANUAL_DISARMED
* 64
* System is allowed to be active, under manual (RC) control, no stabilization

###MAV_MODE_TEST_DISARMED
* 66
* UNDEFINED mode. This solely depends on the autopilot - use with caution, intended for developers only.

###MAV_MODE_STABILIZE_DISARMED
* 80
* System is allowed to be active, under assisted RC control.

###MAV_MODE_GUIDED_DISARMED
* 88
* System is allowed to be active, under autonomous control, manual setpoint

###MAV_MODE_AUTO_DISARMED
* 92
* System is allowed to be active, under autonomous control and navigation (the trajectory is decided onboard and not pre-programmed by MISSIONs)

###MAV_MODE_MANUAL_ARMED
* 192
* System is allowed to be active, under manual (RC) control, no stabilization

###MAV_MODE_TEST_ARMED
* 194
* UNDEFINED mode. This solely depends on the autopilot - use with caution, intended for developers only.

###MAV_MODE_STABILIZE_ARMED
* 208
* System is allowed to be active, under assisted RC control.

###MAV_MODE_GUIDED_ARMED
* 216
* System is allowed to be active, under autonomous control, manual setpoint

###MAV_MODE_AUTO_ARMED
* 220
* System is allowed to be active, under autonomous control and navigation (the trajectory is decided onboard and not pre-programmed by MISSIONs)

###MAV_MODE_ENUM_END
* 221
* end of systemMode

# customMode
# systemState
###MAV_STATE_UNINIT
* 0
* Uninitialized system, state is unknown.

###MAV_STATE_BOOT
* 1
* System is booting up.

###MAV_STATE_CALIBRATING
* 2
* System is calibrating and not flight-ready.

###MAV_STATE_STANDBY
* 3
* System is grounded and on standby. It can be launched any time.

###MAV_STATE_ACTIVE
* 4
* System is active and might be already airborne. Motors are engaged.

###MAV_STATE_CRITICAL
* 5
* System is in a non-normal flight mode. It can however still navigate.

###MAV_STATE_EMERGENCY
* 6
* System is in a non-normal flight mode. It lost control over parts or over the whole airframe. It is in mayday and going down.

###MAV_STATE_POWEROFF
* 7
* System just initialized its power-down sequence, will shut down now.

###MAV_STATE_ENUM_END
* 8
* end of systemState

# componentID
###MAV_COMP_ID_ALL
* 0
* 

###MAV_COMP_ID_CAMERA
* 100
* 

###MAV_COMP_ID_SERVO1
* 140
* 

###MAV_COMP_ID_SERVO2
* 141
* 

###MAV_COMP_ID_SERVO3
* 142
* 

###MAV_COMP_ID_SERVO4
* 143
* 

###MAV_COMP_ID_SERVO5
* 144
* 

###MAV_COMP_ID_SERVO6
* 145
* 

###MAV_COMP_ID_SERVO7
* 146
* 

###MAV_COMP_ID_SERVO8
* 147
* 

###MAV_COMP_ID_SERVO9
* 148
* 

###MAV_COMP_ID_SERVO10
* 149
* 

###MAV_COMP_ID_SERVO11
* 150
* 

###MAV_COMP_ID_SERVO12
* 151
* 

###MAV_COMP_ID_SERVO13
* 152
* 

###MAV_COMP_ID_SERVO14
* 153
* 

###MAV_COMP_ID_GIMBAL
* 154
* 

###MAV_COMP_ID_LOG
* 155
* 

###MAV_COMP_ID_ADSB
* 156
* 

###MAV_COMP_ID_OSD
* 157
* On Screen Display (OSD) devices for video links

###MAV_COMP_ID_PERIPHERAL
* 158
* Generic autopilot peripheral component ID. Meant for devices that do not implement the parameter sub-protocol

###MAV_COMP_ID_QX1_GIMBAL
* 159
* 

###MAV_COMP_ID_MAPPER
* 180
* 

###MAV_COMP_ID_MISSIONPLANNER
* 190
* 

###MAV_COMP_ID_PATHPLANNER
* 195
* 

###MAV_COMP_ID_IMU
* 200
* 

###MAV_COMP_ID_IMU_2
* 201
* 

###MAV_COMP_ID_IMU_3
* 202
* 

###MAV_COMP_ID_GPS
* 220
* 

###MAV_COMP_ID_UDP_BRIDGE
* 240
* 

###MAV_COMP_ID_UART_BRIDGE
* 241
* 

###MAV_COMP_ID_SYSTEM_CONTROL
* 250
* 

###MAV_COMPONENT_ENUM_END
* 251
* 

# messageID