# OPT01 Attach weapon props and solve hand IK

## META

```yaml
spec: UE5-SPEC/2.0
id: OPT01
required: false
domain: weapon_equip_and_hand_ik
source_episodes: [191, 192, 193, 194, 195, 196, 197, 198]
target_engine: "UE 5.4+"
profile_mode: parameterized
```

## REQUIRES

- CORE01 provides cmp.character, Mesh (CharacterMesh0), SpringArm and anim.host.base. CORE01 also owns the IA_SwitchWeapon and imc.als assets and the E_Guns type. CORE02 owns the selector for EquipedGun, the linked classes and [HOOK:AfterPoseProfileChanged]. Read the selected profile at the hook.
- CORE06 provides Rotate Root Bone. CORE09 provides [HOOK:FootPlacementComponentPose]. Course bindings are `${CHAR_BP}=BP_LyraCharacter`, `${SKEL_MESH}=SKM_Manny`, `${SKELETON}=SK_Mannequin` and `${ABP_ASSET}=ABP_Base`.
- Bind `${BONE_STOW_PISTOL}=thigh_r`, `${BONE_STOW_RIFLE}=spine_04`, `${BONE_WEAPON_R}=weapon_r`, `${BONE_HAND_R}=hand_r`, `${BONE_HAND_L}=hand_l`, `${BONE_LOWERARM_R}=lowerarm_r`, `${BONE_LOWERARM_L}=lowerarm_l`, `${BONE_IK_GUN}=ik_hand_gun`, `${BONE_IK_HAND_R}=ik_hand_r`, and `${BONE_IK_HAND_L}=ik_hand_l`. Both IK hand effectors must follow the mapped IK gun bone. Equivalent weapon and IK tracks are required in a replacement profile.

## PROVIDES

- cmp.weapon.pistol and cmp.weapon.rifle, the three Character sockets, `S_Sockets`, `ChangeWeapon()` and [HOOK:AfterWeaponAttachmentChanged].
- `VB weapon_r_hand_l`, the component-space hand chain and [HOOK:WeaponHandControlAlphas].

## ASSETS_USED

- Optional anim sequence bindings. `opt.weapon.pistol.animation`, `opt.weapon.rifle.animation`.
- Optional blueprint struct bindings. `opt.weapon.sockets_struct`.
- Optional material bindings. `opt.weapon.pistol.material`, `opt.weapon.rifle.material`.
- Optional physics asset bindings. `opt.weapon.pistol.physics`, `opt.weapon.rifle.physics`.
- Optional skeletal mesh bindings. `opt.weapon.pistol.mesh`, `opt.weapon.rifle.mesh`.
- Optional skeleton bindings. `opt.weapon.pistol.skeleton`, `opt.weapon.rifle.skeleton`.
- Optional texture bindings. `opt.weapon.pistol.aorm`, `opt.weapon.pistol.diffuse`, `opt.weapon.pistol.normal`, `opt.weapon.rifle.aorm`, `opt.weapon.rifle.diffuse`, `opt.weapon.rifle.normal`.
- Shared CORE assets. Reuse the existing CORE-owned packages. `core.abp.base`, `core.aim_offset.rifle`, `core.anim.pistol_idle_ads`, `core.anim.rifle_idle_ads`, `core.bp.character`, `core.characters.abp_manny_postprocess`, `core.characters.sk_mannequin`, `core.characters.skm_manny`, `core.crouch.unarmed.walk_fwd_pivot`.

## SPEC

### 1. Import and finish the weapon packages

[COURSE_LITERAL] Create `/Game/ALS/SkeletalMeshes` and drag in the archive's `Pistol` and `Rifle` folders, preserving each FBX and PNG basename. At 191 03:21 the shared import dialog shows `Skeletal Mesh` and `Import Mesh` enabled, `Import Content Type = Geometry and Skinning Weights`, and `Skeleton = None`. Use `Import All`. `Import Animations` is on with `Animation Length = Exported Time`. Import translation and rotation are zero, uniform scale is 1.0, `Convert Scene` is on, and `Force Front XAxis` and `Convert Scene Unit` are off. `Search Location = Local`, `Material Import Method = Create New Materials`, and the disabled `Import Textures` control is checked. The imported folders each contain a mesh, skeleton, animation sequence, physics asset, material, and three textures. Advanced FBX options are `unobserved`. Start from importer defaults for those options and compare the resulting folder content and mesh/grip axes.

