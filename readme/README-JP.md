<p align="center">
  <img src="../assets/readme/logo.svg" width="56" height="56" alt="Trapar Waves">
</p>

# @trapar-waves/react-antd-pro

![npm version](https://img.shields.io/npm/v/@trapar-waves/react-antd-pro)
![npm dm](https://img.shields.io/npm/dm/@trapar-waves/react-antd-pro)
![License](https://img.shields.io/github/license/Trapar-waves/react-antd-pro)
![GitHub last commit](https://img.shields.io/github/last-commit/Trapar-waves/react-antd-pro)
![GitHub Actions Workflow Status](https://img.shields.io/github/actions/workflow/status/Trapar-waves/react-antd-pro/release.yml)
![Renovate](https://img.shields.io/badge/renovate-enabled-blue)

[English](../README.md) | [中文](./README-CN.md) | [Русский язык](./README-RU.md)

> Ant Design Pro、TanStack Query、Rsbuild を備えたエンタープライズ向け React 管理画面テンプレート。

![React Ant Design Pro](../assets/readme/hero.svg)

![React Ant Design Pro プレビュー](../assets/readme/preview.jpeg)

## 🚀 ライブデモ

[trapar-waves.github.io/react-antd-pro](https://trapar-waves.github.io/react-antd-pro/)

![Features](../assets/readme/headers/features.svg)

- **モダンフレームワーク：** React 19 をベースに構築され、コンポーネントベース開発と hooks パターンをサポート。
- **エンタープライズ UI：** Ant Design 5 基本コンポーネント + Ant Design Pro ビジネスコンポーネント（ProTable/ProForm など）を統合。
- **型安全性：** 完全な TypeScript 開発で、API 型定義と状態型チェックをカバーする完全な型システムを提供。
- **高速ビルド：** 従来の webpack の代わりに Rsbuild を使用し、開発サーバーのコールドスタートを 2 秒で実現。
- **インテリジェントルーティング：** TanStack Router によるファイルベースルーティングで、ルート構成を自動生成（ネストルートをサポート）。
- **状態管理：** 複雑な Redux の代わりに軽量な Zustand を採用し、コンポーザブルなアトミック状態ソリューションを提供。
- **データフェッチング：** ラップされた Axios インスタンス + TanStack Query（v5）により、リクエストの自動キャッシュ/リトライ/ページネーションを実現。
- **スタイリングソリューション：** Tailwind CSS v4 + CSS Modules を統合し、テーマ設定とレスポンシブデザインをサポート。
- **デバッグツール：** 組み込みの TanStack DevTools（Query/Router）と Rsbuild ビルド分析パネルを搭載。
- **アニメーション強化：** Motion ライブラリを介してトランジションアニメーション（ルート切り替え、コンポーネントの表示/非表示など）を実装。

![Tech Stack](../assets/readme/headers/tech-stack.svg)

- **ベースフレームワーク：** `React` — コンポーネントベース開発のコア。
- **UI コンポーネントライブラリ：** `Ant Design` & `Ant Design Pro` — エンタープライズレベルの基本コンポーネント & ビジネスコンポーネントライブラリ（ProTable/ProForm）。
- **状態管理：** `Zustand` — 軽量な状態管理ソリューション。
- **ルーティング：** `TanStack Router` — ファイルベースルーティング + 型安全な設定。
- **データフェッチング：** `Axios` & `TanStack Query` — HTTP クライアントラッパー & サーバー状態管理（自動キャッシュ/リトライ）。
- **ビルドツール：** `Rsbuild` — webpack に基づくモダンなビルドツール。
- **スタイリングソリューション：** `Tailwind CSS` & `CSS Modules` — アトミック CSS フレームワーク & ローカルスコープコンポーネントスタイル。
- **型システム：** `TypeScript` — 静的型チェック。
- **デバッグツール：** `TanStack DevTools` — Query/Router デバッグパネル。
- **アニメーション：** `Motion` — 宣言型アニメーションライブラリ（ルート/コンポーネントトランジション）。

依存関係の完全なリストは [package.json](../package.json) を参照してください。

![Getting Started](../assets/readme/headers/getting-started.svg)

### 前提条件

- Node.js >= 24
- pnpm、npm、bun のいずれか

### インストール

```bash
pnpm create trapar-waves
```

その他のパッケージマネージャー：

```bash
npm create trapar-waves
pnpm dlx create-trapar-waves
bunx create-trapar-waves
```

次にテンプレート一覧から `react-antd-pro` を選び、`pnpm install` で依存関係をインストールして、`pnpm dev` で起動します。

![Project Structure](../assets/readme/headers/project-structure.svg)

```
├── public/             # 静的アセット
├── mock/               # 開発用モックデータ
├── src/                # ソースコード
│   ├── api/            # API 層（Axios インスタンス、型定義）
│   ├── hooks/          # カスタム React hooks
│   ├── layout/         # アプリケーションレイアウトコンポーネント
│   ├── pages/          # ページレベルコンポーネント
│   ├── routes/         # TanStack Router ファイルベースルート
│   ├── store/          # Zustand 状態管理
│   ├── themes/         # テーマ設定
│   ├── global.css      # グローバルスタイルと Tailwind インポート
│   ├── index.tsx       # エントリーポイント
│   └── router.ts       # ルーター設定
├── rsbuild.config.ts   # Rsbuild 設定
├── tsconfig.json       # TypeScript 設定
├── eslint.config.js    # ESLint 設定
└── package.json        # プロジェクトの依存関係とスクリプト
```

## 🧹 チェックリスト

- [ ] `package.json` の `name` と `description` を変更する
- [ ] ページタイトルと favicon を差し替える
- [ ] `LICENSE` の著作権者を変更する
- [ ] `release.yml`（npm へ公開されます）と不要な `pages.yml` を削除する
- [ ] サブパス配下にデプロイする場合は `BASE_PATH` を設定する
- [ ] サンプルデータを削除する

## 🧭 どれを選ぶか

| テンプレート | こんなときに |
|---|---|
| React Tailwind | 最小構成の React + Tailwind ベースが欲しい |
| React Mantine Tailwind | 既製の Mantine コンポーネントと Tailwind ユーティリティを併用したい |
| React TanStack | 型安全なルーティングとサーバー状態キャッシュが欲しい |
| React Ant Design Pro | エンタープライズ向け管理画面の骨組みが欲しい |
| React Three MapLibre | MapLibre 上で 3D マップを描きたい |
| React VisGL MapLibre | Deck.gl で大規模な地理空間可視化をしたい |
| Vue Tailwind | 最小構成の Vue 3 ベースが欲しい |
| CLI Template | バンドルと色付きログを備えた Node CLI が欲しい |
| LLM Template | テスト付きの型安全な AI アプリが欲しい |

![Contributing](../assets/readme/headers/contributing.svg)

コントリビュートを歓迎します！以下の手順に従ってコントリビュートしてください：

1. リポジトリをフォーク
2. 機能ブランチを作成（`git checkout -b feature/amazing-feature`）
3. 変更をコミット（`git commit -m 'Add some amazing feature'`）
4. ブランチにプッシュ（`git push origin feature/amazing-feature`）
5. Pull Request を作成

![License](../assets/readme/headers/license.svg)

MIT License © 2025 Trapar Waves

## 👤 作者

- **Rikka：** [admin@rikka.cc](mailto:admin@rikka.cc)
- **GitHub プロフィール：** [Muromi-Rikka](https://github.com/Muromi-Rikka)

## 🔗 リンク

- **リポジトリ：** https://github.com/Trapar-waves/react-antd-pro
- **Issues：** https://github.com/Trapar-waves/react-antd-pro/issues
- **ウェブサイト：** https://trapar-waves.github.io/website/
- **ドキュメント：** https://trapar-waves.github.io/website/docs/

---

名前は『エウレカセブン』のトラパー・ウェイヴに由来しています。
