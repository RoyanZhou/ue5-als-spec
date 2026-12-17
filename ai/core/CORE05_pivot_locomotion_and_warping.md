# CORE05 Drive pivot braking, relaunch and repeated turns

## META

```yaml
spec: UE5-SPEC/2.0
id: CORE05
required: true
domain: pivot_locomotion_and_warping
source_episodes: [92, 93, 94, 95, 96, 97, 98, 99, 100, 101, 102, 103, 104, 105, 106, 220]
target_engine: "UE 5.4+"
profile_mode: parameterized
```

## REQUIRES

- CORE04 supplies the standing ground machine, shared Stop rule, live planar acceleration, `DeltaLocation` and the curve codec. CORE03 supplies directional classification, lean and Graph-mode warping. CORE02 supplies the linked class, active gait and host inertialization.
- Use the same profile skeleton and Animation Locomotion Library, Animation Modifier Library and Animation Warping plugins.

## PROVIDES

- `LocomotionSM.PivotAlias`, `Pivot`, `SetupPivotState` and the `PivotAcceleration2D` snapshot. Two independent Cycle exit rules and one shared Stop exit.
- `AccelerationLocomotionAngle` and `AccelerationLocomotionDirection` on the host.
- `ALI_Lyra.PivotLayer`, `ABP_Layers.PivotSM` A/B evaluator states, `SelectedPivotAnim`, `SetupPivotAnims` and `UpdatePivotAnims`.
- `ANS_ExitPivot` and non-looping pivot sequences with `Distance` curves.

## ASSETS_USED

- `core.abp.base`
- `core.ali.lyra`
- `core.abp.layers`
- `core.abp.pistol`
- `core.abp.rifle`
- `core.abp.unarmed`
- `core.enum.gate`
- `core.enum.locomotion_direction`
- `core.struct.directional_animations`
- `core.blendspace.lean`
- `core.plugin.animation_locomotion_library`
- `core.plugin.animation_modifier_library`
- `core.plugin.animation_warping`
- `core.stop.curve_codec`
- `core.modifier.distance_curve`
- `core.pivot.exit_notify`
- `core.pivot.bone_compression`
- `core.pivot.frame_stripping`
- `core.pivot.anim.unarmed.walk.fwd`
- `core.pivot.anim.unarmed.walk.bwd`
- `core.pivot.anim.unarmed.walk.right`
- `core.pivot.anim.unarmed.walk.left`
- `core.pivot.anim.unarmed.jog.fwd`
- `core.pivot.anim.unarmed.jog.bwd`
- `core.pivot.anim.unarmed.jog.right`
- `core.pivot.anim.unarmed.jog.left`
- `core.pivot.anim.pistol.walk.fwd`
- `core.pivot.anim.pistol.walk.bwd`
- `core.pivot.anim.pistol.walk.right`
- `core.pivot.anim.pistol.walk.left`
- `core.pivot.anim.pistol.jog.fwd`
- `core.pivot.anim.pistol.jog.bwd`
- `core.pivot.anim.pistol.jog.right`
- `core.pivot.anim.pistol.jog.left`
- `core.pivot.anim.rifle.walk.fwd`
- `core.pivot.anim.rifle.walk.bwd`
- `core.pivot.anim.rifle.walk.right`
- `core.pivot.anim.rifle.walk.left`
- `core.pivot.anim.rifle.jog.fwd`
- `core.pivot.anim.rifle.jog.bwd`
- `core.pivot.anim.rifle.jog.right`
- `core.pivot.anim.rifle.jog.left`

## SPEC

### Prepare pivot sequences and terminal marker

1. Import the 24 FBX members listed in the asset catalog as Animation Sequences. Place each under `${ANIM_ROOT}/<stance>/Pivot/<pace>/` (course `${ANIM_ROOT}` = `/Game/ALS/Animations`). Select `${SKELETON}` (course display name `SK_Mannequin`). Preserve the member basename and authored root track. Use Animation Length = Exported Time, Import Translation and Import Rotation = (0.0, 0.0, 0.0), Import Uniform Scale = 1.0, Convert Scene = true, Force Front XAxis = false, and Convert Scene Unit = false. These are the visible legacy FBX importer settings. `092 01:19-01:54` and `096 02:39`.
2. Bulk-edit those sequences in the Property Matrix. Check `EnableRootMotion` and `Force Root Lock`. The common panel shows `Root Motion Root Lock = Ref Pose`, `Use Normalized Root Motion Scale = true`, `No additive`, and `Linear` interpolation. Set `Curve Compression Settings = CC_UniformIndexable` from `/Game/ALS/CurveCompressions`. The sampled single-sequence panel shows `Rate Scale = 1.0`, `Loop = false`, and a 30 fps animation preview. `092 03:27-04:20`, `096 02:39`, `104 04:16`.
3. Create `/Game/ALS/AnimationNotifires/ANS_ExitPivot` with parent `AnimNotifyState`. The class acts as a marker and needs no custom Blueprint code. Add an instance to notify track `1` near the end of each sequence. The `MM_Pistol_Jog_Bwd_Pivot` tooltip reads start `2.013 s` (frame `60`) and duration `0.221 s`. For the other sequences, exact saved start and duration are `unobserved`. Copy the marker and align its end to each clip's last reachable sample, using the observed duration as the course example. Keep the start inside the clip and verify the state becomes active during normal playback. `096 01:00-03:48`.
4. Add and apply `DistanceCurveModifier` to all 24 sequences through Animation Modifiers and save. Use the generated `Distance` curve in both distance-matching nodes. In `MM_Pistol_Walk_Fwd_Pivot`, the displayed first key is `(0, -125.339)` and the selected last key is `(2.133333, 371.089142)`. These are readbacks for that clip. Full curve samples and modifier internals are `unobserved`. Derive them by applying the same modifier to each clip's preserved root track. Check that distance starts negative, crosses zero at the turnaround, and increases as the clip starts in the opposite direction. `104 03:42-04:39`.

