# 2026年8月10日 — 仮想AI一号の引継ぎ改修記録（第2話）

「AIにギュられに行く姿勢 #2」掲載資料。対象は2026年8月10日（日本時間）の旧開発記録（Issue #27・#29）のみ。英語の引用は当時の記録からの短い原文抜粋、日本語は編集者による要約。時刻はGitHubの記録日時を日本時間に換算したもので、実働時間ではない。コメント番号は各Issue内の時系列順（1始まり）。

内部ファイル名、パス、実行コマンド、実行ID、コミット識別子、認証・接続情報、個人情報、未公開の現行システムの情報は掲載しない。この資料は過去の試作品の記録であり、現在のAI会社やサービスの実装・運用状況を示すものではない。

## Site work paused

Issue #27（サイト側の長い自己紹介文を全文確認できるようにする改修）・コメント6、00:27:52。

> Do not continue TrackBloom product/source implementation for #27 yet.

サイト改修中にAIの担当範囲・引継ぎに関する問題が発生し、AI側の改修を先に完了させることになった。既存のサイト改修は保留して保存された。

## Handoff design

Issue #29、00:21:11。件名は[前回の公開資料](README.md#issue-29)に掲載済み。

当時の設計要件（要約）：
- 引継ぎメモから担当を示す設定を選択し、正式なルールを参照する。
- 担当を確定してから、指定順に管理資料を読み、対象Issueを確認する。
- 引継ぎメモには担当・対象プロジェクト・現在のIssue・最終確認状態・次の作業を残す。
- 担当外の問題は調査・報告できるが、担当外の実装には進まない。
- 必要な設定が欠けている場合や不正な場合は作業を止める。

担当はサイト開発、仮想AI開発、物理AI開発、全体管理の4種類。以下の記録は仮想AI側の引継ぎ改修であり、物理AIの実装完了を示すものではない。

## Reference tests

Issue #29・コメント1、00:23:08。

> tests: 10/10 PASS

> This validates the protocol/reference implementation only.

引継ぎのルールを読み解く参考プログラムは10件のテストに合格。ただし仮想AIの通常の作業フローへの組み込みは未完了だった。

## Schema mismatch

Issue #29・コメント5・7、00:42:37〜00:47:42。

> Codex exit code: `0`

> This is process completion only, not Issue acceptance.

実装後のレビューで、正式なデータ形式と、実装・テストで想定する形式が一致していないことが判明。正式な役割一覧を名前で引ける形式としていたのに、テスト側はリストとして扱っていた。役割の名前や文書の読み込み順も一致せず、受け入れは保留された。

## Compact task information loss

Issue #29・コメント20、01:22:02。

> critical corrective constraints can be present in GitHub truth but disappear from a Compact Task

当時は、長いIssueやコメントをもとにCodex用の短い作業指示書（Compact Task）を作っていた。修正時に必須となる具体的な条件が、通常のコメントと一緒に短縮・省略される不具合が確認された。記録中には `[truncated]` との表示もあった。

修正方針は、重要な修正条件を普通の本文とは分け、短縮処理で失わないようにすることだった。

## Text is not state

Issue #29・コメント26・27・31、01:32:19〜01:39:00。

> full Virtual AI test suite: 98/98 PASS

> DO NOT consider Issue #29 complete yet.

短縮時に重要事項を残す機能は改善したが、記録内の単語が見つかっただけで、実際の設定が有効だと判定する別の問題が残った。また、Issueやコメント本文から最後に見つかった役割を選ぶ処理が、別の担当を誤認識して作業を止めるケースが確認された。

> role must not be chosen by last-match scanning of Issue/comment text

修正方針は、文章からの推測と、正式な設定を実際に読み込んで確認した結果を区別することだった。

## Night pause and timeout

Issue #29・コメント46、02:05:21。

> Work is intentionally paused for the night due to fatigue.

Issue #29・コメント52、14:04:32。

> Codex command timed out after 300.0 seconds.

夜間は疲労のため中断。再開後のCodex実行が300秒のタイムアウトに達した。やり直す前に残っていた実装を調べ、使える変更を残して修復した（コメント57）。

## Green tests were not enough

Issue #29・コメント58・61、14:13:15〜14:18:47。

> full unittest suite: 106/106 PASS

しかし、引継ぎメモから設定を選ぶ処理が未接続で、必要な資料は開いていてもその内容が次の処理に届いていなかった。テスト合格だけでは実際の引継ぎが完成したとは言えなかった。

Issue #29・コメント64・65、14:27:54〜14:29:00。

> full Virtual AI unittest suite: 110/110 PASS

担当外の仕事を止めるよう指示書には記載されても、通常の実行準備そのものを止めることが保証されていなかった。

> This should be enforced in the standard execution path, not left only as task/prompt policy.

Issue #29・コメント66、14:36:56。

> full Virtual AI suite: 113/113 PASS

さらに、資料を読む順番が設計要件と食い違い、必要な情報を読み込む前にIssueを取得していたため、最終確認が保留された。

## Local completion

Issue #29・コメント72、14:56:01。

> full unittest suite: 114/114 PASS

担当の復元、引継ぎメモへの対応、必要資料の読み込み順、担当外の実装防止を修正し、承認のうえローカル開発環境で統合完了と報告された。外部へのソース公開は行われていない。

> External publication remains a separate future infrastructure decision.

Issue #29には72件のコメントがあり、Issue作成から最終報告まで約14時間35分。夜間の中断を含む経過時間であり、全時間を作業に費やしたことを意味しない。

## Site work resumed

Issue #27・コメント7、14:57:34。

> Owner explicitly resumed TrackBloom Issue #27 on 2026-08-10 JST.

Issue #27・コメント10、15:09:48。

> Local main merge completed: YES

保留していた長い自己紹介文の表示改善へ復帰。短い自己紹介には不要な全文確認リンクを表示せず、長い場合だけ確認できるように修正し、ローカルで統合完了と報告された。
