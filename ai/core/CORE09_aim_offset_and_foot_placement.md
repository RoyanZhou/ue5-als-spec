# CORE09 Compose aim offset and airborne-gated foot placement

## META

```yaml
spec: UE5-SPEC/2.0
id: CORE09
required: true
domain: aim_offset_and_foot_placement
source_episodes: [183, 184, 185, 186, 187, 188, 189, 190, 199, 200]
target_engine: "UE 5.4+"
profile_mode: parameterized
```

## REQUIRES

- `CORE01` provides the mannequin mesh/skeleton, pose-profile children and ${ABP_ASSET}. `CORE02` provides `ALI_Lyra`, `${LAYER_PARENT}`, linked class selection and `CurrentGate`.
- `CORE03` supplies `Get Rotation Data` and `Lean Angle`. `CORE06` supplies `RootYawOffset` and `Rotate Root Bone`. `CORE08` supplies the recovery additive and `IsOnAir`.
- Enable `AnimationWarping`. Resolve pelvis, IK-foot root, FK feet, IK feet and ball bones through the active profile. Use the compatible template mannequin leg chain for PROFILE_DEFAULT.

## PROVIDES

- `ALI_Lyra.AimOffset(InPose) -> Pose`, `AimPitch`, `AOStandUp`, `AOCrouch` and four complete 2D Aim Offset grids.
- Core `Foot Placement -> Leg IK` stage, with grounded Foot Placement and an independent Leg IK alpha.

## ASSETS_USED

- `core.abp.base`, `core.abp.layers`, `core.abp.pistol`, `core.abp.rifle`
- `core.abp.unarmed`, `core.aim_offset.pistol`, `core.aim_offset.rifle`, `core.aim_offset.rifle_crouch`
- `core.aim_offset.unarmed`, `core.aim_pose.pistol.cc`, `core.aim_pose.pistol.cd`, `core.aim_pose.pistol.cu`
- `core.aim_pose.pistol.lbc`, `core.aim_pose.pistol.lbd`, `core.aim_pose.pistol.lbu`, `core.aim_pose.pistol.lc`
- `core.aim_pose.pistol.ld`, `core.aim_pose.pistol.lu`, `core.aim_pose.pistol.rbc`, `core.aim_pose.pistol.rbd`
- `core.aim_pose.pistol.rbu`, `core.aim_pose.pistol.rc`, `core.aim_pose.pistol.rd`, `core.aim_pose.pistol.ru`
- `core.aim_pose.rifle.cc`, `core.aim_pose.rifle.cd`, `core.aim_pose.rifle.cu`, `core.aim_pose.rifle.lbc`
- `core.aim_pose.rifle.lbd`, `core.aim_pose.rifle.lbu`, `core.aim_pose.rifle.lc`, `core.aim_pose.rifle.ld`
- `core.aim_pose.rifle.lu`, `core.aim_pose.rifle.rbc`, `core.aim_pose.rifle.rbd`, `core.aim_pose.rifle.rbu`
- `core.aim_pose.rifle.rc`, `core.aim_pose.rifle.rd`, `core.aim_pose.rifle.ru`, `core.aim_pose.rifle_crouch.cc`
- `core.aim_pose.rifle_crouch.cd`, `core.aim_pose.rifle_crouch.cu`, `core.aim_pose.rifle_crouch.lbc`, `core.aim_pose.rifle_crouch.lbd`
- `core.aim_pose.rifle_crouch.lbu`, `core.aim_pose.rifle_crouch.lc`, `core.aim_pose.rifle_crouch.ld`, `core.aim_pose.rifle_crouch.lu`
- `core.aim_pose.rifle_crouch.rbc`, `core.aim_pose.rifle_crouch.rbd`, `core.aim_pose.rifle_crouch.rbu`, `core.aim_pose.rifle_crouch.rc`
- `core.aim_pose.rifle_crouch.rd`, `core.aim_pose.rifle_crouch.ru`, `core.aim_pose.unarmed.cc`, `core.aim_pose.unarmed.cd`
- `core.aim_pose.unarmed.cu`, `core.aim_pose.unarmed.lbc`, `core.aim_pose.unarmed.lbd`, `core.aim_pose.unarmed.lbu`
- `core.aim_pose.unarmed.lc`, `core.aim_pose.unarmed.ld`, `core.aim_pose.unarmed.lu`, `core.aim_pose.unarmed.rbc`
- `core.aim_pose.unarmed.rbd`, `core.aim_pose.unarmed.rbu`, `core.aim_pose.unarmed.rc`, `core.aim_pose.unarmed.rd`
- `core.aim_pose.unarmed.ru`, `core.ali.lyra`, `core.anim.pistol_idle_ads`, `core.anim.rifle_idle_ads`
- `core.anim.unarmed_idle_ready`, `core.bp.character`, `core.characters.sk_mannequin`, `core.characters.skm_manny`
- `core.crouch.rifle.idle`, `core.enum.gate`, `core.level.main`, `core.plugin.animation_warping`
- `core.profile.template_manny`, `core.profile.template_skeleton`, `core.template.test_cube`

