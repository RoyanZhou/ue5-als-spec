# OPT06 Build player stats, displays, and pickups

## META

```yaml
spec: UE5-SPEC/2.0
id: OPT06
required: false
domain: health_shield_and_pickups
source_episodes: [269, 270, 271, 272, 273, 274, 275, 276, 277, 278, 279, 280, 281, 282, 283, 284, 285, 286, 287]
target_engine: "UE 5.4+"
profile_mode: parameterized
```

## REQUIRES

- CORE01 supplies the Character and mannequin profile for the course binding. Bind `${PICKUP_RECEIVER_BP}` to the profile Character (course `BP_LyraCharacter`), and use `${SKEL_MESH}` and `${SKELETON}` for the attachments.
- Bind `${BONE_HEAD}`, `${BONE_UPPER_BODY}`, `${BONE_HOLSTER_R}` and `${BONE_RIFLE_STOW}` to the profile's attachment bones. Enable Niagara for the packaged pickup visuals.
- For the course clip integration, OPT05 supplies `PistolClipAmount`, `RifleClipAmount`, `PistolWidget`, `RifleWidget` and `BPI_Widgets.UpdateClipsAmount(Amount: Float)`. OPT01 supplies the stow sockets and the two weapon meshes. Bind `${PICKUP_PISTOL_MESH}` and `${PICKUP_RIFLE_MESH}` for clip previews. These integrations can be omitted for a stats-only map.
- Require finite nonnegative mutation amounts, positive `MaxHealth` and nonnegative `MaxShield`. Keep the shield and health state with a single owner.

## PROVIDES

- `bpi.player_vitals_and_pickups` exposes `BPI_Character.IncreaseHealth(Float Amount)`, `DecreaseHealth(Float Amount)`, `IncreaseShield(Float Amount)`, `IncreasePistolClip(Integer Amount)` and `IncreaseRifleClip(Integer Amount)`. All five are event messages.
- `cmp.player_vitals_display` covers the back-bar and shield attachments. The owner supplies `UpdateHealthUI`, `UpdateShieldUI` and the post-initialization UI refresh. `BPI_Widgets.UpdateShield(Float Amount)` pushes current shield to `WBP_shiled`.
- `cmp.item_pickup_presentation` covers `BP_Item`, `DT_Items`, `S_Item`, `E_ItemType`, three pad styles, and one packaged pickup Niagara system. The pickup owns appearance and consumption. The Character or its adapter owns the granted state.

## ASSETS_USED

- `opt.pickup.bp_item`
- `opt.pickup.dt_items`
- `opt.pickup.e_itemtype`
- `opt.pickup.s_item`
- `opt26.font.roboto`
- `opt26.material.m_healthbar`
- `opt26.material.m_healthbarbody`
- `opt26.material.m_helemethealthbar`
- `opt26.material.m_helmetbody`
- `opt26.material.m_holster`
- `opt26.material.m_torchbody`
- `opt26.material.m_torchlens`
- `opt26.material_instance.m_healthbar_inst`
- `opt26.material_instance.widget3dpassthrough_translucent`
- `opt26.static_mesh.sm_bodyhealthbar`
- `opt26.static_mesh.sm_holster_l`
- `opt26.static_mesh.sm_holster_r`
- `opt26.static_mesh.sm_manny_helmet`
- `opt26.static_mesh.sm_simplehealthbar`
- `opt26.static_mesh.sm_torch`
- `opt26.static_mesh.sm_torchholder`
- `opt26.static_mesh.sm_torchlense`
- `opt26.texture.healthbar_casing_base_color`
- `opt26.texture.healthbar_casing_metallic`
- `opt26.texture.healthbar_casing_normal_directx`
- `opt26.texture.healthbar_casing_roughness`
- `opt26.texture.healthbar_status_base_color`
- `opt26.texture.healthbar_status_emissive`
- `opt26.texture.healthbar_status_metallic`
- `opt26.texture.healthbar_status_normal_directx`
- `opt26.texture.helmet_base_color`
- `opt26.texture.helmet_metallic`
- `opt26.texture.helmet_normal_directx`
- `opt26.texture.helmet_roughness`
- `opt26.texture.holster_base_color`
- `opt26.texture.holster_metallic`
- `opt26.texture.holster_mixed_ao`
- `opt26.texture.holster_normal_directx`
- `opt26.texture.torch_base_color`
- `opt26.texture.torch_metallic`
- `opt26.texture.torch_mixed_ao`
- `opt26.texture.torch_normal_directx`
- `opt26.texture.torch_roughness`
- `opt26.texture.torchlense_base_color`
- `opt26.texture.torchlense_normal_directx`
- `opt26.widget_blueprint.wbp_shiled`
- `opt27.blueprint_interface.bpi_character`
- `opt25.interface.widgets`
- `core.level.main`
- `opt27.material.m_gunpad_pixels`
- `opt27.material.m_gunpickup_rings`
- `opt27.material.m_pad_beam`
- `opt27.material.m_pad_graphics_diffus_core`
- `opt27.material.m_padinside`
- `opt27.material.m_pads_cubetrails`
- `opt27.material.worldgridmaterial`
- `opt27.material_function.mf_animatedsquaretexture`
- `opt27.material_instance.laserpointermaterialinst`
- `opt27.material_instance.mi_padbody`
- `opt27.material_instance.translucentlaserpointermaterialinst`
- `opt27.niagara_effect_type.effecttype_world_placeable`
- `opt27.niagara_system.ns_item`
- `opt.weapon.pistol.mesh`
- `opt.weapon.rifle.mesh`
- `opt27.static_mesh.cube`
- `opt27.static_mesh.sm_launchpad_hex`
- `opt27.static_mesh.sm_launchpad_round`
- `opt27.static_mesh.sm_launchpad_square`
- `opt27.texture.squares`
- `opt27.texture.t_cutout_gradient_vertical`
- `opt25.widget.pistol_ui`
- `opt25.widget.rifle_ui`

## SPEC

### Import and assign materials (269-271)

Import the eight FBX members as Static Meshes and the PNG members as textures into `/Game/UI/StaticMeshes/<archive top-level folder>`, retaining each `Textures` subfolder. Delete the materials auto-created by FBX import. Use the exact archive member names in the asset catalog. The material assets below live beside their target meshes. Texture samples use the corresponding sibling `Textures` folder. Import the DirectX normal maps as normals.

