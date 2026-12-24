<picture><source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg"><img src="assets/header-light.svg" width="100%" alt="EnviroBot Explorer, a small rover that checks the air. Arduino and ESP32, Jadara University"></picture>

A four-wheel rover that combines gas, climate and motion sensing with autonomous obstacle avoidance, local alerts and ESP32 connectivity.

**[Try the demo in your browser](https://oabuabbas.github.io/envirobot/)**

<a href="https://oabuabbas.github.io/envirobot/"><img src="demo/preview.webp" width="100%" alt="Animated demo: a rover seen from above crosses a room, stops in front of boxes, looks both ways and turns"></a>

*A small simulation written for the page, running faster than real time. It does not contain the project's code, and its numbers are not test results.*

## The real rover

<img src="assets/rover-top.webp" height="330" alt="The assembled rover from above: battery pack, motor driver, Arduino and a small servo at the front"> <img src="assets/rover-below.webp" height="330" alt="The rover from below: four yellow gear motors, a battery and a motion sensor at each end"> <img src="assets/rover-parts.webp" height="330" alt="Parts on the bench before assembly: distance sensor, gas sensors, small fan and wires">

From above, from below, and the parts before assembly.

## How it works

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/how-it-works-dark.svg"><img src="assets/how-it-works-light.svg" width="100%" alt="Four steps: sense, decide, move, show. An ESP32 adds Wi-Fi beside the Arduino."></picture>

It uses an Arduino UNO, an ESP32, an HC-SR04 distance sensor on an SG90 servo, MQ-2 and MQ-6 gas sensors, a DHT11 for temperature and humidity, motion sensors, an L298N motor driver, a 16×2 screen, an 8×8 light matrix and a buzzer.

## Problems solved during testing

| Problem | Cause | Fix |
|---|---|---|
| The Arduino kept restarting | One battery fed the motors and the sensors together | A separate lithium pack for the motors |
| Wrong distance readings | Electrical noise from the motors | Capacitors on the motors and tidier wiring |
| Slow data between the two boards | Arduino and ESP32 had to share readings and commands | A direct serial link |

The demo lets you put the first two back and see what they do. You can also switch the servo scan off and see why it matters.

## At a glance

| Part | Details |
|---|---|
| Status | Completed experimental prototype, 2024 – 2025 |
| Navigation | Servo-mounted ultrasonic scanning and autonomous obstacle avoidance |
| Sensing | MQ-series gas, DHT11 temperature and humidity, PIR motion |
| Feedback | 16×2 screen, 8×8 light matrix and buzzer |
| Connectivity | Arduino and ESP32 over UART, with a Wi-Fi web interface |
| Testing | Power and motor-noise issues resolved during prototype testing |

## My part

I designed, wired and programmed the rover in 2024 – 2025 at Jadara University.

## Source code

The code is private. This page shows what the project does. For a walkthrough, contact me through [my GitHub profile](https://github.com/oabuabbas).
