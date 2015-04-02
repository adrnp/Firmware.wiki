This page describes how to build, upload, manage and configure the autopilot software. 

# Overview 

We use the PX4 Firmware Stack. 

The main website for this is [here](https://pixhawk.org/start)<br>
The github repository for the firmware source is [here](https://github.com/PX4/Firmware)<br>
The groundcontrol station software that compliments the autopilot software is called [qgroundcontrol](http://www.qgroundcontrol.org/)

# Simple Firmware Upload 

This setup uses qgroundcontrol to upload the autopilot firmware. It requires no programing or command line operations, but does not allow you to make modifications to the autopilot source code, which you will need to do for your projects.  This is an optional exercise to see things working and to practice sensor calibration.

1. Download qgroundcontrol [here](http://www.qgroundcontrol.org/downloads). It runs on all operating systems 
2. Install it, you will likely be asked to install usb drivers on windows 
3. Launch it! 
4. Find the 'Vehicle Setup' tab at the top. (note that this might change with new version of QGC) 
5. Find the 'Firmware Upgrade' tab on the left 
6. Follow the instructions, push next 
7. You'll connect your autopilot and it will read information from it 
8. Choose the stable version to upload, this should be default 
9. Upload it! 
10. The autopilot will reset, and make a bunch of beeps. Wait for it to finish before doing anything. 
11. The autopilot now has firmware loaded on it. You can proceed to calibrate and configure.

# Developer Upload 

The PX4 Firmware can be built from source using make/autotools.

## Toolchain Setup

There is a full setup guide available on the PX4 website [here](https://pixhawk.org/dev/quickstart). This guide is useful, you should follow it. The major step is the [toolchain installation](https://pixhawk.org/dev/toolchain_installation), where you need to install dependencies.  Some dependencies may not install or be available via the guide syntax.  Check the synaptic package manager, and if it's not there, skip it, you should be fine.

There will be an important step for linux installs to allow shell log in to the autopilot.  This is covered [here](https://pixhawk.org/dev/toolchain_installation_lin#usb_device_configuration).

On a Windows machine all of these steps can be accomplished with an MSI installer. 

Then you'll clone the [source](https://github.com/adrnp/Firmware/tree/aa241x).  You'll need a github account for this step.  You should consider [forking](https://help.github.com/articles/fork-a-repo/) the repository to your own account in the near future, before you start major programming efforts.  This makes pulling updates from the project's main repository much cleaner. 

For an IDE, PX4 recommends sublime.  Another strong option is Eclipse CDT (the C++ version).  On Windows you'll use the Eclipse distribution that comes with the installer.  On Mac you can use Xcode if you want. 

## Flash the Firmware

Once you have the dependencies set up, and the source cloned, now you can make! 

These are instructions for Linux and MacOS --

1. Open a terminal in your cloned repository's directory. 
2. Check-out the AA241X branch with <br>
``` > git checkout aa241x ```
3. Initialize the submodules <br>
``` > git submodule update --init ```
4. Make the archives (this includes the NuttX operating system that hosts the autopilot software) <br>
``` > make archives```
5. Make the autopilot software. You specify a version to make, in this case it's "px4fmu-v2_default" <br>
``` > make px4fmu-v2_default```
6. Once that's successfully built, you can upload it! <br>
``` > make upload px4fmu-v2_default ```
7. It will ask you to unplug and replug the autopilot. Let it do its thing, then read the prompt to check it was a successful upload.
8. The same series of beeps will happen as the Simple Firmware Upload process, once it's done you should be able to connect up via qgroundcontrol


## Connecting to the Autopilot's Command Line

Once uploaded, the PX4 Firmware runs a super lightweight unix kernel called NuttX, which allows you to log in and interact via command line.  This is really useful for debugging and interfacing with the autopilot's applications that fly the vehicle. You should learn to exercise this!  

1. There are instructions [here](https://pixhawk.org/users/serial_connection).
2. You will need to install a serial client. <br>
Recommended for Linux and MacOS is [screen](https://pixhawk.org/users/serial_connection#screen).
Recommend for Windows is [teraterm](https://pixhawk.org/users/serial_connection#teraterm)
3. Then you need to find the serial interface port. <br>
For Linux and MacOS, instructions [here](https://pixhawk.org/users/serial_connection#determine_ftdi_serial_device). <br>
For Windows, you'll see a COM port option in later steps
4. Now you can log in -- <br>
For Linux and MacOS, open a command line and run ```screen /dev/ttyUSB0 57600 8N1 ``` <br>
For Windows, run TeraTerm, and if it doesn't connect right away, open File>New Connection, and choose the COM port that says PX4
6. After starting the session, press Enter a few times to get the prompt.

Note - PX4-Firmware disables its USB port after 30 seconds, because they don't trust USB connections.  Also if you connect with qgroundcontrol first, you will see garbage output when you log in via screen or teraterm, so reset your autopilot if this happens.

# Intermission Notes 

Uploading the firmware does not change the parameter configuration of the vehicle (which you're about to set in the next steps).  However if the firmware changes enough such that new parameters have been added, especially for sensors, you should consider repeating the process of Configuration and Calibration. 

To understand how the code is laid out, read the [developer's tutorials](https://pixhawk.org/dev/tutorials/start) and you can exercise the "[Hello Sky](https://pixhawk.org/dev/tutorials/start)" tutorial.

# Configuration 

Now that the firmware is uploaded, the autopilot's parameters need to be set.  This includes telling it what kind of frame it is, how many batteries it has, and how the sensors work.  Most if not all of this work can be done through qgroundcontrol. 

## Airframe Configuration 

This is only needed if you are using a stock autopilot.  If you're using the AA241X Code, skip this step.

1. Connect to your autopilot via a USB cable.
2. In the Setup tab of qgroundcontrol, find the "Airframe Config" dialogue.   
2. Find your frame's schematic.  This will be an airplane for the Bixler.
3. Choose frame type, then find in the dropdown menu below it the specific type of frame.  In this case we are flying a DJI F550 Frame.<br>
Choosing this specific frame type pre-sets the typical PID control gains for the frame, which saves us a step of tuning the control algorithm.  These default gains work well for our frame. 
4. Make sure the option to automatically configure the parameters is checked 
5. Press upload and restart. 
6. The autopilot will restart, and you should be set for the new frame type

You can repeat this step to return the vehicle to default parameters.  Though you will have to do everything that comes after this step over again.


## Calibration 

Sensor calibration teaches the autopilot the orientations of your sensors and their behavior characteristics, in order to provide accurate state estimations.  <br>
You will also need to calibrate the autopilot to the range of transmitter's radio-control inputs. 

This is done through qgroundcontrol.  Connect the autopilot via a USB cable.  Then in the vehicle setup tab, find the Sensor Calibration dialogue.  

Follow this calibration order, and check out the tips -- 

1. Gyro Calibration<br>
This is the easiest. Just let it sit. 
2. Accelerometer Calibration<br>
Here, you must rest the vehicle on each of its six sides. First, let it sit normally on the table or floor. When it indicates that this is complete, put it in any of the remaining five orientations. The order in which you do these is not important. You want to put the vehicle upside down, and let it calibrate. Then nose down (hold it up), nose up, right side up, left side up. 
3. Magnetometer Acceleration<br>
This one is the trickiest. First, identify the direction of North. You don't have to be super accurate, but at least get a general sense of where it is. Then, point the front of the vehicle towards north, and move the front in a circular-ish motion while generally still pointing north. There is a status bar that will update while you do this. When it stops updating for a given side, you should repeat the procedure with one of the 5 remaining axes. Do this until it says the calibration is complete. Note that you might not do all sides before the calibration terminates. This is ok, it means enough data has been collected for successful calibration.<br>
Here's a [video](https://www.youtube.com/watch?v=DmsueBS0J3E) that can help explain the process. 
4. Radio Calibration<br>
This is pretty straightforward. Just follow the directions provided.  Make sure to set the mode switch using the RC's gear switch.


## Test Telemetry Connection

Make sure that you can connect to the autopilot over the telemetry radio 

1. Power up the autopilot on battery power or usb power 
2. Plug the telemetry radio into the ground computer 
3. Open qgroundcontrol 
4. Find the serial port for the device.<br>
Make sure it's the radio, not the autopilot if you are using USB power.<br> 
5. Make sure the baud rate is set to 57600, this is the speed that data is sent over the connection, and has to be limited when talking over the 900MHz RF channel of these radios. 
6. Connect up! 
7. If you see the artificial ground moves when you tilt the vehicle, then you're set!


# Conclusion 

Ok now go work on your custom code!