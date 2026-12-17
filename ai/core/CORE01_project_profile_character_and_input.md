# CORE01 Bind the character, profile and input

## META

```yaml
spec: UE5-SPEC/2.0
id: CORE01
required: true
domain: project_profile_character_and_input
source_episodes: [2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 23, 24, 25, 215]
target_engine: "UE 5.4+"
profile_mode: parameterized
```

## REQUIRES

- UE 5.4+ Blueprint editor, a local PlayerController and one resolved profile from the execution protocol. Enable Enhanced Input before creating actions. No upstream module.

## PROVIDES

- `Level01`, `BP_LyraGameMode`, `BP_LyraCharacter` with Character Movement, Capsule, Mesh, SpringArm and Camera, and `ABP_Base` on the profile skeleton.
- `IMC_ALS` at priority 0, `IA_SwitchWeapon`, `IA_Look`, `IA_Move` and `IA_Aim`, plus `E_Guns` and authoritative Character `EquipedGun`.
- `BPI_AnimationBlueprintInteraface`, `GetCharacterMovement` and native update/pose anchors. CORE02 owns gait, aim playback and the linked-class dispatch.

## ASSETS_USED

- `core.template.blank`
- `core.template.basic_level`
- `core.profile.template_manny`
- `core.profile.template_skeleton`
- `core.archive.characters`
- `core.characters.skm_manny`
- `core.characters.sk_mannequin`
- `core.characters.abp_manny_postprocess`
- `core.characters.mi_manny_01_blue`
- `core.characters.mi_manny_02_blue`
- `core.characters.mi_manny_01_yellow`
- `core.characters.mi_manny_02_yellow`
- `core.level.main`
- `core.bp.game_mode`
- `core.bp.character`
- `core.abp.base`
- `core.bpi.animation`
- `core.enum.guns`
- `core.imc.als`
- `core.ia.switch_profile`
- `core.ia.look`
- `core.ia.move`
- `core.ia.aim`

## SPEC

### Project, character and profile

1. [COURSE_LITERAL] Create `LyraALS` using Games > Blank. Choose Blueprint, Desktop, Maximum, Starter Content off and Raytracing off. Create `/Game/Levels`. Use File > New Level > Basic and save `/Game/Levels/Level01`. The map contains `Floor`, `PlayerStart`, and the Basic lighting actors `DirectionalLight`, `ExponentialHeightFog`, `SkyAtmosphere`, `SkyLight`, `SM_SkySphere` and `VolumetricCloud`. Keep their template transforms unless adapting the test level. Evidence: frame_verified, 002 01:30-02:59.
2. Set Project Settings > Maps & Modes > Editor Startup Map and Game Default Map to `Level01`. The project-level Default GameMode was `GameModeBase` at setup. The custom override is on the map. Evidence: frame_verified, 002 02:59 and 03:35.
3. Create `/Game/ALS/Character`. Create `BP_LyraGameMode` from `GameModeBase` and `BP_LyraCharacter` from `Character` there. In `Level01` World Settings set GameMode Override to `BP_LyraGameMode`. In its Class Defaults set Default Pawn Class to `BP_LyraCharacter`. Player Controller Class is inherited `PlayerController`. Keep the GameMode execution graph at its inherited behavior. Evidence: frame_verified, 004, including the PIE spawned class names.

Use the inherited `CollisionCylinder` as root, with `Arrow` and `CharacterMesh0` beneath it. Keep `CharMoveComp`. In `PROFILE_DEFAULT` start from the same-engine Third Person template, or migrate its Manny mesh and dependencies into the course's Blank project. Use the map, Pawn and input owner defined here. Set Mesh to `${SKEL_MESH}`, set the per-profile relative transform in the protocol, and set Animation Mode to `Use Animation Blueprint` with the generated class of `${ABP_ASSET}`. Create that asset as a Specific Skeleton Animation Blueprint of parent `AnimInstance` targeting `${SKELETON}`. Enable `Use Multi Threaded Animation Update`. Leave linked instance sharing off.

In `PROFILE_COURSE`, with the project closed, install the `Characters` directory from `3 - 02.Characters.zip` under Content. Preserve package layout and reopen. Duplicate the two Manny blue material instances as their Yellow counterparts. Override `TeamColor` with linear RGBA `(0.969, 0.932663, 0, 1)`. Set slot 0 to Yellow 02 and slot 1 to Yellow 01. Keep the mesh's referenced post-process class. Evidence `frame_verified`, 003-005. For the default profile use the template materials and its own default post-process configuration.

### Camera and input definitions

[COURSE_LITERAL] Add `SpringArm` (Spring Arm Component) under Capsule Component and add `Camera` (Camera Component) under `SpringArm`. Attach the camera at the boom end and use the component's default relative camera transform. The hierarchy is frame_verified and use of the native boom attachment at its endpoint is inferred from the parent and viewport behavior. No authored skeleton socket is required. Set the following SpringArm values (012 05:23, 023 and 215).

