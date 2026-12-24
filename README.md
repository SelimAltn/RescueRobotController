# RescueRobotController

An Android app, written in Kotlin, that drives a rescue robot over Wi-Fi and draws a live map of where it has been, what blocked it and where it found victims.

## Features

- **Manual driving.** Hold a direction button to move and release it to stop. A separate button stops the robot at once.
- **Automatic mode.** One switch hands control to the robot and takes it back.
- **Live map.** The app draws the robot's path as it moves, with red lines for obstacles and yellow markers for victims.
- **Victim alert.** A message appears on screen when the robot reports a victim.
- **Signal radar.** A gauge shows the signal strength the robot reports, in dBm, moving from red to green as it gets stronger.

## How it works

The phone joins the robot's Wi-Fi network and opens a TCP connection to `192.168.4.1:8080`. Both sides exchange short text messages.

| App to robot | Meaning |
| --- | --- |
| `F` `B` `L` `R` | Forward, backward, left, right |
| `S` | Stop |
| `A` / `M` | Automatic mode / manual mode |

| Robot to app | Meaning |
| --- | --- |
| `MOVE:F` `MOVE:B` `MOVE:L` `MOVE:R` | The robot moved or turned, so the map updates |
| `OBSTACLE` | Obstacle ahead |
| `VICTIM` | Victim found at this position |
| `RADAR:-65` | Signal strength in dBm |

The map is built from the robot's own movement messages, one fixed step at a time, so it shows an approximate path rather than measured positions.

## Run it

1. Open the project in Android Studio.
2. If your robot uses another address, change `ROBOT_IP` and `ROBOT_PORT` in `MainActivity.kt`.
3. Install the app on a phone with Android 7.0 or newer.
4. Connect the phone to the robot's Wi-Fi, then open the app.

This repository contains the Android app only, not the robot's own code. The app's interface is in Turkish.
