# CORE07 Implement crouch stance and gait-aware locomotion

## META

```yaml
spec: UE5-SPEC/2.0
id: CORE07
required: true
domain: crouch_stance_and_locomotion
source_episodes: [133, 134, 135, 136, 137, 138, 139, 140, 141, 142, 143, 144, 145, 146, 147, 213, 219]
target_engine: "UE 5.4+"
profile_mode: parameterized
```

## REQUIRES

- `CORE01` provides ${CHAR_BP}, ${ABP_ASSET}, ${LAYER_PARENT}, `IMC_ALS` and the linked pose profiles.
- `CORE02` provides `E_Gate`, `UpdateGate`, `DT_GunGates` and `RecieveCurrentGate`. It owns `IA_Aim` and preserves `Crouching` on Started and Completed (Ep 213). It applies row speed to both native speed properties for crouch (Ep 219).
- `CORE03` provides `CycleLayer`, `S_DirectionalAnimations`, `VelocityLocomotionDirection` and `BS_lean`. `CORE04` provides Start/Stop playback, `Distance` matching and `CC_UniformIndexable`. `CORE05` provides `PivotSM`, `ANS_ExitPivot` and `AccelerationLocomotionDirection`.
- `CORE06` provides `IdleLayer.IdleSM` and crouch turn selection. Resolve all clips to ${SKELETON} beneath ${ANIM_ROOT}. Bind the compatible Unarmed child in PROFILE_DEFAULT.

## PROVIDES

- `IA_Crouch` digital action, `IsCrouching`, `LastFrameIsCrouching` and `CrouchStateChanged`.
- `IdleWithCrouchSM`, `CrouchIdleAnim`, `CrouchEntryAnim`, `CrouchExitAnim` and direction-indexed Start/Cycle/Stop/Pivot class defaults.
- Crouch `Distance` assets including the Ep 145 Rifle forward-start curve and twelve pivot end notifies.

## ASSETS_USED

- `core.abp.base`, `core.abp.layers`, `core.abp.pistol`, `core.abp.rifle`
- `core.abp.unarmed`, `core.ali.lyra`, `core.anim.pistol_idle_ads`, `core.anim.rifle_idle_ads`
- `core.anim.unarmed_idle_ready`, `core.blendspace.lean`, `core.bp.character`, `core.bpi.animation`
- `core.characters.sk_mannequin`, `core.characters.skm_manny`, `core.crouch.pistol.entry`, `core.crouch.pistol.exit`
- `core.crouch.pistol.idle`, `core.crouch.pistol.walk_bwd`, `core.crouch.pistol.walk_bwd_pivot`, `core.crouch.pistol.walk_bwd_start`
- `core.crouch.pistol.walk_bwd_stop`, `core.crouch.pistol.walk_fwd`, `core.crouch.pistol.walk_fwd_pivot`, `core.crouch.pistol.walk_fwd_start`
- `core.crouch.pistol.walk_fwd_stop`, `core.crouch.pistol.walk_left`, `core.crouch.pistol.walk_left_pivot`, `core.crouch.pistol.walk_left_start`
- `core.crouch.pistol.walk_left_stop`, `core.crouch.pistol.walk_right`, `core.crouch.pistol.walk_right_pivot`, `core.crouch.pistol.walk_right_start`
- `core.crouch.pistol.walk_right_stop`, `core.crouch.rifle.entry`, `core.crouch.rifle.exit`, `core.crouch.rifle.idle`
- `core.crouch.rifle.walk_bwd`, `core.crouch.rifle.walk_bwd_pivot`, `core.crouch.rifle.walk_bwd_start`, `core.crouch.rifle.walk_bwd_stop`
- `core.crouch.rifle.walk_fwd`, `core.crouch.rifle.walk_fwd_pivot`, `core.crouch.rifle.walk_fwd_start`, `core.crouch.rifle.walk_fwd_stop`
- `core.crouch.rifle.walk_left`, `core.crouch.rifle.walk_left_pivot`, `core.crouch.rifle.walk_left_start`, `core.crouch.rifle.walk_left_stop`
- `core.crouch.rifle.walk_right`, `core.crouch.rifle.walk_right_pivot`, `core.crouch.rifle.walk_right_start`, `core.crouch.rifle.walk_right_stop`
- `core.crouch.unarmed.entry`, `core.crouch.unarmed.exit`, `core.crouch.unarmed.idle`, `core.crouch.unarmed.walk_bwd`
- `core.crouch.unarmed.walk_bwd_pivot`, `core.crouch.unarmed.walk_bwd_start`, `core.crouch.unarmed.walk_bwd_stop`, `core.crouch.unarmed.walk_fwd`
- `core.crouch.unarmed.walk_fwd_pivot`, `core.crouch.unarmed.walk_fwd_start`, `core.crouch.unarmed.walk_fwd_stop`, `core.crouch.unarmed.walk_left`
- `core.crouch.unarmed.walk_left_pivot`, `core.crouch.unarmed.walk_left_start`, `core.crouch.unarmed.walk_left_stop`, `core.crouch.unarmed.walk_right`
- `core.crouch.unarmed.walk_right_pivot`, `core.crouch.unarmed.walk_right_start`, `core.crouch.unarmed.walk_right_stop`, `core.dt.gun_gates`
- `core.enum.gate`, `core.ia.aim`, `core.ia.crouch`, `core.imc.als`
- `core.modifier.distance_curve`, `core.pivot.anim.unarmed.jog.left`, `core.pivot.exit_notify`, `core.plugin.animation_locomotion_library`
- `core.profile.template_manny`, `core.profile.template_skeleton`, `core.stop.curve_codec`, `core.struct.directional_animations`

