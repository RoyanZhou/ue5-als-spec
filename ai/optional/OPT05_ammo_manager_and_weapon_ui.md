# OPT05 Manage ammo and show weapon displays

## META

```yaml
spec: UE5-SPEC/2.0
id: OPT05
required: false
domain: ammo_manager_and_weapon_ui
source_episodes: [249, 250, 251, 252, 253, 254, 255, 256, 257, 258, 259, 260, 261, 262, 263, 264, 265, 266, 267, 268, 330]
target_engine: "UE 5.4+"
profile_mode: parameterized
```

## REQUIRES

- CORE01 supplies the Character and local owning controller. CORE02 supplies the merged profile switch, [HOOK:AfterPoseProfileChanged], the initial layer, [HOOK:InitializeIdleLayer], and the existing aim input handler and Aim timeline.
- OPT01 supplies `ChangeWeapon` and both prop components. OPT02 supplies input, CanFire, both timer callbacks, playback assets and the fire patch points. Preserve OPT03 and OPT04 feedback on the accepted branch when present. Use OPT01 profile bindings and bind `${BONE_WEAPON_PROP_ROOT}=Root` and `${SOCKET_WEAPON_WIDGET}=Widget`.
- Enable UMG. Use `${CHAR_BP}=BP_LyraCharacter` and the existing weapon enum values Un Armed, Pistol and Rifle.

## PROVIDES

- `WBP_CrossHair`, UI icon material and four material instances. `BPI_Widgets`, two full display widgets and four leaf glyph widgets.
- `PistolWidget` and `RifleWidget` under the props and a `Widget` Skeleton socket on each prop. `IsAiming` and `ProccessWidget`.
- Both count triples, `PistolBulletManager`, `RifleBulletManager`, `PistolReload`, `RifleReload`, [HOOK:WeaponReloadCommitted] and the shared switch continuation.

## ASSETS_USED

- Optional anim montage bindings. `opt20.montage.pistol_fire`, `opt20.montage.pistol_reload`, `opt20.montage.rifle_fire`, `opt20.montage.rifle_reload`.
- Optional anim sequence bindings. `opt20.anim.weap_pistol_fire`, `opt20.anim.weap_pistol_reload`, `opt20.anim.weap_rifle_fire`, `opt20.anim.weap_rifle_reload`.
- Optional blueprint interface bindings. `opt25.interface.widgets`.
- Optional material bindings. `opt24.material.weapon_ui_icons`, `opt25.engine.widget_masked_one_sided`.
- Optional material instance bindings. `opt24.mi.pistol_bullet`, `opt24.mi.pistol_clip`, `opt24.mi.rifle_bullet`, `opt24.mi.rifle_clip`.
- Optional skeletal mesh bindings. `opt.weapon.pistol.mesh`, `opt.weapon.rifle.mesh`.
- Optional skeleton bindings. `opt.weapon.pistol.skeleton`, `opt.weapon.rifle.skeleton`.
- Optional texture2d bindings. `opt24.texture.pistol_bullet`, `opt24.texture.pistol_clip`, `opt24.texture.pistol_icon`, `opt24.texture.rifle_bullet`, `opt24.texture.rifle_clip`, `opt24.texture.rifle_icon`.
- Optional widget blueprint bindings. `opt24.widget.crosshair`, `opt25.widget.pistol_bullet`, `opt25.widget.pistol_clip`, `opt25.widget.pistol_ui`, `opt25.widget.rifle_bullet`, `opt25.widget.rifle_clip`, `opt25.widget.rifle_ui`.
- Shared CORE assets. Reuse the existing CORE-owned packages. `core.abp.base`, `core.bp.character`, `core.characters.sk_mannequin`, `core.characters.skm_manny`.

## SPEC

### Icon textures and UI material

[COURSE_LITERAL] Import the six PNG members of `249 - 248.WeaponUI.zip` as Texture2D assets under `/Game/UI/Textures`. Use their base names as the asset names and retain the source alpha. The Content Browser shows blue `UI` and green `Effects` folder indicators. Those colors are presentation metadata. The exact folder swatches are `unobserved`. Use blue and green if reproducing the browser appearance.

Create `/Game/UI/Materials/M_WeaponUIIcons`. Set Material Domain to `User Interface` and Blend Mode to `Translucent`. The project uses one texture parameter named `ICON`. The displayed vector fields give the committed linear tint to the precision shown.

```yaml
graph: M_WeaponUIIcons.MaterialGraph
purpose: Convert black transparent silhouettes to tinted UI icons.
evidence: frame_verified
nodes:
  N1: {type: Texture Sample Parameter2D, name: ICON, inputs: {Texture: T_RifleClip, UVs: 0}}
  N2: {type: OneMinus, title: 1-x}
  N3: {type: Constant3Vector, inputs: {X: 0.086535, Y: 0.32897, Z: 1.0}}
  N4: {type: Multiply}
  N5: {type: Material Output, name: M_WeaponUIIcons}
exec: []
data:
  - N1.RGB -> N2.Input
  - N2.Output -> N4.A
  - N3.RGB -> N4.B
  - N4.Output -> N5.Final Color
  - N1.A -> N5.Opacity
```

Create the instances beside the parent. The result and texture mapping are frame verified. The rifle clip shows the same result as the parent. Its serialized override checkbox is `unobserved`. Use the parent default for that instance unless a source asset indicates an explicit identical override.

| Instance | `ICON` binding |
|---|---|
| `MI_RifleClip` | `T_RifleClip` via the parent default |
| `MI_PistolClip` | checked override `T_PistolClip` |
| `MI_RifleBullet` | checked override `T_RifleBulletIcon` |
| `MI_PistolBullet` | checked override `T_PistolBulletIcon` |

### Viewport crosshair

[COURSE_LITERAL] Create `/Game/UI/Widgets/WBP_CrossHair` with parent `UserWidget`. Add root `CanvasPanel_45` and two ordered leaf Borders. Each Border uses `Brush > Draw As = Rounded Box`, `Image = None`, and `Tint > Inherit` unchecked. The Canvas visibility label starts with `Not Hit-Testable (Self O`. The full label is `inferred` as `Not Hit-Testable (Self Only)` from that prefix. All three `Is Variable` boxes shown in Details are clear. Use the middle-center anchor preset for both Canvas slots. This implies Min and Max of (0.5, 0.5) from the selected preset. Both slots use Position (0, 0), Alignment (0.5, 0.5), Size To Content false, and ZOrder 0. Preserve child order so the smaller layer draws above the first.

| Child | Size X/Y | Brush Tint RGBA | Evidence |
|---|---|---|---|
| `Border_64`, outer | 10, 10 | (1, 1, 1, 0.4) | frame_verified |
| `Border`, inner | 5, 5 | (0, 0, 0, 0.3) | frame_verified |