[COURSE_LITERAL] In each generated material add the missing AORM Texture Sample and connect its independent channels. Keep the import's color and normal wiring. The pistol material displays Surface, Opaque and Default Lit, with Two Sided off. Rename the two material assets to `M_Weapon_Pistol` and `M_Weapon_Rifle`. Verify final mesh material Element 0 against the assigned asset. Evidence is 191 03:45-06:10 with component readback in 194 03:57 and 04:13.

```yaml
graph: M_Weapon_Pistol.Material Graph
purpose: Apply the imported color and normal maps and the packed surface channels.
evidence: frame_verified
nodes:
  N1: {type: Texture Sample, texture: T_Pistol_D, existing: true, inputs: {UVs: 0}}
  N2: {type: Texture Sample, texture: T_Pistol_N, existing: true, inputs: {UVs: 0}}
  N3: {type: Texture Sample, texture: T_Pistol_AORM, inputs: {UVs: 0}}
  N4: {type: Material Output, existing: true}
exec: []
data:
  - N1.RGB -> N4.Base Color
  - N2.RGB -> N4.Normal
  - N3.R -> N4.Ambient Occlusion
  - N3.G -> N4.Roughness
  - N3.B -> N4.Metallic
```

```yaml
graph: M_Weapon_Rifle.Material Graph
purpose: Apply the imported color and normal maps and the packed surface channels.
evidence: frame_verified
nodes:
  N1: {type: Texture Sample, texture: T_Rifle_D, existing: true, inputs: {UVs: 0}}
  N2: {type: Texture Sample, texture: T_Rifle_Combined_N, existing: true, inputs: {UVs: 0}}
  N3: {type: Texture Sample, texture: T_Rifle_AORM, inputs: {UVs: 0}}
  N4: {type: Material Output, existing: true}
exec: []
data:
  - N1.RGB -> N4.Base Color
  - N2.RGB -> N4.Normal
  - N3.R -> N4.Ambient Occlusion
  - N3.G -> N4.Roughness
  - N3.B -> N4.Metallic
```

### 2. Author three Skeleton sockets

[COURSE_LITERAL] On `${SKELETON}`, use Add Socket on the listed parent bone. These are Skeleton sockets shared by compatible meshes. All vectors are in editor display order X, Y, Z. Location is in cm and rotation in degrees. The two stow transforms are frame-verified to the rounded precision below. Trailing digits clipped by the UI are `unobserved`.

| Socket | Parent profile binding | Relative Location | Relative Rotation | Relative Scale | Force Always Animated |
|---|---|---|---|---|---|
| `PistolUnEquipe` | `${BONE_STOW_PISTOL}` | (0.892, 5.056, 12.438) | (180.000, -80.000, 79.999) | (1, 1, 1) | true |
| `RifleUnEquipe` | `${BONE_STOW_RIFLE}` | (22.095, -18.892, 20.139) | (140.000, 0.000, -80.003) | (1, 1, 1) | true |
| `WeaponEquiped` | `${BONE_WEAPON_R}` under `${BONE_HAND_R}` | unobserved | unobserved | unobserved | unobserved |

- At 192 02:25 and 03:57-04:02 the pistol sits on the outer right thigh with its barrel down, and the rifle lies diagonally across the back. Use Add Preview Asset and `MM_Unarmed_Crouch_Walk_Fwd_Pivot` to check clearance as the pelvis and spine move. Use the rounded values as seeds and fit against these landmarks for a different mesh.
- At 193 02:17-03:33 the same equipped socket is previewed first with `SK_Pistol` in `MM_Pistol_Idle_ADS` and then with `SK_Rifle` in `MM_Rifle_Idle_ADS`. At 02:46.6-02:48.0 the rotation gizmo progresses through -70, -80 and -90 degrees before release. The selected ring is the blue ring in the world-aligned viewport gizmo. Use the observed -90-degree gizmo delta as an initial course-profile fit and inspect the resulting local socket transform. `evidence: unobserved` for the precise final transform. Start with a zero offset and unit scale, rotate the pivot to seat the grip in the right palm with the prop forward in the ADS pose, and cross-check the same socket against both clips. For deterministic fitting with substitute props, align the weapon's grip frame in mesh space to its desired grip frame in character component space, then express the solved mesh transform relative to `${BONE_WEAPON_R}`. Read back and save that profile-specific socket transform.
- Add Preview Asset entries are editor preview attachments. The course uses a single rifle preview at the equipped socket by episode 198. Runtime attachment is established by the Character components below.

