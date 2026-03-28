# Autonomous PX4 Drone - ROS 2 Integration

This project implements autonomous drone control using the PX4 autopilot and ROS 2. It enables full offboard control for arming, takeoff, stable hover, and landing sequences, integrated within a Gazebo simulation environment.  

## Key Features
- Communication via Micro XRCE-DDS Agent. 
- Autonomous takeoff and ascent to a target altitude. 
- Flight stabilization in Offboard mode using Trajectory Setpoints. 
- Automatic landing procedure after mission completion. 
- Full simulation in Gazebo integrated with Docker.  

## Project Status: Completed
- [x] ROS 2 (Humble) and PX4 (v1.16.0) integration.
- [x] Autonomous control node implementation in Python.
- [x] Reliable communication via Micro XRCE-DDS Agent.
- [x] Dockerized simulation environment for easy deployment.
- [x] Successful autonomous mission execution in SITL.  

## Components & Software 
- **Autopilot:** PX4 Autopilot. 
- **Onboard Computer:** Support for Raspberry Pi / Jetson Nano. 
- **Software:** ROS 2, Python 3, Micro XRCE-DDS, Gazebo. 

## Project Structure
```text
autonomic_px4_drone/
├── drone_sim/               # Core simulation and ROS 2 workspace
│   ├── ws/                  # ROS 2 Workspace
│   │   └── src/
│   │       └── dron_nav_pkg/ # Main autonomous navigation package
│   ├── build_px4.sh         # Installs PX4-Autopilot and setup environment
│   ├── build_ros_ws.sh      # Sets up and builds the ROS 2 workspace
│   ├── run_node_sim.sh      # Main execution script (SITL + Agent + Node)
│   ├── Dockerfile           # Docker container definition
│   └── docker-compose.yml   # Docker Compose orchestration
├── media/                   # Project photos and flight recordings
│   ├── ad_zdjecie.jpg       # Physical drone photo
│   ├── ad_lot_autonomiczny.mp4 # Autonomous flight video
│   ├── ad_lot_manualny.mp4     # Manual flight test
│   └── ad_symulacja_vid.mp4    # Simulation recording
└── LICENSE                  # Project license
```

## Dependencies & Requirements
- **OS:** Ubuntu 22.04 LTS (recommended) or Docker.
- **Framework:** ROS 2 Humble.
- **Autopilot:** PX4-Autopilot (v1.16.0).
- **Other:** Micro XRCE-DDS Agent, Gazebo.  

- `drone_sim/`: Core simulation environment and ROS 2 workspace. 
- `ws/`: ROS 2 workspace containing `dron_nav_pkg` (main autonomous navigation logic). 
- `build_px4.sh`: Installs PX4-Autopilot v1.16.0 and required dependencies. 
- `build_ros_ws.sh`: Sets up the ROS 2 workspace, including `px4_msgs` and `px4_ros_com`. 
- `run_node_sim.sh`: Orchestrates the simulation, Micro XRCE-DDS Agent, and autonomous control node. 

## Architecture
The system follows a distributed architecture designed for low-latency control and high-level autonomy:
- **PX4 Autopilot (FMU):** Handles low-level flight stabilization, sensor fusion (EKF2), and motor PWM. It runs the `micro_xrce_dds_client` to expose internal uORB topics.
- **Micro XRCE-DDS Agent:** Acts as a bridge between the PX4 Client and the ROS 2 network, translating uORB messages into ROS 2 topics.
- **Companion Computer (ROS 2 Node):** Runs the `dron_nav_pkg`. This node subscribes to `VehicleLocalPosition` and `VehicleStatus` while publishing `TrajectorySetpoint` and `OffboardControlMode` messages.
- **Offboard Mode Logic:** The control node uses a state-machine (INIT -> ASCEND -> HOVER -> LAND) to orchestrate the flight. It requires a constant heartbeat (>= 2Hz) of `OffboardControlMode` messages to maintain the Offboard state.

## Build & Run Instructions

### 1. Simulation (SITL)
Ideal for testing logic without hardware risks.
1. **Setup Environment:**
   ```bash
   cd drone_sim
   ./build_px4.sh
   ./build_ros_ws.sh
   ```
2. **Run Simulation:**
   ```bash
   ./run_node_sim.sh
   ```

### 2. Docker Execution
Ensure you have Docker and Docker Compose installed.
1. **Build the image:**
   ```bash
   cd drone_sim
   docker compose build
   ```
2. **Run the container:**
   ```bash
   # Enable X11 for Gazebo GUI
   xhost +local:docker
   docker compose up
   ```

### 3. Real Hardware (Pixhawk + Companion)
For deployment on a physical drone (e.g., Raspberry Pi 4 connected to Pixhawk 6C).
1. **PX4 Side:**
   - Flash PX4 v1.16.0+ onto the Pixhawk.
   - Set `UXRCE_DDS_CFG` to the correct serial port (e.g., TELEM2).
   - Set `COM_RC_IN_MODE` to "Joystick/No RC Check" if flying fully autonomously.
2. **Companion Computer Side:**
   - Install ROS 2 Humble.
   - Build the `ws` workspace: `colcon build`.
   - Start the Agent: `MicroXRCEAgent serial --dev /dev/ttyAMA0 -b 921600`.
   - Run the Control Node: `ros2 run dron_nav_pkg dron_nav_pkg`.

## Multimedia

### Physical Drone
![PX4 Drone](media/ad_zdjecie.jpg)

### Recordings
- [Autonomous Mission Performance](media/ad_lot_autonomiczny.mp4)
- [Manual Flight Test](media/ad_lot_manualny.mp4)
- [Gazebo SITL Simulation](media/ad_symulacja_vid.mp4)

## CAD & PCB Designs
All mechanical parts (CAD) and electronic circuits (PCB) are available in the dedicated repository:
[electronics_robotics_designs](https://github.com/Krzysiek-Mistrz/electronics_robotics_designs.git)

---
Developed by Krzychu @ 2026.
