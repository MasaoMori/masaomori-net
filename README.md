# masaomori.net — Hugo site

2022-03-25 BackWPupバックアップをもとに作成したサイトです。2026-10-29にレビュー・公開承認済み。公開ドメインは `masaomori.net` です。

公開サイト: https://masaomori.net/

Repository: https://github.com/MasaoMori/masaomori-net

## 内容

- 公開記事6件（非表示設定の4件を除外）。固定ページ10件のうち1件は保護ページの案内のみ。
- Wiki 1件、過去のイベント3件。記事日時、更新日時、公開著者名、カテゴリー、元のIDを保持。
- 画像120ファイル、公開PDF1件、ZIP2件、XLSX1件。元の `/wp-content/uploads/` パスを保持。
- 日本語スラッグ、カテゴリ・日付別一覧、RSS、サイトマップ、静的検索。
- `?p=ID` / `?page_id=ID` / `?attachment_id=ID` はJavaScriptで移動。HTTP 301ではありません。
- qTranslateの日本語・英語内容を分離。英訳がないページは原文を表示。
- フォーム・会員機能・パスワード付きダウンロードは案内へ変更。
- `/ir-analysis/BSJE_bench/` と `/ir-analysis/twiuni/` はバックアップに実体がなく、案内ページのみ。
- PlantUMLショートコードはソース表示。動的な図の描画は含みません。

本文にある所属、料金、日時などはバックアップ時点の記載です。原SQL、wp-config.php、パスワード、会員情報、問い合わせ送信内容、制限付き資料は含みません。


## Hugoで管理する

静的サイトジェネレーターは Hugo です（`hugo.toml`）。記事は `content/posts/`、固定ページ・一覧・転送ページは `content/pages/`、トップは `content/_index.md` にあり、公開URLは各ファイル先頭の `url:` で指定します（既存URLを維持）。

| 内容 | 場所 |
| --- | --- |
| 記事 | `content/posts/YYYY-MM-DD-名前.md` |
| 固定ページ（CV、Tools など） | `content/pages/` |
| 英語ページ | `content/pages/en-*.md` |
| ナビ・カテゴリー | `data/navigation.json`、`data/categories.json` |
| テンプレート | `layouts/`（`shortcodes/` に一覧・検索フォーム） |
| CSS・JS・画像 | `static/` |
| RSS・検索JSON・サイトマップ | `layouts/` のテンプレートから自動生成 |

```bash
hugo server        # ローカル確認 http://localhost:1313/
hugo --gc          # public/ に出力
python3 scripts/validate.py public
```

### 新しい記事

```markdown
---
title: "新しい記事のタイトル"
date: "2026-10-29T09:00:00+09:00"
url: /my-new-post/
layout: "post"
author: "森 雅生"
categories: ["告知"]
searchable: true
content_type: "post"
---

本文
```

- 一覧（`/archives/`、カテゴリ・日付別）は `{{< post-list >}}`、検索フォームは `{{< search-form >}}` で表示します。
- 本文の注意書きは `<blockquote class="archive-notice" role="note">` を使います。画像サイズなどが必要なときは生HTMLの `<img>` を併用できます。
- デザインはダッシュボード風（ライト/ダーク自動切替、右上の「テーマ」ボタンで手動切替）です。
- iframe等の埋め込みは、本文に `<iframe>` を直接書けます（`markup.goldmark.renderer.unsafe = true`）。
