# LUMINA Engine

LUMINA Engine（ルミナ エンジン）は、ノベルゲーム・アドベンチャーゲーム（ADV）を作るためのゲームエンジンです。
ALC Software Laboratory（ALCSoftLab）が無料で配布しています。

- 今の版: **1.4.0.0**（2026-12-20）
- サイト: https://alcsoftlab.com/lumina/
- ダウンロード: このリポジトリの [Releases](../../releases)
- 変更の履歴: [CHANGELOG.md](CHANGELOG.md)

> このリポジトリには、説明の文書だけを置いています。エンジン本体・ツールは Releases の zip に入っています。
> エンジンのソースコードは公開していません。

## 目次

- **LUMINA Engine**: [できること](#できること) ・ [動く環境](#動く環境) ・ [ダウンロードとはじめ方](#ダウンロードとはじめ方) ・ [説明書](#説明書) ・ [ライセンス](#ライセンス)
- **単体の DLL**: [共通の事](#単体の-dll) ・ [mruopus.dll（Ogg Opus の音）](#mruopusdll) ・ [mruvorbis.dll（Ogg Vorbis の音）](#mruvorbisdll) ・ [mrutheora.dll（Ogg Theora の動画）](#mrutheoradll)
- [問い合わせ先](#問い合わせ先)

## できること

- **ノベル・ADV の基本**: メッセージウィンドウ（ADV）と全画面の文章（NVL）、選択肢（時間制限つき・横並び・格子の並び）、バックログ、オート・スキップ、既読の管理（見分け方を作品ごとに選べる。次の本文が既読かを調べる命令は 1.4.0 から）、ルビ、名前の入力
- **セーブ・ロード**: スロット・クイックセーブ・前回の続き・オートセーブ、サムネイルの絵の指定、確認ダイアログ
- **演出**: 背景・立ち絵・イベント CG、ルール画像の切り替え、カメラ、粒（雪・雨・花びら・自分で作る粒。見本の粒 19 種は 1.4.0 から）、図形の演出、マスク、部品アニメ・モーション、画面遷移・アイキャッチ・透過ムービー・動画のマスク・画面のフィルター・カットイン・漫符・戦闘の演出、LivLiv のキャラ（層の絵を動かす 2.5D のキャラ。1.3.0 から）、ループするムービーを背景にしたメニュー（1.4.0 から）
- **音**: BGM（ループの位置）・効果音・ボイス（Ogg Vorbis・Opus・WAV）
- **入力**: キーボード・マウス・タッチ・ゲームパッド（振動は 1.4.0 から Windows・ブラウザ・Android の 3 つで）。Windows では入力の遅れを減らす形を選べます（1.4.0 から）
- **鑑賞**: CG・シーン（回想）・BGM の鑑賞、エクストラの開放
- **ミニゲーム**: ノベルの選択肢から呼び出せる 2D のミニゲーム（フリーモード）
- **画面を作る仕組み**: タイトル・環境設定・セーブ／ロードなどのシステムの画面は、GameData の中のシステムスクリプトで作品ごとに書き換えられます
- **3 つの環境で配る**: 同じ作品から Windows 版・ブラウザ版（WebGPU）・Android 版（APK・AAB）を作れます（ReleaseBuilder）。出した後の直しを小さなパッチのパックで配れます（1.2.0 から）
- **作品を守る**: シナリオの暗号化（作品ごとの鍵）、暗号化したパック（.laf）、ブラウザ版を決まったサイトだけで動かす設定
- **制作用のツール**: シナリオを書く NovelAuthor、画面を作る ScriptDesigner、場面を見る SceneViewer、ParticleEditor、MotionEditor、LivLivEditor、素材の過不足を調べる AssetAudit、全ルートを自動で進める RouteRunTool、修正パッチの GamePatch、画像の圧縮、パック、リリース版を作る ReleaseBuilder ほか

公開版に入っていない機能（用語集・ボイス鑑賞・ムービー鑑賞・立ち絵鑑賞・フローチャート・ステータス・実績・2D のジャンル・育成／恋愛シミュレーションなど）は、zip の `はじめにお読みください.txt` に一覧があります。

## 動く環境

### 作品を作る PC

| 項目 | 必須 | 推奨 |
|---|---|---|
| OS | Windows 10（バージョン 1803 以降）／ Windows 11、64 ビット版のみ | |
| CPU | 2 コア以上 | 4 コア以上 |
| メモリ | 8GB 以上 | 16GB 以上 |
| グラフィックス | DirectX 12（機能レベル 11_0 以上）に対応（内蔵 GPU で可） | |
| 空き容量 | 2GB 以上 | 10GB 以上（SSD） |
| 画面 | 1280x720 以上 | 1920x1080 以上 |

Visual C++ 再頒布可能パッケージを入れる必要はありません。

### 作った作品を遊ぶ PC・端末（見本の作品で測った目安）

| 版 | 主な条件 |
|---|---|
| Windows 版 | Windows 10（1803 以降）／ 11、64 ビット版。DirectX 12（機能レベル 11_0）対応の GPU。メモリ 4GB 以上（推奨 8GB） |
| ブラウザ版 | WebGPU に対応したブラウザ（パソコンの Chrome・Edge 113 以降など、Android 12 以降の Chrome）。https のページでのみ遊べます |
| Android 版 | Android 7.0 以降（推奨 10 以降）、64 ビットの端末（arm64-v8a）、OpenGL ES 3.0 対応、メモリ 3GB 以上 |

詳しくは zip の `はじめにお読みください.txt` と `動作環境のひな形.txt` をご覧ください。

## ダウンロードとはじめ方

1. [Releases](../../releases) から最新版（v1.4.0.0）の `LUMINA_Engine_1_4_0_0_GitHub.zip` をダウンロードします。
   同じ所にある `.sha256.txt` で、ファイルが壊れていないかを確かめられます。
2. 解凍する前に、zip を右クリック →「プロパティ」→「許可する」にチェックを入れて「OK」を押します。
3. ドキュメントなど、自分で書き込める場所に解凍します（`C:\Program Files` は避けてください）。
4. `Manual\LUMINA_Creator_Manual\index.html`（制作者向け入門マニュアル）を開きます。
5. `Engine\lumina.exe` を起動すると、エンジンの見本が始まります。
6. 自分の作品は、`Tools\NovelAuthor\LuminaNovelAuthor.exe` の「新規作成」で作ります（作品ごとの鍵もできます）。

**GitHub の zip には、音のファイル（BGM・効果音・ボイス）と、ノベルゲームのサンプル『灯送りの夜』（`SampleGame`）を入れていません。**
音が無くてもエンジンと見本は動きます（音の所は鳴らずに進みます）。音とサンプルの入った zip は、サイトからダウンロードできます。

- サイトのダウンロード: https://alcsoftlab.com/lumina/download.html

見本に入っている「見本の鍵」は、誰でも開ける公開の鍵です。自分の作品には使わないでください。

1.3.0 以前のエンジンで作った作品を 1.4.0 に上げるときは、Releases の v1.4.0.0 の説明の「上げる時の注意」をお読みください。

## 単体の DLL

エンジンの外（制作者が作るアプリ・ツール）で使える単体の DLL を、v1.4.0.0 のリリースに一緒に添付しています。3 つに共通する事は次のとおりです。

| 項目 | 内容 |
|---|---|
| 動く環境 | Windows 10 / 11（x64）。呼び出す EXE も 64 ビット（x64）で作ります（DLL は x64 だけ） |
| ランタイム | DLL は要りません（C ランタイムを静的リンク）。ビルド済みの見本の exe は Visual C++ 再頒布可能パッケージ（x64・最新版）が要ります |
| 呼び出し方 | `LoadLibraryW` で読み、`GetProcAddress` で関数を取ります（C の関数）。関数の宣言は zip の `sample\include` のヘッダにあります |
| 置き場所 | 呼び出し元の EXE と同じフォルダ |
| 利用条件 | 無料。商用のアプリ・ゲーム・ツールへの組み込みもできます。DLL の改変・逆コンパイル・単体での販売、許可の無い再配布はできません（全文は zip の `html\LICENSE.txt`） |

zip の中の並び（`<名前>` は DLL の名前）:

| 場所 | 中身 |
|---|---|
| `README.html` / `.txt`・`CHANGELOG.html` / `.txt` | はじめに読む説明・変更の履歴 |
| `html\USAGE.html` / `.txt` | 使い方（関数の一覧・見本の動かし方） |
| `html\LICENSE.html` / `.txt` | 利用条件と、中で使う外のライブラリのライセンスの全文 |
| `bin\` | `<名前>.dll`・ビルド済みの見本 `<名前>_sample.exe`・`run_sample.bat` |
| `sample\` | 公開用のヘッダ（`include`）・見本のソース（`src`）・Visual Studio 2022 / 2026 のプロジェクト（`project\VC2022`・`VC2026`） |
| `GitHub版について.txt` | GitHub 版で外した物と、見本の動かし方 |

**GitHub の zip には、見本の音・動画のファイルを入れていません。** 見本は、自分で用意したファイルを `bin` に決まった名前で置いて `run_sample.bat` をダブルクリックするか、ファイルを `run_sample.bat` のアイコンにドラッグ＆ドロップすると動きます。見本の音・動画の入った zip は、各 DLL のサイトのページからダウンロードできます。

### mruopus.dll

Ogg Opus（`.opus`）の音を再生・書き出す DLL です。エンジンは音を `mruaudio.dll`（Ogg Vorbis と Opus を 1 本にまとめた物）で鳴らすので、mruopus.dll はエンジンには入れません。

- **できること**: 再生（ファイル・メモリから。ループ・ループの位置・A-B リピート・音量・ミュート・パン・フェード・シーク・再生速度の変更（Simple / WSOLA / PhaseVocoder）・キューポイント・OpusTags の読み取り）、2 曲のクロスフェード、効果音のプール、エンコード（float PCM → Ogg Opus、Ogg ファイルへの書き出し）。出力は WASAPI（共有・排他）と WaveOut。Opus は 48,000 Hz・2 チャンネルまでです。
- **使い方の流れ**: `Opus_InternalInit()` → `OpusPlayer_Create()` → `OpusPlayer_LoadFile()` → `OpusPlayer_Play()`。終わる時は `OpusPlayer_Destroy()` → `Opus_FinalizeAll()` → `FreeLibrary()` の順にします（`Opus_FinalizeAll()` を呼ばずに `FreeLibrary()` すると落ちます）。クロスフェードは `OpusCrossfade_*`、効果音は `OpusSePool_*`、エンコードは `OpusEncoder_*`。
- **見本の動かし方**: `bin` に `bgm.opus`（BGM）・`se.opus`（効果音。S キー）・`next.opus`（クロスフェードの先。X キー）を置くか、`mruopus_sample.exe <BGM> [<効果音>] [<クロスフェードの先>]`。
- **中で使う外のライブラリ**: libopus 1.4・libopusfile 0.12・libogg 1.3.5（どれも BSD 3-Clause）

| ダウンロード | |
|---|---|
| Releases（v1.4.0.0） | `mruopus_1_4_0_0_GitHub.zip`（SHA-256 `75f95c4921a090d1e8faf9975f7447cd5e7d90f6d0527446acef899d5def6cc9`） |
| サイト（見本の音あり） | https://alcsoftlab.com/tools/mruopus |

### mruvorbis.dll

Ogg Vorbis（`.ogg`）の音を再生・書き出す DLL です。mruopus.dll と同じく、エンジンには入れません。

- **できること**: 再生（ファイル・メモリから。ループ・ループの位置・音量・ミュート・パン・フェード・シーク・速さと高さの変更）、2 曲のクロスフェード、効果音のプール、エンコード（float PCM → Ogg Vorbis。quality -0.1〜1.0）。
- **使い方の流れ**: `Vorbis_InternalInit()` → `VorbisPlayer_Create()` → `VorbisPlayer_LoadFile()` → `VorbisPlayer_Play()`。終わる時は `VorbisPlayer_Destroy()` → `Vorbis_FinalizeAll()` → `FreeLibrary()`。クロスフェードは `VorbisCrossfade_*`、効果音は `VorbisSePool_*`、エンコードは `VorbisEncoder_*`。
- **見本の動かし方**: `bin` に `bgm.ogg`（BGM）・`se.ogg`（効果音。S キー）を置くか、`mruvorbis_sample.exe <BGM> [<効果音>]`。
- **中で使う外のライブラリ**: libvorbis・libvorbisfile 1.3.7、libogg 1.3.5（どれも BSD 3-Clause）

| ダウンロード | |
|---|---|
| Releases（v1.4.0.0） | `mruvorbis_1_4_0_0_GitHub.zip`（SHA-256 `814713c5a0718d2f36eeb0780bc7088453b1846219be283eb02d5819c900c0c7`） |
| サイト（見本の音あり） | https://alcsoftlab.com/tools/mruvorbis |

### mrutheora.dll

Ogg Theora（`.ogv`）の動画を Windows のウィンドウに再生する DLL です。エンジンも動画の再生に mrutheora.dll を使います（エンジンの `DLL` フォルダに入っています）。

- **できること**: ウィンドウ（HWND）への描画、Ogg Vorbis の音との同期、拡大縮小（最近傍・線形）、ループ・区間ループ・シーク・1 フレームずつ進める、再生速度 0.25〜4.0 倍、マスク（矩形・ビットマップ・動くマスク）、字の重ね表示、フレームの取り出し（BGRA32 / YUV420 / HBITMAP）、キューポイント、エンコード（YUV420 → Ogg Theora）。
- **使い方の流れ**: ウィンドウ（HWND）を作り、`Theora_Create()` → `Theora_LoadFile()` → `Theora_Start(h, hwnd, x, y, w, h, scale, loop)`。終わる時は `Theora_Stop()` → `Theora_Destroy()` → `FreeLibrary()`。フレームをコピーする時は、バッファの大きさも渡す `Theora_CopyCurrentFrameBgra32Cap`・`Theora_CopyCurrentFrameYuv420Cap` を勧めます。
- **見本の動かし方**: `bin` に `sample.ogv` を置くか、`mrutheora_sample.exe <動画>`（`.ogv` を `run_sample.bat` にドラッグ＆ドロップしても動きます）。
- **中で使う外のライブラリ**: libtheora 1.2.0・libvorbis 1.3.7・libogg 1.3.5（どれも BSD 3-Clause。libtheora の On2 Technologies の特許についての声明も `html\LICENSE.txt` に載せています）

| ダウンロード | |
|---|---|
| Releases（v1.4.0.0） | `mrutheora_1_4_0_0_GitHub.zip`（SHA-256 `e4cc3f3ea12fbeb90a5616cca80898ae2cb8d085ea4607dffbf558747d652a98`） |
| サイト（見本の動画あり） | https://alcsoftlab.com/tools/mrutheora |

## 説明書

説明書（制作者向け入門マニュアル・公式マニュアル）は zip の `Manual\` に入っています。サイトでも読めます。

- サイトの説明書: https://alcsoftlab.com/lumina/docs.html

## ライセンス

LUMINA Engine は無料で使え、作った作品は無料・有料を問わず配布・販売できます。
作品には「LUMINA Engine を使った」ことが分かる表記（例: `Powered by LUMINA Engine`）を入れてください。

- 利用条件: [License.txt](License.txt)（エンジン・付属のソフトウェア・書体）。制作用のツールは zip の `Tools\License_Tools.txt` もご覧ください。単体の DLL は各 zip の `html\LICENSE.txt` です。
- このリポジトリと Releases の配布物は、オープンソースのライセンスではありません。エンジンの再配布・改変・解析は、利用条件で禁止しています（作品と一緒に配るものを除きます）。くわしくは [LICENSE](LICENSE) をご覧ください。
- 見本の素材（画像・立ち絵など）は、エンジンの動きを確かめるためのものです。自分の作品には使えません（見本のキャラ「ほたる」（LivLiv）は、LUMINA Engine で作る作品に使えます。License.txt の 1-6）。提供元は zip の `Engine\ASSET_CREDITS.txt` にあります。

### 見本の素材の提供元

GitHub の zip に入っている見本の素材は、次の方々からお借りしています。ありがとうございます。

- ルール画像: 「For You | ぽけっとの中のいたち」いりやん様 — https://4you.bz/
- 背景・イベント CG・ミニゲームの絵・3D の人形・町の動画・UI の絵など: ALC Software Laboratory（AI を使って作った物、または自前の物）
- 立ち絵・顔のモーション・部品アニメ・漫符・見本の LivLiv のキャラ「ほたる」: ALC Software Laboratory が計算で作った絵

Copyright (C) ALC Software Laboratory. All Rights Reserved.

## 問い合わせ先

このリポジトリでは Issues を受け付けていません。お問い合わせはサイトからお願いします。

- サイトの問い合わせ: https://alcsoftlab.com/contact

無料で提供する代わりに、サポートは行っていません。不具合のご報告は受け付けますが、対応を約束するものではありません。
