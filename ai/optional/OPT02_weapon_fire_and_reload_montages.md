# OPT02 Play character and prop fire and reload animations

## META

```yaml
spec: UE5-SPEC/2.0
id: OPT02
required: false
domain: weapon_fire_and_reload_montages
source_episodes: [201, 202, 203, 204, 205, 206, 207, 208, 209, 210, 211]
target_engine: "UE 5.4+"
profile_mode: parameterized
```

## REQUIRES

- CORE01 provides cmp.character, anim.host.base, imc.als and [HOOK:InputContextRegistered]. CORE02 owns `EquipedGun`, `CurrentGate` and [HOOK:LocomotionPose]. CORE07 supplies `Crouching` in `E_Gate`.
- CORE09 supplies anim.layer.aim_offset and [HOOK:AimOffsetPose]. CORE10 supplies anim.slot.combat_upperbody and [HOOK:ExternalCombatPose] for the downstream external slot.
- OPT01 supplies the prop components, `ChangeWeapon` and [HOOK:WeaponHandControlAlphas]. Bind `${PISTOL_SKELETON}=SK_Pistol_Skeleton` and `${RIFLE_SKELETON}=SK_Rifle_Skeleton`. Keep OPT01's hand profile bindings.

## PROVIDES

- Digital `IA_Fire` and `IA_Reload`, course mapping additions or imc.als.combat, the shared `CanFire` Boolean and timer delegates.
- Four character Montages, four direct prop playback bindings, `LocomotionSMSaved`, `ALSUpperBody`, `DisableLeftHandIK`, anim.slot.weapon_preaim_additive and anim.slot.weapon_reload.
- [HOOK:WeaponFireInputEligible], [HOOK:BeforeWeaponFireCooldown], [HOOK:WeaponFireCooldown] and [HOOK:AfterWeaponPropFire].

## ASSETS_USED

- Optional anim montage bindings. `opt20.montage.pistol_fire`, `opt20.montage.pistol_reload`, `opt20.montage.rifle_fire`, `opt20.montage.rifle_reload`.
- Optional anim sequence bindings. `opt20.anim.mm_pistol_fire`, `opt20.anim.mm_pistol_reload`, `opt20.anim.mm_rifle_fire`, `opt20.anim.mm_rifle_reload`, `opt20.anim.weap_pistol_fire`, `opt20.anim.weap_pistol_reload`, `opt20.anim.weap_rifle_fire`, `opt20.anim.weap_rifle_reload`.
- Optional curve compression settings bindings. `opt20.compression.default_curve`.
- Optional input action bindings. `opt20.input.fire`, `opt20.input.reload`.
- Optional input mapping context bindings. `opt20.input.combat_context`.
- Optional skeletal mesh bindings. `opt.weapon.pistol.mesh`, `opt.weapon.rifle.mesh`.
- Optional skeleton bindings. `opt.weapon.pistol.skeleton`, `opt.weapon.rifle.skeleton`.
- Shared CORE assets. Reuse the existing CORE-owned packages. `core.abp.base`, `core.bp.character`, `core.characters.abp_manny_postprocess`, `core.characters.sk_mannequin`, `core.characters.skm_manny`, `core.pivot.bone_compression`, `core.pivot.frame_stripping`.

## SPEC

### 1. Import sequences (201 01:17-03:15)

Create `Gun` under each course animation family, `/Game/ALS/Animations/Pistol` and `/Game/ALS/Animations/Rifle`. This is the course binding of `${ANIM_ROOT}`. Import the eight named FBX members from the archive recorded in the asset catalog, using animation-only batches by Skeleton. Map the source name directly to the sequence package basename.