| Static Mesh | Element 0 | Element 1 |
|---|---|---|
| `SM_BodyHealthBar` | `HealthBar_Casing` -> `M_HealthBarBody` | `M_HelmetGuage` -> `M_HealthBar_Inst` |
| `SM_SimpleHealthBar` | `M_HealthBar` for material demonstration | - |
| `SM_Manny_Helmet` | `M_Helmet` -> `M_HelmetBody` | `M_HealthBar` -> `M_HelemetHealthBar` |
| `SM_Holster_L`, `SM_Holster_R` | `Holster` -> `M_Holster` | - |
| `SM_Torch` | `Torch` -> `M_TorchBody` | `TorchLense` -> `M_TorchLens` |
| `SM_TorchHolder` | `M_HelmetBody` | - |
| `SM_TorchLense` | Imported spare. Use the integrated lens slot on `SM_Torch`. | - |

`M_HealthBar_Inst` is a material instance of `M_HealthBar`. The saved scalar override is `unobserved`. Read the instance if available. For reproduction, use 100 as the editor preview until BeginPlay supplies per-character health. Helmet status textures were imported, while the helmet insert uses a constant Base Color. Runtime health modifies the back bar only.

```yaml
graph: M_HealthBarBody.MaterialGraph
purpose: "Route the mesh UV0 texture samples into the material."
evidence: frame_verified
nodes:
  N1: {type: Texture Sample, texture: HealthBar_Casing_Base_color, inputs: {UVs: 0}}
  N2: {type: Texture Sample, texture: HealthBar_Casing_Metallic, inputs: {UVs: 0}}
  N3: {type: Texture Sample, texture: HealthBar_Casing_Normal_DirectX, inputs: {UVs: 0}, sampler_type: Normal}
  N4: {type: Texture Sample, texture: HealthBar_Casing_Roughness, inputs: {UVs: 0}}
  N5: {type: Material Output, name: M_HealthBarBody}
exec: []
data:
  - N1.RGB -> N5.Base Color
  - N2.RGB -> N5.Metallic
  - N3.RGB -> N5.Normal
  - N4.RGB -> N5.Roughness
notes: []
```

```yaml
graph: M_HelmetBody.MaterialGraph
purpose: "Route the mesh UV0 texture samples into the material."
evidence: frame_verified
nodes:
  N1: {type: Texture Sample, texture: Helmet_Base_color, inputs: {UVs: 0}}
  N2: {type: Texture Sample, texture: Helmet_Metallic, inputs: {UVs: 0}}
  N3: {type: Texture Sample, texture: Helmet_Normal_DirectX, inputs: {UVs: 0}, sampler_type: Normal}
  N4: {type: Texture Sample, texture: Helmet_Roughness, inputs: {UVs: 0}}
  N5: {type: Material Output, name: M_HelmetBody}
exec: []
data:
  - N1.RGB -> N5.Base Color
  - N2.RGB -> N5.Metallic
  - N3.RGB -> N5.Normal
  - N4.RGB -> N5.Roughness
notes: []
```

Enable `Two Sided` on `M_HelmetBody` for the shared holder surface. The Material editor shows `Surface`, `Opaque`, and `Default Lit`.

```yaml
graph: M_HelemetHealthBar.MaterialGraph
purpose: "Color the helmet insert."
evidence: frame_verified
nodes:
  N1: {type: Constant3Vector, inputs: {X: 0.0, Y: 1.0, Z: 0.162674}}
  N2: {type: Material Output, name: M_HelemetHealthBar}
exec: []
data:
  - N1.RGB -> N2.Base Color
notes: []
```

```yaml
graph: M_Holster.MaterialGraph
purpose: "Route the mesh UV0 texture samples into the material."
evidence: frame_verified
nodes:
  N1: {type: Texture Sample, texture: Holster_Base_color, inputs: {UVs: 0}}
  N2: {type: Texture Sample, texture: Holster_Metallic, inputs: {UVs: 0}}
  N3: {type: Texture Sample, texture: Holster_Mixed_AO, inputs: {UVs: 0}}
  N4: {type: Texture Sample, texture: Holster_Normal_DirectX, inputs: {UVs: 0}, sampler_type: Normal}
  N5: {type: Material Output, name: M_Holster}
exec: []
data:
  - N1.RGB -> N5.Base Color
  - N2.RGB -> N5.Metallic
  - N3.RGB -> N5.Ambient Occlusion
  - N4.RGB -> N5.Normal
notes: []
```

```yaml
graph: M_TorchBody.MaterialGraph
purpose: "Route the mesh UV0 texture samples into the material."
evidence: frame_verified
nodes:
  N1: {type: Texture Sample, texture: Torch_Base_color, inputs: {UVs: 0}}
  N2: {type: Texture Sample, texture: Torch_Metallic, inputs: {UVs: 0}}
  N3: {type: Texture Sample, texture: Torch_Mixed_AO, inputs: {UVs: 0}}
  N4: {type: Texture Sample, texture: Torch_Normal_DirectX, inputs: {UVs: 0}, sampler_type: Normal}
  N5: {type: Texture Sample, texture: Torch_Roughness, inputs: {UVs: 0}}
  N6: {type: Material Output, name: M_TorchBody}
exec: []
data:
  - N1.RGB -> N6.Base Color
  - N2.RGB -> N6.Metallic
  - N3.RGB -> N6.Ambient Occlusion
  - N4.RGB -> N6.Normal
  - N5.RGB -> N6.Roughness
notes: []
```

```yaml
graph: M_TorchLens.MaterialGraph
purpose: "Use the lens texture to mask warm emission and keep a normal map."
evidence: frame_verified
nodes:
  N1: {type: Texture Sample, texture: TorchLense_Base_color, inputs: {UVs: 0}}
  N2: {type: Texture Sample, texture: TorchLense_Normal_DirectX, inputs: {UVs: 0}, sampler_type: Normal}
  N3: {type: Constant3Vector, inputs: {X: 1.0, Y: 0.904026, Z: 0.022774}}
  N4: {type: Multiply}
  N5: {type: Multiply, inputs: {B: 100.0}}
  N6: {type: Material Output, name: M_TorchLens}
exec: []
data:
  - N1.RGB -> N4.A
  - N3.RGB -> N4.B
  - N4.Result -> N5.A
  - N5.Result -> N6.Emissive Color
  - N2.RGB -> N6.Normal
notes: []
```

### Attach the display and optional cosmetics (271-272)

Create Skeleton sockets on `${SKELETON}`. Columns use UE Details order for location and rotation. Scale is `(1,1,1)` and `Force Always Animated` is checked in the readbacks. Use Add Preview Asset for fitting on the skeleton. Create runtime components separately in the Character Blueprint.

