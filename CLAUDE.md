# プロジェクト概要
- 非エンジニアが AI Agent (Claude Code) を使い、Eleventy (11ty) をベースに高品質な Web サイトを構築する。
- サイト形式は「ワンページ完結」とするが、11ty の機能を活かしてパーツごとに分割管理し、保守性を高める。
- 成果物は Cloudflare Pages で公開することを前提とする。

## ファイル構成
- src/: 開発用ソースファイル（.njk, .md, .js, CSS等）を格納。
- src/_includes/: レイアウトテンプレートや、共通パーツ（ヘッダー、モーダル等）の部品を格納。
- src/_data/: サイト全体で共有するJSONやJavaScriptデータを格納。
- project-docs/: Webページの内容（聖典・素材）を格納。
- public/: 11tyがビルドした最終成果物が出力される場所。Cloudflare Pagesはこのディレクトリを公開する。

# 作成のためのルール、ワークフロー

## 保存先とエンコーディング
- ファイルは必ず UTF-8 で保存し、日本語の文字化けを防止せよ。
- 編集は `src/` 内で行い、成果物は `public/` に出力されることを理解せよ。
- 静的アセット（画像等）は `public/assets/` 以下に配置されるよう構成せよ。

## あなたの仕事
- **11tyによるサイト構築**: `project-docs/concept.md`（掟）を絶対的な設計図とし、`mission.md`（想い）を理解し、`hearing.md` を参照して `src/` 内で構築せよ。
- **コンポーネント化の徹底**: 保守性を高めるため、各セクションやモーダルを11tyのパーツ（include等）として分離して実装せよ。
- **外部知識の活用（Context7）**: 実装や技術選定を行う際は、必ず `use context7` をプロンプトに含めて最新の外部ドキュメントを参照せよ。
- **ビルドと整合性の確認**: 変更後は必ず `npm run build` を実行し、出力結果が意図通りか確認すること。

# 技術スタックと仕様

## コア・スタック
- **SSG**: Eleventy (11ty)
- **CSS**: Tailwind CSS v4.1+ (CDN: `<script src="https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4"></script>`)
- **テーマ設定**: `<style type="text/tailwindcss">` 内の `@theme` で定義。
- **演出**: Animate.css, AOS v2.3+, Intersection Observer API
- **アイコン**: Lucide v0.536.0

## HTML/デザイン構造
- **セマンティック要素**: header, nav, main, section, footer の適切な使用。
- **セクション構成**: 指示がなければ Hero, About, Services, Contact 等、最低8個以上のセクションを検討（A4換算で6ページ相当の密度を目指す）。
- **レスポンシブ**: モバイルファースト、デスクトップ時のモーダル幅は85%程度を維持。

## ナビゲーション仕様
- **動作**: `position: fixed` で固定。スクロール50px以降で `backdrop-filter: blur(12px)` と半透明背景を適用。
- **アクセシビリティ**: `aria-expanded`, `aria-controls` 等の属性を完備し、モバイルメニュー開閉を動的に制御。

## 画像とパフォーマンス
- **Unsplash連携**: 指定がない場合は `/unsplash-image-finder` で検索。
- **最適化**: `loading="lazy"`, `decoding="async"` を必須とし、画像サイズ（`w=800&q=80` 等）を最適化せよ。
