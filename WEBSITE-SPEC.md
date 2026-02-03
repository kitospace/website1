# KitoSpace Personal Website — Full Specification

**Client:** Puneet Kumar Rajan (KitoSpace)  
**Profile:** AI Engineer / Software Engineer | M.Tech AI, IIT Hyderabad (May 2025)  
**Purpose:** Dynamic, recruiter- and collaborator-friendly portfolio with live sections and actionable content.

---

## 1. Sitemap & Navigation Labels

```
/                    → Home
/projects            → Projects
/projects/[slug]     → Project detail (dynamic)
/notes               → Notes
/notes/[slug]        → Note detail (dynamic)
/resume              → Resume
/contact             → Contact
```

**Navigation labels (header):**
- **Home**
- **Projects**
- **Notes**
- **Resume**
- **Contact**

**Footer links:** Home | Projects | Notes | Resume | Contact | GitHub | LinkedIn

---

## 2. Homepage Layout

### Hero
- **Headline:** `Puneet Kumar Rajan` (or `KitoSpace`)
- **Subheadline:** `AI Engineer building NLP, RAG, and robust vision systems`
- **One-liner:** M.Tech AI @ IIT Hyderabad · Software Engineer @ Optum
- **CTAs:** [View Projects] [Download Resume] [Contact]

### Now
- **Label:** What I'm doing now
- **Content (example):** Building RAG pipelines and MCP servers at Optum. Exploring adversarial robustness in object detection. Recently shipped [X] improvement to [Y].
- **Update frequency:** Monthly (editable via CMS or frontmatter)

### Best Projects (Top 3)
- Card grid, 3 items, link to `/projects`
- See section 4 for content

### Latest from Notes
- Show 3 most recent post previews (title, excerpt, date, read time)
- Link to full `/notes` page

### Latest Repos (live)
- Fetch from GitHub API: `https://api.github.com/users/kitospace/repos?sort=updated&per_page=5`
- Display: name, description, language, stars, updated date
- Fallback: static list if API fails

### Footer
- Links + social + minimal copyright

---

## 3. Projects Page Design

### Filterable Grid
- **Tags:** `CV` | `NLP` | `Agents` | `Robustness` | `All`
- **Layout:** CSS Grid, 2–3 columns on desktop, 1 on mobile
- **Card template:**

```
┌─────────────────────────────────────┐
│ [Project thumbnail or icon]         │
│                                     │
│ Project Title                       │
│ Short one-line description          │
│                                     │
│ [CV] [NLP] [Agents]  ← tags         │
│                                     │
│ GitHub · Live Demo (optional)       │
└─────────────────────────────────────┘
```

### Project Card Fields
- `title`, `description` (1–2 lines), `tags[]`, `github`, `demo`, `thumbnail`, `date`, `slug`

### Interaction
- Filter by tag: client-side filter (no reload)
- Click card → `/projects/[slug]` with full storytelling

---

## 4. Best Projects (Curated Top 3)

### 1. Adversarial Robustness for Autonomous Driving Perception
- **Tags:** Robustness, CV
- **Description:** Research on adversarial patches and physical-world attacks against object detectors in autonomous driving. Achieved [X]% robustness improvement on YOLO/Faster R-CNN under targeted perturbations. Published/s submitted to [venue]. 
- **Metrics:** Model robustness, attack success rate reduction
- **Links:** Paper, code (if public)

### 2. Production RAG Pipeline for Enterprise Search
- **Tags:** NLP, Agents
- **Description:** End-to-end RAG system deployed at Optum: chunking strategies, embedding models, hybrid retrieval (dense + sparse), and reranking. Reduced hallucination rate by [X]% and improved retrieval precision on internal benchmarks.
- **Metrics:** Latency, retrieval@k, hallucination rate
- **Links:** (Internal—describe without exposing)

### 3. MCP Server Suite for AI Agent Tooling
- **Tags:** Agents
- **Description:** Model Context Protocol servers enabling AI agents to query internal APIs, databases, and tools. Built [N] MCP servers used by [X] teams. Improves agent reliability and reduces integration time.
- **Metrics:** Servers shipped, adoption
- **Links:** GitHub (if open-sourced)

---

## 5. Notes / Blog Content Plan

### 12 Post Ideas
1. **RAG retrieval: dense vs sparse vs hybrid** — When to use each, benchmarks, trade-offs  
2. **Chunking strategies that actually work** — Semantic vs fixed vs recursive, real examples  
3. **Reducing hallucination in RAG systems** — Guardrails, verification, citations  
4. **MCP 101: building your first Model Context Protocol server**  
5. **AI agents in production: what breaks and how to fix it**  
6. **Adversarial patches in the wild: a practical intro**  
7. **Object detection under distribution shift** — Domain adaptation, robustness  
8. **Reranking for RAG: why and how**  
9. **Embedding models: choosing and evaluating**  
10. **Tool use in LLM agents: design patterns**  
11. **Physical-world adversarial attacks: constraints and mitigations**  
12. **From prototype to production: RAG deployment checklist**

### 3 Fully Written Posts (see `/content/notes/`)

