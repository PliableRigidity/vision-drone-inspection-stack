# Project Log

## Checkpoint 0 — ROS2 verification

Date: 11 July 2026

Goal:
Verify that ROS2 nodes can communicate inside WSL.

What I did:
- Sourced ROS2 Humble.
- Ran demo_nodes_cpp talker in one terminal.
- Ran demo_nodes_cpp listener in another terminal.
- Confirmed that listener received messages from talker.

Result:
ROS2 publisher/subscriber communication works.

Notes:
The listener only worked once the talker was kept running in a separate terminal.
The ROS2 daemon caused some confusion, so I used topic checks carefully.

Next:
Set up the project repository structure, then move to PX4 SITL and Gazebo.


## Checkpoint 1 — Basic PX4 flight control

Date: 14 July 2026

Goal:
Verify that the simulated drone can take off and land without using the joystick.

What I did:
- Launched PX4 SITL with the Gazebo X500 model.
- Used the OGRE renderer to avoid the black or laggy Gazebo viewport in WSL.
- Confirmed that QGroundControl connected to PX4 SITL.
- Used the PX4 terminal to send takeoff and landing commands.
- Observed the drone taking off and landing in Gazebo.
- Confirmed that the RadioMaster controller was not required for the test.

Commands used:

```bash
cd ~/PX4-Autopilot
PX4_GZ_SIM_RENDER_ENGINE=ogre make px4_sitl gz_x500

Inside the PX4 shell:

commander takeoff
commander land

Result:
The X500 drone successfully took off and landed using PX4 terminal commands without joystick input.

Notes:
PX4 handled the high-level takeoff and landing commands through the commander module.

The Gazebo OGRE renderer was required because the default rendering mode caused display problems in WSL.

This checkpoint proved that PX4 could control the simulated vehicle before introducing external Python or ROS2 control.

Next:
Create a repeatable external control script using MAVLink or MAVSDK.


## Checkpoint 2 — Scripted MAVLink control

Date: 16 July 2026

Goal:
Create an external script that connects to PX4 SITL and performs an autonomous takeoff, hold and landing sequence.

Planned architecture:

Python script
    ↓
MAVSDK
    ↓
MAVLink over UDP
    ↓
PX4 SITL
    ↓
Gazebo X500

What I investigated:

Learned that MAVLink is the communication protocol used to send commands and telemetry between external software and PX4.
Considered using MAVSDK Python for the first scripted control test.

Identified the standard PX4 SITL MAVSDK connection address:

udp://:14540
Planned a script containing the following sequence:
Connect to PX4 SITL.
Wait for a confirmed connection.
Set the takeoff altitude.
Arm the vehicle.
Take off.
Hold for a fixed duration.
Land.
Print major state transitions and errors.

Result:
Not completed.

Notes:
I decided to move to the PX4–ROS2 communication setup before finishing the MAVSDK takeoff-and-land script.

Stage 2 should be revisited later because it provides a useful standalone test of external MAVLink control without ROS2.

Next:
Complete the PX4 to ROS2 communication bridge and verify that ROS2 can observe PX4 state topics.



## Checkpoint 3 — PX4 to ROS2 communication

Date: 1 August 2026

Goal:
Connect PX4 SITL to ROS2 so that ROS2 can receive vehicle state, position and status information.

Communication architecture:

PX4 uORB messages
        ↓
PX4 uXRCE-DDS client
        ↓ UDP port 8888
Micro XRCE-DDS Agent
        ↓
ROS2 DDS network
        ↓
ROS2 topics and nodes

What I did:

Installed the ROS2 workspace build and dependency tools.
Installed colcon.
Confirmed that rosdep had already been initialized.
Updated the rosdep dependency database.
Added the px4_msgs package to the ROS2 workspace.
Built the ROS2 workspace using colcon.
Sourced the workspace setup file.
Installed and configured the Micro XRCE-DDS Agent.
Started the Micro XRCE-DDS Agent on UDP port 8888.

Workspace location:

~/robotics-portfolio/vision-drone-inspection-stack/ros2_ws

Important commands used:

rosdep update
cd ~/robotics-portfolio/vision-drone-inspection-stack/ros2_ws
source /opt/ros/humble/setup.bash
rosdep install --from-paths src --ignore-src -r -y
colcon build --symlink-install
source install/setup.bash

The command:

source install/setup.bash

loads the packages built inside the project workspace into the current terminal environment. This allows ROS2 to find packages such as px4_msgs.

The DDS Agent was started using:

MicroXRCEAgent udp4 -p 8888

What I learned:

PX4 uses uORB topics internally for vehicle status, position, attitude and control data.
px4_msgs provides ROS2 message definitions corresponding to PX4 messages.
The PX4 uXRCE-DDS client sends selected PX4 messages to the Micro XRCE-DDS Agent.
The agent exposes these messages to the ROS2 DDS network.
/fmu/out/... topics contain messages published by PX4.
/fmu/in/... topics are used to send commands and setpoints into PX4.
Stage 3 only requires observing /fmu/out/... topics. Publishing control commands belongs to Stage 4.

Current result:
The ROS2 workspace, px4_msgs and Micro XRCE-DDS Agent have been installed and built successfully.

The agent is running on UDP port 8888.

Final communication validation is still required.

Validation commands:

ros2 topic list | grep /fmu
ros2 topic echo /fmu/out/vehicle_status
ros2 topic echo /fmu/out/vehicle_local_position

Pass condition:

PX4 SITL connects to the Micro XRCE-DDS Agent.
ROS2 lists PX4 /fmu topics.
Vehicle status can be read through ROS2.
Vehicle local position can be read through ROS2.
Position values change when the simulated drone moves.

Next:
Launch PX4 SITL while the DDS Agent is running, verify the /fmu/out topics, and then create a small ROS2 subscriber node that prints vehicle position.
