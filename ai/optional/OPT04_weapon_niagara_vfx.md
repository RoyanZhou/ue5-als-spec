# OPT04 Add weapon Niagara feedback

## META

```yaml
spec: UE5-SPEC/2.0
id: OPT04
required: false
domain: weapon_niagara_vfx
source_episodes: [241, 242, 243, 244, 245, 246, 247, 248]
target_engine: "UE 5.4+"
profile_mode: parameterized
```

## REQUIRES

- OPT01 provides cmp.weapon.pistol and cmp.weapon.rifle. OPT02 provides the accepted prop fire playback. OPT03 provides [HOOK:AfterWeaponFireTrace], `ImpactSound` and Glass. Use the hit point or the computed end on miss.
- Enable Niagara. Resolve `${CHAR_BP}` to BP_LyraCharacter, both prop skeletons through OPT01, both prop fire sequences through OPT02 and the prop root through `${WEAPON_ROOT_BONE}=Root`. Fit visual socket transforms to the bound prop mesh.

## PROVIDES

- `Muzzle` and `ShellEject` sockets on each prop, attached Niagara point notifies on each prop fire sequence and the five principal Niagara System bindings.
- `FireTracer(ImpactPoint, WeaponToAttachTo)` and `ImpactEffect(PhysicsMaterial, ImpactNormals, ImpactPosition)` on the course host. A cosmetic adapter may implement the same signatures and consume the same accepted trace event.

## ASSETS_USED

- Optional anim sequence bindings. `opt20.anim.weap_pistol_fire`, `opt20.anim.weap_rifle_fire`.
- Optional curve bindings. `opt23.fx.fx_pyro`, `opt23.fx.fx_pyro_fire`, `opt23.fx.fx_pyro_fire_2`, `opt23.fx.fx_pyro_fire_3`, `opt23.fx.fx_pyro_sparks`.
- Optional material bindings. `opt.weapon.pistol.material`, `opt.weapon.rifle.material`, `opt21.material.m_glass`, `opt23.fx.m_basicbulletcasing`, `opt23.fx.m_decal_base`, `opt23.fx.m_decal_transparent_base`, `opt23.fx.m_flipbook_muzzleflash_base`, `opt23.fx.m_flipbook_pyro_base`, `opt23.fx.m_fx_hardsurface_masked`, `opt23.fx.m_fx_hardsurface_transparent`, `opt23.fx.m_glassbulletholes_decal`, `opt23.fx.m_particleblast`, `opt23.fx.m_sparks_base`, `opt23.fx.m_tracercore_base`, `opt23.fx.m_tracersmoke_base`.
- Optional material function bindings. `opt23.fx.mf_anglefade`, `opt23.fx.mf_channelremap`, `opt23.fx.mf_channelremaprgb`, `opt23.fx.mf_depthfade`, `opt23.fx.mf_motionstretch`, `opt23.fx.mf_neardistancefade`, `opt23.fx.mf_spritediffuse`, `opt23.fx.mf_spriteemissive`, `opt23.fx.mf_spritenormal`, `opt23.fx.mf_spriteopacity`, `opt23.fx.mf_spriteparallax`, `opt23.fx.mf_texturechannelselect`, `opt23.fx.mf_texturediffuse`, `opt23.fx.mf_textureemissive`, `opt23.fx.mf_textureopacity`, `opt23.fx.mf_textureparallax`, `opt23.fx.mf_tracersmokeopacity`.
- Optional material instance bindings. `opt23.fx.mi_decal_concrete`, `opt23.fx.mi_decal_transparent_glass`, `opt23.fx.mi_flipbook_muzzleflash_front`, `opt23.fx.mi_flipbook_muzzleflash_side`, `opt23.fx.mi_flipbook_pyro_diffuse_impactsmoke`, `opt23.fx.mi_flipbook_pyro_diffuse_muzzleflashsmoke`, `opt23.fx.mi_sparks_dust`, `opt23.fx.mi_sparks_metal`, `opt23.fx.mi_tracers_default`, `opt23.fx.mi_tracersmoke_default`.
- Optional metasound preset bindings. `opt21.metasound_preset.msp_impactglass`, `opt21.metasound_preset.msp_impactglassdebries`, `opt21.metasound_preset.msp_impactplaster`, `opt21.metasound_preset.msp_impactplasterdebries`.
- Optional niagara effect type bindings. `opt23.fx.effecttype_weapon_impacts`.
- Optional niagara emitter bindings. `opt23.fx.ne_dustyflipbook`, `opt23.fx.ne_impactcone`, `opt23.fx.ne_impactcore`, `opt23.fx.ne_impactparticlelight`, `opt23.fx.ne_impactsparks`, `opt23.fx.ne_muzzleflashcards`, `opt23.fx.ne_muzzleflashsmoke`, `opt23.fx.ne_muzzleflashsparks`, `opt23.fx.ne_muzzleflashstarburst`, `opt23.fx.ne_particlelight`, `opt23.fx.ne_rocks`.
- Optional niagara module bindings. `opt23.fx.nm_impactspawnattributes`, `opt23.fx.nm_particlelight`, `opt23.fx.nm_subimageindexvariants`, `opt23.fx.nm_weapontrigger`.
- Optional niagara system bindings. `opt23.fx.ns_impactconcrete`, `opt23.fx.ns_impactglass`, `opt23.fx.ns_weaponfire_muzzleflash_rifle`, `opt23.fx.ns_weaponfire_shelleject`, `opt23.fx.ns_weaponfire_tracer`.
- Optional physical material bindings. `opt21.physical_material.pm_glass`.
- Optional skeletal mesh bindings. `opt.weapon.pistol.mesh`, `opt.weapon.rifle.mesh`.
- Optional skeleton bindings. `opt.weapon.pistol.skeleton`, `opt.weapon.rifle.skeleton`.
- Optional sound attenuation bindings. `opt21.sound_attenuation.sa_impact`.
- Optional static mesh bindings. `opt21.static_mesh.sphere`, `opt23.fx.sm_rifleshell`, `opt23.fx.ultkedqjw_lod7`.
- Optional texture bindings. `opt23.fx.concrete_depth2x2`, `opt23.fx.concrete_normal2x2`, `opt23.fx.glass_mask2x2`, `opt23.fx.glass_normal2x2`, `opt23.fx.ldr_squib_2_rop_comp1_0001_flipbook`, `opt23.fx.smokeswirl_3_flipbook_channelpack`, `opt23.fx.t_explosion_areal_e64`, `opt23.fx.t_inky_smoke_tile`, `opt23.fx.t_muzzleflash_directional_01_msk`, `opt23.fx.texturenoise`, `opt23.fx.ultkedqjw_4k_albedo`, `opt23.fx.ultkedqjw_4k_normal_lod0`, `opt23.fx.ultkedqjw_4k_roughness`, `opt23.fx.whitesquaretexture`.
- Shared CORE assets. Reuse the existing CORE-owned packages. `core.bp.character`, `core.dt.gun_gates`, `core.level.main`, `core.template.test_cube`.