## SPEC

### Import the animation sets (133)

[COURSE_LITERAL] Import the 57 non-turn FBX members listed for this module as animation sequences. Merge each set into `${ANIM_ROOT}/<Set>/Crouch`, where the course root is `/Game/ALS/Animations`. Match the member basename, including the `MM_` prefix. Bind the existing skeleton (`SK_Mannequin` in the course). Use animation-only import, Animation Length = Exported Time, translation and rotation = (0,0,0), scale = 1, Convert Scene = true, Force Front XAxis = false, Convert Scene Unit = false. Apply the settings to the entire folder. The FBX source-axis field is import metadata and varies across sets. Evidence: frame_verified and ZIP member readback.

Assign the three stance, twelve directional start/cycle/stop and four pivot references per pose set using the tables below.

### Bind input and crouch movement

Consume the final CORE02 table-backed `UpdateGate(Gate: E_Gate)`. `E_Gate` has `Walking`, `Jogging`, `Crouching` in that order. [HOOK:ApplyGateSettings] CORE02 owns row selection, movement tuning and `RecieveCurrentGate`. This module owns the Crouch/Un Crouch calls and the animation snapshot.

Create `/Game/ALS/Inputs/InputActions/IA_Crouch`. Value Type = Digital (bool), Triggers = [], Modifiers = [], Trigger when Paused = false, Reserve All Mappings = false, Consume Lower Priority Enhanced Input Mappings = true, Consumes Action and Axis Mappings = false, Player Mappable Key Settings = None. In existing `IMC_ALS`, add `IA_Crouch` with key `C`. Use the context's existing registration and priority. The mapping's nested overrides are unobserved. Create a plain key mapping and read back that no extra trigger or modifier is configured.

```yaml
graph: "${CHAR_BP}.EventGraph"
section: Crouch input
purpose: Toggle the gate and request the matching movement-component stance.
evidence: frame_verified
nodes:
  N1: {type: EnhancedInputAction IA_Crouch}
  N2: {type: Get Current Gate, variable: CurrentGate, existing: true}
  N3: {type: Switch on E_Gate}
  N4: {type: Update Gate, inputs: {Target: self, Gate: Crouching}}
  N5: {type: Crouch, inputs: {Target: self}}
  N6: {type: Update Gate, inputs: {Target: self, Gate: Jogging}}
  N7: {type: Un Crouch, inputs: {Target: self}}
exec:
  - N1.Started -> N3.Execute
  - N3.Walking -> N4.Execute
  - N3.Jogging -> N4.Execute
  - N3.Crouching -> N6.Execute
  - N4.Then -> N5.Execute
  - N6.Then -> N7.Execute
data:
  - N2.Current Gate -> N3.Selection
notes:
  - "[COURSE_LITERAL] Input uses Started and always requests Jogging on exit."
  - "The existing Update Gate function owns the gate settings and gate interface notification."
```

Character Movement final settings are `Can Crouch = true`, `Crouched Half Height = 60.0 cm`, `Max Walk Speed Crouched` supplied by the active crouch row, and `Can Walk Off Ledges when Crouching = false` (frame_verified). Capsule `Hidden in Game = true`. For every crouch row set `Max Walk Speed Crouched` from the same `Out Row.Max Walk Speed` before the six shared setters. Episode 219 uses 200/200/150 cm/s for Unarmed/Pistol/Rifle. The two latter branches each pass their own Out Row to their Break node. The inherited Start-to-Cycle Speed rule compares planar velocity with Character Movement MaxWalkSpeed using a Nearly Equal tolerance of 0.1 (CORE04). This matches actual crouched planar speed to the configured gate speed and allows Cycle to become active. Gate and locomotion debug display were enabled in the course and serve as verification instrumentation.

Integrate with the existing locomotion owner for input, movement settings and gate publication. Course animation state reflects the requested gate even if engine collision delays the capsule's stand-up. Any external arbitration of blocked uncrouch or concurrent gate writers belongs in the owner before it publishes the gate. Those cases are unobserved in this unit.

### Track the gate and its crouch edge (135)

The inherited `BPI_AnimationBlueprintInteraface.RecieveCurrentGate(Gate: E_Gate)` event (course spelling) copies its `Gate` parameter to `IncomingGate` on `${ABP_ASSET}`. The function that consumes it is `Get Character States`. Append the stance check following [HOOK:GateSnapshot]. Add Boolean variables `IsCrouching`, `LastFrameIsCrouching`, and `CrouchStateChanged`. The first two appear in `Crouch`. Keep `CrouchStateChanged` in category `Crouch`. Class defaults are unobserved. For a standing spawn, initialize to false and check the first update against the actual initial gate.