| Socket | Profile bone (course) | Latest readable location | Latest readable rotation | Preview and fitting rule |
|---|---|---|---|---|
| `Helmet` | `${BONE_HEAD}` (`head`) | `unobserved` after last gizmo fit. Latest readable `(-6.722606,0,0)`. | `(-90,-90,90)` at latest readback | `SM_Manny_Helmet`. Lift and shift toward the back until the head clears the shell. |
| `TorchHolder` | `${BONE_HEAD}` (`head`) | `(8.165039,-3.605476,-8.59173)` | `(180,-90,180)` | `SM_TorchHolder`. Seat the bracket against the helmet shell. |
| `Torch` | `${BONE_HEAD}` (`head`) | `(8.072621,-3,-11)` | `(180,-90,180)` | `SM_Torch`. Align torch body with the bracket. |
| `TorchLight` | `${BONE_HEAD}` (`head`) | `(8.06706,2.125962,-11.03052)` | `(0,0,89.99926)` | Position the spotlight emitter at the lens and aim the cone forward. |
| `PistolHolster` | `${BONE_HOLSTER_R}` (`thigh_r`) | `(20,-1.239272,3.807507)` | `(0,-90,-180)` | `SM_Holster_R`. Fit the strap to the right thigh. |
| `HealthBar` | `${BONE_UPPER_BODY}` (`spine_05`) | `(-1.706658,-8.930025,-10.19984)` | `(8.891061,-90,0)` | `SM_BodyHealthBar`. Align the casing to the back and expose the ring to the follow camera. |
| `PistolUnEquipe` (existing) | `${BONE_HOLSTER_R}` (`thigh_r`) | `(9.480665,5.70074,12.437942)` at 08:28 | `(69.521512,-90,-159.5234)` | `SK_Pistol`. Fit the stowed mesh into the right holster. |
| `RifleUnEquipe` (existing) | `${BONE_RIFLE_STOW}` (`spine_04`) | `(22.095134,-18.89228,20.139051)` | `(175.46837,0.000004,-80.00351)` | Fit the stowed rifle so it clears the bar in play. |

Socket decimals are transcribed to the precision readable in Details. Use the placement rule if a substitute mesh has different dimensions or axes. Preview attachments are editor previews. The physical accessories below attach directly to `Mesh (CharacterMesh0)` with location and rotation zero, scale one, and `Movable` mobility.

| Character component | Type | Parent socket | Mesh or settings |
|---|---|---|---|
| `Helmet` | Static Mesh | `Helmet` | `SM_Manny_Helmet` |
| `TorchHolder` | Static Mesh | `TorchHolder` | `SM_TorchHolder` |
| `Torch` | Static Mesh | `Torch` | `SM_Torch` |
| `TorchSpotLight` | Spot Light | `TorchLight` | Intensity 5000 Unitless, white, Attenuation Radius 1000, Inner Cone Angle 0, Outer Cone Angle 44, Source Radius 0, Soft Source Radius 0, Source Length 0, Use Temperature off |
| `Holster` | Static Mesh | `PistolHolster` | `SM_Holster_R` |
| `HealthBar` | Static Mesh | `HealthBar` | `SM_BodyHealthBar`, inheriting the asset's material slots |

### Author the final fill and color (273-274)

Use Material Domain `Surface`, Blend Mode `Opaque`, Shading Model `Default Lit`, Two Sided off. `TexCoord[0]` supplies the G component (V). The body bar's UV span supports the full 0-100 input. The material outputs `100 * (1 - (V + offset)) * lerp(red, green, 1-offset)`, with `offset = RemapValueRange(HealthPercent,0,100,1,0)`. A high emissive scale steepens the visible fill edge. Preserve both OneMinus nodes and the course wiring.

```yaml
graph: M_HealthBar.MaterialGraph
purpose: "Set fill and hue from HealthPercent on the body bar."
evidence: frame_verified
nodes:
  N1: {type: TextureCoordinate, inputs: {Coordinate Index: 0}}
  N2: {type: ComponentMask, inputs: {R: false, G: true, B: false, A: false}}
  N3: {type: Scalar Parameter, name: HealthPercent, inputs: {Default Value: 100.0}}
  N4: {type: Constant, inputs: {Value: 0.0}}
  N5: {type: Constant, inputs: {Value: 100.0}}
  N6: {type: Constant, inputs: {Value: 1.0}}
  N7: {type: Constant, inputs: {Value: 0.0}}
  N8: {type: RemapValueRange}
  N9: {type: Add}
  N10: {type: OneMinus}
  N11: {type: Multiply, inputs: {B: 100.0}}
  N12: {type: OneMinus}
  N13: {type: Constant3Vector, inputs: {X: 1.0, Y: 0.0, Z: 0.0}}
  N14: {type: Constant3Vector, inputs: {X: 0.149375, Y: 1.0, Z: 0.0}}
  N15: {type: LinearInterpolate}
  N16: {type: Multiply}
  N17: {type: Material Output, name: M_HealthBar}
exec: []
data:
  - N1.UVs -> N2.Input
  - N2.Result -> N9.A
  - N3.Value -> N8.Input (S)
  - N4.Value -> N8.Input Low (S)
  - N5.Value -> N8.Input High (S)
  - N6.Value -> N8.Target Low (S)
  - N7.Value -> N8.Target High (S)
  - N8.Result -> N9.B
  - N9.Result -> N10.Input
  - N10.Result -> N11.A
  - N8.Result -> N12.Input
  - N12.Result -> N15.Alpha
  - N13.RGB -> N15.A
  - N14.RGB -> N15.B
  - N11.Result -> N16.A
  - N15.Result -> N16.B
  - N16.Result -> N17.Emissive Color
notes: []
```

### Character state and interface (275-280)

If the shooter profile supplies `IsAiming`, categorize it under `Gun` on the course Character. Create `BPI_Character` under `/Game/UI/Interfaces` and add it in Character Class Settings. Declare IncreaseHealth, DecreaseHealth and IncreaseShield on that interface. Each accepts Amount (Float) and returns nothing. Add those three events to the bound Character Event Graph. Course-literal variable names and last observed defaults follow.

| Variable | Type | Default | Category |
|---|---|---|---|
| `Health` | Float | 50 | Health |
| `MaxHealth` | Float | 150 | Health |
| `Shiled` | Float | 10 | Default |
| `MaxShield` | Float | 99 | Default |
| `TempAmount` | Float | `unobserved`. Leave new-variable default. The overflow path writes it before every read. | Default |

Visible replication setting for the gameplay variables is `None`. The unit implements Standalone behavior. OPT08 consumes the damage interface for the enemy demo. The pickup feature below uses the same stat owner. `Shiled` is the serialized course spelling. Use the existing spelling if patching the course Blueprint. All subsequent graph blocks are `[COURSE_LITERAL]`. Reroute knots are implicit edges and have no runtime effect.

