<p align="center">
  <img src="claude_animation.gif" alt="AI Job Search" width="180">
</p>

<h1 align="center">AI Job Search</h1>

<p align="center">
  <em>An agentic job-application pipeline built on <a href="https://claude.com/claude-code">Claude Code</a>.<br>
  It finds the jobs, scores the fit, writes the CV and cover letter, reviews its own output, and compiles the PDFs.</em>
</p>

<p align="center">
  <img alt="Claude Code" src="https://img.shields.io/badge/built%20with-Claude%20Code-8A5CF6">
  <img alt="LaTeX" src="https://img.shields.io/badge/documents-LaTeX-008080">
  <img alt="TypeScript" src="https://img.shields.io/badge/scrapers-TypeScript%20%2F%20Bun-3178C6">
  <img alt="License" src="https://img.shields.io/badge/license-MIT-green">
</p>

---

## The idea

Job hunting is a repetitive, high-volume task made of four sub-tasks that all
require the *same* underlying knowledge about you:

1. **Find** postings worth reading.
2. **Judge** whether each one is actually a fit — honestly, including the gaps.
3. **Write** a CV and cover letter tailored to that specific posting.
4. **Prepare** for the interview that follows.

Most tools solve exactly one of these and lose your context between them. A
generic "AI resume builder" doesn't know that you turned down a role like this
last month, doesn't know your thesis topic, and can't tell you that a posting
is a 40% fit and not worth your evening.

**This repo makes the profile the single source of truth and hangs every step
off it.** Your career history, behavioral profile, writing voice, and
deal-breakers are stored once as structured markdown. Every command —
searching, scoring, drafting, reviewing, interview prep — reads from that same
store. Nothing is re-typed, nothing is invented, and every claim in a generated
document is traceable back to a line in your profile.

The second idea is **verification as part of the loop, not a step you do
afterwards.** A drafting agent writes; a *separate* agent with a clean context
researches the company and critiques the draft; the drafter revises; then the
LaTeX is actually compiled and the rendered PDF is read back and re-checked
until the page count and layout are right. The output that reaches you has
already been through review.

---

## System overview

```mermaid
flowchart TB
    subgraph SOURCE["📥 Your material"]
        DOCS["documents/<br/>CV · LinkedIn · diplomas<br/>references · past applications"]
        INT["Interview<br/>(guided Q&A)"]
    end

    subgraph CORE["🧠 Profile store — single source of truth"]
        P1["CLAUDE.md<br/>master profile"]
        P2["01 candidate profile<br/>02 behavioral profile<br/>03 writing style"]
        P3["04 job evaluation rubric<br/>05 CV templates<br/>06 letter templates<br/>07 interview prep"]
    end

    subgraph SEARCH["🔎 Discovery layer"]
        CLI["Job portal CLIs<br/>(TypeScript / Bun)"]
        DEDUP["Dedup + fit ranking"]
    end

    subgraph OUT["📄 Output layer"]
        FIT["Fit report"]
        CV["Tailored CV (PDF)"]
        CL["Cover letter (PDF)"]
        PREP["Interview talking points"]
        PLAN["Upskilling plan"]
    end

    DOCS --> P1
    INT --> P1
    P1 --- P2 --- P3

    CORE -->|"search queries"| CLI
    CLI --> DEDUP --> FIT
    CORE -->|"rubric + history"| FIT
    FIT --> CV
    FIT --> CL
    CORE --> CV
    CORE --> CL
    CV --> PREP
    CORE --> PLAN
    FIT --> PLAN
```

---

## The commands

| Command | What it does |
|---|---|
| `/setup` | Builds your profile — from a documents folder, a pasted CV, or a guided interview. Idempotent; re-run as you add material. |
| `/expand` | Enriches the profile from public sources you've linked (GitHub, portfolio, Scholar, Kaggle) and from syllabi of named courses/certs. Each finding is tagged with its source. |
| `/scrape` | Searches the configured job portals, deduplicates against previous runs, and ranks by fit. |
| `/apply <url \| text>` | The full application pipeline: evaluate → draft → review → revise → compile → verify. |
| `/upskill` | Diffs your profile against tracked postings and produces a prioritized gap heatmap plus a study plan with time estimates. |
| `/add-template` | Registers your own LaTeX CV / cover-letter template, test-compiles it, and wires it into `/apply`. |
| `/reset` | Wipes profile data or the documents folder. Shows the blast radius and requires typing `RESET`. |

---

## Workflow 1 — Onboarding (`/setup`)

The profile is built once and reused forever. Three entry paths converge on the
same structured store.