| Destination under `${ANIM_ROOT}` | Animation sequences | Skeleton |
| --- | --- | --- |
| `Pistol/Gun` | `MM_Pistol_Fire`, `MM_Pistol_Reload` | `${SKELETON}` |
| `Pistol/Gun` | `Weap_Pistol_Fire`, `Weap_Pistol_Reload` | `${PISTOL_SKELETON}` |
| `Rifle/Gun` | `MM_Rifle_Fire`, `MM_Rifle_Reload` | `${SKELETON}` |
| `Rifle/Gun` | `Weap_Rifle_Fire`, `Weap_Rifle_Reload` | `${RIFLE_SKELETON}` |

- `frame_verified` in the visible FBX Import Options. `Animation Length = Exported Time`. Import Translation and Import Rotation are each `(0.0, 0.0, 0.0)`. Import Uniform Scale is `1.0`. `Convert Scene` is on. `Force Front XAxis` and `Convert Scene Unit` are off. Choose the corresponding existing Skeleton, then `Import All` within the matched batch.
- Collapsed import options are `unobserved`. Use the equivalent animation-only import defaults on the target engine, then read back Skeleton, frame count, playback time and pose from each sequence. Author replacements as matching character/prop pairs with corresponding visible recoil or magazine motion at the same normalized times.

### 2. Asset settings for playback (204-206, 208, 211)

- On both `MM_*_Fire` sequences, set `Additive Anim Type = Mesh Space`, `Base Pose Type = Selected animation frame`, `Base Pose Animation` to the same sequence, and `Ref Frame Index = 0`. `EnableRootMotion` and `Force Root Lock` are off. Root Motion Root Lock is `Ref Pose`. Evidence is `frame_verified` at 204 01:22 and 01:59.
- The two character reload clips use their authored non-additive pose, with the curve in step 5. The non-additive choice is `inferred` from full-pose previews, the unedited source sequence setup and their use as the overlay pose in the masked blend. Confirm this at sequence readback.
- On the four `Weap_*` sequences, set `Force Root Lock = true`. Observed values are `EnableRootMotion = false`, `Root Motion Root Lock = Ref Pose`, `Use Normalized Root Motion Scale = true`, and `Additive Anim Type = No additive`. Evidence is `frame_verified` at 206 01:35 and 03:09 and 208 05:09 and 05:28.
- [COURSE_LITERAL] The course registers ALS.FullBodyAdditivePreAim and moves UpperBody from DefaultGroup to ALS. Save the Skeleton slot registry. The table lists the course Montage bindings.

[inferred] For composition with CORE10, preserve anim.slot.combat_upperbody (DefaultGroup.UpperBody) and bind `${COMBAT_RELOAD_SLOT}` to ALS.CourseReloadUpperBody. Use that same optional reload slot in both reload Montages and the pre-aim Slot node. For a literal course-only host bind it to ALS.UpperBody and move the unique UpperBody slot accordingly. Both OPT02 slots stay in group ALS. Keep the downstream [HOOK:ExternalCombatPose] and traversal pose in their CORE10 positions when composing.
- Use Create Anim Montage from each matching `MM_*` sequence. Store the four Montages alongside their source clips, which is the course binding of `${MONTAGE_ROOT}`. The original timeline shows one segment and one section named `Default` starting at 0. The fire Montages and the baseline reload Montages have an empty Notifies track 1. OPT03 supplies the effective reload point notifies when installed.

| Montage | Segment | Slot | Clip extent at 30 fps | Blend In | Blend Out |
| --- | --- | --- | --- | --- | --- |
| `AM_MM_Pistol_Fire` | `MM_Pistol_Fire` | `ALS.FullBodyAdditivePreAim` | 20 frames | 0.0 s, Linear | 0.3 s, Cubic |
| `AM_MM_Rifle_Fire` | `MM_Rifle_Fire` | `ALS.FullBodyAdditivePreAim` | 16 frames | 0.0 s, Linear | 0.3 s, Cubic |
| `AM_MM_Pistol_Reload` | `MM_Pistol_Reload` | `ALS.UpperBody` | 60 frames | 0.1 s, Hermite-Cubic InOut | 0.35 s, Hermite-Cubic InOut |
| `AM_MM_Rifle_Reload` | `MM_Rifle_Reload` | `ALS.UpperBody` | 66 frames | 0.1 s, Hermite-Cubic InOut | 0.35 s, Hermite-Cubic InOut |

