# CORE02 Link pose classes and apply gait rows

## META

```yaml
spec: UE5-SPEC/2.0
id: CORE02
required: true
domain: anim_layers_gates_and_datatables
source_episodes: [9, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 84, 213, 214, 215, 216, 217, 218, 219, 220]
target_engine: "UE 5.4+"
profile_mode: parameterized
```

## REQUIRES

- CORE01 supplies the profile-bound Character, mesh, ABP, `E_Guns`, input actions, BPI and the registration, animation update and pose anchors. Use `cmp.character`, `bpi.animation` and `imc.als` from the contracts.

## PROVIDES

- `ALI_Lyra`, `ABP_Layers`, three linked children, `GetABPBase`, `IdleLayer` and `CycleLayer`, with the host's `LocomotionSM` and downstream Inertialization.
- `E_Gate`, `S_GateSetting`, `DT_GunGates`, `UpdateGate`, `SetGateSettings`, and the `Aim` timeline.
- BPI `Recieve Current Gate` stages `IncomingGate`. `GetCharacterStates` publishes `CurrentGate`, `LastFrameGate` and `IsGateChanged` once per animation update.

## ASSETS_USED

- `core.bp.character`
- `core.abp.base`
- `core.bpi.animation`
- `core.ia.switch_profile`
- `core.ia.aim`
- `core.enum.guns`
- `core.imc.als`
- `core.ali.lyra`
- `core.abp.layers`
- `core.abp.unarmed`
- `core.abp.pistol`
- `core.abp.rifle`
- `core.enum.gate`
- `core.struct.gate_settings`
- `core.dt.gun_gates`
- `core.anim.unarmed_idle_ready`
- `core.anim.pistol_idle_ads`
- `core.anim.rifle_idle_ads`

## SPEC

### Define gait, messages and table

Create `/Game/ALS/Enums/E_Gate` with `Walking`, `Jogging` and `Crouching` in that order. Create `/Game/ALS/Struct/S_GateSetting` with the six typed fields shown in the table below in column order. Create Character `CurrentGate: E_Gate` and the public function `UpdateGate(Gate: E_Gate)` with no outputs. Create BPI `Recieve Current Gate` (one `Gate: E_Gate` input, no outputs). Add `IncomingGate`, `CurrentGate`, `LastFrameGate` (each `E_Gate`) and `IsGateChanged` (Boolean, false) to the host in category Gate. Use Walking for initial gait states, evidence `inferred` from the observed host Walking default and the matching initial table row. Use `[HOOK:GateSnapshot]` after `GetCharacterStates`.

```yaml
graph: "${ABP_ASSET}.EventGraph"
section: Recieve Current Gate
purpose: Stage the character's gait notification for the animation update.
evidence: frame_verified
nodes:
  N1: {type: Event Recieve Current Gate, outputs: [Gate]}
  N2: {type: Set Incoming Gate, variable: IncomingGate}
exec:
  - N1.Then -> N2.Execute
data:
  - N1.Gate -> N2.Incoming Gate
notes:
  - "084 01:19. Event title follows the course Blueprint spelling."
```

```yaml
graph: "${ABP_ASSET}.GetCharacterStates"
purpose: Latch previous and current gait in order and publish a one-update change flag.
evidence: frame_verified
details: {Thread Safe: true, Pure: false, Access Specifier: Public}
nodes:
  N1: {type: Function Entry}
  N2: {type: Get Current Gate, variable: CurrentGate}
  N3: {type: Set Last Frame Gate, variable: LastFrameGate}
  N4: {type: Get Incoming Gate, variable: IncomingGate}
  N5: {type: Set Current Gate, variable: CurrentGate}
  N6: {type: Get Current Gate, variable: CurrentGate}
  N7: {type: Get Last Frame Gate, variable: LastFrameGate}
  N8: {type: Not Equal (Enum)}
  N9: {type: Set Is Gate Changed, variable: IsGateChanged}
exec:
  - N1.Then -> N3.Execute
  - N3.Then -> N5.Execute
  - N5.Then -> N9.Execute
data:
  - N2.Current Gate -> N3.Last Frame Gate
  - N4.Incoming Gate -> N5.Current Gate
  - N6.Current Gate -> N8.A
  - N7.Last Frame Gate -> N8.B
  - N8.Return Value -> N9.Is Gate Changed
notes:
  - "[HOOK:GateSnapshot]"
  - "084 02:02-04:15. The function owns the CurrentGate assignment. The animation interface event owns IncomingGate."
```

