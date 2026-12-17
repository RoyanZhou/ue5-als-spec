# CORE04 Distance-match locomotion starts and stops

## META

```yaml
spec: UE5-SPEC/2.0
id: CORE04
required: true
domain: start_and_stop_distance_matching
source_episodes: [67, 68, 69, 70, 71, 72, 73, 74, 75, 76, 77, 78, 79, 81, 82, 83, 84, 85, 86, 87, 88, 89, 90, 91, 220]
target_engine: "UE 5.4+"
profile_mode: parameterized
```

## REQUIRES

- CORE02 supplies `LocomotionSM`, the host and linked children, gait snapshots and movement tuning. CORE03 supplies planar direction, lean, pose warping and diagnostics. CORE01 supplies `GetCharacterMovement`.
- Enable Animation Locomotion Library and Animation Modifier Library, and retain Animation Warping. Use one resolved skeleton, root track and foot chain.

## PROVIDES

- `GetAccelerationData`, `Acceleration`, `Acceleration2D`, `IsAccelerating`, prior direction and `DeltaLocation`.
- `LocomotionSM.Start` and `Stop`, eight standing ground transitions and the shared Start/Stop predicates.
- `ALI_Lyra.StartLayer` and `StopLayer` with stock distance matching, and the `CC_UniformIndexable` curve codec asset.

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
- `core.struct.debug_options`
- `core.stop.unarmed.walk.fwd`
- `core.stop.unarmed.walk.bwd`
- `core.stop.unarmed.walk.right`
- `core.stop.unarmed.walk.left`
- `core.stop.unarmed.jog.fwd`
- `core.stop.unarmed.jog.bwd`
- `core.stop.unarmed.jog.right`
- `core.stop.unarmed.jog.left`
- `core.stop.pistol.walk.fwd`
- `core.stop.pistol.walk.bwd`
- `core.stop.pistol.walk.right`
- `core.stop.pistol.walk.left`
- `core.stop.pistol.jog.fwd`
- `core.stop.pistol.jog.bwd`
- `core.stop.pistol.jog.right`
- `core.stop.pistol.jog.left`
- `core.stop.rifle.walk.fwd`
- `core.stop.rifle.walk.bwd`
- `core.stop.rifle.walk.right`
- `core.stop.rifle.walk.left`
- `core.stop.rifle.jog.fwd`
- `core.stop.rifle.jog.bwd`
- `core.stop.rifle.jog.right`
- `core.stop.rifle.jog.left`
- `core.start.unarmed_walk_fwd`
- `core.start.unarmed_walk_bwd`
- `core.start.unarmed_walk_right`
- `core.start.unarmed_walk_left`
- `core.start.unarmed_jog_fwd`
- `core.start.unarmed_jog_bwd`
- `core.start.unarmed_jog_right`
- `core.start.unarmed_jog_left`
- `core.start.pistol_walk_fwd`
- `core.start.pistol_walk_bwd`
- `core.start.pistol_walk_right`
- `core.start.pistol_walk_left`
- `core.start.pistol_jog_fwd`
- `core.start.pistol_jog_bwd`
- `core.start.pistol_jog_right`
- `core.start.pistol_jog_left`
- `core.start.rifle_walk_fwd`
- `core.start.rifle_walk_bwd`
- `core.start.rifle_walk_right`
- `core.start.rifle_walk_left`
- `core.start.rifle_jog_fwd`
- `core.start.rifle_jog_bwd`
- `core.start.rifle_jog_right`
- `core.start.rifle_jog_left`

## SPEC

### Prepare the stop assets

1. Import each FBX member of `67 - 66.StopAnimations.zip` as an Animation Sequence under `${ANIM_ROOT}/<Stance>/Stop/<Jog|Walk>`. The course root is `/Game/ALS/Animations`. Use `${SKELETON}` (course import picker `SK_Mannequin`). The classic FBX animation import dialog shows `Animation Length=Exported Time`, zero translation/rotation, `Import Uniform Scale=1.0`, `Convert Scene=true`, `Force Front XAxis=false` and `Convert Scene Unit=false`. Use Import All for each stance and preserve the FBX basename. Evidence `frame_verified` 067 01:56-02:50.
2. Under Asset Actions, use Edit Selection in Property Matrix for all 24 Animation Sequences. Set `EnableRootMotion=true` and `Force Root Lock=true`. The matrix shows `Root Motion Root Lock=Ref Pose`, `Use Normalized Root Motion Scale=true`, `Additive Anim Type=No additive` and `Interpolation=Linear`. Save. Evidence `frame_verified` 067 04:15.
3. Create `/Game/ALS/CurveCompressions/CC_UniformIndexable` as Curve Compression Settings. Set `Codec=Uniform Indexable`. Bulk assign it to all 24 sequences in `Curve Compression Settings` and save. Evidence `frame_verified` 067 05:18 and 06:19-06:40.
4. Add and apply `DistanceCurveModifier` to all 24 sequences through their Animation Modifiers asset action. Use `Sample Rate=30`, `Curve Name=Distance`, `Stop Speed Threshold=5.0`, `Axis=XY`, `Stop at End=false`, `Reapply Post Owner Change=false`. This is the per-asset modifier configuration shown before the batch application. Save the generated key data and retain compression with `CC_UniformIndexable`. The `MM_Pistol_Jog_Fwd_Stop` example displays `Distance(0.0)=-205.87233` and `Distance(1.033333)=0.0` with a flat tail near zero. Other per-clip keys are `unobserved`. Apply the modifier from the actual root track and verify the compressed curve spans the required range for that direction and gait. Evidence `frame_verified` 078 01:39-03:26.

### Prepare the start assets

