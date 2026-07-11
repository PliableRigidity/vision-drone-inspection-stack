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
