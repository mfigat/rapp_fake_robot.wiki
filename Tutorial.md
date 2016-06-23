
# Tutorial was divided into three parts:
* Introduction
* Installation
* Testing

## Introduction
During the Hackaton that was held in Warsaw in 20-21 May two robots were used: Nao and Elektron. Both of them provide number of services, such as: communication, vision and motion. Our team especially for enabling testing of services provided simulator of Elektron and simple exemplary package rapp_fake_robot. It provides basic communication services that can be tested on your private hardware (e.g. laptop).

rapp_fake_robot package contains two services:  
* \rapp_say - service that synthesize input string into the sound  
<b>Input parameters:</b>  
request - string to synthesize  
language - language in which the sound will be synthesized (use english language)  
<b>Output parameters:</b>    
response - an information if the synthesis was completed successfully

* \rapp_record - service that records sound for a given time
<b>Input parameters:</b>    
recordingTime - a time by which the sound will be recorded
<b>Output parameters:</b>    
recordedFileDest - a path to the recorded file

## Installation and environment configuration
Packet rapp_fake_robot requires an installation of two external programs: festival - to synthesize sound and vorbis-tools - a toolchain used to record sound.

Install both programs following the given commands:  
* <b>Installation of festival:</b>  
```
sudo apt-get install festival
```

* <b>Installation of vorbis-tools:</b>  
```
sudo apt-get install vorbis-tools
```

Configure your sound settings and adjust the volume using the alsamixer program. Alsamixer is a graphical mixer program for the Advanced Linux Sound Architecture. Follow the given steps:
* <b>Open alsamixer console:</b>
```
alsamixer
```
* <b>Turn to Capture option:</b>
```
Press F4
```

* <b>Set appropriate values:</b>

If you are using <b>internal microphone</b> set value of Internal Mic Boost to 100 and value of Capture to 18. When you are using <b>external microphone</b> set an appropriate Input Source (Rear Mic or Front Mic) and set a value of Capture to 100.

* <b>Save configurations:</b>

Exit alsamixer and save sound configurations into <b>/var/lib/alsa/asound.state</b> file. Every startup alsamixer configurations will be loaded from a file. Follow the given steps.
```
Press Esc # exit alsamixer program
sudo alsactl store # save alsamixer configurations into a file
```

## Download and compilation of rapp_fake_robot package
Additionally it is required to create a workspace where rapp_fake_robot will be downloaded. Follow the given steps in order to create a workspace and download from github aforementioned package:

* <b>Initiate workspace:</b>  
```
source /opt/ros/indigo/setup.bash
mkdir -p ~/path_do_workspace/your_workspace/src
cd ~/path_do_workspace/your_workspace/src
catkin_init_workspace
```

* <b>Download package from github:</b>
```
cd ~/path_do_workspace/your_workspace/src
git clone https://github.com/mfigat/rapp_fake_robot.git 
```

* <b>Compile package:</b>
```
source /opt/ros/indigo/setup.bash
cd ~/path_do_workspace/your_workspace
catkin_make
```

## Test package
Package rapp_fake_robot contains two main scripts written in Python:
* fake_nao_comm.py - script that provides two services: /rapp_say oraz /rapp_record. It uses two bash scripts say.sh and record.sh
* test.py - script that tests services provided by fake_nao_comm.py script. It uses fake_nao_wrapper.py script that provides functions that enclose ROS communication.

In order to test the provided services follow the given steps:
* <b>Edit fake_nao_comm.py script</b>
At the beginning of the script there were provided paths to bash scripts: say.sh and record.sh. Edit them according to the given rule: 
path_to_script_say='./path_to_rapp_fake_robot/scripts/say.sh' and path_to_script_record='./path_to_rapp_fake_robot/scripts/record.sh'

* <b>Launch server that provides services: /rapp_say and /rapp_record</b>
```
cd ~/path_do_workspace/your_workspace
source devel/setup.bash
roslaunch rapp_fake_robot rapp_fake_robot.launch
```

* <b>Launch client that tests services:</b>
In this step the client will be launched that tests two services: /rapp_say and /rapp_record. Launching client don't forget to pass appropriate input parameters, such as: [string_to_synthesize time_of_recording]. Client sequentially will synthesize the sound and then sound will be recording for a given time.

Create a new terminal and write the following commands:
```
cd ~/path_do_workspace/your_workspace
source devel/setup.bash
# Exemplary command:
rosrun rapp_fake_robot test.py "Ala has a cat" 5
```
From the loudspeakers in your laptop you should hear the sound: "Ala has a cat". Next, the sound will be recording for 5 seconds and than, the recorded file will be saved under the path defined in fake_nao_comm.py path.