```yaml
graph: "${ABP_ASSET}.GetCharacterStates"
purpose: Update the ordinary gate snapshot, then detect a change in the crouch bit.
evidence: frame_verified
nodes:
  N1: {type: Function Entry, name: Get Character States, existing: true}
  N2: {type: Sequence}
  N3: {type: Get Current Gate, existing: true}
  N4: {type: Set Last Frame Gate, existing: true}
  N5: {type: Get Incoming Gate, existing: true}
  N6: {type: Set Current Gate, existing: true}
  N7: {type: Get Current Gate, existing: true}
  N8: {type: Get Last Frame Gate, existing: true}
  N9: {type: "!= (E_Gate)", existing: true}
  N10: {type: Set Is Gate Changed, existing: true}
  N11: {type: Get Is Crouching}
  N12: {type: Set Last Frame Is Crouching}
  N13: {type: "== (E_Gate)", inputs: {B: Crouching}}
  N14: {type: Set Is Crouching}
  N15: {type: Get Is Crouching}
  N16: {type: Get Last Frame Is Crouching}
  N17: {type: "!= (Boolean)"}
  N18: {type: Set Crouch State Changed}
exec:
  - N1.Then -> N2.Execute
  - N2.Then 0 -> N4.Execute
  - N4.Then -> N6.Execute
  - N6.Then -> N10.Execute
  - N2.Then 1 -> N12.Execute
  - N12.Then -> N14.Execute
  - N14.Then -> N18.Execute
data:
  - N3.Current Gate -> N4.Last Frame Gate
  - N5.Incoming Gate -> N6.Current Gate
  - N7.Current Gate -> N9.A
  - N8.Last Frame Gate -> N9.B
  - N9.Return Value -> N10.Is Gate Changed
  - N11.Is Crouching -> N12.Last Frame Is Crouching
  - N5.Incoming Gate -> N13.A
  - N13.Return Value -> N14.Is Crouching
  - N15.Is Crouching -> N17.A
  - N16.Last Frame Is Crouching -> N17.B
  - N17.Return Value -> N18.Crouch State Changed
notes:
  - "N5 denotes reads of the same existing variable in both branches."
  - "The input of N12 must read the old value before N14 executes."
```

### Build the nested idle stance state machine (136-138)

Extend `ABP_Layers.IdleLayer.IdleSM.Idle`. Move its dynamic idle Sequence Player into the initial state of the new nested machine. Keep the outer machine's existing turn-in-place states and transitions. [HOOK:TurnStanceSelection] The same published gate determines crouched idle, locomotion and stationary turn clip selection.

```yaml
graph: "${LAYER_PARENT}.IdleLayer.IdleSM.Idle"
purpose: Output the nested idle and stance machine from the outer idle state.
evidence: frame_verified
nodes:
  N1: {type: State Machine, name: IdleWithCrouchSM}
  N2: {type: Output Animation Pose, existing: true}
exec: []
data:
  - N1.Pose -> N2.Result
```

```yaml
graph: "${LAYER_PARENT}.IdleLayer.IdleSM.Idle.IdleWithCrouchSM.Idle"
purpose: Play the correct idle loop after stance selection.
evidence: frame_verified
nodes:
  N1: {type: Sequence Player, existing: true, On Update: IdleOnUpdate}
  N2: {type: Output Animation Pose}
exec: []
data:
  - N1.Pose -> N2.Result
```

Add `CrouchIdleAnim` (Anim Sequence Base reference, category Idle). Keep the Sequence Player's existing dynamic sequence and loop behavior.

```yaml
graph: "${LAYER_PARENT}.IdleOnUpdate"
purpose: Update the existing idle Sequence Player from the crouch bit.
evidence: frame_verified
nodes:
  N1: {type: Idle on Update, existing: true, outputs: [Context, Node]}
  N2: {type: Convert to Sequence Player, existing: true}
  N3: {type: Set Sequence with Inertial Blending, existing: true, inputs: {Blend Time: 0.2}}
  N4: {type: Return Node, existing: true}
  N5: {type: Get Idle Anim, existing: true}
  N6: {type: Get Crouch Idle Anim}
  N7: {type: Property Access, path: GetABPBase.IsCrouching}
  N8: {type: Select, index_type: Boolean}
exec:
  - N1.Then -> N3.Execute
  - N3.Then -> N4.Execute
data:
  - N1.Node -> N2.Node
  - N1.Context -> N3.Update Context
  - N2.Sequence Player -> N3.Sequence Player
  - N5.Idle Anim -> N8.False
  - N6.Crouch Idle Anim -> N8.True
  - N7.Value -> N8.Index
  - N8.Return Value -> N3.Sequence
notes:
  - "The Context getter refers to the callback argument."
```

```yaml
graph: "${LAYER_PARENT}.IdleLayer.IdleSM.Idle.IdleWithCrouchSM.StanceTransition"
purpose: Evaluate the one-shot change of stance.
evidence: frame_verified
nodes:
  N1: {type: Sequence Player, On Become Relevant: SetupStanceTransotionAnims, settings: {Sequence: Dynamic, Loop Animation: false, Play Rate Basis: 1.0, Play Rate: 1.0, Start Position: 0.0, Method: Do Not Sync, Group Name: None, Ignore for Relevancy Test: false, Start from Matching Pose: false}}
  N2: {type: Output Animation Pose}
exec: []
data:
  - N1.Pose -> N2.Result
```

Place `FinalTurnAnimation` under the existing turn-in-place category. Add `CrouchEntryAnim` and `CrouchExitAnim` (Anim Sequence references, category Crouch). Bind the thread-safe public callback with Context (Anim Update Context) and Node (Anim Node Reference), no outputs. Keep the course spelling of the function.

```yaml
graph: "${LAYER_PARENT}.SetupStanceTransotionAnims"
purpose: Assign Entry when crouching and Exit when standing.
evidence: frame_verified
nodes:
  N1: {type: Setup Stance Transotion Anims, outputs: [Context, Node]}
  N2: {type: Convert to Sequence Player}
  N3: {type: Set Sequence}
  N4: {type: Return Node}
  N5: {type: Get Crouch Entry Anim}
  N6: {type: Get Crouch Exit Anim}
  N7: {type: Property Access, path: GetABPBase.IsCrouching}
  N8: {type: Select, index_type: Boolean}
exec:
  - N1.Then -> N3.Execute
  - N3.Then -> N4.Execute
data:
  - N1.Node -> N2.Node
  - N2.Sequence Player -> N3.Sequence Player
  - N7.Value -> N8.Index
  - N6.Crouch Exit Anim -> N8.False
  - N5.Crouch Entry Anim -> N8.True
  - N8.Return Value -> N3.Sequence
```