Use the unmodified engine-assigned bone compression and frame-stripping presets read from the imported sequences. Preserve root-track resolution and the final marker sample. Pivot modifier Details have evidence `unobserved`. Use CORE04's modifier configuration as the initial fitting rule and verify the signed brake-to-launch curve on each asset.

### Install the outer Pivot state

Create a non-global state alias `PivotAlias` with exactly `Start`, `Cycle`, and `Stop` checked. `LocomotionSM` enters at `Idle`. The preexisting states use their upstream `IdleLayer`, `StartLayer`, `CycleLayer`, and `StopLayer` definitions. Keep the eight CORE04 edges and the machine's one-transition limit. Append these four edges.

| From | To | Duration (s) | Blend Logic | Mode | Automatic Rule | Rule Graph |
|---|---|---:|---|---|---|---|
| PivotAlias | Pivot | unobserved | unobserved | unobserved | unobserved | PivotAlias to Pivot |
| Pivot | Cycle | unobserved | unobserved | unobserved | unobserved | Pivot to Cycle (angular) |
| Pivot | Stop | 0.2 | Standard Blend | Hermite-Cubic InOut | false | shared Stop |
| Pivot | Cycle | unobserved | unobserved | unobserved | unobserved | Pivot to Cycle (notify) |

- For the unobserved transition Details, instantiate separate ordinary wired transitions in the creation order above and retain their tested editor defaults when course asset readback is unavailable. The new `Pivot -> Stop` transition shows priority 1, Bidirectional false, automatic trigger time -1.0, no sync group and no custom crossfade selected at creation.
- Both Pivot-to-Cycle rules remain present. The notify rule is a separate transition, so either predicate can provide an exit. Serialized tie-breaking priority for the new edges is `unobserved`. Keep the existing shared `Stop` rule and verify release during Pivot produces the Stop behavior before returning to Idle. If readback is unavailable and exits conflict in the target integration, give Stop precedence when input is released as an integration policy.
- Store `PivotAcceleration2D` as a Vector in `AccelerationData`. `SetupPivotState` samples it once on outer Pivot relevance. The inner A/B transitions read this same outer snapshot through `GetABPBase`.

Create `PivotLayer` in `ALI_Lyra`, Group Default, zero input poses and one local output. Add an empty host fallback and an implementation on the layer parent. Set both graph blend times to 0.15 s and profiles None on both Blueprints (220). Read the shared `[HOOK:SharedStopRule]` for Pivot -> Stop. The duplicate name `Stop` used for the shared rule refers to the transition rule graph, distinct from the Stop state's pose body.

```yaml
graph: "${ABP_ASSET}.LocomotionSM.PivotAlias to Pivot"
purpose: Enter Pivot when present planar acceleration opposes present planar velocity.
evidence: frame_verified
nodes:
  Vel: {type: Get CharacterVelocity2D, existing: true}
  Accel: {type: Get Acceleration2D, existing: true}
  NormV: {type: Normalize, inputs: {Tolerance: 0.0001}}
  NormA: {type: Normalize, inputs: {Tolerance: 0.0001}}
  Dot: {type: Dot Product}
  Less: {type: Less, inputs: {B: 0.0}}
  Result: {type: Result}
exec: []
data:
  - Vel.Character Velocity 2D -> NormV.A
  - Accel.Acceleration 2D -> NormA.A
  - NormV.Return Value -> Dot.A
  - NormA.Return Value -> Dot.B
  - Dot.Return Value -> Less.A
  - Less.Return Value -> Result.Can Enter Transition
notes:
  - "094 03:03 and 05:15. With nonzero directions the strict test means an obtuse angle. A zero dot does not enter Pivot."
```

```yaml
graph: "${ABP_ASSET}.LocomotionSM.Pivot"
purpose: Evaluate the linked pivot pose and capture the initial acceleration at state relevance.
evidence: frame_verified
nodes:
  Layer:
    type: Linked Anim Layer
    interface: ALI_Lyra
    "details": {Layer: PivotLayer, Instance Class: None, Receive Notifies from Linked Instances: false, Propagate Notifies to Linked Instances: false, Tag: None}
  Output: {type: Output Animation Pose, bindings: {On Become Relevant: SetupPivotState}}
exec: []
data:
  - Layer.Pose -> Output.Result
notes:
  - "[HOOK:PivotLayerPose]"
  - "097 00:24-00:40. The existing layer resolver selects the profile implementation. Interface group Default, no input poses."
```

