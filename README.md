<div align="center">
  <img src="./assets/rizkii.svg" width="100%" alt="Hi there, I'm Rizki Maulana" />
</div>

<div align="center">
  <img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&size=28&duration=3000&pause=1000&color=36BCF7&center=true&vCenter=true&width=650&lines=Welcome+to+my+GitHub+Profile!;Software+Engineering+(RPL)+Student;Full-Stack+Web+%26+Mobile+Developer;Laravel+%7C+Flutter+%7C+REST+API" alt="Typing SVG" />
</div>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=rizkim1238&label=Profile%20Views&color=36BCF7&style=flat-square" alt="Profile Views" />
  <a href="https://github.com/rizkim1238?tab=followers"><img src="https://img.shields.io/github/followers/rizkim1238?label=Followers&logo=github&style=flat-square&color=36BCF7" alt="GitHub Followers" /></a>
  <img src="https://img.shields.io/badge/Location-Indonesia-36BCF7?style=flat-square&logo=google-maps&logoColor=white" alt="Location" />
</p>

---

## About Me

<div align="center">
  <img src="./assets/about.svg" width="100%" alt="About Me" />
</div>

---

## Technologies & Tools

<div align="center">
  <img src="./assets/skills.svg" alt="Technologies & Tools" width="100%" />
</div>

## GitHub Stats & Activity

<div align="center">
  <img height="165em" src="https://streak-stats.demolab.com/?user=rizkim1238&theme=tokyonight&hide_border=false" alt="GitHub Streak Stats" />
  <img height="165em" src="https://github-readme-stats-fast.vercel.app/api/top-langs/?username=rizkim1238&layout=compact&langs_count=6&theme=tokyonight" alt="Top Languages" />
</div>

---

## Contribution Activity
- name: Modernize Pac-Man SVG
        run: |
          python3 - <<'EOF'
          from pathlib import Path

          for path in Path("dist").glob("*.svg"):
              svg = path.read_text(encoding="utf-8")

              # Contoh swap warna dasar biar lebih nyatu ke tema gelap/cyan
              replacements = {
                  "#196127": "#0b3b60",
                  "#239a3b": "#0284c7",
                  "#7bc96f": "#38bdf8",
                  "#c6e48b": "#7dd3fc",
                  "#ebedf0": "#0f172a",
              }
              for old, new in replacements.items():
                  svg = svg.replace(old, new)

              # Tambah border radius halus di root svg bila belum ada
              if 'style="' not in svg[:300]:
                  svg = svg.replace(
                      "<svg ",
                      '<svg style="border-radius:14px;background:#050a14;" ',
                      1,
                  )

              path.write_text(svg, encoding="utf-8")
          EOF
---

## Connect with Me

<div align="center">

[![GitHub](https://img.shields.io/badge/GitHub-0d1117?style=for-the-badge&logo=github&logoColor=38bdf8)](https://github.com/rizkim1238)
[![Gmail](https://img.shields.io/badge/Gmail-0d1117?style=for-the-badge&logo=gmail&logoColor=f87171)](mailto:simdigall@gmail.com)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-0d1117?style=for-the-badge&logo=whatsapp&logoColor=4ade80)](https://wa.me/6289603392658)
[![Instagram](https://img.shields.io/badge/Instagram-0d1117?style=for-the-badge&logo=instagram&logoColor=f472b6)](https://www.instagram.com/ikiii2638_)

</div>

---

## Quote of the Day

<div align="center">
  <img src="https://quotes-github-readme.vercel.app/api?type=horizontal&theme=tokyonight&category=programming" alt="Programming Tech Quote" />
</div>

---

<div align="center">
  <img src="./assets/footerr.svg" width="100%" alt="Thanks for visiting" />
</div>
