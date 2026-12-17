# CORE06 Implement root yaw offset and turn in place

## META

```yaml
spec: UE5-SPEC/2.0
id: CORE06
required: true
domain: root_yaw_and_turn_in_place
source_episodes: [107, 108, 109, 110, 111, 112, 113, 114, 115, 116, 117, 118, 119, 120, 121, 122, 123, 124, 125, 126, 127, 128, 129, 130, 131, 132, 133, 148, 149, 150, 151, 152]
target_engine: "UE 5.4+"
profile_mode: parameterized
```

## REQUIRES

- `CORE01` profile bindings ${ABP_ASSET}, ${LAYER_PARENT}, ${SKEL_MESH}, ${SKELETON}, ${ANIM_ROOT} and ${BONE_ROOT}. Use the UE5 template mannequin and its matching Unarmed linked child for PROFILE_DEFAULT.
- `CORE02` supplies `ALI_Lyra.IdleLayer`, linked classes, host `Inertialization`, `Get Character States` and the published `E_Gate` values including `Crouching`. The class and gate contracts remain valid with an Unarmed-only configuration.
- `CORE03` supplies `Get Rotation Data`, `Update Orientation Data`, the Cycle orientation warp and `Debug` utilities. `CORE04` supplies the Start and Stop orientation warp and `S_DebugOptions.DistanceMatching`.

## PROVIDES

- `E_RootYawOffsetMode`, `RootYawOffset`, `RootYawOffsetMode`, `RootYawOffsetSpringState`, `VelocityLocomotionAngleWithOffset` and `ShowRootYawOffset`.
- `SetRootYawOffset`, `UpdateRootYawOffset`, `UpdateIdleState` and `ProccessTurnYawCurve` on the host. Actor and capsule yaw stay with the character controller.
- `IdleSM` with `TurnInPlaceEntry` and `TurnInPlaceRecovery`, the standing/crouch class bindings and the paired `root_rotation_Z` and `IsTurning` curves.

## ASSETS_USED

- `core.abp.base`, `core.abp.layers`, `core.abp.pistol`, `core.abp.rifle`
- `core.abp.unarmed`, `core.ali.lyra`, `core.anim.pistol_idle_ads`, `core.anim.rifle_idle_ads`
- `core.anim.unarmed_idle_ready`, `core.characters.abp_manny_postprocess`, `core.characters.sk_mannequin`, `core.characters.skm_manny`
- `core.crouch.pistol.turnleft_180`, `core.crouch.pistol.turnleft_90`, `core.crouch.pistol.turnright_180`, `core.crouch.pistol.turnright_90`
- `core.crouch.rifle.turnleft_180`, `core.crouch.rifle.turnleft_90`, `core.crouch.rifle.turnright_180`, `core.crouch.rifle.turnright_90`
- `core.crouch.unarmed.turnleft_180`, `core.crouch.unarmed.turnleft_90`, `core.crouch.unarmed.turnright_180`, `core.crouch.unarmed.turnright_90`
- `core.enum.gate`, `core.enum.root_yaw_offset_mode`, `core.modifier.root_yaw_extract`, `core.profile.template_manny`
- `core.profile.template_skeleton`, `core.struct.debug_options`, `core.turn.pistol.left180`, `core.turn.pistol.left90`
- `core.turn.pistol.right180`, `core.turn.pistol.right90`, `core.turn.rifle.left180`, `core.turn.rifle.left90`
- `core.turn.rifle.right180`, `core.turn.rifle.right90`, `core.turn.unarmed.left180`, `core.turn.unarmed.left90`
- `core.turn.unarmed.right180`, `core.turn.unarmed.right90`

## SPEC

### Import and lock the turn sequences

[COURSE_LITERAL] 107 01:06-02:45, `frame_verified`. Import each stance's `TurnInPlace` FBX folder as Animation Sequences inside `${ANIM_ROOT}/<Stance>/TurnInPlace`. Preserve the FBX stems. Use the exact archive member mapping in `assets.json`. In `FBX Import Options` choose `${SKELETON}` and use `Import All` for each group. Visible settings are `Animation Length = Exported Time`, `Import Translation = (0, 0, 0)`, `Import Rotation = (0, 0, 0)`, `Import Uniform Scale = 1.0`, `Convert Scene = true`, `Force Front XAxis = false`, and `Convert Scene Unit = false`. Use the FBX's axis metadata and let Convert Scene apply the conversion. The Pistol sample is Y-UP (RH) and Rifle/Unarmed samples are Z-UP (RH).

Filter `turn` under Animations, select the twelve new sequences, then open `Asset Actions > Edit Selection in Property Matrix`. Under `RootMotion` set `EnableRootMotion = true` and `Force Root Lock = true`, then save. The multiple selection shows `Root Motion Root Lock = Ref Pose` and `Use Normalized Root Motion Scale = true`. The rows also show `Additive Anim Type = No additive`, `Interpolation = Linear`, `Retarget Source = None`, `Retarget Source Asset = None`, and `Parent Asset = None`. Preserve those settings. The `MM_Pistol_TurnLeft_90` preview shows 30 fps, an empty visible Notify track `1`, `Curves (0)`, the `${BONE_PELVIS}` attribute group and timeline endpoint index 51. Serialized lengths, advanced import flags and unexpanded tracks are `unobserved`. Use exported timing and read sequence length and track contents after import.

### Define the mode and member data

[COURSE_LITERAL] 109-116. Create Blueprint Enumeration `/Game/ALS/Enums/E_RootYawOffsetMode`. Enter the display names in this order: `Accumulate`, `BelndOut`, `Hold`. Use `BelndOut` exactly when reproducing the course. Match pins by display entry, since UE assigns internal enumerator IDs.

| Member on `${ABP_ASSET}` | UE type | Category | Default/readback |
| --- | --- | --- | --- |
| `RootYawOffset` | Float | `RootYawOffset` | Use 0.0 for an initially aligned mesh. See default evidence boundary. |
| `RootYawOffsetMode` | `E_RootYawOffsetMode` | `RootYawOffset` | `Accumulate` is the last observed class selection. The runtime reset is `BelndOut`. |
| `RootYawOffsetSpringState` | Float Spring State | `Default` at creation | Persistent member initialized by UE. |
| `VelocityLocomotionAngleWithOffset` | Float | `Default` at creation | Written in the normal orientation update before layer use. |

The member Details show Replication `None` and unchecked Instance Editable, Blueprint Read Only, Expose on Spawn and Private. Serialized float defaults and Spring State fields are `unobserved` (evidence: unobserved). Read them from class defaults when a project is available. For reconstruction use the engine's fresh member defaults, check a neutral spawn, and persist the same Spring State by reference over all evaluations of the spring.

### Insert the root-pose rotation

[HOOK:LocomotionPose] The raw LocomotionSM output is the insertion point for later pose layers. [HOOK:InertializedPose] Keep a single final receiver ahead of Rotate Root Bone. Reconnect its Source when adding layers.

