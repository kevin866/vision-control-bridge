# Vision Control Bridge

A real-time vision-guided target tracking module for robotics applications.

This project is designed to connect a vision pipeline to a robot control stack. It detects a target from camera input, estimates its image-space or 3D position, and publishes target information for downstream control.

## Features

- Real-time object detection
- Clean Python environment management with `uv`
- Modular structure for integrating with ROS 2 or other controllers
- Designed for robotics perception-to-control workflows

## Project Structure

```text
vision-control-bridge/
├── README.md
├── pyproject.toml
├── uv.lock
├── src/
│   └── detect.py
├── assets/
│   └── demo.gif
└── scripts/
    └── run_demo.sh