1. Import the 24 FBX members of `81 - 80.StartAnimations.zip` as Animation Sequences. For each stance, import the `Start` folder to `${ANIM_ROOT}/<Stance>/` and preserve the `Jog` and `Walk` subfolders and FBX basenames. The course animation root is `/Game/ALS/Animations`. The import target is `${SKELETON}`, which the course picker shows as `SK_Mannequin`. Use `Import All` with `Animation Length=Exported Time`, `Import Translation=(0,0,0)`, `Import Rotation=(0,0,0)`, `Import Uniform Scale=1.0`, `Convert Scene=true`, `Force Front XAxis=false` and `Convert Scene Unit=false`. Evidence `frame_verified` 081 01:53 and 089 04:12.
2. Filter the animation root to the 24 starts. Open `Asset Actions > Edit Selection in Property Matrix` and select all rows. Set `EnableRootMotion=true`, `Force Root Lock=true` and `Curve Compression Settings=CC_UniformIndexable`. The example shows `Root Motion Root Lock=Ref Pose`, `Use Normalized Root Motion Scale=true`, `Additive Anim Type=No additive` and `Loop=false`. The compressor `Codec` is `Uniform Indexable`. Save and use `Compress` on the compressor asset to update sequence curve compression. Evidence `frame_verified` 081 03:25-04:13 and 089 04:43.
3. In the same 24-asset selection, use `Animation Modifiers > Add Modifier` and apply `DistanceCurveModifier`. Set `Sample Rate=30`, `Curve Name=Distance`, `Stop Speed Threshold=5.0`, `Axis=XY`, `Stop at End=false` and `Reapply Post Owner Change=false`. Save the modified sequences with root motion and root lock enabled. Evidence `frame_verified` 089 04:24-05:07. In `MM_Pistol_Jog_Bwd_Start`, the curve starts at time 0 and value 0. The selected key reads `Time=2.2` and `Value=1131.427979`. A later cursor tooltip reads `2.267` and `1131.428` on the flat extension. Other sampled keys are `unobserved`. Regenerate each curve from the corresponding root track and read it back after compression.

### Extend the shared animation snapshot

Create public, impure, thread-safe `GetAccelerationData` in `AccelerationData`. The three variables are `Acceleration` (Vector), `Acceleration2D` (Vector), `IsAccelerating` (Boolean default false), all under `AccelerationData`.

```yaml
graph: "${ABP_ASSET}.GetAccelerationData"
purpose: Cache current movement input acceleration and its planar nonzero test.
evidence: frame_verified
nodes:
  N1: {type: Function Entry}
  N2: {type: Property Access, path: GetCharacterMovement.GetCurrentAcceleration}
  N3: {type: Set Acceleration}
  N4: {type: Get Acceleration}
  N5: {type: Multiply (Vector by Vector), inputs: {B: {X: 1.0, Y: 1.0, Z: 0.0}}}
  N6: {type: Set Acceleration 2D, variable: Acceleration2D}
  N7: {type: Get Acceleration 2D, variable: Acceleration2D}
  N8: {type: Vector Length XY}
  N9: {type: Nearly Equal (Float), inputs: {B: 0.0, Error Tolerance: 0.000001}}
  N10: {type: NOT}
  N11: {type: Set Is Accelerating, variable: IsAccelerating}
exec:
  - N1.Then -> N3.Execute
  - N3.Then -> N6.Execute
  - N6.Then -> N11.Execute
data:
  - N2.Value -> N3.Acceleration
  - N4.Acceleration -> N5.A
  - N5.Return Value -> N6.Acceleration 2D
  - N7.Acceleration 2D -> N8.A
  - N8.Return Value -> N9.A
  - N9.Return Value -> N10.A
  - N10.Return Value -> N11.Is Accelerating
```

```yaml
graph: "${ABP_ASSET}.BlueprintThreadSafeUpdateAnimation"
section: Acceleration insertion
purpose: Update acceleration after velocity and before location in the existing chain.
evidence: frame_verified
nodes:
  N1: {type: Get Velocity Data, existing: true, inputs: {Target: self}}
  N2: {type: Get Acceleration Data, inputs: {Target: self}}
  N3: {type: Get Location Data, existing: true, inputs: {Target: self}}
exec:
  - N1.Then -> N2.Execute
  - N2.Then -> N3.Execute
data: []
```

Add `LastFrameVelocityLocomotionDirection: E_LocomotionDirections` in the locomotion-data category. Before writing the new velocity angle, snapshot the prior direction in the existing `UpdateOrientationData` entry chain. Keep the existing write and downstream orientation classifier.

```yaml
graph: "${ABP_ASSET}.UpdateOrientationData"
section: Capture prior locomotion direction
purpose: Save the currently stored direction before evaluating the next direction.
evidence: frame_verified
nodes:
  N1: {type: Function Entry, existing: true}
  N2: {type: Get Velocity Locomotion Direction, variable: VelocityLocomotionDirection}
  N3: {type: Set Last Frame Velocity Locomotion Direction, variable: LastFrameVelocityLocomotionDirection}
  N4: {type: Set Velocity Locomotion Angle, variable: VelocityLocomotionAngle, existing: true}
exec:
  - N1.Then -> N3.Execute
  - N3.Then -> N4.Execute
data:
  - N2.Velocity Locomotion Direction -> N3.Last Frame Velocity Locomotion Direction
notes:
  - "083 02:04-02:39. Keep upstream Calculate Direction with Character Velocity 2D and World Rotation feeding the angle setter. Keep Calculate Lcomotion Direction and Set Velocity Locomotion Direction downstream."
  - "The existing Calculate Lcomotion Direction call visibly retains Backward Min -130.0, Backward Max 130.0, Forward Min -50.0, Forward Max 50.0 and Dead Zone 20.0."
```

Add `LastFrameWorld Location: Vector` and `DeltaLocation: Float` in LocationData. Extend `GetLocationData` with the previous-sample copy and magnitude below. Leave the CORE02 gait snapshot after orientation. On the first valid location update seed the previous position from the current world sample before measuring motion [ROBUSTNESS_GUARD]. Use an AnimInstance member Boolean `HasLocationHistory` initialized false. After the seed set it true. On subsequent updates use the ordinary sample order below. Reset it when the ownership adapter reports a discontinuous transform or an exit from traversal. This avoids a displacement equal to the distance from world origin at a nonzero spawn.

```yaml
graph: "${ABP_ASSET}.GetLocationData"
purpose: Compute character displacement magnitude in world units per animation update.
evidence: frame_verified
nodes:
  N1: {type: Function Entry, existing: true}
  N2: {type: Get World Location, variable: worldLocation}
  N3: {type: Set Last Frame World Location, variable: LastFrameWorld Location}
  N4: {type: Property Access, path: GetOwningActor.GetActorLocation, call_site: Pre-Event Graph, existing: true}
  N5: {type: Set World Location, variable: worldLocation, existing: true}
  N6: {type: Get World Location, variable: worldLocation}
  N7: {type: Get Last Frame World Location, variable: LastFrameWorld Location}
  N8: {type: Subtract (Vector)}
  N9: {type: Vector Length}
  N10: {type: Set Delta Location, variable: DeltaLocation}
exec:
  - N1.Then -> N3.Execute
  - N3.Then -> N5.Execute
  - N5.Then -> N10.Execute
data:
  - N2.World Location -> N3.Last Frame World Location
  - N4.Value -> N5.World Location
  - N6.World Location -> N8.A
  - N7.Last Frame World Location -> N8.B
  - N8.Return Value -> N9.A
  - N9.Return Value -> N10.Delta Location
notes:
  - "[HOOK:GroundDistanceSample]"
  - "089 01:50-03:15. The observed node is Vector Length with XYZ. The authored animation curve uses XY root distance. Test distance matching on the grounded locomotion path."
  - "Initial previous-position handling is unobserved. Read back upstream initialization and check the first sample at a nonzero spawn location."
```