Blend setup is `frame_verified` at 205 05:26, 206 00:36-00:43, 208 02:15 and 04:57-04:59. Use `Standard` blend mode, no custom curve, no blend profiles, `Blend Out Trigger Time = -1.0`, `Enable Auto Blend Out = true`, and Montage `Rate Scale = 1.0`, `Loop = false`. The Montage-level Curves list has no authored keys in the displayed timelines.

Segment Details and Montage Sections association readback are `unobserved`. Reproduce the generated single-sequence segment from start position 0, full source interval (animation start 0, animation end = sequence play length), play rate 1 and one loop count. This derivation follows the full-span timeline and absence of manual trim or rate changes. For the imported clips the expected end time is sampled-frame count divided by 30 (respectively `20/30`, `16/30`, `60/30`, `66/30` seconds). Confirm with the generated asset Details. Let `Default` end naturally with no next section. For substitutes use the actual imported duration and check that the prop clip synchronizes to the displayed character pose.

### 3. Enhanced Input and character playback (202-204, 206-208)

Create `IA_Fire` and `IA_Reload` at `/Game/ALS/Inputs/InputActions`. For both, `Value Type = Digital (bool)`, Triggers and Modifiers arrays empty, `Trigger when Paused = false`, `Reserve All Mappings = false`, `Consume Lower Priority Enhanced Input Mappings = true`, `Consumes Action and Axis Mappings = false`, and `Player Mappable Key Settings = None`. The visible action values are `frame_verified`. Map `IA_Fire` to `Left Mouse Button` and `IA_Reload` to keyboard `R` in existing `IMC_ALS`. The key-row Triggers and Modifiers are collapsed (`evidence: unobserved`). Use the empty arrays on the fresh mappings and check their expanded Details. Confirm `Triggered` repeats while held and `Started` occurs once when pressed. For the composed input contract, put these two mappings only in IMC_ALSCombat at priority 5, registered for the local player after [HOOK:InputContextRegistered]. Clear that context when the owning pawn is unpossessed. Keep IA_SwitchWeapon and movement in CORE01's IMC_ALS. For course-literal input, map both actions in IMC_ALS only.

[HOOK:WeaponFireInputEligible] is the post-gait exec before the weapon switch. The successful weapon branches expose [HOOK:BeforeWeaponFireCooldown] on CanFire.True, [HOOK:WeaponFireCooldown] on the existing timer inputs and [HOOK:AfterWeaponPropFire] after the prop sequence starts. The reload graph is the effective playback route with OPT05 omitted. With OPT05 enabled, use its guarded route and completion chain with these same assets. OPT05 also owns the switch-time gate reset and spend check when installed.

In `${CHAR_BP}`, create `CanFire` as a Boolean with default true, category `Default`, and replication `None`. It is shared by both fire branches. Each accepted fire press or held-input evaluation starts the one-shot reset timer and immediately starts paired playback. The timer callback only sets `CanFire` true. The shared Boolean is used across weapon changes. OPT05 sets it true on the switch continuation. No player state, movement mode or right mouse key is read directly by this event path. Right mouse aiming can affect the existing gait producer.

