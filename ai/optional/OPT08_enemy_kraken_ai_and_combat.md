# OPT08 Build Kraken pursuit, combat, and damage feedback

## META

```yaml
spec: UE5-SPEC/2.0
id: OPT08
required: false
domain: enemy_kraken_ai_and_combat
source_episodes: [308, 309, 310, 311, 312, 313, 314, 315, 316, 317, 318, 319, 320, 321, 322, 323, 324, 325, 326, 327, 328, 329]
target_engine: "UE 5.4+"
profile_mode: parameterized
```

## REQUIRES

- CORE01 supplies the playable Character and CORE09 supplies the Foot Placement node on the bound animation Blueprint `${ABP_ASSET}`. Bind `${PLAYER_CLASS}` to the profile Character class (course `BP_LyraCharacter`).
- OPT03 supplies Fire Line Trace and the pistol and rifle call sites after OPT02 prop playback. OPT04 supplies the pre-existing physical-material impact fanout when that effect profile is installed. A host shooter may forward the same hit payload through the weapon hook.
- OPT06 supplies `BPI_Character.DecreaseHealth(Amount: Float)` and shield-first damage. For the demo restart hook, use current player `Health` from the same owner.
- Enable Niagara and use a local standalone UMG viewport. Place the enemy in a reachable navmesh area. The course integration map is `Level01`. The enemy uses its own mesh, skeleton, physics bodies and animation assets from the catalog.

## PROVIDES

- `cmp.kraken_character` owns enemy health, Sphere acquisition, mesh overlap and animation. `bpi.kraken_combat` provides `BPI_Kraken.Damage(HitBoneName: Name, ImpactLocation: Vector)` and `Attack()`.
- `AIC_Kraken`, `BB_Kraken`, `BT_Kraken` and `BTT_Attack` run chase and attack. `anim.kraken.full_body` provides `DefaultGroup.DefaultSlot` on the enemy AnimGraph.
- `bpi.kraken_health_display` publishes normalized health to `WBP_KrakenHealth`. `NS_DamageNumbers` consumes one world-space XYZ plus rolled damage payload per accepted hit.
- `collision.kraken_foot_placement` records the optional channel configuration for the player and enemy. Level restart is a standalone map policy.

## ASSETS_USED

- `opt.kraken.abp_kraken`
- `opt.kraken.aic_kraken`
- `opt.kraken.am_death`
- `opt.kraken.am_smashattack`
- `opt.kraken.am_sweepattack`
- `opt.kraken.am_sweepattack2hitcombo`
- `opt.kraken.am_sweepsmashattack3hitcombo`
- `opt.kraken.bb_kraken`
- `opt.kraken.bp_kraken`
- `opt.kraken.bpi_kraken`
- `opt.kraken.bpi_krakenhealthbar`
- `opt.kraken.bt_kraken`
- `opt.kraken.btt_attack`
- `opt.kraken.defaultphysicalmaterial`
- `opt.kraken.kraken`
- `opt.kraken.kraken_death`
- `opt.kraken.kraken_icon`
- `opt.kraken.kraken_idle`
- `opt.kraken.kraken_physicsasset`
- `opt.kraken.kraken_skeleton`
- `opt.kraken.kraken_smashattack`
- `opt.kraken.kraken_sweepattack`
- `opt.kraken.kraken_sweepattack2hitcombo`
- `opt.kraken.kraken_sweepsmashattack3hitcombo`
- `opt.kraken.kraken_walk`
- `opt.kraken.m_numba`
- `opt.kraken.mat_kraken_main_body`
- `opt.kraken.mat_tentacles_legs_claws`
- `opt.kraken.mi_numba`
- `opt.kraken.mi_numbersinglecard`
- `opt.kraken.nm_bpsystemevent`
- `opt.kraken.ns_damagenumbers`
- `opt23.fx.ns_impactconcrete`
- `opt23.fx.ns_impactglass`
- `opt.kraken.numbers_color`
- `opt.kraken.tex_kraken_body_ao`
- `opt.kraken.tex_kraken_body_basecolor`
- `opt.kraken.tex_kraken_body_nrm`
- `opt.kraken.tex_kraken_body_roughnessmetallicspecular`
- `opt.kraken.tex_kraken_leg_tentacle_basecolor`
- `opt.kraken.tex_kraken_leg_tentacle_claw_ao`
- `opt.kraken.tex_kraken_leg_tentacle_claw_nrm`
- `opt.kraken.tex_kraken_leg_tentacle_claw_roughnessmetallicspecular`
- `opt.kraken.wbp_krakenhealth`
- `opt27.blueprint_interface.bpi_character`
- `core.level.main`

## SPEC

### Import and configure the Character

1. Copy the archive's `AI` and `Effects` directory trees into project Content. Preserve the package-relative subfolders so references in the shipped assets resolve. Import `Kraken.png` separately as `/Game/AI/Kraken/Materials/Textures/Kraken`. The asset shows 512×512 with alpha, sRGB on, DXT5 and Default compression. Use the bundled Niagara asset and matching materials/atlas as a set.
2. Under `/Game/AI/Kraken` create the `Blueprints`, `AnimatiopnBlueprints`, `Interfaces` and `UI` folders. Create the Character and AnimInstance assets. Bind the animation blueprint to `KRAKEN_Skeleton` and the mesh to `KRAKEN_PhysicsAsset`. The course physics preview shows 188 bodies, 188 capsule primitives and 187 constraints. Keep the imported bodies and constraints. For replacements, query a body at the shell, each beak region and an ordinary appendage to derive the bone-name mapping.
3. The component tree is `Capsule Component (CollisionCylinder)` as root with `Arrow Component (Arrow)`, `Sphere` (Sphere Collision) and `Mesh (CharacterMesh0)` as children, plus `Character Movement (CharMoveComp)`. Details readback:

| Component | Property | Course value | Evidence |
| --- | --- | --- | --- |
| Capsule | Capsule Half Height and Capsule Radius | 352.036346 each | frame_verified |
| Mesh | Skeletal Mesh Asset | `KRAKEN` | frame_verified |
| Mesh | Relative Location XYZ | (0, 0, -350) | frame_verified |
| Mesh | Relative Rotation XYZ | (0, 0, -89.999999°) | frame_verified |
| Mesh | Relative Scale | (1, 1, 1) | frame_verified |
| Mesh | Animation Mode / Anim Class | Use Animation Blueprint / `ABP_Kraken_C` | frame_verified |
| Mesh | Collision Presets / Collision Enabled / Object Type | Custom / Query Only (No Physics Collision) / Pawn | frame_verified |
| Mesh | Generate Overlap Events / Simulation Generates Hit Events / Can Character Step Up On | true / false / (Owner) | frame_verified |
| Mesh | Block | Visibility, WorldStatic, WorldDynamic, PhysicsBody, Vehicle, Destructible | frame_verified |
| Mesh | Overlap / Ignore | Pawn / Camera | frame_verified |
| Mesh | Phys Material Override | `DefaultPhysicalMaterial` | frame_verified |
| Sphere | Relative Location / Rotation / Scale | (0, 0, 0) / (0, 0, 0) / (1, 1, 1) | frame_verified |
| Sphere | Sphere Radius / Mobility / Parent Socket | 6000.0 / Movable / None | frame_verified |
| Sphere | Collision preset, response matrix | null. Keep the added Sphere Collision defaults on the course branch. For a replacement, use query overlap with the player and permit the weapon Visibility trace to reach the mesh. | unobserved |

4. In the course test map, surface-snap a Kraken onto the ground and face the player. The placed actor transform is Location (2077.939714, -420.45136, 351.536333), Rotation XYZ (0, 0, -179.999999°), Scale (1, 1, 1), `frame_verified`. For the proximity demo, place `PlayerStart` at (-3670.333206, 1809.631277, 91.500019), rotation (0, 0, 0) and unit scale, `frame_verified`. For a replacement mesh align its forward axis to actor +X and offset the mesh so its planted idle feet align with the capsule floor. Keep the mesh as the source of hit bones. Position the test start so the spawned player's collision is outside the proximity sphere.

The `KRAKEN_idle` asset tooltip reports Sequence Length 2.000000 s, source and target 29.50 fps, 59 frames, 60 sampled keys, Linear interpolation, Additive Anim Type None and EnableRootMotion False (`frame_verified`). The imported `KRAKEN_smashAttack` preview shows Linear interpolation, 29.5 fps, 60 sampled keys, 59 sampled frames, Rate Scale 1.0, Loop unchecked and Curves (0) with an empty visible notify track. Use the shipped sequence data when authoring the locomotion states and montages below.

### Declare enemy and display interfaces

Create `BPI_Kraken` with `Damage(HitBoneName: Name, ImpactLocation: Vector)` and `Attack()`, both with zero outputs. Create `BPI_KrakenHealthBar` with `UpdateHealth(Health: Float)` and zero outputs. Put both under `/Game/AI/Kraken/Interfaces`. Resolve the bound player class at each cast. Create the referenced enemy Blueprint, widget, AI, and montage asset shells before wiring references.

### Possession and navigation

Create Behavior Tree `BT_Kraken`, Blackboard `BB_Kraken`, and Blueprint `AIC_Kraken` whose parent is `Detour Crowd AIController`. Assign `BB_Kraken` as the tree's Blackboard Asset. In `BP_Kraken` Class Defaults > Pawn choose `AIC_Kraken` as AI Controller Class. Auto Possess AI is `Placed in World`, Auto Possess Player is `Disabled`, and Use Controller Rotation Yaw is checked. The mesh in the observed character uses `KRAKEN` and `ABP_Kraken_C` with relative location (0,0,-350), Z rotation approximately -90 degrees and unit scale.

Place `NavMeshBoundsVolume` in the test level and size it to cover the Kraken and the reachable floor. Use `P` in the level viewport to confirm the walkable path is green. For map-specific placement, preserve a path around the obstacle groups and place the Kraken inside the navigable floor. The course volume has Location (-806.326609, -273.965418, -20.500023), Rotation (0, 0, 0), and Scale (53.878551, 53.878551, 19.79521) in the green-navmesh shot. Exact enemy and obstacle actor transforms are `unobserved`. Use the coverage check as the fitting rule.

```yaml
graph: AIC_Kraken.EventGraph
purpose: Start the configured Kraken behavior tree when its controller begins play.
evidence: frame_verified
nodes:
  N1: {type: Event BeginPlay}
  N2: {type: Run Behavior Tree, inputs: {Target: self, BTAsset: BT_Kraken}}
exec:
  - N1.Then -> N2.Execute
data: []
```

Blackboard final keys have no parent and Instance Synced is off. `Player` is Object restricted to `BP_LyraCharacter` (profile binding `${PLAYER_CLASS}`) and initially unset. `IsKrakenDead` is Bool and begins false. Object/Bool initialization follows from the key types and the absence of startup assignments, evidence `inferred`. The previous example vector write has no destination after the key deletion and has no role in the reconciled behavior.

| Tree node | Parent and execution order | Settings |
|---|---|---|
| ROOT | Start | Blackboard Asset `BB_Kraken` |
| Sequence | ROOT child | Apply Decorator Scope false |
| Move To | Sequence child 1 | Blackboard Key `Player`, Acceptable Radius 1300.0 cm, Filter Class None, Allow Strafe true, Reach Test Includes Agent Radius true, Reach Test Includes Goal Radius true, Stop on Overlap checked, Observe Blackboard Value false, Observed Blackboard Value Tolerance 4.75 (disabled), Ignore Restart Self false |
| Run if kraken is not dead | Decorator on Move To | Blackboard Based Condition, Key `IsKrakenDead`, Key Query `Is Not Set`, Notify Observer `On Value Change`, Observer aborts `Self` |
| Wait | Sequence child 2 | Wait Time 1.0 s, Random Deviation 0.5 s, Ignore Restart Self false |
| BTT_Attack | Sequence child 3 | Blueprint class `BTT_Attack`, parent `BTTask Blueprint Base` |
| Wait | Sequence child 4 | Wait Time 5.0 s, Random Deviation 1.0 s, Ignore Restart Self false |

