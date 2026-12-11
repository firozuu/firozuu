<!-- ===================================================== -->
<!--                  PROFILE BANNER                       -->
<!-- ===================================================== -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://capsule-render.vercel.app/api?type=waving&color=0:EF93C4,50:F8BBD0,100:FF69B4&height=220&section=header&text=Welcome%20to%20my%20GitHub!&fontSize=40&fontColor=ffffff&fontAlignY=35&animation=fadeIn" />
  <source media="(prefers-color-scheme: light)" srcset="https://capsule-render.vercel.app/api?type=waving&color=0:EF93C4,50:F8BBD0,100:FF69B4&height=220&section=header&text=Welcome%20to%20my%20GitHub!&fontSize=40&fontColor=ffffff&fontAlignY=35&animation=fadeIn" />
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:EF93C4,50:F8BBD0,100:FF69B4&height=220&section=header&text=Welcome%20to%20my%20GitHub!&fontSize=40&fontColor=ffffff&fontAlignY=35&animation=fadeIn" width="100%" alt="Pink GitHub banner"/>
</picture>

<!-- ===================================================== -->
<!--                    INTRODUCTION                       -->
<!-- ===================================================== -->

<div align="center">

# Hey there, I'm SHAIK MOHAMMAD FIROZ ANSARI 👋

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=23&duration=3000&pause=1000&color=EF93C4&center=true&vCenter=true&width=700&lines=Aspiring+Software+Developer+%F0%9F%92%BB;Tech+Enthusiast+%F0%9F%9A%80;Creative+Thinker+%F0%9F%92%A1;Always+Learning%2C+Always+Growing+%F0%9F%8C%B1" alt="Typing SVG"/>

<br/>

[![GitHub followers](https://img.shields.io/github/followers/firozuu?style=for-the-badge&logo=github&color=EF93C4&labelColor=1a1b27)](https://github.com/firozuu)
[![GitHub Stars](https://img.shields.io/github/stars/firozuu?style=for-the-badge&logo=github&color=F8BBD0&labelColor=1a1b27)](https://github.com/firozuu?tab=repositories)
![Profile Views](https://komarev.com/ghpvc/?username=firozuu&style=for-the-badge&color=FF69B4&label=PROFILE+VIEWS)

<br/>

*"Turning ideas into reality, one line of code at a time."*

</div>

---

<!-- ===================================================== -->
<!--                      ABOUT ME                         -->
<!-- ===================================================== -->

<h2 align="center">🌸 About Me</h2>

<table>
<tr>
<td width="65%" valign="middle">

### Hey! I'm SHAIK MOHAMMAD FIROZ ANSARI 👨‍💻

- 🚀 Passionate about technology and innovation.
- 💻 Exploring the world of software development.
- 🌱 Currently learning and improving my technical skills.
- 🎯 Focused on building meaningful projects.
- 💡 Love solving problems and exploring new ideas.
- 🤝 Open to collaborations and exciting opportunities.
- ⚡ Believe in consistency, creativity, and continuous growth.

<br/>

**My Philosophy:**

> Dream big. Stay curious. Keep building. Never stop learning.

</td>

<td width="35%" align="center" valign="middle">

<img src="https://media.giphy.com/media/SWoSkN6DxTszqIKEqv/giphy.gif" width="100%" alt="Developer coding animation"/>

</td>
</tr>
</table>

---

<!-- ===================================================== -->
<!--                     TECH STACK                        -->
<!-- ===================================================== -->

<h2 align="center">🛠️ Tech Stack & Tools</h2>

<div align="center">

### Languages

<img src="https://skillicons.dev/icons?i=html,css,js,ts,python,java,c&theme=light" />

### Frameworks & Libraries

<img src="https://skillicons.dev/icons?i=react,nextjs,nodejs,express,bootstrap,tailwind&theme=light" />

### Databases & Cloud

<img src="https://skillicons.dev/icons?i=mongodb,mysql,firebase,supabase&theme=light" />

### Development Tools

<img src="https://skillicons.dev/icons?i=git,github,vscode,figma,postman,linux&theme=light" />

</div>

---

<!-- ===================================================== -->
<!--                  GITHUB STATISTICS                    -->
<!-- ===================================================== -->

<h2 align="center">📊 GitHub Analytics</h2>

<div align="center">

<img width="49%" src="https://github-readme-stats.vercel.app/api?username=firozuu&show_icons=true&hide_border=true&bg_color=0D1117&title_color=EF93C4&icon_color=FF69B4&text_color=F8BBD0&rank_icon=github" alt="GitHub Stats"/>

<img width="49%" src="https://github-readme-stats.vercel.app/api/top-langs/?username=firozuu&layout=compact&hide_border=true&bg_color=0D1117&title_color=EF93C4&text_color=F8BBD0" alt="Top Languages"/>

<br/><br/>

<img width="75%" src="https://streak-stats.demolab.com?user=firozuu&theme=transparent&hide_border=true&background=0D1117&ring=EF93C4&fire=FF69B4&currStreakLabel=F8BBD0&sideLabels=EF93C4&dates=F8BBD0&currStreakNum=FF69B4&sideNums=FF69B4" alt="GitHub Streak"/>

</div>

---

<!-- ===================================================== -->
<!--                  ACTIVITY GRAPH                       -->
<!-- ===================================================== -->

<h2 align="center">📈 Contribution Activity</h2>

<div align="center">

<img src="https://github-readme-activity-graph.vercel.app/graph?username=firozuu&bg_color=0D1117&color=F8BBD0&line=EF93C4&point=FF69B4&area=true&hide_border=true" width="100%" alt="GitHub Activity Graph"/>

</div>

---

<!-- ===================================================== -->
<!--                 CONTRIBUTION SNAKE                    -->
<!-- ===================================================== -->

<h2 align="center">🐍 My Contribution Journey</h2>

<div align="center">

<img src="https://raw.githubusercontent.com/firozuu/firozuu/output/github-contribution-grid-snake-pink.svg" alt="Contribution Snake Animation" width="100%"/>

</div>

<!--
  IMPORTANT:
  Create a GitHub Actions workflow at:
  .github/workflows/snake.yml

  Use the following workflow to generate the contribution snake.
-->

<details>
<summary>⚙️ Click here to view GitHub Actions workflow</summary>

Create `.github/workflows/snake.yml`:

```yaml
name: Generate Contribution Snake

on:
  schedule:
    - cron: "0 */12 * * *"
  workflow_dispatch:
  push:
    branches:
      - main

jobs:
  generate:
    runs-on: ubuntu-latest
    permissions:
      contents: write

    steps:
      - name: Generate Snake Animation
        uses: Platane/snk@v3
        with:
          github_user_name: ${{ github.repository_owner }}
          outputs: |
            dist/github-contribution-grid-snake.svg
            dist/github-contribution-grid-snake-pink.svg?palette=github-light&color_snake=ff69b4&color_dots=eeeeee,f8bbd0,ef93c4,ff69b4,ec4899

      - name: Deploy to Output Branch
        uses: crazy-max/ghaction-github-pages@v4
        with:
          target_branch: output
          build_dir: dist