### Author the standing ground topology

`Entry` routes to `Idle`. The `Idle`, `Cycle` and `Stop` internal poses remain the upstream linked `IdleLayer`, `CycleLayer` and `StopLayer`. Remove `Idle -> Cycle`. Add `Start` and connect its pose to `ALI_Lyra.StartLayer`. Use the following table to create three individual `Start -> Cycle` edges and the acceleration-driven links. Evidence `frame_verified` 082-086 and 090.

| From | To | Duration (s) | Blend Logic | Mode | Automatic Rule | Rule Graph |
|---|---|---:|---|---|---|---|
| Idle | Start | 0.2 | Inertialization | Hermite-Cubic InOut | false | Shared Start |
| Start | Cycle | 0.25 | Inertialization | Hermite-Cubic InOut | false | Speed |
| Start | Cycle | 0.25 | Inertialization | Hermite-Cubic InOut | false | Direction |
| Start | Cycle | 0.25 | Inertialization | Hermite-Cubic InOut | false | Gate |
| Cycle | Stop | 0.2 | Inertialization | Hermite-Cubic InOut | false | Shared Stop |
| Stop | Idle | 0.2 | Inertialization | Hermite-Cubic InOut | false | Existing Stop to Idle |
| Start | Stop | 0.2 | Standard Blend | Hermite-Cubic InOut | false | Shared Stop |
| Stop | Start | 0.2 | Standard Blend | Hermite-Cubic InOut | false | Shared Start |

- Set `Max Transitions Per Frame=1` on the `LocomotionSM` AnimGraph node. The course changes this from 3 so the first direction sample on a start cannot drive a second state transition in the same update. The node also shows `Max Transitions Requests=32`, `Skip First Update Transition=true`, `Reinitialize on Becoming Relevant=true`, `Create Notify Meta Data=true` and `Allow Conduit Entry States=false`. The downstream node is `Inertialization` and its output feeds `Output Pose`. Evidence `frame_verified` 085 03:23-03:32.
- Blend mode value is the Details panel setting. `Blend Profile=None` and `Custom Blend Curve=None` where visible. `Automatic Rule Trigger Time=-1.0` and `Sync Group Name to Require Valid Markers Rule=None`. Shown transitions have `Priority Order=1`. The tie-break order for simultaneous true rules is `unobserved`. Keep the course edge creation order and verify competition between release, gait change and direction change on the target engine.
- The Stop to Idle rule consumes the speed and acceleration snapshots defined below.

Wire Idle and Cycle from CORE02. Bind the state bodies below to StartLayer and StopLayer. The host owns transitions and evaluates pose only. Leave both ground lanes inertialized through the existing host node. CORE05 extends the same machine via the shared Stop rule.

```yaml
graph: "${ABP_ASSET}.LocomotionSM.SharedStart"
purpose: Enter Start from Idle or Stop when acceleration is present.
evidence: frame_verified
nodes:
  N1: {type: Get Is Accelerating, variable: IsAccelerating}
  N2: {type: Result}
exec: []
data:
  - N1.Is Accelerating -> N2.Can Enter Transition
notes:
  - "Promote Idle to Start transition rule to shared Start and use it on Stop to Start."
```

```yaml
graph: "${ABP_ASSET}.LocomotionSM.SharedStop"
purpose: Enter Stop when acceleration ceases during Cycle or Start.
evidence: frame_verified
nodes:
  N1: {type: Get Is Accelerating, variable: IsAccelerating}
  N2: {type: NOT Boolean}
  N3: {type: Result}
exec: []
data:
  - N1.Is Accelerating -> N2.A
  - N2.Return Value -> N3.Can Enter Transition
notes:
  - "[HOOK:SharedStopRule]"
  - "Promote the inherited Cycle to Stop rule to shared Stop and use it on Start to Stop."
```

```yaml
graph: "${ABP_ASSET}.LocomotionSM.Start to Cycle"
section: Speed
purpose: Enter Cycle when planar speed reaches the active gait speed.
evidence: frame_verified
nodes:
  N1: {type: Get Character Velocity 2D, variable: CharacterVelocity2D}
  N2: {type: Vector Length XY}
  N3: {type: Property Access, path: GetCharacterMovement.MaxWalkSpeed}
  N4: {type: Nearly Equal (Float), inputs: {Error Tolerance: 0.1}}
  N5: {type: Result}
exec: []
data:
  - N1.Character Velocity 2D -> N2.A
  - N2.Return Value -> N4.A
  - N3.Value -> N4.B
  - N4.Return Value -> N5.Can Enter Transition
```

```yaml
graph: "${ABP_ASSET}.LocomotionSM.Start to Cycle"
section: Direction
purpose: Enter Cycle when the discrete locomotion direction changes during Start.
evidence: frame_verified
nodes:
  N1: {type: Get Last Frame Velocity Locomotion Direction, variable: LastFrameVelocityLocomotionDirection}
  N2: {type: Get Velocity Locomotion Direction, variable: VelocityLocomotionDirection}
  N3: {type: Not Equal (Enum)}
  N4: {type: Result}
exec: []
data:
  - N1.Last Frame Velocity Locomotion Direction -> N3.A
  - N2.Velocity Locomotion Direction -> N3.B
  - N3.Return Value -> N4.Can Enter Transition
```

```yaml
graph: "${ABP_ASSET}.LocomotionSM.Start to Cycle"
section: Gate
purpose: Enter Cycle immediately when the latched gait changes during Start.
evidence: frame_verified
nodes:
  N1: {type: Get Is Gate Changed, variable: IsGateChanged}
  N2: {type: Result}
exec: []
data:
  - N1.Is Gate Changed -> N2.Can Enter Transition
```

