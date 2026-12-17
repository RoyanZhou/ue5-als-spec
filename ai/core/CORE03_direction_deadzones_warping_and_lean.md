# CORE03 Classify direction and warp the cycle pose

## META

```yaml
spec: UE5-SPEC/2.0
id: CORE03
required: true
domain: direction_deadzones_warping_and_lean
source_episodes: [26, 27, 39, 40, 41, 42, 43, 44, 45, 46, 47, 48, 49, 50, 51, 52, 53, 54, 55, 56, 57, 58, 59, 60, 61, 62, 63, 64, 65, 66, 220]
target_engine: "UE 5.4+"
profile_mode: parameterized
```

## REQUIRES

- CORE02 supplies the host pose machine, `CycleLayer`, `GetABPBase`, gait and velocity snapshots, and three linked children. CORE01 supplies the camera, mesh, Character Movement and profile.
- Enable Animation Warping. Resolve both legs, pelvis and the ordered spine chain through the active profile.

## PROVIDES

- `E_LocomotionDirections`, `CalculateLcomotionDirection`, `UpdateOrientationData`, `GetRotationData(DeltaTime)`, `GetLocationData`, signed direction/angle and lean channels.
- `S_DirectionalAnimations` and `BS_lean`. Standing Walk/Jog cycle banks on the linked children and the shared `CycleLayer` with orientation and stride warping.
- Development-only `S_DebugOptions`, `Debug`, `DebugPrintEnum`, `DebugPrintFloat`, `DebugDrawVector` and slow-motion keys.

## ASSETS_USED

- `core.bp.character`
- `core.abp.base`
- `core.ali.lyra`
- `core.abp.layers`
- `core.abp.unarmed`
- `core.abp.pistol`
- `core.abp.rifle`
- `core.enum.gate`
- `core.enum.locomotion_direction`
- `core.struct.directional_animations`
- `core.struct.debug_options`
- `core.plugin.animation_warping`
- `core.blendspace.lean`
- `core.anim.lean.center`
- `core.anim.lean.left`
- `core.anim.lean.right`
- `core.anim.cycle.unarmed.walk.fwd`
- `core.anim.cycle.unarmed.walk.bwd`
- `core.anim.cycle.unarmed.walk.right`
- `core.anim.cycle.unarmed.walk.left`
- `core.anim.cycle.unarmed.jog.fwd`
- `core.anim.cycle.unarmed.jog.bwd`
- `core.anim.cycle.unarmed.jog.right`
- `core.anim.cycle.unarmed.jog.left`
- `core.anim.cycle.pistol.walk.fwd`
- `core.anim.cycle.pistol.walk.bwd`
- `core.anim.cycle.pistol.walk.right`
- `core.anim.cycle.pistol.walk.left`
- `core.anim.cycle.pistol.jog.fwd`
- `core.anim.cycle.pistol.jog.bwd`
- `core.anim.cycle.pistol.jog.right`
- `core.anim.cycle.pistol.jog.left`
- `core.anim.cycle.rifle.walk.fwd`
- `core.anim.cycle.rifle.walk.bwd`
- `core.anim.cycle.rifle.walk.right`
- `core.anim.cycle.rifle.walk.left`
- `core.anim.cycle.rifle.jog.fwd`
- `core.anim.cycle.rifle.jog.bwd`
- `core.anim.cycle.rifle.jog.right`
- `core.anim.cycle.rifle.jog.left`

## SPEC

### Author directional data

1. Create a Blueprint Enumeration `E_LocomotionDirections` in `/Game/ALS/Enums`. Add and name the four entries in the order under PROVIDES. Leave the shown descriptions empty. Use named enum pins so editor-generated internal enumerator IDs resolve through the asset.
2. Create the following scalar members on `${ABP_ASSET}`. The visible Details panels show Replication `None` and unchecked Instance Editable, Blueprint Read Only, Expose on Spawn, Private and Expose to Cinematics.

| Member | Type | Category in Details | Default |
| --- | --- | --- | --- |
| `WorldRotation` | Rotator | `RotationData` | `(0.0, 0.0, 0.0)` |
| `VelocityLocomotionAngle` | Float | `LocmotionData` | `unobserved` |
| `VelocityLocomotionDirection` | `E_LocomotionDirections` | `LocmotionData` | `Forward` |

The angle's serialized class default is `unobserved` (evidence: unobserved). Leave the new Float at its editor-provided default and verify the first executed update writes the calculated angle. The course spells the category `LocmotionData` and graph `CalculateLcomotionDirection` (display `Calculate Lcomotion Direction`). Preserve those spellings.

Add the public, impure, thread-safe `GetLocationData` in LocationData with no arguments or outputs. Add `worldLocation: Vector`. Use Property Access from `GetOwningActor.GetActorLocation` and automatic call-site scheduling. Evidence on the initial vector and explicit call-site selector is `unobserved`. Use the fresh-member default and verify the first assignment.

```yaml
graph: "${ABP_ASSET}.GetLocationData"
purpose: Cache the owning actor's world position.
evidence: frame_verified
nodes:
  N1: {type: Function Entry, name: Get Location Data}
  N2: {type: Property Access, path: GetOwningActor.GetActorLocation, outputs: [Value]}
  N3: {type: Set World Location, variable: worldLocation}
exec:
  - N1.Then -> N3.Execute
data:
  - N2.Value -> N3.World Location
```

[COURSE_LITERAL] `frame_verified`, 065 01:08-08:20 and 066 00:59-04:06. Add Float variables `ActorYaw`, `LastFrameActorYaw`, `DeltaActorYaw`, and `LeanAngle` to `${ABP_ASSET}` in category `RotationData` (display `Rotation Data`). Retain `WorldRotation` as the owning actor's world rotator. The new variables' serialized initial values are `unobserved` as a set. Read them back from the target ABP after compilation and verify that the previous-yaw copy executes before the first new-yaw assignment.

Add `DeltaTime: Float` to the public, impure, thread-safe `GetRotationData`. Its lean computation uses the currently stored direction before the direction update writes the new enum. Keep the observed current-minus-previous yaw and delta-time scaling. Initial yaw history and yaw wrap behavior have evidence `unobserved`. Inspect the first moving sample and the ±180-degree seam on the bound profile.

