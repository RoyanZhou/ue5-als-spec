# CORE10 Finalize linked layer composition and verify core PIE

## META

```yaml
spec: UE5-SPEC/2.0
id: CORE10
required: true
domain: composability_and_pie_verification
source_episodes: [145, 152, 177, 200, 213, 214, 215, 216, 217, 218, 219, 220]
target_engine: "UE 5.4+"
profile_mode: parameterized
```

## REQUIRES

- `CORE01`-`CORE05` completed character, linked-layer host, final DataTable gate writer and grounded state transitions.
- `CORE06`-`CORE09` completed turn, stance, airborne/landing, aim and foot placement. Use PROFILE_DEFAULT and link the Unarmed child as the minimum core configuration. Pistol and Rifle are further locomotion pose sets and use the same interfaces.

## PROVIDES

- Final Graph Blending properties for the host and linked implementation. The existing `Inertialization` is the downstream receiver for blend requests.
- Ordered acceptance checks for the default mannequin and each configured animation profile, including state and movement ownership at adapter boundaries.

## ASSETS_USED

- `core.abp.base`, `core.abp.layers`, `core.abp.pistol`, `core.abp.rifle`
- `core.abp.unarmed`, `core.ali.lyra`, `core.bp.character`, `core.bpi.animation`
- `core.characters.sk_mannequin`, `core.characters.skm_manny`, `core.dt.gun_gates`, `core.enum.gate`
- `core.ia.aim`, `core.level.main`, `core.profile.template_manny`, `core.profile.template_skeleton`
- `core.template.test_cube`

## SPEC

### Confirm dependency and ownership boundaries

Load CORE01-CORE09 in dependency order. Bind the host, layer parent and linked child to one compatible mannequin skeleton. When composing systems, the character and its Character Movement component remain the single owner of gait writes, capsule changes, actor yaw and movement mode. `RecieveCurrentGate` publishes the current gait, and animation caches read it once per update. Root-yaw compensation, turn entry/recovery, Aim Offset and foot correction affect evaluated poses.

Use [HOOK:GroundGaitRequest] for gait requests and reapply the active gait immediately after linking a new profile. Route all six movement fields and Max Walk Speed Crouched through the CORE02 writer. [HOOK:ExternalMovementOwnership] Acquire before an external adapter writes movement mode, collision or rotation. While the adapter owns these properties, gate conflicting ALS move, gait and profile inputs. The ownership decision runs on the game thread. [HOOK:ExternalMovementRestored] On completion, interruption, failure or cancellation, restore changed properties, select the exit movement mode, reapply the active gait through CORE02 and refresh the animation history before accepting ground inputs. The course derives airborne state from Character Movement `Falling`. An external custom movement mode must publish a coherent airborne sample when it drives the animation host.

The final host path is `LocomotionSM -> AimOffset -> Apply Additive (base) -> Inertialization -> Rotate Root Bone -> Local To Component -> Foot Placement -> Leg IK -> Component To Local -> Output Pose`. `JumpFallLandRecoveryAdditive` supplies Apply Additive.Additive. Preserve [HOOK:AimOffsetPose], [HOOK:LandingRecoveryAdditive], [HOOK:InertializedPose] and [HOOK:FootPlacementComponentPose] if adding pose adapters. The AimOffset fallback is input pass-through. The recovery fallback is additive identity. Maintain the host as the final pose owner. Attach [HOOK:ExternalCombatPose] after the core component-space controls return to local space, then [HOOK:ExternalTraversalPose] immediately before Output Pose. Both seams pass the local pose through in the core profile. When mounted, the upper-body slot uses ${BONE_UPPER_BODY} and precedes the full-body traversal slot. Apply the ownership order already declared in the base arbitration table.


### Configure linked layer graph blending

Select each named graph in My Blueprint > Animation Layers on ${ABP_ASSET} and ${LAYER_PARENT}, with the Idle Layer exception below. In Details > Graph Blending use `Blend In Time = 0.15 s`, `Blend Out Time = 0.15 s`, and leave the two profiles at `None`. Compile and save both Blueprints. Evidence 220 02:29-04:04. Use the inherited graph setting in child linked classes. Inspect their resolved layers after compiling the parent.

| Layer graph in My Blueprint | Interface member |
|---|---|
| Idle Layer (verified on ${LAYER_PARENT} only) | `IdleLayer` |
| Cycle Layer | `CycleLayer` |
| Stop Layer | `StopLayer` |
| Start Layer | `StartLayer` |
| Pivot Layer | `PivotLayer` |
| Jump Start Layer | `JumpStartLayer` |
| Jump Start Loop Layer | `JumpStartLoopLayer` |
| Jump Apex Layer | `JumpApexLayer` |
| Jump Fall Loop Layer | `JumpFallLoopLayer` |
| Jump Fall Land Layer | `JumpFallLandLayer` |
| Jump Fall Land Recovery Additive | `JumpFallLandRecoveryAdditive` |
| Aim Offset | `AimOffset` |

