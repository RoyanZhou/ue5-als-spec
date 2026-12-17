# OPT03 Play weapon and animation-contact audio

## META

```yaml
spec: UE5-SPEC/2.0
id: OPT03
required: false
domain: audio_metasound_and_footsteps
source_episodes: [221, 222, 223, 224, 225, 226, 227, 228, 229, 230, 231, 232, 233, 234, 235, 236, 237, 238, 239, 240]
target_engine: "UE 5.4+"
profile_mode: parameterized
```

## REQUIRES

- CORE01 supplies cmp.character, the active camera, anim.host.base, and bpi.animation. CORE02 owns the cached `CharacterVelocity2D` vector. CORE03-CORE05 and CORE07-CORE08 supply the eligible cycle, start, stop, pivot, crouch and landing sequences. Consume these on their existing profiles.
- OPT01 and OPT02 supply the props, fired-sequence continuation and reload Montages. Bind `${CAMERA_COMPONENT}=Camera`, `${BONE_PISTOL_BARREL}=Barrel`, `${BONE_RIFLE_BARREL}=Barrel`, `${BONE_PELVIS}=pelvis`, `${BONE_FOOT_L}=foot_l`, `${BONE_FOOT_R}=foot_r` for the course profile.
- Enable MetaSounds. Use simple collision that blocks Visibility and provides the appropriate physical material.

## PROVIDES

- Randomized muzzle, impact and debris MetaSounds, `SA_Impact`, `PM_Glass`, `M_Glass`, and six point sound notifies on the two reload Montages.
- `FirePlaySound`, `FireLineTrace`, `ImpactSound` and [HOOK:AfterWeaponFireTrace].
- `MS_FootOnGround`, its presets, `AN_Land`, `AN_FootOnGround`, `ANC_LeftFoot`, `ANC_RightFoot`, and optional `GetVelocity() -> Velocity: Float` augmentation of bpi.animation. The Character and movement state are read-only to playback.

## ASSETS_USED

- Optional anim montage bindings. `opt20.montage.pistol_fire`, `opt20.montage.pistol_reload`, `opt20.montage.rifle_fire`, `opt20.montage.rifle_reload`.
- Optional anim notify bindings. `opt.footsteps.anim_notify.an_footonground`, `opt.footsteps.anim_notify.an_land`, `opt.footsteps.anim_notify.anc_leftfoot`, `opt.footsteps.anim_notify.anc_rightfoot`.
- Optional anim sequence bindings. `opt20.anim.mm_pistol_fire`, `opt20.anim.mm_pistol_reload`, `opt20.anim.mm_rifle_fire`, `opt20.anim.mm_rifle_reload`, `opt20.anim.weap_pistol_fire`, `opt20.anim.weap_pistol_reload`, `opt20.anim.weap_rifle_fire`, `opt20.anim.weap_rifle_reload`.
- Optional material bindings. `opt21.material.m_glass`.
- Optional metasound preset bindings. `opt.footsteps.metasound_preset.msp_genericleftfoot`, `opt.footsteps.metasound_preset.msp_genericrightfoot`, `opt.footsteps.metasound_preset.msp_glassleftfoot`, `opt.footsteps.metasound_preset.msp_glassrightfoot`, `opt.footsteps.metasound_preset.msp_landglass`, `opt.footsteps.metasound_preset.msp_landplaster`, `opt21.metasound_preset.msp_impactglass`, `opt21.metasound_preset.msp_impactglassdebries`, `opt21.metasound_preset.msp_impactplaster`, `opt21.metasound_preset.msp_impactplasterdebries`, `opt21.metasound_preset.msp_pistolfire`, `opt21.metasound_preset.msp_riflefire`.
- Optional metasound source bindings. `opt.footsteps.metasound_source.ms_footonground`, `opt21.metasound_source.ms_playrandomsound`.
- Optional physical material bindings. `opt21.physical_material.pm_glass`.
- Optional skeletal mesh bindings. `opt.weapon.pistol.mesh`, `opt.weapon.rifle.mesh`.
- Optional skeleton bindings. `opt.weapon.pistol.skeleton`, `opt.weapon.rifle.skeleton`.
- Optional sound attenuation bindings. `opt21.sound_attenuation.sa_impact`.
- Optional sound wave bindings. `opt.footsteps.sound_wave.weapons_pistol_noise`, `opt21.wave.lyra_impactglass_01`, `opt21.wave.lyra_impactglass_02`, `opt21.wave.lyra_impactglass_03`, `opt21.wave.lyra_impactglass_04`, `opt21.wave.lyra_impactglass_05`, `opt21.wave.lyra_impactglass_06`, `opt21.wave.lyra_impactglass_07`, `opt21.wave.lyra_impactglassdebris_01`, `opt21.wave.lyra_impactglassdebris_02`, `opt21.wave.lyra_impactglassdebris_03`, `opt21.wave.lyra_impactglassdebris_04`, `opt21.wave.lyra_impactglassdebris_05`, `opt21.wave.lyra_impactglassdebris_06`, `opt21.wave.lyra_impactglassdebris_07`, `opt21.wave.lyra_impactplaster_01`, `opt21.wave.lyra_impactplaster_02`, `opt21.wave.lyra_impactplaster_03`, `opt21.wave.lyra_impactplaster_04`, `opt21.wave.lyra_impactplaster_05`, `opt21.wave.lyra_impactplaster_06`, `opt21.wave.lyra_impactplaster_07`, `opt21.wave.lyra_impactplaster_08`, `opt21.wave.lyra_impactplaster_09`, `opt21.wave.lyra_impactplaster_10`, `opt21.wave.lyra_impactplasterdebris_01`, `opt21.wave.lyra_impactplasterdebris_02`, `opt21.wave.lyra_impactplasterdebris_03`, `opt21.wave.lyra_impactplasterdebris_04`, `opt21.wave.lyra_impactplasterdebris_05`, `opt21.wave.lyra_impactplasterdebris_06`, `opt21.wave.lyra_impactplasterdebris_07`, `opt21.wave.lyra_plyr_foot_glass_l_01`, `opt21.wave.lyra_plyr_foot_glass_l_02`, `opt21.wave.lyra_plyr_foot_glass_l_03`, `opt21.wave.lyra_plyr_foot_glass_l_04`, `opt21.wave.lyra_plyr_foot_glass_r_01`, `opt21.wave.lyra_plyr_foot_glass_r_02`, `opt21.wave.lyra_plyr_foot_glass_r_03`, `opt21.wave.lyra_plyr_foot_glass_r_04`, `opt21.wave.lyra_plyr_foot_l_01`, `opt21.wave.lyra_plyr_foot_l_02`, `opt21.wave.lyra_plyr_foot_l_03`, `opt21.wave.lyra_plyr_foot_l_04`, `opt21.wave.lyra_plyr_foot_l_05`, `opt21.wave.lyra_plyr_foot_l_06`, `opt21.wave.lyra_plyr_foot_r_01`, `opt21.wave.lyra_plyr_foot_r_02`, `opt21.wave.lyra_plyr_foot_r_03`, `opt21.wave.lyra_plyr_foot_r_04`, `opt21.wave.lyra_plyr_foot_r_05`, `opt21.wave.lyra_plyr_foot_r_06`, `opt21.wave.lyra_plyr_land_generic_01`, `opt21.wave.lyra_plyr_land_generic_02`, `opt21.wave.lyra_plyr_land_generic_03`, `opt21.wave.lyra_plyr_land_generic_04`, `opt21.wave.lyra_plyr_land_glass_01`, `opt21.wave.lyra_plyr_land_glass_02`, `opt21.wave.lyra_plyr_land_glass_03`, `opt21.wave.lyra_plyr_land_glass_04`, `opt21.wave.weapons_pistol_clipin_01`, `opt21.wave.weapons_pistol_clipout_01`, `opt21.wave.weapons_pistol_noise_interior_close_01`, `opt21.wave.weapons_pistol_noise_interior_close_02`, `opt21.wave.weapons_pistol_noise_interior_close_03`, `opt21.wave.weapons_pistol_noise_interior_close_04`, `opt21.wave.weapons_pistol_noise_interior_close_05`, `opt21.wave.weapons_pistol_noise_interior_close_06`, `opt21.wave.weapons_pistol_noise_interior_close_07`, `opt21.wave.weapons_pistol_slide_01`, `opt21.wave.weapons_rifle2_noise_interior_close_01`, `opt21.wave.weapons_rifle2_noise_interior_close_02`, `opt21.wave.weapons_rifle2_noise_interior_close_03`, `opt21.wave.weapons_rifle2_noise_interior_close_04`, `opt21.wave.weapons_rifle2_noise_interior_close_05`, `opt21.wave.weapons_rifle2_noise_interior_close_06`, `opt21.wave.weapons_rifle2_noise_interior_close_07`, `opt21.wave.weapons_rifle2_noise_interior_close_08`, `opt21.wave.weapons_rifle_bolt_01`, `opt21.wave.weapons_rifle_clipin_01`, `opt21.wave.weapons_rifle_clipout_01`.
- Optional static mesh bindings. `opt21.static_mesh.sphere`.
- Shared CORE assets. Reuse the existing CORE-owned packages. `core.abp.base`, `core.anim.cycle.pistol.jog.bwd`, `core.anim.cycle.pistol.jog.fwd`, `core.anim.cycle.pistol.jog.left`, `core.anim.cycle.pistol.jog.right`, `core.anim.cycle.pistol.walk.bwd`, `core.anim.cycle.pistol.walk.fwd`, `core.anim.cycle.pistol.walk.left`, `core.anim.cycle.pistol.walk.right`, `core.anim.cycle.rifle.jog.bwd`, `core.anim.cycle.rifle.jog.fwd`, `core.anim.cycle.rifle.jog.left`, `core.anim.cycle.rifle.jog.right`, `core.anim.cycle.rifle.walk.bwd`, `core.anim.cycle.rifle.walk.fwd`, `core.anim.cycle.rifle.walk.left`, `core.anim.cycle.rifle.walk.right`, `core.anim.cycle.unarmed.jog.bwd`, `core.anim.cycle.unarmed.jog.fwd`, `core.anim.cycle.unarmed.jog.left`.
- Shared CORE assets. Reuse the existing CORE-owned packages. `core.anim.cycle.unarmed.jog.right`, `core.anim.cycle.unarmed.walk.bwd`, `core.anim.cycle.unarmed.walk.fwd`, `core.anim.cycle.unarmed.walk.left`, `core.anim.cycle.unarmed.walk.right`, `core.anim.unarmed.jump_recoveryadditive`, `core.bp.character`, `core.bpi.animation`, `core.characters.abp_manny_postprocess`, `core.characters.sk_mannequin`, `core.characters.skm_manny`, `core.crouch.pistol.walk_bwd`, `core.crouch.pistol.walk_bwd_pivot`, `core.crouch.pistol.walk_bwd_start`, `core.crouch.pistol.walk_bwd_stop`, `core.crouch.pistol.walk_fwd`, `core.crouch.pistol.walk_fwd_pivot`, `core.crouch.pistol.walk_fwd_start`, `core.crouch.pistol.walk_fwd_stop`, `core.crouch.pistol.walk_left`.
- Shared CORE assets. Reuse the existing CORE-owned packages. `core.crouch.pistol.walk_left_pivot`, `core.crouch.pistol.walk_left_start`, `core.crouch.pistol.walk_left_stop`, `core.crouch.pistol.walk_right`, `core.crouch.pistol.walk_right_pivot`, `core.crouch.pistol.walk_right_start`, `core.crouch.pistol.walk_right_stop`, `core.crouch.rifle.walk_bwd`, `core.crouch.rifle.walk_bwd_pivot`, `core.crouch.rifle.walk_bwd_start`, `core.crouch.rifle.walk_bwd_stop`, `core.crouch.rifle.walk_fwd`, `core.crouch.rifle.walk_fwd_pivot`, `core.crouch.rifle.walk_fwd_start`, `core.crouch.rifle.walk_fwd_stop`, `core.crouch.rifle.walk_left`, `core.crouch.rifle.walk_left_pivot`, `core.crouch.rifle.walk_left_start`, `core.crouch.rifle.walk_left_stop`, `core.crouch.rifle.walk_right`.
- Shared CORE assets. Reuse the existing CORE-owned packages. `core.crouch.rifle.walk_right_pivot`, `core.crouch.rifle.walk_right_start`, `core.crouch.rifle.walk_right_stop`, `core.crouch.unarmed.walk_bwd`, `core.crouch.unarmed.walk_bwd_pivot`, `core.crouch.unarmed.walk_bwd_start`, `core.crouch.unarmed.walk_bwd_stop`, `core.crouch.unarmed.walk_fwd`, `core.crouch.unarmed.walk_fwd_pivot`, `core.crouch.unarmed.walk_fwd_start`, `core.crouch.unarmed.walk_fwd_stop`, `core.crouch.unarmed.walk_left`, `core.crouch.unarmed.walk_left_pivot`, `core.crouch.unarmed.walk_left_start`, `core.crouch.unarmed.walk_left_stop`, `core.crouch.unarmed.walk_right`, `core.crouch.unarmed.walk_right_pivot`, `core.crouch.unarmed.walk_right_start`, `core.crouch.unarmed.walk_right_stop`, `core.dt.gun_gates`.
- Shared CORE assets. Reuse the existing CORE-owned packages. `core.level.main`, `core.pivot.anim.pistol.jog.bwd`, `core.pivot.anim.pistol.jog.fwd`, `core.pivot.anim.pistol.jog.left`, `core.pivot.anim.pistol.jog.right`, `core.pivot.anim.pistol.walk.bwd`, `core.pivot.anim.pistol.walk.fwd`, `core.pivot.anim.pistol.walk.left`, `core.pivot.anim.pistol.walk.right`, `core.pivot.anim.rifle.jog.bwd`, `core.pivot.anim.rifle.jog.fwd`, `core.pivot.anim.rifle.jog.left`, `core.pivot.anim.rifle.jog.right`, `core.pivot.anim.rifle.walk.bwd`, `core.pivot.anim.rifle.walk.fwd`, `core.pivot.anim.rifle.walk.left`, `core.pivot.anim.rifle.walk.right`, `core.pivot.anim.unarmed.jog.bwd`, `core.pivot.anim.unarmed.jog.fwd`, `core.pivot.anim.unarmed.jog.left`.
- Shared CORE assets. Reuse the existing CORE-owned packages. `core.pivot.anim.unarmed.jog.right`, `core.pivot.anim.unarmed.walk.bwd`, `core.pivot.anim.unarmed.walk.fwd`, `core.pivot.anim.unarmed.walk.left`, `core.pivot.anim.unarmed.walk.right`, `core.pivot.exit_notify`, `core.start.pistol_jog_bwd`, `core.start.pistol_jog_fwd`, `core.start.pistol_jog_left`, `core.start.pistol_jog_right`, `core.start.pistol_walk_bwd`, `core.start.pistol_walk_fwd`, `core.start.pistol_walk_left`, `core.start.pistol_walk_right`, `core.start.rifle_jog_bwd`, `core.start.rifle_jog_fwd`, `core.start.rifle_jog_left`, `core.start.rifle_jog_right`, `core.start.rifle_walk_bwd`, `core.start.rifle_walk_fwd`.
- Shared CORE assets. Reuse the existing CORE-owned packages. `core.start.rifle_walk_left`, `core.start.rifle_walk_right`, `core.start.unarmed_jog_bwd`, `core.start.unarmed_jog_fwd`, `core.start.unarmed_jog_left`, `core.start.unarmed_jog_right`, `core.start.unarmed_walk_bwd`, `core.start.unarmed_walk_fwd`, `core.start.unarmed_walk_left`, `core.start.unarmed_walk_right`, `core.stop.pistol.jog.bwd`, `core.stop.pistol.jog.fwd`, `core.stop.pistol.jog.left`, `core.stop.pistol.jog.right`, `core.stop.pistol.walk.bwd`, `core.stop.pistol.walk.fwd`, `core.stop.pistol.walk.left`, `core.stop.pistol.walk.right`, `core.stop.rifle.jog.bwd`, `core.stop.rifle.jog.fwd`.
- Shared CORE assets. Reuse the existing CORE-owned packages. `core.stop.rifle.jog.left`, `core.stop.rifle.jog.right`, `core.stop.rifle.walk.bwd`, `core.stop.rifle.walk.fwd`, `core.stop.rifle.walk.left`, `core.stop.rifle.walk.right`, `core.stop.unarmed.jog.bwd`, `core.stop.unarmed.jog.fwd`, `core.stop.unarmed.jog.left`, `core.stop.unarmed.jog.right`, `core.stop.unarmed.walk.bwd`, `core.stop.unarmed.walk.fwd`, `core.stop.unarmed.walk.left`, `core.stop.unarmed.walk.right`, `core.template.test_cube`.