## SPEC

### Install the Effects package

[COURSE_LITERAL] Episode 241 00:25-03:14. Extract the `Effects/` subtree from `241 - 240.Effects.zip`. Close the project editor. Copy that subtree directly into the project's `Content/`, yielding `Content/Effects/` and package mount `/Game/Effects`. Keep the subfolder layout for materials, functions, meshes, modules, particles, curves, effect types and textures. Reopen the project and preview `/Game/Effects/Particles/Impacts/NS_ImpactConcrete`. If a later project moves the assets, perform the move in Unreal so references can be updated. The unit-end mount is `/Game/Effects`. Internal Niagara and material graphs are supplied by the archive.

### Author prop sockets and animation notifies

[COURSE_LITERAL] Episodes 242-243. On each **prop Skeleton**, right-click `Root` and add two Skeleton sockets. Align `Muzzle` to the center of the muzzle opening just outside the visible mesh. Align `ShellEject` to the ejection opening, a little outward so the initial casing clears the mesh. The pistol `ShellEject` is shifted rearward after its first preview. Check in front and side views and play the prop fire sequence after each placement. Match the reference emitter orientation at each socket. The four numeric socket transforms are `unobserved`. Fit them against the bound prop meshes, using the first effect frame to confirm position and orientation.

| Asset | Sample rate and extent | Track | Notify class | Time in sequence | Niagara System | Socket Name |
|---|---|---|---|---|---|---|
| `Weap_Pistol_Fire` | 30 fps, 20 frames, 21 keys | `1` | `Play Niagara Particle Effect` | 0 s, frame 0 | `NS_WeaponFire_MuzzleFlash_Rifle` | `Muzzle` |
| `Weap_Pistol_Fire` | 30 fps, 20 frames, 21 keys | `1` | `Play Niagara Particle Effect` | UI rounds to 0.03 s, between frames 0 and 1 at first visible slide opening | `NS_WeaponFire_ShellEject` | `ShellEject` |
| `Weap_Rifle_Fire` | 30 fps, 16 frames, 17 keys | `1` | `Play Niagara Particle Effect` | Timeline start, frame 0 | `NS_WeaponFire_MuzzleFlash_Rifle` | `Muzzle` |
| `Weap_Rifle_Fire` | 30 fps, 16 frames, 17 keys | `1` | `Play Niagara Particle Effect` | UI rounds to 0.03 s, between frames 0 and 1 at first visible port opening | `NS_WeaponFire_ShellEject` | `ShellEject` |

