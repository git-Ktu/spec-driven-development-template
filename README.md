# 仕様駆動開発テンプレート

仕様駆動開発（Spec-Driven Development）を再現可能に行うためのテンプレート集。
コードを書く前に「何を・なぜ・どう作るか」を明文化し、AIエージェントへの指示基準として機能させる。

## 想定ツール

[opencode](https://opencode.ai) の使用を前提としているが、ファイル名を明示して指示を出す運用のため、Claude Code / Cursor / Gemini CLI / Copilot 等、他のLLMエージェントツールでも同様に運用可能。

## ファイル構成

```
.
├── README.md              # 本ファイル（使い方）
└── docs/
    ├── AGENT.md           # AI制御ルール・各mdのフォーマット定義（起点ファイル）
    ├── USE-CASES.md       # ユースケース定義（WHAT/WHO/WHEN）
    ├── REQUIREMENTS.md    # 機能要件・非機能要件
    ├── SPEC.md            # 技術仕様・インターフェース・タスク分解
    └── MEMORY.md          # 決定事項・前提・課題・学びの記録
```

## 使い方

### Step 1：テンプレートのコピー

本リポジトリの `docs/` フォルダと `README.md` を、開発したいプロジェクトのディレクトリにコピーする。

### Step 2：フェーズ1 — プロジェクト詳細決定（Spec策定）

AIエージェントに対し、作りたいもののゴール・技術要件を伝える。

例:
```
○○のようなwebアプリを Python(FastAPI) で作成したい。
認証は JWT、DBは PostgreSQL を想定。
```

AIは `docs/AGENT.md` を起点に読み込み、以下の順で内容を具体化する。

1. `USE-CASES.md` — 誰がいつどう使うか
2. `REQUIREMENTS.md` — 機能要件(FR)・非機能要件(NFR)
3. `SPEC.md` — 技術仕様・インターフェース・タスク分解
4. `MEMORY.md` — 策定中の決定事項・前提・懸念

過程で不明点があればAIが質問する。必要に応じてユーザーがmdに直接追記してもよい。
全ファイル内容が確定・合意できたら、AIは「仕様が確定しました。実装開始の指示をお待ちします」と伝える。

### Step 3：フェーズ2 — spec駆動モードによる実装

ユーザーが実装開始を指示する。

例:
```
docs/AGENT.md のルールに従い、フェーズ2を開始します。
docs/SPEC.md のタスク分解に従い、Task-01から順に実装を進めてください。
```

AIは `SPEC.md` のタスク分解に従い、小単位（interface → test → 実装）で進める。
実装中の変更は **必ず該当mdを先に更新** してから反映する。
タスク完了ごとに `MEMORY.md` に決定事項・学び・課題を追記する。

## 運用ルールの要点

- 実装前に必ず関連mdを更新・参照する（仕様駆動の本質）
- 一度に大きな実装をしない（小単位で段階的に）
- 曖昧な指示では実装を始めない（不明点はAIが質問）
- スコープ外機能（`REQUIREMENTS.md` の Out of Scope）は原則実装しない
- ビルド・テスト・型チェックは可能な限り都度実行する
- 秘密情報（.env・APIキー等）はコード・mdに含めない
- コミットはユーザーの明示的指示時のみ（Conventional Commits準拠）
- 言語は日本語基本（ユーザーが英語化指示時は全mdを英訳）

詳細は `docs/AGENT.md` を参照。

## ツール別セットアップ

| ツール | 設定ファイル | AGENT.md の取り込み方 |
|--------|-------------|----------------------|
| opencode | （自動） | プロジェクトルートの `AGENT.md` を自動読み込み |
| Claude Code | `.claude/CLAUDE.md` | `CLAUDE.md` に `@docs/AGENT.md` 等の参照を記述 |
| Cursor | `.cursor/rules` | `.cursor/rules` に `AGENT.md` の内容をインポート |
| Gemini CLI | `GEMINI.md` | `GEMINI.md` に `AGENT.md` の内容を転記 |

※いずれのツールでも、最初のプロンプトで「`docs/AGENT.md` を読み、そのルールに従って進めてください」と明示するのが確実です。

## 運用Tips（ツール別の技術的抑止）

- **Claude Code**: `.claude/settings.json` の PreToolUse hook で「docs/*.md の更新がない Edit/Write をブロック」する設定が可能。
- **opencode**: `.opencode/config.json` で同様のpre-check設定が可能な場合は利用する。

これらの設定は必須ではないが、AI暴走（実装先行）を物理的に抑止するのに有効。

## チーム運用時の注意

- 複数人・複数AIセッションで並行作業する場合、mdファイルの更新競合を避けるため、Task単位で担当を分けるか、更新前に最新版をpullする運用を推奨します。
- `MEMORY.md` は追記型のため、Gitマージコンフリクトが発生しやすい点に注意してください。
- セッションが切れた場合、AIは `MEMORY.md` の `## Current Phase` を確認してフェーズを復元します。

## 参考

- [Spec駆動開発を再現可能にするテンプレートを作った - Zenn](https://zenn.dev/hidetzu/articles/spec-driven-dev-template)
- [仕様駆動開発（SDD）とは？ - Cloud Ace](https://cloud-ace.jp/column/detail546/)
- [仕様駆動開発（Spec Driven Development）について - Qiita](https://qiita.com/WattsoN/items/d8a44e3731f460de616c)