| Setting | Value |
|---|---|
| Relative Location XYZ | `(0, 0, 0)` cm |
| Relative Rotation XYZ | `(0, 0, 0)` degrees |
| Relative Scale XYZ | `(1, 1, 1)` |
| Parent Socket | `None` |
| Target Arm Length | `500.0` cm |
| Socket Offset XYZ | `(30.0, 50.0, 50.0)` cm |
| Target Offset XYZ | `(0, 0, 0)` cm |
| Probe Size | `12.0` cm |
| Probe Channel | `Camera` |
| Do Collision Test | `true` |
| Use Pawn Control Rotation | `true` |
| Inherit Pitch, Inherit Yaw | `true, true` |

Create `/Game/ALS/Inputs/IMC_ALS` and actions under `/Game/ALS/Inputs/InputActions`.

- Create `IA_SwitchWeapon` with `Value Type = Axis1D (float)`, empty action Triggers and Modifiers, Trigger when Paused off, Reserve All Mappings off, Consume Lower Priority Enhanced Input Mappings on, and Consumes Action and Axis Mappings off.
- In `IMC_ALS` group the top-row keyboard mappings under `IA_SwitchWeapon`. Each mapping has no Triggers, Setting Behavior `Inherit Settings from Action`, and no Player Mappable Key Settings.

| Key | Ordered Modifiers | Action Value on single press | Assignment |
|---|---|---:|---|
| 1 | empty | 1 | UnArmed |
| 2 | Scalar XYZ `(2.0, 1.0, 1.0)` | 2 | Pistol |
| 3 | Scalar XYZ `(3.0, 1.0, 1.0)` | 3 | Rifle |

Create input actions in the existing Input Actions folder. Use `Axis2D (Vector2D)` for `IA_Look` and `IA_Move`, `Digital (bool)` for `IA_Aim`. Leave action-level Triggers and Modifiers empty. Add these entries to `IMC_ALS` with empty mapping Triggers.

| Action | Key | Modifiers in execution order | Output |
|---|---|---|---|
| IA_Look | Mouse XY 2D-Axis | Negate with X=false, Y=true, Z=false | Mouse X and inverted mouse Y |
| IA_Move | W | Swizzle Input Axis Values, Order=YXZ | (0, 1) |
| IA_Move | S | Swizzle Input Axis Values, Order=YXZ, then Negate | (0, -1) |
| IA_Move | A | Negate | (-1, 0) |
| IA_Move | D | Empty | (1, 0) |
| IA_Aim | Right Mouse Button | Empty | Digital state |

For A and S the per-axis Negate subfields were collapsed (`evidence: unobserved`). Retain the fresh modifier defaults if they yield the observed signs. Enable X for A and Y for S if the target engine defaults differ. Test each key independently.

Create `/Game/ALS/Enums/E_Guns` with display values `UnArmed`, `Pistol`, `Rifle` in that order. Add Character `EquipedGun: E_Guns = UnArmed`, replication None, private and instance editable unchecked. The action codes are independent of enum indices. CORE02 connects `IA_SwitchWeapon.Started` and `IA_Aim`. Leave their handlers open until their consumer is installed.

### Registration and movement

```yaml
graph: "${CHAR_BP}.EventGraph"
section: RegisterMappingContext
purpose: Add the ALS input context for the local player.
evidence: frame_verified
nodes:
  N1: {type: Event BeginPlay}
  N2: {type: Get Controller, pure: true, inputs: {Target: self}}
  N3: {type: Cast To PlayerController}
  N4: {type: Enhanced Input Local Player Subsystem, pure: true}
  N5: {type: Add Mapping Context, inputs: {Mapping Context: IMC_ALS, Priority: 0}}
exec:
  - N1.Then -> N3.Execute
  - N3.Then -> N5.Execute
data:
  - N2.Return Value -> N3.Object
  - N3.As Player Controller -> N4.Player Controller
  - N4.Return Value -> N5.Target
notes:
  - "[HOOK:InputContextRegistered]"
  - "[COURSE_LITERAL] Cast Failed and Add Mapping Context Options are unwired. Leave Options at the node default."
  - "N4 uses its two unlabeled object pins. Event ActorBeginOverlap and Event Tick are inactive template stubs."
```

```yaml
graph: "${CHAR_BP}.EventGraph"
section: Looking around
purpose: Apply mouse delta to controller rotation on Triggered.
evidence: frame_verified
nodes:
  N1: {type: EnhancedInputAction IA_Look}
  N2: {type: Break Vector 2D, pure: true}
  N3: {type: Add Controller Yaw Input, inputs: {Target: self}}
  N4: {type: Add Controller Pitch Input, inputs: {Target: self}}
exec:
  - N1.Triggered -> N3.Execute
  - N3.Then -> N4.Execute
data:
  - N1.Action Value -> N2.In Vec
  - N2.X -> N3.Val
  - N2.Y -> N4.Val
```

