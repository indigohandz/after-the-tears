---
name: setup-project
description: VibesPress案件のセットアップを自動化するSkill。
  ヒアリングシートを3つの聖典に分離し、必要なファイルを生成・配置する。
  hearing-sheet.md がプロジェクトルートにある状態で呼び出すこと。
---

# VibesPress 案件セットアップ Skill

## 前提確認
プロジェクトルートに `hearing-sheet.md` が存在することを確認する。
存在しない場合は「hearing-sheet.md が見つかりません。プロジェクトルートに配置してください。」と報告し、処理を中断する。

## STEP 1：ヒアリングシートを3つの聖典に分離する

`hearing-sheet.md` を読み込み、以下の定義に従って厳密に分離する。

### 【用語定義（厳守）】
- **北極星（mission.md）**: サイトのトーン（声の調子）と情熱の源泉。感情の温度を下げず、クライアントの想いをそのまま保存せよ。
- **掟（concept.md）**: **最重要項目。**「非対称な選択（Trade-off）」の記録である。綺麗な言葉ではなく、実装時に迷いが生じた際、何かを捨てて何かを選ぶための「鋭い一文判断」を生成せよ。一文を見て「何を捨てたか」が即座にわからないものは「掟」ではない。
- **素材（hearing.md）**: 感情を排した「部品」。Eleventyが読み込める客観的な事実とデータのみを構造化せよ。

### 【警告】
もし回答内容が「あれもこれも」と欲張っており、判断が鈍ると感じた場合は、忖度せずに「今のままでは掟が作れない」と指揮者に警告し、処理を中断して判断を仰ぐこと。

## STEP 2：3つの聖典をファイルに保存する

`project-docs/` フォルダがなければ作成し、以下に保存する：

- `project-docs/mission.md`
- `project-docs/concept.md`
- `project-docs/hearing.md`

## STEP 3：空ファイルを作成する

以下の空ファイルを作成する（すでに存在する場合は何もしない）：

- `prompt.md`
- `review.md`

## STEP 4：CLAUDE.md を更新する

`CLAUDE.md` の「##あなたの仕事」欄に以下を追記する：

```
- Webページを作成する: project-docs/concept.md を絶対的な設計図（掟）とし、mission.md の想いを理解し、hearing.md を参照して構築せよ。
- **外部知識の活用**: 常に最新かつ高品質なコードを生成するため、実装や技術選定を行う際は必ず `use context7` をプロンプトに含めて、最新の外部ドキュメントを参照せよ。
```

## STEP 5：README.md を書き換える

`project-docs/` の内容（mission.md / concept.md / hearing.md）を参照して、`README.md` をこのプロジェクトに合わせて書き直す。クローン直後のテンプレート内容は完全に上書きしてよい。

## STEP 6：.claude/settings.json を更新する

`.claude/settings.json` を読み込み、以下の項目を**安全に追記・統合**する。既存の `hooks` 設定などは決して削除せず、維持したまま追加すること。

- `env` セクションを追加し、`"CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1"` を設定する。

```json
{
  "hooks": {
    "SessionStart": [
      {
        "matcher": "startup",
        "hooks": [
          {
            "type": "command",
            "command": "chmod +x \"$CLAUDE_PROJECT_DIR\"/scripts/install_pkgs.sh && \"$CLAUDE_PROJECT_DIR\"/scripts/install_pkgs.sh"
          }
        ]
      }
    ]
  },
  "env": {
    "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1"
  }
}
```

## STEP 7：mcp.json を作成・構成する

プロジェクトのルート（またはユーザーのホームディレクトリの .claude フォルダ内）に `mcp.json` を作成（または更新）し、以下の MCP サーバー設定を書き込む。これにより、手動設定なしで Context7 が使用可能になる。

```json
{
  "mcpServers": {
    "context7": {
      "command": "npx",
      "args": ["-y", "@upstash/context7-mcp"]
    }
  }
}
```

## 完了報告

全STEPが完了したら以下の形式で報告する：

```
✅ セットアップ完了（Context7 搭載済み）

作成・更新したファイル：
- project-docs/mission.md
- project-docs/concept.md
- project-docs/hearing.md
- prompt.md
- review.md
- CLAUDE.md（##あなたの仕事 欄を更新）
- README.md（プロジェクト内容に合わせて書き換え）
- .claude/settings.json（Agent Teams設定を書き込み）
- .claude/settings.json（Agent Teams 機能を有効化）
- .claude/mcp.json（Context7 MCPサーバーを自動構成）

⚠️ 指揮者への伝達：
1. **VS Code を再起動** してから Claude Code を起動してください。
2. 以降、チームへの指示には自動的に `use context7` が組み込まれます。
```