```yaml
graph: BP_LyraCharacter.EventGraph
purpose: "Handle Increase Health and refresh its display."
evidence: frame_verified
nodes:
  N1: {type: Event Increase Health, interface: BPI_Character, outputs: [Amount]}
  N2: {type: Get Health, pure: true}
  N3: {type: Add, operand_type: Float, pure: true}
  N4: {type: Get Max Health, pure: true}
  N5: {type: Greater, operand_type: Float, pure: true}
  N6: {type: Branch}
  N7: {type: Get Max Health, pure: true}
  N8: {type: Set Health}
  N9: {type: Set Health}
  N10: {type: Update Health UI, inputs: {Target: self}}
exec:
  - N1.Then -> N6.Execute
  - N6.True -> N8.Execute
  - N6.False -> N9.Execute
  - N8.Then -> N10.Execute
  - N9.Then -> N10.Execute
data:
  - N2.Health -> N3.A
  - N1.Amount -> N3.B
  - N3.Return Value -> N5.A
  - N4.Max Health -> N5.B
  - N5.Return Value -> N6.Condition
  - N7.Max Health -> N8.Health
  - N3.Return Value -> N9.Health
notes:
  - "Variable IDs are Health and MaxHealth. The same UI function executes after either assignment."
```

```yaml
graph: BP_LyraCharacter.EventGraph
purpose: "Handle Increase Shield and refresh its display."
evidence: frame_verified
nodes:
  N1: {type: Event Increase Shield, interface: BPI_Character, outputs: [Amount]}
  N2: {type: Get Shiled, pure: true}
  N3: {type: Add, operand_type: Float, pure: true}
  N4: {type: Get Max Shield, pure: true}
  N5: {type: Greater, operand_type: Float, pure: true}
  N6: {type: Branch}
  N7: {type: Get Max Shield, pure: true}
  N8: {type: Set Shiled}
  N9: {type: Set Shiled}
  N10: {type: Update Shield UI, inputs: {Target: self}}
exec:
  - N1.Then -> N6.Execute
  - N6.True -> N8.Execute
  - N6.False -> N9.Execute
  - N8.Then -> N10.Execute
  - N9.Then -> N10.Execute
data:
  - N2.Shiled -> N3.A
  - N1.Amount -> N3.B
  - N3.Return Value -> N5.A
  - N4.Max Shield -> N5.B
  - N5.Return Value -> N6.Condition
  - N7.Max Shield -> N8.Shiled
  - N3.Return Value -> N9.Shiled
notes:
  - "Variable IDs are Shiled and MaxShield. The same UI function executes after either assignment."
```

```yaml
graph: BP_LyraCharacter.EventGraph
purpose: "Handle Decrease Health by absorbing damage with shield and applying any remainder."
evidence: frame_verified
nodes:
  N1: {type: Event Decrease Health, interface: BPI_Character, outputs: [Amount]}
  N2: {type: Get Shiled, pure: true}
  N3: {type: Greater, operand_type: Float, pure: true}
  N4: {type: Branch}
  N5: {type: Get Shiled, pure: true}
  N6: {type: Subtract, operand_type: Float, pure: true}
  N7: {type: Set Shiled}
  N8: {type: Update Shield UI, inputs: {Target: self}}
  N9: {type: Get Shiled, pure: true}
  N10: {type: Equal, operand_type: Float, pure: true}
  N11: {type: Branch}
  N12: {type: Set Shiled, inputs: {Shiled: 0}}
  N13: {type: Update Shield UI, inputs: {Target: self}}
  N14: {type: Get Shiled, pure: true}
  N15: {type: Subtract, operand_type: Float, pure: true}
  N16: {type: Set Temp Amount}
  N17: {type: Set Shiled, inputs: {Shiled: 0}}
  N18: {type: Update Shield UI, inputs: {Target: self}}
  N19: {type: Get Health, pure: true}
  N20: {type: Get Temp Amount, pure: true}
  N21: {type: Subtract, operand_type: Float, pure: true}
  N22: {type: Less, operand_type: Float, pure: true, inputs: {B: 0.0}}
  N23: {type: Branch}
  N24: {type: Set Health, inputs: {Health: 0}}
  N25: {type: Set Health}
  N26: {type: Update Health UI, inputs: {Target: self}}
exec:
  - N1.Then -> N4.Execute
  - N4.True -> N7.Execute
  - N7.Then -> N8.Execute
  - N4.False -> N11.Execute
  - N11.True -> N12.Execute
  - N12.Then -> N13.Execute
  - N11.False -> N16.Execute
  - N16.Then -> N17.Execute
  - N17.Then -> N18.Execute
  - N18.Then -> N23.Execute
  - N23.True -> N24.Execute
  - N23.False -> N25.Execute
  - N24.Then -> N26.Execute
  - N25.Then -> N26.Execute
data:
  - N2.Shiled -> N3.A
  - N1.Amount -> N3.B
  - N3.Return Value -> N4.Condition
  - N5.Shiled -> N6.A
  - N1.Amount -> N6.B
  - N6.Return Value -> N7.Shiled
  - N9.Shiled -> N10.A
  - N1.Amount -> N10.B
  - N10.Return Value -> N11.Condition
  - N1.Amount -> N15.A
  - N14.Shiled -> N15.B
  - N15.Return Value -> N16.Temp Amount
  - N19.Health -> N21.A
  - N20.Temp Amount -> N21.B
  - N21.Return Value -> N22.A
  - N22.Return Value -> N23.Condition
  - N21.Return Value -> N25.Health
notes:
  - "N16 caches Amount minus the pre-hit Shiled. Clearing Shiled before calculating the remainder causes the pure node to read zero and take the full hit from Health."
  - "N26 is the same Event Graph call site used by Increase Health in the course. The two blocks show the local paths into that shared call site."
```

### Drive the health material (277)

Create public impure `UpdateHealthUI` in `Health`, with no arguments or return values. The mesh function writes an instance-local scalar override on the matching material slots. This scope is inferred from the component target. Verify that a second Character keeps its own scalar value. Call it at the end of the existing BeginPlay initialization and on either Health assignment path.

```yaml
graph: BP_LyraCharacter.UpdateHealthUI
purpose: "Map current Health onto the mesh scalar range."
evidence: frame_verified
nodes:
  N1: {type: Function Entry, name: Update Health UI}
  N2: {type: Get Health, pure: true}
  N3: {type: Get Max Health, pure: true}
  N4: {type: Map Range Clamped, pure: true, inputs: {In Range A: 0.0, Out Range A: 0.0, Out Range B: 100.0}}
  N5: {type: Get Health Bar, pure: true}
  N6: {type: Set Scalar Parameter Value on Materials, class: UMeshComponent, inputs: {Parameter Name: HealthPercent}}
exec:
  - N1.Then -> N6.Execute
data:
  - N2.Health -> N4.Value
  - N3.Max Health -> N4.In Range B
  - N4.Return Value -> N6.Parameter Value
  - N5.Health Bar -> N6.Target
notes: []
```

