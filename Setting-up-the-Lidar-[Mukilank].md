[2024.02.11 T5:15]
Found an RPlidar a2 (need to double-check check model) on the old sedani robot. 
I am setting up and running the lidar to run SLAM and see where we can go from there.

using https://www.youtube.com/watch?v=PSe4FfNzmkA&t=10s to set up 
the github repo I am using for slam: https://github.com/Slamtec/sllidar_ros2

In order to properly run the lidar need to configure ros variables. 
we shall be using an arbitrarily picked ROS_DOMAIN_ID: 0
have configured ros such that it is only visible to localhost thus no other device on the local network can see the system ROS2 topics, services, and actions.

I have set up automatic configurations on shell startup in the scripts. in order to launch the lidar run the command: 



RealSense depth camera d435
https://intel.github.io/robot_devkit_doc/pages/rs_slam.html