```yaml
graph: BP_LyraCharacter.EventGraph
section: Fire
purpose: Gate fire playback by gait, equipped weapon and the shared cooldown.
evidence: frame_verified
nodes:
  N1: {type: EnhancedInputAction IA_Fire, outputs: [Triggered]}
  N2: {type: Get CurrentGate, existing: true, outputs: [Current Gate]}
  N3: {type: Switch on E_Gate, outputs: [Walking, Jogging, Crouching]}
  N4: {type: Get EquipedGun, existing: true, outputs: [Equiped Gun]}
  N5: {type: Switch on E_Guns, outputs: [Un Armed, Pistol, Rifle]}
  N6: {type: Get CanFire, outputs: [Can Fire]}
  N7: {type: Branch}
  N8: {type: Set CanFire, inputs: {Can Fire: false}}
  N9: {type: Set Timer by Event, inputs: {Time: 0.5, Looping: false}}
  N10: {type: Custom Event, name: PistolCanFire, outputs: [Then, Delegate]}
  N11: {type: Set CanFire, inputs: {Can Fire: true}}
  N12: {type: Get Mesh, existing: true, outputs: [Mesh]}
  N13: {type: Play Montage, inputs: {Montage to Play: AM_MM_Pistol_Fire, Play Rate: 1.0, Starting Position: 0.0, Starting Section: None}}
  N14: {type: Get Pistol, existing: true, outputs: [Pistol]}
  N15: {type: Play Animation, class: USkeletalMeshComponent, inputs: {New Anim to Play: Weap_Pistol_Fire, Looping: false}}
  N16: {type: Get CanFire, outputs: [Can Fire]}
  N17: {type: Branch}
  N18: {type: Set CanFire, inputs: {Can Fire: false}}
  N19: {type: Set Timer by Event, inputs: {Time: 0.2, Looping: false}}
  N20: {type: Custom Event, name: RifleCanFire, outputs: [Then, Delegate]}
  N21: {type: Set CanFire, inputs: {Can Fire: true}}
  N22: {type: Get Mesh, existing: true, outputs: [Mesh]}
  N23: {type: Play Montage, inputs: {Montage to Play: AM_MM_Rifle_Fire, Play Rate: 1.0, Starting Position: 0.0, Starting Section: None}}
  N24: {type: Get Rifle, existing: true, outputs: [Rifle]}
  N25: {type: Play Animation, class: USkeletalMeshComponent, inputs: {New Anim to Play: Weap_Rifle_Fire, Looping: false}}
exec:
  - N1.Triggered -> N3.Execute
  - N3.Walking -> N5.Execute
  - N3.Crouching -> N5.Execute
  - N5.Pistol -> N7.Execute
  - N7.True -> N8.Execute
  - N8.Then -> N9.Execute
  - N9.Then -> N13.Execute
  - N10.Then -> N11.Execute
  - N13.Then -> N15.Execute
  - N5.Rifle -> N17.Execute
  - N17.True -> N18.Execute
  - N18.Then -> N19.Execute
  - N19.Then -> N23.Execute
  - N20.Then -> N21.Execute
  - N23.Then -> N25.Execute
data:
  - N2.Current Gate -> N3.Selection
  - N4.Equiped Gun -> N5.Selection
  - N6.Can Fire -> N7.Condition
  - N10.Delegate -> N9.Event
  - N12.Mesh -> N13.In Skeletal Mesh Component
  - N14.Pistol -> N15.Target
  - N16.Can Fire -> N17.Condition
  - N20.Delegate -> N19.Event
  - N22.Mesh -> N23.In Skeletal Mesh Component
  - N24.Rifle -> N25.Target
notes:
  - "Leave Jogging, Un Armed, the two Branch False pins and the timer handles open."
  - "Then is the top unlabeled exec out of Play Montage. On Completed, On Blend Out, On Interrupted, On Notify Begin and On Notify End stay open."
  - "Use the final playback edges in place of Print String diagnostics."
```

