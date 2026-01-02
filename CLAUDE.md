# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a pygame-based Asteroids game implementation using Python 3.13. The project uses `uv` for dependency management.

## Development Commands

### Running the game
```bash
python main.py
```

### Dependency management
```bash
# Install dependencies (using uv)
uv sync

# Add a new dependency
uv add package-name
```

## Architecture

### Core Game Loop
The game follows a standard pygame architecture with the main loop in `main.py`:
- 60 FPS target framerate
- Event handling for pygame.QUIT
- Delta time (dt) passed to update methods for frame-independent movement
- Screen size defined in constants.py (1280x720)

### Entity System
The codebase uses an inheritance-based entity system:

**CircleShape (circleshape.py)**
- Base class for all game objects
- Inherits from pygame.sprite.Sprite
- Supports sprite groups via the `containers` class attribute pattern
- All entities have: position (Vector2), velocity (Vector2), radius
- Defines interface: `draw(screen)` and `update(dt)` (must be overridden)

**Player (player.py)**
- Extends CircleShape
- Adds rotation attribute for orientation
- Implements `triangle()` method that calculates the three vertices of the player's triangular ship based on position and rotation
- Currently only implements draw via inherited CircleShape.draw()

### Configuration
All game constants are centralized in `constants.py`:
- SCREEN_WIDTH, SCREEN_HEIGHT
- PLAYER_RADIUS
- LINE_WIDTH

### Debugging/Telemetry
The `logger.py` module provides automatic game state logging:
- `log_state()` - Called every frame, logs state once per second to `game_state.jsonl`
- `log_event(event_type, **details)` - Logs specific events to `game_events.jsonl`
- Automatically captures sprite positions, velocities, radius, and rotation
- Logs stop after 16 seconds (_MAX_SECONDS)
- Uses frame inspection to capture local variables from the calling scope

## Code Patterns

### Adding New Game Objects
1. Create a new class that extends CircleShape
2. Override `__init__` to call `super().__init__(x, y, radius)`
3. Implement `update(dt)` method for movement/behavior
4. Optionally override `draw(screen)` if custom rendering is needed
5. If using sprite groups, set the class-level `containers` attribute

### Sprite Group Pattern
The CircleShape base class checks for a `containers` class attribute:
```python
if hasattr(self, "containers"):
    super().__init__(self.containers)
```
This allows sprite groups to be assigned at the class level for automatic group membership.