[COURSE_LITERAL] 108 00:29-02:00, 109 00:14-00:30, 113 00:15-00:30. Pin labels use the editor's display form. Unlabeled execution and pose pins use `Execute`, `Then` and `Pose`.

```yaml
graph: "${ABP_ASSET}.AnimGraph"
section: Locomotion output
purpose: Apply the yaw compensation to the evaluated root pose.
evidence: frame_verified
nodes:
  N1: {type: State Machine, name: LocomotionSM, existing: true}
  N2: {type: Inertialization, existing: true}
  N3: {type: Rotate Root Bone, inputs: {Pitch: 0.0, Mesh To Component: {X: 0.0, Y: 0.0, Z: 0.0}}}
  N4: {type: Get Root Yaw Offset, variable: RootYawOffset, pure: true}
  N5: {type: Output Pose, name: AnimGraph, existing: true}
exec: []
data:
  - N1.Pose -> N2.Source
  - N2.Pose -> N3.Base Pose
  - N4.Root Yaw Offset -> N3.Yaw
  - N3.Pose -> N5.Result
```

### Consume the mode and update the offset

[COURSE_LITERAL] 109 01:08-01:20, 110 02:25-04:34, 113 02:45-03:08, 114 00:27-02:15, 115 00:08-04:03. The existing `Get Rotation Data` sets `Delta Actor Yaw` from numeric subtraction `Actor Yaw - Last Frame Actor Yaw`. The node's output also feeds a separate divide-by-`Delta Time` path for existing rotation logic. The offset path reads `Delta Actor Yaw` in degrees per update directly.

```yaml
graph: "${ABP_ASSET}.Set Root Yaw Offset"
purpose: Normalize the input angle before the shared offset write.
evidence: frame_verified
details: {Category: Default, Access Specifier: Public, Pure: false, Thread Safe: true}
nodes:
  N1: {type: Function Entry, name: Set Root Yaw Offset, outputs: {Angle: Float}}
  N2: {type: Normalize Axis, pure: true}
  N3: {type: Set Root Yaw Offset, kind: variable_set, variable: RootYawOffset}
exec:
  - N1.Then -> N3.Execute
data:
  - N1.Angle -> N2.Angle
  - N2.Return Value -> N3.Root Yaw Offset
```

```yaml
graph: "${ABP_ASSET}.Update Root Yaw Offset"
purpose: Apply the requested offset mode, then seed the fallback for the next update.
evidence: frame_verified
details: {Category: RootYawOffset, Access Specifier: Public, Pure: false, Thread Safe: true}
nodes:
  N1: {type: Function Entry, name: Update Root Yaw Offset, outputs: {Delta Time: Float}}
  N2: {type: Sequence, outputs: [Then 0, Then 1, Then 2]}
  N3: {type: Get Root Yaw Offset Mode, variable: RootYawOffsetMode, pure: true}
  N4: {type: Equal (Enum), pure: true, inputs: {B: Accumulate}}
  N5: {type: Branch}
  N6: {type: Get Root Yaw Offset, variable: RootYawOffset, pure: true}
  N7: {type: Get Delta Actor Yaw, variable: DeltaActorYaw, pure: true, existing: true}
  N8: {type: Multiply, pure: true, inputs: {B: -1.0}}
  N9: {type: Add, pure: true}
  N10: {type: Set Root Yaw Offset, kind: function_call, inputs: {Target: self}}
  N11: {type: Get Root Yaw Offset Mode, variable: RootYawOffsetMode, pure: true}
  N12: {type: Equal (Enum), pure: true, inputs: {B: BelndOut}}
  N13: {type: Branch}
  N14: {type: Get Root Yaw Offset, variable: RootYawOffset, pure: true}
  N15: {type: Get Root Yaw Offset Spring State, variable: RootYawOffsetSpringState, pure: true}
  N16: {type: Float Spring Interp, inputs: {Target: 0.0, Stiffness: 80.0, Critical Damping Factor: 1.0, Mass: 1.0, Target Velocity Amount: 0.5}, by_reference: [Spring State]}
  N17: {type: Set Root Yaw Offset, kind: function_call, inputs: {Target: self}}
  N18: {type: Set Root Yaw Offset Mode, variable: RootYawOffsetMode, inputs: {Root Yaw Offset Mode: BelndOut}}
exec:
  - N1.Then -> N2.Execute
  - N2.Then 0 -> N5.Execute
  - N5.True -> N10.Execute
  - N2.Then 1 -> N13.Execute
  - N13.True -> N16.Execute
  - N16.Then -> N17.Execute
  - N2.Then 2 -> N18.Execute
data:
  - N3.Root Yaw Offset Mode -> N4.A
  - N4.Return Value -> N5.Condition
  - N6.Root Yaw Offset -> N9.A
  - N7.Delta Actor Yaw -> N8.A
  - N8.Return Value -> N9.B
  - N9.Return Value -> N10.Angle
  - N11.Root Yaw Offset Mode -> N12.A
  - N12.Return Value -> N13.Condition
  - N14.Root Yaw Offset -> N16.Current
  - N15.Root Yaw Offset Spring State -> N16.Spring State
  - N1.Delta Time -> N16.Delta Time
  - N16.Return Value -> N17.Angle
notes:
  - "N1.Delta Time uses the Float input named DeltaTime in Details. The function-parameter getter displays Delta Time."
  - "The two Branch False pins are open. Hold skips both writes for the consumed update."
  - "Run Then 2 after both tests. It writes the fallback every update. Idle reasserts Accumulate on its pose update."
  - "Spring advanced pins are unobserved. Expand them on the target UE version, keep the defaults and verify a smooth return from positive and negative offsets."
```

```yaml
graph: "${ABP_ASSET}.Blueprint Thread Safe Update Animation"
section: Append root-yaw update
purpose: Run offset update after the existing orientation data and character state reads.
evidence: frame_verified
nodes:
  N1: {type: Update Orientation Data, inputs: {Target: self}, existing: true}
  N2: {type: Get Character States, inputs: {Target: self}, existing: true}
  N3: {type: Update Root Yaw Offset, inputs: {Target: self}}
  N4: {type: Get Delta Time, variable: DeltaTime, pure: true, existing: true}
exec:
  - N1.Then -> N2.Execute
  - N2.Then -> N3.Execute
data:
  - N4.Delta Time -> N3.Delta Time
notes:
  - "Use the existing Rotation Data variable getter. The update entry and upstream cache calls stay in their original order."
```

### Wire the debug display

[COURSE_LITERAL] 112 00:13-02:47. Add fourth Boolean `ShowRootYawOffset` to `/Game/ALS/Struct/S_DebugOptions`, after `ShowLocomotionData`, `ShowGateData` and `DistanceMatching`. For a yaw-only PIE run, use this debug configuration. It has `ShowLocomotionData = false`, `ShowGateData = false`, `DistanceMatching = false`, and `ShowRootYawOffset = true`. Extend the existing Debug Sequence with an independent terminal output. Leave all incoming debug routes attached.

