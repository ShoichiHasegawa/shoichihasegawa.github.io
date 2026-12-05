---
# Leave the homepage title empty to use the site title
title: ""
date: 2022-10-24
type: landing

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
      title: '📚 研究内容'
      subtitle: ''
      text: |-
        <u><strong>長谷川翔一</strong></u>と申します．  
        私は家庭用サービスロボットにおけるマルチモーダル言語理解に関心を持っています．
        現在は記号創発ロボティクスの枠組みに基づき、空間の意味理解技術と大規模言語モデルの知識を活用しながら、家庭内で人間の生活を支援するロボットの研究に取り組んでいます．
        立命館大学の博士課程に在籍し、<a href="https://avatar-ss.org/">石黒浩ムーンショット</a>，<a href="https://www.ritsumei.ac.jp/rgiro/project/fourth/sato/">R-GIRO (記号創発システム科学創成)</a>，<a href="https://xtech.nikkei.com/atcl/nxt/mag/rob/18/00003/00123/">HSRT-X (東京大学松尾研主導)</a>に参画しています．
        最終的には、「家族の一員のように人と関わる家庭用サービスロボット（ドラえもん）」の実現を目指しています．

        <u><strong>キーワード</strong></u>:  
        家庭用サービスロボット，マルチモーダル言語理解，確率的生成モデル，  
        基盤モデル，記号創発ロボティクス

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
      title:  '🚀 最近のニュース'
      subtitle: ''
      text: ''
      # Page type to display. E.g. post, talk, publication...
      page_type: post
      # Choose how many pages you would like to display (0 = all pages)
      count: 5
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
    design:
      # Choose a layout view
      view: date-title-summary
      # Reduce spacing
      spacing:
        padding: [0, 0, 0, 0]
    
  - block: collection
    id: publications
    content:
      title: '📜 代表論文'
      subtitle: ''
      text: |
        全業績は <a href="https://scholar.google.com/citations?user=KPxSCJUAAAAJ&hl=ja">Google Scholar</a> と <a href="https://researchmap.jp/shoichi_hasegawa">Researchmap</a> をご覧ください．
      count: 0
      filters:
        folders:
          - publication
        featured_only: true
      order: desc
    design:
      view: citation
      columns: '1'
      spacing:
        # Customize the section spacing. Order is top, right, bottom, left.
        padding: ['80px', '0px', '20px', '0px']
  # - block: resume-awards
  #   id: awards
  #   content:
  #     title: 🏆 Awards
  #     username: admin
  #   design:
  #     spacing:
  #       # Customize the section spacing. Order is top, right, bottom, left.
  #       padding: ['80px', '0px', '20px', '0px']
  - block: markdown
    id: experience
    content:
      title: '職歴'
      subtitle: ''
      text: |
        ### 🏢 職歴
        - 立命館大学総合科学技術研究機構, 滋賀
          - リサーチアシスタント (2023年4月 - 現在)
        - 立命館大学グローバルイノベーション機構, 滋賀
          - リサーチアシスタント (2022年4月 - 2023年3月)
        - オムロン株式会社, 京都
          - 研究インターンシップ (2021年2月 - 2021年3月)
    
    design:
      columns: '1'
      spacing:
        # Customize the section spacing. Order is top, right, bottom, left.
        padding: ['80px', '0px', '20px', '0px']
  
  - block: markdown
    id: prize
    content:
      title: '🏆 主な受賞'
      subtitle: ''
      text: |
        1. <div style="font-size: 0.8em"><a href="http://www.em.ci.ritsumei.ac.jp/jp/information/detail/1991096/">Best Paper Award (IRC 2024)</a>, <strong>💰500 USD</strong>, 2024年12月</div>
        1. <div style="font-size: 0.8em"><a href="https://www.ritsumei.ac.jp/ru_gr/g-career/news/detail/?id=44">2024年度 立命館大学大学院リサーチプロポーザルコンテスト 優秀賞</a>, <strong>💰2万円</strong>, 2024年10月</div>
        1. <div style="font-size: 0.8em"><a href="https://www.ieeesmc.org/about-smcs/awards/franklin-v-taylor-memorial-award/">Best Paper Award (SMC 2024)</a>, <strong>💰500 USD</strong>, 2024年10月</div>
        1. <div style="font-size: 0.8em"><a href="https://robogaku.jp/news/2024/award2024/ac-kengi.html">日本ロボット学会 第5回 優秀研究・技術賞</a>, 2024年9月</div>
        1. <div style="font-size: 0.8em"><a href="http://www.em.ci.ritsumei.ac.jp/jp/information/detail/1646957/">計測自動制御学会 関西支部 奨励賞</a>, <strong>💰2万円</strong>, 2024年1月</div>
        1. <div style="font-size: 0.8em"><a href="http://www.em.ci.ritsumei.ac.jp/jp/information/detail/1593684/">第4回とめ研究所若手研究者懸賞論文 優秀賞</a>, <strong>💰10万円</strong>, 2023年11月</div>
        1. <div style="font-size: 0.8em"><a href="https://www.ritsumei.ac.jp/data.jsp?database=R109gcNews&id=328">2023年度 立命館大学大学院リサーチプロポーザルコンテスト 大賞</a>, <strong>💰5万円</strong>, 2023年11月</div>
        1. <div style="font-size: 0.8em"><a href="https://www.ritsumei.ac.jp/news/detail/?id=3079">優勝 (RoboCup Japan Open 2022 @Home DSPL Technical Challenge)</a>, 2023年3月</div>
        1. <div style="font-size: 0.8em"><a href="https://www.ritsumei.ac.jp/news/detail/?id=3011">Best Paper Award (SII 2023)</a>, <strong>💰1000 USD</strong>, 2023年1月</div>
        1. <div style="font-size: 0.8em"><a href="https://www.ritsumei.ac.jp/news/detail/?id=3011">SICE International Young Authors Award (SII 2023)</a>, <strong>💰1000 USD</strong>, 2023年1月</div>
        1. <div style="font-size: 0.8em"><a href="http://www.em.ci.ritsumei.ac.jp/jp/information/detail/1266730/">SCREEN賞 (京都クオリアフォーラム2022 博士キャリアメッセ KYOTO)</a>, 2022年11月</div>
        1. <div style="font-size: 0.8em"><a href="https://www.ritsumei.ac.jp/news/detail/?id=2328">WRS実行委員長賞 (World Robot Summit 2020 Service Category Partner Robot Challenge (Real Space))</a>, 2021年9月</div>
        1. <div style="font-size: 0.8em"><a href="https://rits-kiyukai.com/%E6%A9%9F%E5%8F%8B%E4%BC%9A%E3%83%8B%E3%83%A5%E3%83%BC%E3%82%B9%E3%83%87%E3%82%B8%E3%82%BF%E3%83%AB%E7%89%88%E7%AC%AC98%E5%9B%9E%E2%91%A1%E3%80%8C2019%E5%B9%B4%E5%BA%A6%E6%A9%9F%E5%8F%8B%E4%BC%9A/">立命館大学機友会 機友会賞</a>, 2020年3月</div>

            
    design:
      columns: '1'
      spacing:
        # Customize the section spacing. Order is top, right, bottom, left.
        padding: ['80px', '0px', '20px', '0px']

  - block: markdown
    id: fellowships
    content:
      title: '🎓 フェローシップ・奨学金'
      subtitle: ''
      text: |
        ### フェローシップ
        1. <div style="font-size: 0.8em"><a href="">立命館先進研究アカデミー学生フェローシッププログラム（RARA×SPRING）(国立研究開発法人科学技術振興機構(JST) 次世代研究者挑戦的研究プログラム)</a>, <strong>💰月額18万円</strong>, 2024年4月 - 2025年3月</div>
        1. <div style="font-size: 0.8em"><a href="">立命館大学NEXTフェローシップ・プログラム (文部科学省 科学技術イノベーション創出に向けた大学フェローシップ創設事業)</a>, <strong>💰月額18万円</strong>, 2022年4月 - 2024年3月</div>

        ### 奨学金
        1. <div style="font-size: 0.8em"><a href="https://www.ritsumei.ac.jp/ru_gr/g-career/fellow/doctor/article.html/?id=2">2024年度 立命館大学大学院 博士課程後期課程研究奨励奨学金B (学費半額免除)</a>, <strong>💰25万円</strong>, 2024年7月</div>
        1. <div style="font-size: 0.8em"><a href="https://www.ritsumei.ac.jp/ru_gr/g-career/fellow/master/article.html/?id=48">2021年度 立命館大学大学院 2年次対象成績優秀者奨学金 (在学者数上位25%)</a>, <strong>💰45万円</strong>, 2021年5月</div>
        1. <div style="font-size: 0.8em"><a href="https://www.ritsumei.ac.jp/ru_gr/g-career/fellow/master/article.html/?id=50">2020年度 立命館大学大学院 1年次対象成績優秀者奨学金 (入学者数上位25%)</a>, <strong>💰45万円</strong>, 2020年5月</div>
        1. <div style="font-size: 0.8em"><a href="https://www.ritsumei.ac.jp/scholarship/curriculum/#curriculum01">2018年度秋学期 西園寺記念奨学金 (成績優秀者枠 上位2%)</a>, <strong>💰30万円</strong>, 2018年10月</div>
        1. <div style="font-size: 0.8em"><a href="https://www.ritsumei.ac.jp/scholarship/curriculum/#curriculum01">2016年度 西園寺記念奨学金（成績優秀者枠 上位2%)</a>, <strong>💰30万円</strong>, 2017年4月</div>
    design:
      columns: '1'
      # background:
      #   color: 'gray'
      # TODO:
      spacing:
        # Customize the section spacing. Order is top, right, bottom, left.
        padding: ['80px', '0px', '20px', '0px']
  - block: resume-skills
    id: skills
    content:
      title: 💻 スキル・資格
      username: admin
    design:
      show_skill_percentage: false
      spacing:
        # Customize the section spacing. Order is top, right, bottom, left.
        padding: ['80px', '0px', '40px', '0px']
  - block: resume-languages
    content:
      title: 💬 言語
      username: admin
    design:
      spacing:
        # Customize the section spacing. Order is top, right, bottom, left.
        padding: ['10px', '0px', '20px', '0px']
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