The decorator scopes the abort to Move To. The success path advances through the waits and attack left to right. A failed first child prevents the sequence from reaching later children on that pass. Advanced Move To details are `unobserved`. Start with defaults of a fresh Move To in the target editor and exercise moving-target and blocked-path cases.

### Kraken animation Blueprint

The course asset is `/Game/AI/Kraken/AnimatiopnBlueprints/ABP_Kraken`. Keep its Kraken skeleton binding and Root Motion Mode `Root Motion from Montages Only`. Set `Character Movement (CharMoveComp)` on `BP_Kraken` to Max Walk Speed 250.0 cm/s and Rotation Rate (Roll 0.0, Pitch 0.0, Yaw 100.0 deg/s). Use Controller Desired Rotation and Orient Rotation to Movement are both off in the observed settings.

```yaml
graph: ABP_Kraken.EventGraph
purpose: Update the horizontal animation speed from the possessed Kraken.
evidence: frame_verified
variables:
  Speed: {type: Float}
nodes:
  N1: {type: Event Blueprint Update Animation, existing: true}
  N2: {type: Try Get Pawn Owner, pure: true, inputs: {Target: self}}
  N3: {type: Cast To BP_Kraken}
  N4: {type: Get Velocity, pure: true}
  N5: {type: Vector Length XY, pure: true}
  N6: {type: Set Speed}
exec:
  - N1.Then -> N3.Execute
  - N3.Then -> N6.Execute
data:
  - N2.Return Value -> N3.Object
  - N3.As BP Kraken -> N4.Target
  - N4.Return Value -> N5.A
  - N5.Return Value -> N6.Speed
```

```yaml
graph: ABP_Kraken.AnimGraph
purpose: Evaluate locomotion under a full-body montage slot and feed the output pose.
evidence: frame_verified
nodes:
  N1: {type: State Machine, name: Lcomotion}
  N2: {type: Slot, inputs: {Slot Name: DefaultGroup.DefaultSlot}}
  N3: {type: Output Pose, existing: true}
exec: []
data:
  - N1.Pose -> N2.Source
  - N2.Pose -> N3.Result
details:
  Max Transitions Per Frame: 3
  Max Transitions Requests: 32
  Skip First Update Transition: true
  Reinitialize on Becoming Relevant: true
  Create Notify Meta Data: true
  Allow Conduit Entry States: false
```

The actual state machine label is `Lcomotion`. Entry points to `Idle`. The transitions below use explicit rule graphs. Duration, Blend Logic, Mode and Automatic Rule checkbox values are `unobserved`. Create ordinary directed transitions with the target editor's fresh transition blend defaults and an explicit rule. Confirm the rules alone admit the observed state changes, and read the original transition Details if exact blend reproduction is required.

| From | To | Duration (s) | Blend Logic | Mode | Automatic Rule | Rule Graph |
|---|---|---|---|---|---|---|
| Idle | Walk | unobserved | unobserved | unobserved | unobserved | Idle to Walk |
| Walk | Idle | unobserved | unobserved | unobserved | unobserved | Walk to Idle |

```yaml
graph: ABP_Kraken.AnimGraph.Lcomotion.Idle
purpose: Loop Kraken idle when stationary.
evidence: frame_verified
nodes:
  N1: {type: Sequence Player, inputs: {Sequence: KRAKEN_idle, Play Rate Basis: 1.0, Play Rate: 1.0, Start Position: 0.0, Loop Animation: true}}
  N2: {type: Output Animation Pose}
exec: []
data:
  - N1.Pose -> N2.Result
```

```yaml
graph: ABP_Kraken.AnimGraph.Lcomotion.Walk
purpose: Loop the walk animation while the enemy moves.
evidence: frame_verified
nodes:
  N1: {type: Sequence Player, inputs: {Sequence: KRAKEN_walk, Play Rate Basis: 1.0, Play Rate: 1.0, Start Position: 0.0, Loop Animation: true}}
  N2: {type: Output Animation Pose}
exec: []
data:
  - N1.Pose -> N2.Result
```

```yaml
graph: ABP_Kraken.AnimGraph.Lcomotion.IdleToWalk
purpose: Enter Walk when horizontal speed is positive.
evidence: frame_verified
nodes:
  N1: {type: Get Speed, pure: true}
  N2: {type: Greater, pure: true, operand_type: Float, inputs: {B: 0.0}}
  N3: {type: Result}
exec: []
data:
  - N1.Speed -> N2.A
  - N2.Return Value -> N3.Can Enter Transition
```

```yaml
graph: ABP_Kraken.AnimGraph.Lcomotion.WalkToIdle
purpose: Enter Idle when horizontal speed is nearly zero.
evidence: frame_verified
nodes:
  N1: {type: Get Speed, pure: true}
  N2: {type: Nearly Equal (Float), pure: true, inputs: {B: 0.0, Error Tolerance: 0.000001}}
  N3: {type: Result}
exec: []
data:
  - N1.Speed -> N2.A
  - N2.Return Value -> N3.Can Enter Transition
```

### Montage authoring

Create one Animation Montage for each source sequence in the same `Animations` folder. The death and smash timelines show a single segment at time zero, a single `Default` section at time zero, slot `DefaultGroup.DefaultSlot`, an empty notify track `1` and `Curves (0)`. The shown properties are Standard blend mode in/out, Linear 0.25 s Blend Time in/out, no Custom Curve or Blend Profiles, Blend Out Trigger Time -1.0, Rate Scale 1.0 and Loop off. There is no notify-driven attack window in the authored graph.

| Montage | Source segment | Segment extents and rate | Enable Auto Blend Out |
|---|---|---|---|
| `AM_KRAKEN_death` | `KRAKEN_death` | Start 0, end at source length (roughly 4.7 s in timeline), segment PlayRate 1.0 inferred from creation and full-span timeline | false |
| `AM_KRAKEN_smashAttack` | `KRAKEN_smashAttack` | Start 0, end at source length (roughly 2.0 s in timeline), segment PlayRate 1.0 inferred from creation and full-span timeline | true |
| `AM_KRAKEN_sweepAttack` | `KRAKEN_sweepAttack` | Full source span at 1.0 inferred from bulk creation | true inferred |
| `AM_KRAKEN_sweepAttack2HitCombo` | `KRAKEN_sweepAttack2HitCombo` | Full source span at 1.0 inferred from bulk creation | true inferred |
| `AM_KRAKEN_sweepSmashAttack3HitCombo` | `KRAKEN_sweepSmashAttack3HitCombo` | Full source span at 1.0 inferred from bulk creation, asset tooltip Sequence Length 4.500000 s | true inferred |