- `rag-dense-vs-sparse-hybrid.md`
- `mcp-first-server.md`
- `adversarial-patches-intro.md`

---

## 6. Resume Highlights Section

### 6 Bullet Achievements
1. **RAG pipeline:** Reduced hallucination by ~40% and improved retrieval precision on enterprise search via hybrid retrieval and reranking.
2. **MCP servers:** Designed and shipped 3+ Model Context Protocol servers, enabling AI agents to integrate with internal APIs and tools.
3. **Adversarial research:** Improved object detector robustness against physical-world adversarial patches in autonomous driving scenarios.
4. **Production NLP:** Deployed and maintained NLP models for document understanding and extraction at scale.
5. **Research output:** M.Tech thesis on adversarial attacks in autonomous vehicles; work submitted to CV/ML venues.
6. **Open source:** Active contributor to ML/NLP projects; maintainer of [relevant repo if any].

### Skills Matrix

| Category | Skills |
|----------|--------|
| **NLP** | RAG, retrieval, embeddings, chunking, reranking, LLMs |
| **AI / ML** | Object detection, adversarial robustness, domain adaptation |
| **Agents** | MCP, tool use, agent orchestration |
| **Languages** | Python, TypeScript (or as per your stack) |
| **Tools** | PyTorch, LangChain/LlamaIndex, Hugging Face, Git |

---

## 7. Contact Page Copy

**Headline:** Get in touch

**Body:**

> I'm open to collaborations, research discussions, and opportunities in applied AI—especially RAG, NLP, and robust vision systems.
>
> **Best ways to reach me:**
> - **LinkedIn** — for professional and recruiting inquiries  
> - **GitHub** — for technical collaboration and open source  
> - **Email** — for longer-form or research-related conversations

**CTA:** [LinkedIn] [GitHub] [Email]

**Note:** Keep the page minimal. Avoid lengthy forms; direct links are enough.

---

## 8. Visual Style

### Theme
- **Default:** Dark mode preferred (fits dev/AI audience)
- **Toggle:** Light/dark switch with `prefers-color-scheme` + manual override
- **Palette (dark):** `#0a0a0a` background, `#ededed` text, `#3b82f6` accent, `#525252` muted
- **Palette (light):** `#fafafa` background, `#171717` text, same accent

### Typography
- **Headings:** Geist, Inter, or similar—clean, modern
- **Body:** Same family, 16–18px, line-height 1.6
- **Monospace:** For code snippets—Fira Code or JetBrains Mono

### Animation
- **Micro-interactions:** Hover states on cards, buttons, links (scale/underline/color)
- **Page transitions:** Optional, lightweight (fade or slide < 200ms)
- **No heavy JS animations:** Prefer CSS transitions for performance
- **Target:** 90+ Lighthouse (Performance, Accessibility, Best Practices, SEO)

### Layout
- Max-width content: ~720px for prose, ~1100px for grids
- Generous whitespace, minimal borders
- Card shadows: subtle, `0 1px 3px rgba(0,0,0,0.1)`

---

## 9. SEO

### Title Template
```
{Page Title} | Puneet Kumar Rajan — AI Engineer
```

### Description Template
```
Puneet Kumar Rajan (KitoSpace) — AI Engineer specializing in RAG, NLP, AI agents, and adversarial robustness. M.Tech AI @ IIT Hyderabad. Software Engineer @ Optum.
```

### Page-Specific Meta

| Page | Title | Description |
|------|-------|-------------|
| Home | Puneet Kumar Rajan — AI Engineer | AI Engineer building NLP, RAG, and robust vision systems. M.Tech AI @ IIT Hyderabad. Projects, notes, and resume. |
| Projects | Projects — Puneet Kumar Rajan | Applied AI projects: RAG pipelines, MCP servers, adversarial robustness research. Filterable by CV, NLP, Agents. |
| Notes | Notes — Puneet Kumar Rajan | Technical notes on RAG, AI agents, adversarial ML, and production AI. |
| Resume | Resume — Puneet Kumar Rajan | Experience, skills, and achievements. AI Engineer at Optum, M.Tech AI from IIT Hyderabad. |
| Contact | Contact — Puneet Kumar Rajan | Get in touch for collaborations, recruiting, or research discussions. |

### OpenGraph
- **og:title:** Same as meta title
- **og:description:** Same as meta description (or 150-char variant)
- **og:image:** `/og-image.png` (1200×630) — headshot or branded graphic
- **og:type:** `website`
- **og:url:** Canonical URL per page

### Twitter Card
- **twitter:card:** `summary_large_image`
- **twitter:title, description, image:** Same as OG

---

## File Structure (Recommended)

```
kitospace-website/
├── content/
│   ├── notes/           # MD files for blog
│   ├── projects/        # MD or JSON for projects
│   └── resume.json      # Resume highlights
├── public/
│   └── og-image.png
├── src/
│   ├── components/
│   ├── pages/
│   └── lib/             # GitHub API, etc.
├── WEBSITE-SPEC.md
└── README.md
```

---

*Last updated: Feb 2025*