```yaml
graph: "${ABP_ASSET}.BlueprintThreadSafeUpdateAnimation"
section: Append rotation and orientation
purpose: Run the orientation sample after the velocity and location caches.
evidence: frame_verified
nodes:
  N1: {"type":"Blueprint Thread Safe Update Animation","existing":true}
  N2: {"type":"Get Velocity Data","existing":true,"inputs":{"Target":"self"}}
  N3: {"type":"Get Location Data","existing":true,"inputs":{"Target":"self"}}
  N4: {"type":"Get Rotation Data","inputs":{"Target":"self"}}
  N5: {"type":"Update Orientation Data","inputs":{"Target":"self"}}
  N6: {type: Get Character States, existing: true, inputs: {Target: self}}
exec:
  - N1.Then -> N2.Execute
  - N2.Then -> N3.Execute
  - N3.Then -> N4.Execute
  - N4.Then -> N5.Execute
  - N5.Then -> N6.Execute
data:
  - N1.Delta Time -> N4.Delta Time
notes:
  - "Retain the upstream entry and cache wiring. All calls target this AnimInstance. CORE04 inserts acceleration before location."
```

```yaml
graph: "${ABP_ASSET}.GetRotationData"
purpose: Update yaw history and compute a direction-dependent local additive lean input.
evidence: frame_verified
nodes:
  N1: {type: Function Entry, outputs: [Delta Time]}
  N2: {type: Property Access, path: GetOwningActor.GetActorRotation, call_site_label: Pre-Event Graph}
  N3: {type: Set World Rotation, variable: WorldRotation}
  N4: {type: Get Actor Yaw, variable: ActorYaw}
  N5: {type: Set Last Frame Actor Yaw, variable: LastFrameActorYaw}
  N6: {type: Get World Rotation, variable: WorldRotation}
  N7: {type: Break Rotator, outputs: ["X (Roll)", "Y (Pitch)", "Z (Yaw)"]}
  N8: {type: Set Actor Yaw, variable: ActorYaw}
  N9: {type: Get Actor Yaw, variable: ActorYaw}
  N10: {type: Get Last Frame Actor Yaw, variable: LastFrameActorYaw}
  N11: {type: Subtract, pure: true}
  N12: {type: Set Delta Actor Yaw, variable: DeltaActorYaw}
  N13: {type: Get function input, parameter: Delta Time}
  N14: {type: Divide, pure: true}
  N15: {type: Divide, pure: true, inputs: {B: 5.0}}
  N16: {type: Get Velocity Locomotion Direction, variable: VelocityLocomotionDirection}
  N17: {type: Select, inputs: {Forward: 1.0, Backward: -1.0, Right: 0.0, Left: 0.0}}
  N18: {type: Multiply, pure: true}
  N19: {type: Clamp Angle, inputs: {Min Angle Degrees: -90.0, Max Angle Degrees: 90.0}}
  N20: {type: Set Lean Angle, variable: LeanAngle}
exec:
  - N1.Then -> N3.Execute
  - N3.Then -> N5.Execute
  - N5.Then -> N8.Execute
  - N8.Then -> N12.Execute
  - N12.Then -> N20.Execute
data:
  - N2.Return Value -> N3.World Rotation
  - N4.Actor Yaw -> N5.Last Frame Actor Yaw
  - N6.World Rotation -> N7.Rotation
  - N7.Z (Yaw) -> N8.Actor Yaw
  - N9.Actor Yaw -> N11.A
  - N10.Last Frame Actor Yaw -> N11.B
  - N11.Return Value -> N12.Delta Actor Yaw
  - N12.Delta Actor Yaw -> N14.A
  - N13.Delta Time -> N14.B
  - N14.Return Value -> N15.A
  - N16.Velocity Locomotion Direction -> N17.Index
  - N15.Return Value -> N18.A
  - N17.Return Value -> N18.B
  - N18.Return Value -> N19.Angle Degrees
  - N19.Return Value -> N20.Lean Angle
notes:
  - "[COURSE_LITERAL] A and B are the top and bottom inputs of the compact arithmetic nodes."
  - "The subtraction is current yaw minus previous yaw. Use the UE Clamp Angle node on the direction-scaled result."
  - "Forward preserves the sign. Backward reverses the sign. Left and Right produce zero yaw-driven target lean."
  - "The directions are read from the existing stored value at this call site. Preserve that timing."
```

```yaml
graph: "${ABP_ASSET}.UpdateOrientationData"
purpose: Calculate the signed planar angle and commit the classified direction.
evidence: frame_verified
details: {"Category":"LocmotionData","Access Specifier":"Public","Pure":false,"Thread Safe":true}
nodes:
  N1: {"type":"Function Entry","name":"Update Orientation Data"}
  N2: {"type":"Get Character Velocity 2D","variable":"CharacterVelocity2D","pure":true}
  N3: {"type":"Get World Rotation","variable":"WorldRotation","pure":true}
  N4: {"type":"Calculate Direction","pure":true}
  N5: {"type":"Set Velocity Locomotion Angle","variable":"VelocityLocomotionAngle"}
  N6: {"type":"Get Velocity Locomotion Angle","variable":"VelocityLocomotionAngle","pure":true}
  N7: {"type":"Get Velocity Locomotion Direction","variable":"VelocityLocomotionDirection","pure":true}
  N8: {"type":"Calculate Lcomotion Direction","inputs":{"Target":"self","Backward Min":-130,"Backward Max":130,"Forward Min":-50,"Forward Max":50,"Dead Zone":20}}
  N9: {"type":"Set Velocity Locomotion Direction","variable":"VelocityLocomotionDirection"}
exec:
  - N1.Then -> N5.Execute
  - N5.Then -> N8.Execute
  - N8.Then -> N9.Execute
data:
  - N2.Character Velocity 2D -> N4.Velocity
  - N3.World Rotation -> N4.Base Rotation
  - N4.Return Value -> N5.Velocity Locomotion Angle
  - N6.Velocity Locomotion Angle -> N8.Current Locomotion Angle
  - N7.Velocity Locomotion Direction -> N8.Current Direction
  - N8.Return Value -> N9.Velocity Locomotion Direction
notes:
  - "[HOOK:OrientationDataUpdated]"
  - "The enum getter reads the value left by the preceding animation update, or Forward at initialization. The call reads the angle just written by N5."
  - "The engine Calculate Direction node takes actor rotation via World Rotation. Camera rotation is absent from its inputs."
  - "All five literals belong to this call site."
```