```yaml
graph: "${ABP_ASSET}.SetupPivotState"
purpose: Capture the acceleration used by the outer angle exit and the inner repivot rule.
evidence: frame_verified
nodes:
  Entry: {type: Function Entry, outputs: [Context, Node]}
  Accel: {type: Get Acceleration2D, existing: true}
  Save: {type: Set PivotAcceleration2D}
exec:
  - Entry.Then -> Save.Execute
data:
  - Accel.Acceleration 2D -> Save.Pivot Acceleration 2D
notes:
  - "095 02:46-02:55. Context and Node are unused. The visible Return Node is disconnected."
```

```yaml
graph: "${ABP_ASSET}.LocomotionSM.Pivot to Cycle angular"
purpose: Return to Cycle when velocity diverges from either direction of the captured pivot axis.
evidence: frame_verified
nodes:
  Vel: {type: Get CharacterVelocity2D, existing: true}
  Saved: {type: Get PivotAcceleration2D}
  NormV: {type: Normalize, inputs: {Tolerance: 0.0001}}
  NormA: {type: Normalize, inputs: {Tolerance: 0.0001}}
  Dot: {type: Dot Product}
  Abs: {type: Absolute}
  Less: {type: Less, inputs: {B: 0.9}}
  Result: {type: Result}
exec: []
data:
  - Vel.Character Velocity 2D -> NormV.A
  - Saved.Pivot Acceleration 2D -> NormA.A
  - NormV.Return Value -> Dot.A
  - NormA.Return Value -> Dot.B
  - Dot.Return Value -> Abs.A
  - Abs.Return Value -> Less.A
  - Less.Return Value -> Result.Can Enter Transition
notes:
  - "095 04:14-06:12. The saved vector is sampled on outer state entry. For nonzero vectors, the rule rejects near parallel and near antiparallel axes."
```

```yaml
graph: "${ABP_ASSET}.LocomotionSM.Pivot to Cycle notify"
purpose: Return to Cycle while the pivot exit marker is active in the source state.
evidence: frame_verified
nodes:
  WasActive: {type: Was Anim Notify State Active in Source State (Pivot), inputs: {Anim Notify State Type: ANS_ExitPivot}}
  Result: {type: Result}
exec: []
data:
  - WasActive.Return Value -> Result.Can Enter Transition
notes:
  - "096 01:57. Use the source-state query with the notify-state class."
```

At `[HOOK:OrientationDataUpdated]` extend the host's existing `UpdateOrientationData` without creating a second update function. Insert acceleration-angle calculation immediately after the velocity-angle setter and acceleration-direction classification after the velocity direction setter. Preserve the prior-direction snapshot before both.

```yaml
graph: "${ABP_ASSET}.UpdateOrientationData"
purpose: Add acceleration direction using the existing directional classification and its hysteresis.
evidence: frame_verified
variables:
  AccelerationLocomotionAngle: {type: Float, category: LocomotionData}
  AccelerationLocomotionDirection: {type: E_LocomotionDirections, category: LocomotionData}
nodes:
  AfterVelAngle: {type: Set VelocityLocomotionAngle, existing: true}
  Accel: {type: Get Acceleration2D, existing: true}
  Rotation: {type: Get WorldRotation, existing: true}
  Angle: {type: Calculate Direction}
  SetAngle: {type: Set AccelerationLocomotionAngle}
  UpstreamDir: {type: Calculate Lcomotion Direction, existing: true}
  SetUpstreamDir: {type: Set VelocityLocomotionDirection, existing: true}
  GetAngle: {type: Get AccelerationLocomotionAngle}
  GetDir: {type: Get AccelerationLocomotionDirection}
  CalcDir: {type: Calculate Lcomotion Direction, inputs: {Target: self, Backward Min: -130.0, Backward Max: 130.0, Forward Min: -50.0, Forward Max: 50.0, Dead Zone: 20.0}}
  SetDir: {type: Set AccelerationLocomotionDirection}
exec:
  - AfterVelAngle.Then -> SetAngle.Execute
  - SetAngle.Then -> UpstreamDir.Execute
  - UpstreamDir.Then -> SetUpstreamDir.Execute
  - SetUpstreamDir.Then -> CalcDir.Execute
  - CalcDir.Then -> SetDir.Execute
data:
  - Accel.Acceleration 2D -> Angle.Velocity
  - Rotation.World Rotation -> Angle.Base Rotation
  - Angle.Return Value -> SetAngle.Acceleration Locomotion Angle
  - GetAngle.Acceleration Locomotion Angle -> CalcDir.Current Locomotion Angle
  - GetDir.Acceleration Locomotion Direction -> CalcDir.Current Direction
  - CalcDir.Return Value -> SetDir.Acceleration Locomotion Direction
notes:
  - "100 01:58-03:44. Patch the existing update chain. Preserve its original velocity and last-frame data links. Read the previously stored acceleration direction before overwriting it."
```