### Display the shield amount in world space (280)

Create `/Game/UI/Widgets/WBP_shiled` as a User Widget. Add this hierarchy and set the properties in Designer.

| Object | Properties |
|---|---|
| `SizeBox_72` | Root. Width Override 100 and Height Override 100. |
| `Border_58` | Child of SizeBox. Size Box Slot padding 0, horizontal and vertical Fill. Content padding 0, horizontal and vertical Center. Brush has no Image. Draw As Rounded Box, Rounding Type Half Height Radius, white outline RGB (1,1,1), outline alpha field 0 with Use Brush Transparency enabled, outline Width 3.813901. Later tint color picker shows linear RGBA (0.057292,0.078168,1,0.803). |
| `ShieldAmount` | TextBlock child of Border. Is Variable checked by graph implementation. Text `99` in Designer, white text, Roboto Bold 35, horizontal and vertical Center, padding 0. |

Add `ShieldWidget` as a Widget Component under `HealthBar`, Parent Socket None. Widget Class `WBP_shiled`, Space `World`, Timing Policy `Real Time`, Draw Size `(50,50)`, Pivot `(0.5,0.5)`, Manually Redraw off, Redraw Time 0, Draw at Desired Size off. Set Element 0 to `Widget3DPassThrough_Translucent`. At 04:15, relative location is `(-2.530592,-1.536687,19.048993)`, rotation `(0,0,-89.999999)`, scale `(1,0.093109,0.093109)`. For another ring mesh, fit the widget plane just outside the ring center, then scale to show two digits at the normal gameplay camera distance.

Create `BPI_Widgets` for a standalone stats profile, or extend the OPT05 interface with `UpdateShield(Amount: Float)`, zero returns. Add the interface in `WBP_shiled` Class Settings and handle `Event Update Shield`. When present, the ammo functions `UpdateBulletAmount` and `UpdateClipsAmount` retain their existing weapon-widget implementations. Use the engine Roboto font and the default collapsed advanced pins on `To Text (Float)` in a reconstruction. The course does not show custom numeric rounding settings.

```yaml
graph: WBP_shiled.EventGraph
purpose: "Render the ShieldAmount TextBlock from the interface's float."
evidence: frame_verified
nodes:
  N1: {type: Event Update Shield, interface: BPI_Widgets, outputs: [Amount]}
  N2: {type: To Text (Float), pure: true}
  N3: {type: Get Shield Amount, pure: true}
  N4: {type: SetText (Text), class: UTextBlock}
exec:
  - N1.Then -> N4.Execute
data:
  - N1.Amount -> N2.Value
  - N2.Return Value -> N4.In Text
  - N3.Shield Amount -> N4.Target
notes: []
```

Create public impure `UpdateShieldUI` in category `Default`, with no arguments or return values. Invoke it after all Shield writes. On overflow, invoke it between zeroing `Shiled` and testing `Health - TempAmount < 0`.

```yaml
graph: BP_LyraCharacter.UpdateShieldUI
purpose: "Send Shiled to the Widget Component's current user widget."
evidence: frame_verified
nodes:
  N1: {type: Function Entry, name: Update Shield UI}
  N2: {type: Get Shield Widget, pure: true}
  N3: {type: Get Widget, class: UWidgetComponent, pure: true}
  N4: {type: Get Shiled, pure: true}
  N5: {type: Update Shield (Message), interface: BPI_Widgets}
exec:
  - N1.Then -> N5.Execute
data:
  - N2.Shield Widget -> N3.Target
  - N3.Return Value -> N5.Target
  - N4.Shiled -> N5.Amount
notes: []
```

```yaml
graph: BP_LyraCharacter.EventGraph
purpose: "Initialize the two UI sinks after the existing BeginPlay work."
evidence: frame_verified
nodes:
  N1: {type: Set Visibility, existing: true, role: last Set Visibility in Event BeginPlay, inputs: {New Visibility: false, Propagate to Children: false}}
  N2: {type: Update Health UI, inputs: {Target: self}}
  N3: {type: Update Shield UI, inputs: {Target: self}}
exec:
  - N1.Then -> N2.Execute
  - N2.Then -> N3.Execute
data: []
notes:
  - "[HOOK:PlayerStatsUIReady] Patch the existing BeginPlay tail. In a stats-only profile, start N2 from the tail that follows widget initialization."
```

### Preserve development controls and diagnostics (275-280)

Install these development-only controls for the test profile. If the host exposes DebugSystem/DebugPrintFloat, append the readouts below. The stat and pickup flows can run independently.

```yaml
graph: BP_LyraCharacter.EventGraph
purpose: "Drive self-targeted mutations in development."
evidence: frame_verified
nodes:
  N1: {type: Debug Key M, development_only: true}
  N2: {type: Increase Health, inputs: {Target: self, Amount: 15.0}}
  N3: {type: Debug Key N, development_only: true}
  N4: {type: Decrease Health, inputs: {Target: self, Amount: 4.0}}
  N5: {type: Debug Key B, development_only: true}
  N6: {type: Increase Shield, inputs: {Target: self, Amount: 10.0}}
exec:
  - N1.Pressed -> N2.Execute
  - N3.Pressed -> N4.Execute
  - N5.Pressed -> N6.Execute
data: []
notes: []
```

```yaml
graph: BP_LyraCharacter.DebugSystem
purpose: "Append live Health and Shiled float readouts to the existing debug flow."
evidence: frame_verified
nodes:
  N1: {type: Debug Print Float, existing: true, role: previous tail}
  N2: {type: Debug Print Float, inputs: {Target: self, Name: Health}, details: {Text Color: unobserved}}
  N3: {type: Get Health, pure: true}
  N4: {type: Debug Print Float, inputs: {Target: self, Name: Shiled}, details: {Text Color: unobserved}}
  N5: {type: Get Shiled, pure: true}
exec:
  - N1.Then -> N2.Execute
  - N2.Then -> N4.Execute
data:
  - N3.Health -> N2.Value
  - N5.Shiled -> N4.Value
notes:
  - "Read the pin colors from the project if available. Otherwise use high-contrast green for Health and violet for Shiled, matching the visible swatches."
```

### Pad assets

