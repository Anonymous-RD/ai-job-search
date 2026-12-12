# Search Queries for Job Scraper

## Installed portal CLIs (primary for `/scrape`)

`/scrape` discovers every portal skill under `.agents/skills/*/SKILL.md` and runs its CLI first. None ship with AI Job Search: copy the ones for your market from [community-portals](https://github.com/ai-job-search-dev/community-portals) (e.g. `linkedin-search`, `freehire-search` under `portals/global/`), or build one with `/add-portal`. You do **not** need a matching `site:` line below for those CLIs to run.

The `site:` query templates in this file are the **WebSearch fallback** — for portals without a CLI, company career pages, or when a CLI fails.

**Language scope:** write every query category in every language listed in your CLAUDE.md Languages table where you target roles (primarily English for tech/global/India roles).

## Search Sites

Primary (trusted job boards & installed CLIs):
- **linkedin-search** (CLI) — LinkedIn public job listings (India / Remote / Global)
- **freehire-search** (CLI) — Tech-focused global & remote listings via freehire.me
- **wellfound.com** — Startup & product engineering / AI roles (remote & India)
- **workatastartup.com** (Y Combinator) — Vetted YC-backed startup engineering, AI & design roles
- **crunchbase.com** / **builtin.com** — Funded tech companies & verified company profiles
- **naukri.com** / **instahyre.com** / **hirist.tech** — Verified India tech & product roles
- **remoteok.com** / **weworkremotely.com** — Vetted global remote tech & design roles

Secondary (direct company ATS career pages via Google — avoids spam/fake aggregators):
- `site:boards.greenhouse.io`, `site:jobs.lever.co`, `site:jobs.ashbyhq.com`, `site:jobs.workable.com`

*(Avoid untrusted/scrape-heavy spam aggregators; prefer the installed CLIs, official company career pages, and the trusted platforms above.)*

## Query Categories

Queries are grouped by priority.

### Priority 1: Full-Stack / MERN & Product Engineering

These match your core software and product engineering track.

#### Plain terms (portal CLIs)

```
Full Stack Developer
MERN Stack Developer
Product Engineer
Software Development Engineer
```

#### WebSearch-only (`site:` fallback)

```
site:naukri.com "Full Stack Developer" MERN React Node India OR Remote
site:linkedin.com/jobs "Full Stack" OR "Product Engineer" TypeScript React India OR Remote
site:wellfound.com "Full Stack Engineer" OR "Product Engineer" remote
site:boards.greenhouse.io OR site:jobs.lever.co "Full Stack" TypeScript Python remote
```

### Priority 2: AI / ML & GenAI Engineering

These match your applied AI, RAG, and agentic workflow experience.

#### Plain terms (portal CLIs)

```
AI Engineer
GenAI Engineer
Machine Learning Engineer
LLM Engineer
```

#### WebSearch-only (`site:` fallback)

```
site:naukri.com "AI Engineer" OR "GenAI" FastAPI LangChain India OR Remote
site:linkedin.com/jobs "GenAI Engineer" OR "AI Engineer" LangGraph RAG India OR Remote
site:wellfound.com "AI Engineer" LLM Python remote
site:jobs.ashbyhq.com OR site:boards.greenhouse.io "AI Engineer" LangChain Python remote
```

### Priority 3: UI/UX Design, Automations & Creative Tech

Adjacent design, frontend, and automation roles.

#### Plain terms (portal CLIs)

```
UI UX Designer
Frontend Engineer
Design Engineer
AI Automation Engineer
```

#### WebSearch-only (`site:` fallback)

```
site:naukri.com "UI UX Designer" Figma React India OR Remote
site:linkedin.com/jobs "Design Engineer" OR "Frontend Engineer" Figma React India OR Remote
site:wellfound.com "UI UX Designer" OR "Design Engineer" remote
```

### Priority 4: IT Recruitment, Influencer Marketing & Brand Solutions

Your talent outreach, creator collaborations, and digital/brand strategy track.

#### Plain terms (portal CLIs)

```
IT Recruiter
Technical Recruiter
Influencer Marketing
Brand Solutions
```

#### WebSearch-only (`site:` fallback)

```
site:naukri.com "Technical Recruiter" OR "IT Recruiter" India OR Remote
site:linkedin.com/jobs "Influencer Marketing" OR "Brand Solutions" India OR Remote
site:linkedin.com/jobs "IT Recruiter" remote India
```

## Location Filter

- **Ideal:** Remote (India or global), Bhubaneswar (Odisha)
- **Acceptable:** Any major tech hub in India (Bengaluru, Hyderabad, Pune, Delhi NCR, Mumbai, Chennai — open to relocation)
- **Acceptable (International):** Remote global, or international relocation **with visa sponsorship**
- **Reject / Deal-breaker:** International on-site roles explicitly stating no visa sponsorship

## Language Filter

Working languages in CLAUDE.md: English (Fluent), Hindi (Native), Odia (Native), Bengali (Fluent), Telugu (Fluent). Apply `04-job-evaluation.md`'s Language Gate: exclude postings requiring an undeclared language; flag postings requiring a higher level than declared.

## Date Filter

Only include jobs posted within the last 14 days, matching `/scrape` Step 1b.3: use a supported recency filter or filter the returned publication dates client-side. A future application deadline does not bypass this discovery window; `/rank` handles deadline expiry and urgency separately after discovery. If a posting date cannot be determined, include it but flag as "date unknown".

## Adapting Queries

If the user specifies a focus area, select queries from the matching category and also generate 2-3 custom queries for that focus. For example:
- "/scrape genai" -> Priority 2 queries + custom GenAI/RAG queries
- "/scrape recruiter" -> Priority 4 queries + custom technical recruiter queries