`IdleWithCrouchSM` transitions (138). Create the two return transitions as distinct edges. A smaller Priority Order wins among eligible outgoing edges.

| From | To | Priority | Duration (s) | Blend Logic | Mode | Automatic Rule | Rule Graph |
|---|---|---:|---:|---|---|---|---|
| Entry | Idle | n/a | n/a | n/a | n/a | n/a | Initial state |
| Idle | StanceTransition | 1 | 0.2 | Standard Blend | Hermite-Cubic InOut | false | StanceChanged |
| StanceTransition | Idle | 1 | 0.2 | Standard Blend | Hermite-Cubic InOut | false | StanceChanged (Use Shared) |
| StanceTransition | Idle | 2 | 0.2 | Standard Blend | Hermite-Cubic InOut | true | Automatic Rule Based on Sequence Player in State |

Automatic Rule Trigger Time = -1.0. Bidirectional = false, Sync Group Name to Require Valid Markers = None, and Custom Blend Curve = None. `StanceChanged` is a promoted shared transition rule. The separate animation-completion edge uses the Sequence Player's remaining time, with the automatic trigger time left at -1.0.

```yaml
graph: "${LAYER_PARENT}.IdleWithCrouchSM.StanceChanged"
purpose: Enable the shared transition on the crouch state edge.
evidence: frame_verified
nodes:
  N1: {type: Property Access, path: GetABPBase.CrouchStateChanged}
  N2: {type: Result}
exec: []
data:
  - N1.Value -> N2.Can Enter Transition
```

### Select a crouch clip for Start, Cycle and Stop (139, 141, 143)

Create `CrouchStartAnimations`, `CrouchCycleAnimations`, and `CrouchStopAnimations` as `S_DirectionalAnimations` variables on `ABP_Layers`, category Crouch. Reuse the four fields in their existing order `Forward`, `Backward`, `Right`, `Left`. Select direction from the live `VelocityLocomotionDirection` property in all four functions, including stop setup. Select the gate from `CurrentGate`.

The following patches add data wiring inside existing callbacks. The callbacks keep their original execution chains and walking and jogging sources.

```yaml
graph: "${LAYER_PARENT}.SetupStartAnims"
section: Crouching case of the existing gate Select
purpose: Supply the matching directional crouch start sequence.
evidence: frame_verified
nodes:
  N1: {type: Get Crouch Start Animations, variable: CrouchStartAnimations}
  N2: {type: Break S_DirectionalAnimations}
  N3: {type: Property Access, path: GetABPBase.VelocityLocomotionDirection}
  N4: {type: Select, index_type: E_LocomotionDirections}
  N5: {type: Property Access, path: GetABPBase.CurrentGate, existing: true}
  N6: {type: Select, index_type: E_Gate, existing: true}
  N7: {type: Set Sequence, existing: true}
exec: []
data:
  - N1.Crouch Start Animations -> N2.S Directional Animations
  - N2.Forward -> N4.Forward
  - N2.Backward -> N4.Backward
  - N2.Right -> N4.Right
  - N2.Left -> N4.Left
  - N3.Value -> N4.Index
  - N4.Return Value -> N6.Crouching
  - N5.Value -> N6.Index
  - N6.Return Value -> N7.Sequence
```

```yaml
graph: "${LAYER_PARENT}.UpdateStartAnims"
section: Crouching case of the existing gate Select
purpose: Supply the matching directional crouch start sequence.
evidence: frame_verified
nodes:
  N1: {type: Get Crouch Start Animations, variable: CrouchStartAnimations}
  N2: {type: Break S_DirectionalAnimations}
  N3: {type: Property Access, path: GetABPBase.VelocityLocomotionDirection}
  N4: {type: Select, index_type: E_LocomotionDirections}
  N5: {type: Property Access, path: GetABPBase.CurrentGate, existing: true}
  N6: {type: Select, index_type: E_Gate, existing: true}
  N7: {type: Equal (Object), existing: true}
  N8: {type: Set Sequence, existing: true}
exec: []
data:
  - N1.Crouch Start Animations -> N2.S Directional Animations
  - N2.Forward -> N4.Forward
  - N2.Backward -> N4.Backward
  - N2.Right -> N4.Right
  - N2.Left -> N4.Left
  - N3.Value -> N4.Index
  - N4.Return Value -> N6.Crouching
  - N5.Value -> N6.Index
  - N6.Return Value -> N7.B
  - N6.Return Value -> N8.Sequence
```

```yaml
graph: "${LAYER_PARENT}.CycleOnUpdate"
section: Crouching case of the existing gate Select
purpose: Supply the matching directional crouch cycle sequence.
evidence: frame_verified
nodes:
  N1: {type: Get Crouch Cycle Animations, variable: CrouchCycleAnimations}
  N2: {type: Break S_DirectionalAnimations}
  N3: {type: Property Access, path: GetABPBase.VelocityLocomotionDirection}
  N4: {type: Select, index_type: E_LocomotionDirections}
  N5: {type: Property Access, path: GetABPBase.CurrentGate, existing: true}
  N6: {type: Select, index_type: E_Gate, existing: true}
  N7: {type: Set Sequence with Inertial Blending, inputs: {Blend Time: 0.2}, existing: true}
exec: []
data:
  - N1.Crouch Cycle Animations -> N2.S Directional Animations
  - N2.Forward -> N4.Forward
  - N2.Backward -> N4.Backward
  - N2.Right -> N4.Right
  - N2.Left -> N4.Left
  - N3.Value -> N4.Index
  - N4.Return Value -> N6.Crouching
  - N5.Value -> N6.Index
  - N6.Return Value -> N7.Sequence
```