```yaml
graph: "${ABP_ASSET}.CalculateLcomotionDirection"
purpose: Keep the previous direction while it passes its retention test, then classify by the base thresholds.
evidence: frame_verified
details: {"Category":"LocmotionData","Access Specifier":"Public","Pure":false,"Thread Safe":true,"Return Value":"E_LocomotionDirections"}
nodes:
  N1: {"type":"Function Entry","name":"Calculate Lcomotion Direction","outputs":{"Current Locomotion Angle":"Float","Backward Min":"Float","Backward Max":"Float","Forward Min":"Float","Forward Max":"Float","Current Direction":"E_LocomotionDirections","Dead Zone":"Float"}}
  N2: {"type":"Sequence","outputs":["Then 0","Then 1"]}
  N3: {"type":"Switch on E_LocomotionDirections","outputs":["Forward","Backward","Right","Left"]}
  N4: {"type":"Get Current Direction","scope":"function input","parameter":"CurrentDirection","pure":true}
  N5: {"type":"-","pure":true}
  N6: {"type":"Get Forward Min","scope":"function input","parameter":"ForwardMin","pure":true}
  N7: {"type":"Get Dead Zone","scope":"function input","parameter":"DeadZone","pure":true}
  N8: {"type":"+","pure":true}
  N9: {"type":"Get Forward Max","scope":"function input","parameter":"ForwardMax","pure":true}
  N10: {"type":"Get Dead Zone","scope":"function input","parameter":"DeadZone","pure":true}
  N11: {"type":"In Range (Float)","pure":true,"inputs":{"Inclusive Min":true,"Inclusive Max":true}}
  N12: {"type":"Get Current Locomotion Angle","scope":"function input","parameter":"CurrentLocomotionAngle","pure":true}
  N13: {"type":"Branch"}
  N14: {"type":"Return Node","inputs":{"Return Value":"Forward"}}
  N15: {"type":"+","pure":true}
  N16: {"type":"Get Backward Min","scope":"function input","parameter":"BackwardMin","pure":true}
  N17: {"type":"Get Dead Zone","scope":"function input","parameter":"DeadZone","pure":true}
  N18: {"type":"<","pure":true}
  N19: {"type":"Get Current Locomotion Angle","scope":"function input","parameter":"CurrentLocomotionAngle","pure":true}
  N20: {"type":"-","pure":true}
  N21: {"type":"Get Backward Max","scope":"function input","parameter":"BackwardMax","pure":true}
  N22: {"type":"Get Dead Zone","scope":"function input","parameter":"DeadZone","pure":true}
  N23: {"type":">","pure":true}
  N24: {"type":"Get Current Locomotion Angle","scope":"function input","parameter":"CurrentLocomotionAngle","pure":true}
  N25: {"type":"OR","pure":true}
  N26: {"type":"Branch"}
  N27: {"type":"Return Node","inputs":{"Return Value":"Backward"}}
  N28: {"type":"-","pure":true}
  N29: {"type":"Get Forward Max","scope":"function input","parameter":"ForwardMax","pure":true}
  N30: {"type":"Get Dead Zone","scope":"function input","parameter":"DeadZone","pure":true}
  N31: {"type":"+","pure":true}
  N32: {"type":"Get Backward Max","scope":"function input","parameter":"BackwardMax","pure":true}
  N33: {"type":"Get Dead Zone","scope":"function input","parameter":"DeadZone","pure":true}
  N34: {"type":"In Range (Float)","pure":true,"inputs":{"Inclusive Min":true,"Inclusive Max":true}}
  N35: {"type":"Get Current Locomotion Angle","scope":"function input","parameter":"CurrentLocomotionAngle","pure":true}
  N36: {"type":"Branch"}
  N37: {"type":"Return Node","inputs":{"Return Value":"Right"}}
  N38: {"type":"-","pure":true}
  N39: {"type":"Get Backward Min","scope":"function input","parameter":"BackwardMin","pure":true}
  N40: {"type":"Get Dead Zone","scope":"function input","parameter":"DeadZone","pure":true}
  N41: {"type":"+","pure":true}
  N42: {"type":"Get Forward Min","scope":"function input","parameter":"ForwardMin","pure":true}
  N43: {"type":"Get Dead Zone","scope":"function input","parameter":"DeadZone","pure":true}
  N44: {"type":"In Range (Float)","pure":true,"inputs":{"Inclusive Min":true,"Inclusive Max":true}}
  N45: {"type":"Get Current Locomotion Angle","scope":"function input","parameter":"CurrentLocomotionAngle","pure":true}
  N46: {"type":"Branch"}
  N47: {"type":"Return Node","inputs":{"Return Value":"Left"}}
  N48: {"type":"<","pure":true}
  N49: {"type":"Get Current Locomotion Angle","scope":"function input","parameter":"CurrentLocomotionAngle","pure":true}
  N50: {"type":"Get Backward Min","scope":"function input","parameter":"BackwardMin","pure":true}
  N51: {"type":">","pure":true}
  N52: {"type":"Get Current Locomotion Angle","scope":"function input","parameter":"CurrentLocomotionAngle","pure":true}
  N53: {"type":"Get Backward Max","scope":"function input","parameter":"BackwardMax","pure":true}
  N54: {"type":"OR","pure":true}
  N55: {"type":"Branch"}
  N56: {"type":"Return Node","inputs":{"Return Value":"Backward"}}
  N57: {"type":"In Range (Float)","pure":true,"inputs":{"Inclusive Min":true,"Inclusive Max":true}}
  N58: {"type":"Get Current Locomotion Angle","scope":"function input","parameter":"CurrentLocomotionAngle","pure":true}
  N59: {"type":"Get Forward Min","scope":"function input","parameter":"ForwardMin","pure":true}
  N60: {"type":"Get Forward Max","scope":"function input","parameter":"ForwardMax","pure":true}
  N61: {"type":"Branch"}
  N62: {"type":"Return Node","inputs":{"Return Value":"Forward"}}
  N63: {"type":">","pure":true,"inputs":{"B":0}}
  N64: {"type":"Get Current Locomotion Angle","scope":"function input","parameter":"CurrentLocomotionAngle","pure":true}
  N65: {"type":"Branch"}
  N66: {"type":"Return Node","inputs":{"Return Value":"Right"}}
  N67: {"type":"Return Node","inputs":{"Return Value":"Left"}}
exec:
  - N1.Then -> N2.Execute
  - N2.Then 0 -> N3.Execute
  - N3.Forward -> N13.Execute
  - N13.True -> N14.Execute
  - N3.Backward -> N26.Execute
  - N26.True -> N27.Execute
  - N3.Right -> N36.Execute
  - N36.True -> N37.Execute
  - N3.Left -> N46.Execute
  - N46.True -> N47.Execute
  - N2.Then 1 -> N55.Execute
  - N55.True -> N56.Execute
  - N55.False -> N61.Execute
  - N61.True -> N62.Execute
  - N61.False -> N65.Execute
  - N65.True -> N66.Execute
  - N65.False -> N67.Execute
data:
  - N4.Current Direction -> N3.Selection
  - N6.Forward Min -> N5.A
  - N7.Dead Zone -> N5.B
  - N9.Forward Max -> N8.A
  - N10.Dead Zone -> N8.B
  - N12.Current Locomotion Angle -> N11.Value
  - N5.Return Value -> N11.Min
  - N8.Return Value -> N11.Max
  - N11.Return Value -> N13.Condition
  - N16.Backward Min -> N15.A
  - N17.Dead Zone -> N15.B
  - N19.Current Locomotion Angle -> N18.A
  - N15.Return Value -> N18.B
  - N21.Backward Max -> N20.A
  - N22.Dead Zone -> N20.B
  - N24.Current Locomotion Angle -> N23.A
  - N20.Return Value -> N23.B
  - N18.Return Value -> N25.A
  - N23.Return Value -> N25.B
  - N25.Return Value -> N26.Condition
  - N29.Forward Max -> N28.A
  - N30.Dead Zone -> N28.B
  - N32.Backward Max -> N31.A
  - N33.Dead Zone -> N31.B
  - N35.Current Locomotion Angle -> N34.Value
  - N28.Return Value -> N34.Min
  - N31.Return Value -> N34.Max
  - N34.Return Value -> N36.Condition
  - N39.Backward Min -> N38.A
  - N40.Dead Zone -> N38.B
  - N42.Forward Min -> N41.A
  - N43.Dead Zone -> N41.B
  - N45.Current Locomotion Angle -> N44.Value
  - N38.Return Value -> N44.Min
  - N41.Return Value -> N44.Max
  - N44.Return Value -> N46.Condition
  - N49.Current Locomotion Angle -> N48.A
  - N50.Backward Min -> N48.B
  - N52.Current Locomotion Angle -> N51.A
  - N53.Backward Max -> N51.B
  - N48.Return Value -> N54.A
  - N51.Return Value -> N54.B
  - N54.Return Value -> N55.Condition
  - N58.Current Locomotion Angle -> N57.Value
  - N59.Forward Min -> N57.Min
  - N60.Forward Max -> N57.Max
  - N57.Return Value -> N61.Condition
  - N64.Current Locomotion Angle -> N63.A
  - N63.Return Value -> N65.Condition
notes:
  - "The input getter nodes read Function Entry parameters by name. They have no incoming data wires."
  - "The editor displays the Return Value pin on each Return Node. Its type is E_LocomotionDirections."
  - "All four switch-branch False pins are open. The active branch ends there and the Sequence advances to Then 1. Any Return Node ends the entire function."
  - "Cosmetic reroutes are represented by their uninterrupted edge. A and B name the upper and lower compact-operator inputs. Return Value names each unlabeled operator output."
```

