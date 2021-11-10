These instructions are a condensed and adapted version of [Rethink Robotics' Instructions](https://sdk.rethinkrobotics.com/wiki/Simulator_Installation) for older ROS versions. 

System Requirements:
- OS: Ubuntu 20.04
- ROS:Noetic Ninjemys
- Python version: 3.8

Detailed SDK installation instructions are available on [this page](https://github.com/maymohan/baxter/wiki/Installation-Instructions).

### Install dependencies
- Install Gazebo 11. ROS Noetic is compatible with Gazebo 11.
```
sudo apt install gazebo11 ros-noetic-gazebo-ros-pkgs ros-noetic-gazebo-ros-control
```
- Install other dependencies
```
sudo apt install ros-noetic-ros-control ros-noetic-control-toolbox ros-noetic-realtime-tools ros-noetic-ros-controllers ros-noetic-xacro ros-noetic-tf-conversions ros-noetic-kdl-parser libyaml-cpp-dev
```

### Repository Setup
- Create a baxter folder in the src folder of your ROS workspace if you don't already have one. Change directory to the folder with all your baxter packages.
```
cd ~/ros_ws/src/baxter
```
- Install simulator
```
wstool init .
wstool merge https://raw.githubusercontent.com/maymohan/baxter_simulator/master/baxter_simulator.rosinstall
wstool update
```
- Change to the root folder of your ros workspace and build
```
cd ~/ros_ws
catkin_make
catkin_make install
```
- Use baxter.sh - it has a special hook for sim:
```
cp src/baxter/baxter.sh .
```
- Edit the following values in baxter.sh:
  * your_ip value
  * ros_version


### Running the simulator
- Run the baxter shell script with sim specified:
```
./baxter.sh sim
```
- Start simulation with controllers:
```
roslaunch baxter_gazebo baxter_world.launch
```
You should wait for the following three lines before the simulator is truly running:
```
[ INFO] [1400513321.531488283, 34.216000000]: Simulator is loaded and started successfully
[ INFO] [1400513321.535040726, 34.219000000]: Robot is disabled
[ INFO] [1400513321.535125386, 34.220000000]: Gravity compensation was turned off
```
By default the robot would be in disabled state. To enable, run the enable_robot script from the baxter_tools package. 
```
rosrun baxter_tools enable_robot.py -e
```

[Refer to this page for detailed testing and troubleshooting help.](https://sdk.rethinkrobotics.com/wiki/Simulator_Installation)