# Line Follower Robot 🤖

A robust line-following robot project capable of running in two modes: **Python-controlled** (tethered) and **Standalone Arduino** (wireless).

## 🌟 Features
*   **3-Sensor Logic**: Uses Left, Middle, and Right IR sensors for precise tracking.
*   **State Memory**: Remembers the last turn direction to handle gaps in the line and prevent stopping in dead zones.
*   **Spin Turns**: Performs sharp in-place turns (one wheel forward, one backward) for tight corners.
*   **Dual Modes**:
    *   **Python Mode**: Great for debugging and logic tuning using your PC.
    *   **Standalone Mode**: Pure C++ code for the Arduino to run wirelessly on battery power.

## 🔌 Hardware Pinout

| Component | Function | Arduino Pin |
| :--- | :--- | :--- |
| **Left Motor** | Forward | **11** |
| | Backward | **6** |
| **Right Motor** | Forward | **3** |
| | Backward | **5** |
| **Sensors** | Left | **A0** |
| | Middle | **A1** |
| | Right | **A2** |

> **Note**: Ensure your motor driver (L298N/L293D) and sensors are powered correctly (usually 5V for sensors, Battery voltage for motors).

## 🚀 How to Run

### Mode 1: Standalone (Wireless) - **Recommended**
This runs the code directly on the Arduino. No PC connection required after uploading.

1.  Open `LineFollowerStandalone/LineFollowerStandalone.ino` in Arduino IDE.
2.  Connect your Arduino via USB.
3.  Select **Arduino Uno** and the correct **COM Port**.
4.  Click **Upload**.
5.  Unplug USB, turn on the battery, and place the robot on the track!

### Mode 2: Python Control (Tethered)
Controls the robot from your computer via USB. Good for testing logic.

1.  **Upload Firmware**:
    *   Open `StandardFirmata/StandardFirmata.ino` in Arduino IDE.
    *   Upload it to the Arduino.
2.  **Install Dependencies**:
    ```bash
    pip install -r requirements.txt
    ```
3.  **Run the Script**:
    ```bash
    python line_follower.py
    ```

## 🛠️ Troubleshooting

*   **Robot stops on the line?**
    *   The sensors might be too far from the ground. Adjust the **blue potentiometer screw** on the sensor module to increase sensitivity.
    *   Check the `THRESHOLD` value in the code (currently set to `340` for high sensitivity).

*   **Robot spins in circles?**
    *   One motor might be disconnected or weak.
    *   Check if the sensor logic is inverted (Black should be < Threshold).

*   **Robot goes backward?**
    *   Swap the Forward/Backward pins in the code (e.g., swap 11 and 6).

## 📂 Project Structure
*   `line_follower.py`: Main Python logic script.
*   `hardware_test.py`: Utility to test motors and sensors individually.
*   `find_sensor_v2.py`: Utility to identify which pin is connected to which sensor.
*   `LineFollowerStandalone/`: Contains the C++ code for wireless operation.
*   `StandardFirmata/`: The firmware required for Python mode.
