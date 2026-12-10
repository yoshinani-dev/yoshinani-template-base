# AGENTS.md

このドキュメントは、AIエージェントがこのプロジェクトを理解し、適切にコードを生成・修正するためのガイドラインです。

## プロジェクト概要

基本のモノレポプロジェクト。

## プロジェクト構成

### アプリケーション

- `apps/web`: メインのWebアプリケーション（Next.js）

### パッケージ

- `packages/ui`: 共通のUIコンポーネントライブラリ

## エージェント依存関係（Microsoft APM）

スキルなどのエージェント向け依存は [Microsoft APM](https://github.com/microsoft/apm) で管理しています。

- **マニフェスト**: ルートの `apm.yml`
- **ロック**: `apm.lock.yaml`（コミットする）
- **初回・依存更新後**: リポジトリルートで `apm install` を実行すると、ロックに従い `.agents/skills/` などへ展開されます

## コーディング規約

- **TypeScript**: strict有効、`any`は避ける
- **React/Next.js**: Server Componentsがデフォルト。必要な場合のみ`"use client"`を使用
- **App Router**: Next.js App Routerの規約に従う
- **フォーマット/リント**: 変更後にBiomeとESLintを実行

### コマンド

- `pnpm dev`: 開発サーバー起動
- `pnpm build`: プロダクションビルド
- `pnpm format`: コードフォーマット（Biome）
- `pnpm check`: 型チェック、リント、フォーマットチェック
- `pnpm test`: テスト実行

## Cursor Cloud specific instructions

- **ランタイム**: Node.js >= 22 と pnpm 10.12.4 が必要（VM環境にプリインストール済み）
- **開発サーバー**: `pnpm dev` を実行すると [portless](https://portless.sh/) 経由で Next.js（Turbopack）が `https://web.localhost` に起動する（初回のみローカル CA インストールと sudo プロンプトが必要）
- **リント/チェック**: CIと同じ非対話的チェックには `pnpm check:ci` を使用（`pnpm check` は自動修正付き）
- **テスト**: `pnpm test:ci` でVitest単体テストをワンショット実行（`pnpm test` はwatchモード）
- **外部サービス不要**: データベース、Docker、外部APIへの依存なし。純粋なフロントエンドモノレポ
- **`pnpm-workspace.yaml`の`onlyBuiltDependencies`**: ネイティブモジュール（sharp, esbuild等）のビルド承認は設定済み。対話的な`pnpm approve-builds`は不要

## CI と検査（yoshinani 共通ルール）

GitHub Actions では検査を実行しない。検査はすべてローカルで行う（正本: [CI_POLICY.md](https://github.com/yoshinani-dev/.github/blob/main/CI_POLICY.md)）。

- `pnpm verify`: `git push` のたびに pre-push フックで自動実行される。失敗すると push できない。中身: `pnpm check:ci && pnpm test:ci`（ブラウザは使わない）
- `pnpm verify:full`: PR をマージする前に必ず実行し、結果を PR の「テスト項目」に書く。中身: `pnpm run verify && pnpm build`
- フックが動かないときは `pnpm install` を一度実行する（`prepare` で有効になる）
- `git push --no-verify` は緊急時だけ。使ったら PR に理由を書く
- 依存パッケージは月1回ローカルで更新する（`pnpm update` → `pnpm verify:full`）。Dependabot のバージョン更新は使わない（脆弱性アラートだけ有効）
- Actions に検査用のワークフローを追加しない（置いてよいのは PR の自動ラベル付け・デプロイ・リリースだけ）
- `pnpm verify:ui`: `packages/ui` の Storybook のテストをヘッドレスの Chromium で流す（Playwright の Chromium も入れる）。毎回は流さず、`packages/ui` を変えたときだけ流して PR の「テスト項目」に書く（2026-12-10 から）
- 必要なツール: Playwright の Chromium（`verify:ui` の時だけ。`verify:ui` が自動で入れる）
- UI を変えたときの Chromatic は、必要に応じてローカルから `CHROMATIC_PROJECT_TOKEN=... pnpm --filter @repo/ui chromatic` で実行する
