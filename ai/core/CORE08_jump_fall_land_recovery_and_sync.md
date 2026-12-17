# CORE08 Implement airborne states, landing recovery and locomotion sync

## META

```yaml
spec: UE5-SPEC/2.0
id: CORE08
required: true
domain: jump_fall_land_recovery_and_sync
source_episodes: [153, 154, 155, 156, 157, 158, 159, 160, 161, 162, 163, 164, 165, 166, 167, 168, 169, 170, 171, 172, 173, 174, 175, 176, 177, 178, 179, 180, 181, 182]
target_engine: "UE 5.4+"
profile_mode: parameterized
```

## REQUIRES

- `CORE01` supplies ${CHAR_BP}, ${ABP_ASSET}, `IMC_ALS` and `BPI_AnimationBlueprintInteraface`. CORE02 supplies ${LAYER_PARENT} and the linked children.
- `CORE02` supplies `LocomotionSM` and cached Character Movement state. `CORE03`-`CORE05` supply the grounded layer players/evaluators, `IsAccelerating`, `CharacterVelocity2D`, `PivotAcceleration2D` and the locomotion transition rules.
- `CORE06` supplies `Rotate Root Bone` and the host `Inertialization` receiver. `CORE07` supplies crouch snapshot branches and the crouch locomotion bank.
- Enable `AnimationLocomotionLibrary`. Resolve `DistanceCurveModifier` and `SyncMarkerAnimModifier` in the target editor and bind ${BONE_ROOT}, ${BONE_BALL_L}, ${BONE_BALL_R} from the same mannequin profile. Use `FastFeet` on the active skeleton.

## PROVIDES

- `IA_Jump` and the host `IsOnAir`, `IsJumping`, `IsFalling`, `TimeToJumpApex`, `TimeFalling` and `GroundDistance`.
- Five airborne linked layer functions, `JumpSources`/`JumpSelector` and `JumpInteruptSources`/`EndInAir` state-machine routes.
- `RecieveGroundDistance`, landing `Distance` curves, the `JumpFallLandRecoveryAdditive` linked pose, `Show Jump Data` and `Locomotion` marker sync.

## ASSETS_USED

- `core.abp.base`, `core.abp.layers`, `core.abp.pistol`, `core.abp.rifle`
- `core.abp.unarmed`, `core.ali.lyra`, `core.anim.cycle.pistol.jog.bwd`, `core.anim.cycle.pistol.jog.fwd`
- `core.anim.cycle.pistol.jog.left`, `core.anim.cycle.pistol.jog.right`, `core.anim.cycle.pistol.walk.bwd`, `core.anim.cycle.pistol.walk.fwd`
- `core.anim.cycle.pistol.walk.left`, `core.anim.cycle.pistol.walk.right`, `core.anim.cycle.rifle.jog.bwd`, `core.anim.cycle.rifle.jog.fwd`
- `core.anim.cycle.rifle.jog.left`, `core.anim.cycle.rifle.jog.right`, `core.anim.cycle.rifle.walk.bwd`, `core.anim.cycle.rifle.walk.fwd`
- `core.anim.cycle.rifle.walk.left`, `core.anim.cycle.rifle.walk.right`, `core.anim.cycle.unarmed.jog.bwd`, `core.anim.cycle.unarmed.jog.fwd`
- `core.anim.cycle.unarmed.jog.left`, `core.anim.cycle.unarmed.jog.right`, `core.anim.cycle.unarmed.walk.bwd`, `core.anim.cycle.unarmed.walk.fwd`
- `core.anim.cycle.unarmed.walk.left`, `core.anim.cycle.unarmed.walk.right`, `core.anim.pistol.jump_apex`, `core.anim.pistol.jump_fall_land`
- `core.anim.pistol.jump_fall_loop`, `core.anim.pistol.jump_recoveryadditive`, `core.anim.pistol.jump_start`, `core.anim.pistol.jump_start_loop`
- `core.anim.pistol_idle_ads`, `core.anim.rifle.jump_apex`, `core.anim.rifle.jump_fall_land`, `core.anim.rifle.jump_fall_loop`
- `core.anim.rifle.jump_recoveryadditive`, `core.anim.rifle.jump_start`, `core.anim.rifle.jump_start_loop`, `core.anim.rifle_idle_ads`
- `core.anim.unarmed.jump_apex`, `core.anim.unarmed.jump_fall_land`, `core.anim.unarmed.jump_fall_loop`, `core.anim.unarmed.jump_recoveryadditive`
- `core.anim.unarmed.jump_start`, `core.anim.unarmed.jump_start_loop`, `core.anim.unarmed_idle_ready`, `core.blend_profile.fast_feet`
- `core.blendspace.lean`, `core.bp.character`, `core.bpi.animation`, `core.characters.sk_mannequin`
- `core.characters.skm_manny`, `core.crouch.pistol.walk_bwd`, `core.crouch.pistol.walk_bwd_pivot`, `core.crouch.pistol.walk_bwd_start`
- `core.crouch.pistol.walk_bwd_stop`, `core.crouch.pistol.walk_fwd`, `core.crouch.pistol.walk_fwd_pivot`, `core.crouch.pistol.walk_fwd_start`
- `core.crouch.pistol.walk_fwd_stop`, `core.crouch.pistol.walk_left`, `core.crouch.pistol.walk_left_pivot`, `core.crouch.pistol.walk_left_start`
- `core.crouch.pistol.walk_left_stop`, `core.crouch.pistol.walk_right`, `core.crouch.pistol.walk_right_pivot`, `core.crouch.pistol.walk_right_start`
- `core.crouch.pistol.walk_right_stop`, `core.crouch.rifle.walk_bwd`, `core.crouch.rifle.walk_bwd_pivot`, `core.crouch.rifle.walk_bwd_start`
- `core.crouch.rifle.walk_bwd_stop`, `core.crouch.rifle.walk_fwd`, `core.crouch.rifle.walk_fwd_pivot`, `core.crouch.rifle.walk_fwd_start`
- `core.crouch.rifle.walk_fwd_stop`, `core.crouch.rifle.walk_left`, `core.crouch.rifle.walk_left_pivot`, `core.crouch.rifle.walk_left_start`
- `core.crouch.rifle.walk_left_stop`, `core.crouch.rifle.walk_right`, `core.crouch.rifle.walk_right_pivot`, `core.crouch.rifle.walk_right_start`
- `core.crouch.rifle.walk_right_stop`, `core.crouch.unarmed.walk_bwd`, `core.crouch.unarmed.walk_bwd_pivot`, `core.crouch.unarmed.walk_bwd_start`
- `core.crouch.unarmed.walk_bwd_stop`, `core.crouch.unarmed.walk_fwd`, `core.crouch.unarmed.walk_fwd_pivot`, `core.crouch.unarmed.walk_fwd_start`
- `core.crouch.unarmed.walk_fwd_stop`, `core.crouch.unarmed.walk_left`, `core.crouch.unarmed.walk_left_pivot`, `core.crouch.unarmed.walk_left_start`
- `core.crouch.unarmed.walk_left_stop`, `core.crouch.unarmed.walk_right`, `core.crouch.unarmed.walk_right_pivot`, `core.crouch.unarmed.walk_right_start`
- `core.crouch.unarmed.walk_right_stop`, `core.imc.als`, `core.jump.input`, `core.modifier.distance_curve`
- `core.modifier.foot_sync`, `core.pivot.anim.pistol.jog.bwd`, `core.pivot.anim.pistol.jog.fwd`, `core.pivot.anim.pistol.jog.left`
- `core.pivot.anim.pistol.jog.right`, `core.pivot.anim.pistol.walk.bwd`, `core.pivot.anim.pistol.walk.fwd`, `core.pivot.anim.pistol.walk.left`
- `core.pivot.anim.pistol.walk.right`, `core.pivot.anim.rifle.jog.bwd`, `core.pivot.anim.rifle.jog.fwd`, `core.pivot.anim.rifle.jog.left`
- `core.pivot.anim.rifle.jog.right`, `core.pivot.anim.rifle.walk.bwd`, `core.pivot.anim.rifle.walk.fwd`, `core.pivot.anim.rifle.walk.left`
- `core.pivot.anim.rifle.walk.right`, `core.pivot.anim.unarmed.jog.bwd`, `core.pivot.anim.unarmed.jog.fwd`, `core.pivot.anim.unarmed.jog.left`
- `core.pivot.anim.unarmed.jog.right`, `core.pivot.anim.unarmed.walk.bwd`, `core.pivot.anim.unarmed.walk.fwd`, `core.pivot.anim.unarmed.walk.left`
- `core.pivot.anim.unarmed.walk.right`, `core.pivot.exit_notify`, `core.plugin.animation_locomotion_library`, `core.profile.template_manny`
- `core.profile.template_skeleton`, `core.start.pistol_jog_bwd`, `core.start.pistol_jog_fwd`, `core.start.pistol_jog_left`
- `core.start.pistol_jog_right`, `core.start.pistol_walk_bwd`, `core.start.pistol_walk_fwd`, `core.start.pistol_walk_left`
- `core.start.pistol_walk_right`, `core.start.rifle_jog_bwd`, `core.start.rifle_jog_fwd`, `core.start.rifle_jog_left`
- `core.start.rifle_jog_right`, `core.start.rifle_walk_bwd`, `core.start.rifle_walk_fwd`, `core.start.rifle_walk_left`
- `core.start.rifle_walk_right`, `core.start.unarmed_jog_bwd`, `core.start.unarmed_jog_fwd`, `core.start.unarmed_jog_left`
- `core.start.unarmed_jog_right`, `core.start.unarmed_walk_bwd`, `core.start.unarmed_walk_fwd`, `core.start.unarmed_walk_left`
- `core.start.unarmed_walk_right`, `core.stop.curve_codec`, `core.stop.pistol.jog.bwd`, `core.stop.pistol.jog.fwd`
- `core.stop.pistol.jog.left`, `core.stop.pistol.jog.right`, `core.stop.pistol.walk.bwd`, `core.stop.pistol.walk.fwd`
- `core.stop.pistol.walk.left`, `core.stop.pistol.walk.right`, `core.stop.rifle.jog.bwd`, `core.stop.rifle.jog.fwd`
- `core.stop.rifle.jog.left`, `core.stop.rifle.jog.right`, `core.stop.rifle.walk.bwd`, `core.stop.rifle.walk.fwd`
- `core.stop.rifle.walk.left`, `core.stop.rifle.walk.right`, `core.stop.unarmed.jog.bwd`, `core.stop.unarmed.jog.fwd`
- `core.stop.unarmed.jog.left`, `core.stop.unarmed.jog.right`, `core.stop.unarmed.walk.bwd`, `core.stop.unarmed.walk.fwd`
- `core.stop.unarmed.walk.left`, `core.stop.unarmed.walk.right`, `core.struct.debug_options`, `core.template.test_cube`