Exact outline/radii, collapsed brush subfields, and the advanced viewport ZOrder pin are `unobserved`. Retain the fresh Rounded Box appearance and default Add to Viewport ZOrder. Check that the two round marks remain concentric in the designer and PIE.

```yaml
graph: BP_LyraCharacter.EventGraph
section: BeginPlayCrosshair
purpose: Add the crosshair after startup layer initialization.
evidence: frame_verified
nodes:
  N1: {type: Link Anim Class Layers, existing: true, inputs: {In Class: ABP_UnArmed}}
  N2: {type: Create WBP Cross Hair Widget, inputs: {Class: WBP_CrossHair}, unconnected: [Owning Player]}
  N3: {type: Add to Viewport}
exec:
  - N1.Then -> N2.Execute
  - N2.Then -> N3.Execute
data:
  - N2.Return Value -> N3.Target
notes:
  - "[HOOK:InitializeIdleLayer] Append to the existing startup chain after the Mesh links its initial Un Armed layer."
```

### Character state and development overlay

[COURSE_LITERAL] Implement the counters on `BP_LyraCharacter`. All six ammo fields are Blueprint Float. Treat values as counts in the course profile.

| Variable | Category | Course default | Meaning |
|---|---|---:|---|
| `PistolClipSize` | Pistol | 5.0 | Loaded count after a successful pistol reload |
| `PistolClipAmount` | Pistol | 2.0 | Spare pistol clips |
| `PistolBulletAmount` | Pistol | 3.0 | Current pistol rounds |
| `RifleClipSize` | Rifle | 10.0 | Loaded count after a successful rifle reload |
| `RifleClipAmount` | Rifle | 2.0 | Spare rifle clips |
| `RifleBulletAmount` | Rifle | 5.0 | Current rifle rounds |
| `ShowDebug` | Debug | true | Boolean gate for the character overlay |

The displayed counter/flag Details show Replication `None`, Instance Editable false, Blueprint Read Only false, Expose on Spawn false, Private false and Expose to Cinematics false. Move `CanFire` into variable category `Gun` beside `EquipedGun`. For any installed feedback modules, set function category `Fire` on their feedback functions, `Gate` for `UpdateGate`, and `Weapon` for `ChangeWeapon`.

For the overlay demonstration, set the visible `${ABP_ASSET}.DebugOptions` flags `ShowLocomotionData`, `ShowGateData`, `DistanceMatching`, `ShowRootYawOffset`, and `ShowJumpData` to false in the class defaults. The five checkboxes are frame verified. Apply this debug preset only when reproducing the optional course demonstration. Core locomotion and debug utilities can run without the ammo overlay.

```yaml
graph: BP_LyraCharacter.DebugPrintEnum
purpose: Print a labeled string with a reusable screen message key.
evidence: frame_verified
nodes:
  N1: {type: Function Entry, name: DebugPrintEnum, outputs: {Key: Name, Value: String}}
  N2: {type: Format Text, inputs: {Format: "{Name} = {Value}"}}
  N3: {type: To String (Text), pure: true}
  N4: {type: Print String, inputs: {Print to Screen: true, Print to Log: true, Duration: 2.0, Text Color: "${DEBUG_ENUM_CYAN}"}}
exec:
  - N1.Then -> N4.Execute
data:
  - N1.Key -> N2.Name
  - N1.Value -> N2.Value
  - N1.Key -> N4.Key
  - N2.Result -> N3.In Text
  - N3.Return Value -> N4.In String
notes:
  - "Copy from ABP_Base and put the character function in Debug. Format Text resolves the typed argument pins."
  - "The cyan swatch is frame_verified. Exact LinearColor channels are unobserved. Preserve the existing copied default and confirm the cyan preview."
```

```yaml
graph: BP_LyraCharacter.DebugPrintFloat
purpose: Refresh a persistent debug line keyed by the counter name.
evidence: frame_verified
nodes:
  N1: {type: Function Entry, name: DebugPrintFloat, outputs: {Name: String, Value: Float, Text Color: LinearColor}}
  N2: {type: Format Text, inputs: {Format: "{Name} = {Value}"}}
  N3: {type: To String (Text), pure: true}
  N4: {type: To Name (String), pure: true}
  N5: {type: Print String, inputs: {Print to Screen: true, Print to Log: true, Duration: 2.0}}
exec:
  - N1.Then -> N5.Execute
data:
  - N1.Name -> N2.Name
  - N1.Value -> N2.Value
  - N2.Result -> N3.In Text
  - N3.Return Value -> N5.In String
  - N1.Name -> N4.In String
  - N4.Return Value -> N5.Key
  - N1.Text Color -> N5.Text Color
notes:
  - "Copy from ABP_Base and put the character function in Debug."
```

```yaml
graph: BP_LyraCharacter.DebugSystem
purpose: Show both weapons' ammunition counts when the development overlay is enabled.
evidence: frame_verified
nodes:
  N1: {type: Function Entry, name: DebugSystem}
  N2: {type: Get Show Debug, variable: ShowDebug, pure: true}
  N3: {type: Branch}
  N4: {type: Get Pistol Clip Amount, variable: PistolClipAmount, pure: true}
  N5: {type: Get Pistol Bullet Amount, variable: PistolBulletAmount, pure: true}
  N6: {type: Get Rifle Clip Amount, variable: RifleClipAmount, pure: true}
  N7: {type: Get Rifle Bullet Amount, variable: RifleBulletAmount, pure: true}
  N8: {type: Debug Print Float, inputs: {Target: self, Name: PistolClipAmount, Text Color: "${DEBUG_PISTOL_GREEN}"}}
  N9: {type: Debug Print Float, inputs: {Target: self, Name: PistolBulletAmount, Text Color: "${DEBUG_PISTOL_GREEN}"}}
  N10: {type: Debug Print Float, inputs: {Target: self, Name: RifleClipAmount, Text Color: "${DEBUG_RIFLE_CLIP_RED}"}}
  N11: {type: Debug Print Float, inputs: {Target: self, Name: RifleBulletAmount, Text Color: "${DEBUG_RIFLE_BULLET_RED}"}}
exec:
  - N1.Then -> N3.Execute
  - N3.True -> N8.Execute
  - N8.Then -> N9.Execute
  - N9.Then -> N10.Execute
  - N10.Then -> N11.Execute
data:
  - N2.Show Debug -> N3.Condition
  - N4.Pistol Clip Amount -> N8.Value
  - N5.Pistol Bullet Amount -> N9.Value
  - N6.Rifle Clip Amount -> N10.Value
  - N7.Rifle Bullet Amount -> N11.Value
notes:
  - "Category Debug. False is unconnected."
  - "Observed swatches are lime green, red, and deeper pink-red. Exact numeric channels are unobserved. Select clearly distinguishable green and red swatches at full alpha for a replacement."
```