```yaml
graph: BP_LyraCharacter.EventGraph
section: Reload
purpose: Play the pair of reload animations for the equipped weapon on press.
evidence: frame_verified
nodes:
  N1: {type: EnhancedInputAction IA_Reload, outputs: [Started]}
  N2: {type: Get EquipedGun, existing: true, outputs: [Equiped Gun]}
  N3: {type: Switch on E_Guns, outputs: [Un Armed, Pistol, Rifle]}
  N4: {type: Get Mesh, existing: true, outputs: [Mesh]}
  N5: {type: Play Montage, inputs: {Montage to Play: AM_MM_Pistol_Reload, Play Rate: 1.0, Starting Position: 0.0, Starting Section: None}}
  N6: {type: Get Pistol, existing: true, outputs: [Pistol]}
  N7: {type: Play Animation, class: USkeletalMeshComponent, inputs: {New Anim to Play: Weap_Pistol_Reload, Looping: false}}
  N8: {type: Get Mesh, existing: true, outputs: [Mesh]}
  N9: {type: Play Montage, inputs: {Montage to Play: AM_MM_Rifle_Reload, Play Rate: 1.0, Starting Position: 0.0, Starting Section: None}}
  N10: {type: Get Rifle, existing: true, outputs: [Rifle]}
  N11: {type: Play Animation, class: USkeletalMeshComponent, inputs: {New Anim to Play: Weap_Rifle_Reload, Looping: false}}
exec:
  - N1.Started -> N3.Execute
  - N3.Pistol -> N5.Execute
  - N5.Then -> N7.Execute
  - N3.Rifle -> N9.Execute
  - N9.Then -> N11.Execute
data:
  - N2.Equiped Gun -> N3.Selection
  - N4.Mesh -> N5.In Skeletal Mesh Component
  - N6.Pistol -> N7.Target
  - N8.Mesh -> N9.In Skeletal Mesh Component
  - N10.Rifle -> N11.Target
notes:
  - "Un Armed stays open. This event has no CurrentGate switch or CanFire check."
  - "Use the immediate top exec out of Play Montage. All montage callbacks stay open."
```

Both Montage slots are in the same group. The observed graph has no explicit fire/reload arbitration branch and no cleanup wired to interruption. Same-group character Montage replacement is an `inferred` integration behavior to verify in the target engine by pressing fire or reload during active playback. Prop playback is on each prop component's own animation player. Character interruption imposes no authored stop on that component. For a composed host, defer action start while higher-priority traversal or death/ragdoll owns the relevant pose. The course path owns cooldown and playback, while optional consumers attach to the event edges above.

### 4. Upper-body mask and AnimGraph insertion (205, 209-210)

Create `ALSUpperBody` via Add Blend Mask on `${SKELETON}`. Start with the mask's zero weights and apply the following profile bindings. Each course bone literal is an example binding to the mannequin profile. `frame_verified` for displayed rows. Descendant expansion to undisplayed compatible bones is `inferred` from the visible traversal and left/right assignments.

| Bound group | Course mannequin binding | Weight |
| --- | --- | --- |
| Root, center of mass, foot IK, interaction, lower body | `root`, `center_of_mass`, `ik_foot_root`, `ik_foot_l`, `ik_foot_r`, `interaction`, thigh-to-foot chains | 0.0 |
| Hand IK chain | `${BONE_IK_HAND_ROOT}` = `ik_hand_root`, `ik_hand_gun`, `ik_hand_l`, `ik_hand_r` | 1.0 each |
| Pelvis | `${BONE_PELVIS}` = `pelvis` | 0.1 |
| Ordered spine chain | `spine_01`, `spine_02`, `spine_03`, `spine_04`, `spine_05` | 0.2, 0.3, 0.4, 0.5, 0.6 |
| Both clavicles and first neck | `clavicle_l`, `clavicle_r`, `neck_01` | 0.75 |
| Shoulder and arm descendants of both clavicles | clavicle out/scapula, arm, lowerarm, hand, all finger and metacarpal chains where present, wrist, twist and corrective bones, `weapon_l` and `weapon_r` | 1.0 |
| Pectoral branches | `clavicle_pec_l`, `clavicle_pec_r` | 1.0 |
| Exclusions | `VB weapon_r_hand_l`, `neck_02`, `head`, `spine_04_latissimus_l`, `spine_04_latissimus_r` | 0.0 |