```yaml
graph: "${ABP_ASSET}.Debug"
section: Root yaw debug output
purpose: Display the enum and normalized offset when requested.
evidence: frame_verified
nodes:
  N1: {type: Sequence, existing: true}
  N2: {type: Get Debug Options, variable: DebugOptions, pure: true}
  N3: {type: Break S_DebugOptions, pure: true, outputs: [Show Locomotion Data, Show Gate Data, Distance Matching, Show Root Yaw Offset]}
  N4: {type: Branch}
  N5: {type: Get Root Yaw Offset Mode, variable: RootYawOffsetMode, pure: true}
  N6: {type: Enum to String, pure: true}
  N7: {type: Debug Print Enum, inputs: {Target: self, Key: rootYawOffsetMode}}
  N8: {type: Get Root Yaw Offset, variable: RootYawOffset, pure: true}
  N9: {type: Debug Print Float, inputs: {Target: self, Name: RootYawOffset, Text Color: {R: 0.0, G: 0.969, B: 0.043157, A: 1.0}}}
exec:
  - N1.Then 3 -> N4.Execute
  - N4.True -> N7.Execute
  - N7.Then -> N9.Execute
data:
  - N2.Debug Options -> N3.S Debug Options
  - N3.Show Root Yaw Offset -> N4.Condition
  - N5.Root Yaw Offset Mode -> N6.Enumerator
  - N6.Return Value -> N7.Value
  - N8.Root Yaw Offset -> N9.Value
notes:
  - "Then 3 is inferred from the three upstream debug outputs and the appended pin in 112. Locate it after the existing outputs."
  - "Color picker Hex Linear 00F70BFF and Hex sRGB 00FB3BFF. Use the visible linear float values."
```

### Compensate the orientation warp

[COURSE_LITERAL] 116 00:50-02:31. Insert the new setter after `Set Velocity Locomotion Angle` and before `Set Acceleration Locomotion Angle`. Use the offset available at this point. The course calls `Update Orientation Data` before `Update Root Yaw Offset` in the thread-safe update path.

```yaml
graph: "${ABP_ASSET}.Update Orientation Data"
section: Offset-adjusted angle
purpose: Write the velocity angle in the frame of the offset mesh.
evidence: frame_verified
nodes:
  N1: {type: Set Velocity Locomotion Angle, variable: VelocityLocomotionAngle, existing: true}
  N2: {type: Get Velocity Locomotion Angle, variable: VelocityLocomotionAngle, pure: true}
  N3: {type: Get Root Yaw Offset, variable: RootYawOffset, pure: true}
  N4: {type: Subtract, pure: true}
  N5: {type: Normalize Axis, pure: true}
  N6: {type: Set Velocity Locomotion Angle with Offset, variable: VelocityLocomotionAngleWithOffset}
  N7: {type: Set Acceleration Locomotion Angle, variable: AccelerationLocomotionAngle, existing: true}
exec:
  - N1.Then -> N6.Execute
  - N6.Then -> N7.Execute
data:
  - N2.Velocity Locomotion Angle -> N4.A
  - N3.Root Yaw Offset -> N4.B
  - N4.Return Value -> N5.Angle
  - N5.Return Value -> N6.Velocity Locomotion Angle with Offset
```

Apply the same graph patch independently to `StartLayer`, `StopLayer`, and `CycleLayer` on `${LAYER_PARENT}`. Replace each old Property Access binding on `Locomotion Angle`. The existing `Apply Additive` and `Local To Component` pose links identify the target node. Inherit existing Orientation Warping configuration from the upstream layer, including skeletal references resolved through the profile. Preserve the Pivot layer's existing `PivotSM` path without this patch.

```yaml
graph: "${LAYER_PARENT}.StartLayer"
section: Orientation Warping input
purpose: Supply the compensated velocity angle.
evidence: frame_verified
nodes:
  N1: {type: Apply Additive, inputs: {Alpha: 1.0}, existing: true}
  N2: {type: Local To Component, existing: true}
  N3: {type: Orientation Warping, inputs: {Alpha: 1.0}, existing: true}
  N4: {type: Property Access, path: GetABPBase.VelocityLocomotionAngleWithOffset, call_site: Pre-Event Graph, pure: true}
exec: []
data:
  - N1.Pose -> N2.Pose
  - N2.Pose -> N3.Component Pose
  - N4.Return Value -> N3.Locomotion Angle
```

```yaml
graph: "${LAYER_PARENT}.StopLayer"
section: Orientation Warping input
purpose: Supply the compensated velocity angle.
evidence: frame_verified
nodes:
  N1: {type: Apply Additive, inputs: {Alpha: 1.0}, existing: true}
  N2: {type: Local To Component, existing: true}
  N3: {type: Orientation Warping, inputs: {Alpha: 1.0}, existing: true}
  N4: {type: Property Access, path: GetABPBase.VelocityLocomotionAngleWithOffset, call_site: Pre-Event Graph, pure: true}
exec: []
data:
  - N1.Pose -> N2.Pose
  - N2.Pose -> N3.Component Pose
  - N4.Return Value -> N3.Locomotion Angle
```

```yaml
graph: "${LAYER_PARENT}.CycleLayer"
section: Orientation Warping input
purpose: Supply the compensated velocity angle.
evidence: frame_verified
nodes:
  N1: {type: Apply Additive, inputs: {Alpha: 1.0}, existing: true}
  N2: {type: Local To Component, existing: true}
  N3: {type: Orientation Warping, inputs: {Alpha: 1.0}, existing: true}
  N4: {type: Property Access, path: GetABPBase.VelocityLocomotionAngleWithOffset, call_site: Pre-Event Graph, pure: true}
exec: []
data:
  - N1.Pose -> N2.Pose
  - N2.Pose -> N3.Component Pose
  - N4.Return Value -> N3.Locomotion Angle
```

Also import the twelve crouch turn entries from the crouch archive into ${ANIM_ROOT}/<PoseSet>/Crouch using the standing turn import settings. Add `CrouchTurnRight180`, `CrouchTurnRight90`, `CrouchTurnLeft180` and `CrouchTurnLeft90` as Anim Sequence Object References, category `Crouch`.

### 2. Bake and fit `root_rotation_Z`

[COURSE_LITERAL] Open `Window > Animation Data Modifiers` if the tab is hidden. Select the standing and crouched turn batches and add `MotionExtractorModifier` through `Animation Modifier > Add Modifier`. Resolve its owning plugin in the target UE version if the class is unavailable (plugin enablement unobserved).

```yaml
asset_type: AnimSequence
asset_scope: all 24 standing and crouched turn sequences
animation_modifier:
  class: MotionExtractorModifier
  settings:
    Bone Name: "${BONE_ROOT}"
    Motion Type: Rotation
    Axis: Z
    Remove Curve on Revert: false
    Relative to First Frame: false
    Component Space: true
    Absolute Value: false
    Math Operation: Multiplication
    Modifier: -1.0
    Normalize: false
    Sample Rate: 30
    Use Custom Curve Name: false
    Custom Curve Name: None
    Reapply Post Owner Change: false
  evidence: frame_verified
authoring_output:
  name: root_rotation_Z
  type: float
  units: degrees
```

