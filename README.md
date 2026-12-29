
# 💫 About Me:
## 💻 Junior Frontend Developer | Future Software Engineer
Welcome to my GitHub profile! I'm a passionate developer who loves technology, programming, and building modern web applications.
<h1 align="center">
  Hi, I'm Robel 👋
</h1>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=22&duration=3000&pause=1000&color=00C7FF&center=true&vCenter=true&width=600&lines=Software+Engineer+in+Progress;Front-end+Developer;Learning+AI+%26+Software+Engineering;Building+the+Future+with+Code" />
</p>
- 👨‍💻 I'm learning Frontend Web Development.
- 🌱 Currently improving my JavaScript and React skills.
- 🛠️ I enjoy building projects and solving programming problems.
- 📚 Always learning new technologies and improving my skills.
- 🎯 My ambition is to become a professional Software Engineer.
- 🌍 Dreaming of building innovative technology that helps people around the world.



## 🌐 Socials:
[![LinkedIn](https://img.shields.io/badge/LinkedIn-%230077B5.svg?logo=linkedin&logoColor=white)](https://linkedin.com/in/https://www.linkedin.com/in/robel-gisila-584041456) 

<!-- # 💻 Tech Stack:
![CSS3](https://img.shields.io/badge/css3-%231572B6.svg?style=for-the-badge&logo=css3&logoColor=white) ![HTML5](https://img.shields.io/badge/html5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white) ![JavaScript](https://img.shields.io/badge/javascript-%23323330.svg?style=for-the-badge&logo=javascript&logoColor=%23F7DF1E) ![React](https://img.shields.io/badge/react-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB) ![Git](https://img.shields.io/badge/git-%23F05033.svg?style=for-the-badge&logo=git&logoColor=white) ![GitHub](https://img.shields.io/badge/github-%23121011.svg?style=for-the-badge&logo=github&logoColor=white) -->
#

<h2 align="center">💻 Programming Languages & Tools</h2>

<p align="center">
  <img src="https://skillicons.dev/icons?i=html,css,js,ts,react,tailwind,nodejs,express,mongodb,postgres,git,github,vscode&perline=7" />
</p>

<h3 align="center">Currently Learning</h3>

<p align="center">
  <img src="https://skillicons.dev/icons?i=nextjs,python,typescript,aws,docker&perline=5" />
</p>📊 GitHub Stats:
![](https://github-readme-stats.shion.dev/api?username=programming&theme=dark&hide_border=false&include_all_commits=true&count_private=true)<br/>
![](https://streak-stats.demolab.com/?user=programming&theme=dark&hide_border=false)<br/>
![](https://github-readme-stats.shion.dev/api/top-langs/?username=programming&theme=dark&hide_border=false&include_all_commits=true&count_private=true&layout=compact)

---
[![](https://komarev.com/ghpvc/?username=programming&icon=0&color=0)](https://visitcount.itsvg.in)

<!-- Proudly created with GPRM ( https://gprm.itsvg.in ) -->




name: Generate Snake Animation

on:
  schedule:
    - cron: "0 */24 * * *"
  workflow_dispatch:

permissions:
  contents: write

jobs:
  generate:
    runs-on: ubuntu-latest

    steps:
      - name: Generate Snake
        uses: Platane/snk/svg-only@v3
        with:
          github_user_name: ${{ github.repository_owner }}
          outputs: |
            dist/github-contribution-grid-snake.svg
            dist/github-contribution-grid-snake-dark.svg?palette=github-dark

      - name: Push Snake to output branch
        uses: crazy-max/ghaction-github-pages@v3.1.0
        with:
          target_branch: output
          build_dir: dist
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)"
      srcset="https://raw.githubusercontent.com/robelgisila/robelgisila/output/github-contribution-grid-snake-dark.svg">
    <source media="(prefers-color-scheme: light)"
      srcset="https://raw.githubusercontent.com/robelgisila/robelgisila/output/github-contribution-grid-snake.svg">
    <img alt="GitHub contribution snake"
      src="https://raw.githubusercontent.com/robelgisila/robelgisila/output/github-contribution-grid-snake.svg">
  </picture>
</p>

## 📖 Currently Learning

- Advanced JavaScript
- React.js
- Responsive Web Design
- Git & GitHub
- TypeScript (Future Goal)
- tailwild css(future learning)

## 💻 My Projects

I believe the best way to become a better developer is by building real projects.

- 🌐 Personal Portfolio Website
- 🎨 Responsive Web Designs
- ⚡ JavaScript Mini Projects
- 🚀 More projects coming soon!

## 🎯 My Goals

- Become a professional Full-Stack Developer.
- Master JavaScript and React.
- Learn TypeScript and Next.js.
- Build professional web applications.
- solve leetcode hard problem.
- Explore Artificial Intelligence.
- Build my own international technology company.

## 📈 My software Developer Journey

I'm at the beginning of my software engineering journey. Every project, every mistake, and every lesson helps me become a better developer.

Learn → Build  → Repeat → improve

## 🤝 Connect With Me

- 🐙 GitHub: "@robajunier" (https://github.com/robajunier)
- 👨‍💻 linkedin: "robel gisila"(https://www.linkedin.com/in/robel-gisila-584041456)
- ✉️ Email: "robelgisila78@gmail.com"

---

## ⭐ Thanks for visiting my profile!

"Great things are built one line of code at a time."
