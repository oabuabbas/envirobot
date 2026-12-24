<picture><source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg"><img src="assets/header-light.svg" width="100%" alt="EnviroBot Explorer, a small rover that checks the air. Arduino and ESP32, Jadara University"></picture>

A four-wheel rover that reads gas, temperature, humidity and motion, and stops when something is in its way. I built it for a robot programming course, and most of what I learned came from the things that went wrong.

**[Try the demo in your browser](https://oabuabbas.github.io/envirobot/)**

<a href="https://oabuabbas.github.io/envirobot/"><img src="demo/preview.webp" width="100%" alt="Animated demo: a rover seen from above crosses a room, stops in front of boxes, looks both ways and turns"></a>

*A small simulation written for the page, running faster than real time. It does not contain the project's code, and its numbers are not test results.*

## The real rover

<img src="assets/rover-top.webp" height="330" alt="The assembled rover from above: battery pack, motor driver, Arduino and a small servo at the front"> <img src="assets/rover-below.webp" height="330" alt="The rover from below: four yellow gear motors, a battery and a motion sensor at each end"> <img src="assets/rover-parts.webp" height="330" alt="Parts on the bench before assembly: distance sensor, gas sensors, small fan and wires">

From above, from below, and the parts before assembly.

## How it works

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/how-it-works-dark.svg"><img src="assets/how-it-works-light.svg" width="100%" alt="Four steps: sense, decide, move, show. An ESP32 adds Wi-Fi beside the Arduino."></picture>

It uses an Arduino UNO, an ESP32, an HC-SR04 distance sensor, a small servo meant to turn it, MQ-2 and MQ-6 gas sensors, a DHT11 for temperature and humidity, motion sensors, an L298N motor driver, a 16×2 screen, an 8×8 light matrix and a buzzer.

## What went wrong, and the fix

As described in the project report.

| Problem | Cause | Fix |
|---|---|---|
| The Arduino kept restarting | One battery fed the motors and the sensors together | A separate lithium pack for the motors |
| Wrong distance readings | Electrical noise from the motors | Capacitors on the motors and tidier wiring |
| Slow data between the two boards | Arduino and ESP32 had to share readings and commands | A direct serial link |

The demo lets you put the first two back and see what they do. It also shows why the rule in the saved code, stop and back up, is not enough: the rover returns to the same obstacle.

## What is real and what is not yet

| Part | Status |
|---|---|
| The rover | Assembled, as in the pictures. The distance sensor is seen only on the bench |
| Stopping for obstacles | In the project code: below 15 cm it stops and backs up |
| Looking around and turning | The servo is mounted, but the saved code does not turn the rover yet. The demo shows the planned behaviour |
| Wi-Fi control | Part of the design. Only an outline of that code is saved |
| Measurements | None recorded. There is no film of it driving yet |

## My part

I designed, wired and programmed the rover in January 2025 for a robot programming course at Jadara University.

## Source code

The code is private. This page shows what the project does. For a walkthrough, contact me through [my GitHub profile](https://github.com/oabuabbas).
