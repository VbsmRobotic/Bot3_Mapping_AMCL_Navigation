# TurtleBot3 Mapping, AMCL, and Navigation - Complete Guide

**Author:** Vahid Behtaji  
**Maintainer:** Vahid Behtaji  
**Email:** vahidbehtaji2013@gmail.com  
**Version:** 1.0.0  
**Date:** 2025_01_26  

## Overview
This guide provides a comprehensive, step-by-step process for TurtleBot3 mapping, localization (AMCL), and navigation using ROS2 Humble.

## Prerequisites
- ROS2 Humble installed
- TurtleBot3 packages installed
- Gazebo simulation environment

---

## Part 1: Environment Setup

### 1.1 Set TurtleBot3 Model
```bash
# Add to ~/.bashrc (permanent)
echo 'export TURTLEBOT3_MODEL=waffle' >> ~/.bashrc
source ~/.bashrc

# Or set for current session only
export TURTLEBOT3_MODEL=waffle
```

### 1.2 Verify Installation
```bash
# Check if TurtleBot3 packages are installed
ros2 pkg list | grep turtlebot3
```

---

## Part 2: SLAM Mapping with Cartographer

### 2.1 Launch Simulation Environment
```bash
# Terminal 1: Start Gazebo simulation
ros2 launch turtlebot3_gazebo turtlebot3_house.launch.py
```

### 2.2 Launch SLAM (Cartographer)
```bash
# Terminal 2: Start Cartographer SLAM
ros2 launch turtlebot3_cartographer cartographer.launch.py use_sim_time:=true
```

### 2.3 Launch RViz2 for Visualization
```bash
# Terminal 3: Start RViz2 with Cartographer configuration
ros2 launch turtlebot3_cartographer cartographer_rviz.launch.py use_sim_time:=true
```

### 2.4 Control Robot for Mapping
```bash
# Terminal 4: Start teleop control
ros2 run turtlebot3_teleop teleop_keyboard

# Control keys:
# w/x: increase/decrease linear velocity
# a/d: increase/decrease angular velocity
# space/s: force stop
```

### 2.5 Mapping Best Practices
- **Move slowly**: Linear velocity < 0.2 m/s
- **Rotate slowly**: Angular velocity < 1.0 rad/s
- **Complete coverage**: Visit all areas systematically
- **Avoid fast movements**: Prevents map distortion
- **Monitor RViz2**: Watch for map quality in real-time

### 2.6 Save the Map
```bash
# Create maps directory
mkdir -p ~/maps

# Save the map (run this when mapping is complete)
ros2 run nav2_map_server map_saver_cli -f ~/maps/my_map

# This creates:
# - my_map.pgm (map image)
# - my_map.yaml (map metadata)
```

---

## Part 3: Navigation with AMCL

### 3.1 Stop SLAM and Start Navigation
```bash
# Stop Cartographer (Ctrl+C in Terminal 2)
# Keep Gazebo running (Terminal 1)

# Terminal 2: Start Navigation2 with AMCL
ros2 launch turtlebot3_navigation2 navigation2.launch.py use_sim_time:=true map:=~/maps/my_map.yaml
```

### 3.2 Launch RViz2 for Navigation
```bash
# Terminal 3: Start RViz2 with Navigation2 configuration
ros2 launch turtlebot3_navigation2 navigation2.launch.py use_sim_time:=true map:=~/maps/my_map.yaml
```

### 3.3 Initial Robot Localization
1. **In RViz2**: Click "2D Pose Estimate" button
2. **Click and drag** on the map where the robot is located
3. **Set orientation** by dragging in the direction the robot is facing
4. **Verify localization**: Check if robot position matches in Gazebo

### 3.4 Navigation Commands
1. **Set Navigation Goal**: Click "Nav2 Goal" button in RViz2
2. **Click and drag** to set target position and orientation
3. **Robot will plan and execute** the path automatically

---

## Part 4: Advanced Configuration

### 4.1 Map Server Configuration
```yaml
# ~/maps/my_map.yaml
image: my_map.pgm
mode: trinary
resolution: 0.05
origin: [-8.91, -7.81, 0]
negate: 0
occupied_thresh: 0.65
free_thresh: 0.25
```

### 4.2 AMCL Parameters (Optional)
```yaml
# Custom AMCL parameters
amcl:
  ros__parameters:
    use_sim_time: true
    alpha1: 0.2
    alpha2: 0.2
    alpha3: 0.2
    alpha4: 0.2
    alpha5: 0.2
    base_frame_id: "base_footprint"
    beam_skip_distance: 0.5
    beam_skip_error_threshold: 0.9
    beam_skip_threshold: 0.3
    do_beamskip: false
    global_frame_id: "map"
    lambda_short: 0.1
    laser_likelihood_max_dist: 2.0
    laser_max_range: 100.0
    laser_min_range: -1.0
    laser_model_type: "likelihood_field"
    max_beams: 60
    max_particles: 2000
    min_particles: 500
    odom_frame_id: "odom"
    pf_err: 0.05
    pf_z: 0.99
    recovery_alpha_fast: 0.0
    recovery_alpha_slow: 0.0
    resample_interval: 1
    robot_model_type: "nav2_amcl::DifferentialMotionModel"
    save_pose_rate: 0.5
    sigma_hit: 0.2
    tf_broadcast: true
    transform_tolerance: 1.0
    update_min_a: 0.2
    update_min_d: 0.25
    z_hit: 0.5
    z_max: 0.05
    z_rand: 0.5
    z_short: 0.05
    scan_topic: scan
```

