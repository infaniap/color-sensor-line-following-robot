# Line-Following Robot with Color Sensing

## Overview
Autonomous robot that follows a colored path using a color sensor and differential motor control. Designed to detect a blue line and adjust movement in real time.

## What I Built
- Dual motor control using Raspberry Pi + PWM (L298N)
- Color sensing using frequency-based RGB detection
- Real-time decision logic for line following
- Adaptive movement for path correction and crossroads

## How It Works
The robot continuously reads color intensity values from a sensor. When a target color (blue) is detected, it moves forward. When the signal deviates, it adjusts direction by turning left or right to re-align with the path.

A simple state system handles:
- Line tracking  
- Crossroad detection  
- Direction correction  

## Key Features
- Closed-loop behavior using sensor feedback  
- PWM-based speed control  
- Directional correction using differential drive  
- Lightweight state logic for navigation  

## Run
```bash
python3 motor_control.py