## SPEC

[HOOK:LocomotionPose] Insert the recovery additive at the locomotion output. Send its composed pose to [HOOK:InertializedPose].

### Import and input

1. Import the 18 FBX members of the jump archive as Anim Sequences. Keep the imported names. The course destinations are `/Game/ALS/Animations/{Pistol,Rifle,Unarmed}/Jump`. Map `${ANIM_ROOT}` to the equivalent animation root. Choose `${SKELETON}` in the FBX animation import. The FBX Import Options show `Animation Length = Exported Time`, zero Import Translation and Import Rotation, `Import Uniform Scale = 1.0`, `Convert Scene = true`, `Force Front XAxis = false`, and `Convert Scene Unit = false` (**ep153 01:10-01:41**). Use Import All after choosing the skeleton for each set. Advanced import fields are `unobserved`. Verify the import creates only animation assets.
2. Set the 18 sequences' `EnableRootMotion` and `Force Root Lock` to true. The matrix shows `Root Motion Root Lock = Ref Pose`, `Use Normalized Root Motion Scale = true`, `Interpolation = Linear` and `Additive Anim Type = No additive` on the fifteen non-recovery sequences (**ep162 04:59**, `frame_verified`). Set the recovery clips to their final Local Space additive configuration below before saving.
3. Create `IA_Jump` under `/Game/ALS/Inputs/InputActions`. Set `Value Type = Digital (bool)`, `Triggers[0] = Pressed`, `Triggers[1] = Released`, and leave action Modifiers empty. `Trigger when Paused` and `Reserve All Mappings` are off. `Consume Lower Priority Enhanced Input Mappings` is on. `Consumes Action and Axis Mappings` is off. Add the `IA_Jump` row to `IMC_ALS` with `Space Bar`. Trigger internals and the collapsed key-row settings are `unobserved`. Keep newly created trigger defaults and an otherwise empty key row when rebuilding and confirm both input events in PIE (**ep154 00:58, 01:30, 02:48**).
4. On Character Movement set `Jump Z Velocity = 700.0 cm/s`, `Braking Deceleration Falling = 1500.0`, and `Air Control = 0.35`. The same Details panel shows `Air Control Boost Multiplier = 2.0`, `Air Control Boost Velocity Threshold = 25.0`, `Falling Lateral Friction = 0.0`, `Notify Apex = false`, `Jump Off Jump ZFactor = 0.5`, and `Apply Gravity While Jumping = true` (**ep154 02:48**, `frame_verified`). The latter are visible context.

```yaml
graph: "${CHAR_BP}.EventGraph.IA_Jump"
purpose: "Use the action lifecycle to control native character jump."
evidence: frame_verified
nodes:
  N1: {type: "EnhancedInputAction IA_Jump"}
  N2: {"type":"Jump","inputs":{"Target":"self"}}
  N3: {"type":"Stop Jumping","inputs":{"Target":"self"}}
exec:
  - "N1.Started -> N2.Execute"
  - "N1.Completed -> N3.Execute"
data: []
notes:
  - "[COURSE_LITERAL] Triggered, Ongoing and Canceled are unwired in this patch."
```


### Airborne data in the primary Anim Blueprint

Create the Boolean variables `IsOnAir`, `IsJumping`, `IsFalling` and Float `TimeToJumpApex`. Set Category to `Jump` along with `GroundDistance`. Keep `CrouchStateChanged` in `Crouch`. In `Get Character States`, the existing Sequence has a separate `Then 2` path for airborne data. Existing crouch paths run before it. The graph uses the movement enum `Falling` for the whole airborne jump, including the rising part. At exactly zero Z both signed flags are false.

