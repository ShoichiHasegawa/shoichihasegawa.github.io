# shoichihasegawa.github.io — 作業メモ

`/clear` 後はまずこのファイルを読み、「進捗ログ」と「次にやること」から再開する。
作業が一段落したら、このファイルの進捗ログを更新すること。

## サイト概要
- Hugo Blox（Academic CV テンプレート）の個人サイト。GitHub Pages で公開。
- 英語 `content/en/`、日本語 `content/ja/`。業績・イベント・投稿は `content/en/` に一元管理し、
  `config/_default/module.yaml` のマウントで日本語側にも表示している。
- 業績追加は `.claude/skills/add-publication` スキルを使う（`publications.bib` は使わない）。

## ワークフロー（`.github/workflows/`）
- `publish.yaml`：main への push でビルド＆デプロイ（即本番反映）。
- `build-check.yml`：main 以外のブランチ / PR でビルドのみ。`::notice::` にページ数などを出力。

## 運用ルール
- この PC ではローカルで Hugo を実行できない。リスクのある変更はブランチで push し、
  build-check の通過を確認してから main にマージする。
- `publishDate` を JST の「今日」にしない（UTC ビルドで未来扱いになり非表示になる）。

## 進捗ログ
- Phase 1〜4（完了）：設定修正とデプロイ簡素化、デモコンテンツ削除、代表論文の登録、
  `content/en` への移動と build-check 追加、日本語版追加（業績共通化）、英語トップの英語化。
- Phase 5（保守）— 進行中
  - [x] Step 1：不要ファイル削除（`updater-wip.yml`、`import-publications.yml`、`netlify.toml`）
  - [x] Step 2：README をこのサイト用の運用手順に書き換え
  - [x] Step 3：GitHub Actions の更新（`actions/checkout@v4`→v7、`peaceiris/actions-hugo@v2`→v3、
        `actions-gh-pages@v3`→v4）。build-check のページ数は変わらず、Node 20 非推奨の警告も解消。
        main のデプロイも成功（2026-12-06）
  - [-] Step 4（任意）：Dependabot（github-actions）設定追加 → 今は不要と判断（2026-12-06）
- Phase 6（サイト構成の刷新、参考：takatohorii.jp / mertcookimg.github.io）— 進行中。日本語を先行
  - [x] 段階1：日本語ページの骨組みとメニュー（About me / 研究テーマ / 研究プロジェクト / 業績詳細 /
        リソース / Link）。`experience.md` → `about.md`（`/ja/experience/` は alias）
  - [x] 段階2：日本語ホームを組み替え（研究について → 学外活動（OIT-RITS, RPATH）→ お知らせ →
        主な研究テーマ → 研究プロジェクト → 主要論文）。About me を researchmap に基づき詳細化。
        所属を R-GIRO 専門研究員（2026年10月〜）・京大情報学 技術補佐員（兼業）・博士（工学）に更新（英語側も）
  - [x] トップを日本語に変更（`defaultContentLanguage: ja`、英語は `/en/`）。日本語メニューの URL は
        言語接頭辞なしで書く（テーマが relLangURL で付ける）。`disableAliases: false` にして
        `/ja/`・`/ja/about/`・`/experience/` などの旧 URL をリダイレクト（公開サイトで確認済み）
  - [ ] 段階3：研究テーマの中身（ユーザーから受領待ち。今は「研究テーマ1/2（仮）」）
  - [ ] 段階4：業績詳細（A案：種類別の文章リストを `content/ja/publications.md` に）
  - [ ] 段階5：リソースの中身（今は仮）
  - 英語版に同じ構成を作る（3段階）
    - [x] 英1：骨組みとメニュー。`menus.yaml`（英語メニュー）を日本語と同じ8項目に。
          `content/en/experience.md` → `about.md`（`/en/experience/` は alias）。research / projects /
          publications / resources / links を追加（公開サイトで確認済み 2026-12-06）
    - [x] 英2：英語ホームを日本語と同じ並びに（Bio → My Research → Outside Activities（OIT-RITS, RPATH
          `/en/`）→ News → Research Themes → Projects → Representative Papers）。Experience / Awards /
          Fellowships / Skills / Languages はホームから外した（公開サイトで確認済み 2026-12-06）
    - [x] 英3：英語 About me を日本語と同じ構成に（Career / Education & Degree / Fellowships &
          Scholarships / Awards 全35件 / Committees / Outreach / Skills & Hobbies / Languages）。
          未訳分は英訳しユーザー確認済み。受賞の表は日本語版に合わせ賞金額なし（公開サイトで確認済み 2026-12-06）
  - [x] プロフィール修正（2026-12-07）：興味関心・学歴（GPA 削除、ロボティクス学科）・学位取得「2026年」・
        キーワードから基盤モデル削除（日英とも）
  - [x] 主要論文の入れ替え（2026-12-07）：8本を `featured: true` ＋ `home_order: 1〜8` で表示。
        ホームの publication ブロックは `sort_by: home_order` / `sort_ascending: true`
        （`weight` は業績一覧の並びに影響するので使わない）。新規4本（IEEE Access 2025, Advanced Robotics 2026,
        ALR 2026 ×2）を追加。公開サイトで順番を確認済み
  - [x] 段階C 日本語（2026-12-07）：`content/ja/publications.md` を researchmap から作成（82件、種類別・新しい順、
        accepted は「（採録決定）」、🏆 受賞注記はユーザー確認済み）。
        API `https://api.researchmap.jp/shoichi_hasegawa/{published_papers,presentations,misc}?limit=1000`
  - [x] 文献表記（2026-12-07）：全 publication の `publication_short` を空に（citation 表示は short を優先するため）。
        `layouts/partials/page_metadata_authors.html`（テーマ部品の上書き）で、英語タイトルの論文では本人を
        プロフィールの `citation_name`（Shoichi Hasegawa）で表示。公開サイトで確認済み
  - [x] 共著者をフルネームに（英語論文14本、researchmap 表記）。About me 受賞表の「対象」追加
        （HSR優秀発表賞2025・ロボカップ研究賞2024/2023・HSR優秀論文賞2023、日英）。公開サイトで確認済み（2026-12-07）
  - [x] 段階C 英語（2026-12-07）：`content/en/publications.md` を日本語版と同じ7区分・82件で作成。
        日本語業績は英訳＋"(in Japanese)"、著者名は「名 姓」。英訳タイトルは researchmap の英語表記 →
        About me 受賞表の英訳 → 新規英訳の順で採用し、新規英訳・人名の読みはユーザー確認済み。
        日本語版の「場所概要」→「場所概念」の誤記も修正
    - 今後 `content/ja/about.md` / `publications.md` を更新したら `content/en/` 側も同じように更新する
  - [x] ホーム・About の調整（2026-12-07、公開サイトで確認済み）
    - X を `https://x.com/HasegawaShoichi` に、「京都大学 情報学研究科」表記に、Link の所属研究室は京大谷口研のみ。
      Link とホームのアイコンに Speaker Deck を追加（アイコンは `assets/media/icons/brands/speaker-deck.svg`、Simple Icons）
    - ホームの学歴に研究室・指導教員（プロフィールの `education[].lab`、Markdown）、所属の下に谷口研ロゴ
      （`affiliation_logos`）。テーマ部品の上書き `layouts/partials/blox/resume-biography-3.html`
    - ロゴは `static/media/logos/`。学外活動（OIT-RITS, RPATH）は本文の HTML で、研究プロジェクトのカードは
      各ページの `logo:`（`layouts/partials/views/card.html` の上書き。featured 画像は正方形に切り抜かれ SVG も不可のため）
    - 学外活動をホームの主要論文の下へ移動し、メニューに追加（`/#activities`、研究プロジェクトの次）
    - About me の受賞は代表10件（「主な受賞」）、全35件は業績詳細の末尾（`## 受賞 {#awards}`）。
      SMC 2024 に 1/755、SII 2023 Best Paper に 1/187 を付記

  - [x] 学術・社会貢献活動とブログ（2026-12-12、公開サイトで確認済み）：About me の「社会貢献活動」を業績詳細の末尾
        （`## 社会貢献活動 {#outreach}`）へ移動。About me に「🤝 学術貢献活動」（査読先を件数付きで／OS・研究会・イベントの企画）、
        その他の学術貢献は業績詳細の `## 学術貢献活動 {#contributions}`。API は `academic_contribution` / `social_contribution`。
        Blog に日英併記の3記事（`content/en/post/si2026-organized-session`、`si2026-poster-murata`、`jsai-journal-sugiyama-accepted`）