### 3. Create the socket struct and configure the Character

[COURSE_LITERAL] In `/Game/ALS/Struct`, create the Blueprint Structure `S_Sockets`. Add three scalar `Name` members in order. Set their defaults by copying the Skeleton socket names exactly. Evidence is 194 01:23 and 02:25.

| Struct member | Break S_Sockets output | Default Name |
|---|---|---|
| `PistolUnEquiped` | `Pistol Un Equiped` | `PistolUnEquipe` |
| `RifleUnEquiped` | `Rifle Un Equiped` | `RifleUnEquipe` |
| `WeaponEquiped` | `Weapon Equiped` | `WeaponEquiped` |

Under `BP_LyraCharacter.Mesh`, create `Pistol` and `Rifle` as Skeletal Mesh Components. Assign `SK_Pistol` and `SK_Rifle`. Use `PistolUnEquipe` and `RifleUnEquipe` respectively as Parent Socket. Relative location and rotation are zero and scale is (1, 1, 1). Both details panels show `Animation Mode = Use Animation Blueprint`, `Anim Class = None`, and `Disable Post Process Blueprint = false`. Save and compile. The imported prop sequences are present as assets. The component settings select no runtime prop AnimBP here.

### 4. Attach the props after stance selection

Use the selector supplied by CORE02. [HOOK:AfterPoseProfileChanged] fires once after the three valid profile branches converge on UpdateGate. Attach the props at that point. When OPT05 is installed it owns the shared continuation and invokes the existing Change Weapon exactly once. Read EquipedGun inside the course function.

Create a local `Sockets` variable of type `S_Sockets` in `ChangeWeapon`. Read the struct defaults. Each row of the switch executes two attachments, pistol first and rifle second. The enum switch formats the first pin as `Un Armed`. Attach booleans are left open. Evidence is 195 01:45-05:12 and the runtime check immediately afterward.