```yaml
graph: "${ABP_ASSET}.Get Character States"
purpose: "Set signed airborne state and the seconds remaining to apex."
evidence: frame_verified
nodes:
  N1: {"type":"Sequence","existing":true}
  N2: {"type":"Property Access","path":"GetCharacterMovement.MovementMode","pure":true}
  N3: {"type":"Equal (Enum)","inputs":{"B":"Falling"},"pure":true}
  N4: {type: "Set Is on Air"}
  N5: {"type":"Get Character Velocity","existing":true}
  N6: {type: "Break Vector"}
  N7: {"type":">","inputs":{"B":0}}
  N8: {type: "Get Is on Air"}
  N9: {type: "AND"}
  N10: {type: "Set Is Jumping"}
  N11: {"type":"Get Character Velocity","existing":true}
  N12: {type: "Break Vector"}
  N13: {"type":"<","inputs":{"B":0}}
  N14: {type: "Get Is on Air"}
  N15: {type: "AND"}
  N16: {type: "Set Is Falling"}
  N17: {type: "Get Is Jumping"}
  N18: {type: "Branch"}
  N19: {"type":"Get Character Velocity","existing":true}
  N20: {type: "Break Vector"}
  N21: {"type":"-","inputs":{"A":0}}
  N22: {"type":"Property Access","path":"GetCharacterMovement.GetGravityZ","pure":true}
  N23: {"type":"Property Access","path":"GetCharacterMovement.GravityScale","pure":true}
  N24: {type: "Multiply"}
  N25: {type: "Divide"}
  N26: {type: "Set Time to Jump Apex"}
  N27: {"type":"Set Time to Jump Apex","inputs":{"Time to Jump Apex":0}}
exec:
  - "N1.Then 2 -> N4.Execute"
  - "N4.Then -> N10.Execute"
  - "N10.Then -> N16.Execute"
  - "N16.Then -> N18.Execute"
  - "N18.True -> N26.Execute"
  - "N18.False -> N27.Execute"
data:
  - "N2.Value -> N3.A"
  - "N3.Return Value -> N4.Is on Air"
  - "N5.Character Velocity -> N6.In Vec"
  - "N6.Z -> N7.A"
  - "N8.Is on Air -> N9.A"
  - "N7.Return Value -> N9.B"
  - "N9.Return Value -> N10.Is Jumping"
  - "N11.Character Velocity -> N12.In Vec"
  - "N12.Z -> N13.A"
  - "N14.Is on Air -> N15.A"
  - "N13.Return Value -> N15.B"
  - "N15.Return Value -> N16.Is Falling"
  - "N17.Is Jumping -> N18.Condition"
  - "N19.Character Velocity -> N20.In Vec"
  - "N20.Z -> N21.B"
  - "N22.Value -> N24.A"
  - "N23.Value -> N24.B"
  - "N21.Return Value -> N25.A"
  - "N24.Return Value -> N25.B"
  - "N25.Return Value -> N26.Time to Jump Apex"
notes:
  - "[COURSE_LITERAL] T = (0 - CharacterVelocity.Z) / (GetCharacterMovement.GetGravityZ * GetCharacterMovement.GravityScale). See ep157-160."
  - "Numeric operator A and B are the upper and lower unlabeled operand pins. The getter is the stored CharacterVelocity variable."
  - "For a profile with non-unit gravity scale, check the target engine's GetGravityZ implementation and compare the predicted apex with physics before changing the course formula."
```


### LocomotionSM jump branch

Entry is `Idle`. Preserve the upstream `Idle`, `Start`, `Cycle`, `Stop`, `Pivot` states, their pose graphs and ground transitions. `PivotAlias` is upstream. `JumpSources` is a state alias with `Global Alias = false`. Enable only `Idle`, `Cycle`, `Stop`, `Start` and `Pivot`. `JumpSelector` is a conduit. The alias transition and conduit rule each return literal true. A valid outgoing rule selects the actual state. The full airborne branch appears in **ep169 04:58**.

| From | To | Duration (s) | Blend Logic | Mode | Automatic Rule | Rule Graph |
|---|---|---:|---|---|---|---|
| JumpSources | JumpSelector | 0.2 | Standard Blend | Hermite-Cubic InOut | false | Result true |
| JumpSelector | JumpStart | unobserved | unobserved | unobserved | false | IsJumping |
| JumpSelector | JumpApex | 0.2 | Standard Blend | Hermite-Cubic InOut | false | IsFalling |
| JumpStart | JumpStartLoop | 0.2 | Standard Blend | Hermite-Cubic InOut | true | Automatic Rule Based on Sequence Player in State |
| JumpStartLoop | JumpApex | unobserved | unobserved | unobserved | false | TimeToJumpApex < 0.4 |
| JumpApex | JumpFallLoop | 0.2 | Standard Blend | Hermite-Cubic InOut | true | Automatic Rule Based on Sequence Player in State |
| JumpFallLoop | JumpfallLand | unobserved | unobserved | unobserved | false | GroundDistance < 200.0 |

The verified transition Details show **ep156 04:46**, **ep159 01:30** and **ep163 01:21**. For entries marked `unobserved`, retain new-edge defaults and confirm with transition Details readback if course assets become available. Leave the automatic trigger offset at the existing default for `JumpStart -> JumpStartLoop`. `JumpApex -> JumpFallLoop` shows `Automatic Rule Trigger Time = -1.0`. Verify the two automatic rules use the relevant non-looping player near the end of the source sequence. A walk-off enters `JumpApex` directly. The landing and early-contact exits share the grounded conduit specified below.

```yaml
graph: "${ABP_ASSET}.LocomotionSM.JumpSources_to_JumpSelector"
purpose: "Permit alias-to-conduit traversal."
evidence: frame_verified
nodes:
  N1: {"type":"Result","inputs":{"Can Enter Transition":true}}
exec: []
data: []
notes: []
```

```yaml
graph: "${ABP_ASSET}.LocomotionSM.JumpSelector"
purpose: "Permit testing the conduit exits."
evidence: frame_verified
nodes:
  N1: {"type":"Result","inputs":{"Can Enter Transition":true}}
exec: []
data: []
notes: []
```

```yaml
graph: "${ABP_ASSET}.LocomotionSM.JumpSelector_to_JumpStart"
purpose: "Select JumpStart from signed airborne state."
evidence: frame_verified
nodes:
  N1: {"type":"Get Is Jumping","variable":"IsJumping"}
  N2: {type: "Result"}
exec: []
data:
  - "N1.Is Jumping -> N2.Can Enter Transition"
notes: []
```

```yaml
graph: "${ABP_ASSET}.LocomotionSM.JumpSelector_to_JumpApex"
purpose: "Select JumpApex from signed airborne state."
evidence: frame_verified
nodes:
  N1: {"type":"Get Is Falling","variable":"IsFalling"}
  N2: {type: "Result"}
exec: []
data:
  - "N1.Is Falling -> N2.Can Enter Transition"
notes: []
```

```yaml
graph: "${ABP_ASSET}.LocomotionSM.JumpStartLoop_to_JumpApex"
purpose: "Enter JumpApex below the strict threshold."
evidence: frame_verified
nodes:
  N1: {"type":"Get Time to Jump Apex","variable":"TimeToJumpApex"}
  N2: {"type":"<","inputs":{"B":0.4}}
  N3: {type: "Result"}
exec: []
data:
  - "N1.Time to Jump Apex -> N2.A"
  - "N2.Return Value -> N3.Can Enter Transition"
notes: []
```

```yaml
graph: "${ABP_ASSET}.LocomotionSM.JumpFallLoop_to_JumpfallLand"
purpose: "Enter JumpfallLand below the strict threshold."
evidence: frame_verified
nodes:
  N1: {"type":"Get Ground Distance","variable":"GroundDistance"}
  N2: {"type":"<","inputs":{"B":200}}
  N3: {type: "Result"}
exec: []
data:
  - "N1.Ground Distance -> N2.A"
  - "N2.Return Value -> N3.Can Enter Transition"
notes: []
```