```yaml
graph: "${LAYER_PARENT}.SetUpStopAnims"
section: Crouching case of the existing gate Select
purpose: Supply the matching directional crouch stop sequence.
evidence: frame_verified
nodes:
  N1: {type: Get Crouch Stop Animations, variable: CrouchStopAnimations}
  N2: {type: Break S_DirectionalAnimations}
  N3: {type: Property Access, path: GetABPBase.VelocityLocomotionDirection}
  N4: {type: Select, index_type: E_LocomotionDirections}
  N5: {type: Property Access, path: GetABPBase.CurrentGate, existing: true}
  N6: {type: Select, index_type: E_Gate, existing: true}
  N7: {type: Set Sequence, existing: true}
exec: []
data:
  - N1.Crouch Stop Animations -> N2.S Directional Animations
  - N2.Forward -> N4.Forward
  - N2.Backward -> N4.Backward
  - N2.Right -> N4.Right
  - N2.Left -> N4.Left
  - N3.Value -> N4.Index
  - N4.Return Value -> N6.Crouching
  - N5.Value -> N6.Index
  - N6.Return Value -> N7.Sequence
```

In `StartLayer` keep the existing Sequence Evaluator with `On Become Relevant = SetupStartAnims` and `On Update = UpdateStartAnims`. For setup, select the new asset and reset explicit time to 0.0 through the existing nodes. For update, compare the selected asset to the current one and set the sequence and explicit time = 0.0 only on mismatch. Then use the existing distance advancement:

```yaml
graph: "${LAYER_PARENT}.UpdateStartAnims"
section: Existing distance advancement
purpose: Advance crouch starts with the same travel-distance input as standing starts.
evidence: frame_verified
nodes:
  N1: {type: Function Entry, outputs: [Context, Node], existing: true}
  N2: {type: Get Sequence Evaluator, existing: true}
  N3: {type: Property Access, path: GetABPBase.DeltaLocation, existing: true}
  N4: {type: Advance Time by Distance Matching, inputs: {Distance Curve Name: Distance, Play Rate Clamp: {X: 0.75, Y: 1.25}}, existing: true}
  N5: {type: Return Node, existing: true}
  N6: {type: Reroute, existing: true}
exec:
  - N6.Out -> N4.Execute
  - N4.Then -> N5.Execute
data:
  - N1.Context -> N4.Update Context
  - N2.Sequence Evaluator -> N4.Sequence Evaluator
  - N3.Value -> N4.Distance Traveled
notes:
  - "N6 merges the existing equality True path and the False path after Set Sequence and Set Explicit Time."
```

In `CycleLayer` keep the existing Sequence Player with On Update = `CycleOnUpdate`, which feeds the selected asset to `Set Sequence with Inertial Blending` (Blend Time 0.2 s). In `StopLayer` keep the Sequence Evaluator with On Become Relevant = `SetUpStopAnims` and On Update = `UpdateStopAnims`. Stop setup selects the asset and initializes explicit time through the existing `Set Explicit Time` node. CORE04 establishes the inherited evaluator values for Stop and Start (Sequence and Explicit Time dynamic, initial explicit time and start position 0.0, Should Loop false, Teleport to Explicit Time false). These Details are inherited from prior evidence. The Stop update uses `Stop Distance > 0.0` to select `Distance Match to Target` on the `Distance` curve, otherwise `Advance Time` with Play Rate 1.0. Preserve the upstream stopping distance calculation and callback graph. Ep 143 shows the branch and pins, while 144-145 show the resulting Stop playback.

Apply the following graph patch independently in `StartLayer`, `CycleLayer`, and `StopLayer`. In Start and Stop the base source is the existing Sequence Evaluator. In Cycle it is the existing Sequence Player.

```yaml
graph: "${LAYER_PARENT}.StartLayer / CycleLayer / StopLayer"
section: Existing lean Blend Space input
purpose: Give Crouching the same Gate coordinate as Walking.
evidence: frame_verified
nodes:
  N1: {type: Property Access, path: GetABPBase.CurrentGate, existing: true}
  N2: {type: Property Access, path: GetABPBase.LeanAngle, existing: true}
  N3: {type: Select, index_type: E_Gate, inputs: {Walking: 0.2, Jogging: 1.0, Crouching: 0.2}, existing: true}
  N4: {type: Blendspace Player, asset: BS_lean, existing: true}
  N5: {type: Apply Additive, inputs: {Alpha: 1.0}, existing: true}
exec: []
data:
  - N1.Value -> N3.Index
  - N2.Value -> N4.LeanAngle
  - N3.Return Value -> N4.Gate
  - N4.Pose -> N5.Additive
notes:
  - "Patch the existing graph upstream of the existing orientation and stride warping processing."
  - "Gate is a Blend Space axis coordinate. Reuse the upstream BS_lean asset and sample layout from CORE03."
```

### Prepare and assign each animation set (136, 138, 140-141, 144-145)

For the 12 starts, 12 unsuffixed cycles and 12 stops, filter by the exact groups in the catalog and bulk edit using Property Matrix. Set `EnableRootMotion = true`, `Force Root Lock = true`, and `Curve Compression Settings = CC_UniformIndexable`. Read back `Root Motion Root Lock = Ref Pose`, `Use Normalized Root Motion Scale = true`, `Additive Anim Type = No additive`, and `Interpolation = Linear` as shown in the matrices. Linked children show Root Motion Mode = Root Motion from Montages Only. Locomotion is driven by Character Movement. Root track data on those clips supports distance matching and the existing pose processing.

