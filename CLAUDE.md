# CLAUDE.md

このプロジェクトの Claude Code 向け設定。

> このリポジトリは [`geckou/project-starter`](https://github.com/geckou/project-starter) から
> scaffold した**派生プロジェクト**（geckou のコーポレートサイト）。テンプレート側の更新は
> Template Sync（`.github/workflows/template-sync.yml`）が PR で運んでくる。同期の対象外に
> したいファイルは `.templatesyncignore` に書く。
>
> **このファイルには、プロジェクトごとに違う情報だけを書く。** 進め方・自律性の境界・完了条件・PR とマージ・
> テスト方針・コーディング規約・ブランチ運用・フックとスキルなどの共通ルールは **`.claude/rules/`** にあり、
> Claude Code がセッションの開始時に自動で読み込む（Template Sync でこのリポジトリにも届く。CLAUDE.md は
> 同期の対象外）。共通ルールの一覧と、このリポジトリで変えるときの書き方は `.claude/rules/README.md`。

## プロジェクト概要

Turborepo モノレポ。Next.js 16 (Web) + Firebase（Auth / Firestore / Hosting）+ Cloud Functions。
共有コードは `packages/shared` に集約。`apps/mobile`（Expo）は scaffold のまま残しているだけで、
現在このサイトでは使っていない。

このリポジトリは2つの層でできている。

- **第0層（制約層）** — `.claude/hooks/`、`.claude/rules/` の共通ルール、プロセス系スキル、
  commitlint・ESLint 共通ルール・Prettier。**スタックに依存しない。** AI と人間に規約を機械的に
  強制するのが役割。スタック依存の値はフック本体に直書きせず `.claude/hooks/config.sh` に集める
- **スタック層** — Turborepo 構成・Firebase・デプロイ。案件によって差し替わる

第0層の設定はテンプレートが npm パッケージとして配っており、このリポジトリは参照 1 行だけを持つ
（`@geckou/eslint-config` / `@geckou/prettier-config` / `@geckou/commitlint-config`。
→ `packages/README.md`）。CI も同じ考え方で、`.github/workflows/ci.yml` は
テンプレートの reusable workflow を参照するだけにしてある。

採用している層は **core + firebase + functions + mobile + billing**。どの層に何が属するかは
**`layers.json`（層マニフェスト）が正**で、`node scripts/check-layers.mjs` が実態とのずれを検出する。
**ファイルを追加・移動・削除したら `layers.json` も更新する**（→ `.claude/docs/layers.md`）。
Storage と Stripe は使っておらず、`billing` 層は RevenueCat の配線だけ（課金画面は無い）。
`apps/mobile` は scaffold のまま残しているだけ。

## プロダクトの目的（北極星）

> ⚠️ Notion の企画書「一言で言うと」「目的・ゴール」から転記する。企画書側を更新したらここも更新する。

**<XXX に困っている YYY が、ZZZ するための、Web サイト>** ／ 北極星指標（KPI）: <1行で記入>
実装の判断に迷ったら「この作業は上記の目的に資するか」に立ち返る。

## プロジェクトドキュメント（Notion）

プロダクトの「何を作るか」「どう作るか」は Notion で管理する。実装時はまずこれらを読み、
全体像を把握してから作業を始めること。**技術仕様は仕様書、進捗・タスク状態はロードマップを正とする。**
企画書は背景・ターゲット・優先度の参考。

| ドキュメント | URL | 内容 |
|---|---|---|
| 企画書 | `https://www.notion.so/33ad4761bc6d8195926ed9453e5dfeef` | プロダクト概要・ターゲット・用語集・機能一覧 |
| 仕様書 | `https://www.notion.so/33ad4761bc6d81c7af2dec4fdcdfa7db` | 画面一覧・データモデル・API・セキュリティ |
| ロードマップ | `https://www.notion.so/704043d1feae4b998645dd83d45dcbf9` | 機能ごとのステータス・優先度・担当 |
| Figma | `<Figma URL>` | デザインカンプ |

※ Notion MCP で直接読み取れる。URL を最新に保つこと。
ユーザー確認待ちの判断だけはリポジトリ内の `.claude/docs/questions.md` に置く（→ `.claude/rules/workflow.md`「自律性の境界」）。

## 共通ルールの上書き

`.claude/rules/` の共通ルールと違う方針をとるときだけ、ここに書く。**ここに書いたことは、共通ルールより
優先する**（共通ルールのファイルを直接書き換えると、次の Template Sync で戻る）。書くときは、どのファイルの
どの節を変えるかを明記する。

企画書・仕様書・ロードマップは Notion にあり（→「プロジェクトドキュメント（Notion）」）、リポジトリには
`planning.md` / `spec.md` / `roadmap.md` を置かない。共通ルール（`.claude/rules/`）やスキル（`.claude/skills/`。
`/next` など）でこれらのファイルを指しているところは、Notion の企画書・仕様書・ロードマップと読み替える。

### `.claude/rules/workflow.md`

- 「進め方」の仕様書ファースト: `spec.md` を Notion の仕様書と読み替える（それ以外は共通ルールのとおり）
- 「機能の完了条件（Definition of Done）」のうち、テスト・仕様書・ロードマップの 3 項目は次のとおり
  - [ ] テスト方針の必須ケース（API 正常系 + 認証エラー）がある（「ルール許可 / 拒否」は外す。ルールのテストは
    親テンプレートのものをそのまま使うため。→ `.claude/docs/questions.md`「Q-004 テンプレート（親）との差分を無くすか」）
  - [ ] 仕様書が実装と一致し、新しいドメイン用語を企画書の用語集に追記した
  - [ ] ロードマップの機能ステータスを「完了」に更新した

### `.claude/rules/coding.md`

- 「テスト方針」: ファイルは各ワークスペースの `tests` ディレクトリに `<対象>.test.ts` で作成する
- 「テスト方針」の Firestore / Storage ルールの行: 親テンプレートのルールとテスト（`tests/` +
  `scripts/test-rules.sh`）をそのまま使う。CI のデプロイ（`.github/workflows/deploy.yml`）で必ず走る。
  手元の `yarn deploy:<環境名>` では走らないので、ルールを変えて手で配るときは先に `yarn test:rules` を実行する
  （→ `.claude/docs/questions.md`「Q-004 テンプレート（親）との差分を無くすか」）
- 「コーディング規約」の React / Next.js: アイコンは `components/icons/` に置く（`@geckou/ui-react` は使っていない）

### `.claude/rules/tooling.md`

- 「フック（強制ルール）」の `stop-roadmap-reminder.sh`: ロードマップが Notion のため実質無効
- 「よく使うコマンド」に次を足す

  ```bash
  yarn format / yarn format:check    # Prettier（packages/ をビルドしてから実行する）
  node scripts/check-layers.mjs      # 層マニフェストと実態の一致を検証
  ```

- 「よく使うコマンド」の `yarn check:module-formats` は、このリポジトリの `package.json` に無い。
  代わりに `node scripts/check-module-formats.mjs` を実行する（先に `yarn build` が要る）

- 「詳細リファレンス」の `planning.md` / `spec.md` / `roadmap.md` の行は、このリポジトリには
  無い（Notion の企画書・仕様書・ロードマップを見る）