## SPEC

### Weapon audio and physical surfaces

#### 1. Sound Wave import

Episode 221 02:30-03:05. In the Content Browser at `/Game/ALS`, import the entire `Sounds` folder from `221 - 220.Sounds.zip` and retain its folder names, including lowercase `Weapon/rifle`. Import 80 WAV members as Sound Waves. The asset browser confirms 80 imported items. The 28 character landing and walk/jog samples are imported here. Runtime consumers in this unit use the 31 impact/debris waves and the 21 weapon waves. Archive member paths are exact. Package paths for items not individually hovered are inferred from the demonstrated bulk import hierarchy and matching source basenames.

#### 2. Random one-shot MetaSound Source and presets

Create `/Game/ALS/MetaSound/MS_PLayRandomSound` as a MetaSound Source using Mono output and `UE.Source.OneShot`. Create the input `Sounds` as `WaveAsset` with `Is Array=true`, `Is Constructor Pin=false`, and sort order 0. Its base default contains pistol fire variants 01-07. Evidence is episode 223 02:55-06:20. Gate the Wave Player from the Random Get trigger output so selection happens before playback.

```yaml
graph: "MS_PLayRandomSound.MetaSound"
purpose: "Select one wave on play and signal when the selected wave ends."
evidence: frame_verified
nodes:
  N1: {"type":"Input","name":"On Play"}
  N2: {"type":"Input","name":"Sounds","datatype":"WaveAsset:Array"}
  N3: {"type":"Random Get (WaveAsset:Array)","inputs":{"Seed":5,"No Repeats":1,"Enable Shared State":false}}
  N4: {"type":"Wave Player (1.0, Mono)","inputs":{"Start Time":0,"Pitch Shift":0,"Loop":false,"Loop Start":0,"Loop Duration":-1}}
  N5: {"type":"Output","name":"On Finished"}
  N6: {"type":"Output","name":"Out Mono"}
exec:
  - N1.On Play -> N3.Next
  - N3.On Next -> N4.Play
  - N4.On Finished -> N5.On Finished
data:
  - N2.Sounds -> N3.In Array
  - N3.Value -> N4.Wave Asset
  - N4.Out Mono -> N6.Out Mono
notes:
  - "MetaSound trigger edges are listed under exec. Reset, Weights, and Stop are unconnected."
  - "The visible seed and shared-state configuration does not establish unique wave choices across separate source instances."
```

Create the six MetaSound Source presets in the same folder. Use Create MetaSound Source Preset from the source for the first four. Duplicate the two plaster presets to produce the corresponding glass presets. Enable `Override Inherited Default` on `Sounds` and populate the following selections. The asset membership is frame-verified plus exact archive names. Ascending suffix order is inferred from the ordered Content Browser batch selection. Inspect each array if exact index order matters.

| Preset | Under `/Game/ALS/Sounds` | Wave prefix | Inclusive suffixes | Source attenuation |
|---|---|---|---|---|
| `MSP_PistolFire` | `Weapon/Pistol/Fire` | `Weapons_Pistol_Noise-Interior-Close_` | 01-07 (7) | Source default |
| `MSP_RifleFire` | `Weapon/rifle/Fire` | `Weapons_Rifle2_Noise-Interior-Close_` | 01-08 (8) | Source default |
| `MSP_ImpactPlaster` | `Impacts/Plaster` | `Lyra_ImpactPlaster_` | 01-10 (10) | `SA_Impact` |
| `MSP_ImpactPlasterDebries` | `Impacts/Plaster` | `Lyra_ImpactPlasterDebris_` | 01-07 (7) | `SA_Impact` |
| `MSP_ImpactGlass` | `Impacts/Glass` | `Lyra_ImpactGlass_` | 01-07 (7) | `SA_Impact` |
| `MSP_ImpactGlassDebries` | `Impacts/Glass` | `Lyra_ImpactGlassDebris_` | 01-07 (7) | `SA_Impact` |

All six expose the parent graph through the same preset wrapper. Evidence is episode 224 01:18-02:33, 226 03:05-03:39 and 229 01:32-02:23.

```yaml
graph: "MSP_*.MetaSound"
purpose: "Forward preset inputs and outputs through the existing parent Source."
evidence: frame_verified
nodes:
  N1: {"type":"Input","name":"On Play"}
  N2: {"type":"Input","name":"Sounds"}
  N3: {"type":"MS_PLayRandomSound","existing":true}
  N4: {"type":"Output","name":"On Finished"}
  N5: {"type":"Output","name":"Out Mono"}
exec:
  - N1.On Play -> N3.On Play
  - N3.On Finished -> N4.On Finished
data:
  - N2.Sounds -> N3.Sounds
  - N3.Out Mono -> N5.Out Mono
```

#### 3. Impact attenuation

Create `/Game/ALS/MetaSound/SA_Impact` as Sound Attenuation. Episode 227 02:35-03:55 is `frame_verified`.

