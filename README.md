# Battle Blaster

A tower defense-style tank combat game built with Unreal Engine featuring tactical gameplay, AI-controlled towers, projectile combat, and progressive level design. Destroy all enemy towers while protecting your tank to advance through multiple levels.

## Overview

Battle Blaster is a C++ Unreal Engine project that combines third-person tank combat with strategic tower defense elements. Players control a tank with mouse-aimed turret controls, engaging AI towers that automatically track and fire at the player. The game features a health system, visual and audio feedback, camera shake effects, and a multi-level progression system.

## Features

### Core Gameplay
- **Tank Combat System**: Player-controlled tank with WASD movement and mouse-aimed turret
- **AI Tower Defense**: Enemy towers with automatic targeting and firing within range
- **Health & Damage System**: Component-based health tracking for all combat entities
- **Projectile Physics**: Realistic projectile movement with hit detection
- **Level Progression**: Multi-level system with victory/defeat conditions
- **Game State Management**: Countdown timers, win/loss detection, and level transitions

### Polish & Feedback
- **Visual Effects**: Niagara particle systems for projectile trails, hits, and destruction
- **Audio Feedback**: Sound effects for projectile launch, impacts, and destruction
- **Camera Shake**: Dynamic camera effects on hits and deaths
- **UI System**: On-screen messages for countdown, victory, and defeat
- **Input System**: Enhanced Input System for modern input handling

### Technical Features
- **Component-Based Architecture**: Reusable health and movement components
- **Game Instance Persistence**: Level tracking across game sessions
- **Timer Management**: Countdown system and delayed level transitions
- **Mouse-to-World Interaction**: Cursor-based turret aiming
- **Class Inheritance**: Base pawn class shared between tank and towers

## Game Mechanics

### Tank Controls
- **Movement**: WASD keys for forward/backward and rotation
- **Aiming**: Mouse cursor position for turret targeting
- **Firing**: Click to fire projectiles
- **Mouse Cursor**: Visible cursor for precise aiming

### Tower AI Behavior
- Automatically detects player tank within fire range
- Rotates turret to track tank position
- Fires at regular intervals when in range
- Each tower must be destroyed to win the level

### Health System
- Both tanks and towers have configurable health values
- Projectiles deal damage on impact
- Death triggers game mode events
- Health component handles all damage calculation

### Level Progression
- **Countdown**: 3-second countdown before gameplay starts
- **Victory Condition**: Destroy all towers to advance to next level
- **Defeat Condition**: Tank destruction restarts current level
- **Level System**: Sequential levels (Level_1, Level_2, Level_3, etc.)
- **Game Loop**: Final level victory restarts from Level_1

## Project Structure

```
BattleBlaster/
├── Source/
│   └── BattleBlaster/
│       ├── Tank.h/cpp                      # Player-controlled tank
│       ├── Tower.h/cpp                     # AI enemy tower
│       ├── BasePawn.h/cpp                  # Base class for tank & towers
│       ├── Projectile.h/cpp                # Projectile actor with physics
│       ├── HealthComp.h/cpp                # Health & damage component
│       ├── BattleBlasterGameMode.h/cpp     # Game logic & win/loss
│       ├── BattleBlasterGameInstance.h/cpp # Level progression system
│       ├── ScreenMessage.h/cpp             # UI widget for messages
│       └── BattleBlaster.Build.cs          # Build configuration
```

## Requirements

- Unreal Engine 5.x
- C++ compiler (Visual Studio 2019/2022 for Windows, Xcode for macOS)
- Dependencies:
  - Core
  - CoreUObject
  - Engine
  - InputCore
  - EnhancedInput
  - UMG (UI widgets)
  - Niagara (particle effects)

## Setup

1. Clone this repository
2. Right-click the `.uproject` file and select "Generate Visual Studio project files"
3. Open the generated solution file
4. Build the project in Development Editor configuration
5. Launch the project through the Unreal Editor

## Usage

### Setting Up a Tank
1. Add a `Tank` actor to your level (or set as default pawn in Game Mode)
2. Configure the following properties:
   - **Speed**: Movement speed (default: 300)
   - **TurnRate**: Rotation speed (default: 50)
   - **ProjectileClass**: Reference to projectile blueprint
   - **Input Actions**: Assign Move, Turn, and Fire actions
   - **Input Mapping Context**: Set up Enhanced Input context
3. Add a `HealthComp` component to the tank
4. Set **MaxHealth** value