1. Apply the modifier. Confirm the generated track name is exactly `root_rotation_Z`. If a profile uses another root name, bind the modifier to that root and explicitly use the canonical output name when needed to satisfy the consumer contract.
2. Double-click that curve. Select all its keys with `Ctrl+A`. Disable time and value snapping for the root-curve fit. Use `Activate the Transform Tool` via `Ctrl+T`. Adjust only the vertical bounds. For a left clip set `Lower Bound` to `-90` or `-180` first, then set `Upper Bound` to `0`. For a right clip set `Upper Bound` to `90` or `180` first, then set `Lower Bound` to `0`.
3. Return to key selection. Inspect the keys at time zero and any flat leading plateau. Assign the exact signed start value to those keys if the transform left residual error. Select the settled recovery plateau and set the value field to exactly `0.0` across it. Leave the last changing turn sample in the ramp. Use value-only edits and preserve the baked key times.
4. Save. The hand-fitted curve is the final track. If rebaking is necessary after a sequence replacement, repeat the bounds fit and plateau cleanup before saving.
5. Exact intermediate root values and complete serialized tangent metadata are `unobserved`. Reproduce the sampled shape by applying the modifier to the original FBX-backed root track and performing the value fit above. For automated fitting, vertically map the baked curve's start and settled anchors to the signed start and zero, then assign the verified start/recovery plateau values. This affine reproduction rule is `inferred` from the editor bounds workflow. Retain the source sample times and confirm the result visually.

### 3. Author `IsTurning` against the zero plateau

1. From the animation timeline choose `Curves > Add Curve > Create Curve` and use the identical case-sensitive display spelling `IsTurning`. Use the same curve name for all 12 sequence tracks. Double-click both curves to inspect them together.
2. Create three float keys with middle mouse in the Curve Editor. Use `(0.0, 1.0)`, `(t_active, 1.0)`, and `(t_recovery, 0.0)`. Select the relevant root key and copy its time into the phase key's time field, or place the key at the matching frame with time snapping. Commit numeric edits with Enter.
3. For the supplied standing clips, use the first table. Use the second table and plateau rule for crouch. Animation frame indices are zero-based. The frame columns come from the visible tick/key alignment (`frame_verified`). Compute seconds as `frame / 30` (`inferred` from the 30 fps grid). The readback column distinguishes visible numeric fields from grid-only positions. The final zero holds through the recovery tail with the visible default extrapolation behavior.
4. Use the shown `Auto` interpolation on the final two keys for `MM_Pistol_TurnLeft_180`. The other 11 standing drops are straight and have triangular key markers. Use linear interpolation for those drops (`inferred` from the shapes and the linear key context shown before the explicit Auto override in episode 120). Per-key tangent weights are `unobserved`. Read interpolation on the asset if available and keep the same visible one-interval transition. Leave phase interpretation to the consumer.
5. On a replacement animation, locate the first key of the sustained zero plateau after the authored turn. Put the zero phase key at that time and the second `1` at the immediately preceding active root sample. Confirm the boundary by scrubbing the pose. Copy the original times only if the replacement is retimed to match them.

| Sequence | Root value at entry (deg) | Last `1` frame | First `0` frame | Phase interpolation | Observed phase time readback (s or frame) | Root episode | Phase episode |
|---|---:|---:|---:|---|---|---:|---:|
| `MM_Pistol_TurnLeft_180` | -180 | 21 | 22 | Auto on final two keys | 0.700000 / 0.733333 | 119 | 120 |
| `MM_Pistol_TurnLeft_90` | -90 | 17 | 18 | linear | frame 17 / 0.600000 | 119 | 121 |
| `MM_Pistol_TurnRight_180` | 180 | 23 | 24 | linear | 0.766667 / 0.800000 | 119 | 121 |
| `MM_Pistol_TurnRight_90` | 90 | 17 | 18 | linear | frame 17 / 0.600000 | 119 | 121 |
| `MM_Rifle_TurnLeft_180` | -180 | 27 | 28 | linear | frame 27 / 0.933333 | 119 | 121 |
| `MM_Rifle_TurnLeft_90` | -90 | 17 | 18 | linear | frame 17 / 0.600000 | 119 | 121 |
| `MM_Rifle_TurnRight_180` | 180 | 23 | 24 | linear | frames 23 / 24 | 119 | 121 |
| `MM_Rifle_TurnRight_90` | 90 | 17 | 18 | linear | frame 17 / 0.600000 | 119 | 121 |
| `MM_Unarmed_TurnLeft_180` | -180 | 34 | 35 | linear | frame 34 / 1.166667 | 119 | 121 |
| `MM_Unarmed_TurnLeft_90` | -90 | 22 | 23 | linear | frame 22 / 0.766667 | 118 | 121 |
| `MM_Unarmed_TurnRight_180` | 180 | 29 | 30 | linear | frame 29 / 1.000000 | 119 | 121 |
| `MM_Unarmed_TurnRight_90` | 90 | 25 | 26 | linear | frame 25 / 0.866667 | 119 | 121 |

For `MM_Pistol_TurnLeft_180`, the final selected phase key at frame 21 reads `0.7` and `1.0`. The zero-value phase key at frame 22 aligns with the first sustained zero of the root curve. The time field showed `0.733333` for that zero key before the final adjustment to the neighboring `1` key.

| Sequence | Fitted entry yaw | Last 1 frame | First 0 frame | Evidence ep 150 |
|---|---:|---:|---:|---|
| MM_Pistol_Crouch_TurnLeft_180 | -180 | 25 | 26 | 01:00, 01:40, zero at 0.866667 s |
| MM_Pistol_Crouch_TurnLeft_90 | -90 | 17 | 18 | 01:45, 02:13, zero at 0.6 s |
| MM_Pistol_Crouch_TurnRight_180 | 180 | 28 | 29 | 02:26, 02:49, 02:54, last one at 0.933333 s |
| MM_Pistol_Crouch_TurnRight_90 | 90 | 17 | 18 | 03:20, zero at 0.6 s |
| MM_Rifle_Crouch_TurnLeft_180 | -180 | 27 | 28 | 03:27, 03:42, zero at 0.933333 s |
| Other seven Rifle and Unarmed sequences | Left negative, right positive | unobserved | unobserved | Apply the clip-specific zero-plateau rule |

Frame indices are zero-based on the 30 fps grid. For the seven unobserved crouch handoff times use the sustained-zero rule above. Use the visible straight interpolation on the crouch drops (inferred from key shapes).

Graph blocks encode the unit-end [COURSE_LITERAL] state. Evidence notes use episode and elapsed video time. The contract owns animation-layer turn playback and base animation root-yaw correction only. Outer locomotion remains responsible for entering and leaving its Idle state.

### 1. Idle layer and state machine