| Sequence class | Final DistanceCurveModifier settings | Required playback or curve |
|---|---|---|
| Crouch idle | Inherited import settings | Loop in the idle player. |
| Crouch entry/exit | Inherited import settings | Play once in StanceTransition. |
| 11 standard starts | Sample Rate 30, Curve Name Distance, Stop Speed Threshold 5.0, Axis XY, Stop at End false, Reapply Post Owner Change false | Sample distance traveled from the start, with nonzero planar travel. |
| Rifle forward start | Sample Rate 30, Curve Name Distance, Stop Speed Threshold 5.0 (disabled), Axis XY, Stop at End true, Reapply Post Owner Change false | Apply the asset's own modifier with this flag. Verify Distance exists afterward and test full forward playback with distance matching. |
| 12 cycles | Bulk root and compression settings above | Use the unsuffixed directional Walk loop. This unit adds no Distance modifier to cycle clips. |
| 12 stops | Add DistanceCurveModifier and apply. Use the same defaults as the prior stop batch in CORE04 (inferred), 30 / Distance / 5.0 / XY / Stop at End false / Reapply Post Owner Change false | Verify negative remaining distance rises to zero at the stop, with a flat tail when the root has ceased moving. |

Apply modifiers through `Animation Modifiers > Add a Modifier` in the Content Browser and save. On the rifle forward start, `MM_Rifle_Crouch_Walk_Fwd_Start`, use its Animation Data Modifiers panel, enable Stop at End and apply the modifier to that sequence. The imported rifle forward start and the corrected curve retain the same asset name and binding. Original curve delete and restore are recorded in the ledger.

Distance keys beyond the visible samples are unobserved. Run the modifier on each actual animation's planar root motion. Recompress using the upstream Uniform Indexable codec and inspect the resulting sampled curve instead of copying a key list from another sequence. Verified examples from the unit are `MM_Unarmed_Crouch_Walk_Bwd_Start` at `(1.5, 399.510681)` and `MM_Pistol_Crouch_Walk_Bwd_Stop` at `(0.0, -123.643753)`. The latter settles to zero. Both values are diagnostics for those assets.

[COURSE_LITERAL] Compile the layer parent before setting child Class Defaults. In the following table, `P` is the complete prefix for that row. Bind the three scalar properties as `P_Idle`, `P_Entry`, `P_Exit` respectively. Use each exact direction token for the three directional structs. All assets for a given row resolve in the same `${ANIM_ROOT}/<Set>/Crouch` folder.

| Child | Set folder | P | IdleAnim used by the standing path |
|---|---|---|---|
| ABP_Pistol | Pistol | MM_Pistol_Crouch | MM_Pistol_Idle_ADS |
| ABP_Rifle | Rifle | MM_Rifle_Crouch | MM_Rifle_Idle_ADS |
| ABP_UnArmed | Unarmed | MM_Unarmed_Crouch | MM_Unarmed_Idle_Ready |

| Struct member | CrouchStartAnimations | CrouchCycleAnimations | CrouchStopAnimations |
|---|---|---|---|
| Forward | P_Walk_Fwd_Start | P_Walk_Fwd | P_Walk_Fwd_Stop |
| Backward | P_Walk_Bwd_Start | P_Walk_Bwd | P_Walk_Bwd_Stop |
| Right | P_Walk_Right_Start | P_Walk_Right | P_Walk_Right_Stop |
| Left | P_Walk_Left_Start | P_Walk_Left | P_Walk_Left_Stop |

Compile and save each child. For a replacement character profile, use sequences bound to the same skeleton as its linked layer. Use root-travel clips with the correct direction, compatible start and stop poses, and a stable matching idle and cycle for each selected stance. Derive capsule half-height from the crouch silhouette above the capsule base for modified character proportions. Use 60.0 cm for the recorded mannequin setup.

### 1. Select the pivot sequence and configure lean in both pivot states

[COURSE_LITERAL] Add `CrouchPivotAnimations` to `ABP_Layers` as a single `S_DirectionalAnimations` value in category `Crouch`. The variable panel shows Instance Editable, Blueprint Read Only, Expose on Spawn and Private unchecked, with Replication `None`. Compile the parent so the child Class Defaults expose the property. Use the acceleration direction as the index of the inner selects and Current Gate as the index of the outer select. The member names stay aligned with the inner Select labels. Put the opposite-named clip into each child struct field because the file names describe the approach, while the index describes the new acceleration direction. Evidence `frame_verified`, ep 146 00:58-02:23 and 02:54-04:26.

