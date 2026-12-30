
### Kinematics and Forces

Movement is based on the relationships between force, mass, acceleration, velocity, and position. The simulation advances through discrete time steps.

**Newton's Second Law**

> **ΣF = ma**

**Kinematic Equations**

> **v = v₀ + aΔt**
>
> **Δx = v₀Δt + ½a(Δt)²**

These equations describe the physical model behind the game; the numerical update details are handled by the physics library.

Instead of directly teleporting the player in response to movement input, the game applies horizontal forces. The player experiences gravity continuously, while jumping applies an upward force when grounded.

The player also has different horizontal control strengths depending on whether it is grounded or airborne. Ground movement applies five times the horizontal input force used during airborne movement. Horizontal velocity is bounded to help maintain controllability.

### Static and Kinetic Friction

Friction is modeled using both static and kinetic coefficients associated with physics surfaces.

**Static Friction**

> **|Fₛ| ≤ μₛFₙ**

**Kinetic Friction**

> **|Fₖ| = μₖFₙ**

Where:

- **μₛ** — Coefficient of static friction
- **μₖ** — Coefficient of kinetic friction
- **Fₙ** — Normal force

This gives surfaces physically motivated interactions with the player, including resistance to sliding. Moving platforms influence the player's motion as the player and surface interact.