```yaml
asset: SA_Impact
class: SoundAttenuation
evidence: frame_verified
details:
  Enable Volume Attenuation: true
  Attenuation Function: Linear
  Attenuation Shape: Sphere
  Inner Radius: 400.0
  Falloff Distance: 3600.0
  Enable Spatialization: true
  Spatialization Method: Panning
  Binaural Radius: 0.0
  Non Spatialized Radius Start: 0.0
  Non Spatialized Radius End: 0.0
  Non Spatialized Radius Mode: Omni Directional
  3D Stereo Spread: 200.0
  Normalize 3D Stereo Sounds: false
  Spatialization Plugin Settings: []
  Enable Air Absorption: false
  Enable Listener Focus: false
```

Assign `SA_Impact` in Source > Attenuation Settings on both plaster presets. Enable Source > Developer > Enable Attenuation Debug. Preserve those source settings when duplicating the plaster presets for glass. Glass source settings are `inferred` from asset duplication and the later range demonstration. The glass Source panel itself is `unobserved`. Linear falloff starts at 400 cm and extends another 3600 cm. For the course debug visualization use `au.3dVisualize.Attenuation true` in the running preview console.

#### 4. Physical surfaces and test level

1. In Project Settings > Engine > Physics > Physical Surface set `SurfaceType1` to `Glass`. Keep `SurfaceType_Default` labeled `Default`. Close Project Settings to commit the edit.
2. Create `/Game/ALS/PhysicsMaterial/PM_Glass` as Physical Material. Set Physical Properties > Surface Type to `Glass`. The visible physical defaults are Friction 0.7, Static Friction 0.0, Restitution 0.3, Density 1.0, Sleep Linear Velocity Threshold 1.0, Sleep Angular Velocity Threshold 0.05, Sleep Counter Threshold 4, and Raise Mass to Power 0.75. Both combine modes display Average with their override checkboxes cleared.
3. In `Level01` set the flattened `Cube` actor's Collision > Phys Material Override to `PM_Glass`. Keep the large `Floor` as the `Default` test surface.
4. Create `/Game/ALS/Material/M_Glass` as Surface / Opaque / Default Lit. In Material Details assign `PM_Glass` to Phys Material. Set `Cube` material Element 0 to `M_Glass`. Add Shapes > Sphere beside the slab, enlarge it so its upper part is targetable and set its Element 0 to `M_Glass`. The Sphere Phys Material Override is None. Its exact final transform is `unobserved`. Fit the sphere near the slab with visible, separately targetable simple collision. Evidence is episode 228 00:45-05:55.

```yaml
graph: "M_Glass.Material Graph"
purpose: "Label glass test geometry with a blue glossy material and bind its physical material."
evidence: frame_verified
nodes:
  N1: {"type":"Constant3Vector","inputs":{"X":0.248555,"Y":0.422347,"Z":1}}
  N2: {"type":"Constant","inputs":{"Value":0}}
  N3: {"type":"Constant","inputs":{"Value":1}}
  N4: {"type":"Constant","inputs":{"Value":0}}
  N5: {"type":"Material Output","name":"M_Glass","details":{"Phys Material":"PM_Glass","Phys Material Mask":"None","Material Domain":"Surface","Blend Mode":"Opaque","Shading Model":"Default Lit","Two Sided":false,"Use Material Attributes":false}}
exec: []
data:
  - N1.RGB -> N5.Base Color
  - N2.Value -> N5.Metallic
  - N3.Value -> N5.Specular
  - N4.Value -> N5.Roughness
notes:
  - "The first vector output is the combined RGB pin. Scalar outputs are unlabeled in the editor."
```

#### 5. Final Blueprint patches

Add the two public, impure functions to `${CHAR_BP}`. Keep the ordering of the existing fire gates, character Montage and prop playback. The functions read the course bindings and leave weapon state under the upstream owner.

`FirePlaySound` accepts `Sound` (Sound Base object reference), `Gun` (Skinned Mesh Component object reference) and `BoneName` (Name). Call nodes display the pins in that order. The entry node shown while editing uses Gun, Bone Name, Sound before reordering. There are no output parameters. Evidence is episode 222 03:15-06:54 and 224 02:43-02:59.

```yaml
graph: "BP_LyraCharacter.FirePlaySound"
purpose: "Play one sound at the chosen prop bone's world location."
evidence: frame_verified
nodes:
  N1: {"type":"Function Entry","name":"Fire Play Sound","outputs":["Sound","Gun","Bone Name"]}
  N2: {"type":"Get Bone Transform","pure":true,"inputs":{"Transform Space":"RTS World"}}
  N3: {"type":"Break Transform","pure":true}
  N4: {"type":"Play Sound at Location"}
exec:
  - N1.Then -> N4.Execute
data:
  - N1.Gun -> N2.Target
  - N1.Bone Name -> N2.In Bone Name
  - N2.Return Value -> N3.In Transform
  - N3.Location -> N4.Location
  - N1.Sound -> N4.Sound
notes:
  - "Rotation and Scale are unused. Use default advanced pins on Play Sound at Location."
```

`FireLineTrace` accepts no inputs and returns three Vectors (`ImpactPoint`, `Normal`, `ImpactNormal`), Physical Material reference `PhysMat`, Actor reference `HitActor`, and Boolean `IsHitSomething`. The trace starts at the world position of the camera. The miss return uses the computed end vector. Evidence is episode 225 01:20-05:50 and 226 04:10-04:44.

```yaml
graph: "BP_LyraCharacter.FireLineTrace"
purpose: "Find the blocking hit for the optional camera-driven audio effect."
evidence: frame_verified
nodes:
  N1: {"type":"Function Entry","name":"Fire Line Trace"}
  N2: {"type":"Get Camera","asset_binding":"${CAMERA_COMPONENT}","pure":true,"existing":true}
  N3: {"type":"Get World Location","pure":true}
  N4: {"type":"Get Forward Vector","pure":true}
  N5: {"type":"Multiply (Vector * Float)","pure":true,"inputs":{"B":50000000}}
  N6: {"type":"Add (Vector + Vector)","pure":true}
  N7: {"type":"Line Trace By Channel","inputs":{"Trace Channel":"Visibility","Trace Complex":false,"Actors to Ignore":[],"Draw Debug Type":"None","Ignore Self":true}}
  N8: {"type":"Branch"}
  N9: {"type":"Break Hit Result","pure":true}
  N10: {"type":"Return Node","inputs":{"Is Hit Something":true}}
  N11: {"type":"Return Node","inputs":{"Normal":[0,0,0],"Impact Normal":[0,0,0],"Phys Mat":null,"Hit Actor":null,"Is Hit Something":false}}
exec:
  - N1.Then -> N7.Execute
  - N7.Then -> N8.Execute
  - N8.True -> N10.Execute
  - N8.False -> N11.Execute
data:
  - N2.Camera -> N3.Target
  - N2.Camera -> N4.Target
  - N3.Return Value -> N7.Start
  - N4.Return Value -> N5.A
  - N3.Return Value -> N6.A
  - N5.Return Value -> N6.B
  - N6.Return Value -> N7.End
  - N7.Return Value -> N8.Condition
  - N7.Out Hit -> N9.Hit
  - N9.Impact Point -> N10.Impact Point
  - N9.Normal -> N10.Normal
  - N9.Impact Normal -> N10.Impact Normal
  - N9.Phys Mat -> N10.Phys Mat
  - N9.Hit Actor -> N10.Hit Actor
  - N6.Return Value -> N11.Impact Point
notes:
  - "[COURSE_LITERAL] Use the trace Return Value as the branch condition. End is wired directly through a reroute to the miss return."
  - "Add and Multiply use the top and bottom operand pins A and B in that order."
```

Dispatch each accepted prop fire at [HOOK:AfterWeaponPropFire] through the table. Call Fire Play Sound, then Fire Line Trace once. Pass the hit data through [HOOK:AfterWeaponFireTrace]. With OPT04 omitted, invoke Impact Sound directly. With OPT04 enabled, its Sequence is the sole continuation of the trace and calls the same Impact Sound once on Then 0.

| Accepted prop | Gun reference | Sound | Bone Name |
|---|---|---|---|
| Pistol | Pistol | MSP_PistolFire | `${BONE_PISTOL_BARREL}` |
| Rifle | Rifle | MSP_RifleFire | `${BONE_RIFLE_BARREL}` |

#### Shared impact audio

[COURSE_LITERAL] In the reconciled graph, both weapons use ImpactSound(ImpactLocation: Vector, PhysicsMaterial: Physical Material reference, IsHitSomething: Boolean). Bind those inputs to the same trace call's Impact Point, Phys Mat and Is Hit Something. This function preserves the surface switch and primary/debris playback extracted in episode 244. The miss branch terminates. Keep advanced sound call options at the node defaults when their pins are unobserved.

```yaml
graph: BP_LyraCharacter.ImpactSound
purpose: Play the existing impact and debris sounds once at a hit point.
evidence: frame_verified
nodes:
  N1: {type: Function Entry, outputs: [Impact Location, Physics Material, Is Hit Something]}
  N2: {type: Branch}
  N3: {type: Get Surface Type, pure: true, outputs: [Surface Type]}
  N4: {type: Switch on EPhysicalSurface, outputs: [Default, Glass]}
  N5: {type: Play Sound at Location, inputs: {Sound: MSP_ImpactPlaster}}
  N6: {type: Play Sound at Location, inputs: {Sound: MSP_ImpactPlasterDebries}}
  N7: {type: Play Sound at Location, inputs: {Sound: MSP_ImpactGlass}}
  N8: {type: Play Sound at Location, inputs: {Sound: MSP_ImpactGlassDebries}}
exec:
  - N1.Then -> N2.Execute
  - N2.True -> N4.Execute
  - N4.Default -> N5.Execute
  - N5.Then -> N6.Execute
  - N4.Glass -> N7.Execute
  - N7.Then -> N8.Execute
data:
  - N1.Is Hit Something -> N2.Condition
  - N1.Physics Material -> N3.Target
  - N3.Surface Type -> N4.Selection
  - N1.Impact Location -> N5.Location
  - N1.Impact Location -> N6.Location
  - N1.Impact Location -> N7.Location
  - N1.Impact Location -> N8.Location
notes:
  - "N3 is the Physical Material property getter labeled Surface Type. N2.False is unwired."
```

Compile and save the Character Blueprint.

#### 6. Reload Montage cues

Episode 230 edits `AM_MM_Pistol_Reload` and episode 231 edits `AM_MM_Rifle_Reload`. Each Montage contains one full segment of `MM_Pistol_Reload` or `MM_Rifle_Reload` in `ALS.UpperBody`. The existing section is `Default` at 0 with natural end. Retain the upstream segment settings (source start 0, full source length, segment Play Rate 1, one loop count). Use the timeline readback and upstream build contract for segment metadata. The segment Details values are `unobserved` here. The visible spans are 60 frames / 2.0 s and 66 frames / 2.2 s at 30 fps.
For a composed profile, resolve the slot named in the Montage description through OPT02's `${COMBAT_RELOAD_SLOT}` binding. Both Montages show Blend Mode In and Out `Standard`, Blend In 0.1 s and Blend Out 0.35 s with `Hermite-Cubic InOut`, custom curves and blend profiles None, Blend Out Trigger Time -1, Enable Auto Blend Out true, Rate Scale 1 and Loop false. Montage curve count on the shown track is 0. Retain the source sequences and their existing curves.

