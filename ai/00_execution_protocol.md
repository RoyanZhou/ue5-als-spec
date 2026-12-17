# ALS execution protocol

## Execute the specification

1. Use UE 5.4+ with a Blueprint Third Person project or the Blank course setup in CORE01. Match editor versions when migrating template assets. Choose one profile for the Character, host and all linked providers on its Mesh. Resolve each asset by catalog ID and check class, package and skeleton in the Asset Registry before authoring a reference. Read the assembled `assets.json` and `contracts.json`. If a shared package has `module_requirements`, apply only the entries for the installed consumers. The base replacement contract applies to the package itself.
2. Select a preset from `manifest.json` and execute its modules in manifest order. Run each module's `VERIFY` before installing the next. Compile dependencies first, in order enum/struct, assets and interfaces, base host, layer provider, linked children, Character and map. Where host and layer references meet, compile the host shell and interfaces first, then the provider, children and the host's calls.
3. Treat asset paths and graph names as stable identities. Use an existing object of the declared type when it already exists. Update only the owned properties and wires, preserve consumer references and recompile dependent assets. On an existing Character keep a single host AnimInstance, a single movement component, a single registration of IMC_ALS and a single writer for each movement setting. The nine table rows are the gait source. Upgrading from earlier course assets replaces the runtime lookup with `DT_GunGates` and leaves any serialized legacy data unused.
4. Read `contracts.json` before mounting another system. Distinguish `[COURSE_LITERAL]` from `[ROBUSTNESS_GUARD]` and integration bindings. Extension seams have pass-through or no-op behavior until a declared consumer is installed. Fit any `unobserved` field using its explicit readback or fitting rule. Preserve evidence labels in automation output.

## UE5-SPEC/2.0 grammar

Each module starts with its ID and contains `META`, `REQUIRES`, `PROVIDES`, `ASSETS_USED`, `SPEC` and `VERIFY`. META declares `spec`, `id`, `required`, `domain`, `source_episodes`, `target_engine` and `profile_mode`. REQUIRES binds the prerequisite modules, contracts and active profile. PROVIDES defines the owned exports. ASSETS_USED resolves each backticked ID in the catalog. SPEC operations are ordered unless a note describes dependency-first compilation. VERIFY labels concrete readback `[A]` or PIE behavior `[M]`.

A YAML graph has `graph`, `purpose`, `nodes`, `exec` and `data`. `section` scopes a patch. `variables` and `details` document member/local declarations and graph flags. Each node has a local identifier and `type`. `existing: true` binds an upstream or generated node by graph identity and matching role. `inputs` are literal pin values. `outputs` and `details` list named pins and node properties. `split_input` and `split_output` expand engine struct pins. The two edge lists contain `Node.Pin -> Node.Pin` strings. Use `[]` for an empty list. Every edge endpoint names a node declared in that block, unless it is a registered hook resolving an existing continuation. Treat patch blocks as edits to the named graph. Replace the affected connections while preserving its other required edges. Use `Execute` and `Then` for unlabeled exec pins, `Pose` for unlabeled pose pins, `Result` for a pose or transition result input when shown, and exact displayed UE pin labels elsewhere. Resolve generated names against the compiled asset when display and reflected labels differ.

State machines specify Entry, dedicated state bodies, shared rules and directed transitions including blend details and automatic-rule flags. Linked layers are local-space poses unless the contract declares a different space. Animation callbacks such as On Update or On Become Relevant take the engine-generated context/reference inputs and run on the bound node. Keep Property Access copies thread-safe and restrict worker update writes to the AnimInstance. Enhanced Input and movement ownership execute on the game thread. Preserve native units, degrees, centimeters and seconds.

Evidence grades are `source_code`, `uasset_readback`, `frame_verified`, `inferred` and `unobserved`. Adopt the highest available provenance for that datum. A source episode number and timestamp identify a fact. Use `inferred` only with its basis. For an unobserved field, leave the value unset or use its documented readback/fitting rule. Record the actual resolved value and method during target project verification.

## Character and package bindings

The default mesh package directory is resolved from the installed template. Start from the Third Person Blueprint's skeletal mesh reference or find the exact template basename in its Mannequins/Meshes folder. Match the mesh's Skeleton reference rather than selecting a same-named asset from a second content tree.

