# TurtleBot_3 Installation: 

In this wiki post we're going to learn how to install TurtleBot_3, by following these simple steps: 

**1- Run these lines of code in the terminal:** <br>
`cd ~/catkin_ws/src/` <br>

`git clone https://github.com/ROBOTIS-GIT/turtlebot3_msgs.git`<br>

`git clone https://github.com/ROBOTIS-GIT/turtlebot3.git`<br>

`cd ~/catkin_ws && catkin_make`<br><br>

**2- You need to choose which model you're going to work with before you launch the package. By adding this line of code at the bottom of your file:** `gedit ~/.bashrc export TURTLEBOT3_MODEL=burger`<br><br>

**3- At this stage, you need to download the simulation files:** <br>
`cd ~/catkin_ws/src/ git clone https://github.com/ROBOTIS-GIT/turtlebot3_simulations.git cd ~/catkin_ws && catkin_make . To launch the virtual robot using Gazebo`<br><br>

**4- Now you're good to go with it, but remember that you need to launch TurtleBot3 in an empty environment by typing this line:** <br>
`roslaunch turtlebot3_gazebo turtlebot3_empty_world.launch`