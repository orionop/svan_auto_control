# Setpoint-Based Autonomous Control for the xTerra SVAN M2 Quadruped

**Anurag Shetye**
Robotics and Drones Laboratory, Ramrao Adik Institute of Technology, advised by Dr. Vishwesh Vyawahare

[Project page](https://anuragshetye.com/research/svan-m2)

This ROS package moves the xTerra SVAN M2 quadruped from teleoperation to commanded motion. It publishes the same
messages the platform's keyboard interface publishes, so a script or a planner can drive the robot with velocity
setpoints instead of key presses.

## Method

The SVAN stack reads one `Float32MultiArray` on `/svan/io_interface`. The package keeps a single message and sets
the fields that the keyboard interface sets from the keys:

| Index | Field |
|---|---|
| 0 | Gait or mode: `4` trot, `1` stop |
| 1 | Sideways velocity (y) |
| 2 | Forward velocity (x) |
| 5 | Anticlockwise yaw rate |
| 6 | Clockwise yaw rate |

Every command resets the motion fields first and then sets its own, so only one motion is active at a time.
Velocities are limited to the range 0 to 1 before they are sent.

`scripts/auto_control.py` provides the commands and two motion patterns built from them:

- **Commands:** `move_forward`, `move_backward`, `move_left`, `move_right`, `turn_left`, `turn_right`, `trot`
  and `stop`.
- **Square:** four legs, each a forward move followed by a left turn.
- **Circle:** a constant forward velocity with a yaw rate of twice the forward velocity divided by the radius, held
  for a set duration.

Run as a script, it switches to trot and drives circles of 0.8 m radius, stopping between laps.

## Repository layout

```
svan_auto_control/
├── scripts/auto_control.py    commands, square and circle patterns, and the demo loop
├── package.xml                ROS package description
└── CMakeLists.txt
```

## Installation

Requirements: the SVAN M2 software stack with the `svan_utils` package, running on ROS 1 with `rospy` and `std_msgs`.

```bash
cd ~/xMo/src
git clone https://github.com/orionop/svan_auto_control.git
cd ~/xMo && catkin_make
```

## Running

With the SVAN stack running, from a sourced terminal:

```bash
python3 ~/xMo/src/svan_auto_control/scripts/auto_control.py
```

To use the commands from your own code, import the functions from `auto_control.py` and call them, for example
`move_forward(0.5)`, `make_square()` or `make_circle(radius=0.8, duration=30)`.