Create `/Game/ALS/DataTables/DT_GunGates` using the existing `S_GateSetting` row structure. The table uses five Float fields and one Boolean. Keep the observed custom field spelling `UseSeperateBrakingFriction` and map it to the engine spelling `Use Separate Braking Friction`. Evidence 216 00:46-05:44.

| Row Name | MaxWalkSpeed | MaxAcceleration | BrakingDeceleration | BrakingFrictionFactor | BrakingFriction | UseSeperateBrakingFriction |
|---|---:|---:|---:|---:|---:|---|
| UnarmedWalk | 250 | 250 | 250 | 1 | 0 | true |
| UnarmedJog | 500 | 500 | 500 | 1 | 0 | true |
| UnarmedCrouch | 200 | 200 | 200 | 1 | 0 | true |
| PistolWalk | 250 | 250 | 250 | 1 | 0 | true |
| PistolJog | 500 | 500 | 500 | 1 | 0 | true |
| PistolCrouch | 200 | 200 | 200 | 1 | 0 | true |
| RifleWalk | 200 | 200 | 400 | 1 | 0 | true |
| RifleJog | 400 | 400 | 600 | 1 | 0 | true |
| RifleCrouch | 150 | 150 | 200 | 1 | 0 | true |

Create the local `SetGateSettings` macro. Its exposed input displays as `S Gate Setting` and is a struct reference. It takes one exec input and has no connected output tunnel. The six setters target the same Character Movement component. Evidence 217 01:51, 02:20, 02:59 and 218 00:12.

```yaml
graph: "${CHAR_BP}.SetGateSettings"
purpose: Apply all six movement tuning fields from a single gait row.
evidence: frame_verified
nodes:
  N1: {type: Inputs, outputs: [Then, S Gate Setting]}
  N2: {type: Sequence, outputs: [Then 0, Then 1, Then 2, Then 3, Then 4, Then 5]}
  N3: {type: Break S_GateSetting, pure: true}
  N4: {type: Get Character Movement, pure: true}
  N5: {type: Set Max Walk Speed}
  N6: {type: Set Max Acceleration}
  N7: {type: Set Braking Deceleration Walking}
  N8: {type: Set Braking Friction Factor}
  N9: {type: Set Braking Friction}
  N10: {type: Set Use Separate Braking Friction}
  N11: {type: Outputs}
exec:
  - N1.Then -> N2.Execute
  - N2.Then 0 -> N5.Execute
  - N2.Then 1 -> N6.Execute
  - N2.Then 2 -> N7.Execute
  - N2.Then 3 -> N8.Execute
  - N2.Then 4 -> N9.Execute
  - N2.Then 5 -> N10.Execute
data:
  - N1.S Gate Setting -> N3.S Gate Setting
  - N3.Max Walk Speed -> N5.Max Walk Speed
  - N3.Max Acceleration -> N6.Max Acceleration
  - N3.Braking Deceleration -> N7.Braking Deceleration Walking
  - N3.Braking Friction Factor -> N8.Braking Friction Factor
  - N3.Braking Friction -> N9.Braking Friction
  - N3.Use Seperate Braking Friction -> N10.Use Separate Braking Friction
  - N4.Character Movement -> N5.Target
  - N4.Character Movement -> N6.Target
  - N4.Character Movement -> N7.Target
  - N4.Character Movement -> N8.Target
  - N4.Character Movement -> N9.Target
  - N4.Character Movement -> N10.Target
notes:
  - "Equivalent component getters are represented once."
```

Connect the gait write and animation message to a `Switch on E_Gate` after the message. The selector is the stored `Current Gate`. Each gait output enters its own `Switch on E_Guns` reading `EquipedGun` as displayed in My Blueprint. Route the nine found rows as below. For all three crouch rows, write the same row's walk speed to `Max Walk Speed Crouched` before invoking the macro. Evidence 218 00:44-03:09 and 219 02:01-03:15.

