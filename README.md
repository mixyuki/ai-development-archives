# AI Development Archives

note連載「AIにギュられに行く姿勢 #1」の資料集です。2026年8月の仮想AI一号（Personal AI MVP）の開発当時の記録から、公開可能な箇所だけを抜粋しています。

原文は「原文抜粋」、説明は「要約」と区別しています。元のIssue番号は照合用です。日時は日本時間（JST）。元のリポジトリや履歴全体は公開せず、現在運用中のシステムとは別の旧プロジェクトの記録を扱っています。

## 資料一覧

- [初期コミット・設計判断](#initial-commit)
- [ファイル選定コード・指示書](#context-builder)
- [Issue #12：役割分担と連携](#issue-12)
- [Issue #17：同期機能](#issue-17)
- [Issue #19：判断の読み取り](#issue-19)
- [Issue #20：同期済み表示の問題](#issue-20)
- [Issue #23：作業経路の問題](#issue-23)
- [Issue #25：テスト結果と作業範囲](#issue-25)
- [Issue #29：引継ぎ](#issue-29)

## Initial commit

2026年8月6日 — Personal AI MVP 初期コミット（公開用抜粋）

コミット件名（原文）：`Initial virtual AI MVP`

README（原文抜粋）：

> 仮想個人AIの最小実装です。最初の目的は、Gitリポジトリを読み、
>
> - 現在のブランチ
> - 直近コミット
> - 変更ファイル
> - 関連ファイル候補
> - 次の作業用コンテキスト
>
> を生成することです。

> このMVPはまだChatGPT、Gemini、Codex APIへ直接接続しません。
> まずはローカル処理だけで、情報整理とコンテキスト短縮が役に立つかを検証します。

初期設計判断（原文抜粋）：

- 初期版では有料APIを必須にしない
- 物理AIより先に仮想AIを作る

## Context builder

2026年8月6日 — 初期のファイル選定コード（原文抜粋）。依存モジュール等は省略しているため、単体で実行するための完全なプログラムではありません。

```python
TEXT_EXTENSIONS = {
    ".md", ".txt", ".py", ".js", ".ts", ".tsx", ".jsx", ".java", ".cs",
    ".cpp", ".c", ".h", ".hpp", ".json", ".yaml", ".yml", ".toml",
    ".ini", ".cfg", ".xml", ".html", ".css", ".sql", ".sh", ".ps1"
}

PRIORITY_NAMES = {
    "readme.md",
    "ai_project_rules.md",
    "current_state.json",
    "decisions.md",
    "file_map.json",
    "todo.md",
    "tasks.md",
}

def _goal_tokens(goal: str) -> set[str]:
    return {
        token.lower()
        for token in re.findall(r"[A-Za-z0-9_\-\u3040-\u30ff\u3400-\u9fff]+", goal)
        if len(token) >= 2
    }


def choose_relevant_files(
    snapshot: RepoSnapshot,
    goal: str,
    limit: int = 12,
) -> list[str]:
    repo = Path(snapshot.repo_path)
    scores: dict[str, int] = {}
    tokens = _goal_tokens(goal)

    for rel in snapshot.changed_files + snapshot.untracked_files:
        scores[rel] = scores.get(rel, 0) + 100

    for path in repo.rglob("*"):
        if not path.is_file():
            continue
        if ".git" in path.parts or ".venv" in path.parts or "node_modules" in path.parts:
            continue
        if path.suffix.lower() not in TEXT_EXTENSIONS:
            continue

        rel = path.relative_to(repo).as_posix()
        name = path.name.lower()

        score = scores.get(rel, 0)
        if name in PRIORITY_NAMES:
            score += 80

        lower_rel = rel.lower()
        for token in tokens:
            if token in lower_rel:
                score += 20

        if score:
            scores[rel] = score

    return [
        rel
        for rel, _ in sorted(scores.items(), key=lambda item: (-item[1], item[0]))[:limit]
    ]
```

当時の指示書生成テンプレートから、実装時のルール（原文抜粋）：

1. 目的に関係するファイルだけを読む。
2. 既存仕様を勝手に変更しない。
3. 変更前に影響範囲を確認する。
4. 可能ならテストを追加または実行する。
5. 完了時に、変更内容・テスト結果・未解決事項を報告する。
6. mainへの直接マージ、公開、課金、外部送信は行わない。

## Issue 12

2026年8月9日 — 仮想AI一号への管理移管

指示書（原文抜粋）：

> Codexへ必要最小限のコンテキストだけを渡す
>
> Codex完了報告を回収する
>
> ChatGPTまたは人間確認が必要な判断をエスカレーションする

要約：情報整理・タスク指示・結果記録を仮想AI一号へ寄せ、Codexの利用量を減らす方針だった。

### Test 41

当時の報告（原文抜粋）：

> Issue state retrieval: FAIL

> Compact Codex task generation: FAIL

> Codex result return path: FAIL

> Virtual AI unit tests PASS (41 tests)

要約：単体テストは41件合格したものの、実際に必要とした連携は未完成だった。

### Test 58

当時の報告（原文抜粋）：

> Issue state retrieval: PASS

> Compact Codex task generation: PASS

> Codex result return path: PASS

> 58/58 PASS

## Issue 17

2026年8月9日 — 作業結果の同期機能を改良。

当時の報告（原文抜粋）：

> 72/72 PASS
>
> Codex credit at end of implementation: 87%

## Issue 19

2026年8月9日 — Ownerの判断を読み取る処理の修正。

当時の報告（原文抜粋）：

> full unittest suite: 76/76 PASS

> Codex remaining: 87% -> 86%

## Issue 20

2026年8月9日 — 同期済みという報告と実際の記録が一致しなかった問題。

要約：更新内容の候補は生成されたが、必要な管理文書への反映と確認が行われていなかったため、古い内容が残ったまま同期済みと表示された。後の修正報告では、必須更新が失敗した場合に同期済みと報告しないことが確認された。内部のファイル名・処理名・識別子は省略。

当時の利用枠の記録（原文抜粋）：

> Start remaining: `86%`

> End remaining: `85%`

## Issue 23

2026年8月9日 — Codexが想定の作業経路を迂回した問題への対処。

当時の報告（原文抜粋）：

> Codex displayed remaining at work start: **84%**

> full Virtual AI suite: 81 PASS

## Issue 25

2026年8月9日 — 作業範囲の指定に関する問題への対処。

当時の途中経過（原文抜粋）：

> The local corrective patch was applied, but the validation run did NOT pass.

> targeted tests: FAILED (2 failures)

> full tests: FAILED (2 failures)

報告中の説明（原文抜粋、内部マーカー名は省略）：

> The trailing shell markers [省略] were unconditional output and are not valid evidence.

最後に再検証した際の報告（原文抜粋）：

> full test suite: 95/95 PASS

要約：途中の失敗時にも無条件出力のPASSが表示されていた。最終的な95件合格は、その後の再検証結果である。

## Issue 29

2026年8月 — AIの引継ぎを改善するためのIssue。

件名（原文抜粋）：

> AI引継ぎ時のrole / handoff protocolをGitHub正史から自動復元する

原本のコメント総数：72件。

この資料集では件名と件数のみを掲載。引継ぎの内部設計、指示書、個々のコメントは非公開。

---

本資料集は歴史的な開発記録の抜粋であり、現行システムの仕様・安全性・運用状況を示すものではありません。非公開の認証情報、個人情報、内部環境の識別情報、現行の構成や詳細な運用手順は掲載していません。