The Idle Layer setting on ${ABP_ASSET} has evidence `unobserved`. Preserve its upstream value or read the base graph's Idle Layer Details if reconstructing from the course asset. The interface is `ALI_Lyra`. CycleLayer has no pose input. Preserve existing signatures on all layers. The edits are per-layer graph properties. `LocomotionSM` still enters `Idle` and its `Cycle` state returns the linked layer directly. Individual transition graph bodies, durations, and other state internals have evidence `unobserved` in this unit. Reuse them from the upstream locomotion units.

```yaml
graph: "${ABP_ASSET}.AnimGraph.LocomotionSM.Cycle"
purpose: Return the active linked cycle layer pose from the existing state.
evidence: frame_verified
nodes:
  N1: {type: Linked Anim Layer, layer: CycleLayer, interface: ALI_Lyra, inputs: [], existing: true}
  N2: {type: Output Animation Pose, existing: true}
exec: []
data:
  - N1.Pose -> N2.Result
```

Retain ${LAYER_PARENT}'s `Cycle on Update` selection by `GetABPBase.Current Gate` and `Set Sequence with Inertial Blending` at Blend Time 0.2 s. The downstream Inertialization node remains between Apply Additive and Rotate Root Bone. Evidence 220 02:29 and 03:25.

```yaml
graph: "${LAYER_PARENT}.Cycle on Update"
section: Inertial sequence change
purpose: Preserve the existing gait-indexed sequence update.
evidence: frame_verified
nodes:
  N1: {type: Property Access, path: GetABPBase.Current Gate, existing: true, pure: true}
  N2: {type: Select, existing: true, pure: true}
  N3: {type: Get Context, existing: true, pure: true}
  N4: {type: Get Sequence Player, existing: true, pure: true}
  N5: {type: Set Sequence with Inertial Blending, existing: true, inputs: {Blend Time: 0.2}}
exec: []
data:
  - N1.Current Gate -> N2.Index
  - N2.Return Value -> N5.Sequence
  - N3.Context -> N5.Update Context
  - N4.Sequence Player -> N5.Sequence Player
notes:
  - "This is a readback of the visible data segment. Keep the upstream execution connections and existing Walking, Jogging, and Crouching pose selections from the Cycle implementation."
```

```yaml
graph: "${ABP_ASSET}.AnimGraph"
section: Existing inertialization seam
purpose: Consume linked layer blend requests in the host pose graph.
evidence: frame_verified
nodes:
  N1: {type: Apply Additive, existing: true, inputs: {Alpha: 1.0}}
  N2: {type: Inertialization, existing: true}
  N3: {type: Rotate Root Bone, existing: true, inputs: {Pitch: 0.0, Mesh To Component: [0.0, 0.0, 0.0]}}
  N4: {type: Get Root Yaw Offset, existing: true, pure: true}
exec: []
data:
  - N1.Pose -> N2.Source
  - N2.Pose -> N3.Base Pose
  - N4.Root Yaw Offset -> N3.Yaw
```


### Prepare and run the regression sequence

Use Level01 or a Third Person test map with a flat start, a walk-off ledge, a reachable platform and a colliding foot-placement step. For the matched course step use the Cube transform in CORE09. Spawn through the configured character and link the equipped profile once after initialization. Compile Character, interfaces, AnimBP host, linked parent and each child. Select the spawned AnimBP instance in the debugger for the readbacks below.

## VERIFY

- [A] Assert the nine `DT_GunGates` rows and dispatch keys exist. Check each crouch Row Found route binds its own Out Row to both the Break and macro. After every profile link read the six movement fields and Max Walk Speed Crouched for the existing gate. Use CORE02's table values and expect 200/200/150 cm/s in crouch.
- [A] Read back both sets of layer Graph Blending details, the host's single Inertialization receiver and the Cycle sequence blend time of 0.2 s. Confirm 0.15 s layer blend in/out where observed and use the upstream host Idle value.
- [M] From default spawn, walk/jog in all four directions, stop, start again and reverse through Pivot. Repeat while crouched. Verify phase sync and current gait versus actual speed. In Rifle crouch, check the Ep 145 forward-start sequence has a saved Distance curve and reaches Cycle cleanly.
- [M] In idle, turn across the 50-degree entry threshold and the 90-degree clip threshold on both sides. Repeat a 180-degree turn before recovery ends and confirm the Ep 152 inertial edge. Repeat in crouch and release movement or aim input independently.
- [M] Run jumps from rest and while moving, early contact from a start/fall state and a ledge walk-off after a previous landing. Verify the Ep 177 timer reset on apex relevance and subsequent recovery weight. Confirm the Ep 200 Foot Placement alpha disables at takeoff and stays zero until grounded.
- [M] Press and release aim standing and crouched and reverse zoom mid-curve. Verify the Ep 213 crouch fix at both input edges, check 500/400 cm camera endpoints and observe Pitch and the appropriate AO asset. While crouched switch each linked profile and confirm the Ep 219 table-driven crouch speed and smooth layer blending.