```yaml
graph: BP_LyraCharacter.EventGraph
section: TickDebug
purpose: Run existing tick logic before the optional character debug overlay.
evidence: frame_verified
nodes:
  N1: {type: Event Tick, existing: true}
  N2: {type: Sequence}
  N3: {type: Debug System, inputs: {Target: self}}
  N4: {type: Existing Character Tick continuation, existing: true}
exec:
  - N1.Then -> N2.Execute
  - N2.Then 0 -> N4.Execute
  - N2.Then 1 -> N3.Execute
data: []
notes:
  - "Bind N4 to the existing Tick continuation. Move its original incoming exec to Then 0."
```

### Designer layout and brushes

[COURSE_LITERAL] Create the six User Widget assets in `/Game/UI/Widgets` and the interface in `/Game/UI/Interfaces`. Enable `BPI_Widgets` in Class Settings of both full display widgets. The rifle display is a duplicate of the pistol display with separate glyph classes. Use Designer preview mode `Desired`.

| Widget node | Parent and sibling order | Final layout |
|---|---|---|
| `SizeBox_71` | Root | Width Override 400.0 enabled, Height Override 80.0 enabled |
| Overlay | Size Box content | Holds the background first and the content second |
| `Border_165` | Overlay child 0 | Slot Fill horizontally and vertically with padding 0. Border content padding 0 |
| `HorizontalBox_136` | Overlay child 1 | Slot Fill horizontally and vertically with padding 0 |
| `Image_161` | Horizontal Box child 0 | Fill weight 0.2, horizontal Left, vertical Center, padding 0. Image Size 80 x 80. Pistol brush `T_PistolIcon`, rifle brush `T_RifleIcon` |
| `VerticalBox_143` | Horizontal Box child 1 | Fill weight 0.8, horizontal and vertical Fill, padding 0 |
| `WrapBoxBullet` | Vertical Box child 0 | Is Variable enabled, size Fill 0.5, horizontal and vertical Fill. Slot padding L/T/R/B 10/0/30/0 for pistol, 10/2/30/0 for rifle. Inner Slot Padding (2, 0) |
| `Border_332` | Vertical Box child 1 | Auto size, Fill in both axes, content padding (4, 2), slot left inset 10. Draw As Rounded Box, Image None, Tint RGBA (1.0, 1.0, 1.0, 0.183) at displayed precision |
| `WrapBoxClips` | Vertical Box child 2 | Is Variable enabled, size Fill 0.5, horizontal and vertical Fill. Slot padding L/T/R/B 10/0/0/0. Inner Slot Padding (0, 0) |

The brush on `Border_165` uses Image `None`, Draw As `Rounded Box`, Tint RGBA (0.0, 0.0, 0.0, 0.3), Outline RGBA (1.0, 1.0, 1.0, 0.0), Width 1.0, `Half Height Radius`, `Use Brush Transparency` checked. The displayed Corner Radii (0, 0, 0, 1) are inactive under half-height rounding. Brush Color is white and Desired Size Scale is (1, 1). The divider tint is read from the last visible color picker before it closes. Its rounding uses the same rounded-box profile with the divider's thinner Auto slot.

Both wrap boxes use Horizontal orientation, content Horizontal Alignment Left, and `Explicit Wrap Size` unchecked. The disabled Wrap Size field reads 500.0. The available slot width controls wrapping. Both wrap boxes start empty. `frame_verified` for settings read in their selected Details panels. The divider and clip left insets inherit the 10-unit edit to all three selected Vertical Box children. This follows the visible multiselection and the resulting aligned left edges.

| Leaf User Widget | Root | Brush resource | Image Size X, Y |
|---|---|---|---|
| `WBP_PistolBullet` | `Image_71` | `MI_PistolBullet` | 3.333333, 16.416666 |
| `WBP_PistolClip` | `Image_71` | `MI_PistolClip` | 32.0, 32.0 |
| `WBP_RifleBullet` | `Image_71` | `MI_RifleBullet` | 3.333333, 16.416666 |
| `WBP_RifleClip` | `Image_71` | `MI_RifleClip` | 32.0, 32.0 |

Use Draw As `Image`, Tiling `No Tile`, white tint, white Color and Opacity, and Visible for the leaf Image. `frame_verified`. The pistol bullet derives its brush size from the imported 40 x 197 texture divided by 12 in both axes. The rifle leaf widgets retain the copied brush dimensions. Use each icon material's existing `ICON` and opacity bindings defined above.

### Rebuild wrap-box children on message

[COURSE_LITERAL] Implement each interface event in each full display's Event Graph. The generated class suffix on the Create Widget node is implicit in the asset name below. `Pre Construct`, `Construct`, and `Tick` have no ammo execution edges. The loop index and `Add Child to Wrap Box.Return Value` are unused. Pass the matching gameplay count through `Truncate` toward zero. For Loop includes its upper endpoint. An amount below 1 after truncation results in only the clear. The gameplay counters supply small integer-valued floats. There is no fixed preview count or runtime clamp in the final chain.

```yaml
graph: WBP_PistolUI.EventGraph
section: UpdateBulletAmount
purpose: Replace the pistol bullet glyph row.
evidence: frame_verified
nodes:
  N1: {type: Event Update Bullet Amount, interface: BPI_Widgets, outputs: {Amount: Float}}
  N2: {type: Get Wrap Box Bullet, variable: WrapBoxBullet, pure: true}
  N3: {type: Clear Children, target_class: Panel Widget}
  N4: {type: Truncate, pure: true}
  N5: {type: For Loop, inputs: {First Index: 1}}
  N6: {type: Create WBP Pistol Bullet Widget, inputs: {Class: WBP_PistolBullet, Owning Player: null}}
  N7: {type: Add Child to Wrap Box}
exec:
  - N1.Then -> N3.Execute
  - N3.Then -> N5.Execute
  - N5.Loop Body -> N6.Execute
  - N6.Then -> N7.Execute
data:
  - N2.Wrap Box Bullet -> N3.Target
  - N1.Amount -> N4.A
  - N4.Return Value -> N5.Last Index
  - N2.Wrap Box Bullet -> N7.Target
  - N6.Return Value -> N7.Content
```