Exact serialized segment trims, per-segment rate fields, and section Next Section fields are `unobserved`. The three bulk-created sweep timelines and blend details are `unobserved`. Generate each one directly from its source, use the source's editor-reported length, preserve its full timeline at rate 1.0, keep the generated Default section at zero with no looping link and use the same slot as the observed smash. Keep the generated blend settings for the three sweeps. Verify they end naturally and call On Completed. No extra notifies, Motion Warping windows or curves are authored in this unit.

### Build the widget and initialize the display

Create `WBP_KrakenHealth` using User Widget and give it a root Canvas Panel (course `CanvasPanel_41`), Visibility `Not Hit-Testable (Self Only)`. Create the following children in canvas draw order. Set a point anchor at top middle for each child, with min=max=(0.5, 0.0) inferred from the designer's anchor preset and position. The center image covers the inner ends of the mirrored bars. The event graph supplies Percent.

| Child | Right `ProgressBar_100` | Left `ProgressBar` | Center `Image_71` |
| --- | --- | --- | --- |
| Type | Progress Bar | Progress Bar | Image |
| Position XY | (60, 0) | (-60, 0) | (0, 0) |
| Canvas Size XY | (800, 15) | (800, 15) | (100, 30), superseded by Size To Content |
| Alignment XY | (0, 0) | (1, 0) | (0.5, 0) |
| Size To Content | false | false | true |
| ZOrder | 0 | 0 | 0 |
| Is Variable | true | true | false |
| Percent / Bar Fill Type | 0.5 / Left to Right | 0.5 / Right to Left | n/a |
| Bar Fill Style / Border Padding / Is Marquee | Mask / (0, 0) / false | Mask / (0, 0) / false | n/a |
| Fill Color and Opacity linear RGBA | (0, 1, 0.276156, 0.723) | copied from right | n/a |
| Render Translation / Shear XY | (0, 50) / (40, 0) | (0, 50) / (-40, 0) | default |
| Render Scale / Angle / Pivot | (1, 1) / 0 / (0.5, 0.5) | same | default |
| Brush | default widget style | default widget style | `Kraken`, Image Size (150, 150), Draw As Image, No Tile, white tint |

Evidence is `frame_verified` for the designer fields above. The default collapsed brush internals are `unobserved`. Use the new Progress Bar's widget style with identical brushes in both bars.

Implement `BPI_KrakenHealthBar` on the widget and add the interface event. Set the same percentage on both bar references using the single multi-target `Set Percent` node shown in the course.

```yaml
graph: WBP_KrakenHealth.EventGraph
section: Update Health
purpose: Update the two mirrored fills from one normalized value.
evidence: frame_verified
nodes:
  N1: {type: Event Update Health, interface: BPI_KrakenHealthBar, outputs: [Health]}
  N2: {type: Get ProgressBar, pure: true}
  N3: {type: Get ProgressBar_100, pure: true}
  N4: {type: Set Percent, target_class: ProgressBar}
exec:
  - N1.Then -> N4.Execute
data:
  - N1.Health -> N4.In Percent
  - N2.Progress Bar -> N4.Target
  - N3.Progress Bar 100 -> N4.Target
notes:
  - "If the authoring tool cannot connect multiple targets on a single Blueprint call, construct two sequential Set Percent calls sharing the same Health input."
```

On `BP_Kraken` implement `BPI_Kraken`. Add these Blueprint variables:

| Variable | Type | Default | Evidence |
| --- | --- | --- | --- |
| `Health` | Float | 200.0 | frame_verified |
| `MaxHealth` | Float | 1000.0 | frame_verified |
| `DamageRecieved` | Float | null | type and spelling frame_verified, default unobserved. Written on every accepted switch exit before use. |
| `HealthBar` | WBP_KrakenHealth Object Reference | null at construction | type frame_verified, initial null inferred from unassigned object reference. Set on BeginPlay. |
| `Impact Location` | Vector | null | type and name frame_verified, default unobserved. Assigned on accepted Damage before use. |

```yaml
graph: BP_Kraken.UpdateHealth
purpose: Send the current normalized percentage to this actor's widget.
evidence: frame_verified
nodes:
  N1: {type: Function Entry}
  N2: {type: Get Health, pure: true}
  N3: {type: Get MaxHealth, pure: true}
  N4: {type: Map Range Clamped, pure: true, inputs: {In Range A: 0.0, Out Range A: 0.0, Out Range B: 1.0}}
  N5: {type: Get HealthBar, pure: true}
  N6: {type: Update Health (Message), interface: BPI_KrakenHealthBar}
exec:
  - N1.Then -> N6.Execute
data:
  - N2.Health -> N4.Value
  - N3.Max Health -> N4.In Range B
  - N4.Return Value -> N6.Health
  - N5.Health Bar -> N6.Target
notes:
  - "No input or output parameters on the actor function. Its positive MaxHealth supplies the upper input bound."
```

```yaml
graph: BP_Kraken.EventGraph
section: BeginPlay
purpose: Create and cache the viewport widget, initialize the percent and hide it.
evidence: frame_verified
nodes:
  N1: {type: Event BeginPlay}
  N2: {type: Create Widget, inputs: {Class: WBP_KrakenHealth, Owning Player: null}}
  N3: {type: Set HealthBar}
  N4: {type: Add to Viewport}
  N5: {type: Update Health, function: BP_Kraken.UpdateHealth, inputs: {Target: self}}
  N6: {type: Get HealthBar, pure: true}
  N7: {type: Set Visibility, target_class: Widget, inputs: {In Visibility: Hidden}}
exec:
  - N1.Then -> N2.Execute
  - N2.Then -> N3.Execute
  - N3.Then -> N4.Execute
  - N4.Then -> N5.Execute
  - N5.Then -> N7.Execute
data:
  - N2.Return Value -> N3.Health Bar
  - N3.Health Bar -> N4.Target
  - N6.Health Bar -> N7.Target
notes:
  - "Owning Player is unwired. The advanced ZOrder is unobserved; use the node default when reproducing the local test."
```

