# Embodied Drone Agent Benchmark for Robust Visual Inspection

## Research Question

How does visual distribution shift affect a closed-loop embodied drone agent’s ability to inspect, navigate, and recover during autonomous missions?

## Project Goal

This project builds a simulated autonomous drone inspection stack using ROS2, PX4, and Gazebo. The drone will follow inspection waypoints, process camera input, detect inspection targets, and evaluate performance under degraded visual conditions such as blur, low light, noise, and dropped frames.

## Current Status

- [x] ROS2 Humble installed in WSL
- [x] ROS2 talker/listener communication verified
- [x] GitHub SSH setup completed from WSL
- [x] VS Code Remote WSL connected to project folder
- [x] PX4 SITL installed
- [x] Gazebo simulation running
- [x] Simulated drone takeoff/landing
- [ ] Basic waypoint mission
- [ ] Position logging
- [ ] First result plot

## Planned System Architecture

Camera / pose data  
→ perception node  
→ mission planner  
→ PX4 offboard control  
→ simulated drone  
→ logging and evaluation

## Planned Metrics

- Mission success rate
- Waypoint error
- Path length
- Detection rate
- Detection confidence
- Recovery time
- Failure mode type

## Planned Failure Modes

- Visual degradation causes missed detection
- Dropped frames delay reaction
- Low light reduces detection confidence
- Waypoint tracking failure
- Obstacle avoidance failure
