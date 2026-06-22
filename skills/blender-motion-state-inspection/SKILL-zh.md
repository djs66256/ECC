---
name: blender-motion-state-inspection
description: 在检查 Blender 角色、骨骼绑定 (rig)、姿势、动画重定向 (animation retargeting)、地面接触、朝向方向或模型与动作对齐等场景时，当截图不足以判断问题的情况下使用本技能。
metadata:
  origin: ECC
tools: Read, Write, Edit, Bash, Grep, Glob
translated_from: blender-motion-state-inspection/SKILL.md
translated_at: 2026-06-22
---

# Blender 动作状态检查 (Blender Motion State Inspection)

## 何时使用

- Blender 角色在动画中出现扭曲、镜像、压扁、偏移或脚部滑动等问题时。
- 用户询问导入的虚拟角色 (avatar)、骨架 (armature) 或重定向后的动作是否符合预期姿势时。
- 需要将渲染证据与骨骼、包围盒、接触点和朝向向量等结构化事实进行对比时。
- 工作流需要判断一个模型是角色、道具、代理网格 (proxy mesh)、控制绑定 (control rig) 还是损坏的导入结果时。

## 核心原则

不要仅凭截图判断 3D 动画资产。截图是审查证据，但它们隐藏了轴向约定、骨骼名称、对象缩放、局部变换、父子网格关系、材质槽以及逐帧接触状态。

首先提取结构化的 Blender 状态信息，然后使用视口截图或渲染来确认这些事实所暗示的内容。

## 工作原理

1. 在判断动作之前，先建立干净的场景和资产基线。
2. 通过导出器或在 Blender 自身解释器内运行 Blender Python 脚本，从 Blender 中提取结构化事实。
3. 对最可能暴露接触、朝向、缩放和重定向错误的帧进行采样。
4. 将测量得到的事实与用户预期的姿势、方向、地面和渲染目标进行对比。
5. 返回一份简洁的报告，区分已确认的事实、可能的原因和需要修复的问题。

## 检查工作流

1. 盘点场景。
   - 列出网格 (meshes)、骨架、空对象 (empties)、相机、灯光、修改器 (modifiers)、父子关系和隐藏对象。
   - 在判断虚拟角色之前，将角色网格与辅助/代理几何体分开。
   - 记录对象空间和世界空间的包围盒 (bounding boxes)。

2. 识别骨骼系统。
   - 捕获骨架名称、姿势骨骼 (pose bones)、骨骼头/尾、旋转 (roll)、父级链、约束和静止姿势轴向。
   - 映射语义骨骼，如臀部、脊柱、颈部、头部、肩膀、肘部、手部、大腿、膝盖、脚踝和脚部。
   - 标记缺失的左右对称骨骼和非标准的命名方案。

3. 确定前方、上方和侧方轴向。
   - 综合使用骨盆、脊柱、肩膀、臀部、头部和脚部来判断；不要仅依赖单个网格的法线。
   - 将本地骨架轴向与世界轴向以及导入文件约定（如 glTF 的 Y 轴向上 vs Blender 的 Z 轴向上）进行比较。
   - 当面部/头部/脚部的朝向与根骨骼运动方向冲突时，标记可能的镜像或反向导入。

4. 采样动画帧。
   - 检查起始帧、中间帧、接触帧、腾空帧和极端姿势帧。
   - 记录根骨骼位置、根骨骼朝向、骨盆高度、躯干倾斜、肢体方向、脚部离地间隙和网格边界。
   - 对于长时间或快速动作，在翻转、落地、转向、碰撞和地面接触处进行更密集的采样。

5. 在归责于重定向之前先检查模型完整性。
   - 在应用动画之前确认干净的基线形态。
   - 保留原始网格、材质、骨架和蒙皮 (skinning)，除非用户明确要求修复。
   - 对于无法解释的球状体、巨大的代理网格或变形压扁的身体，在证明是其他问题之前先视为导入/选择问题。

6. 诊断接触和运动问题。
   - 地面穿透：逐帧比较最低的脚部或鞋子顶点与地面高度。
   - 脚部滑动：在脚部着地的帧之间比较脚部的世界位置。
   - 腿部交叉：比较左右大腿、膝盖、脚踝和脚部的左右顺序。
   - 扭曲损伤：分别检查骨骼的摆动方向与沿肢体轴的旋转/扭曲。
   - 缩放漂移：比较动画网格边界与干净基线边界的差异。