| Binding | PROFILE_DEFAULT | PROFILE_COURSE |
|---|---|---|
| `${CHAR_NAME}` | `BP_LyraCharacter` | `BP_LyraCharacter` |
| `${CHAR_ROOT}` | `/Game/ALS/Character` | `/Game/ALS/Character` |
| `${CHAR_BP}` | `${CHAR_ROOT}/BP_LyraCharacter` | same |
| `${SKEL_MESH}` | UE Third Person `SKM_Manny_Simple` | `/Game/Characters/Heroes/Mannequin/Meshes/SKM_Manny` |
| `${SKELETON}` | Template `SK_Mannequin` referenced by `SKM_Manny_Simple` | `/Game/Characters/Heroes/Mannequin/Meshes/SK_Mannequin` |
| Mesh relative transform | Read Third Person Character Class Defaults, then check sole height and facing | XYZ translation `(0,0,-90)` cm, roll/pitch/yaw `(0,0,-89.999999)` degrees, unit scale |
| Materials and post-process | Template Mesh defaults | Yellow 02 on slot 0, Yellow 01 on slot 1. Keep `ABP_Manny_PostProcess` |
| `${ABP_ASSET}` | `/Game/ALS/AnimationBlueprints/ABP_Base` | same |
| `${LAYER_PARENT}` | `/Game/ALS/AnimationBlueprints/ABP_Layers` | same |
| `${ABP_LAYER_UNARMED}` | `/Game/ALS/AnimationBlueprints/ABP_UnArmed` | same |
| `${ABP_LAYER_PISTOL}` | `/Game/ALS/AnimationBlueprints/ABP_Pistol` | same |
| `${ABP_LAYER_RIFLE}` | `/Game/ALS/AnimationBlueprints/ABP_Rifle` | same |
| `${ANIM_ROOT}` | `/Game/ALS/Animations` | same |
| `${MONTAGE_ROOT}` | `/Game/ALS/Montages`, reserved for montage consumers | same |
| `${IDLE_UNARMED}`, `${IDLE_PISTOL}`, `${IDLE_RIFLE}` | Catalog idle IDs `core.anim.unarmed_idle_ready`, `core.anim.pistol_idle_ads`, `core.anim.rifle_idle_ads` using template-equivalent content | Same IDs using the archive members |

| Bone binding | Default mannequin | Course mannequin |
|---|---|---|
| `${BONE_ROOT}`, `${BONE_PELVIS}` | `root`, `pelvis` | same |
| `${BONE_SPINE_01}`, `${BONE_SPINE_02}`, `${BONE_SPINE_03}`, `${BONE_SPINE_04}`, `${BONE_SPINE_05}` | `spine_01`, `spine_02`, `spine_03`, `spine_04`, `spine_05` in parent-to-child order | same |
| `${BONES_SPINE}` | Ordered array of those five spine bindings | same |
| `${BONE_UPPER_BODY}`, `${BONE_HEAD}` | `spine_01`, `head` | same |
| `${BONE_THIGH_L}`, `${BONE_THIGH_R}` | `thigh_l`, `thigh_r` | same |
| `${BONE_IK_FOOT_ROOT}` | `ik_foot_root` | same |
| `${BONE_IK_FOOT_L}`, `${BONE_IK_FOOT_R}` | `ik_foot_l`, `ik_foot_r` | same |
| `${BONE_FK_FOOT_L}`, `${BONE_FK_FOOT_R}` | `foot_l`, `foot_r` | same |
| `${BONE_BALL_L}`, `${BONE_BALL_R}` | `ball_l`, `ball_r` | same |
| `${BONE_IK_HAND_ROOT}`, `${BONE_HAND_L}`, `${BONE_HAND_R}` | `ik_hand_root`, `hand_l`, `hand_r` | same |
| `${BONE_WEAPON_L}`, `${BONE_WEAPON_R}` | Adapter candidates `hand_l`, `hand_r` | `hand_l` and `weapon_r` when running OPT01. Verify the actual socket parent. |