### Creating Enemy Towers
1. Place `Tower` actors throughout the level
2. Configure tower properties:
   - **FireRange**: Distance at which tower can shoot (default: 300)
   - **FireRate**: Seconds between shots (default: 2.0)
   - **ProjectileClass**: Reference to projectile blueprint
3. Add a `HealthComp` component
4. The Game Mode automatically assigns the tank reference to all towers

### Configuring Projectiles
1. Create a Blueprint based on `AProjectile`
2. Set up the following:
   - **ProjectileMesh**: Static mesh for the projectile
   - **Damage**: Damage dealt on impact (default: 25)
   - **InitialSpeed**: Projectile velocity (default: 1000)
   - **HitParticles**: Niagara system for impact effect
   - **LaunchSound**: Sound played on spawn
   - **HitSound**: Sound played on impact
   - **HitCameraShakeClass**: Camera shake on hit
   - **TrailParticles**: Niagara component for flight trail

### Setting Up Game Mode
1. Create a Blueprint based on `ABattleBlasterGameMode`
2. Configure:
   - **Default Pawn Class**: Set to Tank blueprint
   - **ScreenMessageClass**: Reference to UI widget blueprint
   - **CountdownDelay**: Seconds before game starts (default: 3)
   - **GameOverDelay**: Seconds before level transition (default: 3)
3. Set as the default Game Mode for your level

### Creating the UI Widget
1. Create a Widget Blueprint
2. Add a TextBlock named `MessageTextBlock` (must match BindWidget name)
3. Style the text for visibility
4. Set parent class to `UScreenMessage`

### Level Progression Setup
1. Name your levels sequentially: `Level_1`, `Level_2`, `Level_3`, etc.
2. In the Game Instance:
   - Set **LastLevelIndex** to the total number of levels
3. Game automatically progresses on victory and restarts on defeat

## Configuration Examples

### Aggressive Tower Setup
```cpp
FireRange: 500.0f    // Long detection range
FireRate: 1.0f       // Fires every second
MaxHealth: 100.0f    // Standard health
```

### Tank Configuration
```cpp
Speed: 400.0f        // Fast movement
TurnRate: 75.0f      // Quick turning
MaxHealth: 150.0f    // Higher survivability
```

### High-Damage Projectile
```cpp
Damage: 50.0f            // Double damage
InitialSpeed: 1500.0f    // Faster projectile
MaxSpeed: 1500.0f        // No speed cap
```

## Code Highlights

### Mouse-Aimed Turret System
The tank uses cursor position for turret aiming:
- Gets hit result under cursor each frame
- Rotates turret to face cursor world position
- Smooth interpolation for natural movement

### Component-Based Health
Health is managed through a reusable component:
- Binds to owner's damage events
- Notifies Game Mode on death
- Allows easy health configuration per actor

### Smart Tower AI
Towers exhibit intelligent behavior:
- Calculate distance to tank each frame
- Only fire when within range
- Track tank movement smoothly
- Use timer for controlled fire rate

### Level Progression System
Game Instance manages persistent level data:
- Tracks current level index
- Handles level loading by name
- Loops back to start after final level
- Separate restart for defeat vs victory

### Game State Management
Game Mode orchestrates all game events:
- Countdown before gameplay starts
- Detects tower/tank deaths
- Determines victory/defeat conditions
- Manages UI message updates
- Triggers level transitions with delays

## Tips for Level Design

1. **Tower Placement**: Position towers to create overlapping fire zones
2. **Cover**: Add obstacles for tactical tank maneuvering
3. **Difficulty Curve**: Increase tower count or decrease spacing in later levels
4. **Fire Range Variation**: Mix short and long-range towers for variety
5. **Health Balance**: Adjust tower health to control level difficulty

## Input Actions Setup

Create the following Input Actions in the Enhanced Input system:

- **IA_Move**: Axis1D (Float) - Forward/backward movement
- **IA_Turn**: Axis1D (Float) - Left/right rotation
- **IA_Fire**: Button (Digital) - Fire projectile

Map them in your Input Mapping Context:
- Move: W/S or Gamepad Left Stick Y
- Turn: A/D or Gamepad Left Stick X
- Fire: Left Mouse Button or Gamepad Right Trigger

## Contributing

Feel free to submit issues, fork the repository, and create pull requests for improvements, bug fixes, or new features.

## License

This project is provided as-is for educational and development purposes.

## Acknowledgments

Built with Unreal Engine's powerful C++ framework, Enhanced Input System, and Niagara VFX system.