Add each as a single-point `AnimNotify_PlaySound` from Add Notify > Play Sound. `EndTime=StartTime` and Duration = 0. Payload defaults in visible samples are Volume Multiplier 1, Pitch Multiplier 1, Follow false, Preview Ignore Attenuation false, Attach Name empty, Notify Trigger Chance 1, Trigger on Dedicated Server true, Trigger on Follower false and Notify Filter Type No Filtering. Assign the Sound wave for each row. For the alternate profile, scrub the matching character and prop clips together and align the transient to the matching action.

Exact serialized timestamps are `unobserved`. Use the following inferred starts from the timeline marker positions and direct scrub labels. Refit at subframe precision in the destination sequence if the action falls between frames.

| Montage | Track | Start (s, approximate) | Sound |
|---|---:|---:|---|
| `AM_MM_Pistol_Reload` | 1 | 0.26 | `Weapons_Pistol_ClipOut_01` |
| `AM_MM_Pistol_Reload` | 1 | 1.00 | `Weapons_Pistol_ClipIn_01` |
| `AM_MM_Pistol_Reload` | 2, below 1 | 1.39 | `Weapons_Pistol_Slide_01` |
| `AM_MM_Rifle_Reload` | 1 | 0.35 | `Weapons_Rifle_ClipOut_01` |
| `AM_MM_Rifle_Reload` | 1 | 1.00 | `Weapons_Rifle_ClipIn_01` |
| `AM_MM_Rifle_Reload` | 2, above 1 | 1.49 | `Weapons_Rifle_Bolt_01` |

### Foot and landing audio

#### Landing presets

Create a MetaSound Source preset from `MS_PLayRandomSound`. Name it `MSP_LandGlass`, duplicate it as `MSP_LandPlaster`, then set `Sounds` in each preset with `Override Inherited Default` enabled. Clear the inherited array before adding the selected waves. In `/Game/ALS/Sounds/Character/Land`, use all four `Glass/Lyra_Plyr_Land_Glass_01` through `04` in Glass and all four `Generic/Lyra_Plyr_Land_Generic_01` through `04` in Plaster. For reproduction, order the selected files by numbered suffix. Evidence is frame_verified for the selection and override. Exact stored array ordering is unobserved. If the original preset is available, preserve its array order.

```yaml
graph: MSP_LandGlass_and_MSP_LandPlaster
purpose: Forward the inherited source trigger and sound set.
evidence: frame_verified
nodes:
  N1: {type: Input, outputs: [On Play]}
  N2: {type: Input, outputs: [Sounds]}
  N3: {type: MS_PLayRandomSound, existing: true}
  N4: {type: Output, inputs: {On Finished: connected}}
  N5: {type: Output, inputs: {Out Mono: connected}}
exec:
  - N1.On Play -> N3.On Play
  - N3.On Finished -> N4.On Finished
data:
  - N2.Sounds -> N3.Sounds
  - N3.Out Mono -> N5.Out Mono
```

#### Landing notification

Create a Blueprint derived from `AnimNotify`. Name it `AN_Land` and override `Received Notify (const)`. Use instant notify `AN_Land` on track `1` at authored time `0.000000 s` of `MM_Unarmed_Jump_RecoveryAdditive`. The timeline start and trigger panel are frame_verified. The exact linked time and threshold are uasset_readback.

```yaml
graph: AN_Land.Received_Notify
purpose: Choose a one-shot landing source from the physical material and play at the hit point.
evidence: frame_verified
nodes:
  N1: {type: Received Notify, outputs: [Mesh Comp, Animation, Event Reference]}
  N2: {type: Get Bone Transform, pure: true, inputs: {In Bone Name: "${BONE_PELVIS}", Transform Space: RTS World}}
  N3: {type: Break Transform, pure: true, outputs: [Location, Rotation, Scale]}
  N4: {type: Multiply, class: "UKismetMathLibrary::Multiply_VectorVector", pure: true, inputs: {B: [0.0, 0.0, -500.0]}}
  N5: {type: Line Trace By Channel, inputs: {Trace Channel: Visibility, Trace Complex: false, Actors to Ignore: [], Draw Debug Type: None, Ignore Self: true}}
  N6: {type: Break Hit Result, pure: true}
  N7: {type: Get Surface Type (Physical Material property), pure: true}
  N8: {type: Switch on EPhysicalSurface, outputs: [Default, Glass]}
  N9: {type: Play Sound at Location, inputs: {Sound: MSP_LandPlaster}}
  N10: {type: Play Sound at Location, inputs: {Sound: MSP_LandGlass}}
  N11: {type: Return Node, inputs: {Return Value: true}}
exec:
  - N1.Then -> N5.Execute
  - N5.Then -> N8.Execute
  - N8.Default -> N9.Execute
  - N8.Glass -> N10.Execute
  - N9.Then -> N11.Execute
  - N10.Then -> N11.Execute
data:
  - N1.Mesh Comp -> N2.Target
  - N2.Return Value -> N3.In Transform
  - N3.Location -> N4.A
  - N3.Location -> N5.Start
  - N4.Return Value -> N5.End
  - N5.Out Hit -> N6.Hit
  - N6.Phys Mat -> N7.Target
  - N7.Surface Type -> N8.Selection
  - N6.Impact Point -> N9.Location
  - N6.Impact Point -> N10.Location
notes:
  - "[COURSE_LITERAL] The operator is componentwise vector multiply. The absolute endpoint is (0,0,-500*Start.Z). The line can slant toward the world origin."
  - "The trace Return Value is disconnected. The switch reads the Phys Mat property directly."
```

#### Footstep MetaSound source and presets

Create `MS_FootOnGround` as a mono MetaSound Source implementing `UE.Source.OneShot`. `Sounds` is a non-constructor WaveAsset array with the six generic left-foot waves as the course source default. `Volume` is a non-array, non-constructor Float. Its default is `5.0`, editor range `0.0-5.0`, Widget `Knob`, and Value Type `Linear` (frame_verified at 237 04:20 and 239 01:35).

```yaml
graph: MS_FootOnGround
purpose: Select and play one wave, scale its mono signal with Volume, and finish when playback ends.
evidence: frame_verified
nodes:
  N1: {type: Input, outputs: [On Play]}
  N2: {type: Input, outputs: [Sounds]}
  N3: {type: "Random Get (WaveAsset:Array)", inputs: {Seed: 5, No Repeats: 1, Enable Shared State: false}}
  N4: {type: "Wave Player (1.0, Mono)", inputs: {Start Time: 0.0, Pitch Shift: 0.0, Loop: false, Loop Start: 0.0, Loop Duration: -1.0}}
  N5: {type: Input, outputs: [Volume]}
  N6: {type: Mono Mixer (2), inputs: {Gain 1 (Lin): 1.0}}
  N7: {type: Output, inputs: {On Finished: connected}}
  N8: {type: Output, inputs: {Out Mono: connected}}
exec:
  - N1.On Play -> N3.Next
  - N3.On Next -> N4.Play
  - N4.On Finished -> N7.On Finished
data:
  - N2.Sounds -> N3.In Array
  - N3.Value -> N4.Wave Asset
  - N4.Out Mono -> N6.In 0
  - N5.Volume -> N6.Gain 0 (Lin)
  - N6.Out -> N8.Out Mono
notes:
  - "[COURSE_LITERAL] Weights, Reset, Stop and mixer In 1 are disconnected. The seed and per-instance shared-state setting are preserved."
```

Create the four following MetaSound Source presets from `MS_FootOnGround`. Enable the override on `Sounds`. Clear inherited entries, then populate the array with the selected WAV assets. Use the parent `Volume` input and inherited default. Wave paths are relative to `/Game/ALS/Sounds/Character/WalkJog`. The suffix range is inclusive.

| Preset | Wave set | Count |
|---|---|---:|
| `MSP_GenericLeftFoot` | `Generic/Lyra_Plyr_Foot_L_01` to `06` | 6 |
| `MSP_GenericRightFoot` | `Generic/Lyra_Plyr_Foot_R_01` to `06` | 6 |
| `MSP_GlassLeftFoot` | `Glass/Lyra_Plyr_Foot_Glass_L_01` to `04` | 4 |
| `MSP_GlassRightFoot` | `Glass/Lyra_Plyr_Foot_Glass_R_01` to `04` | 4 |

```yaml
graph: MSP_GenericLeftFoot_and_MSP_GenericRightFoot_and_MSP_GlassLeftFoot_and_MSP_GlassRightFoot
purpose: Forward the per-foot, per-surface samples and runtime gain to the shared footstep source.
evidence: frame_verified
nodes:
  N1: {type: Input, outputs: [On Play]}
  N2: {type: Input, outputs: [Sounds]}
  N3: {type: Input, outputs: [Volume]}
  N4: {type: MS_FootOnGround, existing: true}
  N5: {type: Output, inputs: {On Finished: connected}}
  N6: {type: Output, inputs: {Out Mono: connected}}
exec:
  - N1.On Play -> N4.On Play
  - N4.On Finished -> N5.On Finished
data:
  - N2.Sounds -> N4.Sounds
  - N3.Volume -> N4.Volume
  - N4.Out Mono -> N6.Out Mono
```

#### Speed interface

Add impure interface function `GetVelocity` (shown as `Get Velocity`) with output `Velocity` of type Float and no inputs. Implement it on `${ABP_ASSET}` and compile both.

```yaml
graph: "${ABP_ASSET}.GetVelocity"
purpose: Return the magnitude of the existing horizontal locomotion velocity vector.
evidence: frame_verified
nodes:
  N1: {type: Get Velocity, kind: Function Entry}
  N2: {type: Get Character Velocity 2D, variable: CharacterVelocity2D, pure: true, existing: true}
  N3: {type: Vector Length XY, pure: true}
  N4: {type: Return Node}
exec:
  - N1.Then -> N4.Execute
data:
  - N2.Character Velocity 2D -> N3.A
  - N3.Return Value -> N4.Velocity
```

The 500 cm/s input ceiling is a literal. The instructor consults `/Game/ALS/DataTables/DT_GunGates` with row type `S_GateSetting` (240 03:06, frame_verified). No DataTable node is part of the notify. The reference rows are below.

| Row | MaxWalkSpeed | MaxAcceleration | BrakingDeceleration |
|---|---:|---:|---:|
| UnarmedWalk | 250 | 250 | 250 |
| UnarmedJog | 500 | 500 | 500 |
| UnarmedCrouch | 200 | 200 | 200 |
| PistolWalk | 250 | 250 | 250 |
| PistolJog | 500 | 500 | 500 |
| PistolCrouch | 200 | 200 | 200 |
| RifleWalk | 200 | 200 | 400 |
| RifleJog | 400 | 400 | 600 |
| RifleCrouch | 150 | 150 | 200 |