```yaml
graph: "${ABP_ASSET}.AnimGraph.LocomotionSM.Idle"
purpose: Route idle pose through the linked layer and run the existing base idle update binding.
evidence: frame_verified
nodes:
  N1: {type: Linked Anim Layer, name: IdleLayer, existing: true}
  N2: {type: Output Animation Pose, existing: true, bindings: {On Update: UpdateIdleState}}
exec: []
data:
  - N1.Pose -> N2.Result
notes:
  - "Ep 130 01:18. IdleLayer shows an output pose and no input pose pins."
```

```yaml
graph: "${LAYER_PARENT}.IdleLayer"
purpose: Evaluate IdleSM for the outer locomotion Idle state.
evidence: frame_verified
nodes:
  N1: {type: State Machine, name: IdleSM, details: {Max Transitions Per Frame: 1, Max Transitions Requests: 32, Skip First Update Transition: true, Reinitialize on Becoming Relevant: true, Create Notify Meta Data: true, Allow Conduit Entry States: false}}
  N2: {type: Output Pose, name: IdleLayer}
exec: []
data:
  - N1.Pose -> N2.Result
notes:
  - "Ep 128 01:47. A single transition per update prevents the early zero curve from chaining entry straight into recovery in the same frame."
```

Entry routes to `Idle`. Each state has its pose graph below. The transition rows describe independent directional edges. Priority Order is `1` on all four edges. Bidirectional is unchecked, Automatic Rule Trigger Time is `-1.0`, Sync Group Name to Require Valid Markers Rule is `None`, and Custom Blend Curve is `None` in the shown Details.

| From | To | Duration (s) | Blend Logic | Mode | Automatic Rule | Rule graph |
|---|---|---:|---|---|---|---|
| Entry | Idle | N/A | N/A | N/A | N/A | Initial state |
| Idle | TurnInPlaceEntry | 0.2 | Standard Blend | Hermite-Cubic InOut | false | startTurning |
| TurnInPlaceEntry | TurnInPlaceRecovery | 0.0 | Standard Blend | Hermite-Cubic InOut | false | IsTurning nearly zero |
| TurnInPlaceRecovery | Idle | 0.2 | Standard Blend | Hermite-Cubic InOut | false | Relevant time remaining nearly zero |
| TurnInPlaceRecovery | TurnInPlaceEntry | 0.2 | Inertialization | Hermite-Cubic InOut | false | startTurning |

Evidence is `frame_verified` (ep 122 04:45, ep 130 00:30, ep 132 00:45 and 02:46-02:54). Ep 152 replaces the recovery-to-entry blend logic with Inertialization at 0.2 s. Resolve the request at [HOOK:InertializedPose]. Recovery can leave early when `startTurning` succeeds before the clip ends. The two recovery exits show the same Priority Order. Tie behavior when both rules first become true on one update is `unobserved`. Preserve observed edge creation order and verify the tie locally if the target requires deterministic arbitration.

```yaml
graph: "${LAYER_PARENT}.IdleLayer.IdleSM.Idle"
purpose: Preserve the original layer idle player inside the new initial state.
evidence: frame_verified
nodes:
  N1: {type: Sequence Player, existing: true, details: {Sequence: Dynamic, Play Rate Basis: 1.0, Play Rate: 1.0, Start Position: 0.0, Group Name: None, Group Role: Can be Leader, Method: Do Not Sync, Ignore for Relevancy Test: false}, bindings: {On Update: Idle On Update}}
  N2: {type: Output Animation Pose}
exec: []
data:
  - N1.Pose -> N2.Result
notes:
  - "Ep 122 02:32. Move the player with its bindings intact. Idle player loop flag is unobserved in this view. Preserve the upstream node settings."
```

```yaml
graph: "${LAYER_PARENT}.IdleLayer.IdleSM.TurnInPlaceEntry"
purpose: Sample one selected sequence manually through its rotation phase.
evidence: frame_verified
nodes:
  N1: {type: Sequence Evaluator, details: {Sequence: Dynamic, Explicit Time: Dynamic, Explicit Time Value: 0.0, Should Loop: false, Teleport to Explicit Time: true, Start Position: 0.0, Group Name: None, Group Role: Can be Leader, Reinitialization Behavior: Explicit Time, Method: Do Not Sync, Ignore for Relevancy Test: false, Tag: None}, bindings: {On Become Relevant: SetupTurnInPlaceEntryAnims, On Update: UpdateTurninPlaceEntryAnims}}
  N2: {type: Output Animation Pose, bindings: {On Become Relevant: SetUpTuenInPlaceEntryState}}
exec: []
data:
  - N1.Pose -> N2.Result
notes:
  - "Ep 124 02:24-04:30, ep 125 01:25-01:55, ep 127 00:30-00:58. Sequence and Explicit Time are Dynamic with no exposed pins. Keep the observed function name Tuen."
```

```yaml
graph: "${LAYER_PARENT}.IdleLayer.IdleSM.TurnInPlaceRecovery"
purpose: Continue the same clip from the evaluator handoff time.
evidence: frame_verified
nodes:
  N1: {type: Get Final Turn Animation}
  N2: {type: Get Turn in Place Time}
  N3: {type: Sequence Player, details: {Sequence: Pin, Start Position: Pin, Play Rate Basis: 1.0, Play Rate: 1.0, Loop Animation: false, Ignore for Relevancy Test: false, Start from Matching Pose: false, Tag: None}}
  N4: {type: Output Animation Pose}
exec: []
data:
  - N1.Final Turn Animation -> N3.Sequence
  - N2.Turn in Place Time -> N3.Start Position
  - N3.Pose -> N4.Result
notes:
  - "Ep 129 02:56-03:07. Sequence and Start Position are exposed pins. No player function binding was selected."
```

### 2. Transition rules

```yaml
graph: "${LAYER_PARENT}.IdleLayer.IdleSM.startTurning"
purpose: Author Idle to TurnInPlaceEntry and share its rule with TurnInPlaceRecovery to TurnInPlaceEntry.
evidence: frame_verified
nodes:
  N1: {type: Property Access, path: GetABPBase.Root Yaw Offset}
  N2: {type: ABS}
  N3: {type: ">", inputs: {B: 50.0}}
  N4: {type: Result}
exec: []
data:
  - N1.Value -> N2.A
  - N2.Return Value -> N3.A
  - N3.Return Value -> N4.Can Enter Transition
notes:
  - "Ep 123 02:58, ep 132 02:46-02:54. Promote the Idle edge rule to startTurning. Set the new recovery edge to Use Shared startTurning. Exactly 50 degrees does not satisfy >."
```

