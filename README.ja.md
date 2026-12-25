<div align="center">

<img src="docs/logo.svg" width="96" height="96" alt="iced-login-demo Logo" />

# iced-login-demo

<p align="center">
  <img src="docs/cover.png" alt="iced-login-demo cover" width="800" />
</p>

**Rust と Iced フレームワークで構築されたクロスプラットフォーム GUI ログインデモ。テーマ切替・CJK フォント内蔵・非同期認証に対応。**

[![Release](https://img.shields.io/github/v/release/wangchaozhi/iced-login-demo?color=007aff&label=Release)](https://github.com/wangchaozhi/iced-login-demo/releases)
[![Stars](https://img.shields.io/github/stars/wangchaozhi/iced-login-demo?style=flat&color=f59e0b)](https://github.com/wangchaozhi/iced-login-demo/stargazers)

[简体中文](README.md) | [English](README.en.md) | **日本語**

[最新版をダウンロード](https://github.com/wangchaozhi/iced-login-demo/releases/latest)

</div>

---

[Iced](https://github.com/iced-rs/iced) フレームワークをベースにしたクロスプラットフォーム Rust GUI デスクトップアプリです。

## 主な機能

- 🎨 ダーク／ライトテーマ切替（TokyoNight / Light）
- 👁 パスワードの表示／非表示切替
- 🌐 中国語フォント対応（Noto Sans SC）
- 😀 絵文字フォント対応（Noto Color Emoji）
- ⏳ Tokio ランタイムによる非同期ログインシミュレーション
- 📦 バイナリへフォントを埋め込み、そのまま動作
- 🪟 リリースビルド時にコンソールウィンドウを非表示
- 🖥️ クロスプラットフォーム（Windows / macOS / Linux）で OS ごとに wgpu バックエンドとウィンドウ制御を最適化

## 技術スタック

| コンポーネント | バージョン |
|----------------|------------|
| Rust | 1.91.0 |
| Iced | 0.14 |
| Tokio | 1.x |

## 実行方法

### 前提条件

- [Rust](https://rustup.rs/)（`rustup` 経由でのインストールを推奨）
- **Windows**：追加依存なし（Vulkan または OpenGL 対応 GPU ドライバが必要、非対応時は DX12 へ自動フォールバック）。
- **macOS**：追加依存なし（システムの Metal バックエンドを使用）。
- **Linux**：グラフィックおよび入力関連の開発パッケージをインストールしてください（Ubuntu/Debian の例）：

  ```bash
  sudo apt-get install -y \
    libxkbcommon-dev libwayland-dev libvulkan-dev libgl1-mesa-dev \
    libx11-dev libxcursor-dev libxrandr-dev libxi-dev libfontconfig1-dev
  ```

### クロスプラットフォーム動作仕様

| プラットフォーム | wgpu バックエンド | ウィンドウ装飾 | 透過ウィンドウ | ドラッグ操作 |
|------------------|-------------------|----------------|----------------|--------------|
| Windows | Vulkan → GL → DX12 | ボーダーレス（独自描画） | 有効 | 独自実装（全面ドラッグ） |
| macOS | Metal | ネイティブ（信号ボタン） | 無効 | システムタイトルバー |
| Linux X11 | Vulkan → GL | ボーダーレス（独自描画） | 有効 | 独自実装（全面ドラッグ） |
| Linux Wayland | Vulkan → GL | ボーダーレス（独自描画） | 無効（コンポジタ互換性のため） | 独自実装（コンポジタ対応が必要） |

wgpu バックエンドを手動指定する場合は環境変数を設定します：

```bash
WGPU_BACKEND=vulkan cargo run
```

### 開発モード

```bash
cargo run
```

### リリースビルド

```bash
cargo build --release
```

リリースビルドでは LTO、最高最適化レベル、シンボルストリップが有効になり、バイナリサイズの削減とパフォーマンス向上を実現します。

## プロジェクト構成

責務ごとに明確なモジュール階層へ整理されています：

```text
├── assets/
│   ├── NotoColorEmoji-Regular.ttf   # 絵文字フォント
│   └── NotoSansSC-Regular.otf       # Noto Sans SC フォント
├── src/
│   ├── main.rs                      # エントリポイント：Iced アプリ初期化・フォント登録
│   ├── app.rs                       # LoginApp：状態・update ロジック・view 統合
│   ├── message.rs                   # Message / Status 型定義
│   ├── services.rs                  # 非同期ビジネス層（ログイン模擬など）
│   ├── platform.rs                  # クロスプラットフォーム適合：wgpu / 装飾 / 透過設定
│   ├── fonts.rs                     # 埋め込みフォント定数とデフォルトフォント名
│   └── views/
│       ├── mod.rs                   # ビューモジュールエントリ
│       └── login.rs                 # ログイン画面コンポーネント（トップバー/入力/ボタン/フッター）
├── .github/workflows/ci.yml         # マルチプラットフォーム CI（Windows / macOS / Ubuntu 22.04）
├── .github/workflows/release.yml    # タグ起点の GitHub Release 自動公開
├── Cargo.toml
└── Cargo.lock
```

### モジュールの責務

| モジュール | 説明 |
|------------|------|
| `main` | アプリ起動とウィンドウ／テーマ／フォントのグローバル設定 |
| `app` | アプリ状態 `LoginApp` と `update` メッセージ処理 |
| `message` | `Message` 列挙型および `Status` 状態定義 |
| `services` | 非同期ビジネスインターフェース（現在は `fake_login`、実バックエンドへの差し替えに対応） |
| `views::login` | 保守性を高めるため小さな関数に分割されたログインカード UI |
| `platform` | OS 別の wgpu バックエンド・ウィンドウ装飾・透過ポリシー切替 |
| `fonts` | コンパイル時埋め込みフォントバイト列とデフォルトフォントファミリー名 |

新しい画面を追加する場合は、`views/` にモジュールを作成し `app::view` からディスパッチします。

## テストログイン

デフォルトのテストアカウント：

- ユーザー名：`admin`
- パスワード：`123456`

## リリース公開

2 つのトリガー方法に対応しており、いずれも 3 プラットフォーム向け成果物を自動ビルドして GitHub Releases にアップロードします：

**1. タグプッシュ（推奨）**

```bash
git tag v0.1.0
git push origin v0.1.0
```

**2. 手動実行**

GitHub リポジトリ → Actions → Release → Run workflow を開き、バージョン（例：`v0.1.0`）を入力（必要に応じてプレリリースを選択）して実行すると、同名タグの作成と Release 公開が自動で行われます。

成果物の命名規則：

- `rustgui-v0.1.0-windows-x86_64.zip`
- `rustgui-v0.1.0-macos-aarch64.tar.gz`
- `rustgui-v0.1.0-linux-x86_64.tar.gz`
- `rustgui-v0.1.0-linux-x86_64.AppImage`（Ubuntu 20.04 コンテナでビルド、glibc ≥ 2.31 のディストリビューションで動作）

## ライセンス

MIT
