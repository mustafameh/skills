---
name: job-search
description: >-
  Find and shortlist relevant AI/ML job openings in the UK matching the user's
  profile. Use when the user asks to "find jobs," "search for roles," "look for
  positions," "refill the pending list," or wants to discover new openings to
  apply to. Covers searching job boards, scoring relevance, filtering
  deal-breakers, and outputting a ranked shortlist for user approval.
---

# Job Search

Find UK-based AI/ML roles that match the user's profile, require visa sponsorship, and sit within 0–3 years experience. The goal is quality over quantity: cast a wide net, then ruthlessly filter down to the roles with the highest chance of getting an interview.

## Candidate Profile

Use this as the ground truth for relevance scoring. Read the CV at `/Users/Mustafa.Mehmood/Desktop/Personal/Mustafa_Mehmood.pdf` for full details, but here is the summary:

### Strong-match skills (direct experience)

- LLM fine-tuning (LLaMA 70B, QLoRA/LoRA, LLaMA Factory, DeepSpeed ZeRO-3)
- Multi-agent systems (tool-use agents, ReAct reasoning, agentic pipelines)
- RAG systems (LangChain, LangGraph, knowledge-base construction)
- NLP (spaCy, Hugging Face Transformers, text classification, NER)
- LLM evaluation and adversarial testing (automated pipelines, Cohen's Kappa)
- Prompt engineering and structured output
- RLHF (training pipelines for tool-use and function-calling)
- Synthetic data generation and curation
- Python, PyTorch, vLLM, MLflow, AWS (EC2, SageMaker, Lambda, Bedrock)

### Moderate-match skills (some exposure)

- Computer vision (CNN, transfer learning, Keras — academic projects)
- Data science / classical ML (sklearn, pandas, EEG/eye-tracking data)
- Full-stack web (React, TypeScript, Next.js, Node.js, Flask, PostgreSQL, MongoDB)
- Cloud MLOps (Docker, Databricks, Spark — used but not primary focus)
- Multimodal AI (limited but interested)

### Education

- MSc Artificial Intelligence (Distinction), University of Nottingham
- BSc Computer Science (Hons), University of Nottingham
- Published researcher (Springer Nature)

### Current role

- Applied Scientist at Thomson Reuters (London) — building multi-agent systems for legal M&A due diligence, fine-tuning LLMs for contract drafting, designing adversarial evaluation pipelines.

### Visa situation

- Graduate route visa valid until December 2026
- Needs Skilled Worker visa sponsorship after that
- **Sponsorship is a hard requirement** — skip any role that explicitly says "no sponsorship"

## Hard Deal-Breakers (instant skip)

If ANY of these apply, do not include the role in results:

1. **No visa sponsorship** — ONLY skip if the listing or company page **explicitly** says "visa sponsorship is not provided" or equivalent. Silence on sponsorship is NOT a deal-breaker. Most UK tech companies on the sponsor register will sponsor if they want the candidate enough.
2. **PhD required** — "PhD required" or "must have PhD" (PhD preferred is fine)
3. **Security clearance required** — SC, DV, or any government clearance
4. **Defense / military company** — arms manufacturers, defense contractors, military tech
5. **Quant / HFT finance** — high-frequency trading firms, quantitative hedge funds
6. **4+ years experience required** — roles that explicitly demand 4+ YoE, or are titled Senior/Staff/Principal/Lead. 3-year asks are the grey zone: keep if the rest of the JD reads entry-to-mid. Anything 4+ is a low-probability application regardless of other signals.
7. **Base salary ≥ £80k (GBP)** — if the listing shows an explicit salary or salary band with a floor at £80k or above, skip it. UK listings at that level almost always target 5+ YoE even when the title says "Engineer." If the listing shows a range that crosses £80k (e.g. £60–100k), keep it but flag in the Concerns column. If salary is absent, do NOT penalize.
8. **Posted > 30 days ago** — if you can determine the posting date and it's older than 30 days, skip. Old listings either filled, got pulled from the pipeline, or are zombie posts. If the date can't be determined after a reasonable check, keep but flag "date unknown."
9. **Applications closed** — the listing says closed, expired, or the apply button is gone.
10. **Already applied, pending, or skipped** — the company+role combo appears in any of:
    - `/Users/Mustafa.Mehmood/Desktop/Personal/job-applications/applied.md`
    - `/Users/Mustafa.Mehmood/Desktop/Personal/job-applications/pending.md`
    - `/Users/Mustafa.Mehmood/Desktop/Personal/job-applications/skipped.md`

## Relevance Scoring

After passing deal-breaker filters, score each role on a 1–5 scale across these dimensions:

| Dimension | Weight | What to evaluate |
|-----------|--------|-----------------|
| Skill overlap | 35% | How many of the "strong-match" skills does the JD ask for? Bonus if it hits 3+ strong-match areas |
| Experience fit | 25% | Does the stated experience range include 1–2 years? Graduate/entry roles score highest |
| Sponsorship signal | 10% | Confirmed=5, On register=4, Likely (mid/large no mention)=3.5, Possible (startup no licence)=2.5, Uncertain ("must have right to work")=2. Explicit refusal is already handled by deal-breaker #1, so the scale starts at "no information" and goes up. |
| Freshness | 10% | <7 days = 5, 7–14 days = 4, 14–30 days = 3, date unknown = 2.5. >30 days is a deal-breaker, not scored. |
| Company stage | 10% | Startups and mid-size companies score higher (better odds than FAANG-tier competition) |
| Role specificity | 10% | "AI Engineer building agentic systems" scores higher than "Software Engineer (AI team)" |

**Composite score** = weighted average. Only present roles scoring 3.5+ to the user.

### How to evaluate sponsorship likelihood

Most UK tech listings say nothing about sponsorship. That's fine — the user currently has a Graduate visa valid until Dec 2026, so they have the right to work NOW. Sponsorship only matters when the company needs to switch them to a Skilled Worker visa later, and most companies that like a candidate will do this.

Use this hierarchy to classify sponsorship likelihood:

1. **Listing says "we sponsor Skilled Worker visas"** → "Confirmed"
2. **Company is on the UK Skilled Worker sponsor register** → "Very likely" — check at https://www.gov.uk/government/publications/register-of-licensed-sponsors-workers. Being on the register means they already have the infrastructure to sponsor.
3. **Large/mid company (100+ employees) with no mention** → "Likely" — most established UK tech companies sponsor if they want the candidate. Include the role.
4. **Small startup with no mention** → "Possible" — startups may not have a sponsor licence yet but can apply for one (takes ~8 weeks). Include if skill match is strong, flag the risk.
5. **Listing says "must have existing right to work in the UK"** → "Uncertain" — this sometimes means no sponsorship, but sometimes just means they want someone who can start immediately (which the user can, on their Graduate visa). Include but note it.
6. **Listing says "no sponsorship" or "we cannot sponsor"** → hard skip (deal-breaker #1)

**Key insight**: The user has a valid Graduate visa until Dec 2026. They can accept ANY job offer right now regardless of sponsorship. Sponsorship only becomes critical 6+ months in, by which point the employer knows the candidate and is far more likely to sponsor. So don't over-filter on sponsorship — only skip roles that explicitly refuse it.

### How to evaluate freshness

Finding posting dates is platform-specific:

- **Google Search**: append `&tbs=qdr:w` (past week) or `&tbs=qdr:m` (past month) to the URL, or use the "Tools → Any time → Past week/month" dropdown.
- **LinkedIn**: use the "Date posted" filter (Past 24 hours / Past week / Past month). Search results also show "Posted N days ago" badges.
- **Greenhouse / Ashby / Lever / Workable**: most ATS platforms show a posting date on the listing page itself or in the page metadata (inspect the HTML if it's not visible).
- **Company career pages**: hit-or-miss. If there's no date, check the Wayback Machine for when the URL first appeared, or mark as "date unknown."
- **Aggregators (Indeed, Otta, ai-jobs.net)**: usually show a "posted N days ago" label, but these are often stale or re-indexed — prefer the date on the original ATS listing if you can reach it.

Prefer ≤7-day listings — they have the lowest applicant-per-slot ratio and the highest chance of the hiring bar still being calibrated to what's in the JD.

## Search Strategy

### Phase 1: Cast the net (find ~20–30 candidates)

**Parallelize where possible.** The 7 rounds below are largely independent, so spin up multiple subagents (one per round, or one per platform) and merge their results. Sequential execution works but leaves significant speed on the table — a full search should take ~5 minutes wall-clock, not 20.

**Do not limit yourself to a fixed list of job boards.** Use every available channel: web search, job board browsing, company career pages, aggregators, niche boards, and direct Google queries. The goal is to surface roles you wouldn't find by checking just one or two sites.

#### Title variations to cover

Rotate through these when building queries. Hitting the same title twice with different skills and platforms is usually more productive than one query with all titles OR'd together.

- **Core ML/AI**: AI Engineer, ML Engineer, Machine Learning Engineer, Applied Scientist, NLP Engineer, LLM Engineer, Research Engineer, GenAI Engineer
- **Consulting / customer-facing**: AI Consultant, AI Solutions Engineer, AI Solutions Architect, Forward Deployed Engineer (FDE), Applied AI Engineer
- **Early-career**: Graduate AI/ML Engineer, Junior AI Engineer, AI Associate, Data Scientist (entry-level)

#### Skill angles

- multi-agent, agentic systems, agent frameworks
- RAG, retrieval-augmented generation
- LLM fine-tuning, LoRA, QLoRA, instruction tuning
- NLP (broad), spaCy, Hugging Face
- RLHF, preference optimization, DPO
- synthetic data generation
- LLM evaluation, red-teaming, adversarial testing
- prompt engineering (structured output, tool-use)

#### Recency filters (use on EVERY search)

Apply recency filters at the search layer, not just post-hoc. For every query:

- Start with "past week" filter. If results <5, expand to "past month."
- Google: `&tbs=qdr:w` (week) or `&tbs=qdr:m` (month)
- LinkedIn: Past 24 hours → Past week → Past month
- Most ATS-hosted boards don't have a date filter — sort by newest and stop when you hit >30-day listings

#### Search rounds

| Round | Angle | What to try | Primary sources |
|-------|-------|-------------|-----------------|
| 1 | Visa-sponsor pre-filtered | Browse by role | `huntukvisasponsors.com/jobs/role/{ai-engineer, machine-learning-engineer, data-scientist, applied-scientist}`; `machinelearningjobs.co.uk` with sponsorship filter |
| 2 | Broad web search | Title + skill + "UK" + "2026" + recency | Unrestricted Google with `tbs=qdr:w`; vary titles (AI Consultant, LLM Engineer, FDE, etc.) |
| 3 | Startup boards | Browse + filter UK | `workatastartup.com/jobs`, `wellfound.com`, `otta.com` / `welcometothejungle.com` |
| 4 | ATS-hosted boards | `site:` queries | `site:boards.greenhouse.io`, `site:jobs.ashbyhq.com`, `site:apply.workable.com`, `site:jobs.lever.co` + "UK" + AI/ML keywords |
| 5 | Aggregators / niche | Use their filters | LinkedIn Jobs (Past Week), Indeed UK, `artificialintelligencejobs.co.uk`, `ai-jobs.net` (filter UK), `builtin.com/jobs` |
| 6 | Skill deep-dives | Skill-first instead of title-first | "RAG engineer UK", "fine-tuning LLM engineer UK hiring", "agentic engineer London 2026", "RLHF engineer UK", "synthetic data UK" |
| 7 | Direct company pages | Companies flagged as interesting in earlier rounds | Go straight to their careers page |

Keep going until you have at least 20 distinct roles. Stop early if you hit 20 after 3 rounds. If still under 15 after 5 rounds, keep pushing and loosen the recency filter to "past month."

### Phase 2: First-pass filter (cut to ~15)

For each result from Phase 1:

1. **Open the job listing** (fetch URL or navigate via browser)
2. **Check deal-breakers** — salary, posting date, experience cap, clearance, PhD, sponsorship refusal, and `applied.md` / `pending.md` / `skipped.md`. If any apply, discard immediately
3. **Read the full JD** — not just the title. Some "AI Engineer" roles are really frontend/devops with an AI label
4. **Check experience requirement** — 4+ YoE → discard; 3-year asks are borderline (keep if the JD otherwise reads entry-to-mid)
5. **Check salary** — explicit floor ≥£80k → discard; band crossing £80k → keep and flag
6. **Check posting date** — >30 days → discard; record the exact date for the Freshness score
7. **Note sponsorship signal** — explicit sponsor, on register, ambiguous, or no

Discard anything that fails. Keep ~15 roles.

### Phase 3: Deep evaluation (narrow to ~8)

For each surviving role:

1. **Score it** using the relevance scoring table above — record ALL six component scores, not just the composite
2. **Write a 1-sentence rationale** for why this role fits or doesn't
3. **Check the UK sponsor register** for the company if sponsorship is ambiguous. Cache the register CSV once per session — the file is ~70k rows, don't re-download per company
4. **Rank by composite score**

Cut everything below 3.5 composite. Keep ~8 roles.

**If fewer than 5 roles survive:** lower the composite threshold to 3.0 BEFORE widening the recency window. A borderline-relevant fresh role beats a highly-relevant zombie post from 45 days ago.

### Phase 4: Present to user (let them pick ~5)

Show a table with these columns:

| # | Company | Role | Location | Posted | Score | Components | Sponsorship | Platform | Key match reasons | Concerns |
|---|---------|------|----------|--------|-------|------------|-------------|----------|------------------|----------|

Column notes:

- **Posted**: "3d", "2w", etc. — recency at a glance. Sorts the user's attention naturally toward freshest roles
- **Score**: composite (e.g., `4.2/5`)
- **Components**: compact breakdown `Sk5/Ex4/Sp3/Fr5/St4/Ro4` (skill / experience / sponsor / freshness / stage / role-specificity). One glance tells the user what's driving the composite
- **Sponsorship**: "Confirmed", "On register", "Likely", "Possible", or "Uncertain"
- **Platform**: where the listing lives (Greenhouse, Ashby, LinkedIn, company site, etc.). **Flag LinkedIn Easy Apply listings** — they typically get 500+ applicants, so the composite should be notably higher than a non-Easy-Apply equivalent to justify the application slot
- **Key match reasons**: 2-3 bullets on SPECIFIC matches (e.g., "Explicit RAG + LangChain + multi-agent", not "good AI match")
- **Concerns**: anything worth knowing (e.g., "asks 3 yrs, you have ~1.5", "salary band crosses £80k cap", "role broad — could be more backend than ML")

**Example row:**

| 3 | Acme AI | LLM Engineer | London (hybrid) | 5d | 4.3/5 | Sk5/Ex4/Sp4/Fr5/St4/Ro4 | On register | Ashby | RAG + LangGraph stack; fine-tuning LLaMA for legal docs; multi-agent pipeline | Asks "2–4 yrs" — borderline; no explicit sponsorship mention |

**Ask the user which roles to add to `pending.md`.** Do not add anything without their approval.

### Phase 5: Update pending.md

For each role the user approves:

1. Read current `/Users/Mustafa.Mehmood/Desktop/Personal/job-applications/pending.md`
2. Append a row: `#`, Company, Role, Location, URL, Priority, Notes
3. Priority: map from composite score (4.5+ = Critical, 4.0–4.4 = High, 3.5–3.9 = Medium)

## Avoiding Duplicate Work

Before starting ANY search:

1. Read `/Users/Mustafa.Mehmood/Desktop/Personal/job-applications/applied.md`
2. Read `/Users/Mustafa.Mehmood/Desktop/Personal/job-applications/pending.md`
3. Read `/Users/Mustafa.Mehmood/Desktop/Personal/job-applications/skipped.md`
4. Build a set of (Company, Role) pairs from all three files
5. Normalize company names before comparison — lowercase, strip suffixes like "Ltd"/"Inc"/"(UK)", collapse whitespace. "Acme AI" and "Acme AI Ltd" should match
6. Skip any result that matches an existing pair — silently, don't clutter the user's output with rejects

**Stale search check:** `stat` the mtime of `pending.md`. If it was modified in the last 48 hours, a recent search may have already surfaced the freshest roles. Tell the user and ask whether to proceed with a new search anyway or let them review pending first.

## Quality Checks

Before presenting results to the user, verify:

- [ ] Every role has been opened and the full JD read (not just titles from search results)
- [ ] All deal-breakers checked — including salary (£80k), posting date (30d), experience cap (4+ YoE), and all three dedup files (`applied.md`, `pending.md`, `skipped.md`)
- [ ] No role from the three dedup files is in the results
- [ ] Sponsorship status has been investigated (not left as "unknown")
- [ ] Posting date recorded for every role (or explicitly flagged "date unknown")
- [ ] Composite AND component scores calculated, not guessed
- [ ] The table includes specific match reasons, not generic ones like "good fit" or "relevant experience"

## Do NOT

- Do not include a role just because it has "AI" in the title. Read the JD.
- Do not present more than 10 roles. Decision fatigue past the top 5 drops application quality for every role — fewer, better options produce more interviews than a long menu.
- Do not stop searching after checking 2-3 sources. Run at least 4 search rounds with varied queries before moving to filtering.
- Do not guess sponsorship status. Check the listing and the sponsor register if unclear.
- Do not add roles to `pending.md` without user approval.
- Do not present roles the user has already applied to, that are already pending, or that appear in `skipped.md`.
- Do not be lazy and stop at the first 5 decent results. The goal is to find the BEST 5–8 from a pool of 20+.
- Do not over-value LinkedIn Easy Apply listings. They get 500+ applications. If the composite is roughly equal, prefer a role with a proper company-ATS application — the applicant pool is an order of magnitude smaller.