```yaml
graph: "${ABP_ASSET}.LocomotionSM.Stop to Idle"
purpose: Exit Stop after both planar velocity and planar acceleration are nearly zero.
evidence: frame_verified
nodes:
  N1: {type: Get Character Velocity 2D, variable: CharacterVelocity2D}
  N2: {type: Get Acceleration 2D, variable: Acceleration2D}
  N3: {type: Vector Length XY}
  N4: {type: Vector Length XY}
  N5: {type: Nearly Equal (Float), inputs: {B: 0.0, Error Tolerance: 0.000001}}
  N6: {type: Nearly Equal (Float), inputs: {B: 0.0, Error Tolerance: 0.000001}}
  N7: {type: AND}
  N8: {type: Result}
exec: []
data:
  - N1.Character Velocity 2D -> N3.A
  - N2.Acceleration 2D -> N4.A
  - N3.Return Value -> N5.A
  - N4.Return Value -> N6.A
  - N5.Return Value -> N7.A
  - N6.Return Value -> N7.B
  - N7.Return Value -> N8.Can Enter Transition
```

```yaml
graph: "${ABP_ASSET}.LocomotionSM.Start"
purpose: Evaluate the active linked class's start pose.
evidence: frame_verified
nodes:
  N1: {type: Linked Anim Layer, interface: ALI_Lyra, layer: StartLayer, details: {Instance Class: None, Receive Notifies from Linked Instances: false, Propagate Notifies to Linked Instances: false}}
  N2: {type: Output Animation Pose, existing: true}
exec: []
data:
  - N1.Pose -> N2.Result
notes:
  - "[HOOK:StartLayerPose]"
  - "086 01:21. Start's Graph Blending fields show Blend in Time -1.0 and Blend Out Time -1.0, both profiles None. Start has no custom Entered, Left or Fully Blended state event."
```

```yaml
graph: "${ABP_ASSET}.LocomotionSM.Stop"
purpose: Resolve the stop pose through the active linked layer instance.
evidence: frame_verified
nodes:
  N1: {type: Linked Anim Layer, interface: ALI_Lyra, inputs: {Layer: StopLayer, Instance Class: None, Receive Notifies from Linked Instances: false, Propagate Notifies to Linked Instances: false}}
  N2: {type: Output Animation Pose}
exec: []
data:
  - N1.Pose -> N2.Result
notes:
  - "[HOOK:StopLayerPose]"
```

### Install the linked Start and Stop networks

Add `StartLayer` and `StopLayer` to `ALI_Lyra` in group Default with zero input poses and one local output pose. Implement both in the parent with empty fallbacks in the host. Set Blend In Time and Blend Out Time to 0.15 s on both host and layer parent, both profiles None (220). These are individual linked layer graph properties. The Start state body uses its observed state-level defaults. Preserve montage-only root motion on the host and children.

In `ABP_Layers`, add `JogStopAnimations` and `WalkStopAnimations` of type `S_DirectionalAnimations`, category `Stop`. Set child Class Defaults for `ABP_Pistol` using `Pistol` assets, `ABP_Rifle` using `Rifle` assets, and `ABP_UnArmed` using `Unarmed` assets. For each child and both fields, assign `MM_<Stance>_<Jog|Walk>_<Fwd|Bwd|Right|Left>_Stop` by the matching direction in the catalog. Use the upstream linked-class selection. The visible child root-motion mode is `Root Motion from Montages Only`. Character Movement braking drives travel in this stop flow.

Add `WalkStartAnimations` and `JogStartAnimations` on `ABP_Layers` with type `S_DirectionalAnimations`, category `Start`. Set the six child structs from the Start table below. Keep the visible child animation mode `Root Motion from Montages Only` so the character movement component provides locomotion displacement and the start assets supply their root tracks for pose processing. Evidence `frame_verified` 086 00:55 and 087 02:49-04:35.

Stop bindings for `WalkStopAnimations` and `JogStopAnimations`.

| Child | Gait | Forward | Backward | Right | Left |
|---|---|---|---|---|---|
| ABP_UnArmed | Walking | `core.stop.unarmed.walk.fwd` | `core.stop.unarmed.walk.bwd` | `core.stop.unarmed.walk.right` | `core.stop.unarmed.walk.left` |
| ABP_UnArmed | Jogging | `core.stop.unarmed.jog.fwd` | `core.stop.unarmed.jog.bwd` | `core.stop.unarmed.jog.right` | `core.stop.unarmed.jog.left` |
| ABP_Pistol | Walking | `core.stop.pistol.walk.fwd` | `core.stop.pistol.walk.bwd` | `core.stop.pistol.walk.right` | `core.stop.pistol.walk.left` |
| ABP_Pistol | Jogging | `core.stop.pistol.jog.fwd` | `core.stop.pistol.jog.bwd` | `core.stop.pistol.jog.right` | `core.stop.pistol.jog.left` |
| ABP_Rifle | Walking | `core.stop.rifle.walk.fwd` | `core.stop.rifle.walk.bwd` | `core.stop.rifle.walk.right` | `core.stop.rifle.walk.left` |
| ABP_Rifle | Jogging | `core.stop.rifle.jog.fwd` | `core.stop.rifle.jog.bwd` | `core.stop.rifle.jog.right` | `core.stop.rifle.jog.left` |

Start bindings for `WalkStartAnimations` and `JogStartAnimations`.

| Child | Gait | Forward | Backward | Right | Left |
|---|---|---|---|---|---|
| ABP_UnArmed | Walking | `core.start.unarmed_walk_fwd` | `core.start.unarmed_walk_bwd` | `core.start.unarmed_walk_right` | `core.start.unarmed_walk_left` |
| ABP_UnArmed | Jogging | `core.start.unarmed_jog_fwd` | `core.start.unarmed_jog_bwd` | `core.start.unarmed_jog_right` | `core.start.unarmed_jog_left` |
| ABP_Pistol | Walking | `core.start.pistol_walk_fwd` | `core.start.pistol_walk_bwd` | `core.start.pistol_walk_right` | `core.start.pistol_walk_left` |
| ABP_Pistol | Jogging | `core.start.pistol_jog_fwd` | `core.start.pistol_jog_bwd` | `core.start.pistol_jog_right` | `core.start.pistol_jog_left` |
| ABP_Rifle | Walking | `core.start.rifle_walk_fwd` | `core.start.rifle_walk_bwd` | `core.start.rifle_walk_right` | `core.start.rifle_walk_left` |
| ABP_Rifle | Jogging | `core.start.rifle_jog_fwd` | `core.start.rifle_jog_bwd` | `core.start.rifle_jog_right` | `core.start.rifle_jog_left` |

Use the Walking selection and lean coordinate on Crouching pins as Part A's pose fallback. CORE07 replaces those inputs with its crouch animation set. This fallback changes pose selection only.