### Linked pose layers

Add the five exact functions listed below to `ALI_Lyra`. Each takes zero pose inputs and returns one pose. The interface editor shows Group `Default`. In each `${ABP_ASSET}` state replace any direct test player with the corresponding `Linked Anim Layer`. The class linkage is the existing profile-driven layer class. On `ABP_Layers`, add the five inherited-class variables in Category `Jump` as Anim Sequence object references. Bind each node's `Sequence` property to the same-named variable via the Details binding menu. Use one player per phase, with the loop setting on the node. In the course class defaults, `ABP_Pistol` uses `MM_Pistol_Jump_*`, `ABP_Rifle` uses `MM_Rifle_Jump_*`, and `ABP_UnArmed` uses `MM_Unarmed_Jump_*`. The shown child root motion mode is `Root Motion from Montages Only`. The Character Movement component continues to drive the jump trajectory.

| State | `ALI_Lyra` function | Anim Sequence field | Sequence suffix |
|---|---|---|---|
| `JumpStart` | `JumpStartLayer` | `JumpStart` | `Start` |
| `JumpStartLoop` | `JumpStartLoopLayer` | `JumpStartLoop` | `Start_Loop` |
| `JumpApex` | `JumpApexLayer` | `JumpApex` | `Apex` |
| `JumpFallLoop` | `JumpFallLoopLayer` | `JumpFallLoop` | `Fall_Loop` |
| `JumpfallLand` | `JumpFallLandLayer` | `JumpFallLand` | `Fall_Land` |

```yaml
graph: "${ABP_ASSET}.LocomotionSM.JumpStart"
purpose: "Return the active layer class pose for JumpStart."
evidence: frame_verified
nodes:
  N1: {"type":"Linked Anim Layer","interface":"ALI_Lyra","layer":"JumpStartLayer","inputs":[]}
  N2: {type: "Output Animation Pose"}
exec: []
data:
  - "N1.Pose -> N2.Result"
notes: []
```

```yaml
graph: "${ABP_ASSET}.LocomotionSM.JumpStartLoop"
purpose: "Return the active layer class pose for JumpStartLoop."
evidence: frame_verified
nodes:
  N1: {"type":"Linked Anim Layer","interface":"ALI_Lyra","layer":"JumpStartLoopLayer","inputs":[]}
  N2: {type: "Output Animation Pose"}
exec: []
data:
  - "N1.Pose -> N2.Result"
notes: []
```

```yaml
graph: "${ABP_ASSET}.LocomotionSM.JumpFallLoop"
purpose: "Return the active layer class pose for JumpFallLoop."
evidence: frame_verified
nodes:
  N1: {"type":"Linked Anim Layer","interface":"ALI_Lyra","layer":"JumpFallLoopLayer","inputs":[]}
  N2: {type: "Output Animation Pose"}
exec: []
data:
  - "N1.Pose -> N2.Result"
notes: []
```

```yaml
graph: "${ABP_ASSET}.LocomotionSM.JumpfallLand"
purpose: "Return the active layer class pose for JumpfallLand."
evidence: frame_verified
nodes:
  N1: {"type":"Linked Anim Layer","interface":"ALI_Lyra","layer":"JumpFallLandLayer","inputs":[]}
  N2: {type: "Output Animation Pose"}
exec: []
data:
  - "N1.Pose -> N2.Result"
notes: []
```

```yaml
graph: "${LAYER_PARENT}.JumpStartLayer"
purpose: "Play the active stance sequence for JumpStart."
evidence: frame_verified
nodes:
  N1: {"type":"Sequence Player","bindings":{"Sequence":"JumpStart"},"inputs":{"Loop Animation":false}}
  N2: {type: "Output Pose"}
exec: []
data:
  - "N1.Pose -> N2.Result"
notes: []
```

```yaml
graph: "${LAYER_PARENT}.JumpStartLoopLayer"
purpose: "Play the active stance sequence for JumpStartLoop."
evidence: frame_verified
nodes:
  N1: {"type":"Sequence Player","bindings":{"Sequence":"JumpStartLoop"},"inputs":{"Loop Animation":true}}
  N2: {type: "Output Pose"}
exec: []
data:
  - "N1.Pose -> N2.Result"
notes: []
```

```yaml
graph: "${LAYER_PARENT}.JumpApexLayer"
purpose: "Play the active stance sequence for JumpApex."
evidence: frame_verified
nodes:
  N1: {"type":"Sequence Player","bindings":{"Sequence":"JumpApex"},"inputs":{"Loop Animation":false}}
  N2: {type: "Output Pose"}
exec: []
data:
  - "N1.Pose -> N2.Result"
notes: []
```

```yaml
graph: "${LAYER_PARENT}.JumpFallLoopLayer"
purpose: "Play the active stance sequence for JumpFallLoop."
evidence: frame_verified
nodes:
  N1: {"type":"Sequence Player","bindings":{"Sequence":"JumpFallLoop"},"inputs":{"Loop Animation":true}}
  N2: {type: "Output Pose"}
exec: []
data:
  - "N1.Pose -> N2.Result"
notes:
  - "Visible Details also show Play Rate Basis 1.0, Play Rate 1.0, Start Position 0.0 and Method Do Not Sync."
```

```yaml
graph: "${LAYER_PARENT}.JumpFallLandLayer"
purpose: "Evaluate the selected stance landing clip at externally driven time."
evidence: frame_verified
nodes:
  N1: {"type":"Sequence Evaluator","bindings":{"Sequence":"JumpFallLand","On Become Relevant":"Setup Jump Fall Land Anim","On Update":"Update Jump Fall Land Anim"},"inputs":{"Explicit Time":0,"Should Loop":false,"Teleport to Explicit Time":false,"Start Position":0,"Reinitialization Behavior":"Explicit Time","Method":"Do Not Sync"}}
  N2: {type: "Output Pose"}
exec: []
data:
  - "N1.Pose -> N2.Result"
notes:
  - "Explicit Time has Dynamic Value enabled and Expose As Pin disabled. On Initial Update is unbound."
```

### Ground trace and interface handoff

[HOOK:LandingGroundDistance] The character owns sampling and the host owns the published animation float.

In `BPI_AnimationBlueprintInteraface`, add `RecieveGroundDistance` with input `IncomingGroundDistance` (Float) and zero outputs. The interface and function preserve the course spellings. Add `GroundDistance` (Float, Category `Jump`) on the primary Anim Instance. The trace executes on every Character Tick. Publish a distance in centimeters on a hit. On a miss the course graph makes no call, so the stored value can persist. The sphere sweep starts at capsule-bottom height and ends at actor-origin Z minus 1000 cm. Its distance can reach zero on initial overlap.