```yaml
graph: WBP_PistolUI.EventGraph
section: UpdateClipsAmount
purpose: Replace the pistol clips glyph row.
evidence: frame_verified
nodes:
  N1: {type: Event Update Clips Amount, interface: BPI_Widgets, outputs: {Amount: Float}}
  N2: {type: Get Wrap Box Clips, variable: WrapBoxClips, pure: true}
  N3: {type: Clear Children, target_class: Panel Widget}
  N4: {type: Truncate, pure: true}
  N5: {type: For Loop, inputs: {First Index: 1}}
  N6: {type: Create WBP Pistol Clip Widget, inputs: {Class: WBP_PistolClip, Owning Player: null}}
  N7: {type: Add Child to Wrap Box}
exec:
  - N1.Then -> N3.Execute
  - N3.Then -> N5.Execute
  - N5.Loop Body -> N6.Execute
  - N6.Then -> N7.Execute
data:
  - N2.Wrap Box Clips -> N3.Target
  - N1.Amount -> N4.A
  - N4.Return Value -> N5.Last Index
  - N2.Wrap Box Clips -> N7.Target
  - N6.Return Value -> N7.Content
```

```yaml
graph: WBP_RifleUI.EventGraph
section: UpdateBulletAmount
purpose: Replace the rifle bullet glyph row.
evidence: frame_verified
nodes:
  N1: {type: Event Update Bullet Amount, interface: BPI_Widgets, outputs: {Amount: Float}}
  N2: {type: Get Wrap Box Bullet, variable: WrapBoxBullet, pure: true}
  N3: {type: Clear Children, target_class: Panel Widget}
  N4: {type: Truncate, pure: true}
  N5: {type: For Loop, inputs: {First Index: 1}}
  N6: {type: Create WBP Rifle Bullet Widget, inputs: {Class: WBP_RifleBullet, Owning Player: null}}
  N7: {type: Add Child to Wrap Box}
exec:
  - N1.Then -> N3.Execute
  - N3.Then -> N5.Execute
  - N5.Loop Body -> N6.Execute
  - N6.Then -> N7.Execute
data:
  - N2.Wrap Box Bullet -> N3.Target
  - N1.Amount -> N4.A
  - N4.Return Value -> N5.Last Index
  - N2.Wrap Box Bullet -> N7.Target
  - N6.Return Value -> N7.Content
```

```yaml
graph: WBP_RifleUI.EventGraph
section: UpdateClipsAmount
purpose: Replace the rifle clips glyph row.
evidence: frame_verified
nodes:
  N1: {type: Event Update Clips Amount, interface: BPI_Widgets, outputs: {Amount: Float}}
  N2: {type: Get Wrap Box Clips, variable: WrapBoxClips, pure: true}
  N3: {type: Clear Children, target_class: Panel Widget}
  N4: {type: Truncate, pure: true}
  N5: {type: For Loop, inputs: {First Index: 1}}
  N6: {type: Create WBP Rifle Clip Widget, inputs: {Class: WBP_RifleClip, Owning Player: null}}
  N7: {type: Add Child to Wrap Box}
exec:
  - N1.Then -> N3.Execute
  - N3.Then -> N5.Execute
  - N5.Loop Body -> N6.Execute
  - N6.Then -> N7.Execute
data:
  - N2.Wrap Box Clips -> N3.Target
  - N1.Amount -> N4.A
  - N4.Return Value -> N5.Last Index
  - N2.Wrap Box Clips -> N7.Target
  - N6.Return Value -> N7.Content
```

### Attach the panels

[COURSE_LITERAL] Add a `Widget` Skeleton Socket to the `Root` bone on each course prop skeleton. Resolve those names through the weapon profile. Use the Skeleton Tree display name `Widget`, confirmed as the Blueprint component's Parent Socket. The Skeleton Editor's text field shows `RootSocket` after the inline rename while its tree and the component picker show `Widget`.

| Skeleton | Relative Location X/Y/Z in cm, visible precision | Relative Rotation X/Y/Z in degrees | Relative Scale | Force Always Animated |
|---|---|---|---|---|
| `SK_Pistol_Skeleton` | (0.0, 76.25903, 20.55180) | (0.0, 0.0, -180.0) | (1.0, 1.0, 1.0) | true |
| `SK_Rifle_Skeleton` | (0.0, 68.90584, 20.765137) | (0.0, 0.0, 0.0) | (1.0, 1.0, 1.0) | true |

Socket location values use the last legible editor values. Any trailing digits past the field edge are `unobserved`. For a replacement skeleton match the original in PIE with the aimed pose and camera. Shift the socket in the prop root's local plane to place the capsule slightly above and to screen right of the held weapon and out of the crosshair. Tune in the socket rather than applying a second relative offset on the component.

| Component | Parent component | Parent Socket | Widget Class |
|---|---|---|---|
| `PistolWidget` | `Pistol` | `Widget` | `WBP_PistolUI` |
| `RifleWidget` | `Rifle` | `Widget` | `WBP_RifleUI` |

Both are Widget Components. Set Space `Screen`, Draw Size (400, 80), Pivot (0.5, 0.5), Draw at Desired Size false, Manually Redraw false, Redraw Time 0.0, and relative translation and rotation zero with scale (1, 1, 1). Keep the Widget Component's default pass-through material. Editable when Inherited is checked. Screen-space presentation tracks the projected weapon socket and stays visible over scene geometry when the component is shown. Gameplay changes component visibility through the Scene Component `Set Visibility` node. Count messages target the widget returned by `Get Widget`.

### Character startup

[COURSE_LITERAL] Extend the existing BeginPlay chain on the outgoing exec of the crosshair's `Add to Viewport`. For each weapon, send the bullet message, send the clips message, then hide that component. The graph below combines same-component pure getters as fan-out references. It represents the existing startup chain's tail.

```yaml
graph: BP_LyraCharacter.EventGraph
section: BeginPlayAmmoWidgets
purpose: Populate both weapon panels once and start with both hidden.
evidence: frame_verified
nodes:
  N1: {type: Add to Viewport, existing: true}
  N2: {type: Get Pistol Widget, variable: PistolWidget, pure: true}
  N3: {type: Get Widget, target_class: Widget Component, pure: true}
  N4: {type: Get Pistol Bullet Amount, variable: PistolBulletAmount, existing: true, pure: true}
  N5: {type: Get Pistol Clip Amount, variable: PistolClipAmount, existing: true, pure: true}
  N6: {type: Update Bullet Amount, call: interface_message, interface: BPI_Widgets}
  N7: {type: Update Clips Amount, call: interface_message, interface: BPI_Widgets}
  N8: {type: Set Visibility, target_class: Scene Component, inputs: {New Visibility: false, Propagate to Children: false}}
  N9: {type: Get Rifle Widget, variable: RifleWidget, pure: true}
  N10: {type: Get Widget, target_class: Widget Component, pure: true}
  N11: {type: Get Rifle Bullet Amount, variable: RifleBulletAmount, existing: true, pure: true}
  N12: {type: Get Rifle Clip Amount, variable: RifleClipAmount, existing: true, pure: true}
  N13: {type: Update Bullet Amount, call: interface_message, interface: BPI_Widgets}
  N14: {type: Update Clips Amount, call: interface_message, interface: BPI_Widgets}
  N15: {type: Set Visibility, target_class: Scene Component, inputs: {New Visibility: false, Propagate to Children: false}}
exec:
  - N1.Then -> N6.Execute
  - N6.Then -> N7.Execute
  - N7.Then -> N8.Execute
  - N8.Then -> N13.Execute
  - N13.Then -> N14.Execute
  - N14.Then -> N15.Execute
data:
  - N2.Pistol Widget -> N3.Target
  - N3.Return Value -> N6.Target
  - N3.Return Value -> N7.Target
  - N4.Pistol Bullet Amount -> N6.Amount
  - N5.Pistol Clip Amount -> N7.Amount
  - N2.Pistol Widget -> N8.Target
  - N9.Rifle Widget -> N10.Target
  - N10.Return Value -> N13.Target
  - N10.Return Value -> N14.Target
  - N11.Rifle Bullet Amount -> N13.Amount
  - N12.Rifle Clip Amount -> N14.Amount
  - N9.Rifle Widget -> N15.Target
```