```yaml
graph: "${LAYER_PARENT}.StopLayer"
purpose: Evaluate the stopping pose, add lean and warp the orientation.
evidence: frame_verified
nodes:
  N1: {type: Sequence Evaluator, inputs: {Sequence: None, Explicit Time: 0.0, Should Loop: false, Teleport to Explicit Time: false, Start Position: 0.0}, details: {Sequence Binding: Dynamic, Explicit Time Binding: Dynamic, Group Name: None, Group Role: Can be Leader, Method: Do Not Sync, Ignore for Relevancy Test: false, On Initial Update: None, On Become Relevant: SetUpStopAnims, On Update: UpdateStopAnims}}
  N2: {type: Property Access, path: GetABPBase.Lean Angle, call_site: Pre-Event Graph}
  N3: {type: Property Access, path: GetABPBase.Current Gate, call_site: Pre-Event Graph}
  N4: {type: Select, inputs: {Walking: 0.2, Jogging: 1.0, Crouching: 0.2}}
  N5: {type: Blendspace Player, asset: BS_lean}
  N6: {type: Apply Additive, inputs: {Alpha: 1.0}}
  N7: {type: Local To Component}
  N8: {type: Property Access, path: GetABPBase.Velocity Locomotion Angle, call_site: Pre-Event Graph}
  N9: {type: Orientation Warping, inputs: {Alpha: 1.0}, details: {Mode: Graph, Min Root Motion Speed Threshold: 10.0, Locomotion Angle Delta Threshold: 90.0, Spine Bones: ["${BONE_SPINE_01}", "${BONE_SPINE_02}", "${BONE_SPINE_03}", "${BONE_SPINE_04}", "${BONE_SPINE_05}"], IK Foot Root Bone: "${BONE_IK_FOOT_ROOT}", IK Foot Bones: ["${BONE_IK_FOOT_L}", "${BONE_IK_FOOT_R}"]}}
  N10: {type: Component To Local}
  N11: {type: Output Pose, layer: StopLayer}
exec: []
data:
  - N1.Pose -> N6.Base
  - N2.Value -> N5.LeanAngle
  - N3.Value -> N4.Index
  - N4.Return Value -> N5.Gate
  - N5.Pose -> N6.Additive
  - N6.Pose -> N7.Pose
  - N7.Pose -> N9.Component Pose
  - N8.Value -> N9.Locomotion Angle
  - N9.Pose -> N10.Pose
  - N10.Pose -> N11.Result
notes:
  - "Copy Orientation Warping from upstream ABP_Layers.CycleLayer. In the default mannequin profile, the ordered spine bindings resolve to spine_01, spine_02, spine_03, spine_04, spine_05 and the IK foot roles resolve to ik_foot_root, ik_foot_l and ik_foot_r. Lower fields are unobserved. Copy them directly with the configured node."
  - "Use the existing BS_lean asset with axes LeanAngle and Gate. Its internal axis limits, smoothing, grid and sample table are unobserved here. Reuse the upstream asset as authored."
  - "Both dynamic evaluator properties are internal. Turning Teleport to Explicit Time off is part of the verified diagonal stop fix."
```

```yaml
graph: "${LAYER_PARENT}.SetUpStopAnims"
purpose: Select a directional stop clip once per relevance and reset the evaluator time.
section: On Become Relevant
evidence: frame_verified
nodes:
  N1: {type: Function Entry, outputs: [Context, Node]}
  N2: {type: Convert to Sequence Evaluator, pure: true}
  N3: {type: Get Walk Stop Animations, variable: WalkStopAnimations}
  N4: {type: Break S_DirectionalAnimations}
  N5: {type: Property Access, path: GetABPBase.Velocity Locomotion Direction}
  N6: {type: Select, options: [Forward, Backward, Right, Left]}
  N7: {type: Get Jog Stop Animations, variable: JogStopAnimations}
  N8: {type: Break S_DirectionalAnimations}
  N9: {type: Property Access, path: GetABPBase.Velocity Locomotion Direction}
  N10: {type: Select, options: [Forward, Backward, Right, Left]}
  N11: {type: Property Access, path: GetABPBase.Current Gate}
  N12: {type: Select, options: [Walking, Jogging]}
  N13: {type: Set Sequence}
  N14: {type: Set Explicit Time, inputs: {Time: 0.0}}
  N15: {type: Return Node}
exec:
  - N1.Then -> N13.Execute
  - N13.Then -> N14.Execute
  - N14.Then -> N15.Execute
data:
  - N1.Node -> N2.Node
  - N2.Sequence Evaluator -> N13.Sequence Evaluator
  - N2.Sequence Evaluator -> N14.Sequence Evaluator
  - N3.Walk Stop Animations -> N4.S Directional Animations
  - N4.Forward -> N6.Forward
  - N4.Backward -> N6.Backward
  - N4.Right -> N6.Right
  - N4.Left -> N6.Left
  - N5.Value -> N6.Index
  - N7.Jog Stop Animations -> N8.S Directional Animations
  - N8.Forward -> N10.Forward
  - N8.Backward -> N10.Backward
  - N8.Right -> N10.Right
  - N8.Left -> N10.Left
  - N9.Value -> N10.Index
  - N6.Return Value -> N12.Walking
  - N6.Return Value -> N12.Crouching
  - N10.Return Value -> N12.Jogging
  - N11.Value -> N12.Index
  - N12.Return Value -> N13.Sequence
```