## SPEC

[HOOK:LocomotionPose] Drive the aim layer from the raw locomotion pose. [HOOK:LandingRecoveryAdditive] Keep the landing recovery additive downstream of the aim-adjusted base pose.

### 1. Import and prepare the additive sequences

[COURSE_LITERAL] Import the 60 FBX animation tracks from `183 - 182.AimOffset.zip` in these four batches. Preserve the FBX basename and drop each `Aim` folder into its existing parent. In each FBX Import Options picker assign the existing `${SKELETON}` (course `SK_Mannequin`) and use `Import All`. Readback at 183 01:16-01:24 and 02:36-02:55 shows animation-only import, `Animation Length = Exported Time`, zero translation and rotation, `Import Uniform Scale = 1.0`, `Convert Scene = true`, `Force Front XAxis = false` and `Convert Scene Unit = false`. Save the animation assets. Advanced import options are `unobserved`. Keep the importer defaults and check skeleton, transform and stance on the result.

| Import order | Archive and destination subfolder under `${ANIM_ROOT}` | Filename stem prefix | Catalog ID prefix |
|---|---|---|---|
| 1 | `Pistol/Aim` | `MM_Pistol_Idle_ADS_AO_` | `core.aim_pose.pistol.` |
| 2 | `Rifle/Crouch/Aim` | `MM_Rifle_Crouch_Idle_AO_` | `core.aim_pose.rifle_crouch.` |
| 3 | `Rifle/Aim` | `MM_Rifle_Idle_ADS_AO_` | `core.aim_pose.rifle.` |
| 4 | `Unarmed/Aim` | `MM_Unarmed_Idle_Ready_AO_` | `core.aim_pose.unarmed.` |

[COURSE_LITERAL] For every sequence, open `Asset Actions > Edit Selection in Property Matrix` on the folder's fifteen assets and apply these settings to the group. Set the base by selecting that group's `*_AO_CC` in the Content Drawer and using the asset field's selected-asset arrow. Include CC in the group so the center sample uses its own source pose and the center delta is neutral. Save. Unarmed CU was edited individually before the other fourteen were edited as a batch. Evidence `frame_verified` in 184 01:56 and 03:10-03:31 and 185 00:35-01:46. The committed group path strings are clipped. The CC identity is corroborated by the selected asset and same-folder setup as recorded in the audit.

| AnimSequence property | Final value |
|---|---|
| Additive Anim Type | Mesh Space (tooltip asset metadata labels it Rotation Offset Mesh Space) |
| Base Pose Type | Selected animation frame |
| Base Pose Animation | Group prefix from the import table + `CC` |
| Ref Frame Index | 0 |
| EnableRootMotion | false |
| Use Normalized Root Motion Scale | true |
| Interpolation | Linear |
| Retarget Source / Retarget Source Asset / Parent Asset | None / None / None |

### 2. Build the four Aim Offset assets