```yaml
graph: BP_LyraCharacter.ChangeWeapon
purpose: Move the existing pistol and rifle components between the stow and equipped sockets.
evidence: frame_verified
variables:
  Sockets: {scope: local, type: S_Sockets, default: asset defaults}
nodes:
  N1: {type: Function Entry, name: Change Weapon}
  N2: {type: Get EquipedGun, pure: true, existing: true}
  N3: {type: Switch on E_Guns, outputs: [Un Armed, Pistol, Rifle]}
  N4: {type: Get Sockets, pure: true}
  N5: {type: Break S_Sockets, pure: true}
  N6: {type: Get Pistol, pure: true}
  N7: {type: Get Mesh, pure: true}
  N8: {type: Attach Component To Component, inputs: {Location Rule: Snap to Target, Rotation Rule: Snap to Target, Scale Rule: Snap to Target, Weld Simulated Bodies: true}}
  N9: {type: Get Sockets, pure: true}
  N10: {type: Break S_Sockets, pure: true}
  N11: {type: Get Rifle, pure: true}
  N12: {type: Get Mesh, pure: true}
  N13: {type: Attach Component To Component, inputs: {Location Rule: Snap to Target, Rotation Rule: Snap to Target, Scale Rule: Snap to Target, Weld Simulated Bodies: true}}
  N14: {type: Get Sockets, pure: true}
  N15: {type: Break S_Sockets, pure: true}
  N16: {type: Get Pistol, pure: true}
  N17: {type: Get Mesh, pure: true}
  N18: {type: Attach Component To Component, inputs: {Location Rule: Snap to Target, Rotation Rule: Snap to Target, Scale Rule: Snap to Target, Weld Simulated Bodies: true}}
  N19: {type: Get Sockets, pure: true}
  N20: {type: Break S_Sockets, pure: true}
  N21: {type: Get Rifle, pure: true}
  N22: {type: Get Mesh, pure: true}
  N23: {type: Attach Component To Component, inputs: {Location Rule: Snap to Target, Rotation Rule: Snap to Target, Scale Rule: Snap to Target, Weld Simulated Bodies: true}}
  N24: {type: Get Sockets, pure: true}
  N25: {type: Break S_Sockets, pure: true}
  N26: {type: Get Pistol, pure: true}
  N27: {type: Get Mesh, pure: true}
  N28: {type: Attach Component To Component, inputs: {Location Rule: Snap to Target, Rotation Rule: Snap to Target, Scale Rule: Snap to Target, Weld Simulated Bodies: true}}
  N29: {type: Get Sockets, pure: true}
  N30: {type: Break S_Sockets, pure: true}
  N31: {type: Get Rifle, pure: true}
  N32: {type: Get Mesh, pure: true}
  N33: {type: Attach Component To Component, inputs: {Location Rule: Snap to Target, Rotation Rule: Snap to Target, Scale Rule: Snap to Target, Weld Simulated Bodies: true}}
exec:
  - N1.Then -> N3.Execute
  - N3.Un Armed -> N8.Execute
  - N8.Then -> N13.Execute
  - N3.Pistol -> N18.Execute
  - N18.Then -> N23.Execute
  - N3.Rifle -> N28.Execute
  - N28.Then -> N33.Execute
data:
  - N2.Equiped Gun -> N3.Selection
  - N4.Sockets -> N5.S Sockets
  - N5.Pistol Un Equiped -> N8.Socket Name
  - N6.Pistol -> N8.Target
  - N7.Mesh -> N8.Parent
  - N9.Sockets -> N10.S Sockets
  - N10.Rifle Un Equiped -> N13.Socket Name
  - N11.Rifle -> N13.Target
  - N12.Mesh -> N13.Parent
  - N14.Sockets -> N15.S Sockets
  - N15.Weapon Equiped -> N18.Socket Name
  - N16.Pistol -> N18.Target
  - N17.Mesh -> N18.Parent
  - N19.Sockets -> N20.S Sockets
  - N20.Rifle Un Equiped -> N23.Socket Name
  - N21.Rifle -> N23.Target
  - N22.Mesh -> N23.Parent
  - N24.Sockets -> N25.S Sockets
  - N25.Pistol Un Equiped -> N28.Socket Name
  - N26.Pistol -> N28.Target
  - N27.Mesh -> N28.Parent
  - N29.Sockets -> N30.S Sockets
  - N30.Weapon Equiped -> N33.Socket Name
  - N31.Rifle -> N33.Target
  - N32.Mesh -> N33.Parent
```

### 5. Add the virtual bone and the final hand pose controls

[COURSE_LITERAL] On `${SKELETON}`, use Add Virtual Bone on `${BONE_WEAPON_R}` and select `${BONE_HAND_L}` as target. Keep the generated name `VB weapon_r_hand_l` for the course profile. A replacement profile binds `${VB_WEAPON_TO_HAND_L}` to the virtual bone it generates from the mapped source and target. The editor derives the reference transform from the two bones. Evidence is 198 02:38-03:08.

In `${ABP_ASSET}.AnimGraph`, insert this chain on [HOOK:FootPlacementComponentPose], between the existing local-to-component conversion of the Rotate Root Bone pose and Foot Placement. CORE09 retains its Foot Placement, Leg IK and Component To Local tail. The existing aim and root-yaw evaluation supplies the input pose. The bone mappings in REQUIRES resolve the node properties. The left solver reads the newly copied effector, with its joint target still at the left lower arm. `Take Rotation from Effector Space` is off on both solvers. The `Copy Bone` rotation setting applies to the effector bone itself. Evidence is 196 00:28-00:52 and 05:18-06:06, 197 03:22-04:13 and 05:58, and 198 03:59-04:16.