```yaml
graph: "${CHAR_BP}.EventGraph.GroundDistance"
purpose: "Sample ground clearance and send the hit distance to the primary animation instance."
evidence: frame_verified
nodes:
  N1: {type: "Event Tick"}
  N2: {"type":"Get Actor Location","inputs":{"Target":"self"},"pure":true}
  N3: {"type":"Get Capsule Component","pure":true}
  N4: {"type":"Get Capsule Half Height","pure":true}
  N5: {"type":"Make Vector","inputs":{"X":0,"Y":0}}
  N6: {type: "Subtract (Vector)"}
  N7: {"type":"Get Actor Location","inputs":{"Target":"self"},"pure":true}
  N8: {"type":"Subtract (Vector)","inputs":{"B":{"X":0,"Y":0,"Z":1000}}}
  N9: {"type":"Sphere Trace By Channel","inputs":{"Radius":5,"Trace Channel":"Visibility","Trace Complex":false,"Actors to Ignore":[],"Draw Debug Type":"For One Frame","Ignore Self":true}}
  N10: {type: "Branch"}
  N11: {type: "Break Hit Result"}
  N12: {"type":"Get Mesh","pure":true}
  N13: {"type":"Get Anim Instance","pure":true}
  N14: {"type":"Recieve Ground Distance (Message)","interface":"BPI_AnimationBlueprintInteraface"}
exec:
  - "N1.Then -> N9.Execute"
  - "N9.Then -> N10.Execute"
  - "N10.True -> N14.Execute"
data:
  - "N2.Return Value -> N6.A"
  - "N3.Capsule Component -> N4.Target"
  - "N4.Capsule Half Height -> N5.Z"
  - "N5.Return Value -> N6.B"
  - "N6.Return Value -> N9.Start"
  - "N7.Return Value -> N8.A"
  - "N8.Return Value -> N9.End"
  - "N9.Return Value -> N10.Condition"
  - "N9.Out Hit -> N11.Hit"
  - "N11.Distance -> N14.Incoming Ground Distance"
  - "N12.Mesh -> N13.Target"
  - "N13.Return Value -> N14.Target"
notes:
  - "[COURSE_LITERAL] Branch False is unwired. For One Frame was set in ep165 and trace debug is visible in ep169. The ep165 Print String was replaced by the interface call."
```


```yaml
graph: "${ABP_ASSET}.EventGraph.RecieveGroundDistance"
purpose: "Store the clearance for transitions and the linked evaluator."
evidence: frame_verified
nodes:
  N1: {"type":"Event Recieve Ground Distance","outputs":["Incoming Ground Distance"]}
  N2: {"type":"Set Ground Distance","variable":"GroundDistance"}
exec:
  - "N1.Then -> N2.Execute"
data:
  - "N1.Incoming Ground Distance -> N2.Ground Distance"
notes: []
```


### Evaluator functions

Bind the following functions to the single `Sequence Evaluator`. Both receive `Context` (Anim Update Context) and `Node` (Anim Node Reference) inputs. The conversion result and setter return reference are unwired. Supply the positive physical hit distance directly to the node as shown in **ep169 03:51**.

```yaml
graph: "${LAYER_PARENT}.Setup Jump Fall Land Anim"
purpose: "Reset the evaluator when its pose becomes relevant."
evidence: frame_verified
nodes:
  N1: {"type":"Function Entry","outputs":["Context","Node"]}
  N2: {"type":"Convert to Sequence Evaluator","pure":true}
  N3: {"type":"Set Explicit Time","inputs":{"Time":0}}
  N4: {type: "Return Node"}
exec:
  - "N1.Then -> N3.Execute"
  - "N3.Then -> N4.Execute"
data:
  - "N1.Node -> N2.Node"
  - "N2.Sequence Evaluator -> N3.Sequence Evaluator"
notes:
  - "On Become Relevant. Context is unused."
```


```yaml
graph: "${LAYER_PARENT}.Update Jump Fall Land Anim"
purpose: "Resolve the landing playhead from the distance curve each update."
evidence: frame_verified
nodes:
  N1: {"type":"Function Entry","outputs":["Context","Node"]}
  N2: {"type":"Convert to Sequence Evaluator","pure":true}
  N3: {"type":"Property Access","path":"GetABPBase.GroundDistance","pure":true}
  N4: {"type":"Distance Match to Target","inputs":{"Distance Curve Name":"Distance"}}
  N5: {type: "Return Node"}
exec:
  - "N1.Then -> N4.Execute"
  - "N4.Then -> N5.Execute"
data:
  - "N1.Node -> N2.Node"
  - "N2.Sequence Evaluator -> N4.Sequence Evaluator"
  - "N3.Value -> N4.Distance to Target"
notes:
  - "On Update. Thread Safe. Context is unused. The course wires Ground Distance directly to Distance to Target."
```


### Landing Distance curves

1. Select all three `MM_*_Jump_Fall_Land` clips. Add and apply `DistanceCurveModifier` with `Sample Rate = 30`, `Curve Name = Distance`, `Stop Speed Threshold = 5.0`, `Axis = Z`, `Stop at End = false`, and `Reapply Post Owner Change = false` (**ep169 01:22**, `frame_verified`).
2. For each clip separately, copy the generated final key value. Disable the time and value snapping toggles. Select the whole curve and use the multi-key transform tool. Enter the negative copied maximum as Lower Bound and 0 as Upper Bound. Read the final key and set it directly to 0 if necessary. The intended programmatic transform is `D_final(t) = D_generated(t) - D_generated(t_end)` for a curve generated from zero (`evidence: inferred`, equal span and shifted bounds). Preserve sampling times and the measured root-travel shape. Reapplying the modifier regenerates the unsigned curve, so repeat the offset after regeneration.
3. Pistol's generated final key is `(0.333333 s, 130.107407 cm)`. Rifle's is `(0.4 s, 203.441605 cm)`. The Unarmed edit uses `203.441605` as its magnitude and reaches approximately zero at `0.4 s`. The Pistol remapped first-key tooltip briefly shows `(0.001 s, -129.629 cm)`. Pistol's corrected first key reads `(0.0 s, -130.107407 cm)`. Its corrected end is `(0.333333 s, 0.0 cm)`. The Unarmed last-key readout at 03:31 shows `-0.000002 cm`. Exact intermediate and post-save sample arrays are `unobserved`. Regenerate the per-clip samples from root travel and verify the contact pose at zero.
4. For replacement clips, compare initial matching pose at the course's 200 cm threshold with the descent pose. Pistol's curve span is smaller than that threshold. Fit clip travel or threshold against actual contact when substituting assets.

### Exit airborne locomotion

Evidence `frame_verified`, 170 00:38-04:43 and 172 01:49-03:24. Add `EndInAir` as a conduit. Create non-global `CycleAlias` for `Cycle`, `IdleAlias` for `Idle`, and `JumpInteruptSources` for `JumpStart`, `JumpApex`, `JumpStartLoop`, and `JumpFallLoop` only. The single r in `Interupt` is the editor spelling. Existing `JumpSelector` is a separate upstream conduit.

| From | To | Priority Order | Duration (s) | Blend Logic | Mode | Automatic Rule | Rule Graph |
| --- | --- | --- | --- | --- | --- | --- | --- |
| JumpfallLand | EndInAir | unobserved | unobserved | unobserved | unobserved | off by explicit rule | Grounded |
| JumpInteruptSources | EndInAir | unobserved | unobserved | unobserved | unobserved | off by explicit rule | Grounded |
| EndInAir | CycleAlias | 1 | 0.2 | Standard Blend | Hermite-Cubic InOut | false | Moving |
| EndInAir | IdleAlias | 2 | 0.2 | Standard Blend | Hermite-Cubic InOut | false | Stationary |

The outlet transitions have `Bidirectional=false`, automatic trigger time `-1.0`, sync marker validity group `None`, custom curve `None` and profile `None`. For unobserved inbound metadata, keep the created transition settings and read them back in Details. Verify that the compiled conduit takes the ground exit when `IsOnAir` clears, including early contact from the alias. When both outlet predicates pass, `CycleAlias` wins by ascending priority order.