```yaml
graph: "${CHAR_BP}.UpdateGate"
purpose: Publish the gait and apply the row for the active gait and animation profile.
evidence: frame_verified
nodes:
  N1: {type: Function Entry, outputs: [Gate]}
  N2: {type: Get Gate, scope: function input, pure: true}
  N3: {type: Set Current Gate}
  N4: {type: Get Mesh, pure: true}
  N5: {type: Get Anim Instance, pure: true}
  N6: {type: Recieve Current Gate, kind: Blueprint Interface Message}
  N7: {type: Get Current Gate, pure: true}
  N8: {type: Switch on E_Gate}
  N9: {type: Get Equiped Gun, pure: true}
  N10: {type: Switch on E_Guns}
  N11: {type: Switch on E_Guns}
  N12: {type: Switch on E_Guns}
  N13: {type: Get Data Table Row, inputs: {Data Table: DT_GunGates, Row Name: UnarmedWalk}}
  N14: {type: Get Data Table Row, inputs: {Data Table: DT_GunGates, Row Name: PistolWalk}}
  N15: {type: Get Data Table Row, inputs: {Data Table: DT_GunGates, Row Name: RifleWalk}}
  N16: {type: Get Data Table Row, inputs: {Data Table: DT_GunGates, Row Name: UnarmedJog}}
  N17: {type: Get Data Table Row, inputs: {Data Table: DT_GunGates, Row Name: PistolJog}}
  N18: {type: Get Data Table Row, inputs: {Data Table: DT_GunGates, Row Name: RifleJog}}
  N19: {type: Get Data Table Row, inputs: {Data Table: DT_GunGates, Row Name: UnarmedCrouch}}
  N20: {type: Get Data Table Row, inputs: {Data Table: DT_GunGates, Row Name: PistolCrouch}}
  N21: {type: Get Data Table Row, inputs: {Data Table: DT_GunGates, Row Name: RifleCrouch}}
  N22: {type: Set Gate Settings, kind: macro instance}
  N23: {type: Set Gate Settings, kind: macro instance}
  N24: {type: Set Gate Settings, kind: macro instance}
  N25: {type: Set Gate Settings, kind: macro instance}
  N26: {type: Set Gate Settings, kind: macro instance}
  N27: {type: Set Gate Settings, kind: macro instance}
  N28: {type: Set Gate Settings, kind: macro instance}
  N29: {type: Set Gate Settings, kind: macro instance}
  N30: {type: Set Gate Settings, kind: macro instance}
  N31: {type: Break S_GateSetting, pure: true}
  N32: {type: Break S_GateSetting, pure: true}
  N33: {type: Break S_GateSetting, pure: true}
  N34: {type: Set Max Walk Speed Crouched}
  N35: {type: Set Max Walk Speed Crouched}
  N36: {type: Set Max Walk Speed Crouched}
  N37: {type: Get Character Movement, pure: true}
exec:
  - N1.Then -> N3.Execute
  - N3.Then -> N6.Execute
  - N6.Then -> N8.Execute
  - N8.Walking -> N10.Execute
  - N10.Un Armed -> N13.Execute
  - N13.Row Found -> N22.Execute
  - N10.Pistol -> N14.Execute
  - N14.Row Found -> N23.Execute
  - N10.Rifle -> N15.Execute
  - N15.Row Found -> N24.Execute
  - N8.Jogging -> N11.Execute
  - N11.Un Armed -> N16.Execute
  - N16.Row Found -> N25.Execute
  - N11.Pistol -> N17.Execute
  - N17.Row Found -> N26.Execute
  - N11.Rifle -> N18.Execute
  - N18.Row Found -> N27.Execute
  - N8.Crouching -> N12.Execute
  - N12.Un Armed -> N19.Execute
  - N19.Row Found -> N34.Execute
  - N34.Then -> N28.Execute
  - N12.Pistol -> N20.Execute
  - N20.Row Found -> N35.Execute
  - N35.Then -> N29.Execute
  - N12.Rifle -> N21.Execute
  - N21.Row Found -> N36.Execute
  - N36.Then -> N30.Execute
data:
  - N2.Gate -> N3.Current Gate
  - N2.Gate -> N6.Gate
  - N4.Mesh -> N5.Target
  - N5.Return Value -> N6.Target
  - N7.Current Gate -> N8.Selection
  - N9.Equiped Gun -> N10.Selection
  - N13.Out Row -> N22.S Gate Setting
  - N14.Out Row -> N23.S Gate Setting
  - N15.Out Row -> N24.S Gate Setting
  - N9.Equiped Gun -> N11.Selection
  - N16.Out Row -> N25.S Gate Setting
  - N17.Out Row -> N26.S Gate Setting
  - N18.Out Row -> N27.S Gate Setting
  - N9.Equiped Gun -> N12.Selection
  - N19.Out Row -> N28.S Gate Setting
  - N19.Out Row -> N31.S Gate Setting
  - N31.Max Walk Speed -> N34.Max Walk Speed Crouched
  - N37.Character Movement -> N34.Target
  - N20.Out Row -> N29.S Gate Setting
  - N20.Out Row -> N32.S Gate Setting
  - N32.Max Walk Speed -> N35.Max Walk Speed Crouched
  - N37.Character Movement -> N35.Target
  - N21.Out Row -> N30.S Gate Setting
  - N21.Out Row -> N33.S Gate Setting
  - N33.Max Walk Speed -> N36.Max Walk Speed Crouched
  - N37.Character Movement -> N36.Target
notes:
  - "[HOOK:ApplyGateSettings]"
  - "[COURSE_LITERAL] All Row Not Found exec pins are unwired. Keep the nine Row Name literals in sync with DT_GunGates."
  - "Equivalent getters and cosmetic reroutes are elided."
```

