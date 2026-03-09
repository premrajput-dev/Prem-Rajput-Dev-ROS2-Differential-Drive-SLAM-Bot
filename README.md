# ROS2 Differential Drive SLAM Bot

A comprehensive autonomous mobile robot platform featuring real-time SLAM (Simultaneous Localization and Mapping), autonomous navigation, and LiDAR-based obstacle detection. Built with ROS2 (Humble), Nav2, and Cartographer.

![Status](https://img.shields.io/badge/Status-Active%20Development-green)
![ROS2](https://img.shields.io/badge/ROS2-Humble-blue)
![Python](https://img.shields.io/badge/Python-3.10+-blue)
![License](https://img.shields.io/badge/License-MIT-green)

## 📋 Table of Contents

- [Features](#features)
- [System Architecture](#system-architecture)
- [Hardware Requirements](#hardware-requirements)
- [Software Requirements](#software-requirements)
- [Quick Start](#quick-start)
- [Installation](#installation)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [Configuration](#configuration)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [License](#license)

## ✨ Features

- **Real-time SLAM**: LiDAR-based mapping with loop closure detection
- **Autonomous Navigation**: Full Nav2 stack with path planning and obstacle avoidance
- **Differential Drive Control**: Low-level motor control with encoder feedback
- **Odometry Integration**: Wheel encoder-based localization
- **RViz2 Visualization**: Real-time monitoring and debugging
- **Modular Architecture**: Easy to extend and customize
- **Multi-threaded**: Efficient ROS2 executor with lock-free communication
- **Simulation Ready**: Gazebo integration for testing

## 🏗️ System Architecture

```
┌─────────────────────────────────────────┐
│       Visualization Layer (RViz2)       │
├─────────────────────────────────────────┤
│   Navigation (Nav2) | SLAM (Cartographer)
├─────────────────────────────────────────┤
│  Motor Control  │  Odometry  │  LiDAR   │
├─────────────────────────────────────────┤
│  Hardware Layer (Motors, Encoders, Sensors)
└─────────────────────────────────────────┘
```

### Node Communication Flow

| Topic | Type | Description |
|-------|------|-------------|
| `/scan` | LaserScan | LiDAR point cloud data |
| `/cmd_vel` | Twist | Velocity commands to motors |
| `/odom` | Odometry | Wheel encoder odometry |
| `/tf` | TransformStamped | Robot frame transformations |
| `/map` | OccupancyGrid | Generated occupancy map |
| `/amcl_pose` | PoseWithCovarianceStamped | Localized robot pose |

## 🛠️ Hardware Requirements

### Bill of Materials

| Component | Specification | Qty |
|-----------|---------------|-----|
| Robot Chassis | 2-wheel differential or 4-wheel skid-steer | 1x |
| DC Motors | 250-500 RPM geared with encoders | 2x |
| Motor Driver | L298N H-bridge PWM controller | 1x |
| LiDAR Sensor | RPLIDAR A2/A3 or YDLiDAR 360° | 1x |
| IMU Module | MPU6050 or BNO055 | 1x |
| Single-Board Computer | Raspberry Pi 4 (4GB+) or Jetson Nano | 1x |
| Power Supply | 5V/2A (SBC), 12V/10A (motors) | 1x |
| Battery Pack | 12V LiPo or lead-acid with BMS | 1x |
| Microcontroller | Arduino Uno or STM32 | 1x |
| USB Hub | Multi-port powered hub | 1x |

### Sensor Specifications

- **LiDAR**: 360° FOV, 6-12m range, 5-10 Hz scan rate
- **Encoders**: 20 pulses/revolution minimum
- **Motor RPM**: 250-500 at rated voltage
- **Track Width**: 150-200mm (distance between wheels)
- **Wheel Diameter**: 100-150mm

## 💻 Software Requirements

- **OS**: Ubuntu 22.04 LTS
- **ROS2**: Humble (or newer)
- **Python**: 3.10+
- **Build Tool**: colcon
- **SLAM Library**: Cartographer or SLAM Toolbox
- **Navigation**: Nav2

## 🚀 Quick Start

### Prerequisites

```bash
# Install ROS2 Humble
curl -sSL https://raw.githubusercontent.com/ros/ros.org/master/ros.key | sudo apt-key add -
sudo apt-get update
sudo apt-get install ros-humble-desktop

# Source ROS2
source /opt/ros/humble/setup.bash
```

### Basic Setup

```bash
# Clone repository
git clone https://github.com/yourusername/robot_slam_ws.git
cd robot_slam_ws

# Install dependencies
rosdep install --from-paths src --ignore-src -y

# Build workspace
colcon build

# Source installation
source install/setup.bash
```

### Launch Robot

```bash
# Start all components (hardware, SLAM, navigation, RViz2)
ros2 launch robot_bringup robot.launch.py

# Or launch individual components:
# Hardware only
ros2 launch robot_hardware hardware.launch.py

# SLAM only
ros2 launch robot_slam cartographer.launch.py

# Navigation only
ros2 launch robot_navigation navigation.launch.py
```

## 📦 Installation

### Step 1: Install ROS2 Humble

```bash
# Set locale
locale-gen en_US en_US.UTF-8
update-locale LANG=en_US.UTF-8

# Setup ROS2 repository
apt-get update && apt-get install curl gnupg lsb-release
curl -sSL https://raw.githubusercontent.com/ros/ros.org/master/ros.key | sudo apt-key add -
sudo add-apt-repository "deb [arch=$(dpkg --print-architecture)] http://packages.ros.org/ros2/ubuntu focal main"

# Install ROS2
apt-get update
apt-get install -y ros-humble-desktop

# Install build tools
apt-get install -y python3-colcon-common-extensions python3-rosdep
rosdep init && rosdep update
```

### Step 2: Create Workspace

```bash
mkdir -p ~/robot_slam_ws/src
cd ~/robot_slam_ws
```

### Step 3: Clone Packages

```bash
cd ~/robot_slam_ws/src

# SLAM packages
git clone https://github.com/cartographer-project/cartographer_ros.git
git clone https://github.com/SteveMacenski/slam_toolbox.git

# Navigation
git clone https://github.com/ros-planning/navigation2.git

# Your custom packages
git clone https://github.com/yourusername/robot_slam_ws.git .
```

### Step 4: Install Dependencies

```bash
cd ~/robot_slam_ws
rosdep install --from-paths src --ignore-src -y
```

### Step 5: Build

```bash
cd ~/robot_slam_ws
colcon build --symlink-install
source install/setup.bash
```

## 💡 Usage

### Mapping Mode (SLAM)

```bash
# Launch SLAM
ros2 launch robot_slam cartographer.launch.py

# Teleoperate robot to explore
ros2 run teleop_twist_keyboard teleop_twist_keyboard

# Save map when done
ros2 run nav2_map_server map_saver_cli -f ~/my_map
```

### Navigation Mode

```bash
# Load existing map
ros2 launch robot_navigation navigation.launch.py map:=./maps/my_map.yaml

# Send navigation goal (via RViz2 or CLI)
ros2 action send_goal /navigate_to_pose nav2_msgs/action/NavigateToPose \
  "{goal: {pose: {pose: {position: {x: 2.0, y: 1.0, z: 0.0}}}}}"
```

### Teleoperation

```bash
# Keyboard control
ros2 run teleop_twist_keyboard teleop_twist_keyboard

# Joystick control (if available)
ros2 launch teleop_twist_joy teleop.launch.py
```

## 📁 Project Structure

```
robot_slam_ws/
├── src/
│   ├── robot_description/
│   │   ├── urdf/
│   │   │   ├── robot.urdf.xacro
│   │   │   └── macros.xacro
│   │   ├── meshes/
│   │   ├── launch/
│   │   │   └── display.launch.py
│   │   ├── config/
│   │   │   └── rviz.rviz
│   │   ├── CMakeLists.txt
│   │   └── package.xml
│   │
│   ├── robot_hardware/
│   │   ├── src/
│   │   │   ├── motor_controller.py
│   │   │   ├── encoder_reader.py
│   │   │   ├── sensor_aggregator.py
│   │   │   └── imu_publisher.py
│   │   ├── launch/
│   │   │   └── hardware.launch.py
│   │   ├── config/
│   │   │   └── hardware_params.yaml
│   │   ├── CMakeLists.txt
│   │   └── package.xml
│   │
│   ├── robot_slam/
│   │   ├── launch/
│   │   │   ├── cartographer.launch.py
│   │   │   └── slam_toolbox.launch.py
│   │   ├── config/
│   │   │   ├── cartographer.lua
│   │   │   └── slam_params.yaml
│   │   ├── CMakeLists.txt
│   │   └── package.xml
│   │
│   ├── robot_navigation/
│   │   ├── config/
│   │   │   ├── nav2_params.yaml
│   │   │   ├── bt_navigator.xml
│   │   │   └── costmap_filters.yaml
│   │   ├── launch/
│   │   │   └── navigation.launch.py
│   │   ├── CMakeLists.txt
│   │   └── package.xml
│   │
│   └── robot_bringup/
│       ├── launch/
│       │   ├── robot.launch.py
│       │   └── teleop.launch.py
│       ├── config/
│       │   ├── rviz_config.rviz
│       │   └── bringup_params.yaml
│       ├── CMakeLists.txt
│       └── package.xml
│
├── docs/
│   ├── INSTALLATION.md
│   ├── HARDWARE_SETUP.md
│   ├── SOFTWARE_CONFIGURATION.md
│   ├── TROUBLESHOOTING.md
│   ├── FIELD_TESTING.md
│   └── API_REFERENCE.md
│
├── scripts/
│   ├── calibrate_encoders.py
│   ├── calibrate_motors.py
│   ├── test_hardware.py
│   └── record_bag.sh
│
├── tests/
│   ├── test_motor_control.py
│   ├── test_odometry.py
│   └── test_slam.py
│
├── .github/
│   ├── workflows/
│   │   ├── build.yml
│   │   └── tests.yml
│   └── ISSUE_TEMPLATE.md
│
├── .gitignore
├── README.md
├── CONTRIBUTING.md
├── LICENSE
└── setup.py
```

## ⚙️ Configuration

### Motor Control Parameters

Edit `robot_hardware/config/hardware_params.yaml`:

```yaml
motor_controller:
  left_motor_pin: 17
  right_motor_pin: 27
  pwm_frequency: 100  # Hz
  max_rpm: 250
  wheel_radius: 0.05  # meters
  track_width: 0.15   # meters
  encoder_resolution: 20  # pulses per revolution
  max_linear_velocity: 0.5  # m/s
  max_angular_velocity: 1.0  # rad/s
```

### SLAM Parameters

Edit `robot_slam/config/cartographer.lua` for Cartographer tuning:

```lua
TRAJECTORY_BUILDER_2D.submaps.num_range_data = 90
TRAJECTORY_BUILDER_2D.min_range = 0.12
TRAJECTORY_BUILDER_2D.max_range = 8.0
TRAJECTORY_BUILDER_2D.use_online_correlative_scan_matching = true
MAP_BUILDER.num_background_threads = 4
```

### Navigation Parameters

Edit `robot_navigation/config/nav2_params.yaml` for Nav2 tuning.

## 🐛 Troubleshooting

### Robot Drifts During SLAM

- Verify encoder calibration
- Check wheel surfaces for debris or slippage
- Reduce linear velocity to 0.2-0.3 m/s
- Inspect tire condition

### Map Quality Issues

- Increase LiDAR scan frequency (10-15 Hz)
- Slow down robot movement
- Avoid reflective surfaces (mirrors, glass)
- Check LiDAR mounting alignment

### Navigation Not Working

- Verify map file exists and is loadable
- Check `/map` topic publishing
- Ensure `/tf` transforms are valid
- Review Nav2 parameters for your platform

### High CPU Usage

- Reduce SLAM resolution
- Decrease controller update frequency
- Lower costmap resolution
- Enable hardware acceleration if available

See [TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md) for detailed solutions.

## 📊 Testing

### Run Unit Tests

```bash
colcon test
```

### Hardware Testing

```bash
# Test motor control
ros2 run robot_hardware motor_controller.py

# Test encoders
ros2 run robot_hardware encoder_reader.py

# Test LiDAR
ros2 topic echo /scan
```

### Record and Playback

```bash
# Record rosbag
ros2 bag record -a -o my_recording

# Playback
ros2 bag play my_recording
```

## 🔄 Contributing

Contributions are welcome! Please:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## 🎬 Demo & Videos

### Getting Started Videos
- **[Installation Tutorial](https://youtube.com/example)** - Step-by-step setup guide
- **[Hardware Assembly](https://youtube.com/example)** - Building your robot
- **[SLAM Mapping](https://youtube.com/example)** - Real-time mapping demonstration
- **[Autonomous Navigation](https://youtube.com/example)** - Robot navigating autonomously

### Example Use Cases
- Warehouse mapping and inventory
- Indoor floor cleaning
- Research platform development
- Educational robotics projects
- Industrial inspection

## 🔑 Key Components Explained

### Motor Controller Node
Handles differential drive kinematics and PWM control:
- Subscribes to `/cmd_vel` (velocity commands)
- Implements inverse kinematics for wheel velocities
- Controls motor direction and speed via GPIO PWM
- **File**: `src/robot_hardware/src/motor_controller.py`

### Encoder Reader Node
Computes odometry from wheel encoder pulses:
- Publishes `/odom` (odometry data)
- Broadcasts `/tf` (coordinate transforms)
- Uses forward kinematics for pose estimation
- Thread-safe encoder pulse counting
- **File**: `src/robot_hardware/src/encoder_reader.py`

### Sensor Aggregator Node
Collects sensor data from microcontroller:
- Publishes `/imu/data` (IMU measurements)
- Monitors `/battery_voltage` and `/battery_ok`
- Parses serial protocol from Arduino/STM32
- **File**: `src/robot_hardware/src/sensor_aggregator.py`

### SLAM System (Cartographer)
Real-time mapping and localization:
- 2D laser scan processing
- Loop closure detection and optimization
- Generates `/map` (occupancy grid)
- Broadcasted `/tf` updates for pose refinement
- **Config**: `src/robot_slam/config/cartographer.lua`

### Navigation Stack (Nav2)
Autonomous path planning and control:
- AMCL (Adaptive Monte Carlo Localization)
- Regulated Pure Pursuit controller
- Dynamic Window Approach for obstacle avoidance
- Behavior tree execution
- **Config**: `src/robot_navigation/config/nav2_params.yaml`

## 📊 Performance Metrics

### Expected Performance (After Calibration)

| Metric | Target | Notes |
|--------|--------|-------|
| **Mapping Accuracy** | <5% drift | Over 100m trajectory |
| **Localization Error** | <0.5m | In mapped environment |
| **Navigation Success** | >95% | Obstacle-free paths |
| **CPU Usage** | <80% | Raspberry Pi 4 @ 1.5GHz |
| **Memory Usage** | <1.5GB | Active SLAM + Nav2 |
| **Battery Life** | 2-4 hours | Continuous operation |
| **Max Speed** | 0.5 m/s | 500mm wheel diameter |
| **Turn Radius** | 0.08m | At max angular velocity |

### Benchmarks

**Mapping Quality** (SLAM):
- Resolution: 0.05m per cell
- Update rate: 10 Hz
- Loop closure: 3-5m range
- Processing: ~20% CPU on RPi4

**Navigation Speed**:
- Path planning: 50-100ms
- Control update: 20Hz
- Replanning: Every 30s or on obstacle
- CPU cost: ~30% on RPi4

## 👨‍💻 Developer Guide

### Code Structure & Conventions

#### Python Code Style
- **Format**: PEP 8 compliant
- **Docstrings**: Google-style for all functions
- **Type Hints**: Used throughout
- **Comments**: Explain "why", not "what"

Example:
```python
def differential_drive_kinematics(
    linear_vel: float,
    angular_vel: float,
    track_width: float
) -> Tuple[float, float]:
    """
    Compute wheel velocities from body velocities.
    
    Implements standard differential drive kinematics
    using the unicycle model.
    
    Args:
        linear_vel: Forward velocity (m/s)
        angular_vel: Rotation rate (rad/s)
        track_width: Distance between wheels (m)
    
    Returns:
        Tuple of (left_wheel_vel, right_wheel_vel) in m/s
    """
```

#### ROS2 Best Practices
- **Node Names**: snake_case (e.g., `motor_controller`)
- **Topics**: lowercase with underscores (e.g., `/cmd_vel`)
- **Parameters**: lowercase hierarchical (e.g., `motor_controller.left_motor_pin`)
- **Frame IDs**: lowercase (e.g., `base_link`, `odom`)

### Extending the Project

#### Adding a New Sensor

1. **Create sensor driver** in `robot_hardware/src/`:
   ```python
   class LidarDriver(Node):
       def __init__(self):
           super().__init__('lidar_driver')
           self.scan_pub = self.create_publisher(LaserScan, '/scan', 10)
   ```

2. **Add launch configuration** in `robot_hardware/launch/hardware.launch.py`:
   ```python
   Node(
       package='robot_hardware',
       executable='lidar_driver.py',
       name='lidar_driver',
   )
   ```

3. **Update parameters** in `robot_hardware/config/hardware_params.yaml`

4. **Test independently**:
   ```bash
   ros2 run robot_hardware lidar_driver.py
   ros2 topic echo /scan
   ```

#### Tuning SLAM for Different Environments

**For Large Indoor Spaces**:
```lua
TRAJECTORY_BUILDER_2D.submaps.num_range_data = 120
TRAJECTORY_BUILDER_2D.max_range = 12.0
POSE_GRAPH.constraint_builder.sampling_ratio = 0.2
```

**For Dense Environments**:
```lua
TRAJECTORY_BUILDER_2D.submaps.num_range_data = 60
TRAJECTORY_BUILDER_2D.use_online_correlative_scan_matching = true
POSE_GRAPH.optimize_every_n_nodes = 120
```

**For Fast Exploration**:
```lua
TRAJECTORY_BUILDER_2D.motion_filter.max_distance_meters = 0.5
TRAJECTORY_BUILDER_2D.motion_filter.max_time_seconds = 10.0
```

#### Customizing Navigation Behavior

Edit `robot_navigation/config/nav2_params.yaml`:

```yaml
# Change speed limits
controller_server:
  FollowPath:
    desired_linear_vel: 0.3  # Reduce to 30cm/s
    max_angular_vel: 1.2

# Improve obstacle avoidance
local_costmap:
  inflation_layer:
    inflation_radius: 0.7    # Increase buffer around obstacles
```

### Testing Your Code

#### Unit Test Example
```python
# tests/test_motor_control.py
import unittest
from robot_hardware.motor_controller import differential_drive_kinematics

class TestMotorControl(unittest.TestCase):
    def test_forward_motion(self):
        left, right = differential_drive_kinematics(0.5, 0.0, 0.15)
        self.assertAlmostEqual(left, 0.5)
        self.assertAlmostEqual(right, 0.5)
    
    def test_rotation(self):
        left, right = differential_drive_kinematics(0.0, 1.0, 0.15)
        self.assertAlmostEqual(left, -0.075)
        self.assertAlmostEqual(right, 0.075)
```

#### Running Tests
```bash
colcon test --packages-select robot_hardware
```

### Debugging Tips

**Visualize Node Graph**:
```bash
ros2 run rqt_graph rqt_graph
```

**Monitor Topics in Real-time**:
```bash
ros2 topic echo /cmd_vel
ros2 topic hz /scan          # Check frequency
ros2 topic bw /scan          # Check bandwidth
```

**Record and Playback Data**:
```bash
ros2 bag record -a -o my_session
ros2 bag play my_session     # Replay for offline debugging
```

**View Transform Tree**:
```bash
ros2 run tf2_tools view_frames
```

## 📚 Documentation

- [Installation Guide](docs/INSTALLATION.md)
- [Hardware Setup](docs/HARDWARE_SETUP.md)
- [Software Configuration](docs/SOFTWARE_CONFIGURATION.md)
- [Troubleshooting Guide](docs/TROUBLESHOOTING.md)
- [Field Testing Protocol](docs/FIELD_TESTING.md)
- [API Reference](docs/API_REFERENCE.md)

## 🔗 Resources

- [ROS2 Documentation](https://docs.ros.org/en/humble/)
- [Nav2 Documentation](https://navigation.ros.org/)
- [Cartographer Documentation](https://google-cartographer-ros.readthedocs.io/)
- [SLAM Toolbox](https://github.com/SteveMacenski/slam_toolbox)
- [ROS Discourse](https://discourse.ros.org/)

## ❓ Frequently Asked Questions

### Q: Can I use this on a different single-board computer?
**A:** Yes! This code is compatible with any SBC that runs Ubuntu 22.04 and ROS2 Humble. However, you may need to:
- Adjust GPIO pin numbers for your hardware
- Update motor/encoder parameters
- Modify power supply specifications
- Test performance (may be slower on weaker SBCs)

### Q: What if my encoders have different resolution?
**A:** Update the `counts_per_revolution` parameter:
```yaml
encoder_reader:
  counts_per_revolution: 30  # Change from default 20
```
Run the calibration script to verify accuracy:
```bash
python3 scripts/calibrate_encoders.py
```

### Q: How do I improve SLAM mapping quality?
**A:** Try these adjustments in `cartographer.lua`:
1. **Slower motion**: Reduces blur in scans
   ```lua
   TRAJECTORY_BUILDER_2D.motion_filter.max_distance_meters = 0.1
   ```
2. **Better scans**: Increase submap data
   ```lua
   TRAJECTORY_BUILDER_2D.submaps.num_range_data = 120
   ```
3. **Optimize often**: Better loop closures
   ```lua
   POSE_GRAPH.optimize_every_n_nodes = 60
   ```

### Q: Can I add a camera for visual odometry?
**A:** Yes! You would need to:
1. Create a new camera driver node
2. Integrate with VO library (e.g., OpenVINS)
3. Fuse with wheel odometry using EKF
4. Create a `camera_link` in URDF
See `docs/SOFTWARE_CONFIGURATION.md` for details.

### Q: How much weight can the robot carry?
**A:** Depends on your motors. General formula:
- **Payload capacity** = (Motor stall torque × Wheel radius) / Track width / 2
- For 250 RPM motors: ~2-3 kg additional payload
- Test with your specific setup

### Q: Is this suitable for outdoor use?
**A:** Not in current form. For outdoor operation, add:
- Weatherproofing (IP65+ rated enclosure)
- Upgraded LiDAR (works in sunlight)
- Robust wheels (terrain-appropriate)
- GPS for loop closure verification
- More powerful motors for terrain

### Q: How do I run this in simulation?
**A:** Use Gazebo:
```bash
# Install Gazebo
sudo apt-get install ros-humble-gazebo-ros

# Launch simulation
ros2 launch robot_bringup robot.launch.py use_sim_time:=true
```
See `docs/SOFTWARE_CONFIGURATION.md` for full Gazebo setup.

### Q: Can I use a different SLAM algorithm?
**A:** Yes! SLAM Toolbox is included:
```bash
ros2 launch robot_slam slam_toolbox.launch.py
```
You can also integrate others (ORB-SLAM2, ICP-based, etc.)

### Q: What's the maximum speed of the robot?
**A:** Determined by:
- **Motor RPM**: 250 RPM (adjustable)
- **Wheel diameter**: 100mm
- **Max linear speed** = (RPM × π × diameter) / 60 / 1000 ≈ 0.5 m/s
- You can increase by using higher RPM motors or larger wheels

### Q: How do I test before deploying?
**A:** Use the testing scripts:
```bash
# Test motor control
python3 scripts/test_hardware.py

# Calibrate encoders
python3 scripts/calibrate_encoders.py

# Record rosbag for offline analysis
bash scripts/record_bag.sh my_test_run
```

### Q: What's the battery runtime?
**A:** Approximately:
- **5Ah LiPo @ 12V** = 60Wh total
- **Average power draw** ≈ 20W (mapping) to 40W (navigation)
- **Runtime** = 60Wh ÷ 30W = 2 hours typical
- Can be extended with larger battery or optimization

### Q: How do I update ROS2 or packages?
**A:** 
```bash
# Update ROS2
sudo apt-get update
sudo apt-get upgrade ros-humble*

# Update your workspace
cd ~/robot_slam_ws
git pull origin main
rosdep install --from-paths src --ignore-src -y
colcon build
```

### Q: Is there a way to monitor performance?
**A:** Yes, use ROS2 monitoring tools:
```bash
# CPU and memory usage
ros2 topic list  # See all topics and their frequency

# Use rqt_plot to visualize
ros2 run rqt_plot rqt_plot

# Monitor node status
ros2 node list
ros2 node info /motor_controller
```

### Q: Can I contribute to this project?
**A:** Absolutely! See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines. We welcome:
- Bug reports and fixes
- Feature additions
- Documentation improvements
- Hardware optimizations
- Test cases

## 📝 License

This project is licensed under the MIT License - see [LICENSE](LICENSE) file for details.

## 🤝 Acknowledgments

- Google Cartographer team for SLAM library
- Open Robotics for ROS2 and Nav2
- Community contributions and feedback

## ✉️ Contact

For questions or support:
- Open an [Issue](https://github.com/yourusername/robot_slam_ws/issues)
- Start a [Discussion](https://github.com/yourusername/robot_slam_ws/discussions)
- Email: your.email@example.com

---

**Last Updated**: 2025-03-09  
**Version**: 1.0.0  
**Maintainer**: Your Name
