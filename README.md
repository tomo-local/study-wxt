# study-wxt

[WXT](https://wxt.dev/) + React でブラウザー拡張機能を作る学習リポジトリです。

タブ・履歴・ブックマークを検索するポップアップ(マニフェストの名前は「Zen Search - dev」)を作っています。`Ctrl+T` / `Command+T` で開きます。

## セットアップ

```bash
pnpm install
pnpm dev
```

## スクリプト

| コマンド | 説明 |
|----------|------|
| `pnpm dev` | 開発モードで起動(Firefox は `pnpm dev:firefox`) |
| `pnpm build` | ビルド(Firefox は `pnpm build:firefox`) |
| `pnpm zip` | 配布用の zip を作る |
| `pnpm compile` | 型チェック |

## 構成

| フォルダー | 内容 |
|------------|------|
| `src/entrypoints/` | background・popup・content |
| `src/function/` | タブ・履歴・ブックマークの取得と Google の検索候補 |
| `src/hooks/` | 検索とキー操作の Hook |
| `src/components/` | 画面のコンポーネント |

## 技術スタック

- WXT
- React 19
- Tailwind CSS 4