### Build the linked pose provider and host

Create `/Game/ALS/Interfaces/ALI_Lyra` with `IdleLayer` and `CycleLayer`, Group Default, zero input poses and one output pose each. Implement it on the host and `${LAYER_PARENT}`, an AnimInstance Blueprint on `${SKELETON}`. Leave the host's individual default layer bodies as output stubs. Leave the layer parent's top-level Output Pose unused. Enable threaded animation update and leave instance sharing off in both classes. Keep `Root Motion from Montages Only` for the host and inherited linked children.

Import the three idle FBXs from the asset catalog to their final per-profile `Idle` directories under `${ANIM_ROOT}`. Use Animation Length Exported Time, zero translation and rotation, scale 1.0, Convert Scene on, Force Front XAxis and Convert Scene Unit off, on `${SKELETON}`. For replacements use the profile and asset contracts. Set EnableRootMotion and Force Root Lock true, root lock Ref Pose, normalized scale true, No additive and Linear interpolation. Use `IdleAnim` of type Anim Sequence Base object ref with the unarmed idle in the layer parent. Create three children of the layer parent on the same skeleton. Set `IdleAnim` as follows.

| Child binding | Idle catalog ID |
|---|---|
| `${ABP_LAYER_UNARMED}` | `core.anim.unarmed_idle_ready` |
| `${ABP_LAYER_PISTOL}` | `core.anim.pistol_idle_ads` |
| `${ABP_LAYER_RIFLE}` | `core.anim.rifle_idle_ads` |

```yaml
graph: "${LAYER_PARENT}.GetABPBase"
purpose: Resolve the mesh's main AnimInstance from a linked layer.
evidence: frame_verified
details: {Pure: true, Category: 00.Setup}
nodes:
  N1: {type: Function Entry}
  N2: {type: Property Access, path: GetOwningComponent.GetAnimInstance, call_site: Pre-Event Graph}
  N3: {type: Cast To ABP_Base, class: "${ABP_ASSET}"}
  N4: {type: Return Node, inputs: {Return Value: "${ABP_ASSET} Object Reference"}}
  N5: {type: Return Node, inputs: {Return Value: null}}
exec:
  - N1.Then -> N3.Execute
  - N3.Then -> N4.Execute
  - N3.Cast Failed -> N5.Execute
data:
  - N2.Value -> N3.Object
  - N3.As ABP Base -> N4.Return Value
notes:
  - "ReturnValue is the function's declared pin name, displayed as Return Value."
```

```yaml
graph: "${LAYER_PARENT}.IdleLayer"
purpose: Produce the idle pose for the currently linked layer class.
evidence: frame_verified
nodes:
  N1: {type: Sequence Player, inputs: {Sequence: None, Play Rate Basis: 1.0, Play Rate: 1.0, Start Position: 0.0, Group Name: None, Group Role: Can be Leader, Method: Do Not Sync, Ignore for Relevancy Test: false}, sequence_binding: Dynamic Value, expose_sequence_pin: false, on_initial_update: None, on_become_relevant: None, on_update: Idle on Update}
  N2: {type: Output Pose}
exec: []
data:
  - N1.Pose -> N2.Result
notes:
  - "[COURSE_LITERAL] Pose is the DSL spelling for an unlabeled pose output."
  - "Loop Animation serialized state on the final node is unobserved. Leave the created node at its native loop setting and verify in preview that the idle repeats past one clip length. Enable Loop Animation if the target engine default differs."
```

