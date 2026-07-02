# Omkar Kadam — Portfolio Website

## Overview

Two versions of a personal portfolio/resume site for Omkar Kadam (Data Scientist).

| | Version 1 (v1) | Version 2 (v2) |
|---|---|---|
| **Stack** | Streamlit (Python) | Vanilla HTML / CSS / JS |
| **Directory** | Root (`main.py`) | `version2/` |
| **Hosting** | GitHub Codespaces (devcontainer) | GitHub Pages / Netlify / Vercel |
| **Theme** | Streamlit defaults + custom CSS | "Case File" / detective dossier |
| **Status** | Archived | Current |

**Source Repository:** `https://github.com/omkarkd/Omkar-Kadam`

---

## Table of Contents

- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Version 1 — Streamlit App](#version-1--streamlit-app)
- [Version 2 — Static HTML/CSS/JS](#version-2--static-htmlcssjs)
- [Portfolio Content](#portfolio-content)
  - [Hero / Profile](#hero--profile)
  - [Capabilities](#capabilities)
  - [Projects](#projects)
  - [Employment](#employment)
  - [Teaching](#teaching)
  - [Education](#education)
  - [Contact](#contact)
- [Styling & Theming](#styling--theming)
  - [v1 Styling](#v1-styling)
  - [v2 Styling](#v2-styling)
- [Architecture & Data Flow](#architecture--data-flow)

---

## Tech Stack

### Version 1

| Technology | Purpose |
|---|---|
| Python 3.11 | Runtime |
| Streamlit | Web framework |
| streamlit_option_menu | Tab navigation |
| streamlit_lottie | Lottie animations |
| Pillow (PIL) | Image loading |
| FormSubmit.co | Backend-less form handler |
| CSS3 | Custom styling |
| GitHub Codespaces | Dev & hosting |

### Version 2

| Technology | Purpose |
|---|---|
| HTML5 | Structure |
| CSS3 (custom properties) | Styling |
| Vanilla JavaScript | Interactions |
| JetBrains Mono + Inter (Google Fonts) | Typography |
| FormSubmit.co | Form handler |
| GitHub Pages / Netlify / Vercel | Hosting (static) |

---

## Project Structure

```
Omkar-Kadam/
│
├── .devcontainer/
│   └── devcontainer.json          # Codespaces config (v1)
│
├── assets/                         # v1 assets
│   ├── omkar-kadam-resume.pdf
│   └── profile-pic.png
│
├── styles/
│   └── main.css                    # v1 custom CSS
│
├── main.py                         # v1 Streamlit app
├── requirements.txt                # v1 Python deps
│
├── version2/                       # v2 — Static rewrite
│   ├── index.html                  # Main page
│   ├── styles.css                  # Full stylesheet
│   ├── script.js                   # Interactions
│   ├── omkar-kadam-resume.pdf
│   └── profile-pic.jpeg
│
├── README.md
└── PROJECT_DOCUMENTATION.md
```

---

## Version 1 — Streamlit App

**Entry point:** `main.py`

A single-page Streamlit app with tabbed navigation (Employment, Teaching, Education, Contact) and Lottie animations. Served via the devcontainer on port 8501 with `streamlit run`.

### Local Dev (v1)

```bash
pip install -r requirements.txt
streamlit run main.py --server.enableCORS false --server.enableXsrfProtection false
```

### Deployment (v1)

- **GitHub Codespaces** — `.devcontainer/devcontainer.json` (Python 3.11, auto-installs deps, runs streamlit on port 8501)
- **Streamlit Community Cloud** — deploy from GitHub
- **Hugging Face Spaces** — Streamlit SDK support

---

## Version 2 — Static HTML/CSS/JS

**Entry point:** `version2/index.html`

A complete static rewrite with no framework dependencies. Fully self-contained: one HTML file, one CSS file, one JS file.

### Design Concept

"Case File" / investigative dossier aesthetic — grounded in the "data detective" framing from v1. The entire page reads like a case folder with evidence tags, timeline entries, and a file-number convention.

### Key Features

| Feature | Implementation |
|---|---|
| Fixed left rail nav | `position: fixed`, CSS Grid layout |
| Scroll-spy highlighting | `IntersectionObserver` in JS |
| Terminal typing effect | Vanilla JS typewriter with erase loop |
| Responsive design | Breakpoints at 980px / 720px / 480px |
| Mobile hamburger menu | CSS transform slide-in, JS toggle |
| Reduced motion support | `prefers-reduced-motion` media query |
| Accessibility | Skip link, `aria-*` attributes, `focus-visible` styles |
| Dark theme | CSS custom properties (`--ink`, `--paper`, `--signal`) |

### Local Dev (v2)

No build step — open directly in a browser:
```bash
open version2/index.html
```
Or serve locally:
```bash
python -m http.server 8000 -d version2
```

### Deployment (v2)

Being a static site, deployable anywhere:
1. **GitHub Pages** — push `version2/` to `gh-pages` branch or root
2. **Netlify** — drag-and-drop `version2/` folder
3. **Vercel** — point to `version2/` directory
4. **Cloudflare Pages** — connect GitHub repo

---

## Portfolio Content

(The content differs between v1 and v2 — v2 has updated roles, projects, and education.)

### Hero / Profile

**v1:**
- Title: "Digital CV | Omkar Kadam"
- Name: OMKAR KADAM (Data Analyst/Scientist)
- Tagline: "Sherlock Holmes of data"
- Resume download, email, 4 social links
- Profile picture (230px) + name + description

**v2:**
- Title: "Omkar Kadam — Data Scientist"
- Eyebrow: "Subject file / opened 2026 / London, UK"
- Name: OMKAR KADAM (Data Scientist)
- Terminal typing effect cycling through:
  - `querying experience.db ...`
  - `match found: 4+ years / 4 roles / RAG, NLP, price-elasticity modelling`
  - `specialty: turning ambiguous briefs into deployed, decision-driving systems`
- Description: 4+ years Python/SQL, GCP/Azure/Databricks, segmentation, forecasting, elasticity
- Resume download + email button + 4 social links (LinkedIn, GitHub, Publication, Badges)
- Profile photo with "EXHIBIT A" label, grayscale filter

### Capabilities

**v1 (Scope of Work):**
- Data Visualization, Cleaning, Model Fitting, Scraping, Mining, ML, Modeling

**v1 (Tools of the Trade):**
| Category | Tools |
|---|---|
| Programming | Python (Flask, TensorFlow, Streamlit, CNN), SQL |
| Visualization | Tableau, PowerBI, MS Excel, Chart.js, Plotly, D3.js |
| Modeling | Clustering, Classification, Regression, Forecasting, XGBoost, Decision Trees |
| Databases | MongoDB, SQL, NoSQL |
| NLP | Word2vec, Gensim, Semantic Analysis, Spacy, NER |
| Cloud | Docker, Azure, GCP |
| LLM | Gemini AI, Prompt Engineering, OpenAI, Langchain |
| Others | Git, Excel, Text Ranking, Semantic Analysis, Elasticsearch |

**v2 (Areas of Focus):**
- Statistics & Experimentation — hypothesis testing, Bayesian, A/B testing
- Customer Segmentation
- Demand Forecasting & Price Elasticity
- RAG & LLM Systems
- NLP & Computer Vision — resume parsing, NER, Vision Transformers, BERT
- Stakeholder Translation

**v2 (Tools of the Trade):**
| Category | Tools |
|---|---|
| Languages | Python, SQL, R |
| Statistics & Experimentation | Hypothesis Testing, Bayesian, A/B Testing, Experimental Design, Regression |
| ML | Scikit-learn, Tree-based, XGBoost, TensorFlow |
| Cloud | GCP, BigQuery, Azure ML Studio, Databricks |
| LLMs & GenAI | RAG Pipelines, Prompt Engineering, Vector Databases, Hugging Face, LangChain |
| NLP & Vision | spaCy, BERT, NER, Vision Transformers |
| Data & BI | Pandas, NumPy, MongoDB, Power BI, Tableau |
| Tools | Git, REST APIs, Flask |

### Projects

**v1:**
1. ChatPDF — LLM-based chat app for PDFs
2. Smart Shop Manager — retail store app
3. Trending Video Insights — automated data pipeline

**v2:**
1. **Retail Price Intelligence Platform** — End-to-end analytics monitoring UK supermarket pricing (GCP, BigQuery, Power BI)
2. **Production RAG Pipeline** — RAG pipeline cutting release cycles by 47% (RAG, LangChain, Python)
3. **ChatPDF** — LLM-based PDF chat app (LangChain, LLM, Python)

### Employment

**v1:**
| Role | Company | Period |
|---|---|---|
| Data Science Consultant | Naviya Technologies | Sep 2020 – Mar 2021 |
| Consulting Data Analyst (Finance) | Zs-Associates | Apr 2021 – Jul 2021 |
| Data Scientist | Ilink Digital (PepsiCo) | Aug 2021 – Feb 2022 |
| Data Analyst (Product Development) | ZingHr | Mar 2022 – Oct 2023 |

**v2:**
| Role | Company | Period |
|---|---|---|
| AI/ML Engineer | Hatchfast Software Labs, India | Feb 2024 – Dec 2024 |
| Data Scientist, Product Development | ZingHR, India | Mar 2022 – Jan 2024 |
| Data Scientist | iLink Digital, India | Sep 2021 – Feb 2022 |
| Data Science Consultant | Naviya Technologies, India | Nov 2020 – Sep 2021 |

v2 details:
- Hatchfast: built RAG pipeline (-47% release cycles), Vision Transformer + code-gen LLM, led team of 4
- ZingHR: AI talent-matching platform for 750+ clients, 95% parsing accuracy, 80% Precision@10, -68% candidate review time
- iLink Digital: segmentation for PepsiCo, 35% target segment, 72% trial rate, R→Python migration (78%→91% accuracy)
- Naviya Technologies: analytics platform (12h→30min), first Tableau self-service reporting (30min→3min)

### Teaching

**v1:** MIT World Peace University (Dec 2021–Jun 2023), RIIM (Oct 2023–Nov 2023), IIT Hyderabad (Nov 2023), Smt. Kashibai Navale College of Pharmacy (Dec 2023)

**v2:** Same institutions with refined descriptions — MIT-WPU, RIIM (Power BI/Tableau/Python), IIT Hyderabad (GANs/GPT), Kashibai Navale (AI in Healthcare)

### Education

**v1:**
- 2019 — B.Sc. IT, University of Mumbai
- 2021 — M.Sc. Data Science & Big Data Analytics, MIT-WPU, Pune

**v2:**
- 2025–26 — MBA, University of Sussex, UK
- 2026 — Level 7 Diploma (Strategic Management & Leadership), CMI, UK
- 2019–21 — M.Sc. Big Data Analytics & Data Science, MIT-WPU, Pune

### Contact

Both versions use FormSubmit.co posting to `kadam.omkar05@gmail.com` with captcha disabled.

**v1:** Two columns — form (left) + Lottie animation (right)

**v2:** Two columns — form (left) + email/link sidebar (right). Fields: Name, Email, Message. Subject line: "New message from portfolio site". Side shows email + LinkedIn/GitHub links.

---

## Styling & Theming

### v1 Styling

**File:** `styles/main.css`

- **Font:** Readex Pro (Google Fonts)
- **Link default:** white/black, weight 500, no underline
- **Link hover:** `#d33682` (pink/magenta)
- **Hidden:** Streamlit default UI (`#MainMenu`, `footer`, `header`)
- **Form inputs:** Full width, `#ccc` border, 4px radius
- **Submit button:** `#04AA6D` bg, hover `#45a049`
- **Timeline:** Two-column responsive design, center vertical ruler (6px white), `#FF9F55` circular markers, responsive at 600px
- **Layout:** Wide mode, 2-column hero + 2-column scope/tools + horizontal tab nav

### v2 Styling

**File:** `version2/styles.css` (707 lines)

#### Design System (CSS Custom Properties)

| Variable | Value | Purpose |
|---|---|---|
| `--ink` | `#0B1220` | Primary background |
| `--ink-raised` | `#111B2E` | Raised surface |
| `--hairline` | `#25304A` | Dividers / borders |
| `--paper` | `#F2F0EA` | Primary text |
| `--paper-dim` | `#C9C6BD` | Secondary text |
| `--slate-2` | `#707A8C` | Muted text |
| `--signal` | `#E8732C` | Accent (signal orange) |
| `--signal-dim` | `#B85A20` | Accent dim |

| Variable | Value | Purpose |
|---|---|---|
| `--font-display` | JetBrains Mono | Monospace headings |
| `--font-body` | Inter | Body text |
| `--rail-width` | 220px | Left nav width |
| `--content-max` | 760px | Max content width |
| `--gutter` | `clamp(24px, 6vw, 64px)` | Responsive side padding |

#### Scanline Overlay

Fixed full-screen repeating-linear-gradient overlay at `rgba(255,255,255,0.012)`, `mix-blend-mode: overlay` — subtle CRT monitor effect.

#### Left Rail Navigation

| Element | Detail |
|---|---|
| Position | Fixed left, 100vh, `--rail-width` |
| Top badge | "OK" mark (signal orange border) + "CASE NO. 2026-OK" label |
| Nav items | 7 links with numbered tags (00–06), `--slate-2` default, `--signal` active |
| Active indicator | Signal orange left border + `--ink-raised` bg |
| Bottom | GH / IN / @ quick links |
| Mobile | Slides off-screen, hamburger toggle, 260px width |

#### Hero

- **Grid:** 200px photo + 1fr text
- **Photo:** 200x240px, 1px border, grayscale(15%) + contrast(1.05), "EXHIBIT A" label
- **Name:** `clamp(34px, 5vw, 52px)`, JetBrains Mono, 700 weight
- **Role:** Signal orange, Inter 600 weight
- **Terminal:** `--ink-raised` bg, typewriter effect cycling 3 lines
- **Buttons:** Primary (signal orange), Ghost (bordered), hover lift effect
- **Links:** Underline-on-hover accent style

#### Capabilities

- **Grid:** `1fr 1.3fr` — Areas of Focus (left) + Tools (right)
- **Finding list:** `→` marked items with hairline borders
- **Tag groups:** Categorized tool tags with monospace labels
- **Tags:** 11.5px, `--hairline` border, `--ink-raised` bg

#### Evidence Cards (Projects)

- **Grid:** `repeat(auto-fit, minmax(220px, 1fr))`
- **Cards:** `--ink-raised` bg, 1px `--hairline` border, 4px radius
- **Hover:** Border shifts to `--signal-dim`, lifts -2px
- **File tags:** Signal orange monospace labels (FILE / 01–03)

#### Timeline (Employment / Teaching)

- **Grid:** `150px 1fr` (date column + body)
- **Date:** JetBrains Mono, `--slate-2`, small caps
- **Role:** Inter 600, company in signal orange
- **Finding marks:** `►` signal orange bullets

#### Education

- **Grid:** `80px 1fr` (year + body)
- **Year:** JetBrains Mono 700, 20px, signal orange
- **Degree:** Inter 600
- **Institution:** `--paper-dim`

#### Contact

- **Grid:** `1.4fr 1fr` (form + sidebar)
- **Form fields:** `--ink-raised` bg, `--hairline` border, focus outline `--signal`
- **Sidebar:** Left border divider, email in signal orange, LinkedIn/GitHub links

#### Footer

"© 2026 Omkar Kadam — Case file closed, but the line is always open."

#### Responsive Breakpoints

| Breakpoint | Changes |
|---|---|
| 980px | Hero → single column, capabilities → single column, contact → single column |
| 720px | Rail hides (sliding), mobile bar appears, main loses left margin, timelines → single column, education → single column |
| 480px | Hero actions stack vertically |

#### Accessibility

- Skip link (visible on focus)
- `prefers-reduced-motion`: disables all animations
- `aria-label`, `aria-expanded`, `aria-controls` on nav elements
- `focus-visible` outline (2px signal orange)
- Semantic HTML (`nav`, `main`, `section`, `article`, `footer`)

---

## Architecture & Data Flow

### v1

```
User Browser
    │
    ▼
Streamlit Server (Python) — port 8501
    │
    ├── main.py
    │       ├── Reads CSS from styles/main.css
    │       ├── Reads resume PDF from assets/
    │       ├── Reads profile image from assets/
    │       ├── Fetches Lottie JSON animations via HTTP
    │       └── Renders HTML contact form
    │
    ├── FormSubmit.co (external)
    │       └── Contact form POST → email
    └── GitHub Codespaces (Python 3.11 container)
```

### v2

```
User Browser (serves static files)
    │
    ├── index.html
    │       ├── Links styles.css
    │       ├── Links script.js
    │       └── Inline contact form (POST → FormSubmit.co)
    │
    ├── styles.css → full design system
    ├── script.js → terminal typewriter + scroll spy + mobile nav
    └── FormSubmit.co (external)
            └── Contact form POST → email
```

No backend, no database, no build step. Pure static site.
