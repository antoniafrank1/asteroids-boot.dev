# Asteroids

A recreation of the classic 1979 arcade game *Asteroids*, built in Python using Pygame.

## Description

Navigate your spaceship through a hazardous field of asteroids. Rotate, accelerate, and shoot down incoming space rocks before they collide with your ship.

This project was built as part of the backend development curriculum on [Boot.dev](https://www.boot.dev).

## Features

- Player ship movement (rotation and forward thrust)
- Shooting mechanics with cooldown timers
- Randomly spawning asteroids of varying sizes
- Asteroid splitting mechanics upon being hit
- Circle-based collision detection

## Prerequisites

- Python 3.10 or higher
- [uv](https://github.com/astral-sh/uv) (or your preferred Python package manager)

## Installation & Setup

1. Clone this repository:
```bash
git clone https://github.com/antoniafrank1/asteroids-boot.dev.git
cd asteroids-boot.dev
```

2. Install dependencies:
```bash
uv sync
```

3. Run the game:
```bash
uv run main.py
```

## Controls

- `W` / `S`: Move forward / backward
- `A` / `D`: Rotate left / right
- `SPACE`: Shoot

## Credits

- Project concept and guided walkthrough by [Boot.dev](https://www.boot.dev)
- Built by [Antonia Frank](https://github.com/antoniafrank1)