- [COURSE_LITERAL] Import the three FBX models as static meshes under `/Game/UI/StaticMeshes/Pads`. Delete the four generated import materials. Preserve each mesh's geometry, pivot, and slot order.
- Copy the archive's `Effects` tree under project `Content` with its relative paths intact. Reuse the shipped `/Game/Effects/Particles/Item/NS_Item`. The preview shows eight emitter tracks and a rising ring-and-beam effect. Its user parameters are `ExplosionDelay = 0.0`, `GunPad_Color = (1.0, 0.05, 0.01, 1.0)`, and `Luminosity = 1.0` (`frame_verified`, 281 02:46 and 285 03:46).
- Copy `TranslucentLaserPointerMaterialInst` from Engine Content into Pads and rename the copy `MI_PadBody`. Parent `/Engine/VREditor/LaserPointer/LaserPointerMaterialInst`. Enabled scalar overrides `Amplify = 16.0` and `Opacity = 0.4`. The `LaserColor` override shows a red swatch at 281 07:20. Exact RGBA is `unobserved`. For a substitute, tune the default border to red and verify the constructor changes it per row type.
- Create `M_PadInside` in Pads. Set Material Domain `Surface`, Blend Mode `Opaque`, Shading Model `Default Lit`, and Two Sided unchecked. The recipe uses the material node's displayed RGBA precision at 281 07:19.

| Mesh | Element 0 | Element 1 |
|---|---|---|
| `SM_launchpad_Hex` | `M_MetalChroma_LaunchPad` = `MI_PadBody` | `MI_InternalShapeGlow_Hex` = `M_PadInside` |
| `SM_launchpad_Round` | `MI_InternalShapeGlow_Circle` = `M_PadInside` | `M_MetalChroma_LaunchPad` = `MI_PadBody` |
| `SM_launchpad_Square` | `M_MetalChroma_LaunchPad` = `MI_PadBody` | `MI_InternalShapeGlow_Square` = `M_PadInside` |

```yaml
graph: M_PadInside.MaterialGraph
purpose: Emit the tint supplied by the pad component.
evidence: frame_verified
nodes:
  N1: {type: Vector Parameter, name: Color, default: [1.0, 0.00927, 0.0, 1.0], sort_priority: 32, outputs: [RGB]}
  N2: {type: Multiply, inputs: {B: 30.0}}
  N3: {type: Material Output, asset: M_PadInside}
exec: []
data:
  - N1.RGB -> N2.A
  - N2.Result -> N3.Emissive Color
```

### Item definitions

- Create `/Game/UI/Enum/E_ItemType` with these displayed entries in order `Health`, `Shield`, `PistolClip`, `RifleClip`. The switch displays the latter two pins as `Pistol Clip` and `Rifle Clip`.
- Create `/Game/UI/Stuct/S_Item` with fields in order `Name: Name`, `ItemType: E_ItemType`, `Amount: Integer`. Create `/Game/UI/DataTables/DT_Items` using row type `S_Item`.

| Row Name | Name | ItemType | Amount |
|---|---|---|---:|
| `Health10` | Health 10 | Health | 10 |
| `PistolClip2` | Pistol clip 2 | PistolClip | 2 |
| `Shield5` | Shield 5 | Shield | 5 |
| `RifleClip1` | Rifle Clip | RifleClip | 1 |
| `Health100` | Health 100 | Health | 100 |
| `Shield20` | Shield 20 | Shield | 20 |
| `RifleClip4` | Rifle Clip 4 | RifleClip | 4 |

### Actor components and defaults

Create Actor Blueprint `/Game/UI/Blueprint/BP_Item`. Attach all four components directly under `DefaultSceneRoot`. Relative locations are XYZ in cm. All component rotations are (0, 0, 0) and the Parent Socket fields shown are `None`.

| Component | Class | Location XYZ | Scale XYZ | Assignment |
|---|---|---|---|---|
| `Pad` | Static Mesh Component | (0, 0, 0) | (1, 1, 1) | Default mesh `SM_launchpad_Hex`. Movable. Collision Presets `OverlapAll`, Generate Overlap Events checked, Can Character Step Up On `Yes`. |
| `Weapon` | Skeletal Mesh Component | (-10.298897, -23.616916, 51.221966) | (1.5, 1.5, 1.5) | Skeletal Mesh Asset `None` in defaults. Animation Mode `Use Animation Blueprint`, Anim Class `None`. |
| `Niagara` | Niagara Particle System Component | (0, 0, 0) | (1, 1, 1) | `NS_Item`, initially visible. Niagara Tick Behavior `Use Prereqs`, Allow Scalability and Auto Activate checked. Cast Shadow unchecked. |
| `Capsule` | Capsule Collision | (-0.000003, 0, 131.093828) | (1, 1, 1) | Movable. Capsule Half Height `140.0`, Capsule Radius `70.0`. Collision preset `unobserved`. |

| Variable | Type | Default | Settings |
|---|---|---|---|
| `Item` | Data Table Row Handle | Data Table `DT_Items`, Row Name `None` | Instance Editable and Expose on Spawn checked. Replication `None`. |
| `HealthColor` | Linear Color | (0.060304, 1.0, 0.082222, 1.0) | Instance Editable and Expose on Spawn unchecked. |
| `ShieldColor` | Linear Color | (0.046605, 0.107998, 1.0, 1.0) | Instance Editable and Expose on Spawn unchecked. |
| `Other Actor` | Actor Object Reference | `unobserved` | Set by overlap before dispatch. Initialize as an empty reference when recreating. |
| `Amount` | Integer | 0 | Instance Editable and Expose on Spawn unchecked. Replication `None`. |

Evidence is `frame_verified` unless marked. For Capsule collision, use a query response that overlaps the receiving pawn and does not block it. Verify that the pawn generates overlap events and that a slow entry fires `On Component Begin Overlap (Capsule)`.

### Construction Script

[COURSE_LITERAL] Both row lookups use a literal `DT_Items` asset on the `Data Table` pin. Feed only `Row Name` from the handle break node. Leave `Row Not Found` unconnected.

