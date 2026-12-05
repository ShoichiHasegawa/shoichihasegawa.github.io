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
        Probabilistic Generative Models, Foundation Models,   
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
      title: '📜 Representative Papers'
      subtitle: ''
      text: |
        Full Publications (<a href="https://scholar.google.com/citations?user=KPxSCJUAAAAJ&hl=en&authuser=1">Google Scholar</a> and <a href="https://researchmap.jp/shoichi_hasegawa">Researchmap</a>) is here.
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
      title: 'Experience'
      subtitle: ''
      text: |
        ### 🏢 Employments
        - Ritsumeikan Global Innovation Research Organization, Ritsumeikan University, Shiga.
          - Senior Researcher (Oct. 2026 - Present)
        - Graduate School of Informatics, Kyoto University, Kyoto.
          - Assistant Technical Staff (May 2026 - Present)
        - Ritsumeikan Global Innovation Research Organization, Ritsumeikan University, Shiga.
          - Research Assistant (Jan. 2026 - Sep. 2026)
        - Research Organization of Science and Technology, Ritsumeikan University, Shiga.
          - Research Assistant (Apr. 2023 - Dec. 2025)
        - Ritsumeikan Global Innovation Research Organization, Ritsumeikan University, Shiga.
          - Research Assistant (Apr. 2022 - Mar. 2023)
        - OMRON Corporation, Kyoto.
          - Research Internship (Feb. 2021 - Mar. 2021)
    
    design:
      columns: '1'
      spacing:
        # Customize the section spacing. Order is top, right, bottom, left.
        padding: ['80px', '0px', '20px', '0px']
  
  - block: markdown
    id: prize
    content:
      title: '🏆 Representative Awards'
      subtitle: ''
      text: |
        1. <div style="font-size: 0.8em"><a href="http://www.em.ci.ritsumei.ac.jp/jp/information/detail/1991096/">Best Paper Award (IRC 2024)</a>, <strong>💰500 USD</strong>, Dec. 2024.</div>
        1. <div style="font-size: 0.8em"><a href="https://www.ritsumei.ac.jp/ru_gr/g-career/news/detail/?id=44">Excellence Award, Ritsumeikan University Graduate School Research Proposal Contest 2024</a>, <strong>💰20K JPY</strong>, Oct. 2024.</div>
        1. <div style="font-size: 0.8em"><a href="https://www.ieeesmc.org/about-smcs/awards/franklin-v-taylor-memorial-award/">Best Paper Award (SMC 2024)</a>, <strong>💰500 USD</strong>, Oct. 2024.</div>
        1. <div style="font-size: 0.8em"><a href="https://robogaku.jp/news/2024/award2024/ac-kengi.html">5th Outstanding Research and Technology Award, The Robotics Society of Japan (RSJ)</a>, Sep. 2024.</div>
        1. <div style="font-size: 0.8em"><a href="http://www.em.ci.ritsumei.ac.jp/jp/information/detail/1646957/">Encouragement Award, SICE Kansai Chapter</a>, <strong>💰20K JPY</strong>, Jan. 2024.</div>
        1. <div style="font-size: 0.8em"><a href="http://www.em.ci.ritsumei.ac.jp/jp/information/detail/1593684/">Excellence Award, 4th Tome R&D Young Researcher Paper Prize</a>, <strong>💰100K JPY</strong>, Nov. 2023.</div>
        1. <div style="font-size: 0.8em"><a href="https://www.ritsumei.ac.jp/data.jsp?database=R109gcNews&id=328">Grand Prize, Ritsumeikan University Graduate School Research Proposal Contest 2023</a>, <strong>💰50K JPY</strong>, Nov. 2023.</div>
        1. <div style="font-size: 0.8em"><a href="https://www.ritsumei.ac.jp/news/detail/?id=3079">1st Place, RoboCup Japan Open 2022 @Home DSPL Technical Challenge</a>, Mar. 2023.</div>
        1. <div style="font-size: 0.8em"><a href="https://www.ritsumei.ac.jp/news/detail/?id=3011">Best Paper Award (SII 2023)</a>, <strong>💰1000 USD</strong>, Jan. 2023.</div>
        1. <div style="font-size: 0.8em"><a href="https://www.ritsumei.ac.jp/news/detail/?id=3011">SICE International Young Authors Award (SII 2023)</a>, <strong>💰1000 USD</strong>, Jan. 2023.</div>
        1. <div style="font-size: 0.8em"><a href="http://www.em.ci.ritsumei.ac.jp/jp/information/detail/1266730/">SCREEN Award, Kyoto Qualia Forum 2022 Doctoral Career Messe KYOTO</a>, Nov. 2022.</div>
        1. <div style="font-size: 0.8em"><a href="https://www.ritsumei.ac.jp/news/detail/?id=2328">WRS Executive Committee Chair's Award, World Robot Summit 2020 Service Category Partner Robot Challenge (Real Space)</a>, Sep. 2021.</div>
        1. <div style="font-size: 0.8em"><a href="https://rits-kiyukai.com/%E6%A9%9F%E5%8F%8B%E4%BC%9A%E3%83%8B%E3%83%A5%E3%83%BC%E3%82%B9%E3%83%87%E3%82%B8%E3%82%BF%E3%83%AB%E7%89%88%E7%AC%AC98%E5%9B%9E%E2%91%A1%E3%80%8C2019%E5%B9%B4%E5%BA%A6%E6%A9%9F%E5%8F%8B%E4%BC%9A/">Kiyukai Award, Ritsumeikan University Kiyukai (Mechanical Engineering and Robotics Alumni Association)</a>, Mar. 2020.</div>

            
    design:
      columns: '1'
      spacing:
        # Customize the section spacing. Order is top, right, bottom, left.
        padding: ['80px', '0px', '20px', '0px']

  - block: markdown
    id: fellowships
    content:
      title: '🎓 Fellowships & Scholarships'
      subtitle: ''
      text: |
        ### Fellowships
        1. <div style="font-size: 0.8em">Ritsumeikan Advanced Research Academy (RARA) Student Fellowship Program (RARA×SPRING) (JST Support for Pioneering Research Initiated by the Next Generation), <strong>💰180K JPY/month</strong>, Apr. 2024 - Mar. 2025.</div>
        1. <div style="font-size: 0.8em">Ritsumeikan University NEXT Fellowship Program (MEXT Fellowship Program for Science and Technology Innovation), <strong>💰180K JPY/month</strong>, Apr. 2022 - Mar. 2024.</div>

        ### Scholarships
        1. <div style="font-size: 0.8em"><a href="https://www.ritsumei.ac.jp/ru_gr/g-career/fellow/doctor/article.html/?id=2">Ritsumeikan University Graduate School Doctoral Research Encouragement Scholarship B 2024 (half tuition waiver)</a>, <strong>💰250K JPY</strong>, Jul. 2024.</div>
        1. <div style="font-size: 0.8em"><a href="https://www.ritsumei.ac.jp/ru_gr/g-career/fellow/master/article.html/?id=48">Ritsumeikan University Graduate School Academic Excellence Scholarship for Second-Year Students 2021 (top 25%)</a>, <strong>💰450K JPY</strong>, May. 2021.</div>
        1. <div style="font-size: 0.8em"><a href="https://www.ritsumei.ac.jp/ru_gr/g-career/fellow/master/article.html/?id=50">Ritsumeikan University Graduate School Academic Excellence Scholarship for First-Year Students 2020 (top 25% of entrants)</a>, <strong>💰450K JPY</strong>, May. 2020.</div>
        1. <div style="font-size: 0.8em"><a href="https://www.ritsumei.ac.jp/scholarship/curriculum/#curriculum01">Saionji Memorial Scholarship, Fall 2018 (Academic Excellence, top 2%)</a>, <strong>💰300K JPY</strong>, Oct. 2018.</div>
        1. <div style="font-size: 0.8em"><a href="https://www.ritsumei.ac.jp/scholarship/curriculum/#curriculum01">Saionji Memorial Scholarship, 2016 (Academic Excellence, top 2%)</a>, <strong>💰300K JPY</strong>, Apr. 2017.</div>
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
      title: 💻 Skills & Certifications
      username: admin
    design:
      show_skill_percentage: false
      spacing:
        # Customize the section spacing. Order is top, right, bottom, left.
        padding: ['80px', '0px', '40px', '0px']
  - block: resume-languages
    content:
      title: 💬 Languages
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