```yaml
graph: "${LAYER_PARENT}.UpdateStopAnims"
section: On Update
purpose: Recompute planar stopping distance and update the relevant evaluator once per update.
evidence: frame_verified
variables:
  SequenceEvaluator: {scope: local, type: Sequence Evaluator Reference}
  StopDistance: {scope: local, type: Float, default: 0.0}
nodes:
  N1: {type: Function Entry, outputs: [Context, Node]}
  N2: {type: Convert to Sequence Evaluator, pure: true}
  N3: {type: Set Sequence Evaluator, variable: SequenceEvaluator}
  N4: {type: Property Access, path: GetABPBase.Character Velocity 2D}
  N5: {type: Property Access, path: GetABPBase.GetCharacterMovement.bUseSeparateBrakingFriction}
  N6: {type: Property Access, path: GetABPBase.GetCharacterMovement.BrakingFriction}
  N7: {type: Property Access, path: GetABPBase.GetCharacterMovement.GroundFriction}
  N8: {type: Property Access, path: GetABPBase.GetCharacterMovement.BrakingFrictionFactor}
  N9: {type: Property Access, path: GetABPBase.GetCharacterMovement.BrakingDecelerationWalking}
  N10: {type: Predict Ground Movement Stop Location}
  N11: {type: Vector Length XY}
  N12: {type: Set Stop Distance, variable: StopDistance}
  N13: {type: Get Stop Distance, variable: StopDistance}
  N14: {type: Greater (Float), inputs: {B: 0.0}}
  N15: {type: Branch}
  N16: {type: Get Sequence Evaluator, variable: SequenceEvaluator}
  N17: {type: Get Sequence Evaluator, variable: SequenceEvaluator}
  N18: {type: Distance Match to Target, inputs: {Distance Curve Name: Distance}}
  N19: {type: Advance Time, inputs: {Play Rate: 1.0}}
  N20: {type: Return Node}
exec:
  - N1.Then -> N3.Execute
  - N3.Then -> N12.Execute
  - N12.Then -> N15.Execute
  - N15.True -> N18.Execute
  - N15.False -> N19.Execute
  - N18.Then -> N20.Execute
  - N19.Then -> N20.Execute
data:
  - N1.Node -> N2.Node
  - N2.Sequence Evaluator -> N3.Sequence Evaluator
  - N4.Value -> N10.Velocity
  - N5.Value -> N10.Use Separate Braking Friction
  - N6.Value -> N10.Braking Friction
  - N7.Value -> N10.Ground Friction
  - N8.Value -> N10.Braking Friction Factor
  - N9.Value -> N10.Braking Deceleration Walking
  - N10.Return Value -> N11.A
  - N11.Return Value -> N12.Stop Distance
  - N13.Stop Distance -> N14.A
  - N14.Return Value -> N15.Condition
  - N13.Stop Distance -> N18.Distance to Target
  - N16.Sequence Evaluator -> N18.Sequence Evaluator
  - N17.Sequence Evaluator -> N19.Sequence Evaluator
  - N1.Context -> N19.Update Context
notes:
  - "[COURSE_LITERAL] Feed positive XY distance to Distance to Target. The authored curve rises from negative remaining distance toward zero."
  - "The Context getter in the frame represents the bound function Context parameter. The conversion Result pin is unused."
```

```yaml
graph: "${LAYER_PARENT}.SetupStartAnims"
purpose: Choose the directional sequence and reset the evaluator when it becomes relevant.
evidence: frame_verified
variables:
  SequenceEvaluator: {type: Sequence Evaluator Reference, scope: local}
nodes:
  N1: {type: Function Entry, outputs: [Context, Node]}
  N2: {type: Convert to Sequence Evaluator, pure: true}
  N3: {type: Set Sequence Evaluator, variable: SequenceEvaluator}
  N4: {type: Get Sequence Evaluator, variable: SequenceEvaluator}
  N5: {type: Get Walk Start Animations, variable: WalkStartAnimations}
  N6: {type: Break S_DirectionalAnimations}
  N7: {type: Property Access, path: GetABPBase.Velocity Locomotion Direction}
  N8: {type: Select, index_type: E_LocomotionDirections}
  N9: {type: Get Jog Start Animations, variable: JogStartAnimations}
  N10: {type: Break S_DirectionalAnimations}
  N11: {type: Property Access, path: GetABPBase.Velocity Locomotion Direction}
  N12: {type: Select, index_type: E_LocomotionDirections}
  N13: {type: Property Access, path: GetABPBase.Current Gate}
  N14: {type: Select, index_type: E_Gate}
  N15: {type: Set Sequence}
  N16: {type: Set Explicit Time, inputs: {Time: 0.0}}
  N17: {type: Return Node}
exec:
  - N1.Then -> N3.Execute
  - N3.Then -> N15.Execute
  - N15.Then -> N16.Execute
  - N16.Then -> N17.Execute
data:
  - N1.Node -> N2.Node
  - N2.Sequence Evaluator -> N3.Sequence Evaluator
  - N5.Walk Start Animations -> N6.S Directional Animations
  - N6.Forward -> N8.Forward
  - N6.Backward -> N8.Backward
  - N6.Right -> N8.Right
  - N6.Left -> N8.Left
  - N7.Value -> N8.Index
  - N9.Jog Start Animations -> N10.S Directional Animations
  - N10.Forward -> N12.Forward
  - N10.Backward -> N12.Backward
  - N10.Right -> N12.Right
  - N10.Left -> N12.Left
  - N11.Value -> N12.Index
  - N8.Return Value -> N14.Walking
  - N8.Return Value -> N14.Crouching
  - N12.Return Value -> N14.Jogging
  - N13.Value -> N14.Index
  - N4.Sequence Evaluator -> N15.Sequence Evaluator
  - N14.Return Value -> N15.Sequence
  - N4.Sequence Evaluator -> N16.Sequence Evaluator
notes:
  - "086 02:36-03:36, 087 02:39 and 088 00:39. The callback's engine-generated arguments are Anim Update Context and Anim Node Reference. The pure conversion's Result is unused."
```