```yaml
graph: "${LAYER_PARENT}.IdleLayer.IdleSM.TurnInPlaceEntry_to_TurnInPlaceRecovery"
purpose: Hand off when the active turn-phase curve reaches zero.
evidence: frame_verified
nodes:
  N1: {type: Get Curve Value, inputs: {Target: self, Curve Name: IsTurning}}
  N2: {type: Nearly Equal (Float), inputs: {B: 0.0, Error Tolerance: 0.000001}}
  N3: {type: Result}
exec: []
data:
  - N1.Return Value -> N2.A
  - N2.Return Value -> N3.Can Enter Transition
notes:
  - "Ep 128 00:54. The zero-duration transition in ep 130 keeps the two phases contiguous on the same sequence."
```

```yaml
graph: "${LAYER_PARENT}.IdleLayer.IdleSM.TurnInPlaceRecovery_to_Idle"
purpose: Return to the idle player when recovery playback reaches the clip end.
evidence: frame_verified
nodes:
  N1: {type: Get Relevant Anim Time Remaining (TurnInPlaceRecovery)}
  N2: {type: Nearly Equal (Float), inputs: {B: 0.0, Error Tolerance: 0.000001}}
  N3: {type: Result}
exec: []
data:
  - N1.Return Value -> N2.A
  - N2.Return Value -> N3.Can Enter Transition
notes:
  - "Ep 132 01:31-01:40. Read seconds for the relevant player in TurnInPlaceRecovery. Automatic Rule Based on Sequence Player is unchecked."
```

### 3. Turn selection and playback

[HOOK:TurnStanceSelection] Read GetABPBase.Current Gate. Use the crouch class defaults on Crouching and the standing defaults on both standing gates. The active layer owns only the pose.

| Owner | Member | Type | Initial value and category |
|---|---|---|---|
| ABP_Layers | ShouldTurnLeft | Boolean | false. Category `TurinInPlace`. |
| ABP_Layers | TurnRight90, TurnRight180, TurnLeft90, TurnLeft180 | Anim Sequence Object Reference | Bind each concrete child class using the table below. Category `TurinInPlace`. |
| ABP_Layers | TurnInPlaceTime | Float | 0.0 seconds. Category `TurinInPlace`. |
| ABP_Layers | FinalTurnAnimation | Anim Sequence Object Reference | Set before recovery becomes relevant. Category `TurinInPlace`. |
| ABP_Base | TurnYawCurveValue, LastFrameTurnYawCurveValue | Float | 0.0 from new Float default (inferred). Both are explicitly reset by the graph. Category `RootYawOffset`. |

```yaml
graph: "${LAYER_PARENT}.SetUpTuenInPlaceEntryState"
purpose: Latch turn handedness from base Root Yaw Offset when entry output becomes relevant.
evidence: frame_verified
details: {Thread Safe: true, Pure: false, Access Specifier: Public, Category: TurinInPlace}
nodes:
  N1: {type: Function Entry, outputs: [Context, Node]}
  N2: {type: Property Access, path: GetABPBase.Root Yaw Offset}
  N3: {type: Sign (Float)}
  N4: {type: ">", inputs: {B: 0.0}}
  N5: {type: Set Should Turn Left}
  N6: {type: Return Node}
exec:
  - N1.Then -> N5.Execute
  - N5.Then -> N6.Execute
data:
  - N2.Value -> N3.A
  - N3.Return Value -> N4.A
  - N4.Return Value -> N5.Should Turn Left
notes:
  - "Ep 124 02:24-04:30. Context is Anim Update Context and Node is Anim Node Reference. Both are unused here. Positive chooses left and negative chooses right."
```

```yaml
graph: "${LAYER_PARENT}.SelectTurnInPlaceAnimation"
purpose: Return the matching standing or crouched left/right sequence for the normalized yaw magnitude.
evidence: frame_verified
details: {Thread Safe: true, Pure: true, Access Specifier: Public, Category: TurinInPlace, ReturnValue: Anim Sequence Object Reference}
nodes:
  Entry: {"type":"Function Entry"}
  Gate: {"type":"Property Access","path":"GetABPBase.Current Gate"}
  Equals: {"type":"Equal (Enum)","inputs":{"B":"Crouching"}}
  GateBranch: {"type":"Branch"}
  StandYaw: {"type":"Property Access","path":"GetABPBase.Root Yaw Offset"}
  StandAxis: {"type":"Normalize Axis"}
  StandAbs: {"type":"ABS"}
  StandRange: {"type":"In Range (Float)","inputs":{"Min":90.0,"Max":180.0,"Inclusive Min":true,"Inclusive Max":true}}
  StandBranch: {"type":"Branch"}
  Stand180Right: {"type":"Get Turn Right 180"}
  Stand180Left: {"type":"Get Turn Left 180"}
  Stand180Side: {"type":"Get Should Turn Left"}
  Stand180Select: {"type":"Select"}
  Stand180Return: {"type":"Return Node"}
  Stand90Right: {"type":"Get Turn Right 90"}
  Stand90Left: {"type":"Get Turn Left 90"}
  Stand90Side: {"type":"Get Should Turn Left"}
  Stand90Select: {"type":"Select"}
  Stand90Return: {"type":"Return Node"}
  CrouchYaw: {"type":"Property Access","path":"GetABPBase.Root Yaw Offset"}
  CrouchAxis: {"type":"Normalize Axis"}
  CrouchAbs: {"type":"ABS"}
  CrouchRange: {"type":"In Range (Float)","inputs":{"Min":90.0,"Max":180.0,"Inclusive Min":true,"Inclusive Max":true}}
  CrouchBranch: {"type":"Branch"}
  Crouch180Right: {"type":"Get Crouch Turn Right 180"}
  Crouch180Left: {"type":"Get Crouch Turn Left 180"}
  Crouch180Side: {"type":"Get Should Turn Left"}
  Crouch180Select: {"type":"Select"}
  Crouch180Return: {"type":"Return Node"}
  Crouch90Right: {"type":"Get Crouch Turn Right 90"}
  Crouch90Left: {"type":"Get Crouch Turn Left 90"}
  Crouch90Side: {"type":"Get Should Turn Left"}
  Crouch90Select: {"type":"Select"}
  Crouch90Return: {"type":"Return Node"}
exec:
  - Entry.Then -> GateBranch.Execute
  - GateBranch.False -> StandBranch.Execute
  - StandBranch.True -> Stand180Return.Execute
  - StandBranch.False -> Stand90Return.Execute
  - GateBranch.True -> CrouchBranch.Execute
  - CrouchBranch.True -> Crouch180Return.Execute
  - CrouchBranch.False -> Crouch90Return.Execute
data:
  - Gate.Value -> Equals.A
  - Equals.Return Value -> GateBranch.Condition
  - StandYaw.Value -> StandAxis.Angle
  - StandAxis.Return Value -> StandAbs.A
  - StandAbs.Return Value -> StandRange.Value
  - StandRange.Return Value -> StandBranch.Condition
  - Stand180Right.Turn Right 180 -> Stand180Select.False
  - Stand180Left.Turn Left 180 -> Stand180Select.True
  - Stand180Side.Should Turn Left -> Stand180Select.Index
  - Stand180Select.Return Value -> Stand180Return.Return Value
  - Stand90Right.Turn Right 90 -> Stand90Select.False
  - Stand90Left.Turn Left 90 -> Stand90Select.True
  - Stand90Side.Should Turn Left -> Stand90Select.Index
  - Stand90Select.Return Value -> Stand90Return.Return Value
  - CrouchYaw.Value -> CrouchAxis.Angle
  - CrouchAxis.Return Value -> CrouchAbs.A
  - CrouchAbs.Return Value -> CrouchRange.Value
  - CrouchRange.Return Value -> CrouchBranch.Condition
  - Crouch180Right.Crouch Turn Right 180 -> Crouch180Select.False
  - Crouch180Left.Crouch Turn Left 180 -> Crouch180Select.True
  - Crouch180Side.Should Turn Left -> Crouch180Select.Index
  - Crouch180Select.Return Value -> Crouch180Return.Return Value
  - Crouch90Right.Crouch Turn Right 90 -> Crouch90Select.False
  - Crouch90Left.Crouch Turn Left 90 -> Crouch90Select.True
  - Crouch90Side.Should Turn Left -> Crouch90Select.Index
  - Crouch90Select.Return Value -> Crouch90Return.Return Value
notes:
  - "The existing state-entry direction callback supplies Should Turn Left. False selects Right. True selects Left."
```