For a different spine length assign progressively increasing weights from the pelvis through the upper spine and fit against the reload preview. For bones outside the mapped chains with weights `unobserved`, retain zero and add only arms/shoulder corrections that visibly follow the authored upper-body pose. Sockets inherit their parent bone motion. The visible `RifleUnEquipe` and `WeaponEquiped` rows receive no new mask weights of their own.

```yaml
graph: "${ABP_ASSET}.AnimGraph"
section: Locomotion to AimOffset
purpose: Layer reload onto the locomotion upper body, then apply additive fire before AimOffset.
evidence: frame_verified
nodes:
  N1: {type: State Machine, name: LocomotionSM, existing: true}
  N2: {type: Save Cached Pose, name: LocomotionSMSaved}
  N3: {type: Use Cached Pose, name: LocomotionSMSaved}
  N4: {type: Use Cached Pose, name: LocomotionSMSaved}
  N5: {type: Slot, inputs: {Slot Name: "${COMBAT_RELOAD_SLOT}"}, details: {Group: ALS}}
  N6:
    type: Layered blend per bone
    inputs: {Blend Weights 0: 1.0}
    "details": {Blend Mode: Blend Mask, Blend Masks: [ALSUpperBody], Mesh Space Rotation Blend: true, Mesh Space Scale Blend: false, Curve Blend Option: Override, Blend Root Motion Based on Root Bone: true}
  N7: {type: Slot, inputs: {Slot Name: FullBodyAdditivePreAim}, details: {Group: ALS}}
  N8: {type: Linked Anim Layer, name: AimOffset, existing: true, details: {Layer: AimOffset, Instance Class: None, Receive Notifies from Linked Instances: false, Propagate Notifies to Linked Instances: false}}
exec: []
data:
  - N1.Pose -> N2.Pose
  - N3.Pose -> N6.Base Pose
  - N4.Pose -> N5.Source
  - N5.Pose -> N6.Blend Poses 0
  - N6.Pose -> N7.Source
  - N7.Pose -> N8.In Pose
notes:
  - "The two reads resolve to the same named cached pose through their editor pose reference."
  - "[HOOK:AimOffsetPose] Patch the input edge into AimOffset. Preserve LocomotionSM and the output chain into landing recovery and inertialization."
```

### 5. Reload sequence curves and downstream hand controls (211)

On each `MM_*_Reload` sequence add one float animation curve named `DisableLeftHandIK`. A shared curve name is registered on the Skeleton. Key as follows on the source sequence timeline, using its own frame rate and final sample index.

| Source | Frame 0 | Frame 1 | Penultimate frame | Last frame |
| --- | --- | --- | --- | --- |
| `MM_Pistol_Reload` | 0 s = 0.0 | 1/30 s = 1.0 | frame 59, 59/30 s = 1.0 | frame 60, 2.0 s = 0.0 |
| `MM_Rifle_Reload` | 0 s = 0.0 | 1/30 s = 1.0 | frame 65, 65/30 s = 1.0 | frame 66, 2.2 s = 0.0 |

The endpoints and one-frame placement are `frame_verified` at 211 00:44-01:23 and 01:50-02:21. The penultimate time in seconds is derived from the frame count at 30 fps. Exact interpolation mode and tangent properties are `unobserved`. Fit the observed trapezoid with linear ramps over the two single-frame intervals and a plateau of 1.0. For substitutes, preserve zero at both endpoints and hold 1.0 while the support hand is detached. Evaluate the blended curve in PIE because the Montage blend can reduce its contribution during transitions.