```yaml
graph: "${ABP_ASSET}.AnimGraph.LocomotionSM.EndInAir"
purpose: Allow entry to the conduit after an incoming rule passes.
evidence: frame_verified
nodes:
  N1: {type: Result, inputs: {Can Enter Transition: true}}
exec: []
data: []
```

```yaml
graph: "${ABP_ASSET}.AnimGraph.LocomotionSM"
section: Grounded
purpose: Implement identical rules on JumpfallLand to EndInAir and JumpInteruptSources to EndInAir.
evidence: frame_verified
nodes:
  N1: {type: Get IsOnAir, outputs: [Is on Air]}
  N2: {type: NOT}
  N3: {type: Result}
exec: []
data:
  - N1.Is on Air -> N2.A
  - N2.Return Value -> N3.Can Enter Transition
```

```yaml
graph: "${ABP_ASSET}.AnimGraph.LocomotionSM.EndInAir to CycleAlias"
section: Moving
purpose: Return to the grounded cycle while the character has planar speed.
evidence: frame_verified
nodes:
  N1: {type: Get CharacterVelocity2D, outputs: [Character Velocity 2D]}
  N2: {type: Vector Length XY}
  N3: {type: Greater (Float), inputs: {B: 0.0}}
  N4: {type: Result}
exec: []
data:
  - N1.Character Velocity 2D -> N2.A
  - N2.Return Value -> N3.A
  - N3.Return Value -> N4.Can Enter Transition
```

```yaml
graph: "${ABP_ASSET}.AnimGraph.LocomotionSM.EndInAir to IdleAlias"
section: Stationary
purpose: Return to grounded idle at near-zero planar speed.
evidence: frame_verified
nodes:
  N1: {type: Get CharacterVelocity2D, outputs: [Character Velocity 2D]}
  N2: {type: Vector Length XY}
  N3: {type: Nearly Equal (Float), inputs: {B: 0.0, Error Tolerance: 0.000001}}
  N4: {type: Result}
exec: []
data:
  - N1.Character Velocity 2D -> N2.A
  - N2.Return Value -> N3.A
  - N3.Return Value -> N4.Can Enter Transition
```

### Prepare additive clips and link the recovery layer

Evidence `frame_verified`, 171 00:40-02:22, 173 00:44-02:34, 175 01:11-02:30. On all three recovery sequences set `Additive Anim Type=Local Space`, `Base Pose Type=Selected animation frame`, `Ref Frame Index=0`. The three sequences show `EnableRootMotion=true`, `Root Motion Root Lock=Ref Pose`, `Force Root Lock=true`, and `Use Normalized Root Motion Scale=true`.

| Pose variant | Recovery sequence | Base Pose Animation |
| --- | --- | --- |
| Unarmed | MM_Unarmed_Jump_RecoveryAdditive | MM_Unarmed_Idle_Ready |
| Pistol | MM_Pistol_Jump_RecoveryAdditive | MM_Pistol_Idle_ADS |
| Rifle | MM_Rifle_Jump_RecoveryAdditive | MM_Rifle_Idle_ADS |

[HOOK:LandingRecoveryAdditive] Add `JumpFallLandRecoveryAdditive` to `ALI_Lyra`. It takes no input pose. Implement in `ABP_Layers` and bind a class-default `Anim Sequence` property displayed as `Jump Fall Land Additive Recovery` in category `Jump`. Populate that property with the corresponding recovery clip in `ABP_UnArmed`, `ABP_Pistol`, and `ABP_Rifle`. Insert the linked layer and additive blend in the base graph before inertialization and root-yaw rotation.

```yaml
graph: "${ABP_ASSET}.AnimGraph"
section: LandingRecovery
purpose: Apply linked local-space recovery to the locomotion pose.
evidence: frame_verified
nodes:
  N1: {type: State Machine, name: LocomotionSM, existing: true}
  N2: {type: Linked Anim Layer, interface: ALI_Lyra, layer: JumpFallLandRecoveryAdditive, details: {Instance Class: None, Receive Notifies from Linked Instances: false, Propagate Notifies to Linked Instances: false, Tag: None}}
  N3: {type: Apply Additive, inputs: {Alpha: 1.0}}
  N4: {type: Inertialization, existing: true}
  N5: {type: Rotate Root Bone, existing: true, inputs: {Pitch: 0.0, Mesh To Component: {X: 0.0, Y: 0.0, Z: 0.0}}}
  N6: {type: Get Root Yaw Offset, existing: true}
  N7: {type: Output Pose, existing: true}
exec: []
data:
  - N1.Pose -> N3.Base
  - N2.Pose -> N3.Additive
  - N3.Pose -> N4.Source
  - N4.Pose -> N5.Base Pose
  - N6.Root Yaw Offset -> N5.Yaw
  - N5.Pose -> N7.Result
notes:
  - "[COURSE_LITERAL] Unlabeled pose pins use Pose."
```

```yaml
graph: "${LAYER_PARENT}.JumpFallLandRecoveryAdditive"
purpose: Emit the additive state machine pose.
evidence: frame_verified
nodes:
  N1: {type: State Machine, name: JumpLandRecoverySM, details: {Max Transitions Per Frame: 1, Max Transitions Requests: 32, Skip First Update Transition: true, Reinitialize on Becoming Relevant: true, Create Notify Meta Data: true, Allow Conduit Entry States: false}}
  N2: {type: Output Pose}
exec: []
data:
  - N1.Pose -> N2.Result
```

### Recovery state machine

Evidence `frame_verified`, 173 02:16-02:38, 174 00:29-04:09, 175 00:07-01:37. Entry is `Default`. The `Default` and `OnAir` state pose graphs each contain only the `Output Animation Pose` with unconnected `Result`. The active pose graph for `JumpFallLandRecovery` follows the timers below.

| From | To | Priority Order | Duration (s) | Blend Logic | Mode | Automatic Rule | Rule Graph |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Default | OnAir | unobserved | unobserved | unobserved | unobserved | false | Airborne |
| OnAir | JumpFallLandRecovery | unobserved | unobserved | unobserved | unobserved | false | Landed |
| JumpFallLandRecovery | Default | 1 | 0.2 | Standard Blend | Hermite-Cubic InOut | false | Airborne |
| JumpFallLandRecovery | Default | 2 | 0.2 | Standard Blend | Hermite-Cubic InOut | true | Automatic based on sequence player |

For the automatic edge, use the transition checkbox with Automatic Rule Trigger Time -1.0 and the sequence player's remaining duration. For unobserved duration and mode retain the editor-created transition values and read back from each edge. Verify a new jump wins when both return edges are eligible. One transition per frame means the interrupt first returns to `Default`, then proceeds to `OnAir` on a subsequent evaluation.

```yaml
graph: "${LAYER_PARENT}.JumpLandRecoverySM"
section: Default and OnAir pose graphs
purpose: Emit the empty state output in each of the two states outside recovery.
evidence: frame_verified
nodes:
  N1: {type: Output Animation Pose}
exec: []
data: []
```

```yaml
graph: "${LAYER_PARENT}.JumpLandRecoverySM"
section: Airborne
purpose: Enter OnAir from Default or interrupt an in-progress recovery to Default.
evidence: frame_verified
nodes:
  N1: {type: Property Access, binding: GetABPBase.Is on Air}
  N2: {type: Result}
exec: []
data:
  - N1.Value -> N2.Can Enter Transition
```