Each shown row has `BrakingFrictionFactor=1.0`, `BrakingFriction=0.0`, and `UseSeperateBrakingFriction=true` (course spelling, frame_verified).

#### Shared footstep notification

Create `AN_FootOnGround` as a Blueprint derived from `AnimNotify`. Override `Received Notify (const)`. Add fields `Bone Name` (Name), `DefaultSound` and `GlassSound` (Sound Base Object Reference). The snapshot parent defaults are `${BONE_FOOT_L}`, `Lyra_Plyr_Foot_L_01`, and `Lyra_Plyr_Foot_Glass_L_01` (uasset_readback at episode 238). The child presets supply the active sound values. Declare `Volume` as a local Float in the override and set it before tracing.

```yaml
graph: AN_FootOnGround.Received_Notify
purpose: Sample planar speed and the contacting foot's surface, then set Volume on the spawned one-shot.
evidence: frame_verified
nodes:
  N1: {type: Received Notify, outputs: [Mesh Comp, Animation, Event Reference]}
  N2: {type: Get Anim Instance, pure: true}
  N3: {type: Get Velocity (Message), interface: BPI_AnimationBlueprintInteraface, outputs: [Velocity]}
  N4: {type: Map Range Clamped, pure: true, inputs: {In Range A: 0.0, In Range B: 500.0, Out Range A: 0.0, Out Range B: 5.0}}
  N5: {type: Set local variable, variable: Volume}
  N6: {type: Get Bone Name, variable: Bone Name, pure: true}
  N7: {type: Get Bone Transform, pure: true, inputs: {Transform Space: RTS World}}
  N8: {type: Break Transform, pure: true, outputs: [Location, Rotation, Scale]}
  N9: {type: Multiply, class: "UKismetMathLibrary::Multiply_VectorVector", pure: true, inputs: {B: [0.0, 0.0, -500.0]}}
  N10: {type: Line Trace By Channel, inputs: {Trace Channel: Visibility, Trace Complex: false, Actors to Ignore: [], Draw Debug Type: None, Ignore Self: true}}
  N11: {type: Break Hit Result, pure: true}
  N12: {type: Get Surface Type (Physical Material property), pure: true}
  N13: {type: Switch on EPhysicalSurface, outputs: [Default, Glass]}
  N14: {type: Get Default Sound, variable: DefaultSound, pure: true}
  N15: {type: Get Glass Sound, variable: GlassSound, pure: true}
  N16: {type: Spawn Sound at Location}
  N17: {type: Spawn Sound at Location}
  N18: {type: Get local variable, variable: Volume, pure: true}
  N19: {type: Get local variable, variable: Volume, pure: true}
  N20: {type: Set Float Parameter, target: Audio Component, inputs: {In Name: Volume}}
  N21: {type: Set Float Parameter, target: Audio Component, inputs: {In Name: Volume}}
  N22: {type: Return Node, inputs: {Return Value: true}}
exec:
  - N1.Then -> N3.Execute
  - N3.Then -> N5.Execute
  - N5.Then -> N10.Execute
  - N10.Then -> N13.Execute
  - N13.Default -> N16.Execute
  - N13.Glass -> N17.Execute
  - N16.Then -> N20.Execute
  - N17.Then -> N21.Execute
  - N20.Then -> N22.Execute
  - N21.Then -> N22.Execute
data:
  - N1.Mesh Comp -> N2.Target
  - N2.Return Value -> N3.Target
  - N3.Velocity -> N4.Value
  - N4.Return Value -> N5.Volume
  - N1.Mesh Comp -> N7.Target
  - N6.Bone Name -> N7.In Bone Name
  - N7.Return Value -> N8.In Transform
  - N8.Location -> N9.A
  - N8.Location -> N10.Start
  - N9.Return Value -> N10.End
  - N10.Out Hit -> N11.Hit
  - N11.Phys Mat -> N12.Target
  - N12.Surface Type -> N13.Selection
  - N11.Impact Point -> N16.Location
  - N11.Impact Point -> N17.Location
  - N14.Default Sound -> N16.Sound
  - N15.Glass Sound -> N17.Sound
  - N16.Return Value -> N20.Target
  - N17.Return Value -> N21.Target
  - N18.Volume -> N20.In Float
  - N19.Volume -> N21.In Float
notes:
  - "[COURSE_LITERAL] The copied trace uses the same componentwise endpoint math as AN_Land. The start is the configured foot's world location."
  - "Use the Audio Component overload of Set Float Parameter with exactly Volume. Advanced playback pins are collapsed."
```

Create two data-only children of `AN_FootOnGround` and set Class Defaults. Inherit the graph.

| Class | Bone Name | Default Sound | Glass Sound |
|---|---|---|---|
| `ANC_LeftFoot` | `${BONE_FOOT_L}` | `MSP_GenericLeftFoot` | `MSP_GlassLeftFoot` |
| `ANC_RightFoot` | `${BONE_FOOT_R}` | `MSP_GenericRightFoot` | `MSP_GlassRightFoot` |

#### Bind contact events to animation sequences

For each animation and track in the table below, place the given point notify classes at their listed authored seconds. `L` means `ANC_LeftFoot`, `R` means `ANC_RightFoot` and `Land` means `AN_Land`. Existing `L` and `R` sync markers continue to serve locomotion blending. The audio contact diamonds can precede those markers. Preserve the track placement, including audio notifies on `FootSyncMarkers` where the course placed them. Leave existing `ANS_ExitPivot` states and `Distance` curve data in place.

All listed events have duration `0.0`, queued tick type, trigger weight threshold `0.00001`, chance `1.0`, dedicated server trigger enabled, follower trigger disabled, filter type `NoFiltering`, LOD `0`, and request filtering enabled (uasset_readback). Times below are absolute `LinkValue` seconds before trigger-time offsets. Suffixes `[-0.0001]` or `[+0.0001]` record the serialized boundary offsets. When authoring through the timeline, leave UE to compute the offset from clip boundaries and compare readback. The snap resolution can vary with the asset. For a replacement clip, scrub each motion at source rate and place the matching side at first visible heel or sole contact during the plant. Refit times to that motion's contacts, including at least one pass across the loop seam. Apply landing at the beginning of the corresponding recovery asset.

The four worked examples in episode 238 are `MM_Pistol_Crouch_Walk_Bwd` and its `_Pivot`, `_Start`, and `_Stop` variants. The walked example in episode 236 is `MM_Unarmed_Walk_Fwd`, with three notifies on each of `LeftFoot` and `RightFoot`. The episode 238 project snapshot supplies the repetitive edits completed beyond the recorded examples. Use its actual package list and recorded times for the course profile.