Evidence: inferred from the verified operators, pin literals and execution order. Let `a` be the signed angle in degrees. The switch evaluates only the test for the previous value.

| Previous direction | Return the same direction while |
| --- | --- |
| Forward | `-70 <= a <= 70` |
| Backward | `a < -110 or a > 110` |
| Right | `30 <= a <= 150` |
| Left | `-150 <= a <= -30` |

After a failed retention test, evaluate in this order:

1. `a < -130 or a > 130` returns `Backward`.
2. `-50 <= a <= 50` returns `Forward`.
3. `a > 0` returns `Right`. The false pin returns `Left`.

This gives the previous direction priority inside overlaps and retains Backward across the signed-angle wrap. The visible graph evaluates every animation update with the planar velocity it receives. It has no speed gate or timer.

### Build directional cycle poses

Import 24 sequences using the exact FBX paths in the catalog from `26 - 25.Cycle.zip`. Use the same animation-only FBX import settings as CORE02 on `${SKELETON}`, with the final `<Stance>/Cycle/<Walk|Jog>` packages. Set EnableRootMotion and Force Root Lock true, Ref Pose root lock, normalized root motion scale true, Linear interpolation and No additive. Supply a usable directional root delta with the selected profile. Preserve `Root Motion from Montages Only` so Character Movement owns translation.

[COURSE_LITERAL] `frame_verified`, 058 00:28-02:53 and 059 00:33-05:19. Create `/Game/ALS/Struct/S_DirectionalAnimations`. The ordered members `Forward`, `Backward`, `Right`, and `Left` are `Anim Sequence` object references. Create `WalkCycleAnimations` and `JogCycleAnimations` on `ABP_Layers`, both of that struct type and in category `Cycle`. The shared class exposes these defaults, with sequence references filled by the children. Keep the existing Idle selection.

Populate the two structs in Class Defaults of the matching child. The tuple order is `Forward, Backward, Right, Left`.

| Linked child | WalkCycleAnimations | JogCycleAnimations |
| --- | --- | --- |
| `ABP_UnArmed` | `MM_Unarmed_Walk_Fwd`, `MM_Unarmed_Walk_Bwd`, `MM_Unarmed_Walk_Right`, `MM_Unarmed_Walk_Left` | `MM_Unarmed_Jog_Fwd`, `MM_Unarmed_Jog_Bwd`, `MM_Unarmed_Jog_Right`, `MM_Unarmed_Jog_Left` |
| `ABP_Pistol` | `MM_Pistol_Walk_Fwd`, `MM_Pistol_Walk_Bwd`, `MM_Pistol_Walk_Right`, `MM_Pistol_Walk_Left` | `MM_Pistol_Jog_Fwd`, `MM_Pistol_Jog_Bwd`, `MM_Pistol_Jog_Right`, `MM_Pistol_Jog_Left` |
| `ABP_Rifle` | `MM_Rifle_Walk_Fwd`, `MM_Rifle_Walk_Bwd`, `MM_Rifle_Walk_Right`, `MM_Rifle_Walk_Left` | `MM_Rifle_Jog_Fwd`, `MM_Rifle_Jog_Bwd`, `MM_Rifle_Jog_Right`, `MM_Rifle_Jog_Left` |

Declare local `SequencePlayer: Sequence Player Reference` in the following thread-safe generated callback. Create its `Context: Anim Update Context` and `Node: Anim Node Reference` inputs through the Sequence Player's On Update binding. The live Crouching placeholder uses the Walking sequence and lean coordinate until CORE07 installs the dedicated bank. Evidence for the final three-way selector is `frame_verified` in 220. The fallback is an integration binding.