### Acquire the target from Sphere overlap

```yaml
graph: BP_Kraken.EventGraph
section: Sphere proximity and health bar
purpose: Select the overlapping player on successful cast and manage widget visibility.
evidence: frame_verified
nodes:
  N1: {type: On Component Begin Overlap (Sphere), existing: true, outputs: [Other Actor]}
  N2: {type: Cast To BP_LyraCharacter, existing: true}
  N3: {type: Get Health Bar, existing: true, pure: true}
  N4: {type: Set Visibility, existing: true, inputs: {In Visibility: Visible}}
  N5: {type: Get Blackboard, pure: true, inputs: {Target: self}}
  N6: {type: To Name (String), pure: true, inputs: {In String: Player}}
  N7: {type: Set Value as Object}
  N8: {type: On Component End Overlap (Sphere), existing: true, outputs: [Other Actor]}
  N9: {type: Cast To BP_LyraCharacter, existing: true}
  N10: {type: Set Visibility, existing: true, inputs: {In Visibility: Hidden}}
exec:
  - N1.Then -> N2.Execute
  - N2.Then -> N4.Execute
  - N4.Then -> N7.Execute
  - N8.Then -> N9.Execute
  - N9.Then -> N10.Execute
data:
  - N1.Other Actor -> N2.Object
  - N3.Health Bar -> N4.Target
  - N5.Return Value -> N7.Target
  - N6.Return Value -> N7.Key Name
  - N2.As BP Lyra Character -> N7.Object Value
  - N8.Other Actor -> N9.Object
  - N3.Health Bar -> N10.Target
notes:
  - "[COURSE_LITERAL] Sphere End Overlap hides Health Bar. Player remains latched in the blackboard."
```

Accepted weapon damage also latches player zero through the final Damage graph. The two event sources write the same `Player` key.

### Apply damage, play death, and emit the floating number

The authored names below include raw Name values in `Pin Names` and friendly display labels on the execution edges. For a replacement enemy, bind one shell and four vulnerable physics bones, then route other bones through Default. The Gameplay boundary consumes a hit payload with no player locomotion state changes, owns the enemy health and publishes the normalized value through the widget interface.

```yaml
graph: BP_Kraken.EventGraph
section: Damage, death, health feedback and aggro
purpose: Gate hits on positive health, roll damage by bone, floor health at zero, then update both displays and acquire the target.
evidence: frame_verified
nodes:
  N1: {type: Event Damage, interface: BPI_Kraken, outputs: [Hit Bone Name, Impact Location]}
  N2: {type: Get Health, pure: true}
  N3: {type: Greater, pure: true, inputs: {B: 0.0}}
  N4: {type: Branch}
  N5: {type: Set Impact Location}
  N6: {type: Switch on Name, details: {Pin Names: [KRAKEN_SHELL, KRAKEN_BEAK_LEFT, KRAKEN_BEAK_LOWER, KRAKEN_BEAK_RIGHT, KRAKEN_BEAK_UPPER], Has Default Pin: true}}
  N7: {type: Random Float in Range, pure: true, inputs: {Min: 3.0, Max: 10.0}}
  N8: {type: Random Float in Range, pure: true, inputs: {Min: 50.0, Max: 100.0}}
  N9: {type: Random Float in Range, pure: true, inputs: {Min: 10.0, Max: 50.0}}
  N10: {type: Set DamageRecieved}
  N11: {type: Set DamageRecieved}
  N12: {type: Set DamageRecieved}
  N13: {type: Get Health, pure: true}
  N14: {type: Get DamageRecieved, pure: true}
  N15: {type: Subtract, pure: true}
  N16: {type: Less Equal, pure: true, inputs: {B: 0.0}}
  N17: {type: Branch}
  N18: {type: Set Health, inputs: {Health: 0.0}}
  N19: {type: Set Health}
  N20: {type: Update Health, function: BP_Kraken.UpdateHealth, inputs: {Target: self}}
  N21:
    type: Spawn System at Location
    inputs:
      System Template: /Game/Effects/Particles/Impacts/NS_DamageNumbers
      Location: [0.0, 0.0, 0.0]
      Rotation: [0.0, 0.0, 0.0]
      Scale: [1.0, 1.0, 1.0]
      Auto Destroy: true
      Auto Activate: true
      Pooling Method: None
      Pre Cull Check: true
  N22: {type: Get Impact Location, pure: true}
  N23: {type: Break Vector, pure: true}
  N24: {type: Get DamageRecieved, pure: true}
  N25: {type: Make Vector 4, pure: true}
  N26: {type: Make Array, pure: true, element_type: Vector4, inputs: ["[0]"]}
  N27: {type: Niagara Set Vector 4 Array, inputs: {Override Name: User.DamageInfo}}
  N28: {type: Get Mesh, pure: true}
  N29: {type: Play Montage, inputs: {Montage to Play: AM_KRAKEN_death, Play Rate: 1.0, Starting Position: 0.0, Starting Section: None}}
  N30: {type: Get Blackboard, pure: true, inputs: {Target: self}}
  N31: {type: To Name (String), pure: true, inputs: {In String: IsKrakenDead}}
  N32: {type: Set Value as Bool, inputs: {Bool Value: true}}
  N33: {type: Get Player Character, pure: true, inputs: {Player Index: 0}}
  N34: {type: Cast To BP_LyraCharacter}
  N35: {type: Get Blackboard, pure: true, inputs: {Target: self}}
  N36: {type: To Name (String), pure: true, inputs: {In String: Player}}
  N37: {type: Set Value as Object}
exec:
  - N1.Then -> N4.Execute
  - N4.True -> N5.Execute
  - N5.Then -> N6.Execute
  - N6.KRAKEN SHELL -> N10.Execute
  - N6.KRAKEN BEAK LEFT -> N11.Execute
  - N6.KRAKEN BEAK LOWER -> N11.Execute
  - N6.KRAKEN BEAK RIGHT -> N11.Execute
  - N6.KRAKEN BEAK UPPER -> N11.Execute
  - N6.Default -> N12.Execute
  - N10.Then -> N17.Execute
  - N11.Then -> N17.Execute
  - N12.Then -> N17.Execute
  - N17.True -> N18.Execute
  - N17.False -> N19.Execute
  - N18.Then -> N29.Execute
  - N29.Then -> N32.Execute
  - N32.Then -> N20.Execute
  - N19.Then -> N20.Execute
  - N20.Then -> N21.Execute
  - N21.Then -> N27.Execute
  - N27.Then -> N34.Execute
  - N34.Then -> N37.Execute
data:
  - N2.Health -> N3.A
  - N3.Return Value -> N4.Condition
  - N1.Impact Location -> N5.Impact Location
  - N1.Hit Bone Name -> N6.Selection
  - N7.Return Value -> N10.Damage Recieved
  - N8.Return Value -> N11.Damage Recieved
  - N9.Return Value -> N12.Damage Recieved
  - N13.Health -> N15.A
  - N14.Damage Recieved -> N15.B
  - N15.Return Value -> N16.A
  - N16.Return Value -> N17.Condition
  - N15.Return Value -> N19.Health
  - N21.Return Value -> N27.Niagara System
  - N22.Impact Location -> N23.In Vec
  - N23.X -> N25.X
  - N23.Y -> N25.Y
  - N23.Z -> N25.Z
  - N24.Damage Recieved -> N25.W
  - N25.Return Value -> N26.[0]
  - N26.Array -> N27.Array Data
  - N28.Mesh -> N29.In Skeletal Mesh Component
  - N30.Return Value -> N32.Target
  - N31.Return Value -> N32.Key Name
  - N33.Return Value -> N34.Object
  - N35.Return Value -> N37.Target
  - N36.Return Value -> N37.Key Name
  - N34.As BP Lyra Character -> N37.Object Value
notes:
  - "[COURSE_LITERAL] The first Branch False output ends the event. The second Branch compares the pending subtraction to zero before either Set Health executes."
  - "[COURSE_LITERAL] The spawned component stays at the origin. The world hit XYZ is carried in the one-element array. W is the rolled DamageRecieved even on an overkill hit."
  - "Keep Niagara on the damage call site following Update Health. The BeginPlay call of Update Health has no Niagara continuation."
  - "[COURSE_LITERAL] The lethal branch sets IsKrakenDead on the immediate Play Montage Then output before updating either display. The Move To decorator observes that key."
  - "[COURSE_LITERAL] The aggro continuation uses local player index 0 and only writes Player on cast success."
```

