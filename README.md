# Wall-Following Robot

An autonomous wall-following robot built on an Arduino Uno with an L293D motor driver shield and IR sensors for edge/obstacle detection. Built in 2024 as an independent hardware project.

![Robot build](media/robot_build.png)

## Overview

The robot uses a pair of front-mounted IR sensor modules to detect a nearby wall or edge and adjusts its motor output to follow along it autonomously, without manual control.

## Hardware

- **Microcontroller:** Arduino Uno
- **Motor Driver:** L293D motor driver shield
- **Sensors:** Dual IR sensor modules (front-mounted)
- **Chassis:** Round two-wheel-drive base

## What was done

- Assembled the round chassis and wired the L293D motor driver shield to the Arduino Uno
- Mounted and wired dual IR sensor modules for wall/edge detection
- Wrote the control logic to interpret sensor readings and adjust left/right motor speed to maintain a consistent distance from a wall or edge
- Tested on a physical edge (tabletop boundary) to validate the following behavior

## Media

- `media/robot_build.png` — close-up of the Arduino Uno + L293D shield + IR sensor wiring
- `media/robot_edge_test.png` — robot under test on a table edge

## Related project

This same chassis and electronics were later reprogrammed for line-following behavior — see [`line-following-robot`](https://github.com/2300090126/line-following-robot).

## Demo Video

[▶ Watch the wall-following robot in action]([https://github.com/2300090126/wall-following-robot/blob/main/media/wall%20following%20robot.mp4](https://youtube.com/shorts/I9-JK211lPg?feature=share))