Set Class Defaults on the course child Blueprints as follows (ep 126 07:11, 07:38, 08:01). They inherit the graph and variables from `ABP_Layers` and display `Root Motion Mode = Root Motion from Montages Only`.

| Child | TurnRight90 | TurnRight180 | TurnLeft90 | TurnLeft180 |
|---|---|---|---|---|
| ABP_UnArmed | MM_Unarmed_TurnRight_90 | MM_Unarmed_TurnRight_180 | MM_Unarmed_TurnLeft_90 | MM_Unarmed_TurnLeft_180 |
| ABP_Pistol | MM_Pistol_TurnRight_90 | MM_Pistol_TurnRight_180 | MM_Pistol_TurnLeft_90 | MM_Pistol_TurnLeft_180 |
| ABP_Rifle | MM_Rifle_TurnRight_90 | MM_Rifle_TurnRight_180 | MM_Rifle_TurnLeft_90 | MM_Rifle_TurnLeft_180 |

Batch-select the twelve crouch turn sequences in Property Matrix. Set `EnableRootMotion = true` and `Force Root Lock = true`. The shared panel reads `Root Motion Root Lock = Ref Pose` and `Use Normalized Root Motion Scale = true`. Compile and save each child after assigning the four direction-and-angle-matched references below. The child Class Defaults show `Root Motion from Montages Only`. Evidence `frame_verified`, ep 151 00:27-02:03.

| Child Class Defaults | Crouch Turn Right 180 | Crouch Turn Right 90 | Crouch Turn Left 180 | Crouch Turn Left 90 |
|---|---|---|---|---|
| ABP_Pistol | `MM_Pistol_Crouch_TurnRight_180` | `MM_Pistol_Crouch_TurnRight_90` | `MM_Pistol_Crouch_TurnLeft_180` | `MM_Pistol_Crouch_TurnLeft_90` |
| ABP_Rifle | `MM_Rifle_Crouch_TurnRight_180` | `MM_Rifle_Crouch_TurnRight_90` | `MM_Rifle_Crouch_TurnLeft_180` | `MM_Rifle_Crouch_TurnLeft_90` |
| ABP_UnArmed | `MM_Unarmed_Crouch_TurnRight_180` | `MM_Unarmed_Crouch_TurnRight_90` | `MM_Unarmed_Crouch_TurnLeft_180` | `MM_Unarmed_Crouch_TurnLeft_90` |

```yaml
graph: "${LAYER_PARENT}.SetupTurnInPlaceEntryAnims"
purpose: Capture the selected sequence and reset the evaluator and shared handoff time on entry.
evidence: frame_verified
details: {Thread Safe: true, Pure: false, Access Specifier: Public, Category: TurinInPlace}
variables:
  SequenceEvaluator: {scope: local, type: Sequence Evaluator Reference}
nodes:
  N1: {type: Function Entry, outputs: [Context, Node]}
  N2: {type: Convert to Sequence Evaluator, pure: true}
  N3: {type: Set Sequence Evaluator, scope: local}
  N4: {type: Select Turn in Place Animation, pure: true}
  N5: {type: Set Final Turn Animation}
  N6: {type: Get Sequence Evaluator, scope: local}
  N7: {type: Set Sequence with Inertial Blending, inputs: {Blend Time: 0.2}}
  N8: {type: Get Sequence Evaluator, scope: local}
  N9: {type: Set Explicit Time, inputs: {Time: 0.0}}
  N10: {type: Set Turn in Place Time, inputs: {Turn in Place Time: 0.0}}
  N11: {type: Return Node}
exec:
  - N1.Then -> N3.Execute
  - N3.Then -> N5.Execute
  - N5.Then -> N7.Execute
  - N7.Then -> N9.Execute
  - N9.Then -> N10.Execute
  - N10.Then -> N11.Execute
data:
  - N1.Node -> N2.Node
  - N2.Sequence Evaluator -> N3.Sequence Evaluator
  - N4.Return Value -> N5.Final Turn Animation
  - N4.Return Value -> N7.Sequence
  - N1.Context -> N7.Update Context
  - N6.Sequence Evaluator -> N7.Sequence Evaluator
  - N8.Sequence Evaluator -> N9.Sequence Evaluator
notes:
  - "Ep 125 01:55-03:11, ep 126 06:27-06:29, ep 127 07:10 and ep 129 02:02. The pure selector has two outgoing data links. Convert Result is unused. Context getter aliases the Function Entry Context pin."
```

```yaml
graph: "${LAYER_PARENT}.UpdateTurninPlaceEntryAnims"
purpose: Drive explicit playback time from animation update delta seconds.
evidence: frame_verified
details: {Thread Safe: true, Pure: false, Access Specifier: Public, Category: TurinInPlace}
variables:
  DeltaTime: {scope: local, type: Float}
  SequenceEvaluator: {scope: local, type: Sequence Evaluator Reference}
nodes:
  N1: {type: Function Entry, outputs: [Context, Node]}
  N2: {type: Get Delta Time, pure: true}
  N3: {type: Set Delta Time, scope: local}
  N4: {type: Convert to Sequence Evaluator, pure: true}
  N5: {type: Set Sequence Evaluator, scope: local}
  N6: {type: Get Turn in Place Time}
  N7: {type: Get Delta Time, scope: local}
  N8: {type: Add}
  N9: {type: Set Turn in Place Time}
  N10: {type: Get Sequence Evaluator, scope: local}
  N11: {type: Get Turn in Place Time}
  N12: {type: Set Explicit Time}
  N13: {type: Return Node}
exec:
  - N1.Then -> N3.Execute
  - N3.Then -> N5.Execute
  - N5.Then -> N9.Execute
  - N9.Then -> N12.Execute
  - N12.Then -> N13.Execute
data:
  - N1.Context -> N2.Context
  - N2.Return Value -> N3.Delta Time
  - N1.Node -> N4.Node
  - N4.Sequence Evaluator -> N5.Sequence Evaluator
  - N6.Turn in Place Time -> N8.A
  - N7.Delta Time -> N8.B
  - N8.Return Value -> N9.Turn in Place Time
  - N10.Sequence Evaluator -> N12.Sequence Evaluator
  - N11.Turn in Place Time -> N12.Time
notes:
  - "Ep 127 03:45-05:32. Read Turn in Place Time again after setting it. Convert Result is unused. The callback advances by real update delta rather than a fixed animation frame interval."
```