[COURSE_LITERAL] Create a 2D `Animation > Aim Offset` on `${SKELETON}`. Place every output in `/Game/ALS/AimOffset`. Set both axes as below. The rifle and crouched rifle assets inherit the axes from the duplicated empty configuration, then get their own samples. Evidence `frame_verified` in 186 00:43 and 02:10-02:29 and 187 01:04-01:47. For each entry in the table, drag the matching sequence onto the grid and read back its animation and coordinates. The coordinates are in degrees. The middle grid rows at +/-45 degrees are interpolated.

| Axis property | Horizontal | Vertical |
|---|---|---|
| Name | Yaw | Pitch |
| Minimum Axis Value | -180.0 | -90.0 |
| Maximum Axis Value | 180.0 | 90.0 |
| Grid Divisions | 4 | 4 |
| Snap to Grid | true | true |
| Wrap Input | false | false |
| Smoothing Time | 0.0 | 0.0 |
| Smoothing Type (inactive) | Spring Damper | Spring Damper |
| Damping Ratio (inactive) | 1.0 | 1.0 |
| Max Speed (inactive) | 0.0 | 0.0 |
| Analysis axis function | None | None |

[COURSE_LITERAL] Common observed asset settings: `Use Grid = false`, `Preferred Triangulation Direction = Tangential`, `Axis to Scale Animation = None`, `Loop = true`, `Preview Pose Asset = None`, `Parent Asset = None`, `Asset Mapping Table = None`, `Notify Trigger Mode = Highest Weighted Animation`. Sample Smoothing: `Weight Speed = 0.0`, `Smoothing = true`, `Allow Mesh Space Blending = false`, `Per Bone Blend Mode = Manual Per Bone Override`, zero `Per Bone Overrides`. `Allow Mesh Space Blending` here is a sample-blending option. Each sequence's additive mode remains Mesh Space.

| Aim Offset | Sample ID prefix | Preview Base Pose |
|---|---|---|
| `AO_Unarmed` | `core.aim_pose.unarmed.` | `MM_Unarmed_Idle_Ready` |
| `AO_Pistol` | `core.aim_pose.pistol.` | `MM_Pistol_Idle_ADS` |
| `AO_Rifle` | `core.aim_pose.rifle.` | `MM_Rifle_Idle_ADS` |
| `AO_RifleCrouch` | `core.aim_pose.rifle_crouch.` | `MM_Rifle_Crouch_Idle` |

The preview sequence is the existing idle for the matching stance. Each imported sequence uses its group's AO CC as additive reference. Runtime `Base Pose` comes from the linked input pose.

Complete sample mapping for each of the four assets. Resolve the prefix for that asset and append the lowercase suffix to select exactly one AnimSequence from the catalog. The rendered grids, sample list, and representative drag coordinates are frame-verified. Rows with obscured individual sample labels are reconstructed from grid placement order, the visible asset families and suffix symmetry (`evidence: inferred`). Verify the resolved rows with Blend Samples readback.

| Yaw | Pitch | Sequence suffix |
|---:|---:|---|
| -180 | -90 | LBD |
| -180 | 0 | LBC |
| -180 | 90 | LBU |
| -90 | -90 | LD |
| -90 | 0 | LC |
| -90 | 90 | LU |
| 0 | -90 | CD |
| 0 | 0 | CC |
| 0 | 90 | CU |
| 90 | -90 | RD |
| 90 | 0 | RC |
| 90 | 90 | RU |
| 180 | -90 | RBD |
| 180 | 0 | RBC |
| 180 | 90 | RBU |

### 3. Declare the pose hook in the interface and connect the host

[COURSE_LITERAL] Add `AimOffset` to `ALI_Lyra` (`/Game/ALS/Interfaces/ALI_Lyra`). `Group = Default`. Add a single `Input Pose` named `InPose` (displayed `In Pose` on the linked node) with the standard `Output Pose.Result`. Compile the interface. In the host insert its Linked Anim Layer at the existing locomotion output connection. Apply the resulting base pose before the recovery additive. Evidence `frame_verified` in 188 01:56 and 02:41-02:57.