These are instantaneous notify events. For all four use `Attached` checked, location offset XYZ `(0,0,0)`, rotation offset XYZ `(0,0,0)`, scale XYZ `(1,1,1)`, Notify Trigger Chance `1.0`, Trigger on Dedicated Server checked, Trigger on Follower unchecked and Notify Filter Type `No Filtering`. Leave the existing non-looping prop sequences at Rate Scale `1.0`. The exact fractional shell notify times are `unobserved`. Read back the original sequence's notify time when available. Otherwise place the key at the first visible early ejection opening as above. These edits are on sequence timelines.

### Bind the Niagara user arrays

| System | Exact parameter | Niagara editor type | Observed default or usage |
|---|---|---|---|
| `NS_WeaponFire_Tracer` | `User.ImpactPositions` | Niagara Data Interface Array Float 3 | Zero array elements after preview reset. Supply one world-space endpoint at runtime. |
| `NS_WeaponFire_Tracer` | `User.MuzzlePosition` | XYZ value | `(0,0,0)`. The attachment supplies the starting transform. |
| `NS_WeaponFire_Tracer` | `User.Trigger` | Boolean | Checked. The graph writes only the endpoint array. |
| `NS_ImpactConcrete` | `User.ImpactPositions` | Niagara Data Interface Array Position | Zero array elements in the template. Set one world-space point at runtime. |
| `NS_ImpactConcrete` | `User.ImpactNormals` | Niagara Data Interface Array Float 3 | Zero array elements in the template. Set the matching surface normal. |
| `NS_ImpactConcrete` | `User.MuzzlePosition`, `User.NumberOfHits`, `User.StartOffset` | XYZ value, integer controls | `(0,0,0)`, `1`, `0`. The function leaves these defaults in the template. |
| `NS_ImpactGlass` | `User.ImpactPositions`, `User.ImpactNormals` | Array Position, Array Float 3 | `inferred` by the shared setter graph, asset tooltip listing one of each array type, and the glass preview. Check the exact exposed parameters in the imported system before substituting an asset. |

Evidence is episode 245 00:38-02:10, 04:31-05:13 and episode 247 01:57-02:56, 04:07-04:18. Internal emitter module parameters are `unobserved`. Use the imported packages for those values, or preserve the parameter and playback contracts in the canonical catalog when replacing them. The tracer system overview shows `System State`, disabled `Debug Fire`, `NM Weapon Trigger`, and `Scratch Module` under System Update. Its CPU `Tracer` emitter shows `Emitter State`, `Spawn Per Frame`, `Initialize Particle`, writes to `Particles.HitPosition` and `Particles.Color`, `Particle State`, `Tracer Update`, a write to `Particles.SmokeColor`, `Scale Color`, `NM Particle Light`, and the `Tracer Core`, `Tracer Smoke` and `Light Renderer` renderers. The concrete overview shows Impact Cone, Impact Sparks plus a second instance, Dusty Flipbook, Rocks, Impact Core and Impact Particle Light.

### Spawn the tracer on the active prop

[COURSE_LITERAL] Episodes 245-246. Implement `FireTracer`, displayed as `Fire Tracer`, with `ImpactPoint` (Vector) and `WeaponToAttachTo` (Scene Component Object Reference) and no outputs. Equivalent wiring is shown before collapse in episode 245 and the extracted call and signature in episode 246. Pass the trace endpoint directly with one array element.