```yaml
graph: "${LAYER_PARENT}.Idle on Update"
purpose: Set the sequence from the current linked instance's class default and request a 0.2-second inertial blend.
evidence: frame_verified
nodes:
  N1: {type: Function Entry, name: Idle on Update, outputs: [Context, Node]}
  N2: {type: Convert to Sequence Player, pure: true, outputs: [Sequence Player, Result]}
  N3: {type: Get IdleAnim, pure: true, outputs: [Idle Anim]}
  N4: {type: Get Function Input, name: Context, pure: true, outputs: [Context]}
  N5: {type: Set Sequence with Inertial Blending, inputs: {Blend Time: 0.2}}
  N6: {type: Return Node}
exec:
  - N1.Then -> N5.Execute
  - N5.Then -> N6.Execute
data:
  - N1.Node -> N2.Node
  - N2.Sequence Player -> N5.Sequence Player
  - N3.Idle Anim -> N5.Sequence
  - N4.Context -> N5.Update Context
notes:
  - "[COURSE_LITERAL] The entry fields are Context (Anim Update Context) and Node (Anim Node Reference). The getter reads the entry's Context parameter in this function."
  - "[COURSE_LITERAL] Conversion Result and setter Return Value are unwired. Function access Public, Pure unchecked, zero output parameters."
  - "Run via the Sequence Player node binding during animation update. The tutorial's frame-rate example imposes no update rate setting."
```

In the host create `LocomotionSM` with Entry to Idle. Create Cycle and wire both state bodies below. Give CORE04 ownership of all standing ground transition edges. CORE03 supplies the executable provider for CycleLayer. Connect the native Update override to `Get Velocity Data`, then `Get Character States`. CORE03-05 extend that single chain. Create `CharacterVelocity` and `CharacterVelocity2D` as Vectors and `Get Velocity Data` as a thread-safe impure function. Use `Pre-Event Graph` Property Access.

```yaml
graph: "${ABP_ASSET}.Get Velocity Data"
purpose: Cache the full and planar movement velocity.
evidence: frame_verified
nodes:
  N1: {type: Function Entry}
  N2: {type: Property Access, path: GetCharacterMovement.Velocity, call_site: Pre-Event Graph}
  N3: {type: Set Character Velocity}
  N4: {type: Get Character Velocity, pure: true}
  N5: {type: Multiply, kind: Vector by Vector, pure: true, inputs: {B: [1.0, 1.0, 0.0]}}
  N6: {type: Set Character Velocity 2D}
exec:
  - N1.Then -> N3.Execute
  - N3.Then -> N6.Execute
data:
  - N2.Value -> N3.Character Velocity
  - N4.Character Velocity -> N5.A
  - N5.Return Value -> N6.Character Velocity 2D
```

```yaml
graph: "${ABP_ASSET}.AnimGraph"
purpose: Evaluate locomotion before the existing inertialization consumer.
evidence: frame_verified
nodes:
  N1: {type: State Machine, name: LocomotionSM}
  N2: {type: Inertialization}
  N3: {type: Output Pose}
exec: []
data:
  - N1.Pose -> N2.Source
  - N2.Pose -> N3.Result
notes:
notes:
  - "[HOOK:LocomotionPose]"
```

```yaml
graph: "${ABP_ASSET}.AnimGraph.LocomotionSM.Idle"
purpose: Use the current profile's IdleLayer pose.
evidence: frame_verified
nodes:
  N1: {type: Linked Anim Layer, interface: ALI_Lyra, layer: IdleLayer}
  N2: {type: Output Animation Pose}
exec: []
data:
  - N1.Pose -> N2.Result
notes:
  - "[HOOK:IdleLayerPose]"
```