`NS_DamageNumbers` has `User.DamageInfo` (Niagara Data Interface Array Float 4) and `User.SystemEvent` (visible value 0). Original preview array element was (0, 0, 0, 10). The last readable preview is (0, 0, 0, 25) with the system tab still dirty. Saved post-demo preview default is `unobserved`. Read it from the imported asset and override the array on each spawned instance. `Numbas` and `Numbas_singleCard` are enabled CPU emitters with Sprite Renderers. Internal pins and collapsed stack parameters are `unobserved`. Reuse the packaged system or reproduce its array contract and verify that separate hits place readable numbers at their own world points.

### Extend the weapon trace and message the hit actor

[inferred] Keep the existing OPT04 Sequence when installed. With OPT03 alone, connect the Damage message continuation directly to the existing Impact Sound call on each path. The course patch below shows the OPT04 variant. For a host adapter, forward the same hit payload to BPI_Kraken and continue the host effects once.

Add a Name output named `HitBoneName` (`Hit Bone Name` in the editor) to the existing `Fire Line Trace`. The patch below starts at the existing trace and covers its return handling. Bind the existing start and end computation at the trace. The course uses an ordinary rather than complex Visibility query. Use the existing hit and miss return payloads.

```yaml
graph: BP_LyraCharacter.Fire Line Trace
section: Trace result and return
purpose: Export the skeletal collision bone on a successful trace.
evidence: frame_verified
nodes:
  N1: {type: Line Trace By Channel, existing: true, inputs: {Trace Channel: Visibility, Trace Complex: false, Draw Debug Type: None, Ignore Self: true}}
  N2: {type: Break Hit Result, existing: true, pure: true}
  N3: {type: Branch, existing: true}
  N4: {type: Return Node, existing: true, inputs: {Is Hit Something: true}}
  N5: {type: Return Node, existing: true, inputs: {Is Hit Something: false, Normal: [0, 0, 0], Impact Normal: [0, 0, 0], Phys Mat: null, Hit Actor: null, Hit Bone Name: None}}
  N6: {type: Add, existing: true, purpose: Existing trace endpoint vector}
exec:
  - N1.Then -> N3.Execute
  - N3.True -> N4.Execute
  - N3.False -> N5.Execute
data:
  - N6.Return Value -> N1.End
  - N1.Out Hit -> N2.Hit
  - N1.Return Value -> N3.Condition
  - N2.Impact Point -> N4.Impact Point
  - N2.Normal -> N4.Normal
  - N2.Impact Normal -> N4.Impact Normal
  - N2.Phys Mat -> N4.Phys Mat
  - N2.Hit Actor -> N4.Hit Actor
  - N2.Hit Bone Name -> N4.Hit Bone Name
  - N6.Return Value -> N5.Impact Point
notes:
  - "The miss-path Name is inferred as None from the new output being left at its default. Confirm in the lower Return Node."
```

```yaml
graph: BP_LyraCharacter.EventGraph
section: Pistol fire and rifle fire
purpose: Send one optional damage message per weapon trace, before the original effects sequence.
evidence: frame_verified
nodes:
  N1: {type: Fire Line Trace, existing: true, inputs: {Target: self}}
  N2: {type: Damage (Message), interface: BPI_Kraken}
  N3: {type: Sequence, existing: true, outputs: [Then 0, Then 1, Then 2]}
  N4: {type: Fire Line Trace, existing: true, inputs: {Target: self}}
  N5: {type: Damage (Message), interface: BPI_Kraken}
  N6: {type: Sequence, existing: true, outputs: [Then 0, Then 1, Then 2]}
exec:
  - N1.Then -> N2.Execute
  - N2.Then -> N3.Execute
  - N4.Then -> N5.Execute
  - N5.Then -> N6.Execute
data:
  - N1.Hit Actor -> N2.Target
  - N1.Hit Bone Name -> N2.Hit Bone Name
  - N1.Impact Point -> N2.Impact Location
  - N4.Hit Actor -> N5.Target
  - N4.Hit Bone Name -> N5.Hit Bone Name
  - N4.Impact Point -> N5.Impact Location
notes:
  - "[COURSE_LITERAL] N1-N3 are the pistol path. N4-N6 are the rifle path. [HOOK:KrakenWeaponHit] Patch the outgoing trace execution wire in each path and preserve existing data fanout and Sequence consumers."
  - "The interface message targets the hit actor. Preserve the original pistol/rifle VFX wires including Phys Mat and Is Hit Something."
```

