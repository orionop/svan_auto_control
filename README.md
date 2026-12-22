<p align="center">
  <img src="assets/svan.webp" width="100%" alt="Illustration of a quadruped following setpoints over uneven terrain instead of an operator's controller">
  <br>
  <sub>Setpoints replace the operator's controller</sub>
</p>

<h1 align="center">Setpoint-Based Autonomous Control for the xTerra SVAN M2 Quadruped</h1>

<p align="center">
  Commanded motion for a quadruped, from a script or over HTTP
</p>

<h3 align="center">Anurag Shetye<sup>1</sup>, &nbsp;Vishwesh Vyawahare<sup>1</sup></h3>

<p align="center">
  <sup>1</sup>Ramrao Adik Institute of Technology
</p>

<p align="center">
  <a href="https://anuragshetye.com/research/svan-m2">Project page</a> &nbsp;·&nbsp;
  <a href="#method">Method</a> &nbsp;·&nbsp;
  <a href="#running">Running</a> &nbsp;·&nbsp;
  <a href="#license">License</a>
</p>

The xTerra SVAN M2 quadruped is built to be driven by an operator. This ROS package moves it from teleoperation to
commanded motion. A script publishes the same messages the platform's keyboard interface publishes, so velocity
setpoints replace key presses. An HTTP bridge exposes the robot's commands as a REST API, so any program that can
send a web request can drive it.

## Method

### Setpoint control

The SVAN stack reads one `Float32MultiArray` on `/svan/io_interface`. The package keeps a single message and sets
the fields that the keyboard interface sets from the keys:

| Index | Field |
|---|---|
| 0 | Gait or mode: `4` trot, `1` stop |
| 1 | Sideways velocity (y) |
| 2 | Forward velocity (x) |
| 5 | Yaw rate, set by `turn_right` |
| 6 | Yaw rate, set by `turn_left` |

Every command resets the motion fields first and then sets its own, so only one motion is active at a time.
Velocities are limited to the range 0 to 1 before they are sent.

`scripts/auto_control.py` provides the commands and two motion patterns built from them:

- **Commands:** `move_forward`, `move_backward`, `move_left`, `move_right`, `turn_left`, `turn_right`, `trot`,
  `stop` and `sleep`.
- **Square:** four legs, each a forward move followed by a left turn.
- **Circle:** a constant forward velocity with a yaw rate of twice the forward velocity divided by the radius, held
  for a set duration.

Run as a script, it switches to trot and drives circles of 0.8 m radius, stopping between laps.

### HTTP bridge

`bridge/bridge.py` is a FastAPI server that turns each web request into a `SvanCommand` message on
`/svan/simple_control`. It validates the request, limits velocities and body angles to their range, publishes the command and records
it in a history. If the ROS node cannot start, it runs in a mock mode that logs the commands without sending them. The
server listens on port 8888, and the interactive documentation is at `/docs`.

| Endpoint | Method | Body |
|---|---|---|
| `/` | GET | Status of the bridge |
| `/history` | GET | Commands received so far |
| `/mode` | POST | `operation_mode`: 1 stop, 2 twirl, 3 pushup, 4 trot, 5 sleep |
| `/movement` | POST | `vel_x`, `vel_y`, and an optional `yaw_offset`, each from -1.0 to 1.0 |
| `/roll` | POST | `roll`, from -1.0 to 1.0 |
| `/pitch` | POST | `pitch`, from -1.0 to 1.0 |
| `/yaw` | POST | `yaw`: 0 left, 1 right, 2 none |
| `/height` | POST | `height`: 1 up, 2 down |

## Repository layout

```
svan_auto_control/
├── scripts/auto_control.py        commands, square and circle patterns, and the demo loop
├── bridge/
│   ├── bridge.py                  HTTP server
│   ├── example_client.py          client that exercises every endpoint
│   ├── examples/pushup_http.py    stop, pushup and twirl sequence over HTTP
│   └── requirements.txt
├── package.xml                    ROS package description
├── CMakeLists.txt
└── LICENSE
```

## Installation

Requirements: the SVAN M2 software stack with the `svan_utils` package, running on ROS 1 with `rospy` and `std_msgs`.
The bridge publishes `SvanCommand` messages (`svan_simple_control.msg`) to the node that executes them.

```bash
cd ~/xMo/src
git clone https://github.com/orionop/svan_auto_control.git
cd ~/xMo && catkin_make
```

To run the bridge, create an environment and install its packages:

```bash
cd ~/xMo/src/svan_auto_control
python3 -m venv bridge_venv
source bridge_venv/bin/activate
pip install -r bridge/requirements.txt
```

## Running

With the SVAN stack running, from a sourced terminal:

```bash
python3 ~/xMo/src/svan_auto_control/scripts/auto_control.py
```

To use the commands from your own code, import the functions from `auto_control.py` and call them, for example
`move_forward(0.5)`, `make_square()` or `make_circle(radius=0.8, duration=30)`.

To start the bridge, source the ROS workspace after activating the environment:

```bash
source bridge_venv/bin/activate
source ~/xMo/devel/setup.bash
python3 bridge/bridge.py
```

A request from the command line:

```bash
curl -X POST http://127.0.0.1:8888/mode -H "Content-Type: application/json" -d '{"operation_mode": 4}'
```

`python3 bridge/example_client.py` and `python3 bridge/examples/pushup_http.py` run longer sequences.

## License

MIT, see `LICENSE`.
