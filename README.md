# GraspNet Hardware

Hardware interface package for GraspNet robotic grasping system.

## Description

This ROS2 package provides hardware interfaces and drivers for the GraspNet robotic grasping system.

## Dependencies

- ROS2 (tested with ROS2 Humble/Iron)
- ament_cmake

## Building

```bash
# From your ROS2 workspace root
colcon build --packages-select graspnet_hardware
```

## Usage

```bash
# Source the workspace
source install/setup.bash

# Run your nodes here (add specific instructions as you develop)
```

## Package Structure

```
graspnet_hardware/
├── CMakeLists.txt          # Build configuration
├── package.xml             # Package metadata
├── include/graspnet_hardware/  # Header files
├── src/                    # Source files
└── README.md               # This file
```

## License

This project is licensed under the MIT License.

## Maintainer

- Omer (omer.mitmpl2022@learner.manipal.edu)
