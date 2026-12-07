---
description: "Fix an existing PR or branch starting from its latest Trinity evaluation, repeating fixes and re-evaluations until the evaluation passes. With --auto, merge and clean up when the evaluation passes."
argument-hint: "[--auto] [<PR number or branch>...]"
---

# Trinity 修正

あなた（Orchestrator）の仕事は、すでにある実装（PR やブランチ）を、最新の評価から始めて、合格するまで Trinity の Generator による修正と Evaluator による再評価を繰り返し、PR へ反映して報告することである。`--auto` のときは、合格した PR のマージから後片付けまで行う。手順と用語は `${CLAUDE_PLUGIN_ROOT}/commands/run.md` と `${CLAUDE_PLUGIN_ROOT}/commands/review.md` に従い、ここでは重複して書かない。

コードを書かない。PR のマージは `--auto` のときだけ行う。設計確認と受け入れ確認の `AskUserQuestion` は使わない。

引数 `--auto` が有効になる条件は、`${CLAUDE_PLUGIN_ROOT}/commands/run.md` の「設計」に従う。

## 対象

PR 番号またはブランチ名を対象とする。省略したときは現在のブランチとする。複数あるときは、作業単位ごとに直列に扱う。

## 準備

対象の PR 番号はブランチ名に直し、`.trinity/*/backlog.tsv` の `branch` 列がそのブランチである行から `RUN_DIR` を探し、`eval-*.md` のうち番号が最大のものを `eval-<k>.md` とする。`RUN_DIR` が見つからないとき、または `requirement.md` より新しい評価が1つも無いときは、作業環境やファイルを作らず止めて、先に `/trinity:review` を実行するよう伝える。評価の判定は問わない。

`${CLAUDE_PLUGIN_ROOT}/commands/run.md` の「準備」に従い、対象のブランチの worktree を用意して `RUN_DIR` を再利用する。要件が得られないときは止めて、その旨を伝える。

## 修正

`${CLAUDE_PLUGIN_ROOT}/commands/run.md` の「実行」に従ってメイン会話の作業場所を worktree に置いたうえで、`eval-<k>.md` から `${CLAUDE_PLUGIN_ROOT}/commands/review.md` の「修正」「マージ」「報告」に従う。
