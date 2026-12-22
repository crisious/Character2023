# Character2023

[한국어](README.md) · [English](README.en.md) · [中文](README.zh-CN.md) · **日本語**

**Unity 3D キャラクターコントローラー・Mecanim アクション・トゥーンシェーダー テストベッド**

3D キャラクターの地形移動コントローラー、Mecanim の戦闘・移動アクションステートマシン、IK 視線追従（Look-At）、トゥーンレンダリングシェーダー構成を一括して検証した Unity プロトタイプリポジトリです。

[主なテスト領域](#主なテスト領域) · [含まれるシーン](#含まれるシーン) · [開発環境と開き方](#開発環境と開き方)

## 主なテスト領域

1. **キャラクターモデルとトゥーンシェーディング（`chr/`、`UTS_urp_2_5_1/`）**: Unity-Chan Toon Shader（UTS2 / URP 2.5.1）と Amplify Shader Editor を用いて、キャラクターのセルシェーディング・アウトライン・ライティング反応を実験しています。
2. **Mecanim 戦闘・移動アクションハンドラー（`RPG Character Mecanim Animation Pack`）**: 攻撃（`Attack` · `AttackCast` · `Shoot`）、回避・ローリング（`Dodge` · `DiveRoll`）、はしご・水泳・ジャンプ（`ClimbLadder` · `Swim` · `DoubleJump`）、被弾・ノックバック（`GetHit` · `Knockback`）など、コンテキストベースのアクションハンドラー構造を扱います。
3. **プロシージャル視線 IK と地形コントローラー（`PerfectLookAt`、`SuperCharacterController`）**: `FABRIKSolver` ベースの多関節視線・脚部補正と、傾斜面・宇宙重力をテストするためのカスタムキャラクターコントローラーを含みます。

## 含まれるシーン

| 区分 | シーンパス（`char2023/Assets/...`） | 説明 |
| --- | --- | --- |
| **カスタムキャラクターテスト** | `chr/Goblie.unity` · `Scenes/SampleScene.unity` | キャラクターモデル・トゥーンマテリアル適用確認シーン |
| **Mecanim アクション** | `ExplosiveLLC/RPG Character Mecanim Animation Pack/Scenes/RPG-Character.unity` | 武器切替および戦闘・移動アニメーション状態の検証 |
| **地形コントローラー** | `ExplosiveLLC/SuperCharacterController/Scenes/TestZone-RPGCharacter.unity` · `TerrainTest.unity` · `SpaceZone.unity` | 地形衝突、傾斜移動、特殊重力空間のテスト |
| **視線追従 IK** | `ExplosiveLLC/PerfectLookAt/.../PerfectLookAt_Scene1~4.unity` | ヒューマノイド・ロボットキャラクターの視線追従およびパフォーマンス計測 |

## 開発環境と開き方

| 項目 | 仕様 |
| --- | --- |
| **Unity バージョン** | `2021.3.16f1` |
| **プロジェクトルート** | [`char2023/`](char2023/)（Unity Hub でサブフォルダ `char2023` をプロジェクトとして追加） |
| **主な技術** | C# · ShaderLab / HLSL · Unity-Chan Toon Shader · Amplify Shader Editor |
