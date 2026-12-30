# Line Following Robot with Arduino and three IR sensors

Design notes for a line-following robot built around an Arduino Uno, three infrared sensors and a two-channel motor driver. The robot remembers which way it last turned, so it can recover when it loses the line, and it spins on the spot to get around tight corners.

It is designed to run in two ways:

- **Standalone:** the Arduino runs the control code by itself on battery power
- **Python-controlled:** a computer runs the logic over USB, which is handy for debugging and tuning

> **Status:** this repository currently contains the documentation only. The Arduino sketch and Python scripts have not been uploaded yet.

## How it works

1. The left, middle and right IR sensors read the surface under the robot.
2. Each reading is compared with a threshold (set to `340`) to decide whether that sensor is over the line.
3. The combination of sensors that see the line decides how the robot steers.
4. On sharp corners the robot does a **spin turn**, with one wheel forward and the other backward.
5. If no sensor sees the line, the robot keeps turning in the **last known direction** until it finds the line again.

## Hardware

- Arduino Uno
- 3 IR sensor modules
- L298N or L293D motor driver
- 2 DC motors with wheels, and a chassis
- Battery pack for the motors

### Wiring

| Component | Function | Arduino pin |
|:---|:---|:---|
| Left motor | Forward | 11 |
| Left motor | Backward | 6 |
| Right motor | Forward | 3 |
| Right motor | Backward | 5 |
| IR sensor | Left | A0 |
| IR sensor | Middle | A1 |
| IR sensor | Right | A2 |

The sensors usually need 5 V. Power the motors from the battery through the motor driver, not from the Arduino.

## Two control modes

| | Standalone | Python-controlled |
|---|---|---|
| Runs on | The Arduino | A computer connected by USB |
| Code | C++ sketch | Python script, with StandardFirmata on the Arduino |
| Best for | Running on the track | Testing sensors and tuning the logic |

## Troubleshooting

| Problem | What to try |
|---|---|
| The robot stops on the line | Move the sensors closer to the ground, turn the blue potentiometer on the sensor module to raise its sensitivity, or adjust the threshold |
| The robot spins in circles | Check for a loose or weak motor, and check that the sensor logic is not inverted |
| The robot drives backward | Swap that motor's forward and backward pins in the code, for example 11 and 6 |

## Files still to be added

- `LineFollowerStandalone/`: Arduino sketch for running on battery power
- `line_follower.py`: Python control script
- `hardware_test.py`: checks each motor and sensor
- `find_sensor_v2.py`: identifies which sensor is on which pin