7. 先报告事实，再给意见。
   - 包含帧号、对象名称、骨骼名称、世界坐标和阈值。
   - 将已确认的失败与视觉上的可疑之处区分开。
   - 仅在结构化状态解释清楚要查看什么之后，再附上截图。

## 推荐报告格式

```markdown
## Blender Motion Inspection

### Scene Inventory
- Character candidates:
- Armatures:
- Helper/proxy objects:
- Cameras/lights:

### Orientation
- World up:
- Character forward:
- Root heading:
- Mirrored/backwards risk:

### Baseline Integrity
- Clean mesh bounds:
- Animated mesh bounds:
- Materials/skin preserved:
- Suspicious non-character meshes:

### Frame Findings
| Frame | Finding | Evidence |
| --- | --- | --- |
| 1 | Clean baseline pose | hips/spine/feet aligned |
| 96 | Foot penetrates floor | left_foot min_z = -0.04 |

### Verdict
- Pass/fail:
- Required fix:
- Render readiness:
```

## 示例

### 带有滑动脚的行走循环

场景：一个重定向后的角色在行走循环中出现滑步现象，但正面相机角度使脚部接触难以判断。

应用工作流：
- 盘点场景：角色网格 `HeroBody`，骨架 `HeroRig`，地面 `Floor`，无隐藏的代理网格。
- 识别骨骼系统：语义脚部为 `foot.L` 和 `foot.R`；臀部为 `pelvis`；根骨骼为 `root`。
- 采样动画帧：在脚跟着地时刻附近检查帧 1、18、24、30、42 和 48。
- 诊断接触和运动问题：比较脚部着地帧之间的世界空间脚部位置。

提取的事实：

| Frame | Fact | Evidence |
| --- | --- | --- |
| 18 | Left foot is planted | `foot.L min_z = 0.004`, toe and heel both near floor |
| 24 | Left foot slides while planted | `foot.L x = 0.21 -> 0.28` over six frames |
| 30 | Pelvis keeps moving forward | `pelvis y = 1.14 -> 1.31` |

结论：未通过渲染就绪检查。动作需要进行脚部锁定清理或重定向约束审查；身体网格无需调整比例。

### 反向导入的角色

场景：角色在静态帧中看起来正常，但动画的运动方向与预期行进方向相反。

应用工作流：
- 确定前方、上方和侧方轴向：比较头部、胸部、脚部和根骨骼运动。
- 采样动画帧：检查帧 1 和行进路径的中点。
- 先报告事实再给意见：分别包含根骨骼朝向和模型面向方向。

提取的事实：

| Frame | Fact | Evidence |
| --- | --- | --- |
| 1 | Character face points toward world `-Y` | head/chest vector from `neck` to `head` resolves to `-Y` |
| 72 | Root motion travels toward world `+Y` | `root y = 0.0 -> 2.8` |
| 72 | Feet remain visually forward-facing opposite travel | toe bones point `-Y` while displacement is `+Y` |

结论：很可能是导入方向反了或重定向前轴映射不匹配。在编辑动画曲线之前先修复导入/重定向的轴向映射。

## 实用阈值

- 除非场景单位刻度另有说明，否则默认 Blender 的米制单位。
- 地面穿透超过 1-2 厘米视为可见，除非地面是软质或刻意风格化的。
- 突然的缩放变化超过 5% 视为可能的绑定、约束或变换继承问题。
- 在腾空倒置动作中，左右脚踝两侧顺序翻转即使后续恢复正常也视为腿部交叉风险。
- 根骨骼朝向每帧跳动超过 30 度视为可疑，除非源动作包含急转弯。

## 反模式

- 不要修改身体比例来强制姿势匹配，除非任务明确是网格修复。
- 不要在记录干净基线之前将其烘焙掉。
- 不要使用单一渲染相机角度作为姿势正确的证明。
- 在记录辅助对象为何不属于角色之前不要删除它们。
- 在综合检查头部、脚部、躯干和根骨骼运动之前，不要假设虚拟角色的朝向是 +Y、-Y、+X 或 -X。

## 工具说明

如果有 Blender 状态导出器可用，优先选择包含网格、骨架、姿势骨骼、材质、接触点、包围盒和采样动画帧的 JSON 格式。如果没有导出器，可以通过 Blender 本身运行一个小的 Blender Python 脚本，例如 `blender --background scene.blend --python collect_motion_state.py`，因为 `bpy` 在普通系统 Python 解释器中不可用。
