<!-- ═══════════════════════ BANNER (Light / Dark) ═══════════════════════ -->
<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://capsule-render.vercel.app/api?type=waving&color=0:1A1A2E,50:EF93C4,100:FF69B4&height=220&section=header&text=Welcome%20to%20my%20GitHub&fontSize=42&fontColor=FFFFFF&animation=fadeIn&fontAlignY=38" />
    <source media="(prefers-color-scheme: light)" srcset="https://capsule-render.vercel.app/api?type=waving&color=0:F8BBD0,50:EF93C4,100:FF69B4&height=220&section=header&text=Welcome%20to%20my%20GitHub&fontSize=42&fontColor=FFFFFF&animation=fadeIn&fontAlignY=38" />
    <img alt="Banner" width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:F8BBD0,50:EF93C4,100:FF69B4&height=220&section=header&text=Welcome%20to%20my%20GitHub&fontSize=42&fontColor=FFFFFF&animation=fadeIn&fontAlignY=38" />
  </picture>
</div>

<!-- ═══════════════════════ TITLE ═══════════════════════ -->
<h1 align="center">Hey there, I'm [SHAIK MOHAMMAD FIROZ ANSARI] 👋</h1>

<!-- ═══════════════════════ TYPING ANIMATION ═══════════════════════ -->
<p align="center">
  <a href="https://git.io/typing-svg">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=24&pause=1000&color=FF69B4&center=true&vCenter=true&width=650&lines=Full+Stack+Developer+%F0%9F%92%BB;Laravel+%7C+PHP+%7C+Java+%7C+Python;CSE+(AI)+Graduate+%F0%9F%8E%93;Building+clean+%26+scalable+web+apps+%E2%9C%A8" alt="Typing SVG" />
  </a>
</p>

<!-- ═══════════════════════ BADGES ═══════════════════════ -->
<p align="center">
  <a href="https://github.com/[firozuu]?tab=followers">
    <img src="https://img.shields.io/github/followers/[firozuu]?label=Followers&style=for-the-badge&color=FF69B4&labelColor=1A1A2E&logo=github&logoColor=F8BBD0" alt="Followers" />
  </a>
  <a href="https://github.com/[firozuu]?tab=repositories">
    <img src="https://img.shields.io/github/stars/[firozuu]?affiliations=OWNER&label=Stars&style=for-the-badge&color=EF93C4&labelColor=1A1A2E&logo=github&logoColor=F8BBD0" alt="Stars" />
  </a>
  <img src="https://komarev.com/ghpvc/?username=[firozuu]&label=Profile%20Views&color=ff69b4&style=for-the-badge&labelColor=1A1A2E" alt="Profile Views" />
</p>

<br />

<!-- ═══════════════════════ ABOUT ME ═══════════════════════ -->
<h2 align="center">🌸 About Me</h2>

<div align="center">
<table>
  <tr>
    <td width="65%" valign="middle">

- 💻 **[Jr. Developer]** at **[MR Innovative Technologies]**
- 🎓 **[B.Tech in CSE (AI)]** — **[Tirumala Institute of Technology And Sciences]**
- 🌱 Currently learning **[Spring Boot, System Design & Cloud]**
- 🚀 Working on **[Full-stack web apps with Laravel & React]**
- 🔐 Interested in **[Web Development, AI/ML & Cyber Security]**
- 🤝 Open to collaborate on **[Open-source & web projects]**
- 📫 Reach me at **[your.email@example.com]**
- ⚡ Fun fact: **[Your fun fact here]**

    </td>
    <td width="35%" align="center" valign="middle">
      <img src="[https://your-image-or-gif-url.gif]" alt="Developer illustration" width="100%" />
    </td>
  </tr>
</table>
</div>

<br />

<!-- ═══════════════════════ TECH STACK ═══════════════════════ -->
<h2 align="center">🛠️ Tech Stack</h2>

