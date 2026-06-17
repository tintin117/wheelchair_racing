# Wheelchair Racing — Control Prototype Build Guide

## Goal
Build a racing wheelchair on a flat grey 3D plane. Tune only the feel until alternating `F J F J` around the plane feels satisfying with no goal at all. **Do not build tracks, characters, or art until this feels right.**

---

## Project Setup
- **Engine:** Godot 4 (3D project)
- **Renderer:** Forward+ or Compatibility (both fine for prototype)
- **Movement plane:** XZ (gravity on Y, but chair stays on ground)

---

## File Structure to Create

```
res://
├── scenes/
│   ├── main.tscn
│   └── wheelchair.tscn
└── scripts/
    └── wheelchair.gd
```

---

## Scene 1 — `scenes/wheelchair.tscn`

### Node Tree
```
RigidBody3D          (name: Wheelchair)
├── MeshInstance3D   (name: Mesh)
├── CollisionShape3D (name: Collision)
└── Camera3D         (name: Camera)
```

### Node Settings

**RigidBody3D (Wheelchair)**
- Attach script: `scripts/wheelchair.gd`
- `gravity_scale = 0` ← top-down feel, no tipping
- `linear_damp = 1.5`
- `angular_damp = 4.0`
- `lock_rotation_x = true`, `lock_rotation_z = true` ← only yaw (Y axis) rotates

**MeshInstance3D (Mesh)**
- Mesh: `BoxMesh`
  - Size: `(1.2, 0.3, 0.6)` — wide and low (real racing chair proportions)
- Material: `StandardMaterial3D`, Albedo = mid grey `#888888`

**CollisionShape3D (Collision)**
- Shape: `BoxShape3D`
  - Size: `(1.2, 0.3, 0.6)` — matches mesh

**Camera3D (Camera)**
- Position: `(0, 4, 5)` — behind and above
- Rotation: `(-30°, 0, 0)` — angled down toward chair
- This camera is a **child of the RigidBody3D**, so it follows automatically

---

## Scene 2 — `scenes/main.tscn`

### Node Tree
```
Node3D               (name: Main)
├── WorldEnvironment
├── DirectionalLight3D
├── StaticBody3D     (name: Ground)
│   ├── MeshInstance3D
│   └── CollisionShape3D
└── Wheelchair       (instance of wheelchair.tscn)
```

### Node Settings

**WorldEnvironment**
- Create a new `Environment` resource
- `background_mode = SKY` or `COLOR`, sky color `#cccccc` (light grey)
- `ambient_light_source = COLOR`, color white, energy `0.5`

**DirectionalLight3D**
- Rotation: `(-45°, -45°, 0)` — diagonal sunlight
- `shadow_enabled = true`

**StaticBody3D > MeshInstance3D**
- Mesh: `PlaneMesh`
  - Size: `(50, 50)` — large flat surface
- Material: `StandardMaterial3D`, Albedo = dark grey `#444444`

**StaticBody3D > CollisionShape3D**
- Shape: `WorldBoundaryShape3D` or `BoxShape3D (50, 0.1, 50)` — flat ground

**Wheelchair instance**
- Position: `(0, 0.15, 0)` — resting on the ground (half chair height = 0.15)

---

## Script — `scripts/wheelchair.gd`

