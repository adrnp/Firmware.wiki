# AA241x Code Wiki #

Welcome to the instructions for getting you started and around the AA241x PX4 code.

Below you will find links to all the guides and instructions to help you setup and familiarize yourselves with the ground control software and the AA241x PX4 software.  Also please make sure to read through the logging information so you can get the information required of you for the first (and subsequent) assignments.

For those of you who will be working with developing the software for your flight controller, you'll also want to jump in to the development environment setup and source code information sections to start getting yourself acquainted with the source code you will be working with.

## QGroundControl ##
QGroundControl is the ground station we will be using to communicate with the Pixhawk.  Through this ground station you will be able to get live information about the vehicle, and you will be able to communicate with the Pixhawk.  Here is guide to help you understand the different windows and settings available from the ground station.

1. [Documentation](https://github.com/adrnp/Firmware/wiki/QGroundControl-Guide)

## Data Logs ##
To analyze your flights, the Pixhawk logs flight data to a log file on the SD card in the Pixhawk.  Below are a set of guides to help you download the logs and understand all the different fields that have been logged.

1. [Downloading Data Logs](https://github.com/adrnp/Firmware/wiki/Data-Logs)
2. [Data Log Details](https://github.com/adrnp/Firmware/wiki/Log-Details)


## Development Environment and AA241x PX4 Setup ##
At this point everyone should be moving to use the AA241x version of the PX4 code.  There is a certain amount of setup required to get the programming environment set up and running for you to then be able to upload your code to the Pixhawk.  Below are some guides to help you through those steps.  Note that the process in uploading your code to the Pixhawk is different from when you uploaded the default PX4 firmware, so please make sure to follow these instructions.

1. [Getting everything set up](https://github.com/adrnp/Firmware/wiki/Getting-started)
2. [Compiling and uploading your code](https://github.com/adrnp/Firmware/wiki/Compiling-and-Uploading-Code)

## Source Code Information ##
The source code can be a little intimidating the first time you take a look at it as there are a lot of files and there is a lot going on.  The pages below are aimed towards helping you understand the code elements and clear up any confusion.  If you are still confused about certain things, please let me know and ask me questions.  The more feedback I get, the better I can make these pages to make things as clear as possible.

1. [Source code intro](https://github.com/adrnp/Firmware/wiki/Source-Code-Intro)
2. [Writing your code](https://github.com/adrnp/Firmware/wiki/Your-Code)
3. [Creating parameters](https://github.com/adrnp/Firmware/wiki/Parameters)
4. [Data structures you will encounter](https://github.com/adrnp/Firmware/wiki/Data-Structures)
5. [Data Log Details](https://github.com/adrnp/Firmware/wiki/Log-Details)

## Other Resources ##
Here are just a variety of other resources that may or may not be useful.  I do highly recommend the PX4 Framework Overview for those of you who are interested in learning more about the structure and design of the PX4 software.

1. [Main PX4 Website](https://pixhawk.org/choice)
2. [Default PX4 Flight Modes](https://pixhawk.org/users/system_modes)
3. [PX4 Framework Overview](https://pixhawk.org/dev/tour)

## Missions ##
All of the competition missions can be found here: [competition missions](https://github.com/adrnp/Firmware/wiki/Missions)