### Implement the inner machine and asset selection

Implement `PivotLayer` in `ABP_Layers`. Create `PivotSM` and wire to `Output Pose.Result`. Its full state set is `A` and `B`. Entry goes to `A`. Create two one-way transitions, share one transition rule `WantToPivot`, and copy the pose definition below into each state with a separate Sequence Evaluator. Each call to `SetupPivotAnims` operates on the evaluator supplied by the state that becomes relevant.

| From | To | Duration (s) | Blend Logic | Mode | Automatic Rule | Rule Graph |
|---|---|---:|---|---|---|---|
| A | B | 0.2 (inferred) | Standard Blend (inferred) | Hermite-Cubic InOut (inferred) | false (inferred) | WantToPivot |
| B | A | 0.2 | Standard Blend | Hermite-Cubic InOut | false | WantToPivot |

Evidence for the A-to-B blend defaults is `inferred` by bilateral construction with the same fresh-transition settings and shared rule as B-to-A. Serialized readback of that individual edge is `unobserved`. Use ordinary separate transitions with the observed reverse-edge settings if the original asset is unavailable. `097 05:34`, `098 00:35`, `098 03:32`.

```yaml
graph: "${LAYER_PARENT}.PivotLayer"
purpose: Return the result of the nested pivot state machine.
evidence: frame_verified
nodes:
  Pivot: {type: State Machine, name: PivotSM, details: {Max Transitions Per Frame: 3, Max Transitions Requests: 32, Skip First Update Transition: true, Reinitialize on Becoming Relevant: true, Create Notify Meta Data: true, Allow Conduit Entry States: false}}
  Result: {type: Output Pose, layer: PivotLayer}
exec: []
data:
  - Pivot.Pose -> Result.Result
notes:
  - "097 03:20."
```

```yaml
graph: "${LAYER_PARENT}.PivotLayer.PivotSM.WantToPivot"
purpose: Switch evaluator states when the current input still opposes motion and motion has left the saved pivot axis.
evidence: frame_verified
nodes:
  Vel: {type: Property Access, path: GetABPBase.CharacterVelocity2D}
  Accel: {type: Property Access, path: GetABPBase.Acceleration2D}
  NormV: {type: Normalize, inputs: {Tolerance: 0.0001}}
  NormA: {type: Normalize, inputs: {Tolerance: 0.0001}}
  LiveDot: {type: Dot Product}
  LiveLess: {type: Less, inputs: {B: 0.0}}
  Vel2: {type: Property Access, path: GetABPBase.CharacterVelocity2D}
  Saved: {type: Property Access, path: GetABPBase.PivotAcceleration2D}
  NormV2: {type: Normalize, inputs: {Tolerance: 0.0001}}
  NormSaved: {type: Normalize, inputs: {Tolerance: 0.0001}}
  SavedDot: {type: Dot Product}
  Abs: {type: Absolute}
  SavedLess: {type: Less, inputs: {B: 0.9}}
  And: {type: AND Boolean}
  Result: {type: Result}
exec: []
data:
  - Vel.Value -> NormV.A
  - Accel.Value -> NormA.A
  - NormV.Return Value -> LiveDot.A
  - NormA.Return Value -> LiveDot.B
  - LiveDot.Return Value -> LiveLess.A
  - Vel2.Value -> NormV2.A
  - Saved.Value -> NormSaved.A
  - NormV2.Return Value -> SavedDot.A
  - NormSaved.Return Value -> SavedDot.B
  - SavedDot.Return Value -> Abs.A
  - Abs.Return Value -> SavedLess.A
  - LiveLess.Return Value -> And.A
  - SavedLess.Return Value -> And.B
  - And.Return Value -> Result.Can Enter Transition
notes:
  - "098 02:49-03:20. A and B read the same outer PivotAcceleration2D. The graph compares velocity against the snapshot in the second dot."
```

Add member variables `WalkPivotAnimations` and `JogPivotAnimations`, type `S_DirectionalAnimations`, category `Pivot`. Assign both structs in each linked child class. For every row below, each cell is a full asset basename. The slot names are the intended launch directions after the pivot.

| Linked child | Pace | Forward | Backward | Right | Left |
|---|---|---|---|---|---|
| ABP_Pistol | Walk | `MM_Pistol_Walk_Bwd_Pivot` | `MM_Pistol_Walk_Fwd_Pivot` | `MM_Pistol_Walk_Left_Pivot` | `MM_Pistol_Walk_Right_Pivot` |
| ABP_Pistol | Jog | `MM_Pistol_Jog_Bwd_Pivot` | `MM_Pistol_Jog_Fwd_Pivot` | `MM_Pistol_Jog_Left_Pivot` | `MM_Pistol_Jog_Right_Pivot` |
| ABP_Rifle | Walk | `MM_Rifle_Walk_Bwd_Pivot` | `MM_Rifle_Walk_Fwd_Pivot` | `MM_Rifle_Walk_Left_Pivot` | `MM_Rifle_Walk_Right_Pivot` |
| ABP_Rifle | Jog | `MM_Rifle_Jog_Bwd_Pivot` | `MM_Rifle_Jog_Fwd_Pivot` | `MM_Rifle_Jog_Left_Pivot` | `MM_Rifle_Jog_Right_Pivot` |
| ABP_UnArmed | Walk | `MM_Unarmed_Walk_Bwd_Pivot` | `MM_Unarmed_Walk_Fwd_Pivot` | `MM_Unarmed_Walk_Left_Pivot` | `MM_Unarmed_Walk_Right_Pivot` |
| ABP_UnArmed | Jog | `MM_Unarmed_Jog_Bwd_Pivot` | `MM_Unarmed_Jog_Fwd_Pivot` | `MM_Unarmed_Jog_Left_Pivot` | `MM_Unarmed_Jog_Right_Pivot` |