Verify each required role against the actual reference hierarchy before binding. The warping roles come from the course evidence. Default equivalence and adapter roles are integration bindings. A substituted skeleton must preserve chain order and side correspondence. Resolve `${ACL_ANIM_BONE_COMPRESSION_SETTINGS}` and `${ENGINE_DEFAULT_FRAME_STRIPPING_SETTINGS}` from each imported clip's engine defaults and class readback, using the preset names in the asset catalog when matching the course.

### Resolve animation sources

- `PROFILE_COURSE` uses the Yellow Manny package from `3 - 02.Characters.zip` and the animation FBX members enumerated in the catalog. Import animation only against the selected skeleton. The profile carries the visual pose variations.
- `PROFILE_DEFAULT` uses the stock UE mesh and template animation sources. For each animation ID, reuse a compatible stock clip where the contract matches. Where a direction, one-shot or additive sample is missing, duplicate and bake the template poses to a target-skeleton AnimSequence in the editor. The three pose banks may use the same valid template motion under their own bindings. Supply separate child class references and bank defaults. Course archive members are an alternate input source if already available and skeleton-compatible after retargeting.
- For a missing cycle, use the corresponding gait's full step loop and preserve its foot contact cadence. Author the root track along the required cardinal axis relative to mesh facing. Use the active gait's speed and the clip duration to fit root travel, and check Graph-mode orientation and stride results. Preserve loop seam and local foot placement. For missing starts and stops use the same cycle's contact poses, pose-match rest/idle at the stationary end and bake a ramp from/to zero root speed at that end. Generate `Distance` from the baked XY root track and check phase and supported distance coverage. Use a non-looping stop-to-start capture through a planted reversal for pivot. Verify negative brake distance, zero at reversal, positive launch distance and its terminal marker before accepting the replacement.
- For missing lean samples duplicate the same stationary center pose and author local torso offsets to either side over frame zero. Verify neutral center and mirrored sign on the actual locomotion base pose. Keep the default profile on one skeleton and ensure no required AnimSequence pin resolves to None.

- For default-profile turns, start with a compatible planted turn or bake a mannequin turn from stance-matched contact poses. Use the signed turn direction and the observed curve fitting in CORE06. For crouch clips, start from a compatible crouched stance, preserve lower-body contact and apply the same cycle and distance rules as the corresponding standing phase. Keep the crouch capsule and evaluated pose coherent.
- Derive jump phases from the template jump clips or fitted sequences on the bound skeleton. Match the takeoff, apex, fall and contact poses at the seams. Generate the landing distance curve from the actual motion and author recovery relative to its documented base pose. Regenerate foot markers on the final locomotion clips and verify phase through a start, pivot and stop.
- For an Aim Offset sample absent from the template, bake a stance-matched aim pose at the declared grid coordinate against the sample family's neutral reference. Set the additive space and base per CORE09. Verify the neutral sample and the outer yaw and pitch samples on the active pose. Use the CORE09 pass-through for a provider with no Aim Offset samples assigned.

### Bind execution presets

`core_locomotion` runs CORE01-CORE10 and is the default-profile baseline. Course asset entries use the course profile where marked. Use their profile-compatible replacements in the default profile. The game can start with the unarmed provider and pose variants do not need optional props.

`core_with_shooter` adds OPT01-OPT05. Use the course weapon rig or a verified compatible rig for OPT01. Bind optional prop bones, sockets and skeletons using the owning module's REQUIRES. A core `hand_r` adapter candidate does not supply OPT01's required weapon and hand IK tracks. Use `ALS.CourseReloadUpperBody` in the composed host and preserve the separate CORE10 upper-body seam.

`full_course` adds OPT06-OPT08. Install OPT05 before the OPT06 clip adapter. OPT06 can also run as a standalone stats module with its local shield interface and clip integration disabled. OPT07 can use the core GameMode or an equivalent host map. OPT08 attaches its hit payload to the existing OPT03 trace and preserves the sole impact continuation, with the OPT04 Sequence when installed. OPT08 owns the optional foot trace patch and leaves the CORE09 default in place when skipped.

### Layer blend handoff