```mermaid
flowchart LR
    START(["/setup"]) --> DETECT{"What's<br/>available?"}

    DETECT -->|"documents/ populated"| A["Path A · Documents<br/>Parse CV, LinkedIn export,<br/>diplomas, references"]
    DETECT -->|"CV pasted in chat"| B["Path B · Import<br/>Extract structured fields"]
    DETECT -->|"nothing yet"| C["Path C · Interview<br/>Section-by-section Q&A"]

    A --> GAPS{"Missing<br/>fields?"}
    B --> GAPS
    C --> GAPS

    GAPS -->|yes| ASK["Ask targeted<br/>follow-up questions"]
    ASK --> GAPS
    GAPS -->|no| WRITE["Write profile files"]

    WRITE --> W1["CLAUDE.md"]
    WRITE --> W2["Skill profile files 01–07"]
    WRITE --> W3["cv/main_example.tex"]
    WRITE --> W4["search-queries.md"]

    W1 & W2 & W3 & W4 --> DONE(["Profile ready"])
```

> Re-run a single slice at any time — e.g. `/setup --section search` to
> reconfigure target roles, skills, locations and portals without touching the
> rest of the profile.

---

## Workflow 2 — Discovery (`/scrape`)

```mermaid
flowchart TB
    Q["search-queries.md<br/>roles · skills · locations"] --> FAN{"Fan out<br/>in parallel"}

    FAN --> P1["Jobindex"]
    FAN --> P2["Jobnet"]
    FAN --> P3["Akademikernes Jobbank"]
    FAN --> P4["Jobdanmark"]
    FAN --> P5["LinkedIn<br/>(country-agnostic)"]

    P1 & P2 & P3 & P4 & P5 --> RAW["Raw postings"]

    RAW --> DD{"Seen before?<br/>(seen_jobs.json)"}
    DD -->|yes| DROP["Drop silently"]
    DD -->|no| SCORE["Score against profile<br/>skills · seniority · location<br/>sector · deal-breakers"]

    SCORE --> RANK["Ranked shortlist<br/>with fit rating + reasoning"]
    RANK --> PICK(["Pick one → /apply"])
```

The portal CLIs are small, dependency-light TypeScript programs — one per job
board. Adding a new market means writing one more CLI to the same interface;
nothing else in the system changes. The LinkedIn tool is location-parameterized
and works in any country out of the box.

---

## Workflow 3 — The application pipeline (`/apply`)

This is the core of the repo: a **drafter–reviewer loop closed by real PDF
compilation.**

```mermaid
flowchart TB
    IN(["/apply &lt;url or pasted text&gt;"]) --> PARSE["1 · Parse posting<br/>requirements · nice-to-haves<br/>company · location"]

    PARSE --> EVAL["2 · Evaluate fit<br/>skills · experience · culture<br/>location · career trajectory"]
    PROFILE[("Profile store")] -.-> EVAL

    EVAL --> GATE{"Worth<br/>applying?"}
    GATE -->|"weak fit"| STOP(["Report honestly<br/>and stop"])
    GATE -->|"good fit"| DRAFT["3 · Draft<br/>tailored CV + cover letter<br/>(LaTeX)"]
    PROFILE -.-> DRAFT

    DRAFT --> REVIEW["4 · Reviewer agent<br/>fresh context · researches company<br/>critiques framing + keywords"]
    REVIEW --> REVISE["5 · Revise on feedback"]

    REVISE --> COMPILE["6 · Compile<br/>lualatex → CV<br/>xelatex → cover letter"]
    COMPILE --> INSPECT{"Read rendered PDF.<br/>CV exactly 2 pages?<br/>Letter exactly 1 page?<br/>No orphaned titles?<br/>Fonts consistent?"}

    INSPECT -->|"no"| FIX["Targeted LaTeX fixes<br/>needspace + enlargethispage<br/>relevance-weighted line cuts"]
    FIX --> COMPILE

    INSPECT -->|"yes"| VERIFY["7 · Verification checklist<br/>every claim traced to profile"]
    VERIFY --> OUT(["Final PDFs + talking points"])

    style GATE fill:#fff3cd,stroke:#d39e00
    style INSPECT fill:#fff3cd,stroke:#d39e00
    style STOP fill:#f8d7da,stroke:#c82333
    style OUT fill:#d4edda,stroke:#28a745
```

### What makes this loop different

**The fit gate is real.** The pipeline will tell you a posting is a poor match
and stop. A tool that scores everything as a 90% fit is a tool that wastes your
evenings.

**Separation of drafter and reviewer.** The reviewer is a second agent spawned
with a clean context. It researches the company independently and critiques the
draft it is handed. A single agent reviewing its own work reliably approves its
own weak framing; two agents don't.

**The PDF is the artifact, not the `.tex`.** LaTeX page-break behavior is not
predictable from source. Job titles orphan to the next page, cover letters
spill onto page two, list fonts silently fall back to the body font. So the
pipeline compiles, *reads the rendered pages back*, and iterates until the
layout is genuinely correct.

**Relevance-weighted cutting.** When a CV overflows two pages, lines aren't cut
oldest-first. Each candidate line is scored on relevance to *this* posting,
uniqueness in the document, and whether the cover letter depends on it — and
the lowest total score goes first. A ten-year-old bullet that hits the
posting's keywords outranks a recent bullet that doesn't.

**No fabrication.** Every claim in a generated document must map to a line in
the profile store. Gaps are acknowledged rather than papered over.

---

## Workflow 4 — Skill gap analysis (`/upskill`)