`101 02:18-05:24`. The clip's name identifies the direction it is stopping. The Pistol and Rifle mappings use the corresponding stance pose, with the same stop/start convention as Unarmed. The Rifle and Unarmed panels show Root Motion from Montages Only in their inherited defaults.

Before CORE07 installs crouch pivots use the Walking selection on the Crouching branch. The clip's direction name encodes the old motion. Bind by launch direction using the inverse table above.

```yaml
graph: "${LAYER_PARENT}.SelectedPivotAnim"
purpose: Return the non-looping pivot sequence for the requested acceleration direction and pace.
evidence: frame_verified
nodes:
  Walk: {type: Get WalkPivotAnimations}
  Jog: {type: Get JogPivotAnimations}
  BreakWalk: {type: Break S_DirectionalAnimations}
  BreakJog: {type: Break S_DirectionalAnimations}
  WalkIndex: {type: Property Access, path: GetABPBase.AccelerationLocomotionDirection}
  JogIndex: {type: Property Access, path: GetABPBase.AccelerationLocomotionDirection}
  Gate: {type: Property Access, path: GetABPBase.CurrentGate}
  WalkSelect: {type: Select, options: [Forward, Backward, Right, Left]}
  JogSelect: {type: Select, options: [Forward, Backward, Right, Left]}
  GateSelect: {type: Select, options: [Walking, Jogging, Crouching]}
  Return: {type: Return Node, inputs: {Return Value: AnimSequence}}
exec: []
data:
  - Walk.Walk Pivot Animations -> BreakWalk.S Directional Animations
  - Jog.Jog Pivot Animations -> BreakJog.S Directional Animations
  - WalkIndex.Value -> WalkSelect.Index
  - JogIndex.Value -> JogSelect.Index
  - BreakWalk.Forward -> WalkSelect.Forward
  - BreakWalk.Backward -> WalkSelect.Backward
  - BreakWalk.Right -> WalkSelect.Right
  - BreakWalk.Left -> WalkSelect.Left
  - BreakJog.Forward -> JogSelect.Forward
  - BreakJog.Backward -> JogSelect.Backward
  - BreakJog.Right -> JogSelect.Right
  - BreakJog.Left -> JogSelect.Left
  - Gate.Value -> GateSelect.Index
  - WalkSelect.Return Value -> GateSelect.Walking
  - WalkSelect.Return Value -> GateSelect.Crouching
  - JogSelect.Return Value -> GateSelect.Jogging
  - GateSelect.Return Value -> Return.Return Value
notes:
  - "101 05:53-06:16. Pure, Thread Safe, category Pivot. The selectors use matching struct field names. The reversal is in the class defaults."
```

```yaml
graph: "${LAYER_PARENT}.SetupPivotAnims"
purpose: Select the sequence with inertial blending and reset its explicit time on evaluator relevance.
evidence: frame_verified
variables:
  SequenceEvaluator: {type: Sequence Evaluator Reference, scope: local}
nodes:
  Entry: {type: Function Entry, outputs: [Context, Node]}
  Cast: {type: Convert to Sequence Evaluator, pure: true}
  Store: {type: Set SequenceEvaluator}
  Ref: {type: Get SequenceEvaluator}
  RefForTime: {type: Get SequenceEvaluator}
  Context: {type: Get Context}
  Select: {type: Selected Pivot Anim, pure: true}
  Change: {type: Set Sequence with Inertial Blending, inputs: {Blend Time: 0.2}}
  Time: {type: Set Explicit Time, inputs: {Time: 0.0}}
exec:
  - Entry.Then -> Store.Execute
  - Store.Then -> Change.Execute
  - Change.Then -> Time.Execute
data:
  - Entry.Node -> Cast.Node
  - Cast.Sequence Evaluator -> Store.Sequence Evaluator
  - Select.Return Value -> Change.Sequence
  - Context.Context -> Change.Update Context
  - Ref.Sequence Evaluator -> Change.Sequence Evaluator
  - RefForTime.Sequence Evaluator -> Time.Sequence Evaluator
notes:
  - "099 02:19 and 101 06:57. Thread Safe, category Pivot. Context is the function argument. The conversion Result output is unused."
```

### Drive each evaluator with the current motion phase

The same thread-safe update binding runs in A and B. Negative dot selects the braking half. Zero and positive dot select the launch half. Sequence reselection is evaluated during each braking update and changes the clip only when the object references differ. The `Then 1` distance match runs even when reselection leaves the clip unchanged.