Apply 0.15 s Blend In and Blend Out on the host and layer implementation for CycleLayer, StopLayer, StartLayer and PivotLayer. Apply the same times on the implementation's IdleLayer. Use None for both profiles. At full assembly apply the same policy to JumpStartLayer, JumpStartLoopLayer, JumpApexLayer, JumpFallLoopLayer, JumpFallLandLayer, JumpFallLandRecoveryAdditive and AimOffset as those layers are installed. Preserve the signatures from their owning modules. Evidence is episode 220. Base IdleLayer blend time remains unobserved. Inertial sequence changes in Cycle and Idle use the independent 0.2 s parameter.

## Hook map

| Anchor | Producer | Placement | Signature | Fallback |
|---|---|---|---|---|
| `[HOOK:InputContextRegistered]` | `CORE01` | BP_LyraCharacter.EventGraph, Add Mapping Context.Then | exec() | Continue to the unarmed provider link. |
| `[HOOK:GroundMovementInput]` | `CORE01` | BP_LyraCharacter.EventGraph, IA_Move.Triggered before both Add Movement Input calls | bool AllowsGroundMovement() | true while ALS owns ground movement |
| `[HOOK:EquipedGunChanged]` | `CORE01` | ABP_Base.EventGraph, Event Recieve Equiped Gun | exec(EquipedGun: E_Guns) | Mirror the supplied enum. The Character selector remains authoritative. |
| `[HOOK:CharacterMovementPropertyAccess]` | `CORE01` | ABP_Base.GetCharacterMovement | CharacterMovementComponent? GetCharacterMovement() | Unset reference if the owning movement component cannot cast. |
| `[HOOK:ThreadSafeMovementUpdate]` | `CORE01` | ABP_Base.BlueprintThreadSafeUpdateAnimation entry | exec(DeltaTime: float) | Read only cached Property Access and AnimInstance-local state. |
| `[HOOK:BasePoseResult]` | `CORE01` | ABP_Base.AnimGraph, final Output Pose.Result | local Pose In | Use the ALS host pose. |
| `[HOOK:GateSnapshot]` | `CORE02` | ABP_Base.GetCharacterStates, after setting IsGateChanged | read(CurrentGate: E_Gate, LastFrameGate: E_Gate, IsGateChanged: bool) | Walking, Walking, false before first sample. |
| `[HOOK:ApplyGateSettings]` | `CORE02` | BP_LyraCharacter.UpdateGate, DT_GunGates row dispatch and SetGateSettings | exec(Gate: E_Gate) | Apply the exact profile/gait row. Failed lookup performs zero movement writes. |
| `[HOOK:LocomotionPose]` | `CORE02` | ABP_Base.AnimGraph, LocomotionSM.Pose before host additive and inertializer | local Pose Out | Host ground pose. |
| `[HOOK:IdleLayerPose]` | `CORE02` | LocomotionSM.Idle, IdleLayer linked pose | local Pose IdleLayer() | Linked unarmed idle. |
| `[HOOK:CyclePose]` | `CORE02` | LocomotionSM.Cycle, CycleLayer linked pose | local Pose CycleLayer() | Linked standing cycle. Use the active profile provider. |
| `[HOOK:InertializedPose]` | `CORE02` | ABP_Base.AnimGraph, Inertialization input/output junction | local Pose In -> local Pose Out | Single inertialization immediately downstream of the main pose producer. |
| `[HOOK:ExternalTraversalPose]` | `CORE10` | ABP_Base.AnimGraph, after combat overlay and core controls, before Output Pose | local Pose In -> local Pose Out | Pass through the source pose with an inactive montage slot. |
| `[HOOK:ExternalCombatPose]` | `CORE10` | ABP_Base.AnimGraph, after ALS local pose and before traversal slot | local Pose In -> local Pose Out | Pass through the source pose with no combat owner. |
| `[HOOK:InitializeIdleLayer]` | `CORE02` | BP_LyraCharacter.BeginPlay, Link Anim Class Layers after local input registration | exec(Mesh, UnArmedLayerClass) | Use ABP_UnArmed and apply Walking. |
| `[HOOK:SelectIdleLayerClass]` | `CORE02` | BP_LyraCharacter.EventGraph, profile switch links on Mesh | exec(Profile: E_Guns) | Resolve the corresponding CORE linked child, leave base Anim Class attached. |
| `[HOOK:AfterPoseProfileChanged]` | `CORE02` | BP_LyraCharacter.EventGraph, after profile relink and UpdateGate | exec(Profile: E_Guns, Gate: E_Gate) | No listener in bare CORE. |
| `[HOOK:GroundGaitRequest]` | `CORE02` | BP_LyraCharacter, before UpdateGate and aim/crouch requests mutate ground state | bool AllowsGaitWrite(Gate: E_Gate) | true while ALS owns movement tuning |
| `[HOOK:OrientationDataUpdated]` | `CORE03` | ABP_Base.UpdateOrientationData, existing velocity-angle and direction setters | read(VelocityLocomotionAngle, VelocityLocomotionDirection) | Leave the last valid stored values until the next update. |
| `[HOOK:ResolveCycleSequence]` | `CORE03` | ABP_Layers.Cycle on Update, typed gate selector before inertial setter | AnimSequence ResolveCycle(E_Gate, E_LocomotionDirections) | Use the compatible standing Walking bank for Crouching until CORE07. |
| `[HOOK:ExistingDebugContinuation]` | `CORE03` | ABP_Base.Debug, after the current locomotion direction print | exec() | Open exec continuation. |
| `[HOOK:GroundDistanceSample]` | `CORE04` | ABP_Base.GetLocationData, after DeltaLocation write | read(worldLocation: Vector, DeltaLocation: float) | Zero displacement on first sample or ownership reset. |
| `[HOOK:SharedStopRule]` | `CORE04` | ABP_Base.LocomotionSM, shared Stop transition predicate | bool ShouldStop() | NOT IsAccelerating |
| `[HOOK:StartLayerPose]` | `CORE04` | LocomotionSM.Start, StartLayer linked pose | local Pose StartLayer() | Linked standing start. |
| `[HOOK:StopLayerPose]` | `CORE04` | LocomotionSM.Stop, StopLayer linked pose | local Pose StopLayer() | Linked standing stop. |
| `[HOOK:AccelerationDebug]` | `CORE04` | ABP_Base.Debug, after the prior direction print | exec(Acceleration2D: Vector) | Development-only vector display. |
| `[HOOK:PivotLayerPose]` | `CORE05` | LocomotionSM.Pivot, PivotLayer linked pose and state relevance callback | local Pose PivotLayer() | Linked standing pivot. |
| `[HOOK:PivotEvaluatorUpdate]` | `CORE05` | ABP_Layers.UpdatePivotAnims, shared by evaluator A and B | exec(Context: Anim Update Context, Node: Anim Node Reference) | Negative dot matches braking distance. Nonnegative dot advances by traveled distance. |
| `[HOOK:ExternalMovementOwnership]` | `CORE10` | Character adapter, before any external MovementMode, collision or rotation writer | bool TryAcquireMovement(Owner), exec ReleaseMovement(Owner) | ALS holds default ownership. Acquire/release on the game thread. |
| `[HOOK:ExternalMovementRestored]` | `CORE10` | Character adapter, after release and before ground input is accepted | exec(ExitMovementMode) | Select exit mode, reapply active gait and refresh grounded animation history. |
| `[HOOK:TurnStanceSelection]` | `CORE06` | ABP_Layers.SelectTurnInPlaceAnimation at the CurrentGate selection | GetABPBase.CurrentGate: E_Gate -> selected standing/crouch AnimSequence | Use the Unarmed bindings for the selected gait |
| `[HOOK:LandingGroundDistance]` | `CORE08` | BP_LyraCharacter.EventGraph GroundDistance -> BPI_AnimationBlueprintInteraface.RecieveGroundDistance | RecieveGroundDistance(IncomingGroundDistance: Float) -> GroundDistance in cm | Retain the last stored value on trace miss (course literal) |
| `[HOOK:AirborneState]` | `CORE08` | ABP_Base.GetCharacterStates after Then 2 airborne flags and Then 3 fall timer | IsOnAir: Bool, IsJumping: Bool, IsFalling: Bool, TimeFalling: Float seconds | Use native MovementMode and vertical velocity to publish the cache |
| `[HOOK:LandingRecoveryAdditive]` | `CORE08` | ABP_Base.AnimGraph, JumpFallLandRecoveryAdditive linked pose to Apply Additive.Additive | JumpFallLandRecoveryAdditive() -> local additive PoseLink | Additive identity |
| `[HOOK:AimOffsetPose]` | `CORE09` | ABP_Base.AnimGraph, between LocomotionSM and Apply Additive.Base | AimOffset(InPose: PoseLink) -> local PoseLink | InPose pass-through |
| `[HOOK:FootPlacementComponentPose]` | `CORE09` | ABP_Base.AnimGraph, component-space input upstream of Foot Placement | Component-space PoseLink -> Foot Placement -> Leg IK -> component-space PoseLink | Use the component-space conversion of the Rotate Root Bone pose |
| `[HOOK:AfterWeaponAttachmentChanged]` | `OPT01` | Character.EventGraph common Change Weapon continuation after both attachments | exec() with current EquipedGun and both prop references | End after both attachments. |
| `[HOOK:WeaponHandControlAlphas]` | `OPT01` | AnimGraph component-space chain upstream of CORE09 Foot Placement | Float Alpha for Hand IK Retargeting, Copy Bone and both Two Bone IK nodes | 1.0 on a bound profile when OPT02 is absent. |
| `[HOOK:WeaponFireInputEligible]` | `OPT02` | IA_Fire.Triggered after CurrentGate Walking or Crouching filter | exec() before Switch on E_Guns | Switch on the current EquipedGun. |
| `[HOOK:BeforeWeaponFireCooldown]` | `OPT02` | Pistol and Rifle CanFire true exec edges | exec(E_Guns Weapon) gating the matching cooldown | Continue to Set CanFire false and the matching timer. |
| `[HOOK:WeaponFireCooldown]` | `OPT02` | Character.EventGraph matching timer after shared CanFire is set false | exec(E_Guns Weapon) then paired fire playback | Use PistolCanFire at 0.5 s or RifleCanFire at 0.2 s. |
| `[HOOK:AfterWeaponPropFire]` | `OPT02` | Character.EventGraph immediately after prop fire Play Animation | exec(E_Guns Weapon, SkeletalMeshComponent Prop) | End after prop playback. |
| `[HOOK:AfterWeaponFireTrace]` | `OPT03` | Character.EventGraph one Fire Line Trace output per accepted prop fire | exec(ImpactPoint: Vector, Normal: Vector, ImpactNormal: Vector, PhysMat: PhysicalMaterial?, HitActor: Actor?, IsHitSomething: Bool, Prop: SceneComponent) | Call ImpactSound once with hit point, material and hit Boolean. A miss carries the computed end in ImpactPoint. |
| `[HOOK:WeaponReloadCommitted]` | `OPT05` | Character.EventGraph matching Montage On Completed after spare clip decrement and loaded ammo refill | exec(Weapon: E_Guns, BulletAmount: Float, ClipAmount: Float) | Update the matching widget rows, set CanFire true and apply the weapon's aim visibility. |
| `[HOOK:PlayerStatsUIReady]` | `OPT06` | Bound Character BeginPlay after the display components and any OPT05 widget visibility setup. | UpdateHealthUI() -> UpdateShieldUI() | Retain the host's default BeginPlay tail. |
| `[HOOK:KrakenWeaponHit]` | `OPT08` | On each OPT03 Fire Line Trace path, before the single OPT04 effects Sequence when installed or the direct OPT03 Impact Sound continuation. A host may supply the same hit payload. | Fire Line Trace hit payload: HitActor Actor, HitBoneName Name, ImpactPoint Vector | The shooter keeps its existing trace signature and post-trace effects fanout. |
| `[HOOK:KrakenFootPlacementTrace]` | `OPT08` | Bound player ${ABP_ASSET} Foot Placement node, paired with the Kraken Mesh collision matrix. | Simple Trace Channel = Camera and Complex Trace Channel = Camera on Foot Placement | Use CORE09 profile defaults when the Kraken compatibility patch is omitted. |
| `[HOOK:KrakenDemoPlayerDeath]` | `OPT08` | Standalone demo Character Tick only. Preserve existing Sequence outputs and keep the health UI free of travel calls. | Read Health on Tick Sequence Then 2. If Health <= 0, open the current map by name. | Use the host game's existing death policy. |