## 次にやること
- Phase 6 段階3（研究テーマ）：ユーザーから中身を受け取ってから。先に段階4（業績詳細）でも可。
  日本語と英語（`content/en/research/` など）の両方に入れる。

### Todo（2026-12-07 ユーザーから受領。日英とも）
- [x] ホーム上部の背景を明るめに（2026-12-07、公開サイトで確認済み）：淡い水色の
      `assets/media/stacked-peaks-light.svg`、`css_class: dark` を外した（日英）。ダークモードは
      上書き部品 `resume-biography-3.html` 内の `<style>` で紺（`static/media/stacked-peaks-navy.svg`）に差し替え
- [ ] 研究について：内容が決まり次第修正
- [ ] お知らせ：弓削田論文採択の記事を追加（SI2026 の OS・SI2026 のポスター発表・杉山論文採択は 2026-12-12 に記事化済み。
      ホームは3件表示なので IRC は押し出されて非表示に）
- [ ] 研究テーマ：内容が決まり次第追記・修正
- [ ] 研究プロジェクト：内容が決まり次第追記・修正
- [ ] リソース、Link：内容が決まり次第追記・修正
- [ ] 研究のデモ動画や概要図を用意
- [ ] 主要論文に「1分で読める概要」を記載
- [ ] CV 追加

## メモ
- この PC には Python / Node が無い。ファイル加工は Edit ツールか Perl を使う。
- build-check の notice の `ja=` / `ja_pub` / `ja_papers` は旧配置（日本語が `/ja/`）前提の集計。
  今は `total` と `en_papers`（= ルートのホームに出る論文数）を見る。必要なら集計式を直す。
- build-check の notice は GitHub API（公開リポジトリなので認証不要）で取れる：
  `actions/runs?head_sha=...` → `runs/{id}/jobs` → `check-runs/{job_id}/annotations`。
  英1 時点の値：total=127、en_papers=13。
- GitHub API は認証なしだと 1 時間 60 回まで。until ループでポーリングしすぎると止まる。
  反映確認は公開サイトを直接 curl するほうが確実。
- collection ブロックの `archive.link` も言語接頭辞なしで書く（英語では `/en/` が付く。確認済み）。
- テーマの CSS はビルド済みなので、上書き部品ではテーマ未使用の Tailwind クラスに頼らずインライン style を使う。
- 受賞を追加するときは About の「主な受賞」と業績詳細の「受賞」の両方（日英）を確認する。
- エイリアスは書いたとおりの絶対パスで出る（マルチホストでないので言語接頭辞は付かない）。英語は `/en/...` と書く。

## 保留・見送り
- Hugo 本体（0.136.5）やテーマ（blox-tailwind 0.3.1）の更新：表示崩れリスクがあるため Phase 5 では対象外。
- `blox-plugin-netlify` モジュール（`module.yaml` / `go.mod`）は残置。外すならビルド確認が必要。
