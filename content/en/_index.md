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
        text: Download CV
        url: uploads/resume.pdf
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
      title: '📚 My Research'
      subtitle: ''
      text: |-
        Hi! I'm <u><strong>Shoichi Hasegawa</strong></u>.  
        I'm interested in multimodal language understanding for domestic service robots.
        Currently, I'm conducting research on robots that support human life in the home, based on the framework of symbol emergence in robotics, by leveraging spatial semantic understanding technologies and large language models.
        I'm a Senior Researcher at the Ritsumeikan Global Innovation Research Organization and am involved in the <a href="https://avatar-ss.org/en/index.html">ISHIGURO Project (Moonshot Goal 1)</a>，<a href="https://en.ritsumei.ac.jp/research/r-giro/project/fourth/sato/">R-GIRO (Symbol Emergence Systems Science)</a>，<a href="https://xtech.nikkei.com/atcl/nxt/mag/rob/18/00003/00123/">HSRT-X (Matsuo Lab)</a>.
        My goal is to realize a domestic service robot that interacts with humans like a member of the family—much like "Doraemon."

        <u><strong>Keywords</strong></u>:  
        Domestic Service Robot, Multimodal Language Understanding,   
        Probabilistic Generative Models,   
        Symbol Emergence in Robotics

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
      title:  '🚀 Recent News'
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
        text: All news
    design:
      # Choose a layout view
      view: date-title-summary
      # Reduce spacing
      spacing:
        padding: [0, 0, 0, 0]

  - block: collection
    id: research
    content:
      title: '🔬 Research Themes'
      subtitle: ''
      text: ''
      count: 0
      filters:
        folders:
          - research
      order: desc
      archive:
        enable: true
        text: More on research themes
    design:
      view: card
      columns: '1'

  - block: collection
    id: projects
    content:
      title: '🧩 Research Projects'
      subtitle: ''
      text: ''
      count: 0
      filters:
        folders:
          - projects
      order: desc
      archive:
        enable: true
        text: More on research projects
    design:
      view: card
      columns: '1'

  - block: collection
    id: publications
    content:
      title: '📜 Representative Papers'
      subtitle: ''
      text: |
        Full Publications (<a href="https://scholar.google.com/citations?user=KPxSCJUAAAAJ&hl=en&authuser=1">Google Scholar</a> and <a href="https://researchmap.jp/shoichi_hasegawa">Researchmap</a>) is here.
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
        text: See all publications
    design:
      view: citation
      columns: '1'
      spacing:
        # Customize the section spacing. Order is top, right, bottom, left.
        padding: ['80px', '0px', '20px', '0px']
  - block: markdown
    id: activities
    content:
      title: '🤝 Outside Activities'
      subtitle: ''
      text: |-
        <div style="display: flex; align-items: center; gap: 1.25rem; margin-bottom: 1.5rem;">
          <a href="https://sites.google.com/em.ci.ritsumei.ac.jp/oit-rits-wrs2020/%E3%83%9B%E3%83%BC%E3%83%A0?authuser=0" target="_blank" rel="noopener" style="flex-shrink: 0; background: #fff; border-radius: 0.5rem; padding: 0.25rem;"><img src="/media/logos/oitrits_logo.png" alt="OIT-RITS" style="width: 88px; height: 88px; object-fit: contain; margin: 0;"></a>
          <div><strong><a href="https://sites.google.com/em.ci.ritsumei.ac.jp/oit-rits-wrs2020/%E3%83%9B%E3%83%BC%E3%83%A0?authuser=0" target="_blank" rel="noopener">OIT-RITS</a></strong>: A joint team of Osaka Institute of Technology and Ritsumeikan University that competes in service robot competitions such as RoboCup@Home.</div>
        </div>
        <div style="display: flex; align-items: center; gap: 1.25rem; margin-bottom: 1.5rem;">
          <a href="https://web.rpath-org.workers.dev/en/" target="_blank" rel="noopener" style="flex-shrink: 0; background: #fff; border-radius: 0.5rem; padding: 0.25rem;"><img src="/media/logos/rpath_logo.png" alt="RPATH" style="width: 88px; height: 88px; object-fit: contain; margin: 0;"></a>
          <div><strong><a href="https://web.rpath-org.workers.dev/en/" target="_blank" rel="noopener">RPATH</a></strong>: A Physical AI community founded at Ritsumeikan University, which I lead. Through lightning talks, paper reading groups, hands-on sessions with real robots and robot development projects, members build things that move, regardless of affiliation or year.</div>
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