```yaml
graph: "${LAYER_PARENT}.Cycle on Update"
section: Sequence selection patch
purpose: Choose a directional walk or jog clip and update the existing Sequence Player with inertial blending.
evidence: frame_verified
nodes:
  N1: {type: Function Entry, outputs: [Context, Node]}
  N2: {type: Convert to Sequence Player, pure: true}
  N3: {type: Set Sequence Player, variable: Sequence Player}
  N4: {type: Get function input, parameter: Context}
  N5: {type: Get Sequence Player, variable: Sequence Player}
  N6: {type: Get Walk Cycle Animations, variable: WalkCycleAnimations}
  N7: {type: Break S_DirectionalAnimations}
  N8: {type: Property Access, path: GetABPBase.Velocity Locomotion Direction, call_site_label: Pre-Event Graph}
  N9: {type: Select, input_type: Anim Sequence, index_from: VelocityLocomotionDirection}
  N10: {type: Get Jog Cycle Animations, variable: JogCycleAnimations}
  N11: {type: Break S_DirectionalAnimations}
  N12: {type: Property Access, path: GetABPBase.Velocity Locomotion Direction, call_site_label: Pre-Event Graph}
  N13: {type: Select, input_type: Anim Sequence, index_from: VelocityLocomotionDirection}
  N14: {type: Property Access, path: GetABPBase.Current Gate, call_site_label: Pre-Event Graph}
  N15: {type: Select, input_type: Anim Sequence, index_from: CurrentGate}
  N16: {type: Set Sequence with Inertial Blending, inputs: {Blend Time: 0.2}}
  N17: {type: Return Node}
exec:
  - N1.Then -> N3.Execute
  - N3.Then -> N16.Execute
  - N16.Then -> N17.Execute
data:
  - N1.Node -> N2.Node
  - N2.Sequence Player -> N3.Sequence Player
  - N4.Context -> N16.Update Context
  - N5.Sequence Player -> N16.Sequence Player
  - N6.Walk Cycle Animations -> N7.S Directional Animations
  - N7.Forward -> N9.Forward
  - N7.Backward -> N9.Backward
  - N7.Right -> N9.Right
  - N7.Left -> N9.Left
  - N8.Return Value -> N9.Index
  - N10.Jog Cycle Animations -> N11.S Directional Animations
  - N11.Forward -> N13.Forward
  - N11.Backward -> N13.Backward
  - N11.Right -> N13.Right
  - N11.Left -> N13.Left
  - N12.Return Value -> N13.Index
  - N9.Return Value -> N15.Walking
  - N9.Return Value -> N15.Crouching
  - N13.Return Value -> N15.Jogging
  - N14.Return Value -> N15.Index
  - N15.Return Value -> N16.Sequence
notes:
  - "[HOOK:ResolveCycleSequence]"
  - "[COURSE_LITERAL] Context is the input getter for the callback. Sequence Player is the local variable written by the conversion."
  - "Use a Return Node after N16 as defined for this callback in episodes 036-038. Crouching temporarily selects the Walking bank pending CORE07."
```

[COURSE_LITERAL] `frame_verified`, 060 00:39-05:58 and 061 00:50-03:20. `Edit > Plugins > Animation Warping` is checked. Restart after enabling it if needed. Resolve bone roles through the execution protocol.

Set `Orientation Warping` to `Graph`. Expose `Locomotion Angle` and use the unquantized signed locomotion angle from the upstream solver. Set `Min Root Motion Speed Threshold = 10.0`, `Locomotion Angle Delta Threshold = 90.0`, `Rotation Axis = Z`, `Distributed Bone Orientation Alpha = 0.5`, and `Rotation Interp Speed = 10.0`. Use the ordered `${BONES_SPINE}` array, `${BONE_IK_FOOT_ROOT}`, and the two `IK Foot Bones` in left/right order. `Debug Draw Scale = 1.0` and `Enable Debug Draw` is clear. The three node function callbacks are `None`.

Set `Stride Warping` to `Graph` and expose `Locomotion Speed`. Use `Min Root Motion Speed Threshold = 10.0`, `${BONE_PELVIS}`, and `${BONE_IK_FOOT_ROOT}`. Configure `Foot Definitions` in this order.

| Index | IK Foot Bone | FK Foot Bone | Thigh Bone |
| --- | --- | --- | --- |
| 0 | `${BONE_IK_FOOT_L}` | `${BONE_FK_FOOT_L}` | `${BONE_THIGH_L}` |
| 1 | `${BONE_IK_FOOT_R}` | `${BONE_FK_FOOT_R}` | `${BONE_THIGH_R}` |

Enable `Orient Stride Direction Using Floor Normal`, `Compensate IK Using FK Thigh Rotation`, and `Clamp IK Using FK Limits`. Internal fields of `Stride Scale Modifier`, `Pelvis IK Foot Solver`, `Floor Normal Direction` and `Gravity Direction` are `unobserved`. Start with the target engine's new-node values and compare floor contact at walk/jog speeds before fitting these fields. For a different skeleton, trace the spine between pelvis and shoulder branch and match each leg's thigh, deform foot and IK target on the same side.

The course class defaults show `Root Motion from Montages Only`. Preserve the inherited mode. The locomotion clips supply root deltas for pose warping and the character movement system owns translation. `EnableRootMotion` is true in the sampled cycle clip tooltips. For clip settings whose Details were closed, read the corresponding upstream asset and check root-delta availability during a full stride. Cycle Sequence Player serialized clip fallback, loop flag, rate, start position and sync details are `unobserved` here. Use the verified upstream dynamic sequence binding, looping and start at zero as recorded in the CycleLayer block.

[COURSE_LITERAL] `frame_verified`, 062 02:00-05:44. Import the three archived FBXs as animations into the course folder `/Game/ALS/Animations/Rifle/Lean`, or bind equivalents under `${ANIM_ROOT}`. Match the `assets.json` names, including `MM_Rifle_Jog_Leans_Left`. In `FBX Import Options` select `${SKELETON}`, `Animation Length = Exported Time`, zero import translation and rotation, `Import Uniform Scale = 1.0`, `Convert Scene = true`, `Force Front XAxis = false`, `Convert Scene Unit = false`. Use `Import All`.