```yaml
graph: "${ABP_ASSET}.AnimGraph"
section: Hand control Alpha patch
purpose: Relinquish hand correction during reload and restore it as the curve returns to zero.
evidence: frame_verified
nodes:
  N1: {type: Local To Component, existing: true}
  N2:
    type: Hand IK Retargeting
    existing: true
    inputs: {Hand FKWeight: 1.0}
    "details": {Right Hand FK: "${BONE_HAND_R}", Left Hand FK: "${BONE_HAND_L}", Right Hand IK: "${BONE_IK_HAND_R}", Left Hand IK: "${BONE_IK_HAND_L}", IKBones to Move: ["${BONE_IK_GUN}"], LOD Threshold: -1}
  N3:
    type: Copy Bone
    existing: true
    inputs: {Copy Translation: true, Copy Rotation: true, Copy Scale: false}
    "details": {Source Bone: "${VB_WEAPON_TO_HAND_L}", Target Bone: "${BONE_IK_HAND_L}"}
  N4:
    type: Two Bone IK
    existing: true
    inputs: {Effector Location: [0.0, 0.0, 0.0], Joint Target Location: [0.0, 0.0, 0.0]}
    "details": {IKBone: "${BONE_HAND_R}", Effector Location Space: Bone Space}
  N5:
    type: Two Bone IK
    existing: true
    inputs: {Effector Location: [0.0, 0.0, 0.0], Joint Target Location: [0.0, 0.0, 0.0]}
    "details": {IKBone: "${BONE_HAND_L}", Effector Location Space: Bone Space}
  N6: {type: Foot Placement, existing: true}
  N7: {type: Get Curve Value, pure: true, inputs: {Target: self, Curve Name: DisableLeftHandIK}}
  N8: {type: Subtract, pure: true, inputs: {A: 1.0}}
exec: []
data:
  - N1.Pose -> N2.Component Pose
  - N2.Pose -> N3.Component Pose
  - N3.Pose -> N4.Component Pose
  - N4.Pose -> N5.Component Pose
  - N5.Pose -> N6.Component Pose
  - N7.Return Value -> N8.B
  - N8.Return Value -> N2.Alpha
  - N8.Return Value -> N3.Alpha
  - N8.Return Value -> N4.Alpha
  - N8.Return Value -> N5.Alpha
notes:
  - "Course bindings for the hand bones are hand_r, hand_l, ik_hand_r, ik_hand_l, ik_hand_gun, and VB weapon_r_hand_l."
  - "Patch the four existing float Alpha pins. Preserve the upstream pose source, prior bone/space details and downstream foot control settings."
  - "If composing with a host before Foot Placement integration, reconnect the left solver to the existing downstream pose consumer."
```

Save the Skeleton, sequences, Montages, input mappings, Character Blueprint and AnimBP.

## VERIFY

- [A] Check all eight animation Skeleton bindings, force-root-lock flags and both additive self-reference settings. Confirm source frame lengths and each Montage's one-segment timeline, slot, section, blend timings and notify tracks from the enabled audio profile.
- [A] Verify the two Input Actions and key mappings. Inspect both `E_Guns` switches, both timer delegates and times, default `CanFire`, playback targets and the immediate `Then` edges.
- [A] Read back the mask weights and the node settings. Trace locomotion through the cache, reload blend and pre-aim fire slot. Assert that the subtract result feeds exactly the four hand-control alphas.
- [M] As unarmed, try left mouse and R. With each prop equipped, check left mouse in Jogging, Walking and Crouching. It is gated in Jogging, and Holding left mouse in an eligible gate repeats through the 0.5 s pistol or 0.2 s rifle cooldown, subject to input evaluation ticks.
- [M] Tap and hold R while each prop is equipped, including while jogging. Observe one reload on press, synchronized prop and character motion, the support hand releasing the prop during the montage, and uninterrupted leg locomotion. After the montage, confirm the regular grip returns. Inspect simultaneous fire/reload arbitration if composing with additional montage producers.
- [A] In the composed profile, assert DefaultGroup.UpperBody remains before DefaultGroup.FullBody and both reload Montages resolve to the distinct pre-aim reload slot. The four hand-control alphas return to 1.0 outside reload.
