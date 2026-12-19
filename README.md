# Local Story Player（非公式）

BanG Dream! Our Notes のストーリーを、自分の PC で読み返すための**非公式**のソフトです。ゲーム会社とは関係ありません。

## このリポジトリにあるもの・ないもの

- **あるもの**：ソフトの配布ファイル（Releases の zip と、署名した一覧 `.manifest.json`）、プレイヤーの変更点のソース（`patches/`）
- **別のリポジトリにあるもの**：設定（キャラの部品の分類・背景の光）の配布ファイル → [YoreYore33/local-story-player-settings](https://github.com/YoreYore33/local-story-player-settings/releases)。ソフトの「アプリ更新」の画面から取得できるので、ふつうは開かなくて大丈夫です
- **ないもの**：ゲームのデータ（モデル・画像・音声・本文・マスターデータ・APK）、ゲームのデータを開く鍵、Live2D の実行ファイル。**どれも配布しません。**使う人がそれぞれ、自分のゲーム（APK）から自分の PC で作ります

## 使い方

1. Releases から `local-player-app-<版>.zip` をダウンロードし、好きなフォルダーに展開する（空き容量：日本語のストーリー全部で約 70 GB。英語も入れると約 20 GB 増える）
2. `local-player.exe` を起動する。はじめての起動では、必要なもの（Python・nnnotes・ffmpeg・vgmstream）をそれぞれの配布元から自動でダウンロードする（数分。Windows には何もインストールせず、展開したフォルダーの中だけに置く）
   - はじめて起動するとき、「Windows によって PC が保護されました」と出ることがあります（exe にコード署名がないため）。「詳細情報」を押してから「実行」を押すと起動します
   - Windows 10・11 用です
3. 「はじめに」の画面で、次のものを入れる
   - **ゲームの設定**：ゲームのデータを開く鍵とサーバーのアドレスを書いた、自分の `nnnotes.toml`（このソフトには入っていません）
   - **Live2D**：Live2D の公式サイトで規約に同意してダウンロードした「Cubism SDK for Web」（5-r.4）と「Cubism SDK for Web MotionSync Plugin」（5-r.3）の zip
   - **ゲームの APK**：日本語版または英語版（一方だけでも使えます）。エミュレーターまたはファイルから
4. 「アプリ更新」の「取り込み」で、自分の PC でデータを作る（1 話 約 1 分）

## 更新の確かめ方

配布ファイルの一覧は、作者の鍵（ed25519）で署名しています。ソフトは、中に入っている公開鍵（`app/release-key.json`）で署名と各ファイルの SHA-256 を確かめてから入れます。確かめられないものは入れません。

- 公開鍵の ID：`01d27eb60a6b2e6a`

## ライセンス

- プレイヤー（`player/dist`）は [ournotes-player](https://github.com/empty-sekai/ournotes-player)（AGPL-3.0）を変更したものです。変更点は `patches/ournotes-player-local-fixes.patch`（上流の `a18de5b5e0b3` に `git apply` で当てられます）。ライセンスの本文は配布ファイルの `player/LICENSE` にあります
- Live2D Cubism Core は Live2D 社のライセンスによるもので、このソフトには含みません
- nnnotes（MIT）への変更と、補助プログラム（Rust）に組み込んだ部品のライセンスは、配布ファイルの `licenses/` にあります