Set all three animation sequences to `Additive Anim Type = Local Space`, `Base Pose Type = Selected animation frame`, `Base Pose Animation = MM_Rifle_Jog_Lean_Center`, `Ref Frame Index = 0`, `EnableRootMotion = false`, and `Root Motion Root Lock = Ref Pose`. The center references its own frame 0 and supplies the neutral additive sample. The imported center shows a 30 fps source, one sampled frame, two sampled keys and sequence length `0.033333` seconds. The sequence timelines show `Curves (0)` and an empty notify track. For replacement assets use one neutral reference pose and mirrored side offsets evaluated against the same neutral frame. Compare the additive preview on the default locomotion loop and verify hands maintain their intended local poses.

[COURSE_LITERAL] `frame_verified`, 063 01:18-05:36. Create `/Game/ALS/BlendSpaces/BS_lean` as a 2D `Blend Space` on `${SKELETON}`.

| Axis | Min | Max | Grid Divisions | Snap to Grid | Wrap Input | Smoothing Time (s) | Smoothing Type | Damping Ratio | Max Speed |
| --- | ---: | ---: | ---: | --- | --- | ---: | --- | ---: | ---: |
| Horizontal `LeanAngle` | -90.0 | 90.0 | 2 | true | false | 0.5 | Spring Damper | 1.0 | 0.0 |
| Vertical `Gate` | 0.0 | 1.0 | 2 | true | false | 0.5 | Spring Damper | 1.0 | 0.0 |

| LeanAngle | Gate | AnimSequence |
| ---: | ---: | --- |
| 0.0 | 0.0 | `MM_Rifle_Jog_Lean_Center` |
| 0.0 | 0.5 | `MM_Rifle_Jog_Lean_Center` |
| 0.0 | 1.0 | `MM_Rifle_Jog_Lean_Center` |
| -90.0 | 1.0 | `MM_Rifle_Jog_Leans_Left` |
| 90.0 | 1.0 | `MM_Rifle_Jog_Lean_Right` |

The three center instances and the two side slots are visible together. Coordinates follow the snapped two-division axes, with the `(90, 1)` tooltip visible during placement. Per-sample editing fields are `unobserved`. Add the samples by snapping and keep the editor-created sample settings. Set `Use Grid = false`, `Preferred Triangulation Direction = Tangential`, `Axis to Scale Animation = None`, both analysis axis functions `None`, sample `Weight Speed = 0.0`, sample `Smoothing = true`, `Allow Mesh Space Blending = false`, and keep the empty `Per Bone Overrides` array in `Manual Per Bone Override` mode. `Loop = true`. The course `Preview Base Pose` is `MM_Pistol_Jog_Fwd`. A matching unarmed forward jog can supply the editor preview in the default profile. `Notify Trigger Mode = Highest Weighted Animation`.

```yaml
graph: "${LAYER_PARENT}.CycleLayer"
purpose: Add local-space yaw-driven lean before orientation and stride correction.
evidence: frame_verified
nodes:
  N1: {type: Sequence Player, inputs: {Sequence: None, Loop Animation: true, Start Position: 0.0}, details: {Sequence Exposure: Dynamic, On Update: Cycle on Update}}
  N2: {type: Property Access, path: GetABPBase.Current Gate, call_site_label: Pre-Event Graph}
  N3: {type: Select, inputs: {Walking: 0.2, Jogging: 1.0, Crouching: 0.2}}
  N4: {type: Property Access, path: GetABPBase.Lean Angle, call_site_label: Pre-Event Graph}
  N5: {type: Blendspace Player, asset: /Game/ALS/BlendSpaces/BS_lean, details: {Method: Do Not Sync, Group Name: None, Group Role: Can be Leader}}
  N6: {type: Apply Additive, inputs: {Alpha: 1.0}}
  N7: {type: Local To Component}
  N8: {type: Property Access, path: GetABPBase.Velocity Locomotion Angle}
  N9: {type: Orientation Warping, inputs: {Alpha: 1.0}, details: {Mode: Graph}}
  N10: {type: Property Access, path: GetABPBase.Character Velocity 2D, call_site_label: Pre-Event Graph}
  N11: {type: Vector Length XY, pure: true}
  N12: {type: Stride Warping, inputs: {Alpha: 1.0}, details: {Mode: Graph}}
  N13: {type: Component To Local}
  N14: {type: Output Pose, layer: CycleLayer}
exec: []
data:
  - N1.Pose -> N6.Base
  - N2.Return Value -> N3.Index
  - N3.Return Value -> N5.Gate
  - N4.Return Value -> N5.LeanAngle
  - N5.Pose -> N6.Additive
  - N6.Pose -> N7.Pose
  - N7.Pose -> N9.Component Pose
  - N8.Return Value -> N9.Locomotion Angle
  - N9.Pose -> N12.Component Pose
  - N10.Return Value -> N11.A
  - N11.Return Value -> N12.Locomotion Speed
  - N12.Pose -> N13.Pose
  - N13.Pose -> N14.Pose
notes:
  - "The two warping controls share a component-space segment. Pose denotes an unlabeled pose pin."
  - "The vertical blend input is a gait coordinate. Apply Additive.Alpha is fixed at 1.0."
  - "In the recorded Blendspace Player, Tag and all three node function callbacks are None."
```

### Install development diagnostics

Create `/Game/ALS/Struct/S_DebugOptions` with Boolean fields `ShowLocomotionData` and `ShowGateData`, both false. Add host `DebugOptions` in `01.Debug` with both class defaults false for neutral PIE. CORE04 adds `DistanceMatching` as a third checkbox. Diagnostics have no gameplay writes except the explicitly bound development time-dilation keys.

[COURSE_LITERAL] Make the helpers public, impure and in Category `01.Debug`, with the named input types above and no value outputs. Compact conversion-node names and unlabeled pin IDs below are semantic authoring labels, inferred from the visible source and destination pin types. Use the editor's automatic pin conversions. Development Only is visible on `Print String`, `Draw Debug Arrow` and `Draw Debug String`.

```yaml
graph: "${ABP_ASSET}.DebugPrintEnum"
purpose: Format the caller-supplied enum display string and update a keyed screen entry.
evidence: frame_verified
nodes:
  N1: {type: Function Entry, name: Debug Print Enum, outputs: {Key: Name, Value: String}}
  N2: {type: Format Text, pure: true, inputs: {Format: "{Name} = {Value}"}}
  N3: {type: Text to String, pure: true}
  N4: {type: Print String, inputs: {Print to Screen: true, Print to Log: true, Duration: 2.0, Text Color: unobserved}}
exec:
  - N1.Then -> N4.Execute
data:
  - N1.Key -> N2.Name
  - N1.Value -> N2.Value
  - N2.Result -> N3.In Text
  - N3.Return Value -> N4.In String
  - N1.Key -> N4.Key
notes:
  - "039 05:43-05:50. Format Text accepts Name directly here."
  - "Text Color numeric channels are unobserved. Preserve the cyan default from a fresh Print String node in the target engine."
```

