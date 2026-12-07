# HC-SR04 Ultrasonic Distance Measurement using Arduino

## Project Overview
This project implements an ultrasonic distance measurement system using the HC-SR04 sensor and Arduino UNO. It measures the distance between the sensor and nearby objects by transmitting ultrasonic waves and calculating the time taken for the reflected waves to return.

Distance measurements are continuously displayed on the Arduino Serial Monitor.

## Components Required
- Arduino UNO
- HC-SR04 Ultrasonic Sensor
- Jumper Wires
- Breadboard (optional)

## Pin Configuration

| HC-SR04 Pin | Arduino UNO |
|---|---|
| VCC | 5V |
| GND | GND |
| TRIG | Digital Pin 9 |
| ECHO | Digital Pin 8 |

## Working Principle
1. The Arduino sends a 10-microsecond trigger pulse to the HC-SR04.
2. The sensor transmits ultrasonic sound waves.
3. These waves reflect after hitting an object.
4. The ECHO pin generates a pulse corresponding to the travel time.
5. Arduino calculates the distance using the speed of sound.

### Distance Formula

Distance = (Time × Speed of Sound) / 2

Speed of sound ≈ 0.0343 cm/µs.

## Features
- Real-time distance measurement.
- Continuous object detection.
- Serial Monitor output.
- Simple and low-cost implementation.

## Applications
- Obstacle detection in robotics.
- Autonomous navigation systems.
- Smart parking systems.
- Distance measurement systems.
- Collision avoidance applications.

## Software Requirements
- Arduino IDE
- Arduino UNO board support

## How to Run
1. Connect the HC-SR04 sensor according to the pin configuration.
2. Open the `.ino` file in Arduino IDE.
3. Select Arduino UNO as the target board.
4. Select the correct COM port.
5. Upload the code.
6. Open Serial Monitor at 9600 baud rate.

## Author
Electronics and Telecommunications Engineering Student

## License
This project is available for educational and learning purposes.
