# Character2023

[한국어](README.md) · [English](README.en.md) · **中文** · [日本語](README.ja.md)

**Unity 3D 角色控制器 · Mecanim 动作 · 卡通着色器测试平台**

这是一个集中验证 3D 角色地形移动控制器、Mecanim 战斗与移动动作状态机、IK 视线追踪（Look-At）以及卡通渲染着色器配置的 Unity 原型仓库。

[主要测试领域](#主要测试领域) · [包含的场景](#包含的场景) · [开发环境与打开方式](#开发环境与打开方式)

## 主要测试领域

1. **角色模型与卡通着色（`chr/`、`UTS_urp_2_5_1/`）**：使用 Unity-Chan Toon Shader（UTS2 / URP 2.5.1）和 Amplify Shader Editor 测试角色赛璐珞着色、描边与光照响应。
2. **Mecanim 战斗与移动动作处理器（`RPG Character Mecanim Animation Pack`）**：研究基于上下文的动作处理器结构，涵盖攻击（`Attack` · `AttackCast` · `Shoot`）、闪避与翻滚（`Dodge` · `DiveRoll`）、攀梯/游泳/跳跃（`ClimbLadder` · `Swim` · `DoubleJump`）以及受击与击退（`GetHit` · `Knockback`）。
3. **程序化视线 IK 与地形控制器（`PerfectLookAt`、`SuperCharacterController`）**：包含基于 `FABRIKSolver` 的多关节视线/腿部修正，以及用于测试斜坡和太空重力的自定义角色控制器。

## 包含的场景

| 分类 | 场景路径（`char2023/Assets/...`） | 说明 |
| --- | --- | --- |
| **自定义角色测试** | `chr/Goblie.unity` · `Scenes/SampleScene.unity` | 角色模型与卡通材质效果检查场景 |
| **Mecanim 动作** | `ExplosiveLLC/RPG Character Mecanim Animation Pack/Scenes/RPG-Character.unity` | 武器切换以及战斗/移动动画状态验证 |
| **地形控制器** | `ExplosiveLLC/SuperCharacterController/Scenes/TestZone-RPGCharacter.unity` · `TerrainTest.unity` · `SpaceZone.unity` | 地形碰撞、斜坡移动与特殊重力空间测试 |
| **视线追踪 IK** | `ExplosiveLLC/PerfectLookAt/.../PerfectLookAt_Scene1~4.unity` | 人形/机器人角色视线追踪及性能测试 |

## 开发环境与打开方式

| 项目 | 规格 |
| --- | --- |
| **Unity 版本** | `2021.3.16f1` |
| **项目根目录** | [`char2023/`](char2023/)（在 Unity Hub 中将子文件夹 `char2023` 添加为项目） |
| **主要技术** | C# · ShaderLab / HLSL · Unity-Chan Toon Shader · Amplify Shader Editor |