```yaml
graph: "${ABP_ASSET}.AnimGraph"
section: Final hand IK after root yaw
purpose: Keep the support-hand effector in the weapon bone frame and solve both arm chains.
evidence: inferred
nodes:
  N1: {type: Rotate Root Bone, existing: true}
  N2: {type: Local To Component, existing: true}
  N3:
    type: Hand IK Retargeting
    inputs: {Alpha: 1.0, Hand FKWeight: 1.0}
  N4:
    type: Copy Bone
    inputs: {Alpha: 1.0, Copy Translation: true, Copy Rotation: true, Copy Scale: false}
  N5:
    type: Two Bone IK
    inputs: {Alpha: 1.0, Effector Location: [0.0, 0.0, 0.0], Joint Target Location: [0.0, 0.0, 0.0]}
  N6:
    type: Two Bone IK
    inputs: {Alpha: 1.0, Effector Location: [0.0, 0.0, 0.0], Joint Target Location: [0.0, 0.0, 0.0]}
  N7: {type: Foot Placement, existing: true}
details:
  N3:
    Right Hand FK: "${BONE_HAND_R}"
    Left Hand FK: "${BONE_HAND_L}"
    Right Hand IK: "${BONE_IK_HAND_R}"
    Left Hand IK: "${BONE_IK_HAND_L}"
    IKBones to Move: ["${BONE_IK_GUN}"]
    LOD Threshold: -1
  N4:
    Source Bone: "${VB_WEAPON_TO_HAND_L}"
    Target Bone: "${BONE_IK_HAND_L}"
    Control Space: Component Space
    LOD Threshold: -1
  N5:
    IKBone: "${BONE_HAND_R}"
    Effector Location Space: Bone Space
    Effector Target: "${BONE_IK_HAND_R}"
    Joint Target Location Space: Bone Space
    Joint Target: "${BONE_LOWERARM_R}"
    Take Rotation from Effector Space: false
    Maintain Effector Rel Rot: false
    Allow Stretching: false
    Start Stretch Ratio: 1.0
    Max Stretch Scale: 1.2
    Allow Twist: true
    Enable Debug Draw: false
  N6:
    IKBone: "${BONE_HAND_L}"
    Effector Location Space: Bone Space
    Effector Target: "${BONE_IK_HAND_L}"
    Joint Target Location Space: Bone Space
    Joint Target: "${BONE_LOWERARM_L}"
    Take Rotation from Effector Space: false
    Maintain Effector Rel Rot: false
    Allow Stretching: false
    Start Stretch Ratio: 1.0
    Max Stretch Scale: 1.2
    Allow Twist: true
    Enable Debug Draw: false
exec: []
data:
  - N1.Pose -> N2.Pose
  - N2.Pose -> N3.Component Pose
  - N3.Pose -> N4.Component Pose
  - N4.Pose -> N5.Component Pose
  - N5.Pose -> N6.Component Pose
  - N6.Pose -> N7.Component Pose
notes:
  - "[HOOK:WeaponHandControlAlphas] Use 1.0 at all four Alpha pins when OPT02 is omitted. OPT02 owns the four effective Alpha sources when installed."
  - "[HOOK:FootPlacementComponentPose] Preserve the CORE09 tail downstream of N7."
```

### Validate the course profile

Use the course profile and equipped preview to check the sockets against both aim poses. The optional inspection camera in episode 198 uses a 450.0 cm arm and Socket Offset (176.39252, 130.53686, 40.0). Apply that framing in the preview. Runtime aim camera remains CORE-owned.

For a composed Character, expose ChangeWeapon on an adapter accepting the selected E_Guns and host Mesh. Keep the two persistent props and three attachment outcomes. The optional pose provider passes through the component pose when the profile lacks the equivalent IK bindings. [HOOK:AfterWeaponAttachmentChanged] is the outgoing exec of Change Weapon.

## VERIFY

- [A] Check package names and mesh Element 0 materials. Inspect all five material links, search for separate skeletons per prop, and check the archive-member binding in the asset catalog.
- [A] Read back the Character component hierarchy, the three exact socket defaults in `S_Sockets`, and both branch targets in each enum case. Verify all location, rotation and scale rules read `Snap to Target`. After changing stance, inspect both components' parent and socket names.
- [A] Compare the final AnimGraph chain, each bone-space target and each offset. With OPT02 omitted, all four alphas read 1.0. Confirm the virtual bone's source and target using the Skeleton editor.
- [M] Start in unarmed with the pistol on the thigh and the rifle on the back. Exercise 1, 2, 3, then 2 and 1 to test both swap directions and repeated selection. Check each prop has one attachment to the Character mesh and that the overlay pose agrees with the selected prop.
- [M] In `Level01`, compare pitch extrema and turns on the spot, then repeat while walking, crouching, and running. Observe the left hand on the relevant grip surface and the right hand attached to its prop. F8 ejects for close inspection. Restore the full pose chain after any diagnostic bypass.
- [A] Check that the host still evaluates Foot Placement and Leg IK after both hand solvers. Disable the optional provider and confirm the CORE09 input is restored.