The hook table describes runtime seams. The module build order follows REQUIRES and the manifest.

## Composition and arbitration

Evaluate the highest active owner on the game thread. The contract table defines write ownership. Mapping context priority resolves input order. Movement and montage ownership also require the active lease check.

| Priority | Owner | Writes | Pose | Input |
|---:|---|---|---|---|
| 100 | `death_or_ragdoll` | Preempt active lease and block locomotion gameplay writes | Host death or ragdoll pose | Block movement and combat actions |
| 80 | `ue5_parkour_traversal` | Exclusive temporary movement mode, rotation, collision and root-motion write access per adapter declaration | DefaultGroup.FullBody downstream of ALS and combat | Traversal IMC priority 10. Block ALS move, gait and profile changes during active lease |
| 50 | `combat_full_body` | Only declared root-motion or rotation writes while lease is held | Exclusive full-body montage via same arbitration | Combat IMC priority 5. Gate overlapping ALS actions per lock |
| 20 | `combat_upper_body` | Combat owns its state, montage and upper body only | DefaultGroup.UpperBody via layered bone blend | Combat IMC priority 5. Gate only conflicting actions |
| 0 | `ue5_als_locomotion` | Character Movement tuning, input-driven movement and rotation requests, pose profile, camera aim | ABP_Base and ALI_Lyra | IMC_ALS priority 0 |

