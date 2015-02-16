# Working With the da Vinci Server
There is a couple of good reasons to use the server in stead of your own computer to control the da Vinci robot. The server is mounted in the rack with the LabVIEW controllers and connected into the same Ethernet switch, so network delays should be minimal. Furthermore, the video grabbers from the endoscope is plugged into the server, so if you need vision; you need the server. It has a lot of computing power and is dedicated to this sole purpose. Lastly, we will keep the computer up to date but only perform updates on a monthly basis, so sporadic updates will not break your code.

## Connecting to the server
You can connect to the server via SSH from your own laptop if you have been approved to use the server. If you would like to be approved contact Simon. The server is located at _surgery-srv.lab.es.aau.dk_. To connect; in a terminal, run:

    $ ssh surgery-srv.lab.es.aau.dk

### Logging into the server from the server console
If you would like to use the server console, you can use the guest login and ssh into your user from there.

Alternatively, when you ssh into the server from a remote client, a temporary user is created on the server, and you can log into your server from the login screen.

### Your files on the server
When you log into the server, your AFS folder is mounted on your home directory. This way you can edit the files on your own computer and execute them on the server.

## Running stuff on the server
When you launch ROS nodes (or any other process for that matter) on the server through SSH, you will not have an [X server](http://en.wikipedia.org/wiki/X_Window_System) running, meaning that you will not be able to use GUIs like RViz. There are two ways to get a GUI running though. You may run the GUI ROS nodes locally on your personal computer and let this connect to the ROS Master on the server, or you may run an X server locally and simply forward the X.

### Running GUIs locally
When running the GUI ROS nodes locally, you will need to have ROS and the desired programs installed locally on your personal computer. Now in stead of launching a local ROS Master as you usually would (either explicitly by invoking `roscore` or implicitly when launching trough `roslaunch`), you will simply tell your system that the ROS Master is running on a remote computer. You do this by setting the environment variable `ROS_MASTER_URI` to the location of the remote master, which in the case of the da vinci server will normally be:

    $ export ROS_MASTER_URI=http://surgery-srv.lab.es.aau.dk:11311

You can check the variable with:

    $ echo $ROS_MASTER_URI
    http://localhost:11311

In this example, the variable was set to the default location (`localhost`).

Notice that you must specify both the protocol (http) and the port of the ROS Master (11311), and remember to set the variable in every new terminal that you launch.

### Running GUIs remotely
We have not been using the X forwarding on this server, but it should be possible. Check out this [answer](http://unix.stackexchange.com/questions/12755/how-to-forward-x-over-ssh-from-ubuntu-machine) to begin with.

This approach is nice if you do not have the proper software installed locally.