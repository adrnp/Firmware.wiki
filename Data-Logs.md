# Data Logging #

Your flight data will be logged in 2 different places during your flight:

1. **Dataflash logs** (onboard pixhawk) - These will contain the most amount of information during the flight as all the data is logged at a much higher rate than what comes down to the ground.
 - In order to view these logs, you will need to pull them off the SD card
 - [Here are several ways for you to analyze the data flash logs](https://pixhawk.org/firmware/apps/sdlog2#analyzing_logs)
 - These logs can be converted to CSV files [using a python script](https://pixhawk.org/firmware/apps/sdlog2#converting_logs_to_csv)
 - [There is a function available for converting these logs to matlab](https://pixhawk.org/users/tutorials/matlab), but in the past I have found it to be a little unreliable.  I have had much better luck using Matlabs [tdfread](http://www.mathworks.com/help/stats/tdfread.html) function for importing the csv file.

2. **Telemetry logs** (onboard ground station) - These are logs generate by QGroundControl that log the data coming down from the pixhawk at a much lower rate than above.
 - These logs can be read by QGroundControl in a playback mode in order for you to watch your flight on the ground station software after your flight is finished

## Log File Details

Work in progress, will be updating for the next hour or so.

Alphabetical list of all the log categories you will encounter.

**ADAT** - AA241x Data

Only present in the AA241x version of the code.  This contains the calculated auxiliary data that is not found in other log categories.
 - *Dbaro* [m] - the barometeric pressure altitude above the center of lake lag
 - *Dgps* [m] - the gps altitude above the center of lake lag (Note: this is the altitude used in mission)
 - *E* [m] - East position from the center of lake lag
 - *GrndCrs* or *GrndSpd* (renamed to GrndSpd recently) [m/s] - Ground speed as measured by GPS
 - *N* [m] - North position from center of lake lag
 - *u* [m/s] - body velocity in the x direction
 - *v* [m/s] - body velocity in the y direction
 - *w* [m/s] - body velocity in the z direction

**AIR1** - Air Sensor Data

Contains sensor information related to the air.
 - *BaroAlit*
 - *BaroPa*
 - *BaroTmp*
 - *DiffPres*
 - *DiffPresF*


**AIRS** - Airspeed

Contains airspeed information.
 - *AirTemp* [C] - air temperature used to filter baro pressure information
 - *IndSpeed* [m/s] - indicated airspeed
 - *TrueSpeed* [m/s] - true airspeed

**AMIS** - AA241x Mission Status

Only present in the AA241x version of the code.  This constains the current mission status information.
 - *CanStart* - 1: the mission is able to start; 0: uav has violated a starting condition
 - *InMission* - 1: currently running a mission, 0: not in a mission
 - *MisTime* [min] - the current run time of the mission (time since mission started)
 - *Score* - your current mission score

**ARSP** - Attitude Rate Setpoint

This constains the setpoint information for the attitude rate.  Not of interest.

**ATC1** - Actuator Controls Group 1

This contains the output for the acutators in control group 1.  Control group 1 is not used for your aircraft so none of these fields will be of interest.

**ATSP** - Attitude Setpoint

This contains the setpoint information for the attitude.  These fields can be set by setting the *_desired variables from either the high or low module.
 - *PitchSp*
 - *RollSp*
 - *ThrustSp*
 - *YawSP*

**ATT** - **Att**itude

This contains all of the attitude information.
 - *GX*, *GY*, *GZ* [?] - Compensated gravity vector
 - *Pitch* [rad] - pitch ranges from -pi/2..pi/2
 - *PitchRate* [rad/sec] - pitch rate
 - *Roll* [rad] - roll ranges from -pi..pi
 - *RollRate* [rad/sec] - roll rate
 - *Yaw* [rad] - yaw ranges from -pi..pi
 - *YawRate* [rad/sec] - yaw rate
 - *qw*, *qx*, *qy*, *qz* - quaternions

**ATTC** - Actuator Controls

This contains the output for the main actuators.  Values are bound between -1..1 with the exception of throttle which is bound from 0..1.  These values will get converted by the pixhawk to the required PWM values for the servos.
 - *Pitch* - the output to the pitch actuator
 - *Roll* - the output to the roll actuator
 - *Thrust* - the output for the thrust
 - *Yaw* - the output to the yaw actuator

**BATT** - Battery Status

Contains information on the battery.
 - *C* [A] - current being pulled
 - *Discharged* [mAh] - the amount of capacity that has been discharged
 - *V* [V] - the battery voltage
 - *VFilt* [V] - filtered battery voltage

**DIST** - Range Finder

This should not be present in the AA241x code logs.  Rangefinder distance.  Not of interest.

**ENCD** - Encoder Status

Information on the encodes.  Not of interest.

**ESC** - Speed Controller

Contains information from the speed controller, though none of this information will be populated by the ESCs being used.  Not of interest.

**ETS0** - Estimator (1/2)

Estimator status information.  Data from the estimator that does all the state estimation to be able to monitor the estimator's performance.  Not immediately of interest, but definitely interesting.

**EST1** - Estimator (2/2)

Continued estimator status information.

**FIRE**

Only present in the AA241x version of the code.  Contains information on the propagation of the fire (though not reliable at the moment).

**FLOW** - Optical Flow Sensor

This should not be present in the AA241x code logs.  Optical flow sensor data.  Not of interest.

**GPSOS** - GPS Fused

The fused GPS position estimate. It is not the raw GPS measurement. Position as calculated by the position estimator which will take more sources of information into account than just GPS, e.g. control inputs of the vehicle in a Kalman-filter implementation.
 - *Alt* [m] - altitude AMSL (Above Mean Sea Level)
 - *EPH* - standard deviation of estimate horizontally
 - *EPV* - standard deviation of vertical
 - *Lat* [deg*1e7] - latitude in degree * 1e7
 - *Lon* [deg*1e7] - longitude in degree * 1e7
 - *TALT* [m] - terrain altitude (WGS84)
 - *VelD* [m/s] - ground downward velocity
 - *VelE* [m/s] - ground eastwards velocity
 - *VelN* [m/s] - ground northwards velocity


**GPS** - GPS Raw

Raw GPS position in WGS84 coordinates.  This is not the the data that is used to provide you with North, East, Down positions.
 - *Alt*
 - *Cog*
 - *EPH*
 - *EPV*
 - *Fix*
 - *GPSTime*
 - *J*
 - *Lat*
 - *Lon*
 - *N*
 - *SNR*
 - *TALT*
 - *VelD*
 - *VelE*
 - *VelN*

**GPSP** - GPS Setpoint

GPS position setpoint.  Currently not being used, but watch for updates.

**GS0A**, **GS0B**, **GS1A**, **GS1A**

Detailed information on all the GPS satellites in view.  Only active in extended logging which is not being used.

**HIGH** - High Priority Data

Only present in the AA241x code.  The custom high priority module data.

**IMU** - Inertial Measurement Unit

Scaled and filtered data from the onboard sensors.
 - *AccX* [m/s^2] - accelerometer reading x direction (body acceleration x direction)
 - *AccY* [m/s^2] - accelerometer reading y direction (body acceleration y direction)
 - *AccZ* [m/s^2] - accelerometer reading z direction (body acceleration z direction)
 - *GyroX* [rad/sec] - gyroscope reading x direction
 - *GyroY* [rad/sec] - gyroscope reading y direction
 - *GyroZ* [rad/sec] - gyroscope reading z direction
 - *MagX* [Gs] - magnetometer reading x direction
 - *MagY* [Gs] - magnetometer reading y direction
 - *MagZ* [Gs] - magnetometer reading z direction

**IMU1**, **IMU2** - Inertial Measurement Unit Sensors (2) (3)

Continued inertial measurement unit sensor information.  Gives data from secondary sensors.  Not used in the AA241x code.

**LOW** - Low Priority Data

Only present in the AA241x code.  The custom low priority module data.


**LPOS** - Local Position

Fused local position.
 - *Dist*
 - *DistR*
 - *EPH*
 - *EPV*
 - *GFlg*
 - *PFlg*
 - *RAlt*
 - *RLat*
 - *RLon*
 - *VX*
 - *VY*
 - *VZ*
 - *X*
 - *Y*
 - *Z* [m] - downward relative position based on fused baro and GPS measurement (0 is altitude where Pixhawk was turned on)


**LPSP** - Local Position Setpint

Setpoint of local position.  Not used in the AA241x code.

**OUT0** - True Actuator Output

Output PWM signal to the control servos.
 - *OUT0* - roll servo
 - *OUT1* - pitch servo
 - *OUT2* - yaw servo
 - *OUT3* - throttle (speed controller)

**PICD** - Picture Details

**PICR** - Picture Result


**PWR**

**RC**

**SENS**
**STAT**


**TEL0**
**TEL1**
**TEL2**
**TEL3**
**TECS**

**VICN**



**WIND**





**WDRP**



**TIME**
**VER**
**PARM**