```yaml
graph: BP_LyraCharacter.FireTracer
purpose: Attach a tracer at Muzzle and supply its single destination.
evidence: inferred
nodes:
  N1: {type: Function Entry, outputs: [Impact Point, Weapon to Attach To]}
  N2:
    type: Spawn System Attached
    inputs: {System Template: NS_WeaponFire_Tracer, Attach Point Name: Muzzle, Location: [0, 0, 0], Rotation: [0, 0, 0], Location Type: Keep Relative Offset, Auto Destroy: false, Auto Activate: true, Pooling Method: None, Pre Cull Check: true}
  N3: {type: Make Array, pure: true, inputs: {"[0]": Vector}}
  N4: {type: Niagara Set Vector Array, inputs: {Override Name: User.ImpactPositions}}
exec:
  - N1.Then -> N2.Execute
  - N2.Then -> N4.Execute
data:
  - N1.Weapon to Attach To -> N2.Attach to Component
  - N1.Impact Point -> N3.[0]
  - N2.Return Value -> N4.Niagara System
  - N3.Array -> N4.Array Data
notes:
  - "The body matches the frame-verified episode 245 inline chain. Episode 246 collapses that chain and shows the final input signature."
```

### Spawn impact debris by physical surface

[COURSE_LITERAL] Episodes 247-248. Implement `ImpactEffect`, displayed as `Impact Effect`, with `PhysicsMaterial` (Physical Material Object Reference), `ImpactNormals` (Vector) and `ImpactPosition` (Vector) in this final order, with no outputs. Give both setter calls the same spawned Niagara Component. The position array drives placement and the normal array drives orientation. Keep the Spawn node's literal transform at the shown values. Function input getter nodes use the corresponding Function Entry argument.

```yaml
graph: BP_LyraCharacter.ImpactEffect
purpose: Select concrete or glass and supply the position and surface normal.
evidence: frame_verified
nodes:
  N1: {type: Function Entry, outputs: [Physics Material, Impact Normals, Impact Position]}
  N2: {type: Get Surface Type, pure: true, outputs: [Surface Type]}
  N3: {type: Select, pure: true, inputs: {Default: NS_ImpactConcrete, Glass: NS_ImpactGlass, Index: EPhysicalSurface}}
  N4:
    type: Spawn System at Location
    inputs: {Location: [0, 0, 0], Rotation: [0, 0, 0], Scale: [1, 1, 1], Auto Destroy: true, Auto Activate: true, Pooling Method: None, Pre Cull Check: true}
  N5: {type: Get Function Input, name: Impact Position, pure: true, outputs: [Impact Position]}
  N6: {type: Make Array, pure: true, inputs: {"[0]": Vector}}
  N7: {type: Niagara Set Position Array, inputs: {Override Name: User.ImpactPositions}}
  N8: {type: Get Function Input, name: Impact Normals, pure: true, outputs: [Impact Normals]}
  N9: {type: Make Array, pure: true, inputs: {"[0]": Vector}}
  N10: {type: Niagara Set Vector Array, inputs: {Override Name: User.ImpactNormals}}
exec:
  - N1.Then -> N4.Execute
  - N4.Then -> N7.Execute
  - N7.Then -> N10.Execute
data:
  - N1.Physics Material -> N2.Target
  - N2.Surface Type -> N3.Index
  - N3.Return Value -> N4.System Template
  - N4.Return Value -> N7.Niagara System
  - N4.Return Value -> N10.Niagara System
  - N5.Impact Position -> N6.[0]
  - N6.Array -> N7.Array Data
  - N8.Impact Normals -> N9.[0]
  - N9.Array -> N10.Array Data
notes:
  - "N2 is the Physical Material property getter labeled Surface Type. N5 and N8 read the function parameters by name."
```

### Wire both weapon branches

[COURSE_LITERAL] Episode 248 02:08-02:53, including pistol at 02:12 and rifle at 02:53, with the earlier trace and sound pin labels visible in episodes 244 and 246. At [HOOK:AfterWeaponFireTrace], replace OPT03's direct Impact Sound continuation with one Sequence after each existing `Fire Line Trace` call. Keep only the Sequence's one Impact Sound call per trace. Keep its Then 0, Then 1, Then 2 order. The course wires the debris call directly to Then 2. Only the sound function consumes `Is Hit Something`. The visual behavior of the course debris package on a miss is `unobserved`. Run a miss case before adopting the graph for a different host or replacement package. [ROBUSTNESS_GUARD] If the reproduced asset spawns marks on misses, gate only the impact-effect execution with `Is Hit Something`. Leave the tracer eligible to draw to the trace end.

