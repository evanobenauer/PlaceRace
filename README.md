
# PlaceRace

**A physics-driven 2D platformer where you build your own path through an increasingly fast-moving world.**

![Java](https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white)
![LWJGL](https://img.shields.io/badge/LWJGL-3.3.1-325D88)
![OpenGL](https://img.shields.io/badge/OpenGL-5586A4?logo=opengl&logoColor=white)
![Gradle](https://img.shields.io/badge/Gradle-02303A?logo=gradle&logoColor=white)

![PlaceRace gameplay demonstration](img/placerace.gif)

## Overview

**PlaceRace** is a 2D survival platformer developed in Java. Rather than following a predetermined course, players must create their own platforms while navigating obstacles in a continuously accelerating environment.

The game is built using my own [GlowUI](https://github.com/evanobenauer/GlowUI), [GlowLib](https://github.com/evanobenauer/GlowLib), and [UIPhysics](https://github.com/evanobenauer/UIPhysics) libraries. Its gameplay is driven by Newtonian mechanics, force-based movement, surface friction, and a custom vector-based collision response algorithm.

PlaceRace was inspired by the fast-paced challenge of games such as *Geometry Dash* and *Flappy Bird*, while introducing its own platform-placement mechanic.

## Gameplay

- Navigate an environment filled with randomly generated barriers.
- Place platforms with the mouse to create a path forward.
- Manage the placement cooldown; platforms cannot be placed continuously.
- Jump between moving surfaces and use friction and momentum to stay in play.
- Survive as the world accelerates and barriers appear more frequently.
- Earn points as new groups of barriers are generated and aim for a high score.

The game ends when the player falls below the visible play area or is pushed past its left edge.

### Controls

| Input | Action |
| --- | --- |
| **A / Left Arrow** | Move left |
| **D / Right Arrow** | Move right |
| **W / Up Arrow / Space** | Jump while grounded |
| **Left Mouse Button** | Preview and place a platform at the cursor upon release, subject to cooldown |
| **R** | Restart the game |
| **Enter** | Restart after game over |
| **Ctrl + Shift + G** | Toggle debug visualization |

### Difficulty Levels

Each difficulty changes several aspects of gameplay rather than simply increasing the initial speed.

| Setting | Easy | Medium | Hard |
| --- | ---: | ---: | ---: |
| Platform width (game units) | 250 | 150 | 75 |
| Initial world speed multiplier | 0.75 | 1.00 | 1.50 |
| Speed increase per barrier wave | 0.03 | 0.06 | 0.09 |
| Relative placement cooldown | 0.8 | 1.0 | 2.0 |

Hard mode also permits larger barrier groups. As the game progresses, the world moves faster and the interval between barrier waves decreases. The combination of shorter platforms, longer cooldowns, and increased speed makes planning and timing increasingly important.

## Physics Engine

PlaceRace uses [UIPhysics](https://github.com/evanobenauer/UIPhysics), a custom Java library for two-dimensional physics simulation. The player and platforms are represented by physics objects with geometric shapes, position, velocity, and force-related properties.

### Kinematics and Forces

Movement is based on the relationships between force, mass, acceleration, velocity, and position. The simulation advances through discrete time steps.

The underlying mechanical relationships include Newton's second law:

$$
\vec{F}_{\mathrm{net}} = m\vec{a}
$$

For a constant acceleration over a time interval, the corresponding kinematic equations are:

$$
\vec{v}_f = \vec{v}_i + \vec{a}\Delta t
$$

$$
\Delta\vec{x} = \vec{v}_i\Delta t + \frac{1}{2}\vec{a}(\Delta t)^2
$$

These equations describe the physical model behind the game; the numerical update details are handled by the physics library.

Instead of directly teleporting the player in response to movement input, the game applies horizontal forces. The player experiences gravity continuously, while jumping applies an upward force when grounded.

The player also has different horizontal control strengths depending on whether it is grounded or airborne. Ground movement applies five times the horizontal input force used during airborne movement. Horizontal velocity is bounded to help maintain controllability.

### Static and Kinetic Friction

Friction is modeled using both static and kinetic coefficients associated with physics surfaces.

The standard relationships are:

$$
|F_s| \leq \mu_s F_N
$$

$$
|F_k| = \mu_k F_N
$$

Here, $\mu_s$ and $\mu_k$ are the coefficients of static and kinetic friction, and $F_N$ is the normal force.

This gives surfaces physically motivated interactions with the player, including resistance to sliding. Moving platforms influence the player's motion as the player and surface interact.

### Platform Collision Algorithm

Platforms use a custom collision response algorithm that handles contact from multiple directions, rather than treating every collision as a landing on top of a platform.

The algorithm uses the geometry of the rectangular platform and the relative position of the colliding object:

1. Construct direction vectors between the platform's center and its four corners.
2. Use those directions to divide the surrounding space into four angular regions.
3. Determine the player's position relative to the platform center.
4. Compare the relative vector's angle with the region boundaries.
5. Resolve the collision in the direction associated with the selected platform face.

![Vector-based platform collision diagram](img/PlaceRacePlatform.jpg)

*The blue player vector in the diagram lies in the upper angular region. When a collision occurs in this region, the response pushes the player toward the top of the platform.*

This approach allows different responses for contacts with the top, bottom, left, or right side of a platform. Top contact is also used to establish whether the player is grounded, which determines whether the player can jump.

The implementation resides in the UIPhysics library:

[PhysicsSurfaceUI.java — Collision Implementation](https://github.com/evanobenauer/UIPhysics/blob/master/src/main/java/com/ejo/uiphysics/elements/PhysicsSurfaceUI.java)

### Debug Force Vectors

Press **Ctrl + Shift + G** during gameplay to display the physics debug visualization.

| Vector | Color | Meaning |
| --- | --- | --- |
| Velocity | Red | Direction and relative magnitude of an object's motion |
| Net force | Blue | Direction and relative magnitude of the force acting on an object |

![Debug visualization showing velocity and net force vectors](img/vectors.png)

*In this example, gravity acts downward and the velocity vector illustrates the object's motion. Velocity and force can point in different directions; forces change velocity through acceleration.*

Visualizing these vectors is useful for understanding the simulation and diagnosing movement, friction, and collision behavior.

## Game Architecture

PlaceRace separates the game-specific logic from the reusable graphics, physics, and utility libraries.

```mermaid
flowchart TD
    A[App] --> B[TitleScene]
    B --> C[GameScene]
    C --> D[Player]
    C --> E[Platforms and barriers]
    C --> F[Score and cooldown]
    C --> G[RenderUtil]
    D --> H[UIPhysics]
    E --> H
    G --> I[GlowUI]
    H --> I
    I --> J[LWJGL / OpenGL]
    K[GlowLib] -.-> C
    K -.-> D
```

### Source Structure

```text
src/main/
├── java/com/ejo/placerace/
│   ├── App.java
│   ├── elements/
│   │   └── Player.java
│   ├── scenes/
│   │   ├── GameScene.java
│   │   └── TitleScene.java
│   └── util/
└── resources/
```

| Component | Responsibility |
| --- | --- |
| [App](src/main/java/com/ejo/placerace/App.java) | Application entry point, window configuration, and lifecycle |
| [TitleScene](src/main/java/com/ejo/placerace/scenes/TitleScene.java) | Starting scene and difficulty selection |
| [GameScene](src/main/java/com/ejo/placerace/scenes/GameScene.java) | Gameplay state, platform placement, collisions, obstacle generation, difficulty, score, and restart logic |
| [Player](src/main/java/com/ejo/placerace/elements/Player.java) | Player movement, ground-contact detection, gravity, jumping, and horizontal velocity limits |
| [Utility Package](src/main/java/com/ejo/placerace/util) | Rendering support for the user interface and gameplay overlays |

The reusable libraries allow the game to focus on mechanics and game state without having to reimplement window management, rendering, vectors, collections, or collision utilities.

## Building and Running

### Requirements

- A Java Development Kit compatible with the included Gradle Wrapper and the project's dependencies.
- A desktop environment with a compatible OpenGL graphics driver.
- Internet access for the initial Gradle dependency resolution through Maven Central and JitPack.

The current [build.gradle](build.gradle) uses LWJGL **3.3.1** and Windows native libraries. Running on other platforms may require adjusting native classifiers and verifying graphics compatibility.

### Clone and Build

```bash
git clone https://github.com/evanobenauer/PlaceRace.git
cd PlaceRace
```

**Windows:**

```powershell
.\gradlew.bat build
```

**Linux / macOS**, after making any required native-library configuration changes:

```bash
./gradlew build
```

### Launch the Application

1. Open the cloned repository as a Gradle project in a Java IDE such as IntelliJ IDEA.
2. Allow Gradle to resolve the project dependencies.
3. Run the main method in `com.ejo.placerace.App`.

The repository uses the Gradle Java plugin; a dedicated `gradle run` task is not currently configured.

### Dependencies

| Dependency | Configured Version | Role |
| --- | --- | --- |
| [GlowLib](https://github.com/evanobenauer/GlowLib) | 1.2.3b | General utilities, vectors, and timing |
| [GlowUI](https://github.com/evanobenauer/GlowUI) | 1.1.0 | Window management, rendering, and UI elements |
| [UIPhysics](https://github.com/evanobenauer/UIPhysics) | 78b515bb24 | Physics objects, collision response, and force calculations |
| [LWJGL](https://www.lwjgl.org/) | 3.3.1 | Native graphics and windowing bindings |

See [build.gradle](build.gradle) for the full dependency configuration.

## Development Focus

PlaceRace combines software development with applied physics, demonstrating:

- Object-oriented application design and reuse of custom Java libraries.
- Implementation of force-based movement and numerical physics.
- Vector geometry and angular collision classification.
- Real-time input handling, animation, and game state updates.
- Progressive difficulty through parameterized game mechanics.
- Visual debugging of physical quantities.

## Author

**Evan Obenauer**

[GitHub Profile](https://github.com/evanobenauer) · [PlaceRace Repository](https://github.com/evanobenauer/PlaceRace)