```yaml
graph: BP_Item.ConstructionScript
purpose: Select the pad, material tint, weapon preview, and Niagara treatment from the selected row.
evidence: frame_verified
nodes:
  N1: {type: Construction Script}
  N2: {type: Get Item, pure: true}
  N3: {type: Break DataTableRowHandle, pure: true}
  N4: {type: Get Data Table Row DT_Items, inputs: {Data Table: DT_Items}}
  N5: {type: Break S_Item, pure: true}
  N6: {type: Switch on E_ItemType}
  N7: {type: Get Pad, pure: true}
  N8: {type: Set Static Mesh, inputs: {New Mesh: SM_launchpad_Round}}
  N9: {type: Set Static Mesh, inputs: {New Mesh: SM_launchpad_Square}}
  N10: {type: Set Static Mesh, inputs: {New Mesh: SM_launchpad_Hex}}
  N11: {type: Set Vector Parameter Value on Materials, inputs: {Parameter Name: Color, Parameter Value: [0.0, 1.0, 0.0]}}
  N12: {type: Set Vector Parameter Value on Materials, inputs: {Parameter Name: LaserColor, Parameter Value: [0.0, 1.0, 0.0]}}
  N13: {type: Set Vector Parameter Value on Materials, inputs: {Parameter Name: Color, Parameter Value: [0.0, 0.0, 1.0]}}
  N14: {type: Set Vector Parameter Value on Materials, inputs: {Parameter Name: LaserColor, Parameter Value: [0.0, 0.0, 1.0]}}
  N15: {type: Set Vector Parameter Value on Materials, inputs: {Parameter Name: Color, Parameter Value: [1.0, 0.8, 0.8]}}
  N16: {type: Set Vector Parameter Value on Materials, inputs: {Parameter Name: LaserColor, Parameter Value: [1.0, 0.8, 0.8]}}
  N17: {type: Get Weapon, pure: true}
  N18: {type: Set Skeletal Mesh Asset, inputs: {New Mesh: "${PICKUP_PISTOL_MESH}"}}
  N19: {type: Set Skeletal Mesh Asset, inputs: {New Mesh: "${PICKUP_RIFLE_MESH}"}}
  N20: {type: Get Niagara, pure: true}
  N21: {type: Set Visibility, inputs: {New Visibility: false, Propagate to Children: false}}
  N22: {type: Set Niagara Variable (LinearColor), inputs: {In Variable Name: User.GunPad_Color}}
  N23: {type: Set Niagara Variable (LinearColor), inputs: {In Variable Name: User.GunPad_Color}}
  N24: {type: Get HealthColor, pure: true}
  N25: {type: Get ShieldColor, pure: true}
exec:
  - N1.Then -> N4.Execute
  - N4.Row Found -> N6.Execute
  - N6.Health -> N8.Execute
  - N8.Then -> N11.Execute
  - N11.Then -> N12.Execute
  - N12.Then -> N22.Execute
  - N6.Shield -> N9.Execute
  - N9.Then -> N13.Execute
  - N13.Then -> N14.Execute
  - N14.Then -> N23.Execute
  - N6.Pistol Clip -> N18.Execute
  - N6.Rifle Clip -> N19.Execute
  - N18.Then -> N10.Execute
  - N19.Then -> N10.Execute
  - N10.Then -> N15.Execute
  - N15.Then -> N16.Execute
  - N16.Then -> N21.Execute
data:
  - N2.Item -> N3.Data Table Row Handle
  - N3.Row Name -> N4.Row Name
  - N4.Out Row -> N5.S Item
  - N5.Item Type -> N6.Selection
  - N7.Pad -> N8.Target
  - N7.Pad -> N9.Target
  - N7.Pad -> N10.Target
  - N7.Pad -> N11.Target
  - N7.Pad -> N12.Target
  - N7.Pad -> N13.Target
  - N7.Pad -> N14.Target
  - N7.Pad -> N15.Target
  - N7.Pad -> N16.Target
  - N17.Weapon -> N18.Target
  - N17.Weapon -> N19.Target
  - N20.Niagara -> N21.Target
  - N20.Niagara -> N22.Target
  - N20.Niagara -> N23.Target
  - N24.Health Color -> N22.In Value
  - N25.Shield Color -> N23.In Value
notes:
  - "Reroutes and repeated pure getters are represented by direct edges."
  - "Health and Shield retain initial Niagara visibility and the empty Weapon mesh."
```

### Overlap consumption

[COURSE_LITERAL] Add `On Component Begin Overlap` from the Capsule Details events. The successful row path sends the relevant interface message to the overlap's `Other Actor` and destroys self after the message. The course overlap handler has no receiver eligibility branch.

```yaml
graph: BP_Item.EventGraph
section: OnCapsuleBeginOverlap
purpose: Resolve the row and dispatch its grant from the capsule overlap.
evidence: frame_verified
nodes:
  N1: {type: On Component Begin Overlap (Capsule), outputs: [Overlapped Component, Other Actor, Other Comp, Other Body Index, From Sweep, Sweep Result]}
  N2: {type: Set Other Actor}
  N3: {type: Get Item, pure: true}
  N4: {type: Break DataTableRowHandle, pure: true}
  N5: {type: Get Data Table Row DT_Items, inputs: {Data Table: DT_Items}}
  N6: {type: Break S_Item, pure: true}
  N7: {type: Set Amount}
  N8: {type: Switch on E_ItemType}
  N9: {type: Get Other Actor, pure: true}
  N10: {type: Get Amount, pure: true}
  N11: {type: To Float (Integer), pure: true}
  N12: {type: To Float (Integer), pure: true}
  N13: {type: Increase Health, call: interface_message, interface: BPI_Character}
  N14: {type: Increase Shield, call: interface_message, interface: BPI_Character}
  N15: {type: Increase Pistol Clip, call: interface_message, interface: BPI_Character}
  N16: {type: Increase Rifle Clip, call: interface_message, interface: BPI_Character}
  N17: {type: Destroy Actor, inputs: {Target: self}}
  N18: {type: Destroy Actor, inputs: {Target: self}}
  N19: {type: Destroy Actor, inputs: {Target: self}}
  N20: {type: Destroy Actor, inputs: {Target: self}}
exec:
  - N1.Then -> N2.Execute
  - N2.Then -> N5.Execute
  - N5.Row Found -> N7.Execute
  - N7.Then -> N8.Execute
  - N8.Health -> N13.Execute
  - N8.Shield -> N14.Execute
  - N8.Pistol Clip -> N15.Execute
  - N8.Rifle Clip -> N16.Execute
  - N13.Then -> N17.Execute
  - N14.Then -> N18.Execute
  - N15.Then -> N19.Execute
  - N16.Then -> N20.Execute
data:
  - N1.Other Actor -> N2.Other Actor
  - N3.Item -> N4.Data Table Row Handle
  - N4.Row Name -> N5.Row Name
  - N5.Out Row -> N6.S Item
  - N6.Item Type -> N8.Selection
  - N6.Amount -> N7.Amount
  - N9.Other Actor -> N13.Target
  - N9.Other Actor -> N14.Target
  - N9.Other Actor -> N15.Target
  - N9.Other Actor -> N16.Target
  - N10.Amount -> N11.In Int
  - N10.Amount -> N12.In Int
  - N11.Return Value -> N13.Amount
  - N12.Return Value -> N14.Amount
  - N10.Amount -> N15.Amount
  - N10.Amount -> N16.Amount
notes:
  - "Compact Integer-to-Float conversions are visible for the two stat messages. DSL uses canonical compact pin labels."
  - "Row Not Found remains unconnected. Default actor events do not participate."
```

### Receiver-side reserve updates

For the clip-pickup profile, bind OPT05's reserves and widget components before installing these two receiver bodies. A host without the clip adapter can use the Health and Shield rows and omit placement of clip rows.

Add the two methods to `/Game/UI/Interfaces/BPI_Character`. Add Float variables `PistolClipAmountMax` in category `Pistol` and `RifleClipAmountMax` in `Rifle` on `${PICKUP_RECEIVER_BP}`. Both default to `7.0` with Replication `None`. Update the widget after either assignment using the stored reserve.

