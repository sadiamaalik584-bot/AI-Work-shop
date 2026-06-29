# Player Movement System - Architecture & Design

## System Overview

```
┌─────────────────────────────────────────────────────────┐
│                    AETHER DRIFT                          │
│              Player Movement System (MVP)               │
└─────────────────────────────────────────────────────────┘

                        ┌──────────┐
                        │ MainGame │
                        │  Manager │
                        └────┬─────┘
                             │
           ┌─────────────────┼─────────────────┐
           │                 │                 │
      ┌────▼─────┐  ┌───────▼────┐  ┌────────▼────┐
      │  Player   │  │  Cameras   │  │   Input    │
      │GameObject │  │Holder (GO) │  │  Manager   │
      └────┬─────┘  └───────┬────┘  └────────┬────┘
           │                │                 │
      ┌────▼──────────┐ ┌───▼─────────┐  ┌───▼──────────┐
      │   SCRIPTS     │ │   SCRIPTS   │  │  INPUT ASSET │
      │               │ │             │  │              │
      │ • Player      │ │ • Camera    │  │ • Actions    │
      │   Controller  │ │   Controller│  │ • Bindings   │
      │ • Ground      │ │             │  │ • Schemes    │
      │   Detection   │ │             │  │              │
      └────┬──────────┘ └─────────────┘  └──────────────┘
           │
      ┌────▼──────────┐
      │  PHYSICS &    │
      │   COLLISION   │
      │               │
      │ • Rigidbody   │
      │ • Colliders   │
      │ • Raycasts    │
      └───────────────┘
```

---

## Component Architecture

### 1. PlayerController
**Purpose**: Handle player movement, jumping, and physics

**Key Responsibilities:**
- Read WASD input
- Calculate movement direction relative to camera
- Apply gravity and jump force
- Manage velocity and acceleration
- Perform ground detection

**Input Dependencies:**
- `PlayerInputActions.Player.Move` (Vector2)
- `PlayerInputActions.Player.Jump` (Button)

**Physics Dependencies:**
- Rigidbody (Velocity-based)
- GroundDetection (Ground state)

**Key Methods:**
```csharp
void ReadInput()           // Process input from Input System
void CheckGrounded()       // Raycast-based ground check
void HandleMovement()      // Physics-based movement logic
void Jump()                // Apply jump impulse
Vector3 CurrentVelocity    // Property: get current velocity
bool IsGrounded            // Property: get ground state
```

**Performance Notes:**
- Raycasts cached per frame in CheckGrounded()
- Velocity lerping instead of instant changes for smooth feel
- Uses FixedUpdate for physics consistency

---

### 2. CameraController
**Purpose**: Manage third-person camera following and rotation

**Key Responsibilities:**
- Read mouse input for camera rotation
- Smooth interpolate camera rotation
- Position camera at optimal distance from player
- Detect and avoid collision with world geometry
- Rotate player body to face camera direction (yaw only)

**Input Dependencies:**
- `PlayerInputActions.Player.Look` (Vector2)

**Key Methods:**
```csharp
void ReadMouseInput()         // Get mouse delta
void UpdateRotation()         // Smooth rotation interpolation
void UpdateCameraPosition()   // Position + collision avoidance
Vector3 ApplyCollisionAvoidance() // Raycast between player and camera
void SetCursorLocked()        // Toggle mouse lock for UI
```

**Performance Notes:**
- SmoothDampAngle for smooth rotation without gimbal lock
- SmoothDamp for position to prevent jittery motion
- Collision detection only raycasts when USE flag is true
- Cached camera transform at Awake()

---

### 3. GroundDetection
**Purpose**: Determine if player is touching ground (for jumping)

**Detection Methods:**
1. **Raycasts**: Cast rays in circle pattern downward
2. **Contact Detection**: Check Rigidbody contact points

**Key Responsibilities:**
- Perform multiple raycasts in circular pattern
- Check Rigidbody collision contacts
- Debounce ground state (0.05s minimum contact time)
- Store ground hit information for future use

**Key Methods:**
```csharp
bool CheckGroundWithRaycasts()      // Multi-point raycast
bool CheckGroundWithContacts()      // Physics contact check
RaycastHit LastGroundHit            // Property: ground surface info
Vector3 GroundNormal                // Property: surface normal
```

**Why Multiple Methods?**
- Raycasts catch ledges and sharp surfaces
- Contact detection catches ramps and curved surfaces
- Combined = robust, no false negatives

**Debouncing Logic:**
- Prevents jump spam on frame-by-frame ground transitions
- groundContactTime tracks consistency
- requiredGroundContactTime = 0.05s (can tune)

---

## Data Flow Diagram

### Per-Frame Flow (Update)
```
Input System
    ↓
PlayerInputActions (Read WASD/Space/Mouse)
    ↓
PlayerController.ReadInput() 
    ↓ (stores in moveInput, jumpPressed)
CameraController.ReadMouseInput()
    ↓ (stores in targetYaw, targetPitch)

GroundDetection.CheckGrounded()
    ↓ (raycasts or contact checks)
    ↓ (stores isGrounded)
```

