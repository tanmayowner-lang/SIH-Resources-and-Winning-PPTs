<div align="center">

# 🇮🇳 Smart India Hackathon (SIH) — Complete Prep Playbook & Toolkit
### *From Finding the Right Team to Building a Solution That Wins*

**Understand → Validate → Build → Demonstrate → Defend**

![GitHub Stars](https://img.shields.io/github/stars/your-org/sih-resources?style=for-the-badge&color=gold)
![GitHub Forks](https://img.shields.io/github/forks/your-org/sih-resources?style=for-the-badge&color=blue)
![Contributors](https://img.shields.io/github/contributors/your-org/sih-resources?style=for-the-badge&color=green)
![License](https://img.shields.io/badge/license-MIT-lightgrey?style=for-the-badge)
![SIH Edition](https://img.shields.io/badge/SIH-2026%20%7C%209th%20Edition-orange?style=for-the-badge)

</div>

---

## 📑 Table of Contents
1. [What is SIH?](#1-what-is-sih)
2. [What You'll Get From This Repo](#2-what-youll-get-from-this-repo)
3. [SIH 2026 at a Glance](#3-sih-2026-at-a-glance)
4. [Timeline](#4-timeline)
5. [Repository Architecture](#5-repository-architecture)
6. [The 12-Part Strategic Playbook](#6-the-12-part-strategic-playbook)
7. [The 31-Tool Builder Toolkit](#7-the-31-tool-builder-toolkit)
8. [Templates & Cheatsheets](#8-templates--cheatsheets)
9. [Reference Decks From Past Editions](#9-reference-decks-from-past-editions)
10. [Interactive Prep Checklist](#10-interactive-prep-checklist)
11. [The 5 Golden Rules of SIH Champions](#11-the-5-golden-rules-of-sih-champions)
12. [Contributing & Support](#12-contributing--support)

---

## 1. What is SIH?

**Smart India Hackathon (SIH)** is India's largest nationwide innovation and product-development competition, run by the **Ministry of Education's Innovation Cell (MIC)** in partnership with **AICTE**. Every year it brings together thousands of student teams to solve real problem statements submitted by central ministries, state governments, PSUs, and industry partners — spanning software and hardware tracks across domains like HealthTech, AgriTech, Smart Education, Disaster Management, Fintech, and more.

Teams register through their college's **SPOC (Single Point of Contact)**, compete first in an internal college hackathon, and the best teams get nominated to the national round — culminating in a **36-hour non-stop Grand Finale** at nodal centers across the country, with winning teams receiving cash prizes and national recognition.

## 2. What You'll Get From This Repo

This repository is a single stop for everything you need to go from "we want to do SIH" to walking into the Grand Finale with a defensible, working solution:

- 📖 A **12-module strategic playbook** covering team formation, problem selection, validation, architecture, pitching, and judge defense — not generic hackathon advice, but SIH-specific tactics.
- 🛠️ A **curated toolkit of 31 tools** across 7 domains (research, data, ideation, dev, design, presentation, media) so you're not guessing what to use at each stage.
- 📝 **Ready-to-use templates** for the official 6-slide portal submission, the 12-slide finale deck, PS scoring, feasibility analysis, and judge Q&A prep.
- 🎯 A **live, verified snapshot of SIH 2026** — dates, team rules, problem-statement counts — so you're working off current facts, not stale blog posts.
- ✅ An **interactive checklist** to track your team's readiness from SPOC registration through the finale.

Whether this is your first SIH or you're aiming to go from campus round to national winner, everything here is built to get your team's idea from a rough concept to a stage-ready, judge-proof solution.

---

## 3. SIH 2026 at a Glance

| Detail | Information |
|---|---|
| **Edition** | 9th edition |
| **Launched** | 21 August 2026 |
| **Organized by** | Ministry of Education's Innovation Cell (MIC) + AICTE |
| **Official Portal** | `sih.gov.in` |
| **Problem Statements (Lot 1)** | 229 released — 175 Software + 54 Hardware |
| **Team Size** | Exactly 6 members, **minimum 1 female member mandatory** |
| **Grand Finale** | December 2026, 36-hour non-stop, at nodal centers nationwide |
| **Cash Prize** | ₹1,50,000 per winning team (2025 baseline — confirm current-year figure on the portal) |
| **Format** | Software track + Hardware track |

---

## 4. Timeline

```mermaid
gantt
    title SIH 2026 — Execution Timeline
    dateFormat  YYYY-MM-DD
    axisFormat  %b %Y
    section National
    SPOC Registration Window              :done,    spoc, 2026-06-01, 2026-07-31
    Official Launch (Aug 21) + PS Release :milestone, launch, 2026-08-21, 0d
    Internal College Hackathons           :active,  internal, 2026-08-25, 2026-09-30
    Idea/PPT Online Evaluation            :         eval, 2026-10-01, 2026-11-15
    National Finalist Shortlisting        :         shortlist, 2026-11-15, 2026-11-30
    Grand Finale (36-hr, Nodal Centers)   :crit,    finale, 2026-12-01, 2026-12-15
```

| Phase | Window | What Happens |
|---|---|---|
| **SPOC Registration** | June – 31 July 2026 | Colleges register their Single Point of Contact on `sih.gov.in` |
| **Launch + Problem Statements** | 21 Aug 2026 | 226 PS (172 SW + 54 HW) released; more lots may follow through the season |
| **Internal Hackathons** | Late Aug – Sept 2026 | Colleges run their own SIH to shortlist 6-member teams |
| **Online Evaluation** | Oct – Nov 2026 | Idea PPTs screened; national finalists shortlisted |
| **Grand Finale** | Dec 2026 | 36-hour non-stop build at nodal centers across India |

---

## 5. Repository Architecture

```
SIH-Resources/
│
├── assets/                          # Official branding & logos
├── 01-playbook/                     # The 12-Part Strategic SIH Playbook
├── 02-toolkit/                      # 31 curated tools across 7 domains
├── 03-templates/                    # Scoring, presentation & defense blueprints
├── reference-decks/                 # Reference decks from past editions
└── README.md
```

---

## 6. The 12-Part Strategic Playbook

<details>
<summary><b>Click to expand the full module table</b></summary>

| # | Module | Core Focus | Key Takeaways |
|---|---|---|---|
| 01 | Mindset & Reality | Why SIH ≠ a regular hackathon | Real problems over tech toys; the core mistake to avoid |
| 02 | Team Formation | Building a complementary 6-member squad (min. 1 female member, mandatory) | The 6 core roles, "3 AM Trust," Close-Friends Rule |
| 03 | Problem Selection | Capability-first selection & elimination | 10–15 PS shortlist → 15-to-1 elimination funnel |
| 04 | Ecosystem Research | Deep problem discovery beyond Google | 8 ecosystem questions, official portals, domain-expert interviews |
| 05 | Validation & Feasibility | Feasibility matrix, killing buzzwords | 6-dimension feasibility matrix; eliminating gimmick bloat |
| 06 | Brainstorming & Ideation | Team-first ideation + AI acceleration | 5×5 brainstorming protocol; avoiding AI-homogenized ideas |
| 07 | Tech Stack & Architecture | Defending tech choices, public-sector economics | 8 stress tests, realistic cost model |
| 08 | Internal Hackathon & SPOC | Working the college SPOC pipeline | Treat campus selection as Round 1; evidence over arguments |
| 09 | Submission Strategy | Portal deadlines, when to pivot PS | Submission countdown discipline, current-year rule tracking, pivot rules |
| 10 | Pitch Deck & PPT Mastery | Story structure & slide format | 6-slide portal format vs 12-slide finale deck |
| 11 | Prototype & Demo Video | 30%-functional MVP, 2-minute demo | Working 30% MVP beats a 100% theoretical slide |
| 12 | Faculty Guide & Defense | SPOC role, judge interrogation prep | The 12 Judge-Test Questions, Team Knowledge Rule, 17-step roadmap |

</details>

---

## 7. The 31-Tool Builder Toolkit

<details>
<summary><b>1. Research & Intelligence</b></summary>

Perplexity · Semantic Scholar · NotebookLM · Consensus · Elicit · Google Patents · Zotero
</details>

<details>
<summary><b>2. Data & Analysis</b></summary>

Kaggle · Hugging Face · data.gov.in · Google Colab · Deepnote · Hex · Docsumo · Nanonets
</details>

<details>
<summary><b>3. Ideation & Validation</b></summary>

Claude · ChatGPT · Miro · FigJam · Similarweb · Crunchbase · Google Forms · Tally
</details>

<details>
<summary><b>4. Development & AI Coding</b></summary>

GitHub Copilot · Cursor · Windsurf · Project-memory agents · Mintlify · Mermaid · Eraser.io · Mem0
</details>

<details>
<summary><b>5. UI/UX & Design</b></summary>

Figma · ProtoPie · FlutterFlow · Lucide Icons · Phosphor Icons · Excalidraw · draw.io
</details>

<details>
<summary><b>6. Presentation & Pitching</b></summary>

Microsoft PowerPoint · Canva · Gamma · PDF24 · Piktochart · Infogram · Obsidian · Heptabase
</details>

<details>
<summary><b>7. Media & Visuals</b></summary>

HeyGen · Vidnoz · Pictory · Gemini Image Gen
</details>

---

## 8. Templates & Cheatsheets

| File | Purpose |
|---|---|
| `SIH-Official-6-Slide-Portal-Submission-Template.md` | Official 6-slide MIC/AICTE portal template (Title, Idea, Tech Approach, Feasibility, Impact, References) |
| `SIH-12-Slide-PPT-Blueprint.md` | 12-slide layout for Internal/Campus Selection and Grand Finale live pitching |
| `PS-Scoring-Matrix-Template.md` | 8-factor table to score & eliminate your 10–15 shortlisted PS |
| `Feasibility-Matrix-Template.md` | 6-dimension matrix for your final 3–5 shortlisted PS |
| `AI-Coding-AGENTS-template.md` | Copy-paste project-memory file (`AGENTS.md`) for AI coding agents |
| `Judge-Defense-QnA-Cheatsheet.md` | Response blueprints for the 12 critical judge questions |
| `SIH-Master-Checklist.md` | End-to-end pre-flight checklist: team, problem, prototype, presentation, defense |

---

## 9. Reference Decks From Past Editions

A collection of reference presentations from previous SIH editions, organized by year, theme, and team — useful for understanding how strong submissions frame the problem, solution, architecture, and impact.

📁 Location: `reference-decks/`

| # | File | Year | Theme / Problem Statement | Ministry / Department | Team |
|---|---|---|---|---|---|
| 1 | `SIH-2022-DRDO-OTP-Authentication-CODESTRIX.pdf` | 2022 | Alternative OTP Authentication in Weak-Signal Areas | DRDO, Ministry of Defence | CodeStrix |
| 2 | `SIH-2023-Ministry-of-Coal-Mining-Chatbot-Coding-Zen.pdf` | 2023 | Mining Acts, Rules & Regulations Chatbot | Ministry of Coal | Coding Zen |
| 3 | `SIH_2023_Presentation_Clean.pdf` | 2023 | General reference deck | — | — |
| 4 | `SIH_2024_AKY_GreenSort_AI.pdf` | 2024 | GreenSort AI | — | AKY |
| 5 | `SIH-2024-Cybersecurity-CIS-GPO-Automator-Cannon-Crew.pdf` | 2024 | CIS GPO Automator for Air-Gapped Systems | Smart Education / Cybersecurity | Cannon Crew |
| 6 | `SIH_2024_Cannon_Crew_High_Quality.pdf` | 2024 | High-quality version of the above | Smart Education / Cybersecurity | Cannon Crew |
| 7 | `SIH-2024-Face-Recognition-Police-Dept-Expert-Chain.pdf` | 2024 | Face Recognition Technology in Police Department | Police Department | Expert Chain |
| 8 | `SIH-2024-Legal-Information-Case-Laws-Team-Chanakya.pdf` | 2024 | Legal Information & Landmark Case Laws | Ministry of Law | Chanakya |
| 9 | `SIH_2024_Innovators_High_Quality.pdf` | 2024 | General reference deck | — | Innovators |
| 10 | `SIH_2024_Techbyte_High_Quality.pdf` | 2024 | General reference deck | — | Techbyte |
| 11 | `SIH-2025-Agriculture-Crop-Yield-Prediction-Gryffindors.pdf` | 2025 | AI Crop Yield Prediction & Optimization | Ministry of Agriculture | Gryffindors |
| 12 | `SIH-2025-VR-Disaster-Training-VardhitRakshak.pdf` | 2025 | VR Chemical Disaster Training (SafeScape) | NDRF / Disaster Management | VardhitRakshak |
| 13 | `SIH_2025_GeoGuards_High_Quality.pdf` | 2025 | General reference deck | — | GeoGuards |
| 14 | `SIH_2025_Tech_Pioneers_High_Quality.pdf` | 2025 | General reference deck | — | Tech Pioneers |

📘 Also included: `SIH_2026_Playbook_TechDoodles_Final.pdf` — a full prep playbook (not a winning deck) contributed by Team TechDoodles for the current 2026 cycle.

Use these to study structure and approach — not to copy. Build your own solution around your own problem statement.

---

## 10. Interactive Prep Checklist

- [ ] SPOC registered and internal-hackathon date confirmed with college
- [ ] 10–15 problem statements shortlisted using `PS-Scoring-Matrix-Template.md`
- [ ] Team finalized — 6 members, at least 1 female member
- [ ] Feasibility matrix run on top 3–5 PS
- [ ] Tech stack justified against the 8 stress tests (Module 07)
- [ ] 30%-functional MVP working end-to-end (not just UI mockups)
- [ ] 6-slide portal deck finalized for submission
- [ ] 12-slide finale deck prepared separately
- [ ] 2-minute demo video recorded
- [ ] Every team member can answer all 12 Judge-Test Questions (Team Knowledge Rule)

---

## 11. The 5 Golden Rules of SIH Champions

1. **Focus on Real Utility** — don't build to look clever; build the most robust, convincing solution to the actual problem.
2. **Problem First, Tech Second** — never pick a stack because it's trendy; pick the simplest architecture that clears the bottleneck.
3. **The 30% Functional MVP** — a working 30% prototype beats a 100% theoretical architecture diagram.
4. **The Team Knowledge Rule** — not everyone writes every line, but every member must understand the full stack.
5. **Evidence Beats Argument** — cite official government data (`data.gov.in`), real field interviews, and live benchmarks.

---

## 12. Contributing & Support

Maintained by the Krishnakant Sharma, for the community.

1. Fork this repository
2. Create a feature branch
3. Add your resource with a clear source
4. Commit and open a Pull Request

⭐ **If this helped your SIH prep, star the repo and share it with your team.**

<div align="center">

**🏆 Dream Big. Innovate. Build. Win. 🇮🇳**

</div>