```yaml
graph: "${LAYER_PARENT}.Selected Pivot Anim"
purpose: Return the sequence selected by acceleration direction within the current gate.
evidence: frame_verified
nodes:
  Entry: {"type":"Function Entry"}
  Gate: {"type":"Property Access","path":"GetABPBase.Current Gate"}
  GateSelect: {"type":"Select"}
  Result: {"type":"Return Node"}
  WalkAnims: {"type":"Get Walk Pivot Animations","existing":true}
  WalkBreak: {"type":"Break S_DirectionalAnimations","existing":true}
  WalkDir: {"type":"Property Access","path":"GetABPBase.Acceleration Locomotion Direction","existing":true}
  WalkSelect: {"type":"Select","existing":true}
  JogAnims: {"type":"Get Jog Pivot Animations","existing":true}
  JogBreak: {"type":"Break S_DirectionalAnimations","existing":true}
  JogDir: {"type":"Property Access","path":"GetABPBase.Acceleration Locomotion Direction","existing":true}
  JogSelect: {"type":"Select","existing":true}
  CrouchAnims: {"type":"Get Crouch Pivot Animations","existing":false}
  CrouchBreak: {"type":"Break S_DirectionalAnimations","existing":false}
  CrouchDir: {"type":"Property Access","path":"GetABPBase.Acceleration Locomotion Direction","existing":false}
  CrouchSelect: {"type":"Select","existing":false}
exec:
  - Entry.Then -> Result.Execute
data:
  - Gate.Value -> GateSelect.Index
  - GateSelect.Return Value -> Result.Return Value
  - WalkAnims.Walk Pivot Animations -> WalkBreak.S Directional Animations
  - WalkDir.Value -> WalkSelect.Index
  - WalkBreak.Forward -> WalkSelect.Forward
  - WalkBreak.Backward -> WalkSelect.Backward
  - WalkBreak.Right -> WalkSelect.Right
  - WalkBreak.Left -> WalkSelect.Left
  - WalkSelect.Return Value -> GateSelect.Walking
  - JogAnims.Jog Pivot Animations -> JogBreak.S Directional Animations
  - JogDir.Value -> JogSelect.Index
  - JogBreak.Forward -> JogSelect.Forward
  - JogBreak.Backward -> JogSelect.Backward
  - JogBreak.Right -> JogSelect.Right
  - JogBreak.Left -> JogSelect.Left
  - JogSelect.Return Value -> GateSelect.Jogging
  - CrouchAnims.Crouch Pivot Animations -> CrouchBreak.S Directional Animations
  - CrouchDir.Value -> CrouchSelect.Index
  - CrouchBreak.Forward -> CrouchSelect.Forward
  - CrouchBreak.Backward -> CrouchSelect.Backward
  - CrouchBreak.Right -> CrouchSelect.Right
  - CrouchBreak.Left -> CrouchSelect.Left
  - CrouchSelect.Return Value -> GateSelect.Crouching
```

| Child Class Defaults | Forward | Backward | Right | Left |
|---|---|---|---|---|
| ABP_Pistol | `MM_Pistol_Crouch_Walk_Bwd_Pivot` | `MM_Pistol_Crouch_Walk_Fwd_Pivot` | `MM_Pistol_Crouch_Walk_Left_Pivot` | `MM_Pistol_Crouch_Walk_Right_Pivot` |
| ABP_Rifle | `MM_Rifle_Crouch_Walk_Bwd_Pivot` | `MM_Rifle_Crouch_Walk_Fwd_Pivot` | `MM_Rifle_Crouch_Walk_Left_Pivot` | `MM_Rifle_Crouch_Walk_Right_Pivot` |
| ABP_UnArmed | `MM_Unarmed_Crouch_Walk_Bwd_Pivot` | `MM_Unarmed_Crouch_Walk_Fwd_Pivot` | `MM_Unarmed_Crouch_Walk_Left_Pivot` | `MM_Unarmed_Crouch_Walk_Right_Pivot` |

Apply the following pose graph to existing states `A` and `B` independently. The changed literal is `Crouching = 0.2` on the Select driving `BS_lean.Gate`. The evaluator still calls the same setup and update functions. Setup feeds the selected clip into Set Sequence with Inertial Blending with Blend Time 0.2, then sets Explicit Time to 0.0, and the braking update compares `Get Sequence` to `Selected Pivot Anim` before changing the clip. The downstream distance matching and warping continue through the CORE05 callbacks. Evidence `frame_verified` for the changes and visible path at ep 146 00:15-00:53 and 01:36-02:23. Preserve evaluator and warping Details from CORE05 where collapsed here.

```yaml
graph: "${LAYER_PARENT}.PivotLayer.PivotSM.A"
section: Apply this same graph in state B with its own evaluator
purpose: Sample the directional sequence and apply gate-scaled lean before orientation warping.
evidence: frame_verified
nodes:
  Gate: {"type":"Property Access","path":"GetABPBase.Current Gate","existing":true}
  Select: {"type":"Select","existing":true,"inputs":{"Walking":0.2,"Jogging":1.0,"Crouching":0.2}}
  Lean: {"type":"Property Access","path":"GetABPBase.Lean Angle","existing":true}
  BS: {"type":"Blendspace Player","asset":"BS_lean","existing":true}
  Evaluator: {"type":"Sequence Evaluator","existing":true,"bindings":{"On Become Relevant":"SetupPivotAnims","On Update":"UpdatePivotAnims"}}
  Additive: {"type":"Apply Additive","existing":true,"inputs":{"Alpha":1.0}}
  ToCS: {"type":"Local To Component","existing":true}
  Warp: {"type":"Orientation Warping","existing":true,"inputs":{"Alpha":1.0}}
  ToLS: {"type":"Component To Local","existing":true}
  Out: {"type":"Output Animation Pose","existing":true}
  VelocityAngle: {"type":"Property Access","path":"GetABPBase.Velocity Locomotion Angle","existing":true}
  AccelAngle: {"type":"Property Access","path":"GetABPBase.Acceleration Locomotion Angle","existing":true}
  Velocity: {"type":"Property Access","path":"GetABPBase.Character Velocity 2D","existing":true}
  Accel: {"type":"Property Access","path":"GetABPBase.Acceleration 2D","existing":true}
  NormV: {"type":"Normalize","inputs":{"Tolerance":0.0001},"existing":true}
  NormA: {"type":"Normalize","inputs":{"Tolerance":0.0001},"existing":true}
  Dot: {"type":"Dot Product","existing":true}
  Below: {"type":"<","inputs":{"B":0.0},"existing":true}
  Pick: {"type":"Select Float","existing":true}
exec: []
data:
  - Gate.Value -> Select.Index
  - Select.Return Value -> BS.Gate
  - Lean.Value -> BS.LeanAngle
  - Evaluator.Pose -> Additive.Base
  - BS.Pose -> Additive.Additive
  - Additive.Pose -> ToCS.Pose
  - ToCS.Pose -> Warp.Component Pose
  - Warp.Pose -> ToLS.Pose
  - ToLS.Pose -> Out.Result
  - Velocity.Value -> NormV.A
  - Accel.Value -> NormA.A
  - NormV.Return Value -> Dot.A
  - NormA.Return Value -> Dot.B
  - Dot.Return Value -> Below.A
  - Below.Return Value -> Pick.Pick A
  - VelocityAngle.Value -> Pick.A
  - AccelAngle.Value -> Pick.B
  - Pick.Return Value -> Warp.Locomotion Angle
```

