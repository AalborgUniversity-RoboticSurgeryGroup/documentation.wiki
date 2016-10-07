# Getting Started Using the Surgery Lab
This is a guide to get you started using the Robotic Surgery Lab. We aim to keep the entry bar quite low, so have no fear and just follow this tutorial.

## da Vinci Surgical Robot
The main piece of equipment in the lab is our [Intuitive Surgical ®](http://www.intuitivesurgical.com/) da Vinci surgery system. We have developed a custom interface to the robot to allow us to control it via ROS. Check the da Vinci architecture page for details.

You can use your own laptop with ROS to connect to the robot, or you can get a login to the surgery server. The advantage of this is that the server is directly connected to the robot and thus experiences less network delay. 

No matter whether you use the server or your laptop, the first thing to do is to get the ROS software installed. Next, we will verify that the installation works, and lastly, we will discuss where to go then and how you can contribute to the code base.

### Installing the basic software
All our code is hosted here on GitHub, so the first step is to clone the repositories that you will need into a catkin workspace on your computer. We assume that you are using an [Ubuntu](http://www.ubuntu.com) Linux installation (We use Ubuntu 16.04), and that you have managed to install ROS on it (We use ROS Kinetic). If not, check out the [installation guide](http://wiki.ros.org/indigo/Installation/Ubuntu) from ROS.

Make sure that you have made yourself a catkin workspace for the code. Check [this guide](http://wiki.ros.org/catkin/Tutorials/create_a_workspace) out for details.

The three basic packages that you will need are:
+ [davinci_bringup](https://github.com/AalborgUniversity-RoboticSurgeryGroup/davinci_bringup)
+ [davinci_driver](https://github.com/AalborgUniversity-RoboticSurgeryGroup/davinci_driver), and possibly
+ [davinci_description](https://github.com/AalborgUniversity-RoboticSurgeryGroup/davinci_description)

If you use the `wstool` to manage source repositories, download this .rosinstall file into your `src` folder by running this command (while located in `src`):

    $ wget https://raw.githubusercontent.com/AalborgUniversity-RoboticSurgeryGroup/documentation/master/getting_started/.rosinstall

and then 

    $ wstool update

Alternatively:

    $ git clone https://github.com/AalborgUniversity-RoboticSurgeryGroup/davinci_bringup.git
    $ git clone https://github.com/AalborgUniversity-RoboticSurgeryGroup/davinci_driver.git
    $ git clone https://github.com/AalborgUniversity-RoboticSurgeryGroup/davinci_description.git

Install ROS dependencies:

    $ rosdep install davinci_driver

That is it! Now you have the source code. Next, make the code. In the root of the workspace, run:

    $ catkin_make

### Verifying Installation
Now that we have the code downloaded and built, let us see it work.

First, remember to source the setup file for your workspace:

    $ source <workspace>/devel/setup.bash

The `davinci_bringup` package is the entry point for starting most sessions. It holds almost nothing more than launch scrips that will launch the right nodes in the right configuration. The `driver.launch` script will launch the davinci driver and the position controllers.

    $ roslaunch davinci_bringup driver.launch

Nothing exciting should happen other than you should now have a connection to the da Vinci. If the robot is not online, you should see an output looking like this:

    [ INFO] [1424098059.320986632]: User input ip adress for Davinci robot at 172.26.12.32, port 41229
    [ INFO] [1424098059.321443239]: Connecting to Davinci Robot...
    [INFO] [WallTime: 1424098059.971972] Controller Spawner: Waiting for service controller_manager/load_controller
    [INFO] [WallTime: 1424098059.975210] Controller Spawner: Waiting for service controller_manager/load_controller

Have a look at the nodes running:

    $ rosnode list

There is no control running, but you will get the state of the robot. Visualize it by running:

    $ roslaunch davinci_description visualize_in_rviz.launch

You should now see a 3D model of the robot mimicking the state of the physical robot.

If you do not have a connection to the robot you can try:

    $ roslaunch davinci_description demo.launch

This will show you the robot, and give you a GUI to manipulate the pose of the robot.

### What do I do now?
The next thing to do is to make the robot move, this is done by starting controllers. The `davinci_driver` supports `ros_control`. More on this later.

### How do I contribute?
Start by getting yourself a GitHub user and actively use this service for holding your code. Get write access by contacting one of the admins of _AalborgUniversity-RoboticSurgeryGroup_