```yaml
graph: "${LAYER_PARENT}.UpdateStartAnims"
purpose: Correct a mismatched clip and then advance the evaluator by measured displacement.
evidence: frame_verified
variables:
  SequenceEvaluator: {type: Sequence Evaluator Reference, scope: local}
nodes:
  N1: {type: Function Entry, outputs: [Context, Node]}
  N2: {type: Convert to Sequence Evaluator, pure: true}
  N3: {type: Set Sequence Evaluator, variable: SequenceEvaluator}
  N4: {type: Get Sequence Evaluator, variable: SequenceEvaluator}
  N5: {type: Get Walk Start Animations, variable: WalkStartAnimations}
  N6: {type: Break S_DirectionalAnimations}
  N7: {type: Property Access, path: GetABPBase.Velocity Locomotion Direction}
  N8: {type: Select, index_type: E_LocomotionDirections}
  N9: {type: Get Jog Start Animations, variable: JogStartAnimations}
  N10: {type: Break S_DirectionalAnimations}
  N11: {type: Property Access, path: GetABPBase.Velocity Locomotion Direction}
  N12: {type: Select, index_type: E_LocomotionDirections}
  N13: {type: Property Access, path: GetABPBase.Current Gate}
  N14: {type: Select, index_type: E_Gate}
  N15: {type: Get Sequence, pure: true}
  N16: {type: Equal (Object)}
  N17: {type: Branch}
  N18: {type: Set Sequence}
  N19: {type: Set Explicit Time, inputs: {Time: 0.0}}
  N20: {type: Reroute}
  N21: {type: Advance Time by Distance Matching, inputs: {Distance Curve Name: Distance, Play Rate Clamp: {X: 0.75, Y: 1.25}}}
  N22: {type: Property Access, path: GetABPBase.Delta Location}
  N23: {type: Return Node}
exec:
  - N1.Then -> N3.Execute
  - N3.Then -> N17.Execute
  - N17.True -> N20.In
  - N17.False -> N18.Execute
  - N18.Then -> N19.Execute
  - N19.Then -> N20.In
  - N20.Out -> N21.Execute
  - N21.Then -> N23.Execute
data:
  - N1.Node -> N2.Node
  - N2.Sequence Evaluator -> N3.Sequence Evaluator
  - N5.Walk Start Animations -> N6.S Directional Animations
  - N6.Forward -> N8.Forward
  - N6.Backward -> N8.Backward
  - N6.Right -> N8.Right
  - N6.Left -> N8.Left
  - N7.Value -> N8.Index
  - N9.Jog Start Animations -> N10.S Directional Animations
  - N10.Forward -> N12.Forward
  - N10.Backward -> N12.Backward
  - N10.Right -> N12.Right
  - N10.Left -> N12.Left
  - N11.Value -> N12.Index
  - N8.Return Value -> N14.Walking
  - N8.Return Value -> N14.Crouching
  - N12.Return Value -> N14.Jogging
  - N13.Value -> N14.Index
  - N4.Sequence Evaluator -> N15.Sequence Evaluator
  - N15.Return Value -> N16.A
  - N14.Return Value -> N16.B
  - N16.Return Value -> N17.Condition
  - N14.Return Value -> N18.Sequence
  - N4.Sequence Evaluator -> N18.Sequence Evaluator
  - N4.Sequence Evaluator -> N19.Sequence Evaluator
  - N4.Sequence Evaluator -> N21.Sequence Evaluator
  - N1.Context -> N21.Update Context
  - N22.Value -> N21.Distance Traveled
notes:
  - "088 03:42-05:12 and 089 03:31-05:00. The True path preserves accumulated time and the False path sets the selected asset and resets Time before merging. There is one shared distance advancement call."
  - "The course duplicated the same lookup in both callbacks. Each callback stores its own local evaluator reference. Repeated getters of that same local are represented by N4."
```

Copy the configured post-selection branch from `ABP_Layers.CycleLayer`. Insert it between the `Sequence Evaluator` and the output pose of `StartLayer`. Apply the Start-specific Details changes below. Use the copied nodes for advanced fields and use the upstream `CycleLayer` specification for readback. CORE03 documents Orientation Warping Z rotation axis, distributed bone orientation alpha 0.5, interpolation speed 10.0, and the Stride Warping floor-normal direction, FK thigh compensation and FK limits flags enabled. Those fields are inherited by copy, evidence `inferred`. Use the profile spine array `${BONES_SPINE}` for the five individual spine bindings below.

```yaml
graph: "${LAYER_PARENT}.StartLayer"
purpose: Apply lean, orient the start toward velocity and shape the stride during acceleration.
evidence: frame_verified
nodes:
  N1: {type: Sequence Evaluator, details: {Sequence: None, Sequence Mode: Dynamic, Explicit Time: 0.0, Explicit Time Mode: Dynamic, Start Position: 0.0, Should Loop: false, Teleport to Explicit Time: false, Group Name: None, Group Role: Can be Leader, Method: Do Not Sync, Ignore for Relevancy Test: false, On Initial Update: None, On Become Relevant: SetupStartAnims, On Update: UpdateStartAnims}}
  N2: {type: Property Access, path: GetABPBase.Current Gate}
  N3: {type: Select, index_type: E_Gate, inputs: {Walking: 0.2, Jogging: 1.0, Crouching: 0.2}}
  N4: {type: Property Access, path: GetABPBase.Lean Angle}
  N5: {type: Blendspace Player, asset: BS_lean}
  N6: {type: Apply Additive, inputs: {Alpha: 1.0}}
  N7: {type: Local To Component}
  N8: {type: Property Access, path: GetABPBase.Velocity Locomotion Angle, call_site: Pre-Event Graph}
  N9: {type: Orientation Warping, inputs: {Alpha: 1.0}, details: {Mode: Graph, Min Root Motion Speed Threshold: 80.0, Locomotion Angle Delta Threshold: 90.0, Spine Bones: ["${BONE_SPINE_01}", "${BONE_SPINE_02}", "${BONE_SPINE_03}", "${BONE_SPINE_04}", "${BONE_SPINE_05}"], IK Foot Root Bone: "${BONE_IK_FOOT_ROOT}", IK Foot Bones: ["${BONE_IK_FOOT_L}", "${BONE_IK_FOOT_R}"]}}
  N10: {type: Property Access, path: GetABPBase.Character Velocity 2D, call_site: Pre-Event Graph}
  N11: {type: Vector Length XY}
  N12: {type: Stride Warping, inputs: {Alpha: 1.0}, details: {
    Mode: Graph, Min Root Motion Speed Threshold: 10.0,
    Pelvis Bone: "${BONE_PELVIS}", IK Foot Root Bone: "${BONE_IK_FOOT_ROOT}",
    Foot Definitions: [
      {IK Foot Bone: "${BONE_IK_FOOT_L}", FK Foot Bone: "${BONE_FK_FOOT_L}", Thigh Bone: "${BONE_THIGH_L}", evidence: inferred},
      {IK Foot Bone: "${BONE_IK_FOOT_R}", FK Foot Bone: "${BONE_FK_FOOT_R}", Thigh Bone: "${BONE_THIGH_R}", evidence: frame_verified}],
    Stride Scale Modifier: {Clamp Result: true, Interp Result: true, Clamp Min: 0.0, Clamp Max: 1.0,
      Interp Speed Increasing: 10.0, Interp Speed Decreasing: 10.0}}}
  N13: {type: Component To Local}
  N14: {type: Output Pose, existing: true}
exec: []
data:
  - N2.Value -> N3.Index
  - N3.Return Value -> N5.Gate
  - N4.Value -> N5.LeanAngle
  - N1.Pose -> N6.Base
  - N5.Pose -> N6.Additive
  - N6.Pose -> N7.Pose
  - N7.Pose -> N9.Component Pose
  - N8.Value -> N9.Locomotion Angle
  - N9.Pose -> N12.Component Pose
  - N10.Value -> N11.A
  - N11.Return Value -> N12.Locomotion Speed
  - N12.Pose -> N13.Pose
  - N13.Pose -> N14.Result
notes:
  - "091 00:26-00:54, 01:23-01:48 and 02:56-03:31. Copy the two pose-space conversion nodes with the warping nodes."
  - "Default mannequin bone bindings resolve to spine_01 through spine_05 in order, pelvis, ik_foot_root, ik_foot_l and ik_foot_r. The right stride definition uses foot_r and thigh_r. The inferred left row follows bilateral symmetry and the two-row copied CycleLayer setup. Read index 0 from CycleLayer and bind the matching left foot and thigh roles."
  - "The existing BS_lean is used by reference. Internal axis settings and sample table are unobserved in this lesson. Read the upstream Blend Space and retain its embedded samples."
```