```yaml
graph: "${LAYER_PARENT}.UpdatePivotAnims"
purpose: Update the active evaluator with target distance before the turnaround and traveled distance after it.
evidence: frame_verified
variables:
  SequenceEvaluator: {type: Sequence Evaluator Reference, scope: local}
nodes:
  Entry: {type: Function Entry, outputs: [Context, Node]}
  Cast: {type: Convert to Sequence Evaluator, pure: true}
  Store: {type: Set SequenceEvaluator}
  Vel: {type: Property Access, path: GetABPBase.CharacterVelocity2D}
  Accel: {type: Property Access, path: GetABPBase.Acceleration2D}
  NormV: {type: Normalize, inputs: {Tolerance: 0.0001}}
  NormA: {type: Normalize, inputs: {Tolerance: 0.0001}}
  Dot: {type: Dot Product}
  Less: {type: Less, inputs: {B: 0.0}}
  Phase: {type: Branch}
  Order: {type: Sequence}
  ReadRef: {type: Get SequenceEvaluator}
  Current: {type: Get Sequence}
  Desired: {type: Selected Pivot Anim}
  Different: {type: Not Equal (Object)}
  Reselect: {type: Branch}
  ChangeRef: {type: Get SequenceEvaluator}
  ChangeContext: {type: Get Context}
  Change: {type: Set Sequence with Inertial Blending, inputs: {Blend Time: 0.2}}
  MatchRef: {type: Get SequenceEvaluator}
  PredictAccel: {type: Property Access, path: GetABPBase.Acceleration2D}
  PredictVel: {type: Property Access, path: GetABPBase.CharacterVelocity2D}
  Friction: {type: Property Access, path: GetABPBase.GetCharacterMovement.GroundFriction}
  Predict: {type: Predict Ground Movement Pivot Location}
  Length: {type: Vector Length}
  Match: {type: Distance Match to Target, inputs: {Distance Curve Name: Distance}}
  AdvanceContext: {type: Get Context}
  AdvanceRef: {type: Get SequenceEvaluator}
  Delta: {type: Property Access, path: GetABPBase.DeltaLocation}
  Advance: {type: Advance Time by Distance Matching, inputs: {Distance Curve Name: Distance, Play Rate Clamp: {X: 0.75, Y: 1.25}}}
  Return: {type: Return Node}
exec:
  - Entry.Then -> Store.Execute
  - Store.Then -> Phase.Execute
  - Phase.True -> Order.Execute
  - Order.Then 0 -> Reselect.Execute
  - Reselect.True -> Change.Execute
  - Order.Then 1 -> Match.Execute
  - Match.Then -> Return.Execute
  - Phase.False -> Advance.Execute
  - Advance.Then -> Return.Execute
data:
  - Entry.Node -> Cast.Node
  - Cast.Sequence Evaluator -> Store.Sequence Evaluator
  - Vel.Value -> NormV.A
  - Accel.Value -> NormA.A
  - NormV.Return Value -> Dot.A
  - NormA.Return Value -> Dot.B
  - Dot.Return Value -> Less.A
  - Less.Return Value -> Phase.Condition
  - ReadRef.Sequence Evaluator -> Current.Sequence Evaluator
  - Current.Return Value -> Different.A
  - Desired.Return Value -> Different.B
  - Different.Return Value -> Reselect.Condition
  - ChangeRef.Sequence Evaluator -> Change.Sequence Evaluator
  - ChangeContext.Context -> Change.Update Context
  - Desired.Return Value -> Change.Sequence
  - PredictAccel.Value -> Predict.Acceleration
  - PredictVel.Value -> Predict.Velocity
  - Friction.Value -> Predict.Ground Friction
  - Predict.Return Value -> Length.A
  - Length.Return Value -> Match.Distance to Target
  - MatchRef.Sequence Evaluator -> Match.Sequence Evaluator
  - AdvanceContext.Context -> Advance.Update Context
  - AdvanceRef.Sequence Evaluator -> Advance.Sequence Evaluator
  - Delta.Value -> Advance.Distance Traveled
notes:
  - "[HOOK:PivotEvaluatorUpdate]"
  - "102 02:51-03:22, 103 03:01, 104 04:39, 105 02:14-02:29, 106 05:38."
  - "Category Pivot. Context getters refer to the callback argument. Conversion Result is unused."
  - "The predictor consumes the original planar vectors. Normalized vectors are used only for the phase condition. The distance passed to Distance Match to Target is the direct nonnegative vector length."
  - "Play Rate Clamp is the two-component constant displayed inline as X and Y. Distance Traveled is the upstream scalar displacement per update."
```

The course snapshots acceleration once when outer Pivot becomes relevant. The nested evaluators use live acceleration for phase selection and use the outer snapshot for the repeated-turn predicate and angular exit. At normalized dot zero use the launch branch in both time and pose evaluations.

