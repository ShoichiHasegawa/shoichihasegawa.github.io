# shoichihasegawa.github.io

Shoichi Hasegawa の個人サイト（https://shoichihasegawa.github.io/ ）のソース。
[Hugo Blox](https://hugoblox.com/) の Academic CV テンプレートをベースに、GitHub Pages で公開している。

## ディレクトリ構成

| パス | 内容 |
| --- | --- |
| `config/_default/` | サイト設定（`hugo.yaml`、`params.yaml`、`menus.yaml`、`languages.yaml`、`module.yaml`） |
| `content/en/` | 英語ページ。業績（`publication/`）・イベント・投稿もここで一元管理 |
| `content/ja/` | 日本語ページ（トップ、プロフィール、経歴） |
| `assets/`, `static/`, `layouts/` | 画像・静的ファイル・テンプレートの上書き |
| `.github/workflows/` | デプロイとビルドチェック |

業績・イベント・投稿は `content/en/` にだけ置き、`module.yaml` のマウント設定で日本語版（`/ja/`）にも表示される。

## 更新のしかた

### 業績を追加する
Claude Code の `add-publication` スキルを使う（arXiv ID、DOI、BibTeX などを渡すと
`content/en/publication/` にページが生成される）。`publications.bib` からの自動インポートは使っていない。

### プロフィール・経歴を更新する
- 英語：`content/en/authors/admin/_index.md`、`content/en/experience.md`
- 日本語：`content/ja/authors/admin/_index.md`、`content/ja/experience.md`

## ビルドとデプロイ

| ワークフロー | トリガー | 内容 |
| --- | --- | --- |
| `publish.yaml` | `main` への push | Hugo ビルド → Pagefind 検索インデックス生成 → GitHub Pages へデプロイ |
| `build-check.yml` | `main` 以外のブランチへの push / PR | ビルドのみ（デプロイしない）。ページ数などを Actions の notice に出力 |

`main` に push すると即座に本番に反映される。表示に影響しうる変更は次の手順で行う。

1. ブランチを切って push する
2. `build-check` が成功し、notice のページ数などが想定どおりか確認する
3. `main` にマージする

注意：`publishDate` などの日付を JST の「今日」にしない。ビルドは UTC で行われるため未来日付扱いになり、ページが表示されない。

## バージョン

- Hugo：0.136.5（extended）— ワークフローの `WC_HUGO_VERSION` で指定
- テーマ：`blox-tailwind` 0.3.1（`go.mod`）

## ライセンス

テンプレート部分は [Hugo Blox](https://github.com/HugoBlox/theme-academic-cv) に由来する（[LICENSE.md](LICENSE.md)）。