```yaml
graph: "${ABP_ASSET}.AnimGraph"
section: Locomotion-to-recovery pose chain
purpose: Evaluate the active linked AimOffset provider on the locomotion pose.
evidence: frame_verified
nodes:
  N1: {type: State Machine, name: LocomotionSM, existing: true}
  N2: {type: Linked Anim Layer, interface: ALI_Lyra, layer: AimOffset, inputs: {In Pose: PoseLink}}
  N3: {type: Linked Anim Layer, layer: JumpFallLandRecoveryAdditive, existing: true}
  N4: {type: Apply Additive, existing: true, inputs: {Alpha: 1.0}}
  N5: {type: Inertialization, existing: true}
exec: []
data:
  - N1.Pose -> N2.In Pose
  - N2.Pose -> N4.Base
  - N3.Pose -> N4.Additive
  - N4.Pose -> N5.Source
notes:
  - "[COURSE_LITERAL] Connect the two pose links at the prior LocomotionSM to Apply Additive.Base edge."
  - "[HOOK:AimOffsetPose] The linked provider evaluates InPose and returns the full resulting pose."
```

### 4. Calculate pitch in the host rotation update

[COURSE_LITERAL] In `${ABP_ASSET}` create a Float member `AimPitch` in category `RotationData`, with no replication. Its display name is `Aim Pitch`. The class default after compile is `unobserved`. Leave the standard Float default on creation and verify the update writes a neutral zero with a level Pawn aim. Extend the existing `Get Rotation Data` execution tail. Select `TryGetPawnOwner > GetBaseAimRotation > Pitch` in a single Property Access node. Evidence `frame_verified` in 190 01:01-01:40.

```yaml
graph: "${ABP_ASSET}.Get Rotation Data"
section: AimPitch tail
purpose: Store signed pawn aim pitch in degrees on the animation host.
evidence: frame_verified
nodes:
  N1: {type: Set Variable, variable: Lean Angle, existing: true}
  N2: {type: Property Access, path: TryGetPawnOwner.GetBaseAimRotation.Pitch, outputs: [Pitch]}
  N3: {type: Normalize Axis, pure: true, inputs: {Angle: Float}, outputs: [Return Value]}
  N4: {type: Set Variable, variable: AimPitch, inputs: {Aim Pitch: Float}}
exec:
  - N1.Then -> N4.Execute
data:
  - N2.Pitch -> N3.Angle
  - N3.Return Value -> N4.Aim Pitch
notes:
  - "[COURSE_LITERAL] Pitch is the terminal field of the Property Access path. There is no separate Break Rotator in the shown graph."
  - "Preserve the existing execution and data inputs of Set Lean Angle. The new Set Aim Pitch ends the shown chain."
```

### 5. Implement the linked layer and set inherited defaults

[COURSE_LITERAL] Implement `AimOffset` in `ABP_Layers`. Add `AimOffset Player` with the static asset empty. Under Settings expose `Blend Space` as a pin. Declare `AOStandUp` and `AOCrouch` by promoting that type (`Blend Space Object Reference`), both in category `AO`. The node's X pin is the Yaw coordinate and Y is Pitch. Use Property Access from `GetABPBase` for all three host reads. The layer keeps the observed `Pre-Event Graph` access for those reads. Evidence `frame_verified` in 189 00:48-02:51 and 05:10 and 190 03:00-03:07.