```yaml
graph: "${LAYER_PARENT}.PivotLayer.PivotSM.A"
purpose: Evaluate the pivot asset with additive lean and switch orientation input at the brake-to-launch boundary.
evidence: frame_verified
nodes:
  Eval:
    type: Sequence Evaluator
    bindings: {On Initial Update: None, On Become Relevant: SetupPivotAnims, On Update: UpdatePivotAnims}
    "details": {Sequence: None, Sequence Binding: Dynamic, Explicit Time: 0.0, Explicit Time Binding: Dynamic, Start Position: 0.0, Should Loop: false, Teleport to Explicit Time: false, Group Name: None, Group Role: Can be Leader, Method: Do Not Sync, Ignore for Relevancy Test: false}
  LeanAngle: {type: Property Access, path: GetABPBase.LeanAngle}
  Gate: {type: Property Access, path: GetABPBase.CurrentGate}
  LeanGate: {type: Select, inputs: {Walking: 0.2, Jogging: 1.0, Crouching: 0.2}}
  Lean: {type: Blendspace Player, asset: BS_lean}
  Add: {type: Apply Additive, inputs: {Alpha: 1.0}}
  ToComponent: {type: Local To Component}
  Warp:
    type: Orientation Warping
    inputs: {Alpha: 1.0}
    "details":
      Mode: Graph
      Min Root Motion Speed Threshold: 0.0
      Locomotion Angle Delta Threshold: 90.0
      Spine Bones: ["${BONE_SPINE_01}", "${BONE_SPINE_02}", "${BONE_SPINE_03}", "${BONE_SPINE_04}", "${BONE_SPINE_05}"]
      IK Foot Root Bone: "${BONE_IK_FOOT_ROOT}"
      IK Foot Bones: ["${BONE_IK_FOOT_L}", "${BONE_IK_FOOT_R}"]
      Rotation Axis: Z
      Distributed Bone Orientation Alpha: 0.75
      Rotation Interp Speed: 10.0
      Debug Draw Scale: 1.0
      Enable Debug Draw: false
  ToLocal: {type: Component To Local}
  Vel: {type: Property Access, path: GetABPBase.CharacterVelocity2D}
  Accel: {type: Property Access, path: GetABPBase.Acceleration2D}
  NormV: {type: Normalize, inputs: {Tolerance: 0.0001}}
  NormA: {type: Normalize, inputs: {Tolerance: 0.0001}}
  Dot: {type: Dot Product}
  Less: {type: Less, inputs: {B: 0.0}}
  VelAngle: {type: Property Access, path: GetABPBase.VelocityLocomotionAngle}
  AccelAngle: {type: Property Access, path: GetABPBase.AccelerationLocomotionAngle}
  PickAngle: {type: Select Float}
  Output: {type: Output Animation Pose}
exec: []
data:
  - Eval.Pose -> Add.Base
  - LeanAngle.Value -> Lean.LeanAngle
  - Gate.Value -> LeanGate.Index
  - LeanGate.Return Value -> Lean.Gate
  - Lean.Pose -> Add.Additive
  - Add.Pose -> ToComponent.Pose
  - ToComponent.Pose -> Warp.Component Pose
  - Warp.Pose -> ToLocal.Pose
  - ToLocal.Pose -> Output.Result
  - Vel.Value -> NormV.A
  - Accel.Value -> NormA.A
  - NormV.Return Value -> Dot.A
  - NormA.Return Value -> Dot.B
  - Dot.Return Value -> Less.A
  - Less.Return Value -> PickAngle.Pick A
  - VelAngle.Value -> PickAngle.A
  - AccelAngle.Value -> PickAngle.B
  - PickAngle.Return Value -> Warp.Locomotion Angle
notes:
  - "Keep Sequence and Explicit Time dynamic with unexposed pins. Both bindings belong to the evaluator."
  - "Reuse the CORE03 BlendSpace and its existing samples. Keep the source CycleLayer orientation configuration and override the two Pivot-specific values shown above."
  - "Evaluator Reinitialization Behavior and BlendSpace player settings below the captured panel are unobserved. Copy the existing player and retain its asset settings. Read back evaluator settings from course project if available, otherwise retain generated evaluator defaults for controls outside this block."
  - "For state B the copied settings follow directly from the demonstrated copy of the completed A graph."
```