```mermaid
flowchart LR
    JOBS["Tracked postings<br/>(or a single URL)"] --> EXTRACT["Extract required<br/>skills + frequency"]
    PROF[("Profile store")] --> HAVE["Skills you have<br/>+ proficiency"]

    EXTRACT --> DIFF{"Gap analysis"}
    HAVE --> DIFF

    DIFF --> HEAT["Heatmap<br/>demand × gap size"]
    HEAT --> PRIO["Prioritized list"]
    PRIO --> RES["Study resources<br/>(web-searched)<br/>+ time estimates"]
    RES --> REPORT(["upskill/&lt;date&gt;.md"])
```

---

## Repository map

```
AI-Job-Search/
├── CLAUDE.md                    # Master profile + workflow rules (the contract)
├── .claude/
│   ├── commands/                # /setup /apply /expand /add-template /reset
│   ├── skills/
│   │   ├── job-application-assistant/   # 01–07: profile, voice, rubric, templates
│   │   ├── job-scraper/                 # search orchestration
│   │   └── upskill/                     # gap analysis
│   └── settings.json            # scoped permissions (shared, safe to commit)
├── .agents/skills/              # Job portal CLIs (TypeScript / Bun)
│   ├── jobindex-search/  jobnet-search/  jobbank-search/  jobdanmark-search/
│   └── linkedin-search/         # zero-dependency, any country
├── cv/                          # moderncv LaTeX (banking style)
├── cover_letters/               # custom cover.cls + Lato/Raleway fonts
├── templates/                   # your own templates via /add-template
├── documents/                   # your source material (gitignored contents)
├── tools/                       # salary benchmarking utilities
└── SETUP.md                     # detailed install guide
```

**Design rule:** the framework is public, your data is not. Everything personal
— generated CVs, cover letters, scraped results, salary data, the contents of
`documents/`, tracking spreadsheets — is gitignored by default. Templates are
stored with `[PLACEHOLDER]` tokens, so they're safe to share.

---

## Quick start

**Prerequisites:** [Claude Code](https://claude.com/claude-code), Python 3.10+,
[Bun](https://bun.sh), and a LaTeX distribution with `lualatex` + `xelatex`
(TeX Live or MiKTeX).

```bash
# 1. Clone
git clone <this-repo> && cd AI-Job-Search

# 2. Install the job portal CLIs
for tool in jobbank-search jobdanmark-search jobindex-search jobnet-search linkedin-search; do
  (cd .agents/skills/$tool/cli && bun install)
done

# 3. Build your profile
claude
```

Then, inside Claude Code:

```
/setup                                  # build your profile
/scrape                                 # find matching roles
/apply https://example.com/job/12345    # run the full pipeline
```

Full instructions, troubleshooting and salary-tool setup live in
[SETUP.md](SETUP.md).

---

## Tips for good output

**Profile depth is the single biggest quality lever.** A thin profile produces
generic applications; a rich one produces genuinely tailored ones.

- Don't list job titles — describe the work. Projects, tools, decisions,
  measurable outcomes.
- Put skills in context. *"Built churn-prediction pipelines in Python with
  scikit-learn"* gives the system far more to work with than *"Python, ML."*
- Record what energized you and what drained you. That's what lets the system
  surface roles you wouldn't have searched for yourself.

The framework supports both **explicit targeting** (you know the role you want)
and **latent discovery** (surfacing transferable-skill paths into sectors you
hadn't considered).

---

## Notes and limits

- The core workflow — profiling, fit evaluation, drafter–reviewer drafting — is
  language- and country-agnostic. The bundled portal CLIs target the Danish
  market; `linkedin-search` works anywhere.
- The LinkedIn tool uses public unauthenticated endpoints and is intended for
  **personal use only**. Automated access is against LinkedIn's Terms of
  Service — keep volume low.
- Salary benchmarking is bring-your-own-data. Without a `salary_data.json`, the
  step is skipped silently.

---

## Acknowledgements

- Framework foundations from [Mads Lorentzen](https://github.com/MadsLorentzen)'s
  [ai-job-search](https://github.com/MadsLorentzen/ai-job-search).
- Job portal CLI skills adapted from [Mikkel Krogholm](https://github.com/mikkelkrogsholm)'s
  [skills repo](https://github.com/mikkelkrogsholm/skills).
- Built with [Claude Code](https://claude.com/claude-code) by [Anthropic](https://anthropic.com).

## License

MIT — see [LICENSE](LICENSE).

---

> ### ℹ️ About this repository
>
> **This is a public clone — a sanitized, shareable copy of the project, kept
> here so the idea, architecture and workflows can be read and reused.**
>
> The version I actually run in production lives in a **private repository**.
> It carries my real candidate profile, live scraper state and search history,
> generated applications, salary data, and the server-side pieces — none of
> which belong in a public repo. Those files are excluded here by
> [`.gitignore`](.gitignore) by design.
>
> So: everything you need to understand the system and run your own copy is in
> this repo. What you won't find is my personal data or the production
> deployment. If something looks like it's missing, that's why — it's private,
> not broken.
</content>