```yaml
graph: "${ABP_ASSET}.DebugPrintFloat"
purpose: Format a float as a keyed colorized screen entry.
evidence: frame_verified
nodes:
  N1: {type: Function Entry, name: Debug Print Float, outputs: {Name: String, Value: Float, Text Color: Linear Color}}
  N2: {type: Format Text, pure: true, inputs: {Format: "{Name} = {Value}"}}
  N3: {type: Text to String, pure: true}
  N4: {type: String to Name, pure: true}
  N5: {type: Print String, inputs: {Print to Screen: true, Print to Log: true, Duration: 2.0}}
exec:
  - N1.Then -> N5.Execute
data:
  - N1.Name -> N2.Name
  - N1.Value -> N2.Value
  - N2.Result -> N3.In Text
  - N3.Return Value -> N5.In String
  - N1.Name -> N4.In String
  - N4.Return Value -> N5.Key
  - N1.Text Color -> N5.Text Color
notes:
  - "040 03:07. The editor displays the internal parameter TextColor as Text Color."
  - "Use a stable distinct non-None key per screen row. Keying replaces screen messages while Print to Log is still enabled."
```

```yaml
graph: "${ABP_ASSET}.DebugDrawVector"
purpose: Draw a capped vector on world Z=0 and label its endpoint.
evidence: frame_verified
nodes:
  N1: {type: Function Entry, name: Debug Draw Vector, outputs: {Vector: Vector, Line Color: Linear Color, Text: String}}
  N2: {type: Get World Location, variable: worldLocation, pure: true}
  N3: {type: Multiply, kind: Vector by Vector, pure: true, inputs: {B: [1.0, 1.0, 0.0]}}
  N4: {type: Vector Clamp Size Max, pure: true, inputs: {Max: 100.0}}
  N5: {type: Get World Location, variable: worldLocation, pure: true}
  N6: {type: Add, kind: Vector plus Vector, pure: true}
  N7: {type: Multiply, kind: Vector by Vector, pure: true, inputs: {B: [1.0, 1.0, 0.0]}}
  N8: {type: Get Line Color, source: function input LineColor, pure: true}
  N9: {type: Draw Debug Arrow, inputs: {Arrow Size: 5.0, Duration: 0.0, Thickness: 3.0}}
  N10: {type: Get Text, source: function input Text, pure: true}
  N11: {type: Get Line Color, source: function input LineColor, pure: true}
  N12: {type: Draw Debug String, inputs: {Test Base Actor: null, Duration: 0.0}}
exec:
  - N1.Then -> N9.Execute
  - N9.Then -> N12.Execute
data:
  - N2.World Location -> N3.A
  - N3.Return Value -> N9.Line Start
  - N1.Vector -> N4.A
  - N4.Return Value -> N6.A
  - N5.World Location -> N6.B
  - N6.Return Value -> N7.A
  - N7.Return Value -> N9.Line End
  - N7.Return Value -> N12.Text Location
  - N8.Line Color -> N9.Line Color
  - N10.Text -> N12.Text
  - N11.Line Color -> N12.Text Color
notes:
  - "042 03:37-04:47 and 043 01:27-01:37. The LineColor and Text getters read function parameters."
  - "Vector literals are per-axis fields of the unsplit B pins."
  - "Clamp the full input Vector before addition. Masking the start and end enforces absolute world Z=0 at both endpoints."
```

```yaml
graph: "${ABP_ASSET}.Debug"
purpose: Independently gate locomotion and gate-state outputs per animation update.
evidence: frame_verified
nodes:
  N1: {type: Function Entry, name: Debug}
  N2: {type: Sequence, outputs: [Then 0, Then 1]}
  N3: {type: Get Debug Options, variable: DebugOptions, pure: true}
  N4: {type: Break S_DebugOptions, pure: true, outputs: [Show Locomotion Data, Show Gate Data]}
  N5: {type: Branch}
  N6: {type: Get Character Velocity 2D, variable: CharacterVelocity2D, pure: true}
  N7: {type: Vector Length XY, pure: true}
  N8: {type: Debug Print Float, inputs: {Target: self, Name: Velocity, Text Color: {R: 1.0, G: 0.91304, B: 0.0, A: 1.0}}}
  N9: {type: Get Character Velocity, variable: CharacterVelocity, pure: true}
  N10: {type: Debug Draw Vector, inputs: {Target: self, Text: Velocity, Line Color: {R: 1.0, G: 0.971643, B: 0.0, A: 1.0}}}
  N11: {type: Get Debug Options, variable: DebugOptions, pure: true}
  N12: {type: Break S_DebugOptions, pure: true, outputs: [Show Locomotion Data, Show Gate Data]}
  N13: {type: Branch}
  N14: {type: Get Current Gate, variable: CurrentGate, pure: true}
  N15: {type: Enum to String, pure: true, enum: E_Gate}
  N16: {type: Debug Print Enum, inputs: {Target: self, Key: Current Gate}}
exec:
  - N1.Then -> N2.Execute
  - N2.Then 0 -> N5.Execute
  - N5.True -> N8.Execute
  - N8.Then -> N10.Execute
  - N2.Then 1 -> N13.Execute
  - N13.True -> N16.Execute
data:
  - N3.Debug Options -> N4.S Debug Options
  - N4.Show Locomotion Data -> N5.Condition
  - N6.Character Velocity 2D -> N7.A
  - N7.Return Value -> N8.Value
  - N9.Character Velocity -> N10.Vector
  - N11.Debug Options -> N12.S Debug Options
  - N12.Show Gate Data -> N13.Condition
  - N14.Current Gate -> N15.Enumerator
  - N15.Return Value -> N16.Value
notes:
  - "044 03:11-04:41. Both Branch False pins terminate their paths. Then 1 remains independent of the Then 0 outcome."
  - "The screen line prints unclamped XY speed. The arrow uses the full CharacterVelocity with the literal label Velocity."
```