```yaml
graph: "${LAYER_PARENT}.PivotLayer.PivotSM.B"
purpose: Evaluate the pivot asset with additive lean and switch orientation input at the brake-to-launch boundary.
evidence: frame_verified
nodes:
  Eval:
    type: Sequence Evaluator
    bindings: {On Initial Update: None, On Become Relevant: SetupPivotAnims, On Update: UpdatePivotAnims}
    "details": {Sequence: None, Sequence Binding: Dynamic, Explicit Time: 0.0, Explicit Time Binding: Dynamic, Start Position: 0.0, Should Loop: false, Teleport to Explicit Time: false, Group Name: None, Group Role: Can be Leader, Method: Do Not Sync, Ignore for Relevancy Test: false}
  LeanAngle: {type: Property Access, path: GetABPBase.LeanAngle}
  Gate: {type: Property Access, path: GetABPBase.CurrentGate}
  LeanGate: {type: Select, inputs: {Walking: 0.2, Jogging: 1.0, Crouching: 0.2}}
  Lean: {type: Blendspace Player, asset: BS_lean}
  Add: {type: Apply Additive, inputs: {Alpha: 1.0}}
  ToComponent: {type: Local To Component}
  Warp:
    type: Orientation Warping
    inputs: {Alpha: 1.0}
    "details":
      Mode: Graph
      Min Root Motion Speed Threshold: 0.0
      Locomotion Angle Delta Threshold: 90.0
      Spine Bones: ["${BONE_SPINE_01}", "${BONE_SPINE_02}", "${BONE_SPINE_03}", "${BONE_SPINE_04}", "${BONE_SPINE_05}"]
      IK Foot Root Bone: "${BONE_IK_FOOT_ROOT}"
      IK Foot Bones: ["${BONE_IK_FOOT_L}", "${BONE_IK_FOOT_R}"]
      Rotation Axis: Z
      Distributed Bone Orientation Alpha: 0.75
      Rotation Interp Speed: 10.0
      Debug Draw Scale: 1.0
      Enable Debug Draw: false
  ToLocal: {type: Component To Local}
  Vel: {type: Property Access, path: GetABPBase.CharacterVelocity2D}
  Accel: {type: Property Access, path: GetABPBase.Acceleration2D}
  NormV: {type: Normalize, inputs: {Tolerance: 0.0001}}
  NormA: {type: Normalize, inputs: {Tolerance: 0.0001}}
  Dot: {type: Dot Product}
  Less: {type: Less, inputs: {B: 0.0}}
  VelAngle: {type: Property Access, path: GetABPBase.VelocityLocomotionAngle}
  AccelAngle: {type: Property Access, path: GetABPBase.AccelerationLocomotionAngle}
  PickAngle: {type: Select Float}
  Output: {type: Output Animation Pose}
exec: []
data:
  - Eval.Pose -> Add.Base
  - LeanAngle.Value -> Lean.LeanAngle
  - Gate.Value -> LeanGate.Index
  - LeanGate.Return Value -> Lean.Gate
  - Lean.Pose -> Add.Additive
  - Add.Pose -> ToComponent.Pose
  - ToComponent.Pose -> Warp.Component Pose
  - Warp.Pose -> ToLocal.Pose
  - ToLocal.Pose -> Output.Result
  - Vel.Value -> NormV.A
  - Accel.Value -> NormA.A
  - NormV.Return Value -> Dot.A
  - NormA.Return Value -> Dot.B
  - Dot.Return Value -> Less.A
  - Less.Return Value -> PickAngle.Pick A
  - VelAngle.Value -> PickAngle.A
  - AccelAngle.Value -> PickAngle.B
  - PickAngle.Return Value -> Warp.Locomotion Angle
notes:
  - "Keep Sequence and Explicit Time dynamic with unexposed pins. Both bindings belong to the evaluator."
  - "Reuse the CORE03 BlendSpace and its existing samples. Keep the source CycleLayer orientation configuration and override the two Pivot-specific values shown above."
  - "Evaluator Reinitialization Behavior and BlendSpace player settings below the captured panel are unobserved. Copy the existing player and retain its asset settings. Read back evaluator settings from course project if available, otherwise retain generated evaluator defaults for controls outside this block."
  - "For state B the copied settings follow directly from the demonstrated copy of the completed A graph."
```

The angular and notify transitions stay separate. Verify the notify-only path while the angular condition is false. The S1 notify query was captured on the earlier direct-player preview, evidence `unobserved` for delivery from the final linked evaluator. Inspect notify activity on the source state in the target UE version, then exercise the notify path with the linked provider. If the evaluator's marker is visible only in the linked instance, forward its active state to the same dedicated host transition through the provider, clear it on exit, and leave the angular predicate independent [ROBUSTNESS_GUARD].

## VERIFY

- [A] Compile `ALI_Lyra`, `ABP_Base`, `ABP_Layers`, then the three linked children. Read back alias membership, both independent Cycle exits, shared Stop exit and shared `WantToPivot`.
- [A] Inspect all 24 bindings against the directional table. For each clip verify the target skeleton, root track, compression asset, generated `Distance` and terminal marker. Verify two distinct evaluator nodes with the same callbacks and settings.
- [M] Walk and jog forward, then reverse while there is still forward velocity. Inspect the outer Pivot state and nested A. Forward-to-backward should select `Fwd_Pivot`; backward-to-forward should select `Bwd_Pivot`. Repeat left-to-right and right-to-left.
- [M] In an Anim Blueprint debug instance, trace the two update branches. Compare the stopping pose to the predicted pivot distance. Check that the advancing branch uses `DeltaLocation`. Hold the new direction into Cycle and test the terminal marker exit as well as the independent angular departure exit.
- [M] Release movement during the pivot to exercise the shared Stop rule. Change direction repeatedly during Pivot and inspect A/B arbitration. Compare diagonal braking and launch, verifying the velocity angle drives braking and the acceleration angle drives launch.
- [M] Verify with the default unarmed mannequin profile first. Repeat on the Pistol and Rifle linked animation profiles to check the per-class asset tables.
