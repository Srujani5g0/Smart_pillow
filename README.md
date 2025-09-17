Project Overview

This project uses an ESP32 microcontroller to detect snoring with an analog sound sensor. When the sensor reading exceeds a set threshold, indicating snoring, two servo motors gently move to nudge the person and an onboard LED lights up as a visual indicator. Once snoring stops, the motors and LED reset. A flag prevents repeated activations during continuous snoring, improving system efficiency. This non-invasive system can help improve sleep quality by encouraging position changes without waking the person.

Hardware Components

ESP32 Development Board

Analog Sound Sensor

Two Servo Motors

Onboard or external LED (connected to GPIO 2)

Jumper wires and breadboard

Power supply (USB or external)

Circuit Connections
Component	ESP32 Pin
Sound Sensor OUT	GPIO 34 (Analog)
Servo Motor 1	GPIO 23
Servo Motor 2	GPIO 22
LED	GPIO 2
Power & Ground	3.3V and GND
How It Works

The ESP32 continuously reads the analog sound sensor. If the sensor value is above the threshold, it activates the two servo motors to rotate to 45 degrees and then back to 0, simulating a gentle nudge. Simultaneously, the LED turns on. When the sensor value drops below the threshold, indicating snoring has stopped, the motors and LED return to their original states. A software flag ensures that motors are only triggered once per snoring event, preventing continuous activation.

Potential Improvements

Add Bluetooth or Wi-Fi for data logging or alerts.

Integrate an OLED display to show sensor readings and status.

Implement machine learning to improve snore detection accuracy.

Use vibration motors for quieter nudges.

Add power-saving features for long-term use.