### Spend ammo before accepted fire playback

Place the two impure managers in categories Pistol and Rifle. At [HOOK:BeforeWeaponFireCooldown], the matching manager spends one round when its loaded count is positive and publishes the updated count before returning Have Bullet true. On empty, it requests the corresponding reload, closes CanFire, and returns false without reaching the timer or playback. The last available round still produces an accepted shot.

```yaml
graph: BP_LyraCharacter.PistolBulletManager
section: AmmoDisplayAndEmptyReload
purpose: Publish the post-spend pistol count and block repeated empty-ammo attempts.
evidence: frame_verified
nodes:
  N1: {type: Function Entry, name: PistolBulletManager}
  N2: {type: Get Pistol Bullet Amount, variable: PistolBulletAmount, pure: true, existing: true}
  N3: {type: Greater (Float), inputs: {B: 0.0}, pure: true, existing: true}
  N4: {type: Branch, existing: true}
  N5: {type: Subtract (Float), inputs: {B: 1.0}, pure: true, existing: true}
  N6: {type: Set Pistol Bullet Amount, variable: PistolBulletAmount, existing: true}
  N7: {type: Get Pistol Widget, variable: PistolWidget, pure: true}
  N8: {type: Get Widget, target_class: Widget Component, pure: true}
  N9: {type: Update Bullet Amount, call: interface_message, interface: BPI_Widgets}
  N10: {type: Return Node, existing: true, inputs: {Have Bullet: true}}
  N11: {type: Pistol Reload, existing: true, inputs: {Target: self}}
  N12: {type: Set Can Fire, variable: CanFire, inputs: {Can Fire: false}}
  N13: {type: Return Node, existing: true, inputs: {Have Bullet: false}}
exec:
  - N1.Then -> N4.Execute
  - N4.True -> N6.Execute
  - N6.Then -> N9.Execute
  - N9.Then -> N10.Execute
  - N4.False -> N11.Execute
  - N11.Then -> N12.Execute
  - N12.Then -> N13.Execute
data:
  - N2.Pistol Bullet Amount -> N3.A
  - N3.Return Value -> N4.Condition
  - N2.Pistol Bullet Amount -> N5.A
  - N5.Return Value -> N6.Pistol Bullet Amount
  - N6.Pistol Bullet Amount -> N9.Amount
  - N7.Pistol Widget -> N8.Target
  - N8.Return Value -> N9.Target
```

```yaml
graph: BP_LyraCharacter.RifleBulletManager
section: AmmoDisplayAndEmptyReload
purpose: Publish the post-spend rifle count and block repeated empty-ammo attempts.
evidence: frame_verified
nodes:
  N1: {type: Function Entry, name: RifleBulletManager}
  N2: {type: Get Rifle Bullet Amount, variable: RifleBulletAmount, pure: true, existing: true}
  N3: {type: Greater (Float), inputs: {B: 0.0}, pure: true, existing: true}
  N4: {type: Branch, existing: true}
  N5: {type: Subtract (Float), inputs: {B: 1.0}, pure: true, existing: true}
  N6: {type: Set Rifle Bullet Amount, variable: RifleBulletAmount, existing: true}
  N7: {type: Get Rifle Widget, variable: RifleWidget, pure: true}
  N8: {type: Get Widget, target_class: Widget Component, pure: true}
  N9: {type: Update Bullet Amount, call: interface_message, interface: BPI_Widgets}
  N10: {type: Return Node, existing: true, inputs: {Have Bullet: true}}
  N11: {type: Rifle Reload, existing: true, inputs: {Target: self}}
  N12: {type: Set Can Fire, variable: CanFire, inputs: {Can Fire: false}}
  N13: {type: Return Node, existing: true, inputs: {Have Bullet: false}}
exec:
  - N1.Then -> N4.Execute
  - N4.True -> N6.Execute
  - N6.Then -> N9.Execute
  - N9.Then -> N10.Execute
  - N4.False -> N11.Execute
  - N11.Then -> N12.Execute
  - N12.Then -> N13.Execute
data:
  - N2.Rifle Bullet Amount -> N3.A
  - N3.Return Value -> N4.Condition
  - N2.Rifle Bullet Amount -> N5.A
  - N5.Return Value -> N6.Rifle Bullet Amount
  - N6.Rifle Bullet Amount -> N9.Amount
  - N7.Rifle Widget -> N8.Target
  - N8.Return Value -> N9.Target
```