| Animation under `${ANIM_ROOT}` | Track | Notify class and time (s) |
|---|---|---|
| `Pistol/Crouch/MM_Pistol_Crouch_Walk_Bwd` | `1` | L@0.155692, R@0.385925, L@0.671732, R@0.932133 |
| `Pistol/Crouch/MM_Pistol_Crouch_Walk_Bwd_Pivot` | `1` | L@0.158997, R@0.432895, R@1.226802, L@1.548335, R@1.853963, L@2.174976 |
| `Pistol/Crouch/MM_Pistol_Crouch_Walk_Bwd_Pivot` | `FootSyncMarkers` | R@2.497640 |
| `Pistol/Crouch/MM_Pistol_Crouch_Walk_Bwd_Start` | `1` | L@0.425707, R@0.639984, L@0.879736, R@1.156877, L@1.424906, R@1.665418, L@1.951788 |
| `Pistol/Crouch/MM_Pistol_Crouch_Walk_Bwd_Stop` | `1` | L@0.195412, R@0.439538 |
| `Pistol/Crouch/MM_Pistol_Crouch_Walk_Fwd` | `1` | R@0.207558, L@0.512319, R@0.840947, L@1.153051 |
| `Pistol/Crouch/MM_Pistol_Crouch_Walk_Fwd_Pivot` | `1` | R@0.140088, L@0.418273, L@1.079439, R@1.306179, L@1.558470 |
| `Pistol/Crouch/MM_Pistol_Crouch_Walk_Fwd_Pivot` | `FootSyncMarkers` | R@1.834749 |
| `Pistol/Crouch/MM_Pistol_Crouch_Walk_Fwd_Start` | `1` | R@0.789421, L@1.073899, R@1.374370, L@1.703980, R@2.023301 |
| `Pistol/Crouch/MM_Pistol_Crouch_Walk_Fwd_Stop` | `1` | L@0.000000[+0.0001], R@0.309337, L@0.561601, R@0.785384 |
| `Pistol/Crouch/MM_Pistol_Crouch_Walk_Left` | `1` | R@0.176932, L@0.452021, R@0.697636, L@0.985824 |
| `Pistol/Crouch/MM_Pistol_Crouch_Walk_Left_Pivot` | `1` | R@0.155392, L@0.399548, L@1.109913, R@1.449567, L@1.705243, R@2.010673 |
| `Pistol/Crouch/MM_Pistol_Crouch_Walk_Left_Pivot` | `FootSyncMarkers` | L@2.266667[-0.0001] |
| `Pistol/Crouch/MM_Pistol_Crouch_Walk_Left_Start` | `1` | R@0.457207, L@0.667841, R@0.873642, L@1.157548, R@1.392275, L@1.697258, R@1.964243 |
| `Pistol/Crouch/MM_Pistol_Crouch_Walk_Left_Stop` | `1` | R@0.082798, L@0.376990, R@0.744122 |
| `Pistol/Crouch/MM_Pistol_Crouch_Walk_Right` | `1` | L@0.156987, R@0.448848, L@0.742395, R@1.007262 |
| `Pistol/Crouch/MM_Pistol_Crouch_Walk_Right_Pivot` | `1` | L@0.156502, R@0.415372, R@1.119599, L@1.342866, R@1.577609, L@1.857080, R@2.134581 |
| `Pistol/Crouch/MM_Pistol_Crouch_Walk_Right_Pivot` | `FootSyncMarkers` | L@2.416577 |
| `Pistol/Crouch/MM_Pistol_Crouch_Walk_Right_Start` | `1` | R@0.571786, L@0.917929, R@1.176852, L@1.399533, R@1.707427, L@1.974990 |
| `Pistol/Crouch/MM_Pistol_Crouch_Walk_Right_Stop` | `1` | L@0.043000, R@0.281172, L@0.428446 |
| `Pistol/Cycle/Jog/MM_Pistol_Jog_Bwd` | `1` | L@0.212243, L@0.477954, L@0.736966, R@0.971417, L@1.205868, R@1.440319 |
| `Pistol/Cycle/Jog/MM_Pistol_Jog_Fwd` | `1` | L@0.231218, R@0.496085, L@0.782884, R@1.066309 |
| `Pistol/Cycle/Jog/MM_Pistol_Jog_Left` | `1` | R@0.184664, L@0.433256, R@0.702689, L@0.930441 |
| `Pistol/Cycle/Jog/MM_Pistol_Jog_Right` | `1` | L@0.230967, R@0.515880, L@0.790969, R@1.054596 |
| `Pistol/Cycle/Walk/MM_Pistol_Walk_Bwd` | `1` | L@0.242429, R@0.528980, L@0.805706, R@1.082433 |
| `Pistol/Cycle/Walk/MM_Pistol_Walk_Fwd` | `1` | R@0.270684, L@0.618564, R@0.966444, L@1.304153 |
| `Pistol/Cycle/Walk/MM_Pistol_Walk_Left` | `1` | R@0.185667, L@0.501146, R@0.774449, L@1.073057 |
| `Pistol/Cycle/Walk/MM_Pistol_Walk_Right` | `1` | L@0.218869, R@0.503783 |
| `Pistol/Pivot/Jog/MM_Pistol_Jog_Bwd_Pivot` | `1` | L@0.099915, R@0.401015, R@0.951364, L@1.195322, R@1.422782, L@1.624789, R@1.901649 |
| `Pistol/Pivot/Jog/MM_Pistol_Jog_Bwd_Pivot` | `FootSyncMarkers` | L@2.150025 |
| `Pistol/Pivot/Jog/MM_Pistol_Jog_Fwd_Pivot` | `1` | R@0.100162, L@0.309944, R@0.761137, L@1.052279, R@1.300126 |
| `Pistol/Pivot/Jog/MM_Pistol_Jog_Fwd_Pivot` | `FootSyncMarkers` | L@1.553160 |
| `Pistol/Pivot/Jog/MM_Pistol_Jog_Left_Pivot` | `1` | R@0.142345, L@0.371397, R@0.798202, L@1.085540, R@1.321705, L@1.561176 |
| `Pistol/Pivot/Jog/MM_Pistol_Jog_Left_Pivot` | `FootSyncMarkers` | R@1.841444 |
| `Pistol/Pivot/Jog/MM_Pistol_Jog_Right_Pivot` | `1` | L@0.167196, R@0.367036, L@0.763013, R@1.103382, L@1.350814, R@1.614508, L@1.854885 |
| `Pistol/Pivot/Jog/MM_Pistol_Jog_Right_Pivot` | `FootSyncMarkers` | R@2.081176 |
| `Pistol/Pivot/Walk/MM_Pistol_Walk_Bwd_Pivot` | `1` | L@0.138559, R@0.409994, R@1.115553, L@1.503370, R@1.833177, L@2.160838, R@2.471296 |
| `Pistol/Pivot/Walk/MM_Pistol_Walk_Fwd_Pivot` | `1` | L@0.235169, R@0.543205, R@1.067184, L@1.284270, R@1.505802, L@1.816830 |
| `Pistol/Pivot/Walk/MM_Pistol_Walk_Fwd_Pivot` | `FootSyncMarkers` | R@2.083075 |
| `Pistol/Pivot/Walk/MM_Pistol_Walk_Left_Pivot` | `1` | L@0.119301, L@0.467767, L@1.021881, R@1.369178, L@1.669828, R@1.966396, L@2.269067 |
| `Pistol/Pivot/Walk/MM_Pistol_Walk_Left_Pivot` | `FootSyncMarkers` | R@2.571489 |
| `Pistol/Pivot/Walk/MM_Pistol_Walk_Right_Pivot` | `1` | L@0.150765, R@0.557643, R@1.220853, L@1.578710, R@1.816196, L@2.111018, R@2.383919 |
| `Pistol/Pivot/Walk/MM_Pistol_Walk_Right_Pivot` | `FootSyncMarkers` | L@2.665153 |
| `Pistol/Start/Jog/MM_Pistol_Jog_Bwd_Start` | `1` | L@0.393162, R@0.697070, L@0.955391, R@1.179654, L@1.414397, R@1.655631, L@1.862288, R@2.153416 |
| `Pistol/Start/Jog/MM_Pistol_Jog_Fwd_Start` | `1` | R@0.499565, L@0.768650, R@0.989158, L@1.238048, R@1.510954, L@1.798994 |
| `Pistol/Start/Jog/MM_Pistol_Jog_Left_Start` | `1` | R@0.519440, L@0.746626, R@0.957996, L@1.215603, R@1.452813, L@1.698861, R@1.953165, L@2.166667[-0.0001] |
| `Pistol/Start/Jog/MM_Pistol_Jog_Right_Start` | `1` | L@0.738235, R@1.009656, L@1.263453, R@1.573648, L@1.836844, R@2.117159, L@2.392106 |
| `Pistol/Start/Walk/MM_Pistol_Walk_Bwd_Start` | `1` | R@0.241896, L@0.561443, R@0.827085, L@1.149411, R@1.433947, L@1.733894 |
| `Pistol/Start/Walk/MM_Pistol_Walk_Fwd_Start` | `1` | R@0.616915, L@1.053564, R@1.386509, L@1.776764 |
| `Pistol/Start/Walk/MM_Pistol_Walk_Left_Start` | `1` | R@0.696047, L@1.025022, R@1.305916, L@1.614647 |
| `Pistol/Start/Walk/MM_Pistol_Walk_Right_Start` | `1` | R@0.394908, L@0.701108, R@1.065511, L@1.333753, R@1.609586 |
| `Pistol/Stop/Jog/MM_Pistol_Jog_Bwd_Stop` | `1` | L@0.131075, R@0.317147, L@0.477914 |
| `Pistol/Stop/Jog/MM_Pistol_Jog_Fwd_Stop` | `1` | R@0.225170, L@0.409443, R@0.587787, L@0.756198 |
| `Pistol/Stop/Jog/MM_Pistol_Jog_Left_Stop` | `1` | L@0.064356, R@0.176855, L@0.320635 |
| `Pistol/Stop/Jog/MM_Pistol_Jog_Right_Stop` | `1` | R@0.068033, L@0.376317, R@0.633352, L@0.935640 |
| `Pistol/Stop/Walk/MM_Pistol_Walk_Bwd_Stop` | `1` | L@0.082798, R@0.367264, L@0.885140 |
| `Pistol/Stop/Walk/MM_Pistol_Walk_Fwd_Stop` | `1` | R@0.089557, L@0.444582, R@0.677058, L@1.034713 |
| `Pistol/Stop/Walk/MM_Pistol_Walk_Left_Stop` | `1` | R@0.065888, L@0.368317, R@0.747011 |
| `Pistol/Stop/Walk/MM_Pistol_Walk_Right_Stop` | `1` | L@0.077514, R@0.363320, L@0.625310 |
| `Rifle/Crouch/MM_Rifle_Crouch_Walk_Bwd` | `1` | R@0.155504, L@0.441311, R@0.761057, L@1.039719 |
| `Rifle/Crouch/MM_Rifle_Crouch_Walk_Bwd_Pivot` | `1` | L@0.136484, R@0.465609, R@1.123857, L@1.479577, R@1.788754 |
| `Rifle/Crouch/MM_Rifle_Crouch_Walk_Bwd_Pivot` | `FootSyncMarkers` | L@2.115884 |
| `Rifle/Crouch/MM_Rifle_Crouch_Walk_Bwd_Start` | `1` | L@0.389145, R@0.683961, L@0.925664, R@1.172474, L@1.458351, R@1.808991, L@2.084007 |
| `Rifle/Crouch/MM_Rifle_Crouch_Walk_Bwd_Stop` | `1` | R@0.146042, L@0.370353, R@0.556317 |
| `Rifle/Crouch/MM_Rifle_Crouch_Walk_Fwd` | `1` | R@0.198134, L@0.526216, R@0.823187, L@1.173896, R@1.493493, L@1.821575 |
| `Rifle/Crouch/MM_Rifle_Crouch_Walk_Fwd_Pivot` | `1` | R@0.205609, L@0.430918, L@1.054967, R@1.324921, L@1.608062, R@1.941122 |
| `Rifle/Crouch/MM_Rifle_Crouch_Walk_Fwd_Pivot` | `FootSyncMarkers` | L@2.228605 |
| `Rifle/Crouch/MM_Rifle_Crouch_Walk_Fwd_Start` | `1` | R@0.601546, L@0.967736, R@1.286291, L@1.595915, R@1.899585 |
| `Rifle/Crouch/MM_Rifle_Crouch_Walk_Fwd_Stop` | `1` | R@0.190120, L@0.395729, R@0.566756 |
| `Rifle/Crouch/MM_Rifle_Crouch_Walk_Left` | `1` | R@0.162195, L@0.391436, R@0.687811, L@0.969450 |
| `Rifle/Crouch/MM_Rifle_Crouch_Walk_Left_Pivot` | `1` | R@-0.000000, L@0.376758, L@1.091771, R@1.394696 |
| `Rifle/Crouch/MM_Rifle_Crouch_Walk_Left_Pivot` | `FootSyncMarkers` | L@1.686705 |
| `Rifle/Crouch/MM_Rifle_Crouch_Walk_Left_Start` | `1` | R@0.414832, L@0.600216, R@0.833292, L@1.109759, R@1.391880, L@1.649342, R@1.930769 |
| `Rifle/Crouch/MM_Rifle_Crouch_Walk_Left_Stop` | `1` | R@0.000000[+0.0001], L@0.297400, R@0.421250 |
| `Rifle/Crouch/MM_Rifle_Crouch_Walk_Right` | `1` | R@0.116206, L@0.435952, R@0.718186, L@1.030787 |
| `Rifle/Crouch/MM_Rifle_Crouch_Walk_Right_Pivot` | `1` | L@0.196904, R@0.490501, R@1.144284, L@1.377103, R@1.665736 |
| `Rifle/Crouch/MM_Rifle_Crouch_Walk_Right_Pivot` | `FootSyncMarkers` | L@1.960248 |
| `Rifle/Crouch/MM_Rifle_Crouch_Walk_Right_Start` | `1` | L@0.482868, R@0.829012, L@1.094723, R@1.414217, L@1.728832, R@1.997957 |
| `Rifle/Crouch/MM_Rifle_Crouch_Walk_Right_Stop` | `1` | R@0.136891, L@0.278863, R@0.404670 |
| `Rifle/Cycle/Jog/MM_Rifle_Jog_Bwd` | `1` | L@0.192147, R@0.453393, L@0.710172, R@0.964719, L@1.221498, R@1.480510 |
| `Rifle/Cycle/Jog/MM_Rifle_Jog_Fwd` | `1` | L@0.200053, R@0.496131, L@0.761842, R@1.042736, L@1.333753, R@1.596933 |
| `Rifle/Cycle/Jog/MM_Rifle_Jog_Left` | `1` | R@0.198355, L@0.450222, R@0.716082, L@0.963285, R@1.238473, L@1.481012 |
| `Rifle/Cycle/Jog/MM_Rifle_Jog_Right` | `1` | L@0.137633, R@0.430734, L@0.692723, R@0.977637 |
| `Rifle/Cycle/Walk/MM_Rifle_Walk_Bwd` | `1` | R@0.221667, L@0.454365, R@0.706383, L@0.942650, R@1.216326, L@1.452592 |
| `Rifle/Cycle/Walk/MM_Rifle_Walk_Fwd` | `1` | R@0.226425, L@0.544004, R@0.882399, L@1.211031, R@1.560096, L@1.881518 |
| `Rifle/Cycle/Walk/MM_Rifle_Walk_Left` | `1` | R@0.222245, L@0.508647, R@0.824423, L@1.121841 |
| `Rifle/Cycle/Walk/MM_Rifle_Walk_Right` | `1` | L@0.194312, R@0.516737, L@0.846705, R@1.159703 |
| `Rifle/Pivot/Jog/MM_Rifle_Jog_Bwd_Pivot` | `1` | R@0.034922, L@0.323109, R@0.626141, L@0.914945, R@1.181260, L@1.424538, R@1.699246, L@2.006546 |
| `Rifle/Pivot/Jog/MM_Rifle_Jog_Bwd_Pivot` | `FootSyncMarkers` | R@2.262585 |
| `Rifle/Pivot/Jog/MM_Rifle_Jog_Fwd_Pivot` | `1` | L@0.158169, R@0.311288, L@0.603677, R@0.837242, L@1.092151, R@1.325226 |
| `Rifle/Pivot/Jog/MM_Rifle_Jog_Fwd_Pivot` | `FootSyncMarkers` | L@1.580967 |
| `Rifle/Pivot/Jog/MM_Rifle_Jog_Left_Pivot` | `1` | R@0.079346, L@0.357084, R@0.771599, L@1.028021, R@1.277816, L@1.533039 |
| `Rifle/Pivot/Jog/MM_Rifle_Jog_Left_Pivot` | `FootSyncMarkers` | R@1.808176 |
| `Rifle/Pivot/Jog/MM_Rifle_Jog_Right_Pivot` | `1` | L@0.186845, R@0.378464, L@0.665185, R@0.936816, L@1.186177, R@1.412536, L@1.625481, R@1.943915 |
| `Rifle/Pivot/Jog/MM_Rifle_Jog_Right_Pivot` | `FootSyncMarkers` | L@2.165244 |
| `Rifle/Pivot/Walk/MM_Rifle_Walk_Bwd_Pivot` | `1` | R@0.239543, L@0.415758, R@0.804662, L@1.127050, R@1.441016, L@1.770049 |
| `Rifle/Pivot/Walk/MM_Rifle_Walk_Bwd_Pivot` | `FootSyncMarkers` | R@2.105083 |
| `Rifle/Pivot/Walk/MM_Rifle_Walk_Fwd_Pivot` | `1` | R@0.269996, L@0.584891, R@0.840212, L@1.084894, R@1.359438, L@1.642418, R@1.874334 |
| `Rifle/Pivot/Walk/MM_Rifle_Walk_Fwd_Pivot` | `FootSyncMarkers` | L@2.125400 |
| `Rifle/Pivot/Walk/MM_Rifle_Walk_Left_Pivot` | `1` | R@0.157932, L@0.324435, R@0.684211, L@0.984022, R@1.291237 |
| `Rifle/Pivot/Walk/MM_Rifle_Walk_Left_Pivot` | `FootSyncMarkers` | L@1.630158 |
| `Rifle/Pivot/Walk/MM_Rifle_Walk_Right_Pivot` | `1` | L@0.083511, R@0.314475, L@0.558109, R@0.871099, L@1.160970, R@1.470577 |
| `Rifle/Pivot/Walk/MM_Rifle_Walk_Right_Pivot` | `FootSyncMarkers` | L@1.772897 |
| `Rifle/Start/Jog/MM_Rifle_Jog_Bwd_Start` | `1` | L@0.380062, R@0.652138, L@0.891073, R@1.121623, L@1.356366, R@1.605780, L@1.873606, R@2.131403 |
| `Rifle/Start/Jog/MM_Rifle_Jog_Fwd_Start` | `1` | L@0.219492, R@0.434810, L@0.678380, R@0.926079, L@1.219190, R@1.508760, L@1.783293, R@2.061955 |
| `Rifle/Start/Jog/MM_Rifle_Jog_Left_Start` | `1` | L@0.256615, R@0.494125, L@0.684846, R@0.919792, L@1.171360, R@1.432564, L@1.693769, R@1.958848, L@2.200704 |
| `Rifle/Start/Jog/MM_Rifle_Jog_Right_Start` | `1` | R@0.213014, L@0.420728, R@0.643734, L@0.873446, R@1.155137, L@1.435032, R@1.704986 |
| `Rifle/Start/Walk/MM_Rifle_Walk_Bwd_Start` | `1` | L@0.396671, R@0.637830, L@0.880824, R@1.159771, L@1.402095, R@1.664926, L@1.911639 |
| `Rifle/Start/Walk/MM_Rifle_Walk_Fwd_Start` | `1` | R@0.498853, L@0.816329, R@1.134628, L@1.468247, R@1.799750, L@2.131667 |
| `Rifle/Start/Walk/MM_Rifle_Walk_Left_Start` | `1` | R@0.447518, L@0.767065, R@1.078277, L@1.362813, R@1.687363 |
| `Rifle/Start/Walk/MM_Rifle_Walk_Right_Start` | `1` | L@0.512199, R@0.850404, L@1.164791, R@1.512523 |
| `Rifle/Stop/Jog/MM_Rifle_Jog_Bwd_Stop` | `1` | L@0.000000[+0.0001], R@0.241571, L@0.508451 |
| `Rifle/Stop/Jog/MM_Rifle_Jog_Fwd_Stop` | `1` | R@0.034695, L@0.173147, R@0.368136 |
| `Rifle/Stop/Jog/MM_Rifle_Jog_Left_Stop` | `1` | R@0.003557, R@0.214398, L@0.430341, L@0.800035 |
| `Rifle/Stop/Jog/MM_Rifle_Jog_Right_Stop` | `1` | R@0.178174, L@0.405665 |
| `Rifle/Stop/Walk/MM_Rifle_Walk_Bwd_Stop` | `1` | L@0.175283, R@0.426797, L@0.708488 |
| `Rifle/Stop/Walk/MM_Rifle_Walk_Fwd_Stop` | `1` | R@0.000000[+0.0001], L@0.190256, R@0.410894 |
| `Rifle/Stop/Walk/MM_Rifle_Walk_Left_Stop` | `1` | R@0.134447, L@0.435421, R@0.740586 |
| `Rifle/Stop/Walk/MM_Rifle_Walk_Right_Stop` | `1` | L@0.132385, R@0.403747, L@0.606784 |
| `Unarmed/Crouch/MM_Unarmed_Crouch_Walk_Bwd` | `1` | R@0.162693, L@0.443934, R@0.722596, L@1.021899, R@1.344424, L@1.617925 |
| `Unarmed/Crouch/MM_Unarmed_Crouch_Walk_Bwd_Pivot` | `1` | L@0.157649, R@0.454888, R@1.211958, L@1.547316, R@1.872501, L@2.179579 |
| `Unarmed/Crouch/MM_Unarmed_Crouch_Walk_Bwd_Pivot` | `FootSyncMarkers` | R@2.502223 |
| `Unarmed/Crouch/MM_Unarmed_Crouch_Walk_Bwd_Start` | `1` | L@0.453393, R@0.752596, L@1.013842, R@1.237128, L@1.450057 |
| `Unarmed/Crouch/MM_Unarmed_Crouch_Walk_Bwd_Stop` | `1` | R@0.132723, L@0.349368, R@0.604052 |
| `Unarmed/Crouch/MM_Unarmed_Crouch_Walk_Fwd` | `1` | R@0.184230, L@0.478770, R@0.765420, L@1.062589, R@1.359758, L@1.664817 |
| `Unarmed/Crouch/MM_Unarmed_Crouch_Walk_Fwd_Pivot` | `1` | R@0.128179, L@0.334770, R@0.728040, L@1.031376, R@1.300759, L@1.544647 |
| `Unarmed/Crouch/MM_Unarmed_Crouch_Walk_Fwd_Pivot` | `FootSyncMarkers` | R@1.846459 |
| `Unarmed/Crouch/MM_Unarmed_Crouch_Walk_Fwd_Start` | `1` | R@0.460091, L@0.779391, R@1.080827, L@1.375566 |
| `Unarmed/Crouch/MM_Unarmed_Crouch_Walk_Fwd_Stop` | `1` | R@0.168105, L@0.451683 |
| `Unarmed/Crouch/MM_Unarmed_Crouch_Walk_Left` | `1` | R@0.118829, L@0.389750, R@0.670476, L@0.965650, R@1.250504, L@1.546055 |
| `Unarmed/Crouch/MM_Unarmed_Crouch_Walk_Left_Pivot` | `1` | L@0.199255, R@0.594026, R@1.238480, L@1.528653, R@1.812078 |
| `Unarmed/Crouch/MM_Unarmed_Crouch_Walk_Left_Pivot` | `FootSyncMarkers` | L@2.127036 |
| `Unarmed/Crouch/MM_Unarmed_Crouch_Walk_Left_Start` | `1` | R@0.317712, L@0.498586, R@0.746507, L@1.046830 |
| `Unarmed/Crouch/MM_Unarmed_Crouch_Walk_Left_Stop` | `1` | R@0.105899, L@0.343922, R@0.628736 |
| `Unarmed/Crouch/MM_Unarmed_Crouch_Walk_Right` | `1` | R@0.246219, L@0.557828, R@0.897223, L@1.226694 |
| `Unarmed/Crouch/MM_Unarmed_Crouch_Walk_Right_Pivot` | `1` | R@0.045526, L@0.330189, R@0.565511, R@1.162671, L@1.464888, R@1.741539, L@2.016503, R@2.320143 |
| `Unarmed/Crouch/MM_Unarmed_Crouch_Walk_Right_Pivot` | `FootSyncMarkers` | L@2.622051 |
| `Unarmed/Crouch/MM_Unarmed_Crouch_Walk_Right_Start` | `1` | R@0.285182, L@0.514820, R@0.823153 |
| `Unarmed/Crouch/MM_Unarmed_Crouch_Walk_Right_Stop` | `1` | L@0.073536, R@0.277322, L@0.427023 |
| `Unarmed/Cycle/Jog/MM_Unarmed_Jog_Bwd` | `1` | R@0.196023, L@0.450222, R@0.718414, L@0.970281, R@1.238473, L@1.490340 |
| `Unarmed/Cycle/Jog/MM_Unarmed_Jog_Fwd` | `1` | L@0.192461, R@0.493600, L@0.751719, R@1.028666, L@1.312901, R@1.626288 |
| `Unarmed/Cycle/Jog/MM_Unarmed_Jog_Left` | `1` | R@0.170370, L@0.412909, R@0.709086, L@0.972613, R@1.222148, L@1.469351 |
| `Unarmed/Cycle/Jog/MM_Unarmed_Jog_Right` | `1` | L@0.133056, R@0.380259, L@0.655447, R@0.937632, L@1.182503, R@1.418045 |
| `Unarmed/Cycle/Walk/MM_Unarmed_Walk_Bwd` | `1` | R@0.222869, L@0.541841, R@0.929585, L@1.280651, R@1.665775, L@1.998979 |
| `Unarmed/Cycle/Walk/MM_Unarmed_Walk_Fwd` | `LeftFoot` | L@0.226144, L@0.972813, L@1.712933 |
| `Unarmed/Cycle/Walk/MM_Unarmed_Walk_Fwd` | `RightFoot` | R@0.599478, R@1.365797, R@2.060069 |
| `Unarmed/Cycle/Walk/MM_Unarmed_Walk_Left` | `1` | L@0.175170, R@0.531535, L@0.919160, R@1.273441 |
| `Unarmed/Cycle/Walk/MM_Unarmed_Walk_Right` | `1` | L@0.226245, R@0.635157, L@1.047394, R@1.403114, L@1.821999, R@2.161097 |
| `Unarmed/Jump/MM_Unarmed_Jump_RecoveryAdditive` | `1` | Land@0.000000[+0.0001] |
| `Unarmed/Pivot/Jog/MM_Unarmed_Jog_Bwd_Pivot` | `1` | R@0.153107, L@0.365874, R@0.599067, L@0.796515, R@1.075665, L@1.308858, R@1.537621, L@1.764005 |
| `Unarmed/Pivot/Jog/MM_Unarmed_Jog_Bwd_Pivot` | `FootSyncMarkers` | R@2.036347 |
| `Unarmed/Pivot/Jog/MM_Unarmed_Jog_Fwd_Pivot` | `1` | L@0.026328, R@0.232204, L@0.463898, R@0.767234, L@1.047706, R@1.309272 |
| `Unarmed/Pivot/Jog/MM_Unarmed_Jog_Fwd_Pivot` | `FootSyncMarkers` | L@1.566879 |
| `Unarmed/Pivot/Jog/MM_Unarmed_Jog_Left_Pivot` | `1` | L@0.000000[+0.0001], R@0.146301, L@0.307384, R@0.640789, L@0.850459, R@1.038702, L@1.219453, R@1.456019, L@1.710866 |
| `Unarmed/Pivot/Jog/MM_Unarmed_Jog_Left_Pivot` | `FootSyncMarkers` | R@2.000000[-0.0001] |
| `Unarmed/Pivot/Jog/MM_Unarmed_Jog_Right_Pivot` | `1` | R@0.131366, L@0.332772, R@0.508684, L@0.808777, R@1.005084, L@1.192469, R@1.453675, L@1.683125, R@1.944762, L@2.202256, R@2.469278, L@2.724223, R@2.977892 |
| `Unarmed/Pivot/Jog/MM_Unarmed_Jog_Right_Pivot` | `FootSyncMarkers` | L@3.219848 |
| `Unarmed/Pivot/Walk/MM_Unarmed_Walk_Bwd_Pivot` | `1` | R@0.330923, L@0.749290, R@1.215896, L@1.710560, R@2.219176, L@2.557237, R@3.000165, L@3.348170 |
| `Unarmed/Pivot/Walk/MM_Unarmed_Walk_Bwd_Pivot` | `FootSyncMarkers` | R@3.760804 |
| `Unarmed/Pivot/Walk/MM_Unarmed_Walk_Fwd_Pivot` | `1` | R@0.079788, L@0.391277, R@0.700425, L@1.114963, R@1.466267 |
| `Unarmed/Pivot/Walk/MM_Unarmed_Walk_Fwd_Pivot` | `FootSyncMarkers` | L@1.819754 |
| `Unarmed/Pivot/Walk/MM_Unarmed_Walk_Left_Pivot` | `1` | R@0.143146, L@0.527377, R@0.881777, L@1.293339, R@1.656313, L@2.050726, R@2.509188 |
| `Unarmed/Pivot/Walk/MM_Unarmed_Walk_Left_Pivot` | `FootSyncMarkers` | L@2.897885 |
| `Unarmed/Pivot/Walk/MM_Unarmed_Walk_Right_Pivot` | `1` | R@0.088943, L@0.411485, L@1.079942, R@1.465591, L@1.864028, R@2.256688, L@2.637662, R@3.027612, L@3.368852 |
| `Unarmed/Pivot/Walk/MM_Unarmed_Walk_Right_Pivot` | `FootSyncMarkers` | R@3.717104 |
| `Unarmed/Start/Jog/MM_Unarmed_Jog_Bwd_Start` | `1` | R@0.300255, L@0.492381, R@0.722713 |
| `Unarmed/Start/Jog/MM_Unarmed_Jog_Fwd_Start` | `1` | L@0.234572, R@0.576200, L@0.835212, R@1.105389, L@1.355470 |
| `Unarmed/Start/Jog/MM_Unarmed_Jog_Left_Start` | `1` | R@0.424700, L@0.679048 |
| `Unarmed/Start/Jog/MM_Unarmed_Jog_Right_Start` | `1` | L@0.435469, R@0.642977, L@0.933894, R@1.224812 |
| `Unarmed/Start/Walk/MM_Unarmed_Walk_Bwd_Start` | `1` | L@0.655151, R@0.891859, L@1.143368, R@1.438892, L@1.756235, R@2.110444 |
| `Unarmed/Start/Walk/MM_Unarmed_Walk_Fwd_Start` | `1` | R@0.419312, L@0.677262, R@0.949808, L@1.247961, R@1.600000 |
| `Unarmed/Start/Walk/MM_Unarmed_Walk_Left_Start` | `1` | R@0.611459, L@0.840311, R@1.091059, L@1.318688, R@1.696427 |
| `Unarmed/Start/Walk/MM_Unarmed_Walk_Right_Start` | `1` | R@0.226735, L@0.655048, R@1.079243, L@1.515792, R@1.907040, L@2.282638, R@2.625888 |
| `Unarmed/Stop/Jog/MM_Unarmed_Jog_Bwd_Stop` | `1` | R@-0.000000, L@0.168149, R@0.407083, L@0.560784 |
| `Unarmed/Stop/Jog/MM_Unarmed_Jog_Fwd_Stop` | `1` | R@0.181171, L@0.347180, R@0.639663 |
| `Unarmed/Stop/Jog/MM_Unarmed_Jog_Left_Stop` | `1` | R@0.154189, L@0.373903, R@0.577540, L@0.822262, R@1.043762 |
| `Unarmed/Stop/Jog/MM_Unarmed_Jog_Right_Stop` | `1` | L@0.124942, R@0.348923, L@0.629817 |
| `Unarmed/Stop/Walk/MM_Unarmed_Walk_Bwd_Stop` | `1` | L@0.175521, R@0.436153, L@0.762989 |
| `Unarmed/Stop/Walk/MM_Unarmed_Walk_Fwd_Stop` | `1` | R@0.164195, L@0.438539, R@0.707793, L@0.981572, R@1.100109 |
| `Unarmed/Stop/Walk/MM_Unarmed_Walk_Left_Stop` | `1` | L@0.000000[+0.0001], R@0.168008, L@0.385983, R@0.610665, L@0.843731, R@1.169017 |
| `Unarmed/Stop/Walk/MM_Unarmed_Walk_Right_Stop` | `1` | R@0.000000[+0.0001], L@0.455687, R@0.867328, L@1.289091 |