### Per-FixedUpdate Flow (Physics)
```
PlayerController.HandleMovement()
    ├─ Calculate moveDirection (camera-relative)
    ├─ Apply acceleration to velocity
    ├─ Process jump if grounded + input
    ├─ Apply gravity
    └─ rb.velocity = currentVelocity

CameraController.UpdateCameraPosition()
    ├─ Calculate desired position
    ├─ Check collision avoidance
    └─ SmoothDamp position
```

---

## Input System Integration

### PlayerInputActions Asset Structure

```
PlayerInputActions (IInputActionCollection2)
  ├─ Player (ActionMap)
      ├─ Move (Value/Vector2)
      │   └─ Bindings: W,A,S,D (Composite)
      ├─ Look (Value/Vector2)
      │   └─ Binding: Mouse Delta
      ├─ Jump (Button)
      │   └─ Binding: Space
      ├─ Sprint (Button)
      │   └─ Binding: Left Shift
      └─ Interact (Button)
          └─ Binding: E
  └─ Keyboard&Mouse (ControlScheme)
```

**Key Design Decisions:**
- Move uses Composite (WASD) instead of 4 separate buttons
  - Reason: Cleaner logic, prevents simultaneous conflicting inputs
- Look uses Mouse Delta (not position)
  - Reason: Works better with locked cursor
- All actions in single "Player" ActionMap
  - Reason: Easier to enable/disable during UI or cutscenes

---

## Physics Configuration

### Rigidbody Settings
```
Mass: 1                          // Standard humanoid mass
Drag: 5 (ground), 2 (air)       // Air feels floatier
Angular Drag: 0.05              // Minimal for stability
Gravity: Enabled                // Physics gravity applied
Collision Detection: Continuous // Prevents tunneling
Freeze Rotation: X,Y,Z          // Prevents tipping
```

### Collider Configuration
```
Capsule Collider
├─ Radius: 0.4                  // Fits character width
├─ Height: 2                    // Typical humanoid height
└─ Center: (0, 0, 0)            // Centered in object
```

---

## Movement Mechanics Deep Dive

### 1. Direction Calculation (Camera-Relative)
```csharp
// Get forward/right relative to camera
Vector3 forward = cameraTransform.forward;
Vector3 right = cameraTransform.right;

// Flatten to horizontal (ignore Y)
forward.y = 0f;
forward.Normalize();

// Combine WASD input into final direction
moveDirection = (forward * moveInput.y + right * moveInput.x).normalized;
```

**Why?** Player always moves in direction they're looking (modern game standard)

### 2. Smooth Acceleration
```csharp
currentVelocity.x = Mathf.Lerp(currentVelocity.x, 
                                moveDirection.x * moveSpeed, 
                                acceleration * Time.fixedDeltaTime);
```

**Why?** Instant acceleration feels unresponsive; lerp creates anticipation and natural feel

### 3. Jump System
- Only works when isGrounded = true
- Cooldown prevents frame-perfect spam (0.25s)
- Resets Y velocity before applying force
- Air control is limited (0.4x ground acceleration)

---

## Performance Optimization Strategies

### Memory
- ✅ Caches camera transform in Awake()
- ✅ Reuses Vector3 variables instead of allocating each frame
- ✅ InputActions asset created once in Awake()

### CPU
- ✅ Raycasts limited to 4 directions + 1 direct = 5 max per frame
- ✅ No foreach in Update loop (only FixedUpdate for physics)
- ✅ Ground detection debounced to prevent excessive recalculation
- ✅ Camera collision avoidance is optional (can disable if performance needed)

### Next Optimization Targets
- Object pooling for future projectiles/particles
- SIMD vectorization for multi-raycast checks
- State machine pattern for complex movement states

---

## Extensibility Points

### Easy to Add:
1. **Sprint Mechanic**
   - Monitor Sprint input in PlayerController
   - Increase moveSpeed when held
   - Add stamina depletion/recovery

2. **Dash/Dodge**
   - Add Dash input
   - Apply impulse force in specific direction
   - Iframe invulnerability during animation

3. **Wall-Run**
   - Detect walls with raycasts
   - Maintain vertical velocity on walls
   - Exit when moving away

4. **Slide**
   - Detect prone input
   - Reduce height/increase speed
   - Low slope required

---

## Known Limitations & Future Improvements

### Current Limitations
- No stairs/slopes - character bounces on inclines
- Limited air control might feel floaty
- Camera can clip through thin walls

### Future Improvements
- Implement slope handling for stairs
- Add footstep particles/sound effects
- Advanced ground check for multiple simultaneous platforms
- Ledge grab system for extended reach
- Ladder/climbing system for vertical traversal

---

## Testing Checklist

- [ ] Movement feels responsive (not sluggish, not twitchy)
- [ ] Jumping only works when grounded
- [ ] Camera follows smoothly without jitter
- [ ] Can move while airborne (limited)
- [ ] Ground detection works on slopes
- [ ] Jump height is consistent
- [ ] No clipping through colliders
- [ ] No memory leaks in Play mode

---

## Commit Strategy

```
feature/player-movement-system
├── Assets/Scripts/Player/
│   ├── PlayerController.cs
│   ├── CameraController.cs
│   └── GroundDetection.cs
├── Assets/Scripts/Input/
│   └── PlayerInputActions.inputactions
└── Documentation/
    ├── SETUP_GUIDE.md
    └── ARCHITECTURE.md
```

Each script is isolated and can be tested independently.