```yaml
graph: "${LAYER_PARENT}.AimOffset"
purpose: Select an Aim Offset by gait and evaluate it on the linked input pose.
evidence: frame_verified
nodes:
  N1: {type: Input Pose, name: InPose}
  N2: {type: Property Access, path: GetABPBase.Current Gate, outputs: [Current Gate]}
  N3: {type: Get Variable, variable: AOStandUp, outputs: [AOStand Up]}
  N4: {type: Get Variable, variable: AOCrouch, outputs: [AOCrouch]}
  N5: {type: Select, inputs: {Index: E_Gate, Walking: Blend Space, Jogging: Blend Space, Crouching: Blend Space}, outputs: [Return Value]}
  N6: {type: Property Access, path: GetABPBase.Root Yaw Offset, outputs: [Root Yaw Offset]}
  N7: {type: Multiply, inputs: {B: -1.0}, pure: true}
  N8: {type: Property Access, path: GetABPBase.Aim Pitch, outputs: [Aim Pitch]}
  N10: {type: Output Pose, name: AimOffset, inputs: {Result: PoseLink}}
  N9:
    type: AimOffset Player
    asset_literal: None
    inputs: {Alpha: 1.0}
    details:
      Alpha Input Type: Float Value
      Group Name: None
      Group Role: Can be Leader
      Method: Do Not Sync
      Ignore for Relevancy Test: false
      Play Rate: 1.0
      Loop: true
      Reset Play Time when Blend Space Changes: true
      Start Position: 0.0
      Blend Space: Pin
exec: []
data:
  - N1.Pose -> N9.Base Pose
  - N2.Current Gate -> N5.Index
  - N3.AOStand Up -> N5.Walking
  - N3.AOStand Up -> N5.Jogging
  - N4.AOCrouch -> N5.Crouching
  - N5.Return Value -> N9.Blend Space
  - N6.Root Yaw Offset -> N7.A
  - N7.Return Value -> N9.X
  - N8.Aim Pitch -> N9.Y
  - N9.Pose -> N10.Result
notes:
  - "[COURSE_LITERAL] Property Access output names represent the path's terminal field for unlabeled pins. Use the normal real multiply node with -1.0 as the second input."
  - "One shared player consumes a Blend Space reference selected from the current class defaults."
```

Assign inherited fields in each child via `Class Defaults > AO`. Compile/save the interface, host, implementation and children. `ABP_Layers` is the common implementation and is shown with an unset `AOCrouch` default during authoring. For a default-profile project that links the parent directly, use the unarmed asset for both fields in that class as a profile fallback. Evidence `inferred` from the required valid `Blend Space` input and the unarmed child mapping. The course assignments below are frame-verified in 189 03:36, 03:48 and 04:04.

| Child layer AnimBP | AOStandUp | AOCrouch |
|---|---|---|
| `ABP_UnArmed` | `AO_Unarmed` | `AO_Unarmed` |
| `ABP_Pistol` | `AO_Pistol` | `AO_Pistol` |
| `ABP_Rifle` | `AO_Rifle` | `AO_RifleCrouch` |

### Foot placement and airborne gate

[COURSE_LITERAL] Ep 199-200 verifies Foot Placement before Leg IK in component space. The upstream course control belongs to an external pose adapter. Connect the core host's post-rotation local pose via the local/component conversions below. The final local placement after Rotate Root Bone is an inferred core-only binding that respects the visible control order and preserves the existing AIM/recovery/inertialization chain.

```yaml
graph: "${ABP_ASSET}.AnimGraph"
section: Foot placement before component-space pose exits
purpose: Plant grounded feet and bypass Foot Placement whenever the character is airborne.
evidence: inferred
nodes:
  N1: {type: Local To Component}
  N6: {type: Rotate Root Bone, existing: true}
  N7: {type: Component To Local}
  N8: {type: Output Pose, existing: true}
  N2: {type: Foot Placement, class: AnimGraphNode_FootPlacement}
  N3: {type: Leg IK, inputs: {Alpha: 1.0}}
  N4: {type: Get Is on Air, variable: IsOnAir, pure: true, existing: true}
  N5: {type: Select Float, pure: true, inputs: {A: 0.0, B: 1.0}}
exec: []
data:
  - N6.Pose -> N1.Pose
  - N1.Pose -> N2.Component Pose
  - N2.Pose -> N3.Component Pose
  - N3.Pose -> N7.Pose
  - N7.Pose -> N8.Result
  - N4.Is on Air -> N5.Pick A
  - N5.Return Value -> N2.Alpha
notes:
  - "[HOOK:FootPlacementComponentPose] Insert a component-space adapter upstream of Foot Placement if one supplies the host pose. Preserve both leg controls and the return to local space."
  - "Unlabeled pose output pins use Pose. Cosmetic reroutes are elided."
```