```yaml
graph: BP_LyraCharacter.EventGraph
section: FireAmmoGate
purpose: Run the current weapon's existing firing continuation only for an accepted ammunition spend.
evidence: frame_verified
nodes:
  N1: {type: Switch on E_Gate, existing: true}
  N14: {type: Set Timer by Event, existing: true, inputs: {Time: 0.5, Looping: false}}
  N15: {type: Set Timer by Event, existing: true, inputs: {Time: 0.2, Looping: false}}
  N2: {type: Get Equiped Gun, variable: EquipedGun, existing: true}
  N3: {type: Switch on E_Guns, existing: true}
  N4: {type: Get Can Fire, variable: CanFire, existing: true}
  N5: {type: Branch, existing: true}
  N6: {type: Pistol Bullet Manager, inputs: {Target: self}}
  N7: {type: Branch}
  N8: {type: Set Can Fire, variable: CanFire, existing: true, inputs: {Can Fire: false}}
  N9: {type: Get Can Fire, variable: CanFire, existing: true}
  N10: {type: Branch, existing: true}
  N11: {type: Rifle Bullet Manager, inputs: {Target: self}}
  N12: {type: Branch}
  N13: {type: Set Can Fire, variable: CanFire, existing: true, inputs: {Can Fire: false}}
exec:
  - N1.Walking -> N3.Execute
  - N1.Crouching -> N3.Execute
  - N3.Pistol -> N5.Execute
  - N5.True -> N6.Execute
  - N6.Then -> N7.Execute
  - N7.True -> N8.Execute
  - N8.Then -> N14.Execute
  - N3.Rifle -> N10.Execute
  - N10.True -> N11.Execute
  - N11.Then -> N12.Execute
  - N12.True -> N13.Execute
  - N13.Then -> N15.Execute
data:
  - N2.Equiped Gun -> N3.Selection
  - N4.Can Fire -> N5.Condition
  - N6.Have Bullet -> N7.Condition
  - N9.Can Fire -> N10.Condition
  - N11.Have Bullet -> N12.Condition
notes:
  - "[HOOK:WeaponFireInputEligible] Retain the existing trigger and gait filter upstream of Switch on E_Guns. Insert only the two manager and Have Bullet branch pairs."
  - "The Un Armed case and all four False pins in the displayed patch are unconnected."
  - "[HOOK:WeaponFireCooldown] Preserve the existing Set Timer by Event on PistolCanFire, Time 0.5, Looping false, and the following montage/prop/effect chain."
  - "[HOOK:WeaponFireCooldown] Preserve the existing Set Timer by Event on RifleCanFire, Time 0.2, Looping false, and the following montage/prop/effect chain."
  - "The existing timer delegates set the same shared CanFire back to true."
```

### Route manual and automatic reload

Use one shared spare-clip check and Montage call per weapon. IA_Reload.Started selects the matching check via EquipedGun. The matching automatic event joins at the same Branch. On a false check the reload event terminates.

```yaml
graph: BP_LyraCharacter.EventGraph
section: ReloadEntry
purpose: Route manual reload and empty-ammo events to the same per-weapon clip checks.
evidence: frame_verified
nodes:
  N1: {type: EnhancedInputAction IA_Reload, existing: true}
  N2: {type: Get Equiped Gun, variable: EquipedGun, existing: true}
  N3: {type: Switch on E_Guns, existing: true}
  N4: {type: Custom Event, name: PistolReload}
  N5: {type: Get Pistol Clip Amount, variable: PistolClipAmount, pure: true}
  N6: {type: Greater (Float), pure: true, inputs: {B: 0.0}}
  N7: {type: Branch}
  N17: {type: Custom Event, name: RifleReload}
  N18: {type: Get Rifle Clip Amount, variable: RifleClipAmount, pure: true}
  N19: {type: Greater (Float), pure: true, inputs: {B: 0.0}}
  N20: {type: Branch}
exec:
  - N1.Started -> N3.Execute
  - N3.Pistol -> N7.Execute
  - N4.Then -> N7.Execute
  - N3.Rifle -> N20.Execute
  - N17.Then -> N20.Execute
data:
  - N2.Equiped Gun -> N3.Selection
  - N5.Pistol Clip Amount -> N6.A
  - N6.Return Value -> N7.Condition
  - N18.Rifle Clip Amount -> N19.A
  - N19.Return Value -> N20.Condition
notes:
  - "Only the shown input and clip-check routing is applied here. Resolve N7 and N20 to the corresponding spare-clip Branch in each reload flow below."
```

Rewire the existing successful spare-clip branch for each weapon. Both the manual `IA_Reload` route and the corresponding automatic reload event already join at this branch. On the true path, hide the panel and start the matching Montage and prop sequence. On Completed, commit both counts, publish the new state, reopen CanFire and evaluate aim for that panel. Use the assets and playback pins from OPT02. When OPT03 is enabled, retain its reload Montage cues. Only On Completed commits counters in the course graph.

```yaml
graph: BP_LyraCharacter.EventGraph
section: PistolReloadWidget
purpose: Hide the pistol panel during reload and publish committed counts on completion.
evidence: frame_verified
nodes:
  N1: {type: Branch, existing: true, role: spare clip count greater than zero}
  N2: {type: Get Pistol Widget, variable: PistolWidget, pure: true}
  N3: {type: Set Visibility, target_class: Scene Component, inputs: {New Visibility: false, Propagate to Children: false}}
  N4: {type: Get Mesh, existing: true}
  N5: {type: Play Montage, existing: true, inputs: {Montage to Play: AM_MM_Pistol_Reload, Play Rate: 1.0, Starting Position: 0.0, Starting Section: None}}
  N6: {type: Get Pistol, existing: true}
  N7: {type: Play Animation, existing: true, inputs: {New Anim to Play: Weap_Pistol_Reload, Looping: false}}
  N8: {type: Get Pistol Clip Amount, variable: PistolClipAmount, pure: true, existing: true}
  N9: {type: Subtract (Float), pure: true, existing: true, inputs: {B: 1.0}}
  N10: {type: Set Pistol Clip Amount, variable: PistolClipAmount, existing: true}
  N11: {type: Get Pistol Clip Size, variable: PistolClipSize, pure: true, existing: true}
  N12: {type: Set Pistol Bullet Amount, variable: PistolBulletAmount, existing: true}
  N13: {type: Get Widget, target_class: Widget Component, pure: true}
  N14: {type: Update Bullet Amount, call: interface_message, interface: BPI_Widgets}
  N15: {type: Update Clips Amount, call: interface_message, interface: BPI_Widgets}
  N16: {type: Set Can Fire, variable: CanFire, inputs: {Can Fire: true}}
  N17: {type: Get Is Aiming, variable: IsAiming, pure: true}
  N18: {type: Branch}
  N19: {type: Set Visibility, target_class: Scene Component, inputs: {New Visibility: true, Propagate to Children: false}}
  N20: {type: Set Visibility, target_class: Scene Component, inputs: {New Visibility: false, Propagate to Children: false}}
  N21: {type: Get Pistol Bullet Amount, variable: PistolBulletAmount, pure: true, existing: true}
exec:
  - N1.True -> N3.Execute
  - N3.Then -> N5.Execute
  - N5.Then -> N7.Execute
  - N5.On Completed -> N10.Execute
  - N10.Then -> N12.Execute
  - N12.Then -> N14.Execute
  - N14.Then -> N15.Execute
  - N15.Then -> N16.Execute
  - N16.Then -> N18.Execute
  - N18.True -> N19.Execute
  - N18.False -> N20.Execute
data:
  - N2.Pistol Widget -> N3.Target
  - N4.Mesh -> N5.In Skeletal Mesh Component
  - N6.Pistol -> N7.Target
  - N8.Pistol Clip Amount -> N9.A
  - N9.Return Value -> N10.Pistol Clip Amount
  - N11.Pistol Clip Size -> N12.Pistol Bullet Amount
  - N2.Pistol Widget -> N13.Target
  - N13.Return Value -> N14.Target
  - N13.Return Value -> N15.Target
  - N21.Pistol Bullet Amount -> N14.Amount
  - N8.Pistol Clip Amount -> N15.Amount
  - N17.Is Aiming -> N18.Condition
  - N2.Pistol Widget -> N19.Target
  - N2.Pistol Widget -> N20.Target
notes:
  - "Keep the existing input and Condition wire on N1. Its False pin is open."
  - "[HOOK:WeaponReloadCommitted] Read stored gameplay counts after both setters. Reuse the same pure widget result for both message targets."
```