```yaml
graph: "${ABP_ASSET}.AnimGraph.LocomotionSM.Cycle"
purpose: Use the current profile's CycleLayer pose.
evidence: frame_verified
nodes:
  N1: {type: Linked Anim Layer, interface: ALI_Lyra, layer: CycleLayer, inputs: {Instance Class: None, Receive Notifies from Linked Instances: false, Propagate Notifies to Linked Instances: false}}
  N2: {type: Output Animation Pose}
exec: []
data:
  - N1.Pose -> N2.Result
notes:
  - "[HOOK:CyclePose] Resolve the implementation through the class linked to the mesh."
```

The host has one downstream Inertialization consumer. CORE06 integrates Rotate Root Bone downstream and CORE08 supplies the later additive input upstream at `[HOOK:InertializedPose]`. When an addon is mounted, CORE10 inserts its pose adapter at `[HOOK:ExternalTraversalPose]` or `[HOOK:ExternalCombatPose]` before the result with the ordering in the protocol.

On each implemented layer graph use `Blend In Time = 0.15 s`, `Blend Out Time = 0.15 s`, and both profiles `None` (220). Apply these to IdleLayer on the provider and to CycleLayer on both host and provider. Base IdleLayer is `unobserved`. Preserve its upstream default or use the actual source graph value if available. Later CORE modules apply the same policy when implementing their named layers. Sequence changes still use the separate 0.2 s inertial blend.

### Link the initial and selected profiles

```yaml
graph: "${CHAR_BP}.EventGraph"
section: Begin play Init
purpose: Register local input and link the populated unarmed layer provider.
evidence: frame_verified
nodes:
  N1: {type: Event BeginPlay, existing: true}
  N2: {type: Get Controller, pure: true, existing: true, inputs: {Target: self}}
  N3: {type: Cast To PlayerController, existing: true}
  N4: {type: Enhanced Input Local Player Subsystem, pure: true, existing: true}
  N5: {type: Add Mapping Context, existing: true, inputs: {Mapping Context: IMC_ALS, Priority: 0}}
  N6: {type: Get Mesh, pure: true, existing: true}
  N7: {type: Link Anim Class Layers, existing: true, inputs: {In Class: "${ABP_LAYER_UNARMED}"}}
  N8: {type: Update Gate, inputs: {Target: self, Gate: Walking}}
exec:
  - N1.Then -> N3.Execute
  - N3.Then -> N5.Execute
  - N5.Then -> N7.Execute
  - N7.Then -> N8.Execute
data:
  - N2.Return Value -> N3.Object
  - N3.As Player Controller -> N4.Player Controller
  - N4.Return Value -> N5.Target
  - N6.Mesh -> N7.Target
notes:
  - "[HOOK:InitializeIdleLayer]"
  - "The observed Cast Failed pin is open. [ROBUSTNESS_GUARD] Seed the Walking row after linking so Character Movement and the animation snapshot agree before the first input."
```

```yaml
graph: "${CHAR_BP}.EventGraph"
section: Switch weapon event
purpose: Reapply the active gait with the newly linked animation profile.
evidence: frame_verified
nodes:
  N1: {type: EnhancedInputAction IA_SwitchWeapon}
  N2: {type: Truncate, pure: true}
  N3: {type: Switch on Int, outputs: [0, 1, 2, 3, Default]}
  N4: {type: Set Equiped Gun, inputs: {Equiped Gun: UnArmed}}
  N5: {type: Set Equiped Gun, inputs: {Equiped Gun: Pistol}}
  N6: {type: Set Equiped Gun, inputs: {Equiped Gun: Rifle}}
  N7: {type: Get Mesh, pure: true}
  N8: {type: Link Anim Class Layers, inputs: {In Class: "${ABP_LAYER_UNARMED}"}}
  N9: {type: Link Anim Class Layers, inputs: {In Class: "${ABP_LAYER_PISTOL}"}}
  N10: {type: Link Anim Class Layers, inputs: {In Class: "${ABP_LAYER_RIFLE}"}}
  N11: {type: Get Current Gate, pure: true}
  N12: {type: Update Gate, inputs: {Target: self}}
exec:
  - N1.Started -> N3.Execute
  - N3.1 -> N4.Execute
  - N3.2 -> N5.Execute
  - N3.3 -> N6.Execute
  - N4.Then -> N8.Execute
  - N5.Then -> N9.Execute
  - N6.Then -> N10.Execute
  - N8.Then -> N12.Execute
  - N9.Then -> N12.Execute
  - N10.Then -> N12.Execute
data:
  - N1.Action Value -> N2.A
  - N2.Return Value -> N3.Selection
  - N7.Mesh -> N8.Target
  - N7.Mesh -> N9.Target
  - N7.Mesh -> N10.Target
  - N11.Current Gate -> N12.Gate
notes:
  - "[HOOK:SelectIdleLayerClass] Link the selected provider for ALI_Lyra."
  - "[HOOK:AfterPoseProfileChanged] Listener seam after N12.Then. Default is unwired."
  - "Enum display on the setter shows UnArmed. Switch on E_Guns in UpdateGate displays Un Armed."
  - "Course classes are ABP_UnArmed, ABP_Pistol and ABP_Rifle."
```