```yaml
graph: "${ABP_ASSET}.EventGraph"
section: Animation update debug dispatch
purpose: Call the debug dispatcher from the regular animation update.
evidence: frame_verified
nodes:
  N1: {type: Event Blueprint Update Animation, outputs: [Delta Time X]}
  N2: {type: Debug, inputs: {Target: self}}
exec:
  - N1.Then -> N2.Execute
data: []
notes:
  - "044 05:02. The helper calls are inside Debug. Delta Time X is unconnected."
```

```yaml
graph: "${ABP_ASSET}.Debug"
section: Patch locomotion diagnostics
purpose: Append angle and enum text to the existing locomotion debug path.
evidence: frame_verified
nodes:
  N1: {"type":"Debug Draw Vector","existing":true,"inputs":{"Target":"self","Text":"Velocity"}}
  N2: {"type":"Get Velocity Locomotion Angle","variable":"VelocityLocomotionAngle","pure":true}
  N3: {"type":"Debug Print Float","inputs":{"Target":"self","Name":"VelocityLocomotionAngle","Text Color":{"R":0,"G":1,"B":0.16453,"A":1}}}
  N4: {"type":"Get Velocity Locomotion Direction","variable":"VelocityLocomotionDirection","pure":true}
  N5: {"type":"Enum to String","pure":true,"enum":"E_LocomotionDirections"}
  N6: {"type":"Debug Print Enum","inputs":{"Target":"self","Key":"VelocityLocomotionDirection"}}
exec:
  - N1.Then -> N3.Execute
  - N3.Then -> N6.Execute
data:
  - N2.Velocity Locomotion Angle -> N3.Value
  - N4.Velocity Locomotion Direction -> N5.Enumerator
  - N5.Return Value -> N6.Value
notes:
  - "[HOOK:ExistingDebugContinuation]"
  - "Use the existing Show Locomotion Data branch ending in Debug Draw Vector. Keep the independent Show Gate Data branch above."
  - "Text Color uses the linear RGBA readout shown in the editor picker. The matching displayed Hex Linear is 00FF2AFF and Hex sRGB is 00FF71FF."
```

[COURSE_LITERAL] Author two debug key events in the course Character's Event Graph. Each shows `Execute when Paused` unchecked and all four modifier checkboxes off. Add two separate setters with world context implicit. This diagnostic owns the world's time dilation while active. On composition, route it through the world time owner if another feature also sets the same value. The course resets the world to exactly 1.0 on Num +.

```yaml
graph: "${CHAR_BP}.EventGraph"
section: Slow motion debug keys
purpose: Slow and restore global game time from independent keypad events.
evidence: frame_verified
nodes:
  N1: {type: "Debug Key Num -", settings: {Input Key: "Num -", Execute when Paused: false, Control: false, Alt: false, Shift: false, Command: false}, outputs: [Pressed, Released, Key, Action Value]}
  N2: {type: Set Global Time Dilation, inputs: {Time Dilation: 0.1}}
  N3: {type: "Debug Key Num +", settings: {Input Key: "Num +", Execute when Paused: false, Control: false, Alt: false, Shift: false, Command: false}, outputs: [Pressed, Released, Key, Action Value]}
  N4: {type: Set Global Time Dilation, inputs: {Time Dilation: 1.0}}
exec:
  - N1.Pressed -> N2.Execute
  - N3.Pressed -> N4.Execute
data: []
notes:
  - "045 00:27-00:58. Leave both Released, Key and Action Value outputs unconnected."
```

## VERIFY

- [A] Compile `${ABP_ASSET}` and read back the thread-safe flags, Property Access binding, update call order, enum default, call-site literals and both inclusive flags on each of the four `In Range (Float)` nodes.
- [A] With the course literals, call the classifier with the tuple order `(Current Direction, Current Locomotion Angle)`. Verify `(Forward, 70) -> Forward`, `(Forward, 71) -> Right`, `(Right, 30) -> Right`, `(Right, 29) -> Forward`, `(Right, 150) -> Right`, `(Right, 151) -> Backward`, `(Left, -150) -> Left`, `(Left, -151) -> Backward`, `(Left, -30) -> Left` and `(Left, -29) -> Forward`.
- [A] Check strict rear endpoints with `(Backward, 111) -> Backward`, `(Backward, 110) -> Right`, `(Backward, -111) -> Backward` and `(Backward, -110) -> Left`. Check `(Backward, 180)` and `(Backward, -180)` both return Backward.
- [A] Force fallthrough using `(Backward, -50) -> Forward`, `(Backward, 50) -> Forward`, `(Left, 130) -> Right` and `(Right, -130) -> Left`.
- [M] Run with `DebugOptions.ShowLocomotionData` enabled and fixed actor facing. Confirm the green `VelocityLocomotionAngle` line and the `VelocityLocomotionDirection` line read approximately `0/Forward`, `90/Right`, `-90/Left` and `±180/Backward` on cardinal movement. Sweep an analog stick slowly across a base threshold, then across its extended boundary. Check that the direction changes only upon leaving its retention region. Pose selection based on the enum is downstream of this unit.

- [A] Compile the shared layer, base ABP and each linked child. Read back all eight assigned sequence references per child and the two parent variable categories. Select a Walking/Jogging and direction combination and trace the corresponding sequence into `Set Sequence with Inertial Blending`.
- [A] Read back the five blend coordinates, axis flags and smoothing values. Confirm the pose edges local additive -> local-to-component -> Orientation Warping -> Stride Warping -> component-to-local -> Output Pose.
- [A] On an ordinary update with current yaw `14`, prior yaw `9` and `DeltaTime = 0.05`, the requested angle before smoothing is `20` in Forward, `-20` in Backward and `0` in either lateral state. Confirm the `Clamp Angle` bounds and direction Select literals by node readback.
- [M] In PIE, run the four cardinal directions for Walking and Jogging. Repeat with the recorded animation pose banks if installed. For approximately ±45 degrees, compare velocity direction to the lower-body travel while the upper body retains facing. Inspect ground contact at a steady walk and jog and during a speed change.
- [M] Turn during forward and backward cycling. Observe the lean side flip for equivalent yaw input in Backward, weaker blend coordinates for Walking, and neutral lean at steady yaw. In a lateral cycle check the angle target settles toward zero. Confirm the live angle binding and the removal of the temporary logging branch.

- [A] Verify `GetCharacterStates` still executes after orientation. Confirm the inertial setter receives the current Context and the state body resolves the linked implementation.
- [M] Test the two debug checkboxes independently and together. In an isolated PIE world press Num -, release it, then press Num +. Observe 0.1, 0.1 and 1.0.