### 4. Apply the yaw change at the base idle update

Preserve the ep 130 editor categories. Set SetupPivotState to PivotData, UpdateIdleState to Idle, SetRootYawOffset and RootYawOffsetSpringState to RootYawOffset, GetCharacterStates to States, and VelocityLocomotionAngleWithOffset to LocomotionData.

```yaml
graph: "${ABP_ASSET}.UpdateIdleState"
purpose: Process evaluated turn curves during the outer locomotion Idle state.
evidence: frame_verified
nodes:
  N1: {type: Function Entry, existing: true, outputs: [Context, Node]}
  N2: {type: Set Root Yaw Offset Mode, existing: true, inputs: {Root Yaw Offset Mode: Accumulate}}
  N3: {type: Proccess Turn Yaw Curve, inputs: {Target: self}}
  N4: {type: Return Node, existing: true}
exec:
  - N1.Then -> N2.Execute
  - N2.Then -> N3.Execute
  - N3.Then -> N4.Execute
data: []
notes:
  - "Ep 130 01:28 and 03:49. Patch after the existing Accumulate assignment in the idle output On Update callback."
```

```yaml
graph: "${ABP_ASSET}.ProccessTurnYawCurve"
purpose: Apply the difference between two consecutive normalized yaw-curve samples to the mesh root offset.
evidence: frame_verified
details: {Thread Safe: true, Pure: false, Access Specifier: Public, Category: RootYawOffset}
nodes:
  N1: {type: Function Entry}
  N2: {type: Get Turn Yaw Curve Value}
  N3: {type: Set Last Frame Turn Yaw Curve Value}
  N4: {type: Get Curve Value, inputs: {Target: self, Curve Name: IsTurning}}
  N5: {type: "<", inputs: {B: 1.0}}
  N6: {type: Branch}
  N7: {type: Set Turn Yaw Curve Value, inputs: {Turn Yaw Curve Value: 0.0}}
  N8: {type: Set Last Frame Turn Yaw Curve Value, inputs: {Last Frame Turn Yaw Curve Value: 0.0}}
  N9: {type: Get Curve Value, inputs: {Target: self, Curve Name: root_rotation_Z}}
  N10: {type: Get Curve Value, inputs: {Target: self, Curve Name: IsTurning}}
  N11: {type: Safe Divide}
  N12: {type: Set Turn Yaw Curve Value}
  N13: {type: Get Last Frame Turn Yaw Curve Value}
  N14: {type: "!=", inputs: {B: 0.0}}
  N15: {type: Branch}
  N16: {type: Get Turn Yaw Curve Value}
  N17: {type: Get Last Frame Turn Yaw Curve Value}
  N18: {type: Subtract}
  N19: {type: Get Root Yaw Offset, existing: true}
  N20: {type: Subtract}
  N21: {type: Set Root Yaw Offset, existing: true, inputs: {Target: self}}
exec:
  - N1.Then -> N3.Execute
  - N3.Then -> N6.Execute
  - N6.True -> N7.Execute
  - N7.Then -> N8.Execute
  - N6.False -> N12.Execute
  - N12.Then -> N15.Execute
  - N15.True -> N21.Execute
data:
  - N2.Turn Yaw Curve Value -> N3.Last Frame Turn Yaw Curve Value
  - N4.Return Value -> N5.A
  - N5.Return Value -> N6.Condition
  - N9.Return Value -> N11.A
  - N10.Return Value -> N11.B
  - N11.Return Value -> N12.Turn Yaw Curve Value
  - N13.Last Frame Turn Yaw Curve Value -> N14.A
  - N14.Return Value -> N15.Condition
  - N16.Turn Yaw Curve Value -> N18.A
  - N17.Last Frame Turn Yaw Curve Value -> N18.B
  - N19.Root Yaw Offset -> N20.A
  - N18.Return Value -> N20.B
  - N20.Return Value -> N21.Angle
notes:
  - "Ep 131 02:34-03:11, 05:18 and 07:13-07:17. The true reset path ends after clearing both variables. The false output of the second Branch ends without an offset write."
  - "[COURSE_LITERAL] IsTurning < 1.0 resets history, whereas the state exit rule requires nearly zero. The Safe Divide uses a separate read of IsTurning. A fractional IsTurning sample takes the reset path in this graph."
  - "When Last Frame Turn Yaw Curve Value equals zero, keep the new sample as a baseline without applying a yaw delta. Active updates call Set Root Yaw Offset with old offset minus (current sample minus previous sample)."
```

## VERIFY

- [A] Compile `ABP_Base`, `ABP_Layers` and the bound layer child. Verify two entry-relevance bindings on their respective nodes, the evaluator update binding, all wiring in the four transitions, and `Max Transitions Per Frame = 1`.
- [A] Exercise `startTurning` and selection with offsets `+50`, `-50`, `+51`, `-51`, `+89.9`, `-89.9`, `+90`, `-90`, and a normalized magnitude of `180`. At absolute 50 stay idle. When triggered, positive selects left, negative selects right, and absolute normalized 90 goes to the 180-degree pair.
- [A] Observe entry time reset to 0.0, then advance by update Delta Time. Capture recovery's `Sequence` and `Start Position` on state entry and compare them to `FinalTurnAnimation` and the last entry sample time. Recovery should play once and the entry-to-recovery blend duration should read 0.0.
- [A] When `IsTurning < 1.0`, check both curve history variables reset to 0.0. With valid active samples, compare the setter argument to `RootYawOffset - (TurnYawCurveValue - LastFrameTurnYawCurveValue)`. Check the first active sample following a reset only establishes history.
- [M] In the spawned child debug instance, turn the view while stationary to both sides. Observe the mesh rotate as entry advances, pass into recovery, and then return to idle. Exceed the threshold again during recovery and observe re-entry with fresh sequence and time. Start movement during idle and confirm the outer locomotion state machine can resume control.


- [A] Assert normalized root yaw and source delta use degrees per update. Read back the spring settings and confirm Hold skips both mode writers before the fallback reset.
- [A] Read both curves on all 24 clips. Verify signed starts, phase boundary and zero plateau against the applicable asset table. Assert the recovery-to-entry edge remains inertialized at 0.2 s.
- [M] Repeat interrupted left and right 180-degree turns in crouch and standing. Confirm recovery re-entry samples a fresh sequence and time and the character movement component retains actor yaw ownership.
