---
# Leave the homepage title empty to use the site title
title: ""
date: 2022-10-24
type: landing
aliases:
  - /ja/

design:
  # Default section spacing
  spacing: "6rem"

sections:
  - block: resume-biography-3
    content:
      # Choose a user profile to display (a folder name within `content/authors/`)
      username: admin
      text: ""
      # Show a call-to-action button under your biography? (optional)
      button:
        text: CV をダウンロード
        url: /uploads/resume.pdf
    design:
      css_class: dark
      background:
        color: black
        image:
          # Add your image background to `assets/media/`.
          filename: stacked-peaks.svg
          filters:
            brightness: 1.0
          size: cover
          position: center
          parallax: false
  - block: markdown
    content:
      title: '📚 研究について'
      subtitle: ''
      text: |-
        <u><strong>長谷川翔一</strong></u>と申します．  
        私は家庭用サービスロボットにおけるマルチモーダル言語理解に関心を持っています．
        現在は記号創発ロボティクスの枠組みに基づき、空間の意味理解技術と大規模言語モデルの知識を活用しながら、家庭内で人間の生活を支援するロボットの研究に取り組んでいます．
        立命館グローバル・イノベーション研究機構の専門研究員として、<a href="https://avatar-ss.org/">石黒浩ムーンショット</a>，<a href="https://www.ritsumei.ac.jp/rgiro/project/fourth/sato/">R-GIRO (記号創発システム科学創成)</a>，<a href="https://xtech.nikkei.com/atcl/nxt/mag/rob/18/00003/00123/">HSRT-X (東京大学松尾研主導)</a>に参画しています．
        最終的には、「家族の一員のように人と関わる家庭用サービスロボット（ドラえもん）」の実現を目指しています．

        <u><strong>キーワード</strong></u>:  
        家庭用サービスロボット，マルチモーダル言語理解，確率的生成モデル，  
        記号創発ロボティクス

    design:
      columns: '1'
  # - block: markdown
  #   id: publications
  #   content:
  #     title: '💪 Recent Publications'
  #     text: |
  #       1. <div style="font-size: 0.8em">遠藤純音, <u><strong>長谷川翔一</strong></u>, 中田友貴, 杉山滉平, 谷口彰, 上川多恵子, 安田裕子, 谷口忠大 "大規模言語モデルを活用した複線径路等至性モデリングのための図生成システムの開発," <strong>第4回TEAと質的探究学会</strong>, 2025, accepted. </div>
  #       1. <div style="font-size: 0.8em">L. El Hafi, K. Onishi, <u><strong>S. Hasegawa</strong></u>, A. Oyama, T. Ishikawa, M. Osada, C. Tornberg, R. Kado, K. Murata, S. Hashimoto, S. Carrera Villalobos, A. Taniguchi, GA. Garcia Ricardez, Y. Hagiwara, T. Aoki, K. Iwata, T. Horii, Y. Horikawa, T. Miyashita, T. Taniguchi, H. Ishiguro, "Public Evaluation on Potential Social Impacts of Fully Autonomous Cybernetic Avatars for Physical Support in Daily-Life Environments: Large-Scale Demonstration and Survey at Avatar Land," <strong>IEEE International Conference on Advanced Robotics and its Social Impacts (ARSO)</strong>, 2025, accepted. </div>
      # filters:
      #   folders:
      #     - publication
      #   exclude_featured: false
    # design:
    #   view: citation
  # - block: collection
  #   id: talks
  #   content:
  #     title: Recent & Upcoming Talks
  #     filters:
  #       folders:
  #         - event
  #   design:
  #     view: article-grid
  #     columns: 1
  - block: collection
    id: news
    content:
      title:  '🚀 お知らせ'
      subtitle: ''
      text: ''
      # Page type to display. E.g. post, talk, publication...
      page_type: post
      # Choose how many pages you would like to display (0 = all pages)
      count: 3
      # Filter on criteria
      filters:
        author: ""
        category: ""
        tag: ""
        exclude_featured: false
        exclude_future: false
        exclude_past: false
        publication_type: ""
      # Choose how many pages you would like to offset by
      offset: 0
      # Page order: descending (desc) or ascending (asc) date.
      order: desc
      archive:
        enable: true
        text: すべてのお知らせ
    design:
      # Choose a layout view
      view: date-title-summary
      # Reduce spacing
      spacing:
        padding: [0, 0, 0, 0]

  - block: collection
    id: research
    content:
      title: '🔬 主な研究テーマ'
      subtitle: ''
      text: ''
      count: 0
      filters:
        folders:
          - research
      order: desc
      archive:
        enable: true
        text: 研究テーマの詳細
    design:
      view: card
      columns: '1'

  - block: collection
    id: projects
    content:
      title: '🧩 研究プロジェクト'
      subtitle: ''
      text: ''
      count: 0
      filters:
        folders:
          - projects
      order: desc
      archive:
        enable: true
        text: 研究プロジェクトの詳細
    design:
      view: card
      columns: '1'

  - block: collection
    id: publications
    content:
      title: '📜 主要論文'
      subtitle: ''
      text: |
        全業績は <a href="https://scholar.google.com/citations?user=KPxSCJUAAAAJ&hl=ja">Google Scholar</a> と <a href="https://researchmap.jp/shoichi_hasegawa">Researchmap</a> をご覧ください．
      count: 0
      filters:
        folders:
          - publication
        featured_only: true
      sort_by: home_order
      sort_ascending: true
      archive:
        enable: true
        link: /publications/
        text: 業績詳細を見る
    design:
      view: citation
      columns: '1'
      spacing:
        # Customize the section spacing. Order is top, right, bottom, left.
        padding: ['80px', '0px', '20px', '0px']
  - block: markdown
    id: activities
    content:
      title: '🤝 学外活動'
      subtitle: ''
      text: |-
        <div style="display: flex; align-items: center; gap: 1.25rem; margin-bottom: 1.5rem;">
          <a href="https://sites.google.com/em.ci.ritsumei.ac.jp/oit-rits-wrs2020/%E3%83%9B%E3%83%BC%E3%83%A0?authuser=0" target="_blank" rel="noopener" style="flex-shrink: 0; background: #fff; border-radius: 0.5rem; padding: 0.25rem;"><img src="/media/logos/oitrits_logo.png" alt="OIT-RITS" style="width: 88px; height: 88px; object-fit: contain; margin: 0;"></a>
          <div><strong><a href="https://sites.google.com/em.ci.ritsumei.ac.jp/oit-rits-wrs2020/%E3%83%9B%E3%83%BC%E3%83%A0?authuser=0" target="_blank" rel="noopener">OIT-RITS</a></strong>：大阪工業大学と立命館大学の合同チームです。RoboCup@Home をはじめとするサービスロボット競技会に出場しています。</div>
        </div>
        <div style="display: flex; align-items: center; gap: 1.25rem; margin-bottom: 1.5rem;">
          <a href="https://web.rpath-org.workers.dev/ja/" target="_blank" rel="noopener" style="flex-shrink: 0; background: #fff; border-radius: 0.5rem; padding: 0.25rem;"><img src="/media/logos/rpath_logo.png" alt="RPATH" style="width: 88px; height: 88px; object-fit: contain; margin: 0;"></a>
          <div><strong><a href="https://web.rpath-org.workers.dev/ja/" target="_blank" rel="noopener">RPATH</a></strong>：立命館大学発の Physical AI コミュニティで、代表を務めています。LT会・論文輪読会・実機ハンズオン・ロボット開発プロジェクトを通じて、所属や学年を問わず動くものづくりに取り組んでいます。</div>
        </div>
    design:
      columns: '1'
  # - block: resume-awards
  #   id: awards
  #   content:
  #     title: 🏆 Awards
  #     username: admin
  #   design:
  #     spacing:
  #       # Customize the section spacing. Order is top, right, bottom, left.
  #       padding: ['80px', '0px', '20px', '0px']
  # - block: markdown
  #   content:
  #     title: '📰 Misc'
  #     subtitle: ''
  #     text: |
  #       - <div style="font-size: 0.8em">長谷川 翔一, 牧原 昂志, パドマナバン シッダート, 若林 勇太, "学生編集委員会取材企画：人が"こころ''を感じる気の利いたロボットの実現を目指して,"日本ロボット学会誌, vol.42, no.3, pp.247-252, 2024年4月,　<a href="https://www.jstage.jst.go.jp/article/jrsj/42/3/42_42_247/_article/-char/ja/">pdf</a>.</div>
  #       - <div style="font-size: 0.8em">長谷川 翔一, "第41回日本ロボット学会学術講演会レポート（オーガナイズドセッション：基盤モデルの実ロボット応用（2/3））,"日本ロボット学会誌, vol.42, no.1, pp.48-49, 2024年1月,　<a href="https://www.jstage.jst.go.jp/article/jrsj/42/1/42_42_48/_article/-char/ja/">pdf</a>.</div>
        
  #   design:
  #     columns: '1'
  #     spacing:
  #       # Customize the section spacing. Order is top, right, bottom, left.
  #       padding: ['80px', '0px', '40px', '0px']
---
#   - block: cta-card
#     demo: true # Only display this section in the Hugo Blox Builder demo site
#     content:
#       title: 👉 Build your own academic website like this
#       text: |-
#         This site is generated by Hugo Blox Builder - the FREE, Hugo-based open source website builder trusted by 250,000+ academics like you.

#         <a class="github-button" href="https://github.com/HugoBlox/hugo-blox-builder" data-color-scheme="no-preference: light; light: light; dark: dark;" data-icon="octicon-star" data-size="large" data-show-count="true" aria-label="Star HugoBlox/hugo-blox-builder on GitHub">Star</a>

#         Easily build anything with blocks - no-code required!
        
#         From landing pages, second brains, and courses to academic resumés, conferences, and tech blogs.
#       button:
#         text: Get Started
#         url: https://hugoblox.com/templates/
#     design:
#       card:
#         # Card background color (CSS class)
#         css_class: "bg-primary-700"
#         css_style: ""
# ---