```yaml
graph: "${LAYER_PARENT}.JumpLandRecoverySM.OnAir to JumpFallLandRecovery"
section: Landed
purpose: Trigger the one-shot on the airborne-to-grounded edge.
evidence: frame_verified
nodes:
  N1: {type: Property Access, binding: GetABPBase.Is on Air}
  N2: {type: NOT}
  N3: {type: Result}
exec: []
data:
  - N1.Value -> N2.A
  - N2.Return Value -> N3.Can Enter Transition
```

### Fall timer and recovery weight

Evidence `frame_verified`, 176 00:54-05:15, 177 01:03-01:35 and 02:33-03:48. Add `TimeFalling` (Float, category `Jump`, initialized to 0.0) on the base AnimBP. The ground interval retains the previous fall sample for the one-shot. Within `Get Character States`, run the new logic after the established character-state updates. [HOOK:AirborneState] Then 2 computes both signed flags before Then 3 consumes them. Episode 177 resets TimeFalling on JumpApex relevance. Keep the grounded sample for recovery.

```yaml
graph: "${ABP_ASSET}.Blueprint Thread Safe Update Animation"
section: ForwardDeltaTime
purpose: Feed animation delta seconds into the existing character state update.
evidence: frame_verified
nodes:
  N1: {type: Get Delta Time, source: function input}
  N2: {type: Update Orientation Data, existing: true, inputs: {Target: self}}
  N3: {type: Get Character States, existing: true, inputs: {Target: self}}
  N4: {type: Update Root Yaw Offset, existing: true, inputs: {Target: self}}
exec:
  - N2.Then -> N3.Execute
  - N3.Then -> N4.Execute
data:
  - N1.Delta Time -> N3.Delta Time
  - N1.Delta Time -> N4.Delta Time
```

```yaml
graph: "${ABP_ASSET}.Get Character States"
section: AccumulateTimeFalling
purpose: Accumulate downward airtime and retain the sample after landing.
evidence: frame_verified
nodes:
  N1: {type: Function Entry, name: Get Character States, outputs: [Delta Time]}
  N2: {type: Sequence, existing: true}
  N3: {type: Branch}
  N4: {type: Get IsFalling, outputs: [Is Falling]}
  N5: {type: Get TimeFalling, outputs: [Time Falling]}
  N6: {type: Get Delta Time, source: function input}
  N7: {type: Add, display: "+"}
  N8: {type: Set TimeFalling}
  N9: {type: Branch}
  N10: {type: Get IsJumping, outputs: [Is Jumping]}
  N11: {type: Set TimeFalling, inputs: {Time Falling: 0.0}}
exec:
  - N1.Then -> N2.Execute
  - N2.Then 3 -> N3.Execute
  - N3.True -> N8.Execute
  - N3.False -> N9.Execute
  - N9.True -> N11.Execute
data:
  - N4.Is Falling -> N3.Condition
  - N5.Time Falling -> N7.A
  - N6.Delta Time -> N7.B
  - N7.Return Value -> N8.Time Falling
  - N10.Is Jumping -> N9.Condition
notes:
  - "Delta Time is a Float function input. The Get node resolves to that input."
  - "The previous Sequence outputs Then 0 through Then 2 keep their inherited targets."
```

On `LocomotionSM.JumpApex`, bind `Setup Jump Apex Pose` to `On Become Relevant` on the output pose. This callback also handles the step-off path through the apex state. Its context and node inputs are unused.

```yaml
graph: "${ABP_ASSET}.AnimGraph.LocomotionSM.JumpApex"
purpose: Retain the apex layer pose and bind the timer reset.
evidence: frame_verified
nodes:
  N1: {type: Linked Anim Layer, interface: ALI_Lyra, layer: JumpApexLayer, existing: true}
  N2: {type: Output Animation Pose, existing: true, details: {On Become Relevant: Setup Jump Apex Pose}}
exec: []
data:
  - N1.Pose -> N2.Result
```

```yaml
graph: "${ABP_ASSET}.Setup Jump Apex Pose"
purpose: Reset once when the apex output pose becomes relevant.
evidence: frame_verified
nodes:
  N1: {type: Function Entry, outputs: [Context, Node], details: {Thread Safe: true}}
  N2: {type: Set TimeFalling, inputs: {Time Falling: 0.0}}
  N3: {type: Return Node}
exec:
  - N1.Then -> N2.Execute
  - N2.Then -> N3.Execute
data: []
```

```yaml
graph: "${LAYER_PARENT}.JumpLandRecoverySM.JumpFallLandRecovery"
purpose: Weight the bound one-shot local-space clip by the latest fall time.
evidence: frame_verified
nodes:
  N1: {type: Additive Identity Pose}
  N2: {type: Sequence Player, bindings: {Sequence: Jump Fall Land Additive Recovery}, details: {Loop Animation: false, Start from Matching Pose: false, Play Rate Basis: 1.0, Play Rate: 1.0, Start Position: 0.0, Method: Do Not Sync, Group Name: None, Group Role: Can be Leader}}
  N3: {type: Property Access, binding: GetABPBase.Time Falling, call_site: Pre-Event Graph}
  N4: {type: Multiply, display: "*", inputs: {B: 0.6}}
  N5: {type: Clamp (Float), inputs: {Min: 0.0, Max: 1.0}}
  N6: {type: Blend}
  N7: {type: Output Animation Pose}
exec: []
data:
  - N1.Pose -> N6.A
  - N2.Pose -> N6.B
  - N3.Value -> N4.A
  - N4.Return Value -> N5.Value
  - N5.Return Value -> N6.Alpha
  - N6.Pose -> N7.Result
```

### Fall timer diagnostics

Append boolean `Show Jump Data` to the existing debug-options struct (asset shown as `S_DebugOptions` in the break node). Gate an additional branch in `ABP_Base.Debug` on the struct member. Enable the flag in the tested debug options. The ABP_Base variable default shown has ShowJumpData checked and ShowLocomotionData, ShowGateData, DistanceMatching and ShowRootYawOffset unchecked. The visible output label is `Time Falling`. The final blue tint is visible. The committed RGBA is `unobserved`. Use a readable blue with the existing debug print function if no saved asset is available.

```yaml
graph: "${ABP_ASSET}.Debug"
section: ShowFallTime
purpose: Print fall duration for enabled jump debugging.
evidence: frame_verified
nodes:
  N1: {type: Sequence, existing: true}
  N2: {type: Get Debug Options}
  N3: {type: Break S_DebugOptions}
  N4: {type: Branch}
  N5: {type: Debug Print Float, existing: true, inputs: {Target: self, Name: Time Falling, Text Color: unobserved}}
  N6: {type: Get TimeFalling, outputs: [Time Falling]}
exec:
  - N1.Then 4 -> N4.Execute
  - N4.True -> N5.Execute
data:
  - N2.Debug Options -> N3.S Debug Options
  - N3.Show Jump Data -> N4.Condition
  - N6.Time Falling -> N5.Value
notes:
  - "Read the new last Sequence output in editor if the inherited graph has been extended."
```

### Generate animation sync markers

Evidence `frame_verified`, 179 00:33-03:52 and 180 00:16-04:48. Apply `SyncMarkerAnimModifier` to the selected locomotion sequences. Target pistol `Cycle`, `Pivot`, `Start`, `Stop` (each Jog and Walk × Bwd, Fwd, Left, Right) and the sixteen directional crouch locomotion clips. Exclude crouch Entry, Exit, Idle and TurnLeft/TurnRight. The course calls for the corresponding batches for Rifle and Unarmed. Their batch authoring occurs off camera. Exact members are derived from the matching archive sets and should be read back before relying on their markers. The archive inventories and per-asset evidence are in `assets.json`.

