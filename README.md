
ESP32-Based Maze Runner Robot

📖 Overview

The ESP32-Based Maze Runner Robot is a line-following robot designed to navigate maze tracks using an ESP32 microcontroller and an 8-channel QTR sensor array. The robot uses a PID control algorithm to maintain accurate line tracking and a TB6612FNG motor driver to control two DC motors. The project demonstrates practical applications of embedded systems, sensor interfacing, motor control, and robotics.


✨ Features

ESP32-based embedded control

8-channel QTR line sensor array

PID algorithm for accurate line following

TB6612FNG dual motor driver

Push-button sensor calibration

Start button operation

LED status indication

High-speed and stable robot movement

Rechargeable Li-ion battery powered



🛠 Hardware Components

ESP32 Development Board

QTR 8-Channel Reflectance Sensor

TB6612FNG Motor Driver

2 × DC Geared Motors

Robot Chassis

Wheels

Caster Wheel

3 × 3.7V Li-ion Batteries

Push Buttons

LEDs

Jumper Wires


💻 Software Requirements

Arduino IDE

Embedded C

QTRSensors Library

ESP32 Board Package



---

⚙️ Working Principle

1. The QTR sensor array detects the black line on the maze.


2. The ESP32 reads sensor values continuously.


3. A PID control algorithm calculates the position error.


4. The ESP32 adjusts the speed of the left and right motors.


5. The TB6612FNG motor driver controls the motors based on the PID output.


6. The robot follows the line smoothly through the maze.




---

🚀 Applications

Robotics competitions

Line-following robots

Embedded systems learning

Educational robotics

PID control experiments



---

📈 Future Improvements

Automatic maze-solving algorithm

Obstacle detection

Wi-Fi monitoring

IoT integration

Mobile app control

Camera-based navigation



---

📸 Project Images

(Add photos of your robot, block diagram, and circuit diagram here.)


---

👨‍💻 Author

Karthik G
Electronics and Communication Engineering
PES Institute of Technology and Management, Shivamogga

This style matches a professional GitHub project and is similar to the README structure you used for your previous project.