### Extend development checks

Add Boolean `DistanceMatching` to `S_DebugOptions` and leave it false by default. Add `Then 2` to the Debug sequence. Insert the prior-direction print at `[HOOK:ExistingDebugContinuation]` after the current-direction print. Define its continuation at the acceleration vector node in the second block. Match existing nodes by their Key and inputs and add each node once.

```yaml
graph: "${ABP_ASSET}.Debug"
section: Insert direction history print into existing debug chain
purpose: Show the prior direction alongside the current direction.
evidence: frame_verified
nodes:
  N1: {type: Debug Print Enum, existing: true, inputs: {Key: VelocityLocomotionDirection}}
  N2: {type: Get Last Frame Velocity Locomotion Direction, variable: LastFrameVelocityLocomotionDirection}
  N3: {type: Enum to String}
  N4: {type: Debug Print Enum, inputs: {Target: self, Key: LastFrameVelocityLocomotionDirection}}
exec:
  - N1.Then -> N4.Execute
  - N4.Then -> "[HOOK:AccelerationDebug]"
data:
  - N2.Last Frame Velocity Locomotion Direction -> N3.Enumerator
  - N3.Return Value -> N4.Value
notes:
  - "085 02:34. The next exec edge enters the acceleration display."
```

```yaml
graph: "${ABP_ASSET}.Debug"
section: Show Locomotion Data
purpose: Append the planar acceleration vector to the locomotion debug displays.
evidence: frame_verified
nodes:
  N1: {type: Debug Print Enum, existing: true, inputs: {Key: LastFrameVelocityLocomotionDirection}}
  N2: {type: Get Acceleration 2D, variable: Acceleration2D}
  N3: {type: Debug Draw Vector, inputs: {Target: self, Text: Acceleration, Line Color: {R: 0.01163, G: 0.0, B: 1.0, A: 1.0}}}
exec:
  - N1.Then -> N3.Execute
data:
  - N2.Acceleration 2D -> N3.Vector
notes:
  - "[HOOK:AccelerationDebug]"
```

```yaml
graph: "${ABP_ASSET}.Debug"
section: Distance Matching
purpose: Draw the predicted world-space stopping point on the third debug Sequence output.
evidence: frame_verified
nodes:
  N1: {type: Sequence, existing: true}
  N2: {type: Get Debug Options}
  N3: {type: Break S_DebugOptions}
  N4: {type: Branch}
  N5: {type: Get Character Velocity 2D}
  N6: {type: Property Access, path: GetCharacterMovement.bUseSeparateBrakingFriction}
  N7: {type: Property Access, path: GetCharacterMovement.BrakingFriction}
  N8: {type: Property Access, path: GetCharacterMovement.GroundFriction}
  N9: {type: Property Access, path: GetCharacterMovement.BrakingFrictionFactor}
  N10: {type: Property Access, path: GetCharacterMovement.BrakingDecelerationWalking}
  N11: {type: Predict Ground Movement Stop Location}
  N12: {type: Get World Location}
  N13: {type: Add (Vector by Vector)}
  N14: {type: Draw Debug Capsule, inputs: {Half Height: 20.0, Radius: 20.0, Rotation: {X: 0.0, Y: 0.0, Z: 0.0}, Line Color: green, Duration: 0.0, Thickness: 2.0}}
exec:
  - N1.Then 2 -> N4.Execute
  - N4.True -> N14.Execute
data:
  - N2.Debug Options -> N3.S Debug Options
  - N3.Distance Matching -> N4.Condition
  - N5.Character Velocity 2D -> N11.Velocity
  - N6.Value -> N11.Use Separate Braking Friction
  - N7.Value -> N11.Braking Friction
  - N8.Value -> N11.Ground Friction
  - N9.Value -> N11.Braking Friction Factor
  - N10.Value -> N11.Braking Deceleration Walking
  - N11.Return Value -> N13.A
  - N12.World Location -> N13.B
  - N13.Return Value -> N14.Center
```

## VERIFY

- [A] Compile `ALI_Lyra`, `ABP_Base`, `ABP_Layers` and all child classes. Verify 24 non-null directional gait references, correct skeleton, root-motion flags, modifier output named `Distance` and Uniform Indexable curve compression. Confirm `StartLayer` has a single Sequence Evaluator with both bindings and no sync method.
- [A] Inspect `LocomotionSM` and compare all eight edges to the transition table. Confirm `Max Transitions Per Frame=1` and pose output downstream of `Inertialization`. Check `Update Start Anims` resets time to zero only when a selected sequence differs and executes one distance advancement on either branch.
- [M] In PIE at normal speed and in slow motion, start from rest in four cardinal directions for both gaits, then test diagonals. Confirm acceleration enters `Start` and the selection matches direction, gait and linked class. Hold direction until speed reaches the active `MaxWalkSpeed` and confirm `Cycle`.
- [M] During Start, test a discrete direction change and a gait change in separate runs below the speed threshold. Verify each can enter `Cycle`. Release input before reaching the threshold to test `Start -> Stop`, then reapply acceleration during Stop to test `Stop -> Start`. Release from Cycle and wait for `Stop -> Idle`.
- [M] Read the current and previous direction prints across consecutive updates. Check the last/current gait snapshot and verify the gait change flag returns to false on the next unchanged update. Check actual displacement against `DeltaLocation` on a flat floor.
- [M] Compare lateral starts with and without the Stride Scale Modifier settings and inspect diagonal starts at normal speed. Foot phase handoff between Start and Cycle remains subject to the later sync-group unit.

- [A] Read the two-stop predicates using live acceleration and speed. Check independently that planar acceleration or speed outside the respective near-zero tolerance keeps Stop from reaching Idle. Verify the stop evaluator disables Teleport to Explicit Time.
- [M] In Walking and Jogging release each cardinal input and compare the live stop distance to the selected Sequence Evaluator's time. At zero remaining predicted distance observe the tail advance. Test a diagonal release and look for alignment of the lower body. Toggle the prediction capsule independently of the actual evaluator.