1. Filter Content Browser to `Animation Sequence`. Select the applicable clips and use `Asset Actions > Edit Selection in Property Matrix`.
2. Select all matrix rows. Under `RootMotion` clear `Force Root Lock`. Save.
3. In Content Browser keep the same selection. Use `Animation Modifier(s) > Add Animation Modifier(s)`, add `SyncMarkerAnimModifier` and apply. Save the sequences.
4. Re-enable `Force Root Lock` for the same batch in the Property Matrix and save. For the Stop batch the on-screen Enable callout points to Force Root Lock while the box is visibly unchecked. The committed toggle is `unobserved`. Confirm it against the saved sequences and restore the original root-lock setting after generation.
5. In a sequence inspect `Notifies > FootSyncMarkers` for alternating `L` and `R` sync markers. Generate timings per clip with the modifier. For retargeted clips verify the markers against matching left and right foot phases. The per-asset serialized marker times are `unobserved` and vary by source clip. Read them in the animation timeline or through animation asset readback.

| Modifier setting | Profile value | Course mannequin readback |
| --- | --- | --- |
| Root Bone Name | `${BONE_ROOT}` | root |
| Left Foot Notify Track Name | FootSyncMarkers | FootSyncMarkers |
| Right Foot Notify Track Name | FootSyncMarkers | FootSyncMarkers |
| Left Foot Bone Name | `${BONE_BALL_L}` | ball_l |
| Right Foot Bone Name | `${BONE_BALL_R}` | ball_r |
| Foot Sync Marker Trajectory Reference Bone Name | `${BONE_ROOT}` | root |
| Left Foot Marker Name | L | L |
| Right Foot Marker Name | R | R |

### Assign locomotion sync roles

Evidence `frame_verified`, 181 00:37-03:06. Apply these settings to the existing `ABP_Layers` nodes. Use existing data bindings, Lean blend, pivot warping, and distance matching callbacks. An evaluator's `Sequence` and `Explicit Time` are dynamic, with displayed unbound defaults `None` and `0.0`. `Start Position=0.0`, `Should Loop=false`, and `Teleport to Explicit Time=false` are visible.

| Layer or state | Existing node | Group Name | Method | Group Role | Existing callbacks |
| --- | --- | --- | --- | --- | --- |
| CycleLayer | Sequence Player | Locomotion | Sync Group | Always Follower | On Update = Cycle On Update |
| StopLayer | Sequence Evaluator | Locomotion | Sync Group | Can be Leader | On Become Relevant = SetUpStopAnims, On Update = UpdateStopAnims |
| StartLayer | Sequence Evaluator | Locomotion | Sync Group | Can be Leader | On Become Relevant = SetupStartAnims, On Update = UpdateStartAnims |
| PivotLayer.PivotSM.A | Sequence Evaluator | Locomotion | Sync Group | Always Leader | On Become Relevant = SetupPivotAnims, On Update = UpdatePivotAnims |
| PivotLayer.PivotSM.B | Sequence Evaluator | Locomotion | Sync Group | Always Leader | On Become Relevant = SetupPivotAnims, On Update = UpdatePivotAnims |

Synchronize asset players within the reused linked layer class. `ABP_Base.AnimGraph` ends at the normal `Rotate Root Bone -> Output Pose` chain. There is no demo Walk/Jog player branch in the unit-end graph.

### Tune grounded transitions

Evidence `frame_verified`, 182 00:16-02:51. Patch only the listed edges in `ABP_Base.AnimGraph.LocomotionSM`. All listed edges show the automatic sequence rule unchecked. The `Stop` shared rule is `NOT IsAccelerating`. Use the `FastFeet` time profile on the bound skeleton. Its per-bone settings are `unobserved` in this unit. Resolve from the bound skeleton or fit the corresponding foot-chain blend times in the replacement skeleton and verify foot contact across the listed edges.

| From | To | Duration (s) | Blend Logic | Mode | Blend Profile | Rule |
| --- | --- | --- | --- | --- | --- | --- |
| Idle | Start | 0.15 | Inertialization (inherited) | Hermite-Cubic InOut | FastFeet | shared Start (IsAccelerating) |
| Start | Stop | 0.15 | Standard Blend | Hermite-Cubic InOut | None | shared Stop |
| Stop | Start | 0.15 | Standard Blend | Hermite-Cubic InOut | None | shared Start (IsAccelerating) |
| Cycle | Stop | 0.25 | inherited | Hermite-Cubic InOut | FastFeet | shared Stop |
| Pivot | Cycle | 0.2 | Inertialization | Hermite-Cubic InOut | None | existing priority-1 edge, ABS(dot(Normal(CharacterVelocity2D, 0.000100), Normal(PivotAcceleration2D, 0.000100))) < 0.900000 |
| Pivot | Stop | 0.25 | Standard Blend | Hermite-Cubic InOut | FastFeet | shared Stop |

Keep the other parallel `Pivot -> Cycle` edge and the existing `PivotAlias -> Pivot`, `Stop -> Idle`, and jump rules. The exact preset of unexpanded inherited fields comes from the corresponding upstream edge.

## VERIFY

- [A] Read back the action triggers, Space Bar mapping, and Character Movement overrides. Confirm the two automatic sequence rules, five alias members and both literal-true conduit-related result pins.
- [A] With Movement Mode `Falling` and vertical velocity exactly zero, both signed flags are false. Confirm `TimeToJumpApex` resets to zero on the false branch. Verify strict comparisons against `0.4` and `200.0`.
- [A] Check all archive members against the asset catalog and read back the five sequence bindings and class defaults. Read back the three generated `Distance` curves. Confirm they increase through the approach interval and finish approximately at zero.
- [M] Press and release Space in PIE. Observe `JumpStart`, `JumpStartLoop`, `JumpApex`, `JumpFallLoop` and `JumpfallLand`. Walk off a high ledge and confirm the entry at `JumpApex`. Inspect the trace distance and evaluator time on approach to contact. Repeat with the available stance presets.

- [A] Inspect the three non-global alias memberships and both outlet graph predicates. Confirm the two priorities are 1 and 2 in the order listed.
- [M] Jump in place, jump while moving, and jump onto a higher platform. Confirm stationary and moving landings route to `Idle` and `Cycle`, and early contact can exit from the interrupt source states.
- [A] Inspect the linked interface signature, recovery player clip binding for each variant, `Max Transitions Per Frame=1`, both recovery return edges, and `Clamp (Float)` bounds.
- [M] Jump twice, step off a ledge after landing, and take a long drop. Confirm the ledge fall starts at zero, the recovery player completes or is interrupted on a new jump, and its weight stays in [0, 1].
- [A] Inspect clip modifier tracks for consistent `L` and `R` names, confirm final root-lock settings and the five named sync-group memberships, then compile base and layer blueprints.
- [M] Test start/cycle/stop and pivot/stop on all supported pose variants and repeat in crouch. Inspect foot phase through blends and check that the output still drives the root-yaw pose.


- [A] Given a retained nonzero TimeFalling sample, enter JumpApex from a walk-off and assert a zero write on relevance, then accumulation only in Falling with negative Z. Check the next landing retains the new fall time. Assert recovery alpha = Clamp(TimeFalling * 0.6, 0, 1).
