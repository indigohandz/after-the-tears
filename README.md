# ナミダ・ノ・アト — 記憶の整理箱

失恋した後、捨てられずにいる「あの人の痕跡」を、感謝と区切りとともに整理するサービスのWebサイトです。
Eleventy (11ty) + Tailwind CSS v4 で構築し、Cloudflare Pages で公開します。

## 免責事項（Disclaimer）

本プロジェクトは非公式のコミュニティプロジェクトであり、Anthropic PBCとは一切関係がありません。Claude®はAnthropic PBCの登録商標です。

This is an unofficial, community-created project and is not affiliated with, endorsed by, or sponsored by Anthropic PBC. Claude® is a registered trademark of Anthropic PBC.

---

## プロジェクトの聖典

| ファイル | 役割 |
|---|---|
| `project-docs/mission.md` | 北極星。屋号の由来と、活動の原点となる想い。 |
| `project-docs/concept.md` | 掟。実装時の「非対称な選択」を記録した判断基準。 |
| `project-docs/hearing.md` | 素材。サービス一覧・連絡先・デザイン仕様などの事実データ。 |

---

## ファイル構成

```
After the Tears/
├── src/                  # 開発用ソースファイル（.njk, CSS等）
│   ├── _includes/        # レイアウト・共通パーツ（ヘッダー、セクション等）
│   ├── _data/            # サイト全体データ（site.json等）
│   └── assets/           # 画像・フォント等の静的ファイル
├── public/               # 11tyビルド出力（Cloudflare Pages 公開ディレクトリ）
├── project-docs/         # 聖典（mission / concept / hearing）
├── scripts/              # セットアップスクリプト
├── CLAUDE.md             # Claude Code 用指示書
└── README.md             # このファイル
```

---

## 準備

### 1. 依存パッケージのインストール

```bash
npm install
```

### 2. Unsplash API キーの設定（画像自動取得・任意）

```bash
# macOS
echo 'export UNSPLASH_ACCESS_KEY=your-key-here' >> ~/.zshrc && source ~/.zshrc
```

または `.env.local.example` を `.env.local` にコピーして編集してください。

---

## 開発・ビルド

```bash
# ビルド（公開前に必ず実行）
npm run build

# ローカル開発サーバー起動
npm run start
```

---

## Cloudflare Pages での公開

1. Cloudflare にログイン
2. コンピューティングとAI > Workers & Pages を選択
3. アプリケーションを作成 > Pages タブをクリック
4. 既存の Git リポジトリをインポート
5. **公開フォルダ**: `public` を設定
6. Deploy

---

## アップデート方法

テンプレートのアップデートが必要な場合は、以下のスクリプトを実行してください。

```bash
curl -o CLAUDE.md https://raw.githubusercontent.com/toiee-lab/claude1page/main/CLAUDE.md
curl -o .claude/settings.json https://raw.githubusercontent.com/toiee-lab/claude1page/main/.claude/settings.json
npm install
```

アップデート後は `CLAUDE.md` に加えた独自のカスタマイズを再反映してください。
