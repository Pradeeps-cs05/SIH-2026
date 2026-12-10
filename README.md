# Fog Defender

Safe Route Guidance and Real-Time Mine Vehicle Monitoring

## Problem Statement

Open-pit mining operations frequently suffer from severe low-visibility conditions caused by dense fog, airborne dust, heavy rain, and nighttime operations. Heavy Earth Moving Machinery (HEMM) operators also face blind bends, berms, and occluded Non-Line-of-Sight (NLOS) haul paths where conventional camera-only systems fail. These hazards lead to high collision risks, near-miss incidents, equipment damage, and costly operational stoppages. Mine operators and control room teams need a reliable, real-time safety and route-guidance system that maintains situational awareness and prevents collisions regardless of visibility or network conditions.

## Description

Fog Defender is a retrofit-ready, Edge-AI autonomous safety, route-guidance, and real-time fleet monitoring system designed for mining vehicles. Built on ROS 2 Humble and validated in Gazebo simulation, the system fuses complementary multi-sensor data—mmWave Radar, LiDAR, RGB/Thermal cameras, RTK-GNSS, and IMU—directly on the vehicle using edge compute.

The onboard perception pipeline time-synchronizes sensor streams, applies a confidence/uncertainty layer, and calculates real-time Time-to-Collision (TTC) risk scores to deliver clear visual and audible operator alerts (`SAFE`, `CAUTION`, `SLOW`, `STOP`) via an in-cabin HMI. To solve blind-curve and NLOS hazards, Fog Defender uses a multi-tier communication network—V2V (LoRa), V2I (Wi-Fi and UWB Anchor Points at curves and corners), and V2B (Gateway)—to share hazard states with nearby vehicles and stream live fleet telemetry to a centralized Base Station Digital Twin for dynamic safe-route planning.

## Key Features

* **Adaptive Multi-Sensor Perception:** Fuses mmWave Radar, 3D LiDAR, and RGB/Thermal vision to reliably detect vehicles, obstacles, and road conditions through dense fog, dust, and low visibility.

* **Confidence-Gated TTC Risk Scoring & HMI Alerts:** Computes Time-to-Collision (TTC) with sensor confidence weighting to trigger prioritized visual and audible warnings (`SAFE`, `CAUTION`, `SLOW`, `STOP`) on the driver's display.

* **Non-Line-of-Sight (NLOS) Hazard Relay (V2V & V2I):** Broadcasts detected hazards between vehicles via LoRa and through roadside UWB/Wi-Fi anchor points at blind curves and berms before vehicles reach critical distances.

* **Safe Route Planning & Collaborative SLAM Mapping:** Continuously updates shared mine maps and risk costmaps across multiple vehicles to guide operators along low-risk haul paths around damaged roads and hazards.

* **Base Station Digital Twin & Central Monitoring:** Tracks live vehicle positions, fleet status, and mine-wide hazard alerts in real time at the control room.

* **Retrofit-Ready & Network-Resilient Edge AI:** Installs onto existing HEMM fleets and maintains full local collision-avoidance safety even during GPS or central network outages.

## Technologies Used

* **Robotics & Autonomy Framework:** ROS 2 Humble, SLAM, Risk Costmaps, Sensor Fusion

* **Programming & Edge AI:** Python, C++, Computer Vision (Fog Enhancement & Object Detection)

* **Communication & Anchor Network:** LoRa (V2V), Wi-Fi (V2I), UWB (Vehicle-to-Anchor), RSU & Gateway (V2B)

* **Hardware & Sensors:** Raspberry Pi 5, ESP32-S3-DevKitC-1, NANORADAR SR73 (mmWave Radar), Luxonis OAK-D Lite, YDLIDAR X4 Pro, Thermal Camera, REYAX RYS3520 (RTK-GNSS), IMU

## Tools Used

* **Simulation & Visualization:** Gazebo, RViz2

* **IDE & Code Editors:** Visual Studio Code

* **Version Control:** Git and GitHub

* **Design & Documentation:** Figma, Markdown

## Team Members

| Name | Roll Number | Role | 
| ----- | ----- | ----- | 
| Pradeep S | 7376251MZ136 | Team Lead, Edge AI Perception & TTC Risk Modeling | 
| Sharvaesh Yuvaraj | 7376251EI147 | ROS 2 Navigation, Safe Route Planning & Control | 
| Sanjaykumaar M | 7376251MZ148 | V2V/V2I Communication (LoRa/UWB) & Base Station Digital Twin | 
| Danya A | 7376251EI105 | Embedded Hardware, Sensor Fusion & Instrumentation (Radar/LiDAR/ESP32) | 
| Danya K | 7376251EI106 | Hardware Integration, HMI Alert System & Documentation | 
| Logesh S | 7376251MZ128 | SLAM Mapping, Gazebo Simulation & Trajectory Tracking | 

## How to Run

### Prerequisites
* Ubuntu 22.04 LTS
* ROS 2 Humble Hawksbill
* Gazebo & RViz2
* Python 3.10+ and `colcon` build tools

### Setup & Simulation Steps
1. **Clone the repository:**
   ```bash
   git clone https://github.com/Pradeeps-cs05/SIH-2026.git
   cd SIH-2026
   ```

2. **Source ROS 2 Humble and install dependencies:**
   ```bash
   source /opt/ros/humble/setup.bash
   rosdep install --from-paths src --ignore-src -r -y
   ```

3. **Build the ROS 2 workspace:**
   ```bash
   colcon build --symlink-install
   source install/setup.bash
   ```

4. **Launch the Fog Defender Gazebo simulation and RViz2:**
   ```bash
   ros2 launch fog_defender_sim mine_simulation.launch.py
   ```

5. **Monitor telemetry and alerts:**
   * Use **RViz2** to view live LiDAR/Radar obstacle detection, SLAM mapping, and risk costmaps.
   * Use the HMI / Control Room dashboard to track vehicle status and TTC collision warnings.

*(Note: Hardware deployment instructions for Raspberry Pi 5 and ESP32-S3 nodes will be added in the next development phase.)*