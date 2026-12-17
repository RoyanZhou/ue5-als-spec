# 资产准备清单

在[资产清单](../ai/assets.json)中查找来源和替换条件。
按[模块清单](../ai/manifest.json)选择角色档案和预设。

## 角色档案

- 用第三人称模板的 `SKM_Manny_Simple` 建立默认档案。
- 从 `3 - 02.Characters.zip` 准备课程档案的黄色 Manny。
- 从网格读取实际骨架引用。
- 让主动画蓝图和链接层使用同一骨架。
- 核对根骨和骨盆的层级。
- 核对脊柱顺序和左右脚的映射。
- 为武器扩展核对双手骨和手部 IK 轨道。

## 核心动作

- 准备待机动作包 `9 - 08.Idle.zip`。
- 准备循环动作包 `26 - 25.Cycle.zip`。
- 准备倾斜动作包 `62 - 61.LeanAnimations.zip`。
- 准备停止动作包 `67 - 66.StopAnimations.zip`。
- 准备起步动作包 `81 - 80.StartAnimations.zip`。
- 准备折返动作包 `92 - 91.PivotAnimations.zip`。
- 准备原地转身动作包 `107 - 106.TurnInPlace.zip`。
- 准备蹲伏动作包 `133 - 132.CrouchAnimations.zip`。
- 准备跳跃动作包 `153 - 152.JumpAnimations.zip`。
- 准备瞄准偏移包 `183 - 182.AimOffset.zip`。
- 使用默认档案时按协议从模板匹配或制作替代动作。
- 按选定骨架导入或重定向动作。
- 核对循环动作的朝向和脚步相位。
- 用替代动作的根骨轨迹生成 `Distance` 曲线。
- 核对原地转身的根骨旋转曲线。
- 核对左右脚同步标记。
- 核对恢复和瞄准动作的叠加基准。

## 武器与表现扩展

- 用 `191 - 190.WeaponsSkeletalMesh.zip` 准备武器模型。
- 用 `201 - 200.WeaponsAnimation.zip` 准备角色和武器动作。
- 分别校准装备位置和收纳位置。
- 核对替代模型的握把和枪口朝向。
- 用 `221 - 220.Sounds.zip` 准备音源。
- 核对 MetaSound 的输入名称和类型。
- 用 `241 - 240.Effects.zip` 准备 Niagara 特效。
- 核对枪口和抛壳挂点。
- 用 `249 - 248.WeaponUI.zip` 准备武器图标。
- 核对弹药材质和挂载组件的接口。
- 按清单准备生命显示和拾取物的素材。

## 场景与 Kraken 扩展

- 准备 `288 - 287.Landscape.part1.rar` 及其后续分卷。
- 核对地形图层名称和 PCG 点属性。
- 验证样条道路与可行走地面的贴合。
- 用 `308 - 307.KrakenFiles.zip` 准备 Kraken 资源。
- 保留 Kraken 网格与其骨架的对应关系。
- 核对攻击蒙太奇的插槽和物理资产。
- 运行选定模块的验证步骤。
