# VLA Playground

VLA Playground is a visual sandbox for learning how language instructions, observations, model inference, action chunks, safety checks, telemetry, and replay logs fit together in a robot runtime system.

## Project Thesis

Robot intelligence is not just the model. It is the full runtime layer between sensors, inference, control, safety, debugging, and deployment reliability.

## Why I’m Building This

I’m building this project to understand the systems layer behind embodied AI: how a robot receives observations, interprets a language command, produces actions, executes them safely, and records enough telemetry to debug what happened.

## Target Architecture

```text
User Instruction
      ↓
Scene / Observation
      ↓
VLA-like Planner
      ↓
Action Chunk Generator
      ↓
Safety Layer
      ↓
2D Robot Controller
      ↓
Telemetry Logger
      ↓
Replay Viewer / Dashboard
```

## Screenshot Placeholder

Coming soon: screenshot of the 2D robot sandbox and dashboard.

## Planned Features

* Natural-language task input
* 2D tabletop robot scene
* VLA-like action chunks
* Simulated model latency
* Safety checks
* Stale command rejection
* Telemetry logging
* Replay viewer
* Model version comparison
* Streamlit dashboard

## Tech Stack

* Python
* asyncio
* Streamlit
* pytest
* GitHub

## Current Status

Day 1: Project created. Architecture and implementation coming next.