```yaml
graph: BP_LyraCharacter.EventGraph
section: IncreasePistolClip
purpose: Store the capped pistol reserve and refresh the corresponding widget.
evidence: frame_verified
nodes:
  N1: {type: Event Increase Pistol Clip, interface: BPI_Character, outputs: {Amount: Integer}}
  N2: {type: Get Pistol Clip Amount, existing: true, pure: true}
  N3: {type: Get Pistol Clip Amount Max, pure: true}
  N4: {type: Add, pure: true, input_types: {A: Integer, B: Float}, output_type: Float}
  N5: {type: Greater, pure: true, input_types: {A: Float, B: Float}}
  N6: {type: Branch}
  N7: {type: Set Pistol Clip Amount}
  N8: {type: Set Pistol Clip Amount}
  N9: {type: Get Pistol Widget, existing: true, pure: true}
  N10: {type: Get Widget, pure: true}
  N11: {type: Update Clips Amount, call: interface_message, interface: BPI_Widgets}
  N12: {type: Get Pistol Clip Amount, existing: true, pure: true}
exec:
  - N1.Then -> N6.Execute
  - N6.True -> N7.Execute
  - N6.False -> N8.Execute
  - N7.Then -> N11.Execute
  - N8.Then -> N11.Execute
data:
  - N1.Amount -> N4.A
  - N2.Pistol Clip Amount -> N4.B
  - N4.Return Value -> N5.A
  - N3.Pistol Clip Amount Max -> N5.B
  - N5.Return Value -> N6.Condition
  - N3.Pistol Clip Amount Max -> N7.Pistol Clip Amount
  - N4.Return Value -> N8.Pistol Clip Amount
  - N9.Pistol Widget -> N10.Target
  - N10.Return Value -> N11.Target
  - N12.Pistol Clip Amount -> N11.Amount
notes:
  - "The promotable Add accepts the Integer event pin and Float reserve and produces a Float."
```

```yaml
graph: BP_LyraCharacter.EventGraph
section: IncreaseRifleClip
purpose: Store the capped rifle reserve and refresh the corresponding widget.
evidence: frame_verified
nodes:
  N1: {type: Event Increase Rifle Clip, interface: BPI_Character, outputs: {Amount: Integer}}
  N2: {type: Get Rifle Clip Amount, existing: true, pure: true}
  N3: {type: Get Rifle Clip Amount Max, pure: true}
  N4: {type: Add, pure: true, input_types: {A: Integer, B: Float}, output_type: Float}
  N5: {type: Greater, pure: true, input_types: {A: Float, B: Float}}
  N6: {type: Branch}
  N7: {type: Set Rifle Clip Amount}
  N8: {type: Set Rifle Clip Amount}
  N9: {type: Get Rifle Widget, existing: true, pure: true}
  N10: {type: Get Widget, pure: true}
  N11: {type: Update Clips Amount, call: interface_message, interface: BPI_Widgets}
  N12: {type: Get Rifle Clip Amount, existing: true, pure: true}
exec:
  - N1.Then -> N6.Execute
  - N6.True -> N7.Execute
  - N6.False -> N8.Execute
  - N7.Then -> N11.Execute
  - N8.Then -> N11.Execute
data:
  - N1.Amount -> N4.A
  - N2.Rifle Clip Amount -> N4.B
  - N4.Return Value -> N5.A
  - N3.Rifle Clip Amount Max -> N5.B
  - N5.Return Value -> N6.Condition
  - N3.Rifle Clip Amount Max -> N7.Rifle Clip Amount
  - N4.Return Value -> N8.Rifle Clip Amount
  - N9.Rifle Widget -> N10.Target
  - N10.Return Value -> N11.Target
  - N12.Rifle Clip Amount -> N11.Amount
notes:
  - "The promotable Add accepts the Integer event pin and Float reserve and produces a Float."
```

### Level demonstration

With the clip adapter enabled, set `Item.Data Table` to `DT_Items` on five placed actors in `Level01`. Use `Shield20`, `PistolClip2`, `RifleClip1`, `Health100`, and `RifleClip4` for `BP_Item`, `BP_Item2`, `BP_Item3`, `BP_Item4`, and `BP_Item5`, respectively. Space the pads to overlap one capsule at a time.

## VERIFY

- **A** Compile the six material graphs plus the body fill and pad materials, the two interfaces, Character Blueprint, and shield widget. Read back asset slot assignments, sockets, and default values. Confirm the widget class has `ShieldAmount` as a member and implements `UpdateShield`.
- **A** On a fresh Character, `Health=50`, `MaxHealth=150`, `Shiled=10`, `MaxShield=99`. After BeginPlay expect `HealthPercent ≈ 33.33` on the back bar and text `10` in the ring.
- **A** Call `DecreaseHealth(4)` repeatedly from that state. Assert `(Health, Shiled)` goes `(50,6)`, `(50,2)`, `(48,0)`, `(44,0)`. For an equal hit, set shield to 10, call `DecreaseHealth(10)`, and assert shield becomes 0 and health stays unchanged. For damage exceeding both pools, assert health floors at 0. Check the UI after each call.
- **A** Call `IncreaseHealth` and `IncreaseShield` at ordinary, exact-cap, and over-cap values. Assert caps of 150 and 99. Heal without modifying `Shiled`, and add shield without modifying `Health`.
- **M** In development, press M, N, B and compare the log values with the bar length/hue and widget number. Inspect the casing at 0, 50 and 100 percent. The bar is dark at 0, shows a partial warmer fill in the middle, and is green at full. Fit the shield digits to the ring and verify legibility while equipped and stowed. Confirm the helmet insert stays green during health changes.
- **A** Read back enum labels, struct fields, the seven rows, Actor defaults, both literal table bindings, and all three meshes' material slot assignments. Compile `BP_Item`, `BPI_Character`, and the receiver.
- **A** Verify both clip caps default to 7.0. Check that each reserve event calls the corresponding widget with its updated reserve.
- **M** Check the green round Health pad and blue square Shield pad with matching Niagara tints. Check white hex pads with corresponding weapon previews and hidden Niagara.
- **M** Move slowly onto Health and Shield pickups separately. Confirm they disappear without blocking the receiver. Compare the health gain with the existing health cap. Check shield at 10 goes to 15 for `Shield5` or 30 for `Shield20`.
- **M** Start with two reserves per type. `PistolClip2` updates the pistol widget to four immediately. `RifleClip1` and then `RifleClip4` produce reserves of three and seven and update the rifle widget. A further positive grant stays capped at seven.
- **M** Use a nonexistent row to verify that no grant or self-destruction executes.