#### Contact trace evidence and profile fitting

- [COURSE_LITERAL] Keep the active weapon trace's debug rendering disabled. The contact trace uses its own node settings.
- [ROBUSTNESS_GUARD] In a generalized profile a trace that must remain directly beneath the contact can use vector addition `End = Start + (0,0,-Depth)`. Fit depth to reach the collision surface beneath the pelvis/foot on that rig. If the trace misses, its material is invalid, or audio spawning fails, handle that explicitly before using the hit or component. The graph blocks above preserve the course's trace and execution flow.
- Advanced pins on `Play Sound at Location` and `Spawn Sound at Location` are collapsed. Attenuation, concurrency, pitch, start time, and spawn auto-destroy pin literals have evidence: unobserved. Keep the UE node defaults when recreating and use a one-shot source with finishing output. Match any required project-specific falloff or concurrency by checking the existing asset and PIE at listener distances. Use the preset override arrays and keep landing independent from speed.

## VERIFY

- [A] Read back 80 Sound Wave package bindings and compare names to archive members. Resolve each preset to `MS_PLayRandomSound` and compare its `Sounds` count, family and override flag.
- [A] Check the parent triggers `Next`, consumes `On Next`, and connects Wave Player completion and mono audio to their respective graph outputs.
- [A] Confirm the property getter is on the `Phys Mat` output, the shared switch has `Default` and `Glass` pins, all locations come from the accepted branch's trace, and the miss terminates impact audio.
- [M] In `Level01` trigger accepted Pistol and Rifle fire separately. Confirm the muzzle one-shot uses the matching prop bone and preset. Aim at empty space, the large floor, the flattened cube and the sphere. Read `Is Hit Something`, `Phys Mat`, and `Surface Type` on their respective paths. Empty space produces muzzle audio alone. Default and Glass each trigger their own primary and debris pair.
- [M] Compare the same impact near the listener, inside the falloff region and beyond 4000 cm. Confirm the distance response and inspect the attenuation spheres in the preview with the debug console command.
- [A/M] Read back three point notifies on each character reload Montage and check the wave references and track order. Preview the Montages and reload both profiles in PIE. Confirm the clip-out, clip-in and slide/bolt cues line up with the existing action.
- [A] Check that each bound animation uses `${SKELETON}` and that its audio tracks match the package table exactly. Counts in the snapshot are 773 footfalls plus 1 landing across 145 sequences. Check that these are point notifies and their class paths resolve after Compile.
- [A] Read back the two class defaults and four MetaSound presets. Verify distinct left/right default and glass arrays, correct counts, and exact input name `Volume`. Source and preset finish triggers must reach `On Finished`.
- [A] Feed planar speeds of 0, 200, 250, 500 and above 500 cm/s into the final mapping. Expected gains are respectively 0, 2, 2.5, 5 and 5. A vertical-only vector must return zero in `GetVelocity`.
- [M] In PIE, land on ordinary ground and then on the glass collision surface. Each unarmed jump recovery should produce one impact sound at its traced point. Walk with one foot on either side of a material seam and confirm each instance uses the matching side and surface class.
- [M] Jog, walk, crouch, come to a stop and change direction. Confirm contact alignment, changing gain, and that the debug traces are off. If the course literal trace misses on a moved test surface, inspect the endpoint computation; a different placement can need the profile adaptation above.
