# Character2023

[한국어](README.md) · **English** · [中文](README.zh-CN.md) · [日本語](README.ja.md)

**Unity 3D Character Controller · Mecanim Actions · Toon Shader Testbed**

A Unity prototype repository bringing together a 3D character terrain movement controller, Mecanim combat/movement action state machines, IK look-at tracking, and toon rendering shaders for validation.

[Key Test Areas](#key-test-areas) · [Included Scenes](#included-scenes) · [Development Environment and Opening the Project](#development-environment-and-opening-the-project)

## Key Test Areas

1. **Character Models & Toon Shading (`chr/`, `UTS_urp_2_5_1/`)**: Experiments with cel shading, outlines, and lighting response on characters using Unity-Chan Toon Shader (UTS2 / URP 2.5.1) and Amplify Shader Editor.
2. **Mecanim Combat & Movement Action Handlers (`RPG Character Mecanim Animation Pack`)**: Explores a context-driven action handler architecture covering attacks (`Attack` · `AttackCast` · `Shoot`), dodges/rolls (`Dodge` · `DiveRoll`), ladders/swimming/jumping (`ClimbLadder` · `Swim` · `DoubleJump`), and hit/knockback reactions (`GetHit` · `Knockback`).
3. **Procedural Look-At IK & Terrain Controller (`PerfectLookAt`, `SuperCharacterController`)**: Includes `FABRIKSolver`-based multi-joint look-at/leg adjustment along with a custom character controller for testing slopes and space gravity.

## Included Scenes

| Category | Scene Path (`char2023/Assets/...`) | Description |
| --- | --- | --- |
| **Custom Character Tests** | `chr/Goblie.unity` · `Scenes/SampleScene.unity` | Scenes for checking character models and toon materials |
| **Mecanim Actions** | `ExplosiveLLC/RPG Character Mecanim Animation Pack/Scenes/RPG-Character.unity` | Weapon switching and combat/locomotion animation state validation |
| **Terrain Controller** | `ExplosiveLLC/SuperCharacterController/Scenes/TestZone-RPGCharacter.unity` · `TerrainTest.unity` · `SpaceZone.unity` | Terrain collision, slope traversal, and custom gravity zone tests |
| **Look-At IK** | `ExplosiveLLC/PerfectLookAt/.../PerfectLookAt_Scene1~4.unity` | Humanoid/robot character look-at tracking and performance benchmarks |

## Development Environment and Opening the Project

| Item | Specification |
| --- | --- |
| **Unity Version** | `2021.3.16f1` |
| **Project Root** | [`char2023/`](char2023/) (Add the `char2023` subfolder as a project in Unity Hub) |
| **Key Technologies** | C# · ShaderLab / HLSL · Unity-Chan Toon Shader · Amplify Shader Editor |