---

## Part 5: Troubleshooting

### 5.1 Common Issues

#### Map Not Displaying in RViz2
```bash
# Check if map topic is publishing
ros2 topic hz /map

# Check map server status
ros2 lifecycle get /map_server

# Restart map server if needed
ros2 lifecycle set /map_server deactivate
ros2 lifecycle set /map_server configure
ros2 lifecycle set /map_server activate
```

#### AMCL Localization Issues
```bash
# Check TF tree
ros2 run tf2_tools view_frames

# Check odometry
ros2 topic echo /odom

# Reset AMCL
ros2 service call /reinitialize_global_localization std_srvs/srv/Empty
```

#### Navigation Not Working
```bash
# Check navigation status
ros2 topic echo /navigate_to_pose/_action/status

# Check global planner
ros2 topic echo /global_costmap/costmap

# Check local planner
ros2 topic echo /local_costmap/costmap
```

### 5.2 Performance Optimization

#### For Better Mapping:
- Use higher resolution (0.02m) for detailed maps
- Increase Cartographer optimization frequency
- Use multiple submaps for large environments

#### For Better Navigation:
- Tune AMCL parameters for your environment
- Adjust costmap parameters
- Use appropriate recovery behaviors

---

## Part 6: Complete Workflow Script

### 6.1 Mapping Script
```bash
#!/bin/bash
# turtlebot3_mapping.sh

# Set model
export TURTLEBOT3_MODEL=waffle

# Terminal 1: Gazebo
echo "Starting Gazebo simulation..."
ros2 launch turtlebot3_gazebo turtlebot3_house.launch.py &

# Wait for Gazebo to start
sleep 10

# Terminal 2: SLAM
echo "Starting Cartographer SLAM..."
ros2 launch turtlebot3_cartographer cartographer.launch.py use_sim_time:=true &

# Wait for SLAM to start
sleep 5

# Terminal 3: RViz2
echo "Starting RViz2..."
ros2 launch turtlebot3_cartographer cartographer_rviz.launch.py use_sim_time:=true &

# Terminal 4: Teleop
echo "Starting teleop control..."
echo "Use WASD keys to control the robot"
ros2 run turtlebot3_teleop teleop_keyboard
```

### 6.2 Navigation Script
```bash
#!/bin/bash
# turtlebot3_navigation.sh

# Set model
export TURTLEBOT3_MODEL=waffle

# Check if map exists
if [ ! -f "~/maps/my_map.yaml" ]; then
    echo "Error: Map file not found. Please create a map first."
    exit 1
fi

# Terminal 1: Gazebo
echo "Starting Gazebo simulation..."
ros2 launch turtlebot3_gazebo turtlebot3_house.launch.py &

# Wait for Gazebo to start
sleep 10

# Terminal 2: Navigation
echo "Starting Navigation2..."
ros2 launch turtlebot3_navigation2 navigation2.launch.py use_sim_time:=true map:=~/maps/my_map.yaml &

# Wait for navigation to start
sleep 5

# Terminal 3: RViz2
echo "Starting RViz2..."
ros2 launch turtlebot3_navigation2 navigation2.launch.py use_sim_time:=true map:=~/maps/my_map.yaml &

echo "Navigation ready! Use RViz2 to set pose estimate and navigation goals."
```

---

## Part 7: Best Practices Summary

### 7.1 Mapping Phase
- ✅ Move slowly and systematically
- ✅ Complete coverage of the environment
- ✅ Monitor map quality in RViz2
- ✅ Save map when complete

### 7.2 Navigation Phase
- ✅ Accurate initial pose estimation
- ✅ Verify localization before navigation
- ✅ Use appropriate goal positions
- ✅ Monitor navigation performance

### 7.3 General Tips
- ✅ Always use `use_sim_time:=true` in simulation
- ✅ Check TF tree for proper frame hierarchy
- ✅ Monitor topic frequencies and data quality
- ✅ Use appropriate parameters for your environment

---

## Part 8: Coordinate System Reference

### 8.1 Right-Hand Rule (as shown in your image)
- **X-axis**: Forward direction (red arrow)
- **Y-axis**: Left direction (green arrow)  
- **Z-axis**: Up direction (blue arrow)

### 8.2 Frame Hierarchy
```
map → odom → base_link → base_footprint
```

### 8.3 Key Topics
- `/map`: Occupancy grid map
- `/odom`: Odometry data
- `/scan`: Laser scan data
- `/tf`: Transform data
- `/cmd_vel`: Velocity commands

---

This comprehensive guide should resolve all issues in your original method and provide a robust, professional approach to TurtleBot3 mapping, AMCL, and navigation.