The course also turns `BP_LyraCharacter.ShowDebug` (Boolean) off during the hit tests. The pre-existing `Impact Effect` function reads the physical material surface type into a Select (Default `NS_ImpactConcrete`, Glass `NS_ImpactGlass`) that supplies `Spawn System at Location.System Template`. The mesh physical material override was the Kraken-side fix shown in 310. At the end of 318 the PIE log has another `Accessed None trying to read property PhysicsMaterial` entry. The triggering shot, hit target and full stack are unobserved. The unit-end wiring keeps this upstream impact path and the mesh override.

### Player foot placement against Kraken mesh collision

Apply the optional Ep 323 compatibility patch [HOOK:KrakenFootPlacementTrace] to `${ABP_ASSET}.AnimGraph` (course `ABP_Base`). Set both `Complex Trace Channel` and `Simple Trace Channel` to `Camera` in Foot Placement > Trace Settings. Trace remains enabled. Visible context values are Max Ground Penetration 10.0, Start Offset -75.0, End Offset 100.0, Sweep Radius 5.0 and Simple Collision Influence 0.5. The existing `Is on Air` feeds Select Float Pick A (A 0.0, B 1.0) whose return drives Foot Placement Alpha. The component pose continues into Leg IK (Alpha 1.0).


```yaml
graph: ABP_Base.AnimGraph
section: Foot Placement trace patch
purpose: Resolve foot grounding against Camera-channel walkable surfaces.
evidence: frame_verified
nodes:
  N1: {type: Get Is on Air, pure: true, existing: true}
  N2: {type: Select Float, existing: true, pure: true, inputs: {A: 0.0, B: 1.0}}
  N3: {type: Foot Placement, existing: true, details: {Trace Settings: {Enabled: true, Complex Trace Channel: Camera, Simple Trace Channel: Camera, Max Ground Penetration: 10.0, Start Offset: -75.0, End Offset: 100.0, Sweep Radius: 5.0, Simple Collision Influence: 0.5}}}
  N4: {type: Leg IK, existing: true, inputs: {Alpha: 1.0}}
exec: []
data:
  - N1.Is on Air -> N2.Pick A
  - N2.Return Value -> N3.Alpha
  - N3.Component Pose -> N4.Component Pose
notes:
  - "Patch the existing Foot Placement Details. Keep upstream and downstream component pose inputs and outputs."
```

For the Kraken Mesh component use the existing Custom collision settings: Query Only (No Physics Collision), Object Type Pawn, Generate Overlap Events checked, Visibility Block and Camera Ignore. Pawn response is Overlap. WorldStatic, WorldDynamic, PhysicsBody, Vehicle and Destructible are Block. The collision pairing needs floor surfaces that block Camera and player contact shapes that overlap the Kraken mesh. Preserve the existing capsule and Sphere responsibilities. For the combined OPT07/OPT08 profile, apply the same collision pairing along the spline road. This check is inferred from the two modules' separate surface and collision contracts. Verify the Landscape under the spline blocks Camera, and keep the road dressing outside the character's grounding corridor where it would lift the feet.

### Attack dispatch and montage window

Add a parameterless function `Attack` with no outputs to `BPI_Kraken`. Implement it as `Event Attack` in `BP_Kraken`. On `BTT_Attack` override `Receive Execute AI` and use the controlled pawn as the message target.

```yaml
graph: BTT_Attack.EventGraph
purpose: Dispatch Kraken attack and signal synchronous task success.
evidence: frame_verified
nodes:
  N1: {type: Event Receive Execute AI, outputs: [Owner Controller, Controlled Pawn]}
  N2: {type: Attack (Message), interface: BPI_Kraken}
  N3: {type: Finish Execute, inputs: {Target: self, Success: true}}
exec:
  - N1.Then -> N2.Execute
  - N2.Then -> N3.Execute
data:
  - N1.Controlled Pawn -> N2.Target
```

Set the Anim Montage Object Reference array `Montage to Play` in this index order: `AM_KRAKEN_smashAttack`, `AM_KRAKEN_sweepAttack`, `AM_KRAKEN_sweepAttack2HitCombo`, `AM_KRAKEN_sweepSmashAttack3HitCombo`. Declare `IsKrakenAttacking` as a single Boolean initially false and `DamageAmount` as a single Integer used as an overlap counter. Attack entry resets it explicitly.

```yaml
graph: BP_Kraken.EventGraph
section: Attack montage
purpose: Reset the overlap counter then open and close the montage damage window.
evidence: frame_verified
nodes:
  N1: {type: Event Attack, interface: BPI_Kraken}
  N2: {type: Set Damage Amount, inputs: {Damage Amount: 0}}
  N3: {type: Set Is Kraken Attacking, inputs: {Is Kraken Attacking: true}}
  N4: {type: Get Mesh, pure: true}
  N5: {type: Get Montage To Play, pure: true}
  N6: {type: Random Array Item, pure: true, outputs: [Out Item, Out Index]}
  N7: {type: Play Montage, inputs: {Play Rate: 1.0, Starting Position: 0.0, Starting Section: None}}
  N8: {type: Set Is Kraken Attacking, inputs: {Is Kraken Attacking: false}}
exec:
  - N1.Then -> N2.Execute
  - N2.Then -> N3.Execute
  - N3.Then -> N7.Execute
  - N7.On Completed -> N8.Execute
data:
  - N4.Mesh -> N7.In Skeletal Mesh Component
  - N5.Montage To Play -> N6.Target Array
  - N6.Out Item -> N7.Montage to Play
notes:
  - "[COURSE_LITERAL] On Interrupted and On Blend Out have no cleanup wire in the demonstrated graph. The task does not wait for montage completion."
```