`PivotSM` enters at `A`. Its two transitions reuse CORE05.

| From | To | Duration (s) | Blend Logic | Mode | Automatic Rule | Rule Graph |
|---|---|---:|---|---|---|---|
| A | B | 0.2 (CORE05 inferred) | Standard Blend | Hermite-Cubic InOut | false | WantToPivot |
| B | A | 0.2 | Standard Blend | Hermite-Cubic InOut | false | WantToPivot |

### 2. Prepare the twelve crouch pivot sequences

[COURSE_LITERAL] Use the twelve existing `MM_<Stance>_Crouch_Walk_<Direction>_Pivot` sequences from this module. In `Asset Actions > Edit Selection in Property Matrix` select all twelve. Set `EnableRootMotion` and `Force Root Lock` to true. The shared panel reads `Root Motion Root Lock = Ref Pose` and `Use Normalized Root Motion Scale = true`. Assign `CC_UniformIndexable` in `Curve Compression Settings` using the selected asset arrow. The codec identification comes from CORE04 and CORE05. Evidence `frame_verified`, ep 147 00:57-01:28.

```yaml
asset_type: AnimSequence
asset_scope: all 12 crouch pivot sequences
animation_modifier:
  class: DistanceCurveModifier
  settings:
    Sample Rate: 30
    Curve Name: Distance
    Stop Speed Threshold: 5.0
    Axis: XY
    Stop at End: false
    Reapply Post Owner Change: false
evidence: frame_verified
```

Apply the modifier as a batch and save. In the Curve Editor verify that `Distance` is negative on approach, crosses zero at the turnaround and grows positive on exit. The displayed `MM_Pistol_Crouch_Walk_Bwd_Pivot` sample at ep 147 02:02 shows a selected end key of `(2.666667 s, 537.316772)`. Per-clip full keys are `unobserved`. Generate them from each imported root trajectory with the recorded modifier settings.

Copy the existing `ANS_ExitPivot` AnimNotifyState from `MM_Unarmed_Jog_Left_Pivot`. Put a copy on notify track `1` of each crouch pivot and slide it to the end of that clip. The sampled crouch timelines visibly show it on the closing frames. The donor tooltip shows start 1.779 s (frame 53) and duration 0.221 s. On MM_Unarmed_Crouch_Walk_Right_Pivot the tooltip shows start 2.546 s (frame 76) and duration 0.221 s, giving an end of about 2.767 s from the displayed values. On MM_Pistol_Crouch_Walk_Left_Pivot the notify is visible at the tail, with its exact timing unobserved. Exact start/end times on the other crouch clips are unobserved. Copy the existing notify state with its payload, keep the copied duration where the clip permits it, and align the end handle to the last reachable sample. Scrub the window and confirm the existing outer rule sees it active before leaving Pivot. Evidence `frame_verified`, ep 147 02:15-02:41. Read the preexisting notify implementation from CORE05.


### Verify shared aim and stance inputs during assembly

Reuse CORE02's IA_Aim and spring-arm timeline. On `Walking` or `Jogging`, Started requests `Walking` and Completed requests `Jogging`. On `Crouching` both request `Crouching`. Both branches still play or reverse the camera timeline. Keep Character Movement's stance under the crouch action. A profile switch reapplies the active gate after linking before any external callback, so switching pose set during crouch updates the speed without a stance edge.

## VERIFY

- [A] Read back the three enum entries, three Crouching DataTable rows, IA_Crouch/C binding, movement component crouch fields and the six child properties for each set. Confirm each directional struct has exactly four non-null compatible sequences. Compile character, layer interface, base ABP, layer parent and children.
- [A] Trace both input stance branches and two ordered snapshot paths. A gate change Walking to Jogging leaves `CrouchStateChanged` false. Walking or Jogging to Crouching and Crouching to Jogging produce one true animation update each.
- [A] Confirm the nested state machine has two states, one entry link and three transitions. Verify both explicit edges share StanceChanged and the automatic return is priority 2. Check loop false and dynamic Sequence on the stance player. Check all three lean selects resolve Crouching to 0.2.
- [M] At rest in the default child, press and release C. Confirm capsule crouch and entry-to-idle pose. Press C again and confirm exit-to-standing idle and the gate Jogging. Repeat when the prior gate was Walking. During stance playback press C again and observe the priority-1 return.
- [M] Hold each movement direction from crouch. Confirm Idle -> Start -> Cycle and inspect the live speed reaching the active crouch row speed. Release input and confirm Stop -> Idle. Also enter crouch while already moving. Repeat in each bound pose set.
- [A] Inspect a generated start and stop curve after saving and reloading. Verify the Rifle forward start retains Distance with Stop at End on.
- [M] On Rifle from crouch idle, move forward and release. Confirm that Start, Cycle and Stop play without abrupt vertical oscillation.


- [A] Every pivot selector resolves Crouching to the opposite-named approach clip for the input acceleration direction. Read back both pivot lean selects at 0.2, pivot shift curves and notify end windows.
- [M] In each crouched profile press and release aim, switch profiles, reverse direction and release movement. Check the capsule stays crouched and the speed reads 200/200/150 cm/s by profile.