### Implement crouch-preserving aim and camera zoom

On ${CHAR_BP}.SpringArm, set Target Arm Length to 500 cm by default. Create an `Aim` Timeline with Length 0.15 s, `TG_PrePhysics`, and embedded float track `AimAlpha`. Add keys (0.0 s, 0.0) and (0.15 s, 1.0) with Auto interpolation on both. The track's External Curve is None. The runtime output display label is `Aim Alpha`. Follow the completed graph below. Evidence 213 01:44-03:08 and 215 01:39-04:53.

```yaml
graph: "${CHAR_BP}.EventGraph"
section: IA_Aim
purpose: Update the active gait and play or reverse the camera zoom from its current position.
evidence: frame_verified
nodes:
  N1: {type: EnhancedInputAction IA_Aim}
  N2: {type: Get Current Gate, pure: true}
  N3: {type: Switch on E_Gate}
  N4: {type: Switch on E_Gate}
  N5: {type: Update Gate, inputs: {Target: self, Gate: Walking}}
  N6: {type: Update Gate, inputs: {Target: self, Gate: Crouching}}
  N7: {type: Update Gate, inputs: {Target: self, Gate: Jogging}}
  N8: {type: Update Gate, inputs: {Target: self, Gate: Crouching}}
  N9: {type: Timeline, name: Aim}
  N10: {type: Lerp, pure: true, inputs: {A: 500.0, B: 400.0}}
  N11: {type: Get Spring Arm, pure: true}
  N12: {type: Set Target Arm Length}
exec:
  - N1.Started -> N3.Execute
  - N1.Completed -> N4.Execute
  - N3.Walking -> N5.Execute
  - N3.Jogging -> N5.Execute
  - N3.Crouching -> N6.Execute
  - N4.Walking -> N7.Execute
  - N4.Jogging -> N7.Execute
  - N4.Crouching -> N8.Execute
  - N5.Then -> N9.Play
  - N6.Then -> N9.Play
  - N7.Then -> N9.Reverse
  - N8.Then -> N9.Reverse
  - N9.Update -> N12.Execute
data:
  - N2.Current Gate -> N3.Selection
  - N2.Current Gate -> N4.Selection
  - N9.Aim Alpha -> N10.Alpha
  - N10.Return Value -> N12.Target Arm Length
  - N11.Spring Arm -> N12.Target
notes:
  - "[COURSE_LITERAL] The other IA_Aim exec outputs are unwired. Timeline Play and Reverse preserve current playback position."
```

A crouch request can arrive via `UpdateGate(Crouching)`. Actual Character crouch/uncrouch ownership is integrated by CORE07. Use `[HOOK:GroundGaitRequest]` before gated input writes when composing another movement owner.

## VERIFY

- [A] Compile the two interfaces, host and provider classes and check each child's idle default and skeleton. Confirm the mesh keeps the host as its main Anim Class. Verify the active Character gait row uses all six table fields and the three crouch routes set Max Walk Speed Crouched to 200, 200 and 150.
- [A] Verify gait notification stages IncomingGate. After an animation update assert CurrentGate equals the request. Check IsGateChanged is true exactly one update after each change. Confirm table coverage of the full three-by-three dispatch.
- [A] Read back layer Graph Blending and the distinct 0.2 s Idle sequence blend. Trace BeginPlay through the unarmed link and initial gait and test each switch path through UpdateGate.
- [M] Observe valid looping idle through three repeated profile selections. Press/release aim from Walking and Jogging and check the gait and camera endpoints. Set Crouching via UpdateGate for the Part A check and exercise both edges. Verify retention of Crouching and continuity when reversing mid-curve.
