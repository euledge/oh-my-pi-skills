# oh-my-pi (omp) マルチモデル開発 運用チートシート

## 1. ディレクトリ構成（配置場所）

```text
~/.omp/agent/
├── rules/
│   └── orchestration-policy.md          # 常時オンの憲法（alwaysApply: true, agents: [main]）
├── skill-notes.md                       # 摩擦ログの1行追記先（スキル改善ループ用）
└── skills/
    ├── issue-driven-design/
    │   └── SKILL.md                     # [上流] 仕様確定（[MVP]/[将来]/[共通]タグ・二択駆動）
    ├── slice-planner/
    │   └── SKILL.md                     # [分解] 縦スライス一覧・DoD・スコープ外確定
    ├── feature-slice-playbook/
    │   └── SKILL.md                     # [実装] Red → Green → 回帰 → レビュー
    ├── bugfix-playbook/
    │   └── SKILL.md                     # [修正] 再現FAIL → 最小修正 → PASS → レビュー
    ├── refactor-playbook/
    │   └── SKILL.md                     # [整理] Before(PASS) → 構造変更 → After(同一件数PASS)
    └── skill-retro/
        └── SKILL.md                     # [改善] frictionログから最小差分案を提案
```

---

## 2. 全体ワークフロー

```text
[新規・中〜大規模]
  issue-driven-design（仕様確定・仕様書出力）
    ↓
  slice-planner（[MVP]/[共通] を縦スライス一覧へ分解）
    ↓
  feature-slice-playbook（Slice 01 から1件ずつ Red→Green で実装・検証）

[日常の保守・改善]
  bugfix-playbook（再現FAIL → 最小修正 → PASS）
  refactor-playbook（Before PASS → 構造変更 → After 同一件数PASS）

[継続改善ループ]
  friction発生 → ~/.omp/agent/skill-notes.md へ1行追記 → skill-retro（承認制＋git commit）
```

---

## 3. ルーティング早見表（`orchestration-policy.md` 共通基準）

> **共通制約**: LAN単一モデル（`task` / `tester` / `reviewer` / `security-reviewer`）は**直列実行**、`scout` / `sonic`（ローカル）は並列可。再委譲禁止・差し戻し最大2回・戻り値は結論と証拠ログ要約のみ。

| タスク種別 | 呼び出すスキル | 判定の目安（一言） | 完了証拠の基準 |
| :--- | :--- | :--- | :--- |
| **仕様確定・設計** | `/skill issue-driven-design` | 要件・責務・MVPが未確定 | 決定事項一覧（`[MVP]/[将来]/[共通]`）・仕様書 |
| **仕様→タスク分解** | `/skill slice-planner` | 確定仕様を実装タスクへ分けたい | 縦スライス一覧・DoD・スコープ外確定 |
| **機能追加・仕様変更** | `/skill feature-slice-playbook` | 新しく作る・振る舞いを足す | Red（FAIL）→ Green（PASS）＋回帰確認 |
| **バグ修正・不具合調査** | `/skill bugfix-playbook` | 壊れている・期待と違う | Before（FAIL）→ After（PASS）＋回帰確認 |
| **構造改善・整理** | `/skill refactor-playbook` | 挙動を変えずに綺麗にしたい | Before（PASS）→ After（同一件数PASS） |
| **スキル改善・棚卸し** | `/skill skill-retro` | 摩擦ログからルールを見直したい | 承認済み最小差分・Git反映 |

* **複合タスク（例：バグ修正＋リファクタ）**: 1ターンに混ぜず、1種類ずつ直列で実行する。
* **例外（`main` 直接対応）**: 既知1〜2ファイルの読取確認、1ファイル数行の局所修正（タイポ・設定値など）。

---

## 4. 呼び出しプロンプト集（コピペ用）

### ① 仕様確定・設計 (`issue-driven-design`)
```text
/skill issue-driven-design
<作りたいシステム・機能の概要や要件メモをここに貼る（白紙なら省略可）>
```

### ② 縦スライス分解 (`slice-planner`)
```text
/skill slice-planner
対象仕様: <確定仕様書を貼り付け or ファイルパスを指定>
補足制約: MVP・共通のみを対象にし、[将来]は別枠へ退避すること。
```

### ③ 機能実装・Red→Green (`feature-slice-playbook`)
```text
/skill feature-slice-playbook
やりたいこと: <Slice 01 など、1スライスの内容>
対象候補: <関係しそうなファイルやディレクトリ（不明なら省略）>
受入条件(DoD): <テストで判定できる完了条件 1〜2点>
スコープ外: <今回あえて触らないこと>
```

### ④ バグ修正 (`bugfix-playbook`)
```text
/skill bugfix-playbook
対象: <ファイルパス や 機能名>
現象: <起きているエラー・期待と違う挙動>
再現/テスト: <わかればコマンドや手順。不明なら scout で特定>
制約: 最小差分のみ修正し、リファクタは混ぜない。
```

### ⑤ リファクタリング (`refactor-playbook`)
```text
/skill refactor-playbook
対象: <ファイルパス や 関数・モジュール名>
目的: <関数抽出 / 重複排除 / 命名整理 など>
制約: 外部挙動とテストの期待値は変更しない。Before/After のテスト結果を比較して報告する。
```

### ⑥ スキル改善・振り返り (`skill-retro`)
```text
/skill skill-retro
~/.omp/agent/skill-notes.md の未処理ログを確認し、既存 SKILL.md や orchestration-policy.md への最小差分案を最大3件まで提案してください。承認前にファイルは編集しないでください。
```

---

## 5. 摩擦ログの記録フォーマット（`~/.omp/agent/skill-notes.md`）

```markdown
- YYYY-MM-DD | <対象スキル名> | <起きた摩擦（1行）> | <次回防ぐための最小修正案>
```

* 差し戻し2回到達・手順の曖昧さによる手戻り・再委譲や過剰変更が発生したときに1行追記。
* `~/.omp/agent/` は `git init` で管理し、改悪時は即 `git revert` できるようにしておく。