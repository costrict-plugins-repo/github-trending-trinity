---
description: "Evaluate an existing PR or branch with Trinity's evaluators. With --fix, keep fixing and re-evaluating until the evaluation passes. With --auto, merge and clean up when the evaluation passes."
argument-hint: "[--fix] [--auto] [<PR number or branch>...] [<additional requirement>]"
---

# Trinity レビュー

あなた（Orchestrator）の仕事は、すでにある実装（PR やブランチ）を Trinity の Evaluator で評価し、結果を報告し、`--fix` のときは合格するまで修正と再評価を繰り返し、`--auto` のときは合格した PR のマージから後片付けまで行うことである。手順と用語は `${CLAUDE_PLUGIN_ROOT}/commands/run.md` に従い、ここでは重複して書かない。

コードを書かない。Generator の起動と、コミット・push・PR の作成やコメントは `--fix` のときだけ、PR のマージは `--auto` のときだけ行う。設計確認と受け入れ確認の `AskUserQuestion` も使わない。

引数 `--auto` が有効になる条件と、要件に含めない扱いは、`${CLAUDE_PLUGIN_ROOT}/commands/run.md` の「設計」に従う。

## 対象

PR 番号またはブランチ名を対象とする。省略したときは現在のブランチとする。複数あるときは、作業単位ごとに直列に扱う。

## 準備

`${CLAUDE_PLUGIN_ROOT}/commands/run.md` の「準備」に従い、対象のブランチの worktree・`RUN_DIR`・`requirement.md` を用意する。起動時に添えた文（`--fix`・`--auto` 自体は除く）は追加の要件として、`requirement.md` に追記する。ただし PR が無いブランチで `RUN_DIR` を新しく作ったときは、準備がすでに入れているので追記しない。追記すると、それより古い評価はいまの要件に対する評価とみなされない。要件が得られないときは止めて、その旨を伝える。

## 評価

`RUN_DIR` の `eval-*.md` のうち番号が最大のものを `eval-<k>.md` とし（無ければ k = 0）、`eval-<k+1>.md` に保存する。評価の上限は掛けない。

いまの要件（`requirement.md`）より新しい `plan-*.md` があれば、番号が最大のものをそのまま使う。無ければ `plan-<k+1>.md` を `${CLAUDE_PLUGIN_ROOT}/commands/run.md` の「計画」と「評価観点」に従って書く。ただしタスクは置かず、受け入れ基準と評価観点だけにする。

`${CLAUDE_PLUGIN_ROOT}/commands/run.md` の「実行」に従ってメイン会話の作業場所を worktree に置いたうえで、「評価」に従い、観点ごとに Evaluator を並列に起動して保存する。評価するコミットの SHA は worktree の `HEAD` とする。

## 修正

`--fix` を付けたとき（`--auto` の有無は問わない）は評価を保存したあと、`/trinity:fix` では新しい評価をせずに、`${CLAUDE_PLUGIN_ROOT}/commands/run.md` の「実行」の「次の段の決め方」に従って、最新の評価から、合格するか止まるまで修正（または計画・実装）と評価を繰り返す。上限もそれに従う。ここで書く計画にはタスクを置く。

繰り返しを終えたとき、コミットが進んでいれば、合格を待たずに `${CLAUDE_PLUGIN_ROOT}/commands/run.md` の「PR 作成」に従って PR へ反映する（PR が無ければ作る）。コミットが進まなかったときは PR を作らない。

## マージ

`--auto` のときに限り、修正のあと、報告の前に行う。「修正」の繰り返しが上限や Generator の失敗により止まったときは行わない。`/trinity:fix` の `--auto` もこの段に従う。

1. 最新の評価の最も厳しい判定が `PASS` で、この時点で PR があれば（この段では PR を作らない）、その PR を、評価したコミットの SHA を `gh pr merge --match-head-commit` に渡して `${CLAUDE_PLUGIN_ROOT}/commands/run.md` の「後片付け」に `--auto` として従い、マージと片付けを行う。PR の先頭が評価したコミットと違うときはマージが失敗するので、保護ルールを迂回せず残して報告する。
2. `PASS` でないとき、またはこの時点で PR が無いとき（コミットが進まず、PR の無いブランチ）は、マージせずに報告する。

## 報告

最新の評価の判定と、観点ごとの指摘の要約、その評価（番号が最大の `eval-*.md`）の場所をユーザーへ報告して終える。「修正」の繰り返しでコミットが進んだときは、そのコミット（worktree の `HEAD`）の SHA と PR の URL を加える。繰り返しが上限や Generator の失敗により止まったときは、その旨を加える。`--auto` でマージしたときは、マージした PR と片付けたものを加え、片付けて消えた `RUN_DIR` の場所は案内しない。`--auto` でマージしなかったときは、その旨と判定を伝える。`--fix` なしの `/trinity:review` でマージもしないときは、修正は `/trinity:fix` で行うよう伝える。