- Read both repositories' contracts. On BP_LyraCharacter attach the external traversal component such as AC_ParkourTraversal from ue5_parkour_traversal. Add MotionWarpingComponent when the addon declares it. Retain one CharacterMovementComponent, one mesh, ABP_Base as main Anim Class, and the ALS ALI_Lyra provider.
- Install IMC_ALS at priority 0, the external traversal context at 10 and a combat context at 5 when present. Resolve same-key consuming mappings and gate actions explicitly. A successful traversal request must acquire the movement lease before any mode, collision, rotation or warp-target mutation.
- Keep the core pose order, then blend the optional UpperBody slot over the ALS pose from the profile upper-body branch. Place the traversal DefaultGroup.FullBody slot after that blend. Set Root Motion from Montages Only on the host and use a profile-compatible montage, matching slot and addon-defined Motion Warping target names.
- While traversal owns movement, suppress ALS GroundMovementInput, GroundGaitRequest and linked profile relinks, and suppress combat action start or blending per arbitration. Keep the animation update sampling current owner state. A denied traversal attempt leaves ALS running.
- On success, interruption, abort or end play release once. Remove transient warp targets, restore captured collision, rotation and other leased properties, choose the correct exit movement mode from the result and current floor, and reapply the stored ALS gait. Refresh location and orientation history before re-enabling ALS inputs.
- Combat consumes AfterPoseProfileChanged for attachments and its own input context for actions. It must not write E_Gate, relink the ALS provider or seize movement from a higher-priority owner without going through the adapter.

The movement lease records the owner and original property values before mutation. Repeated release from an already-ended action is a no-op. A combat action that uses a full-body slot follows the same lease as traversal, with lower priority. It must not displace active traversal. On possession changes clear the old local player's ALS context and register once on the new local player. For the course's single local pawn the BeginPlay registration is sufficient.

## Verification

- `[A]` Read back classes, components, Blueprint variable types, property values, editor edge lists, transition rules, asset replacements, curves and compiled dependency references. Test each gait/profile row and verify all bones and both feet resolve. Assert graph-local node closure and hook registration before editing UE.
- `[M]` Run in local PIE on the bound mannequin. Exercise start, cycle, stop, reversal and repeated pivot, then crouched aim, relink and return-to-stand when available. Verify the target game session shows the expected pose and movement independently. If composed with addons, exercise acquire, denial, normal exit and interruption, then verify the ALS gait, active layer, ability to move and actual floor-appropriate movement mode.
- Record profile, UE version, passed assertions and unresolved fields. Distinguish parsed text, editor readback and observed PIE results. A text-only validation does not establish runtime success.