```yaml
graph: BP_LyraCharacter.EventGraph
section: RifleReloadWidget
purpose: Hide the rifle panel during reload and publish committed counts on completion.
evidence: frame_verified
nodes:
  N1: {type: Branch, existing: true, role: spare clip count greater than zero}
  N2: {type: Get Rifle Widget, variable: RifleWidget, pure: true}
  N3: {type: Set Visibility, target_class: Scene Component, inputs: {New Visibility: false, Propagate to Children: false}}
  N4: {type: Get Mesh, existing: true}
  N5: {type: Play Montage, existing: true, inputs: {Montage to Play: AM_MM_Rifle_Reload, Play Rate: 1.0, Starting Position: 0.0, Starting Section: None}}
  N6: {type: Get Rifle, existing: true}
  N7: {type: Play Animation, existing: true, inputs: {New Anim to Play: Weap_Rifle_Reload, Looping: false}}
  N8: {type: Get Rifle Clip Amount, variable: RifleClipAmount, pure: true, existing: true}
  N9: {type: Subtract (Float), pure: true, existing: true, inputs: {B: 1.0}}
  N10: {type: Set Rifle Clip Amount, variable: RifleClipAmount, existing: true}
  N11: {type: Get Rifle Clip Size, variable: RifleClipSize, pure: true, existing: true}
  N12: {type: Set Rifle Bullet Amount, variable: RifleBulletAmount, existing: true}
  N13: {type: Get Widget, target_class: Widget Component, pure: true}
  N14: {type: Update Bullet Amount, call: interface_message, interface: BPI_Widgets}
  N15: {type: Update Clips Amount, call: interface_message, interface: BPI_Widgets}
  N16: {type: Set Can Fire, variable: CanFire, inputs: {Can Fire: true}}
  N17: {type: Get Is Aiming, variable: IsAiming, pure: true}
  N18: {type: Branch}
  N19: {type: Set Visibility, target_class: Scene Component, inputs: {New Visibility: true, Propagate to Children: false}}
  N20: {type: Set Visibility, target_class: Scene Component, inputs: {New Visibility: false, Propagate to Children: false}}
  N21: {type: Get Rifle Bullet Amount, variable: RifleBulletAmount, pure: true, existing: true}
exec:
  - N1.True -> N3.Execute
  - N3.Then -> N5.Execute
  - N5.Then -> N7.Execute
  - N5.On Completed -> N10.Execute
  - N10.Then -> N12.Execute
  - N12.Then -> N14.Execute
  - N14.Then -> N15.Execute
  - N15.Then -> N16.Execute
  - N16.Then -> N18.Execute
  - N18.True -> N19.Execute
  - N18.False -> N20.Execute
data:
  - N2.Rifle Widget -> N3.Target
  - N4.Mesh -> N5.In Skeletal Mesh Component
  - N6.Rifle -> N7.Target
  - N8.Rifle Clip Amount -> N9.A
  - N9.Return Value -> N10.Rifle Clip Amount
  - N11.Rifle Clip Size -> N12.Rifle Bullet Amount
  - N2.Rifle Widget -> N13.Target
  - N13.Return Value -> N14.Target
  - N13.Return Value -> N15.Target
  - N21.Rifle Bullet Amount -> N14.Amount
  - N8.Rifle Clip Amount -> N15.Amount
  - N17.Is Aiming -> N18.Condition
  - N2.Rifle Widget -> N19.Target
  - N2.Rifle Widget -> N20.Target
notes:
  - "Keep the existing input and Condition wire on N1. Its False pin is open."
  - "[HOOK:WeaponReloadCommitted] Read stored gameplay counts after both setters. Reuse the same pure widget result for both message targets."
```

### Aim and equipment visibility

[COURSE_LITERAL] Add `IsAiming` as a Blueprint Boolean with default false in `BP_LyraCharacter`, category Default, replication None, Instance Editable and Expose on Spawn unchecked. Add public impure parameterless function `ProccessWidget` with no outputs. The title in graph nodes is `Proccess Widget`.

```yaml
graph: BP_LyraCharacter.EventGraph
section: Aim
purpose: Record aim intent and refresh visibility on the existing timeline's Finished output.
evidence: frame_verified
nodes:
  N1: {type: Update Gate, existing: true, role: aim-entry predecessor 1}
  N2: {type: Update Gate, existing: true, role: aim-entry predecessor 2}
  N3: {type: Update Gate, existing: true, role: aim-exit predecessor 1}
  N4: {type: Update Gate, existing: true, role: aim-exit predecessor 2}
  N5: {type: Set Is Aiming, variable: IsAiming, inputs: {Is Aiming: true}}
  N6: {type: Set Is Aiming, variable: IsAiming, inputs: {Is Aiming: false}}
  N7: {type: Timeline, name: Aim, existing: true, outputs: [Update, Finished, Direction, Aim Alpha]}
  N8: {type: Lerp, existing: true, inputs: {A: 500.0, B: 400.0}, pure: true}
  N9: {type: Get Spring Arm, existing: true, pure: true}
  N10: {type: Set Target Arm Length, existing: true}
  N11: {type: Proccess Widget, inputs: {Target: self}}
exec:
  - N1.Then -> N5.Execute
  - N2.Then -> N5.Execute
  - N3.Then -> N6.Execute
  - N4.Then -> N6.Execute
  - N5.Then -> N7.Play
  - N6.Then -> N7.Reverse
  - N7.Update -> N10.Execute
  - N7.Finished -> N11.Execute
data:
  - N7.Aim Alpha -> N8.Alpha
  - N8.Return Value -> N10.Target Arm Length
  - N9.Spring Arm -> N10.Target
notes:
  - "Find the existing exec edges into Aim.Play and Aim.Reverse and insert the corresponding Set Is Aiming on each group. Preserve the input action, gate values and timeline asset configured upstream."
```