Set Plant Speed Mode to `Graph`, IKFoot Root Bone to ${BONE_IK_FOOT_ROOT}, and Pelvis Bone to ${BONE_PELVIS}. The course mannequin bindings are `ik_foot_root` and `pelvis`. Use two leg entries in both controls, right first.

| Index | FKFoot Bone | IKFoot Bone | Ball Bone for Foot Placement |
|---|---|---|---|
| 0 | ${BONE_FK_FOOT_R} (`foot_r`) | ${BONE_IK_FOOT_R} (`ik_foot_r`) | ${BONE_BALL_R} (`ball_r`) |
| 1 | ${BONE_FK_FOOT_L} (`foot_l`) | ${BONE_IK_FOOT_L} (`ik_foot_l`) | ${BONE_BALL_L} (`ball_l`) |

- Foot Placement per-leg fields. Num Bones in Limb 2, Speed Curve Name `None`, Disable Lock Curve Name `None`.
- Foot Placement Plant Settings. Speed Threshold 60.0, Distance to Ground 10.0, Lock Type `Pivot Around Ball`, Unplant Radius 35.0, Replant Radius Ratio 0.35, Unplant Angle 45.0, Replant Angle Ratio 0.5, Max Extension Ratio 0.5, Min Extension Ratio 0.2, Separating Distance 0.0, Unalignment Speed Threshold 200.0, Ankle Twist Reduction 0.75, Adjust Heel Before Planting checked.
- Foot Placement Pelvis Settings, Interpolation Settings, and Trace Settings. Evidence `unobserved`. Retain fresh-node defaults in the target engine. Fit against an offset block and flat floor on the chosen mesh if the template profile differs.
- Leg IK. Reach Precision 0.01, Max Iterations 12, LOD Threshold -1, Alpha Input Type `Float Value`. Both legs have Num Bones in Limb 2, Min Rotation Angle 15.0, Foot Bone Forward Axis `Y`, Hinge Rotation Axis `None`, Enable Rotation Limit unchecked, Enable Knee Twist Correction checked, and Twist Offset Curve Name `None`. Derive the equivalent forward axis from the replacement foot bone's local basis if retargeting.
- The airborne getter is the existing Jump-category `IsOnAir`, with observed default false. It makes Foot Placement Alpha 0.0 in air and 1.0 when grounded. Leg IK keeps its independent 1.0 Alpha. No curve is introduced in this patch.

The course test fixture is the existing static Cube actor in Level01 with Location (370, -160, -10), Rotation (0, 0, 0), and Scale (7.25, 6.5, 0.5) at the end of the test setup. Evidence 199 00:22-01:04. A collision block with an equivalent height change suffices in a replacement test level.

## VERIFY

- [A] Read back 60 imported sequences. Verify resolved skeleton, group frame-0 base reference, Mesh Space additive type, and root motion disabled for each. Check that each Aim Offset has 15 unique positions and the expected sequence at every coordinate in the sample table.
- [A] Compile the animation interface, host, layer implementation and three children. Check `InPose` and pose result, the insertion before the recovery additive, the three host property-access paths, multiplier -1.0, and class defaults above.
- [M] In each Aim Offset asset use Ctrl to scrub the preview grid with its specified Preview Base Pose. At (0,0) expect the neutral stance. Sweep each axis and the corners, including both yaw endpoints. Confirm left/right and up/down match sample suffixes.
- [M] In PIE with the default unarmed layer linked, pitch the camera up and down and turn left and right from idle. Verify the head follows pitch and horizontal aim follows the root-yaw correction. Repeat for the two armed pose modes when present. Change to crouching in each and inspect the selected asset. Verify walking and jogging both use the standing asset and recovery remains downstream of the aiming pose.


- [A] Read the two leg arrays and check that local-to-component and component-to-local enclose both controls. Check grounded, takeoff, fall and landed Foot Placement Alpha reads 1, 0, 0, 1 respectively. Assert Leg IK stays at 1.
- [M] Walk onto the two-height collision fixture with one foot and jump from that position. Confirm grounded feet follow the floor and raised surface, then observe unhindered takeoff and re-engagement after landing.
