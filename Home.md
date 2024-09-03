Welcome to the RoboRacing_GT wiki!
This will be were we keep track of our documentation. 
Make sure to keep your task updated on trello



**TODO**
** get sd card for jetson
* everyone gets software training:
https://github.com/RoboJackets/software-training-old/blob/main/Syllabus.md
*organize github
* figure out how to use the depth data to choose controls

* instll issac ros sim and realsense



If your jetson orin was manufactured before March 2024 (when jetpack6 was released) then the firmware that accesses the bootloader is out of date!

setup jetpack 6: https://www.jetson-ai-lab.com/initial_setup_jon.html
uefi shoudl be greater than 36.3

issue with jetpack6 not booting: enter uefi and check third line under "NVIDIA Orin NX developer KIT" and 'Not Specified" which should be the version number

issues with booting even after upgrading should refer to: https://docs.nvidia.com/jetson/archives/r36.3/DeveloperGuide/SD/FlashingSupport.html#updating-jetson-orin-nano-devkit-from-jetpack-5-to-jetpack-6
this page is not linked or shown in any search engine unfortunately.
