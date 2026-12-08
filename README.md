<div align="center">

# Dharun Kanna Natarajan

**Independent researcher · AI accelerators and efficient deep learning inference, from edge to datacenter**

[![Website](https://img.shields.io/badge/Website-dharun--kanna.github.io-1f3a68?style=for-the-badge&logo=githubpages&logoColor=white)](https://dharun-kanna.github.io)
[![Google Scholar](https://img.shields.io/badge/Google_Scholar-Profile-1f3a68?style=for-the-badge&logo=googlescholar&logoColor=white)](https://scholar.google.com/citations?user=rvbfW2cAAAAJ)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-dharunkanna-1f3a68?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/dharunkanna)
[![Email](https://img.shields.io/badge/Email-Contact-111111?style=for-the-badge&logo=gmail&logoColor=white)](mailto:dharunkanna.research@gmail.com)
[![CV](https://img.shields.io/badge/CV-PDF-111111?style=for-the-badge&logo=adobeacrobatreader&logoColor=white)](https://dharun-kanna.github.io/cv/Dharun_Kanna_CV.pdf)

[![Deployed with GitHub Pages](https://img.shields.io/badge/deployed_with-GitHub_Pages-222?logo=github)](https://pages.github.com/)
![HTML](https://img.shields.io/badge/HTML%2FCSS-single_file-1f3a68)
![No build step](https://img.shields.io/badge/build-none_needed-success)

</div>

---

This repository holds the source of my personal academic homepage, **[dharun-kanna.github.io](https://dharun-kanna.github.io)**. The whole site is one hand-written HTML file. There's no framework and no build step, and GitHub Pages serves it directly.

## About me

I work on the machinery that makes neural networks run faster and cheaper: **hardware accelerators for deep learning**, **GPU computing with CUDA**, and **model-level optimisation** such as quantisation and compression. For my M.E. thesis at PSG College of Technology I built a **CNN accelerator on an FPGA** that runs inference **7× faster** than software on the same board.

I'm currently an independent researcher, looking for **PhD positions in computer architecture and AI accelerators**.

<table>
<tr>
<td><b>🔬 Research interests</b></td>
<td>AI accelerators · Computer architecture · GPU computing / CUDA · Efficient LLM inference · Edge AI · In-memory and neuromorphic compute</td>
</tr>
<tr>
<td><b>📍 Location</b></td>
<td>Chennai, India</td>
</tr>
<tr>
<td><b>✉️ Contact</b></td>
<td><a href="mailto:dharunkanna.research@gmail.com">dharunkanna.research@gmail.com</a></td>
</tr>
</table>

## Highlights

<details open>
<summary><b>📄 Publications</b> (click to collapse)</summary>
<br>

| Year | Paper | Venue | Link |
|:---:|---|---|:---:|
| 2025 | **CNN Accelerator for Edge Inference**<br><sub><b>Dharun Kanna N</b>, Sudha Sadasivam G, Saravanan P</sub> | IEEE ICNGCS 2025 | [DOI](https://doi.org/10.1109/ICNGCS64900.2025.11183146) |
| 2025 | **Effective Code Generation Using Program Synthesis and CodeLLM**<br><sub><b>Dharun Kanna N</b>, Sudha Sadasivam G</sub> | IEEE ICCIES 2025 | [DOI](https://doi.org/10.1109/ICCIES63851.2025.11032972) |

</details>

<details>
<summary><b>💼 Experience</b></summary>
<br>

| Role | Organisation | Period |
|---|---|---|
| Independent Researcher | Efficient AI systems | Oct 2026 – present |
| Engineer | Qualcomm India, Chennai | Jul 2025 – Oct 2026 |
| Interim Engineering Intern | Qualcomm India, Chennai | Jan 2025 – Jul 2025 |

</details>

<details>
<summary><b>🎓 Education</b></summary>
<br>

| Degree | Institution | Years | Result |
|---|---|---|---|
| M.E. Computer Science and Engineering | PSG College of Technology, Coimbatore | 2023 – 2025 | CGPA 9.20 · 2nd rank · Best Outgoing Student |
| B.E. Computer Science and Engineering | Government College of Technology, Coimbatore | 2019 – 2023 | CGPA 8.13 |

</details>

<details>
<summary><b>🏆 Awards, courses and workshops</b></summary>
<br>

**Awards and recognition**
- Best Outgoing Student and 2nd rank, M.E. CSE, PSG College of Technology (2025)
- UGC-NET with Junior Research Fellowship (JRF)
- GATE qualified, Computer Science and Information Technology
- TN-SET and AP-SET qualified

**Courses and learning**
- CUDA Shiksha: Deep Dive into GPU Computing · NSM / C-DAC, IIT Goa · Grade A+ (2024)
- NVIDIA NCA-AIIO certification prep course · LinkedIn Learning

**Workshops attended**
- Neuromorphic sensing and computing architecture for next-gen AI hardware · DESE, IISc Bangalore (Jan 2024)

</details>

---

## How this site works

```mermaid
flowchart LR
    A[Edit index.html] --> B[Upload or push to<br/>dharun-kanna.github.io repo]
    B --> C[GitHub Pages<br/>auto-deploys from main]
    C --> D[Live in about a minute at<br/>dharun-kanna.github.io]
```

### Repository structure

```
dharun-kanna.github.io/
├── index.html                  ← the entire website (HTML + CSS)
├── README.md                   ← this file
├── cv/
│   └── Dharun_Kanna_CV.pdf     ← linked from the CV button
└── images/
    ├── profile.jpg             ← profile photo (square, ~600×600)
    ├── logos/
    │   ├── qualcomm.png
    │   ├── psg.png
    │   └── gct.png
    └── pubs/                   ← optional paper teaser figures (3:2)
        ├── icngcs2025.png
        └── iccies2025.png
```

> [!TIP]
> Any image that's missing falls back to a neat placeholder, so the site never shows a broken image. Add the file with the exact name above and it appears automatically.

<details>
<summary><b>🛠️ How to update the site</b></summary>
<br>

**From the browser (no Git needed)**
1. Open this repository and click **Add file → Upload files**.
2. Drag in the changed file, for example a new `index.html` or `cv/Dharun_Kanna_CV.pdf`, keeping the same name.
3. Click **Commit changes**. The site updates in about a minute.

**From the command line**
```bash
git clone https://github.com/dharun-kanna/dharun-kanna.github.io.git
cd dharun-kanna.github.io
# edit files…
git add .
git commit -m "Update news and publications"
git push
```

**Preview locally before pushing**
```bash
python3 -m http.server 8000
# open http://localhost:8000
```

</details>

<details>
<summary><b>✏️ Common edits in <code>index.html</code></b></summary>
<br>

| To change… | Search for |
|---|---|
| Tagline under the name | `class="tagline"` |
| Latest news items | `id="news"` (add a new `<dt>` date + `<dd>` text pair at the top) |
| Publications | `id="publications"` |
| Experience / Education | `id="experience"` / `id="education"` |
| Navy accent colour | `--m:light-dark(#1f3a68` |
| Social links | `class="soc"` |

</details>

<details>
<summary><b>🌐 Using a custom domain (optional)</b></summary>
<br>

1. Buy a domain, for example `dharunkanna.com`.
2. In **Settings → Pages → Custom domain**, enter it and click **Save**.
3. At your domain registrar, add four **A** records for `@` pointing to `185.199.108.153`, `185.199.109.153`, `185.199.110.153` and `185.199.111.153`, plus a **CNAME** record for `www` pointing to `dharun-kanna.github.io`.
4. Once the domain works, tick **Enforce HTTPS**.

</details>

---

<div align="center">
<sub>© 2026 Dharun Kanna Natarajan · Built with plain HTML and CSS · Hosted on GitHub Pages</sub>
</div>