```yaml
graph: "${CHAR_BP}.EventGraph"
section: Moving forward and backward
purpose: Accumulate controller-relative right and forward movement.
evidence: frame_verified
nodes:
  N1: {type: EnhancedInputAction IA_Move}
  N2: {type: Break Vector 2D, pure: true}
  N3: {type: Get Control Rotation, pure: true, split_output: Return Value, inputs: {Target: self}}
  N4: {type: Get Right Vector, pure: true, split_input: In Rot, inputs: {"In Rot Y (Pitch)": 0.0}}
  N5: {type: Add Movement Input, inputs: {Target: self, Force: false}}
  N6: {type: Get Control Rotation, pure: true, split_output: Return Value, inputs: {Target: self}}
  N7: {type: Get Forward Vector, pure: true, split_input: In Rot, inputs: {"In Rot X (Roll)": 0.0, "In Rot Y (Pitch)": 0.0}}
  N8: {type: Add Movement Input, inputs: {Target: self, Force: false}}
exec:
  - N1.Triggered -> N5.Execute
  - N5.Then -> N8.Execute
data:
  - N1.Action Value -> N2.In Vec
  - N2.X -> N5.Scale Value
  - N2.Y -> N8.Scale Value
  - N3.Return Value X (Roll) -> N4.In Rot X (Roll)
  - N3.Return Value Z (Yaw) -> N4.In Rot Z (Yaw)
  - N4.Return Value -> N5.World Direction
  - N6.Return Value Z (Yaw) -> N7.In Rot Z (Yaw)
  - N7.Return Value -> N8.World Direction
notes:
  - "[HOOK:GroundMovementInput]"
  - "[COURSE_LITERAL] Right vector preserves Roll and Yaw. Forward vector uses Yaw."
```

### Base animation contracts

Create `/Game/ALS/Interfaces/BPI_AnimationBlueprintInteraface` and add it to `${ABP_ASSET}`. Declare the method displayed as `Recieve Equiped Gun` with one `EquipedGun: E_Guns` input and no outputs. Add the receiver and an AnimInstance enum property defaulting to UnArmed in category Guns. Preserve the display spelling. The character profile selector in CORE02 owns the live value and the compat receiver remains available to adapters.

```yaml
graph: "${ABP_ASSET}.EventGraph"
section: ReceiveSelection
purpose: Mirror the selection for later animation logic.
evidence: frame_verified
nodes:
  N1: {type: Event Recieve Equiped Gun, interface: BPI_AnimationBlueprintInteraface}
  N2: {type: Set Equiped Gun}
exec:
  - N1.Then -> N2.Execute
data:
  - N1.Equiped Gun -> N2.Equiped Gun
notes:
  - "[COURSE_LITERAL] End after Set. The temporary enum-to-string and Print String are removed."
  - "[HOOK:EquipedGunChanged] Compatibility receiver only. The linked-class selector reads the authoritative Character enum."
```

```yaml
graph: "${ABP_ASSET}.GetCharacterMovement"
purpose: Expose the owner's CharacterMovementComponent from a Property Access path.
evidence: frame_verified
nodes:
  N1: {type: Function Entry}
  N2: {type: Property Access, path: TryGetPawnOwner.GetMovementComponent}
  N3: {type: Cast To CharacterMovementComponent}
  N4: {type: Return Node}
  N5: {type: Return Node, inputs: {Return Value: null}}
exec:
  - N1.Then -> N3.Execute
  - N3.Then -> N4.Execute
  - N3.Cast Failed -> N5.Execute
data:
  - N2.Return Value -> N3.Object
  - N3.As Character Movement Component -> N4.Return Value
notes:
  - "N2's blue output pin is unlabeled. N5 has the object output value left unconnected."
  - "[HOOK:CharacterMovementPropertyAccess] Later Property Access paths can resolve GetCharacterMovement.MaxWalkSpeed and GetCharacterMovement.Velocity."
```

Create the native `Blueprint Thread Safe Update Animation` override and expose `[HOOK:ThreadSafeMovementUpdate]` at its entry. Add `[HOOK:BasePoseResult]` at the host's final `Output Pose.Result` pin. CORE02 supplies both consumers. The base class can compile before the pose provider is attached.

## VERIFY

- [A] Read back Level01's maps, override, default pawn and mesh/skeleton/Anim Class references. Compile the map's Character, AnimBP and interface and inspect the exact interface event signature.
- [A] Read back action types, ordered modifiers and context priority. Verify the camera hierarchy, probe and offset. Verify the pure movement accessor returns an unset reference on a failed cast.
- [M] In local PIE verify possession, feet/forward alignment and the 500 cm resting boom. Move with each WASD key at several yaw angles. Verify vertical mouse input is negated once and horizontal look follows mouse X.