```gdscript
extends RigidBody3D

# ── Feel Parameters (tune these in the Inspector) ──────────────────────────
@export var impulse_per_stroke: float = 8.0    # speed added per push
@export var recovery_window: float = 0.18       # cooldown between pushes (seconds) — MOST IMPORTANT
@export var turn_torque_scale: float = 1.0      # multiplier on natural turning from offset force
@export var linear_drag: float = 1.5            # coast-down rate
@export var angular_drag: float = 4.0           # spin damping rate
@export var max_speed: float = 12.0             # speed ceiling (m/s)
@export var pivot_torque: float = 15.0          # torque for one-wheel pivot move
# ───────────────────────────────────────────────────────────────────────────

var left_ready := true
var right_ready := true

# Lateral offset of each wheel from chair center (in local space)
const LEFT_WHEEL_OFFSET  := Vector3(0, 0,  0.5)
const RIGHT_WHEEL_OFFSET := Vector3(0, 0, -0.5)

func _ready() -> void:
	linear_damp  = linear_drag
	angular_damp = angular_drag

func _physics_process(_delta: float) -> void:
	var pivoting := Input.is_action_pressed("pivot")

	if Input.is_action_just_pressed("push_left") and left_ready:
		_stroke(LEFT_WHEEL_OFFSET, pivoting, -1.0)
		_start_cooldown(true)

	if Input.is_action_just_pressed("push_right") and right_ready:
		_stroke(RIGHT_WHEEL_OFFSET, pivoting, 1.0)
		_start_cooldown(false)

	# Enforce speed cap
	if linear_velocity.length() > max_speed:
		linear_velocity = linear_velocity.normalized() * max_speed

func _stroke(wheel_offset: Vector3, pivot: bool, pivot_sign: float) -> void:
	if pivot:
		# One-wheel pivot: pure yaw torque, no forward movement
		apply_torque(Vector3.UP * pivot_torque * pivot_sign)
	else:
		# Forward impulse applied at wheel position — asymmetry creates natural turning
		var fwd := -global_transform.basis.z
		var world_offset := global_transform.basis * wheel_offset
		apply_force(fwd * impulse_per_stroke, world_offset)

func _start_cooldown(is_left: bool) -> void:
	if is_left:
		left_ready = false
		get_tree().create_timer(recovery_window).timeout.connect(
			func() -> void: left_ready = true
		)
	else:
		right_ready = false
		get_tree().create_timer(recovery_window).timeout.connect(
			func() -> void: right_ready = true
		)
```

---

## Input Map

Open **Project → Project Settings → Input Map** and add:

| Action Name | Key |
|---|---|
| `push_left` | `F` |
| `push_right` | `J` |
| `pivot` | `Shift` (Left or Right) |

---

## Feel Parameters — Starting Values & What to Tune

| Parameter | Start | What it controls |
|---|---|---|
| `impulse_per_stroke` | `8.0` | How snappy each push feels. Too low = sluggish. Too high = jittery. |
| `recovery_window` | `0.18` | **Most important.** Cooldown between strokes. Mashing should feel slow and messy; clean rhythm should reward you. Try 0.12–0.25. |
| `turn_torque_scale` | `1.0` | Unused in current code — increase offset distance or impulse if you want more natural turn. |
| `linear_drag` | `1.5` | How fast the chair slows when you stop pushing. Higher = more arcade snappy. |
| `angular_drag` | `4.0` | How fast yaw spin damps out. Higher = less slidey rotation. |
| `max_speed` | `12.0` | The speed ceiling clean rhythm should approach. Raise if it feels artificially capped. |
| `pivot_torque` | `15.0` | How snappy the Shift+tap pivot spin is. |

All values are `@export` — change them live in the Godot Inspector without restarting.

---

## Control Reference

| Action | Input | Feel goal |
|---|---|---|
| Build speed | Alternate `F` / `J` in rhythm | Smooth acceleration, feels earned |
| Go straight | Even alternation | Clean line at top speed |
| Turn | Bias strokes to one side | Natural curve, sacrifices speed |
| Hard carve | Spam one side | Tight arc but slow |
| Pivot (hairpin) | Hold `Shift` + tap one side | Snap spin in place |
| Recover from hit | Counter-bias strokes | Player skill expression |

---

## Test Checklist

1. **Run the scene** — chair sits on grey plane, camera behind it
2. **Alternate `F J F J`** — chair accelerates forward, builds speed with rhythm
3. **Bias to one side** — chair curves that direction
4. **Mash one key** — feels slower and sloppier than clean rhythm ← this is the key test
5. **Hold Shift + tap F or J** — chair pivots/spins in place
6. **Let go** — chair coasts and slows (drag)
7. **Adjust exports in Inspector**, re-test until you just want to keep pushing around for no reason

---

## What NOT to Build Yet

- Tracks or level geometry
- Characters or character selection
- Art assets or animations
- Collision with other chairs
- UI or HUD
- Audio

**All of that comes after the bare-plane feel test passes.**
