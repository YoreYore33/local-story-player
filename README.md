# Local Story Player（非公式）

BanG Dream! Our Notes のストーリーを、自分の PC で読み返すための**非公式**のソフトです。ゲーム会社とは関係ありません。

## このリポジトリにあるもの・ないもの

- **あるもの**：ソフトの配布ファイル（Releases の zip と、署名した一覧 `.manifest.json`）、設定の配布ファイル、プレイヤーの変更点のソース（`patches/`）
- **ないもの**：ゲームのデータ（モデル・画像・音声・本文・マスターデータ・APK）、ゲームのデータを開く鍵、Live2D の実行ファイル。**どれも配布しません。**使う人がそれぞれ、自分のゲーム（APK）から自分の PC で作ります

## 更新の確かめ方

配布ファイルの一覧は、作者の鍵（ed25519）で署名しています。ソフトは、中に入っている公開鍵（`app/release-key.json`）で署名と各ファイルの SHA-256 を確かめてから入れます。確かめられないものは入れません。

- 公開鍵の ID：`01d27eb60a6b2e6a`

## ライセンス

- プレイヤー（`player/dist`）は [ournotes-player](https://github.com/empty-sekai/ournotes-player)（AGPL-3.0）を変更したものです。変更点は `patches/ournotes-player-local-fixes.patch`（上流の `a18de5b5e0b3` に `git apply` で当てられます）。ライセンスの本文は配布ファイルの `player/LICENSE` にあります
- Live2D Cubism Core は Live2D 社のライセンスによるもので、このソフトには含みません