```yaml
graph: BP_LyraCharacter.EventGraph
section: PistolFireAfterTrace
purpose: Play the shared sound, tracer and debris for the existing Pistol fire path.
evidence: frame_verified
nodes:
  N1: {type: Fire Line Trace, existing: true, inputs: {Target: self}, outputs: [Impact Point, Normal, Impact Normal, Phys Mat, Hit Actor, Is Hit Something]}
  N2: {type: Sequence, outputs: [Then 0, Then 1, Then 2]}
  N3: {type: Impact Sound, inputs: {Target: self}}
  N4: {type: Fire Tracer, inputs: {Target: self}}
  N5: {type: Impact Effect, inputs: {Target: self}}
  N6: {type: Get Pistol, existing: true, pure: true, outputs: [Pistol]}
exec:
  - N1.Then -> N2.Execute
  - N2.Then 0 -> N3.Execute
  - N2.Then 1 -> N4.Execute
  - N2.Then 2 -> N5.Execute
data:
  - N1.Impact Point -> N3.Impact Location
  - N1.Phys Mat -> N3.Physics Material
  - N1.Is Hit Something -> N3.Is Hit Something
  - N1.Impact Point -> N4.Impact Point
  - N6.Pistol -> N4.Weapon to Attach To
  - N1.Phys Mat -> N5.Physics Material
  - N1.Impact Normal -> N5.Impact Normals
  - N1.Impact Point -> N5.Impact Position
notes:
  - "[COURSE_LITERAL] Patch after the existing Pistol Fire Line Trace call. The trace result drives all three functions. Reroute knots carry the same value and are represented by direct edges."
```

```yaml
graph: BP_LyraCharacter.EventGraph
section: RifleFireAfterTrace
purpose: Play the shared sound, tracer and debris for the existing Rifle fire path.
evidence: frame_verified
nodes:
  N1: {type: Fire Line Trace, existing: true, inputs: {Target: self}, outputs: [Impact Point, Normal, Impact Normal, Phys Mat, Hit Actor, Is Hit Something]}
  N2: {type: Sequence, outputs: [Then 0, Then 1, Then 2]}
  N3: {type: Impact Sound, inputs: {Target: self}}
  N4: {type: Fire Tracer, inputs: {Target: self}}
  N5: {type: Impact Effect, inputs: {Target: self}}
  N6: {type: Get Rifle, existing: true, pure: true, outputs: [Rifle]}
exec:
  - N1.Then -> N2.Execute
  - N2.Then 0 -> N3.Execute
  - N2.Then 1 -> N4.Execute
  - N2.Then 2 -> N5.Execute
data:
  - N1.Impact Point -> N3.Impact Location
  - N1.Phys Mat -> N3.Physics Material
  - N1.Is Hit Something -> N3.Is Hit Something
  - N1.Impact Point -> N4.Impact Point
  - N6.Rifle -> N4.Weapon to Attach To
  - N1.Phys Mat -> N5.Physics Material
  - N1.Impact Normal -> N5.Impact Normals
  - N1.Impact Point -> N5.Impact Position
notes:
  - "[COURSE_LITERAL] Patch after the existing Rifle Fire Line Trace call. The trace result drives all three functions. Reroute knots carry the same value and are represented by direct edges."
```

The shared OPT03 trace already has Draw Debug Type None. Return the computed endpoint for a miss.

## VERIFY

- [A] Resolve the imported template assets and their referenced packages under `/Game/Effects`. Compile the Blueprint. Verify both prop skeletons expose the two named sockets and both sequences have one instant notify per effect.
- [A] Confirm each trace calls the three functions in order and selects the correct equipped prop component. Assert the tracer uses `Niagara Set Vector Array` while debris uses Position Array then Vector Array. Confirm `Impact Normal` feeds `Impact Normals`.
- [M] Play both prop sequences. Observe one flash at the muzzle and one casing from the open port. Play both paths in `Level01`, aim at `Glass` and at a blocking Default surface, and verify the tracer connects the muzzle to the endpoint, debris originates at the hit and follows its normal, and the red debug trace is absent. Include an angled hit and a miss.