```yaml
graph: BP_LyraCharacter.ProccessWidget
section: ApplySelectedVisibility
purpose: Set the component visibility for the current weapon.
evidence: frame_verified
nodes:
  N1: {type: Function Entry, name: ProccessWidget}
  N2: {type: Get Equiped Gun, variable: EquipedGun, existing: true, pure: true}
  N3: {type: Switch on E_Guns}
  N4: {type: Get Is Aiming, variable: IsAiming, pure: true}
  N5: {type: Branch}
  N6: {type: Get Pistol Widget, variable: PistolWidget, pure: true}
  N7: {type: Set Visibility, target_class: Scene Component, inputs: {New Visibility: true, Propagate to Children: false}}
  N8: {type: Set Visibility, target_class: Scene Component, inputs: {New Visibility: false, Propagate to Children: false}}
  N9: {type: Branch}
  N10: {type: Get Rifle Widget, variable: RifleWidget, pure: true}
  N11: {type: Set Visibility, target_class: Scene Component, inputs: {New Visibility: true, Propagate to Children: false}}
  N12: {type: Set Visibility, target_class: Scene Component, inputs: {New Visibility: false, Propagate to Children: false}}
exec:
  - N1.Then -> N3.Execute
  - N3.Pistol -> N5.Execute
  - N3.Rifle -> N9.Execute
  - N5.True -> N7.Execute
  - N5.False -> N8.Execute
  - N9.True -> N11.Execute
  - N9.False -> N12.Execute
data:
  - N2.Equiped Gun -> N3.Selection
  - N4.Is Aiming -> N5.Condition
  - N4.Is Aiming -> N9.Condition
  - N6.Pistol Widget -> N7.Target
  - N6.Pistol Widget -> N8.Target
  - N10.Rifle Widget -> N11.Target
  - N10.Rifle Widget -> N12.Target
notes:
  - "Un Armed is open. The switch continuation below clears both widget visibilities first, including when switching to Un Armed."
```

```yaml
graph: BP_LyraCharacter.EventGraph
section: AfterChangeWeapon
purpose: Clear stale UI and recompute visibility while aim is still held.
evidence: inferred
nodes:
  N6: {type: Update Gate, existing: true}
  N7: {type: Set Can Fire, inputs: {Can Fire: true}}
  N8: {type: Set Visibility, target_class: Scene Component, inputs: {New Visibility: false, Propagate to Children: false}}
  N9: {type: Get Current Gate, existing: true, pure: true}
  N1: {type: Change Weapon, existing: true, inputs: {Target: self}}
  N2: {type: Get Rifle Widget, variable: RifleWidget, pure: true}
  N3: {type: Get Pistol Widget, variable: PistolWidget, pure: true}
  N4: {type: Set Visibility, target_class: Scene Component, inputs: {New Visibility: false, Propagate to Children: false}}
  N5: {type: Proccess Widget, inputs: {Target: self}}
exec:
  - N6.Then -> N7.Execute
  - N7.Then -> N1.Execute
  - N1.Then -> N4.Execute
  - N4.Then -> N8.Execute
  - N8.Then -> N5.Execute
data:
  - N2.Rifle Widget -> N4.Target
  - N3.Pistol Widget -> N8.Target
  - N9.Current Gate -> N6.Gate
notes:
  - "[HOOK:AfterPoseProfileChanged] Reuse the one Update Gate following the merged layer-selection paths. Wire its outgoing exec to N7."
  - "[HOOK:AfterWeaponAttachmentChanged] Two explicit visibility calls reproduce episode 268's multi-target node. The shared gate reset from episode 330 precedes the existing Change Weapon call."
```

### Ownership and callback behavior

The course host owns both count triples, the accepted-spend result and the successful completion writes. The widgets consume counts through BPI_Widgets and own only display. A component adapter can receive the current weapon, aim intent and prop references and expose the same spend/reload operations with the weapon captured at reload start. The course visibility update and shared CanFire reset are authoritative on switch. The course evidence leaves interrupted reload, overlapping aim/reload callbacks, and reload resumption after an external ammo pickup unobserved. In a composed host that supports these cases, use its cancellation signal and current weapon to suppress stale completion visibility, and verify recovery through the supplied adapter. Keep core movement and profile arbitration with CORE.

## VERIFY

- [A] Read back the six imported textures, the translucent UI parent, UV channel 0, `ICON` default, the RGB tint and alpha connections, and all four effective instance mappings.
- [A] Verify both rounded Canvas slots, exact alpha values and widget creation after the initial linked layer. [M] Resize the viewport and compare light and dark surfaces. The mark remains a concentric, centered dot.
- [A] Read back both sets of Float defaults and linked debug labels. [M] Toggle `ShowDebug` and observe the four keyed lines when enabled. Existing screen lines expire after 2 seconds.
- [M] Fire three pistol shots and confirm loaded rounds reach zero while the two spare clips remain. Press R and wait for the montage. Expect one spare and five rounds. Repeat with an empty fire attempt. Confirm the request reloads if a spare exists and the attempt itself produces no shot.
- [M] Start from rifle defaults and reload with R. Expect one spare and ten rounds on completion. Empty the loaded count and attempt fire again. Expect the second clip to refill the rifle and confirm the pistol counters retain their values. With both counts zero, subsequent requests produce neither a reload continuation nor a firing continuation.
- [A] Confirm the switch calls `Update Gate`, writes `CanFire = true`, then calls `Change Weapon`. [M] Reproduce the late-course empty-pistol switch with rifle rounds available and confirm the rifle can fire. Confirm that both panels hide before ProccessWidget runs.
- [A] Check all six widget assets, both interface signatures, both wrap-box variables in each panel, brush entries and 400 x 80 dimensions. Send 0, 1.6 and 3 through each interface event and read back 0, 1 and 3 children in the matching wrap box after each call.
- [A] Read back both Weapon Skeletal Mesh Component attachments, both `Widget` sockets and their Root bindings, and both Screen Widget Components. Confirm the event and graph links at startup, spend, successful reload and switch.
- [M] Start with both panels hidden. Aim with each equipped weapon. Compare the top and bottom icon rows to the respective loaded-round and spare-clip variables. Spend one round and confirm one icon goes away. Release aim and confirm the panel hides when the reverse timeline finishes.
- [M] Reload manually while aiming. Confirm the panel hides during the montage and returns after the counts commit. Reload without aiming and confirm it stays hidden. Hold the fire input through the empty-magazine event with a spare clip. Confirm the automatic reload completes and later shots consume the refilled count.
- [M] Hold aim continuously while switching Un Armed to Pistol, Pistol to Rifle, and Rifle to Un Armed. Confirm only the selected weapon's panel is visible and no panel remains in Un Armed.
- [M] Equip the rifle while holding aim after an empty pistol has closed CanFire. Verify the pistol panel clears, only the rifle panel appears, and one accepted shot decrements only the rifle rounds.