```yaml
graph: BP_Kraken.EventGraph
section: Mesh contact damage
purpose: Send an independent damage roll for the first three qualifying overlaps of the attack.
evidence: frame_verified
nodes:
  N1: {type: On Component Begin Overlap (Mesh), outputs: [Other Actor]}
  N2: {type: Get Is Kraken Attacking, pure: true}
  N3: {type: Get Damage Amount, pure: true}
  N4: {type: Less Equal, pure: true, operand_type: Integer, inputs: {B: 2}}
  N5: {type: AND Boolean, pure: true}
  N6: {type: Branch}
  N7: {type: Random Float in Range, pure: true, inputs: {Min: 5.0, Max: 8.0}}
  N8: {type: Decrease Health (Message), interface: BPI_Character}
  N9: {type: Get Damage Amount, pure: true}
  N10: {type: Increment Int, display: "++"}
exec:
  - N1.Then -> N6.Execute
  - N6.True -> N8.Execute
  - N8.Then -> N10.Execute
data:
  - N2.Is Kraken Attacking -> N5.A
  - N3.Damage Amount -> N4.A
  - N4.Return Value -> N5.B
  - N5.Return Value -> N6.Condition
  - N1.Other Actor -> N8.Target
  - N7.Return Value -> N8.Amount
  - N9.Damage Amount -> N10.Value
notes:
  - "[COURSE_LITERAL] Counter values 0, 1 and 2 pass before increment. The interface message targets Other Actor directly. A qualifying overlap still increments when its actor has no implementation of BPI_Character."
  - "Mesh Begin Overlap drives this window. Sphere Begin Overlap drives aggro and health bar visibility."
```

### Demo level restart

For the standalone course demo, use [HOOK:KrakenDemoPlayerDeath] to install one restart chain at `BP_LyraCharacter.EventGraph` Tick Sequence `Then 2`, the last observed trigger. Preserve prior outputs to the existing Sphere Trace and Debug System. Keep map travel under this Tick boundary.

```yaml
graph: BP_LyraCharacter.EventGraph
section: Demo restart on zero health
purpose: Open the current map by name after player health reaches zero.
evidence: frame_verified
nodes:
  N1: {type: Event Tick, existing: true}
  N2: {type: Sequence, existing: true, outputs: [Then 0, Then 1, Then 2]}
  N3: {type: Get Health, pure: true, existing: true}
  N4: {type: Less Equal, pure: true, operand_type: Float, inputs: {B: 0.0}}
  N5: {type: Branch}
  N6: {type: Get Current Level Name}
  N7: {type: To Name (String), pure: true}
  N8: {type: Open Level (by Name)}
exec:
  - N1.Then -> N2.Execute
  - N2.Then 2 -> N5.Execute
  - N5.True -> N6.Execute
  - N6.Then -> N8.Execute
data:
  - N3.Health -> N4.A
  - N4.Return Value -> N5.Condition
  - N6.Return Value -> N7.In String
  - N7.Return Value -> N8.Level Name
notes:
  - "Advanced travel pins are unobserved. Keep their generated defaults and verify the current map name resolves in Standalone and PIE."
  - "Bind the demo restart policy to the host game's death response when composing this unit outside its single-player test map."
```

## VERIFY

- **A** Compile both interfaces, the actor, the animation blueprint, widget and patched player. Inspect the two message targets for the respective Fire Line Trace Hit Actor wires. Inspect the true return of Fire Line Trace for Hit Bone Name, and the trace mesh hit for a valid bone.
- **A** Verify the actor initializes at 200/1000. A shell hit rolls [3,10], each of the four beak cases rolls [50,100] and the default rolls [10,50]. A lethal hit sets zero, starts the held death montage, sets IsKrakenDead and updates both bars to 0. A subsequent Damage event at zero exits at the first Branch.
- **M** Start outside the sphere and walk in and out. The widget starts hidden, shows at 0.2 on first entry without prior hits, and hides on exit while the target remains latched. An actor failing the class cast leaves visibility unchanged.
- **M** In standalone PIE test pistol and rifle against shell, a beak body, a leg and a tentacle. Both bars track the same percent and the floating numbers appear at the hit points. Include a miss and a hit on another actor. Inspect the log for the upstream physical-material issue documented above.
- **A** Verify the locomotion-only preset can omit these assets and the two optional Damage messages. When composing elsewhere, bind the player class at proximity events and forward the trace payload at the weapon extension point. Keep the Kraken state on its own actor and preserve the original trace continuations.
- **A** Compile `AIC_Kraken`, `BP_Kraken`, `BTT_Attack`, both touched animation Blueprints and `BP_LyraCharacter`. Read back the blackboard types and matching key literals. Confirm the death decorator is on Move To, and verify the left-to-right task order and both Wait settings.
- **M** Use navigation visualization to confirm walkable floor coverage. Start outside the Sphere with `Player` unset. Enter it and confirm the blackboard is set, the widget becomes visible and the Kraken starts moving. Leave the Sphere and confirm the widget hides while target selection persists.
- **M** Restart and shoot the Kraken outside proximity. Confirm the existing hit feedback fires and player index 0 becomes the chase target. Check that the Kraken uses the 1300 cm reach threshold with the shown agent and goal radius flags.
- **M** Observe Idle at rest, Walk during travel, and Idle again on a stop. Confirm the player feet stay on the floor beside the Kraken and weapon Visibility hits still reach the Kraken mesh.
- **M** Start combat and confirm successive attacks can select each of the four montages. Observe no damage for ordinary idle contacts and up to three 5.0-8.0 damage messages during a complete attack. Check counters at entry, successive overlaps and completion. Verify shield absorbs damage before health and `Health <= 0.0` reloads the current map.
- **M** Kill the Kraken while it is moving. Confirm the final death pose persists and the observed movement task aborts as soon as the blackboard key changes. Test interruption of an attack and death during pre-attack Wait separately to characterize the demonstrated callback and decorator scope.