<p align="center">
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=python,java,php,laravel,js,react,nodejs,django,html,css,bootstrap,mysql,git,github,vscode,linux&perline=8" alt="Tech Stack" />
  </a>
</p>

<br />

<!-- ═══════════════════════ GITHUB STATS ═══════════════════════ -->
<h2 align="center">📊 GitHub Stats</h2>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=[firozuu]&theme=dark&hide_border=true&background=00000000&ring=EF93C4&fire=FF69B4&currStreakNum=FF69B4&currStreakLabel=EF93C4&sideNums=F8BBD0&sideLabels=EF93C4&dates=F8BBD0&stroke=EF93C4" alt="GitHub Streak" width="85%" />
</p>

<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=[firozuu]&bg_color=00000000&color=F8BBD0&line=FF69B4&point=EF93C4&area=true&area_color=EF93C4&title_color=FF69B4&hide_border=true&radius=12" alt="Activity Graph" width="95%" />
</p>

<br />

<!-- ═══════════════════════ CONTRIBUTION SNAKE ═══════════════════════ -->
<h2 align="center">🐍 Contribution Snake</h2>

<!--
  ⚙️ GitHub Action setup — create: .github/workflows/snake.yml in your [firozuu]/[firozuu] repo

  name: Generate Snake
  on:
    schedule:
      - cron: "0 */12 * * *"
    workflow_dispatch:
    push:
      branches: [main]
  permissions:
    contents: write
  jobs:
    generate:
      runs-on: ubuntu-latest
      steps:
        - uses: Platane/snk@v3
          with:
            github_user_name: ${{ github.repository_owner }}
            outputs: |
              dist/github-snake.svg?color_snake=#FF69B4&color_dots=#FCE4EC,#F8BBD0,#EF93C4,#F06292,#FF69B4
              dist/github-snake-dark.svg?palette=github-dark&color_snake=#FF69B4&color_dots=#2A1A24,#F8BBD0,#EF93C4,#F06292,#FF69B4
        - uses: crazy-max/ghaction-github-pages@v4
          with:
            target_branch: output
            build_dir: dist
          env:
            GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
-->

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/[firozuu]/[firozuu]/output/github-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/[firozuu]/[firozuu]/output/github-snake.svg" />
    <img alt="Contribution Snake" src="https://raw.githubusercontent.com/[firozuu]/[firozuu]/output/github-snake.svg" width="95%" />
  </picture>
</p>

<br />

<!-- ═══════════════════════ CONNECT ═══════════════════════ -->
<h2 align="center">💌 Connect With Me</h2>

<p align="center">
  <a href="https://linkedin.com/in/[your-linkedin]">
    <img src="https://img.shields.io/badge/LinkedIn-FF69B4?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="https://x.com/[your-x-handle]">
    <img src="https://img.shields.io/badge/X-EF93C4?style=for-the-badge&logo=x&logoColor=white" alt="X" />
  </a>
  <a href="https://instagram.com/[your-instagram]">
    <img src="https://img.shields.io/badge/Instagram-FF69B4?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram" />
  </a>
  <a href="https://tiktok.com/@[your-tiktok]">
    <img src="https://img.shields.io/badge/TikTok-EF93C4?style=for-the-badge&logo=tiktok&logoColor=white" alt="TikTok" />
  </a>
  <a href="https://youtube.com/@[your-youtube]">
    <img src="https://img.shields.io/badge/YouTube-FF69B4?style=for-the-badge&logo=youtube&logoColor=white" alt="YouTube" />
  </a>
  <a href="mailto:[your.email@example.com]">
    <img src="https://img.shields.io/badge/Email-EF93C4?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
</p>

<br />

<!-- ═══════════════════════ FOOTER ═══════════════════════ -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:F8BBD0,50:EF93C4,100:FF69B4&height=130&section=footer&text=Thanks%20for%20visiting!%20💖&fontSize=26&fontColor=FFFFFF&fontAlignY=70" width="100%" alt="Footer" />
</p>
