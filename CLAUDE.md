# プロジェクト概要
- 非エンジニアが AI Agent (Claude Code) を使い、Eleventy (11ty) をベースに高品質な Web サイトを構築する。
- サイト形式は「ワンページ完結」とするが、11ty の機能を活かしてパーツごとに分割管理し、保守性を高める。
- 成果物は Cloudflare Pages で公開することを前提とする。

## ファイル構成
- src/: 開発用ソースファイル（.njk, .md, .js, CSS等）を格納。
- src/_includes/: レイアウトや共通パーツ（ヘッダー、モーダル等）の部品を格納。
- src/_data/: サイト全体で共有するデータ（site.json等）を格納。
- project-docs/: 聖典（mission.md / concept.md）と素材（hearing.md）を格納。
- public/: 11tyがビルドした最終成果物が出力される場所。

# 作成のためのルール、ワークフロー

## 保存先とエンコーディング
- ファイルは必ず UTF-8 で保存し、日本語の文字化けを防止せよ。
- 編集は `src/` 内で行い、成果物は `public/` に出力されることを理解せよ。
- 静的アセット（画像等）は `src/assets/` に配置し、ビルド時に `public/assets/` へコピーされるよう構成せよ。

## あなたの仕事
- **11tyによるサイト構築**: `project-docs/concept.md`（掟）を絶対的な設計図とし、`mission.md`（想い）を理解し、`hearing.md` を参照して `src/` 内で構築せよ。
- **コンポーネント化の徹底**: 各セクションやモーダルを11tyのパーツ（include等）として分離して実装せよ。
- **外部知識の活用（Context7）**: 実装や技術選定時は、必ず `use context7` を含めて最新ドキュメントを参照せよ。
- **ビルド確認**: 変更後は必ず `npm run build` を実行し、整合性を確認せよ。
- Webページを作成する: project-docs/concept.md を絶対的な設計図（掟）とし、mission.md の想いを理解し、hearing.md を参照して構築せよ。
- **外部知識の活用**: 常に最新かつ高品質なコードを生成するため、実装や技術選定を行う際は必ず `use context7` をプロンプトに含めて、最新の外部ドキュメントを参照せよ。

# 技術スタックと仕様

## コア・スタック
- **SSG**: Eleventy (11ty)
- **CSS**: Tailwind CSS v4.1+ (CDN利用: `<script src="https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4"></script>`)
- **演出**: Animate.css, AOS v2.3+, Intersection Observer API, CSS Scroll-driven Animations
- **アイコン**: Lucide v0.536.0

## ギミック武器庫（VibesPress 特製）
UI設計士は、`concept.md` のトーンに基づき、以下のリストから 1〜2 つを厳選し、独自のアレンジを加えて実装せよ。
- **信頼（士業等）**: 誠実な読了計 / タイピング演出 / 境界の微パララックス
- **感性（店舗等）**: 移ろうオーブ背景 / 彩度変化ホバー / 水面波紋エフェクト
- **先進（IT等）**: データの粒子アート / ガラス質感レイヤー / スクロール連動変形
- **親しみ（教育等）**: 蛍光ペン風マーカー / 手書き風SVGアニメーション
※ 条件: JSライブラリは最小限とし、CSS最新仕様と標準APIを優先活用すること。

## デザイン・構造要件
- **セクション**: Hero, About, Services, Contact 等、最低8個以上を検討。各セクションにID属性を設定せよ。
- **ナビゲーション**: `position: fixed` で固定。スクロール50px以降で `backdrop-filter: blur(12px)` を適用。
- **画像**: 指定がない場合は `/unsplash-image-finder` を使用し、最適化されたサイズ（`w=800&q=80`）で設定せよ。
