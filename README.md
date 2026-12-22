# Character2023

**한국어** · [English](README.en.md) · [中文](README.zh-CN.md) · [日本語](README.ja.md)

**Unity 3D 캐릭터 컨트롤러 · 메카님 액션 · 툰 셰이더 테스트베드**

3D 캐릭터의 지형 이동 컨트롤러, 메카님(Mecanim) 전투·이동 액션 상태 머신, IK 시선 추적(Look-At), 카툰 렌더링 셰이더 구성을 한데 모아 검증한 Unity 프로토타입 저장소입니다.

[주요 테스트 영역](#주요-테스트-영역) · [포함된 씬](#포함된-씬) · [개발 환경 및 열기](#개발-환경-및-열기)

## 주요 테스트 영역

1. **캐릭터 모델 및 툰 셰이딩 (`chr/`, `UTS_urp_2_5_1/`)**: Unity-Chan Toon Shader(UTS2 / URP 2.5.1)와 Amplify Shader Editor를 활용해 캐릭터 셀 셰이딩·외곽선·조명 반응을 실험합니다.
2. **메카님 전투·이동 액션 핸들러 (`RPG Character Mecanim Animation Pack`)**: 공격(`Attack` · `AttackCast` · `Shoot`), 회피·구르기(`Dodge` · `DiveRoll`), 사다리·수영·점프(`ClimbLadder` · `Swim` · `DoubleJump`), 피격·넉백(`GetHit` · `Knockback`) 등 컨텍스트 기반 액션 핸들러 구조를 다룹니다.
3. **절차적 시선 IK 및 지형 컨트롤러 (`PerfectLookAt`, `SuperCharacterController`)**: `FABRIKSolver` 기반 다관절 시선·다리 보정과 경사면·우주 중력 테스트용 커스텀 캐릭터 컨트롤러를 포함합니다.

## 포함된 씬

| 구분 | 씬 경로 (`char2023/Assets/...`) | 설명 |
| --- | --- | --- |
| **커스텀 캐릭터 테스트** | `chr/Goblie.unity` · `Scenes/SampleScene.unity` | 캐릭터 모델·툰 머티리얼 적용 확인 씬 |
| **메카님 액션** | `ExplosiveLLC/RPG Character Mecanim Animation Pack/Scenes/RPG-Character.unity` | 무기 전환 및 전투·이동 애니메이션 상태 검증 |
| **지형 컨트롤러** | `ExplosiveLLC/SuperCharacterController/Scenes/TestZone-RPGCharacter.unity` · `TerrainTest.unity` · `SpaceZone.unity` | 지형 충돌, 경사 이동, 특수 중력 공간 테스트 |
| **시선 추적 IK** | `ExplosiveLLC/PerfectLookAt/.../PerfectLookAt_Scene1~4.unity` | 인간형·로봇 캐릭터 시선 추적 및 성능 측정 |

## 개발 환경 및 열기

| 항목 | 사양 |
| --- | --- |
| **Unity 버전** | `2021.3.16f1` |
| **프로젝트 루트** | [`char2023/`](char2023/) (Unity Hub에서 하위 폴더 `char2023`을 프로젝트로 추가) |
| **주요 기술** | C# · ShaderLab / HLSL · Unity-Chan Toon Shader · Amplify Shader Editor |
