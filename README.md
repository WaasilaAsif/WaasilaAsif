<p align="center">
<img src="https://capsule-render.vercel.app/api?text=Waasila%20Asif&animation=fadeIn&type=waving&color=gradient&height=200&fontAlign=50&fontAlignY=35"/>
</p>

<p align="center">
CS undergrad @ NUST SEECS · Tech Lead @ GDGoC NUST — building toward systems security & low-level engineering
</p>

<p align="center">
📸 <b>GDGoC people:</b> <a href="https://gdg-photobooth.vercel.app/">try the photobooth</a>: four shots, a branded strip, free, right from your phone
</p>

<p align="center">
<a href="https://www.linkedin.com/in/waasila-asif-a82459328/"><img src="https://cdn.jsdelivr.net/npm/simple-icons@v9/icons/linkedin.svg" height="28" width="28" alt="linkedin"/></a>
<a href="https://medium.com/@wasif.bscs24seecs"><img src="https://cdn.jsdelivr.net/npm/simple-icons@v9/icons/medium.svg" height="28" width="28" alt="medium"/></a>
</p>

---

```yaml
about_me:
  focus: understanding what's under the abstraction — schedulers, binaries, packets
  currently:
    - undergrad research in wireless comms — encryption & ML for non-terrestrial networks (NTNs)
    - co-writing a paper on evasive malware drift (EMBER2024)
    - contributing to Rizin & OWASP Juice Shop
    - building pyelf-teach, an ELF library for beginners
    - pwn.college (Linux Luminarium) + binary exploitation
    - running Learn Your Own X for GDGoC NUST
    - writing CTF writeups
    - getting into electronics
    - building my personal site (Astro)
  last_ctf: CyberStrike @ NaSCon '26 — 4 of my team's 8 flags (web + rev)
  reading: LOTR (series), Orbiting Jupiter (standalone), dystopian fantasy (genre)
```

### Tools & Tech

<p align="left">
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/cplusplus/cplusplus-original.svg" alt="cpp" width="40" height="40"/>
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" alt="python" width="40" height="40"/>
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/linux/linux-original.svg" alt="linux" width="40" height="40"/>
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/android/android-original.svg" alt="android" width="40" height="40"/>
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/nextjs/nextjs-original.svg" alt="nextjs" width="40" height="40"/>
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/postgresql/postgresql-original.svg" alt="postgres" width="40" height="40"/>
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/firebase/firebase-plain.svg" alt="firebase" width="40" height="40"/>
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/git/git-original.svg" alt="git" width="40" height="40"/>
<img src="https://cdn.jsdelivr.net/npm/@thesvg/icons/icons/claude.svg" alt="claude" width="40" height="40"/>
</p>

### Open source

- [pwntools #2768](https://github.com/Gallopsled/pwntools/pull/2768) (merged) — documented a macOS Homebrew install workaround for the CTF/exploit-dev library

### Selected work

**Systems & security**
- [Cross-OS-Cpp-Shell](https://github.com/WaasilaAsif/Cross-OS-Cpp-Shell) — Unix-style shell in C++ with custom builtins and dual Windows/Unix process creation
- [xv6-modifying](https://github.com/WaasilaAsif/xv6-modifying) — user-level threads in xv6 (RISC-V), OS course project
- [risc-snake](https://github.com/WaasilaAsif/risc-snake) — Snake in hand-written RV32I assembly; swapped an O(n) body-shift for an O(1) circular buffer, ~67% fewer cycles per move, pipeline/CPI analysis in Ripes ([play the demo](https://waasilaasif.github.io/risc-snake/))
- [pyelf-teach](https://github.com/WaasilaAsif/pyelf-teach) — teaching-first Python library for inspecting ELF binaries (WIP, heading to PyPI)
- [IS_IDPS](https://github.com/WaasilaAsif/IS_IDPS) — hybrid intrusion detection & prevention: Random Forest on CICIDS2017 (97% accuracy), AbuseIPDB threat intel, automated Windows Firewall blocking, Streamlit dashboard
- [assembly-arcade](https://github.com/WaasilaAsif/assembly-arcade) — low-level/assembly work

**HCI & data**
- [AdaptLens](https://github.com/WaasilaAsif/AdaptLens) — Chrome extension that predicts when a page is hard to read and adapts it (focus mode, spacing, reader view), explaining every change; logistic-regression struggle model + Thompson-sampling bandit, fully on-device
- [landslide-dataviz](https://github.com/WaasilaAsif/landslide-dataviz) — "Landslides Beyond the Records": NASA's 11k-event catalog shows where landslides get *reported*, not where they happen (Python, Tableau, Power BI)

**Building & teaching**
- [Learn-your-own-x](https://github.com/WaasilaAsif/Learn-your-own-x) — build-your-own-x style modules I write and run for GDGoC NUST
- [RentScape](https://github.com/WaasilaAsif/RentScape) — full-stack rental platform; tech lead on auth (Supabase Auth + RLS) and PostGIS geospatial search, 20+ REST endpoints
- [Social-Graph-Explorer](https://github.com/WaasilaAsif/Social-Graph-Explorer) — graph-based social network explorer; backend lead, C++
- [ThoughtBook](https://github.com/WaasilaAsif/ThoughtBook) — Android book log & journal (built during my PowerSoft19 internship)
- [BillSplit](https://github.com/WaasilaAsif/BillSplit) — Android expense splitting & money tracking (built during my PowerSoft19 internship)

### Just for fun

- [Spindle](https://github.com/WaasilaAsif/Spindle) — ad-free local music player, because I got tired of Spotify ads
- [gdg-photobooth](https://github.com/WaasilaAsif/gdg-photobooth) — phone-based photobooth for GDGoC NUST orientation: countdown, four shots, branded strip, no backend, $0 ([try it](https://gdg-photobooth.vercel.app/))
- [Dastarkhwan](https://github.com/WaasilaAsif/Dastarkhwan) — a comfort-food story told in pure CSS

### Writing

- [What actually happens when a for-loop runs — a GDB walkthrough](https://medium.com/@wasif.bscs24seecs/what-actually-happens-when-a-for-loop-runs-a-gdb-walkthrough-48be3a90b083)
- [Building a cross-platform shell in C++: what fork() does that _spawnvp() can't](https://medium.com/@wasif.bscs24seecs/building-a-cross-platform-shell-in-c-what-fork-does-that-spawnvp-cant-02913b59d9c7)

<!-- When I have a big PR Inshallah -->
<!-- ### GitHub Stats

[![Anurag's GitHub stats](https://github-stats-extended.vercel.app/api?username=WaasilaAsif)](https://github.com/stats-organization/github-stats-extended) -->

<p align="center">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/WaasilaAsif/WaasilaAsif/output/github-contribution-grid-snake-dark.svg">
<img alt="github snake" src="https://raw.githubusercontent.com/WaasilaAsif/WaasilaAsif/output/github-contribution-grid-snake.svg">
</picture>
</p>

<p align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=80&section=footer"/>
</p>
