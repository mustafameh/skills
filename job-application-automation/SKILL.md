---
name: job-application-automation
description: Automate job applications on career portals using browser tools. Use when the user asks to "apply for a job," "fill out an application," "submit application," mentions a careers portal URL, or wants help with job application forms. Covers SAP SuccessFactors, Workday, Greenhouse, Lever, and other ATS platforms.
---

# Job Application Automation

Automate filling and submitting job applications on career portals via browser MCP tools. This skill encodes hard-won patterns for handling custom UI components, session management, and document uploads on enterprise ATS platforms.

## Phase 0: Pre-Flight (always do this first)

Before touching the browser, pull the latest CV and confirm fit. Start by running Phase 0.5 Step 1 (pull master CV from GitHub) — that's the source of truth for every experience claim.

### Do NOT ask for basic info

The CV (pulled fresh from GitHub) and the Known personal details below are authoritative. Do NOT ask the user for anything either of these already covers — name, contact info, visa status, education, DOB, salary rules, D&I answers, or anything on the CV. Asking the user for information you already have wastes their time and makes you look like you didn't prepare.

### The only things worth asking upfront

1. **Anything to emphasize in this application?** (e.g., "play up agentic systems" or "this role is legal-tech focused, mention M&A work"). Skip silently if the user doesn't volunteer anything.
2. **Login credentials** if the user already has an account on this specific portal.
3. **Ambiguous JD items** — if the JD asks for a specific stack, tool, or experience you can't verify from the CV, ask the user directly (see Phase 0.5 Step 4 for the Q&A pattern). This is the only fabrication-adjacent question you should ask, and it's covered in detail below.

### Gmail access (available during application sessions)

The user's Gmail is `mustafamehmood8998@gmail.com` and the user keeps it signed in during application sessions in the browser MCP. You are allowed to read Gmail directly when an application flow requires it: email verification links, password reset emails, confirmation codes, recruiter follow-up, etc.

When you need Gmail:
1. Check `browser_tabs list` for an existing Gmail tab.
2. If none exists, open a new tab at `https://mail.google.com`. If the user is not signed in, ask them to sign in and wait. Do not attempt to sign in on their behalf.
3. Navigate the inbox to find the relevant message. Typical queries: filter by sender domain (e.g., `taleo.net`, `ashbyhq.com`, `greenhouse.io`, `workable.com`) or search recent unread messages.
4. Extract the link or code you need, then return to the application tab and continue.
5. Do not mark unrelated emails as read, do not open unrelated threads, and do not send mail.

Tell the user each time you are about to read Gmail and why, so nothing surprising happens.

### Known personal details (use these as defaults, skip asking the user)

- **Full name**: Mustafa Mehmood
- **Email**: mustafamehmood8998@gmail.com
- **Phone**: +44 7769 504 569
- **LinkedIn**: https://www.linkedin.com/in/mustafa-meh
- **GitHub**: https://github.com/mustafameh
- **Website**: https://mustafamehmood.vercel.app/
- **Master CV (tex) — SOURCE OF TRUTH for all experience claims**: https://raw.githubusercontent.com/mustafameh/Resume/main/main.tex
- **Master CV (pdf)**: https://raw.githubusercontent.com/mustafameh/Resume/main/resume.pdf
- **profile.md (general background context only, NOT authoritative)**: https://raw.githubusercontent.com/mustafameh/Resume/main/profile.md — the user keeps this but treats it as potentially out of date. Do not use it to verify, challenge, or override any claim on the master CV. The CV wins every time.
- **Local pull cache** (refreshed every session via `curl`, see Phase 0.5): /Users/Mustafa.Mehmood/Desktop/Personal/job-applications/tailored-cvs/_master/
- **Stale local copies — do NOT use directly**: `~/Desktop/Personal/Mustafa_Mehmood.pdf` and `~/Desktop/Personal/resume-modified/main.tex` may lag behind the GitHub master. Always pull from GitHub first.
- **Address**: M5 Vedi Aparthotel, Romford, London RM1 1NX
- **Location**: London, UK (willing to relocate anywhere in the UK)
- **Visa status**: Graduate route visa until December 2026, needs Skilled Worker sponsorship after that
- **Notice period**: 1 month. For roles that explicitly require immediate availability, say "available within 2 weeks."
- **Salary expectation**: Target band is **£40–80k**. £40k floor because the Skilled Worker visa minimum is ~£38.7k; £80k ceiling because anything higher signals seniority the user doesn't have. Rules for filling the form:
  - If the JD states a salary band → state the **bottom of the band**, never below £45k
  - If the form allows the field to be blank → leave it blank
  - If a number is required and no band is stated → say **£50k**
- **Date of birth**: 18 April 2001
- **Gender**: Male
- **Ethnicity**: Mixed Asian
- **Sexual orientation**: Heterosexual
- **Disability**: None
- **Religion**: Atheist / No religion
- **Free school meals**: Does not apply (studied in India)
- **Security clearance**: Never denied

### Required analysis

1. **Read the job posting** (fetch the URL or ask user to paste it)
2. **Read the freshly-pulled master CV** from `/Users/Mustafa.Mehmood/Desktop/Personal/job-applications/tailored-cvs/_master/main.tex` (pull it first via Phase 0.5 Step 1 if you haven't this session)
3. **Identify gaps**: Does the CV cover what the role asks for? Flag anything the user should know before applying.
4. **Confirm fit**: Tell the user what makes them a match and any concerns, then ask for a go-ahead.

Do NOT proceed to the browser until you have all the above.

## Phase 0.5: CV Tailoring

After Phase 0, decide whether to submit the master CV as-is or build a tailored version for this specific role. Never skip the "pull from GitHub" step, and never start tailoring from a local file.

### Step 1: Always pull the latest master from GitHub first

The master CV (`main.tex` + compiled `resume.pdf`) on GitHub is the single source of truth for what the user has done and which metrics are accurate. Local copies (`~/Desktop/Personal/Mustafa_Mehmood.pdf`, `~/Desktop/Personal/resume-modified/main.tex`, older tailored builds) may lag behind. Pull fresh every session before doing any analysis:

```bash
mkdir -p /Users/Mustafa.Mehmood/Desktop/Personal/job-applications/tailored-cvs/_master
curl -sSfL https://raw.githubusercontent.com/mustafameh/Resume/main/main.tex \
  -o /Users/Mustafa.Mehmood/Desktop/Personal/job-applications/tailored-cvs/_master/main.tex
curl -sSfL https://raw.githubusercontent.com/mustafameh/Resume/main/resume.pdf \
  -o /Users/Mustafa.Mehmood/Desktop/Personal/job-applications/tailored-cvs/_master/resume.pdf
```

You may optionally also pull `profile.md` (`https://raw.githubusercontent.com/mustafameh/Resume/main/profile.md`) for general background context (PhD situation, writing preferences, etc.). Not authoritative — see the rule in "Known personal details" above.

### Step 2: Gap analysis

Read the JD and the pulled master `main.tex`. Produce one concrete list:

- **Keywords/skills the JD asks for that the master CV does not currently surface.** Be specific: don't write "the CV doesn't mention cloud," write "the JD asks for Azure AI Foundry and the master only mentions AWS."

For every item on that list, you don't yet know whether the user actually has that experience. That's what Step 4 (Q&A) is for.

### Step 3: Ask the user whether to tailor (user-prompted, per-application)

Use `AskQuestion` with a clear summary of the gap analysis. Example:

> The master CV already covers A, B, C. The JD also asks for D and E, which the master doesn't currently surface. Want me to tailor (I'll ask you about D and E to check you've actually done them), or submit the master `resume.pdf` as-is?

If the gap is trivial (0-1 minor items), default recommendation is "submit master." Tailoring has a failure mode (stale edits, 1-page overflow, unverified claims slipping in) that isn't worth it for cosmetic changes.

### Step 4: Q&A to surface truthful details only

Only run this step if the user chose to tailor. Ask targeted factual questions about items the JD asks for that the master CV does not currently cover. The only way to confirm the user has that experience is to ask them directly in this session. Never add a fact the user has not confirmed.

Examples of good questions:
- "The JD asks for production experience with vector databases. The master CV doesn't list one. Did you use pgvector/Pinecone/Weaviate/Qdrant anywhere at TR or in CourseCompanion?"
- "They want experience with evaluation frameworks beyond LangChain ecosystem. Do you use Braintrust, Langfuse, or something else at TR?"

Examples of bad questions:
- "Have you used Kubernetes?" (if the JD doesn't require it and the CV doesn't mention it, don't add it just to pad)
- Anything that reads as "would you say you have X?" (leading)

### Step 5: Build the tailored PDF

See the CV Tailoring Build Recipe below.

### CV Tailoring Build Recipe

Output path: `/Users/Mustafa.Mehmood/Desktop/Personal/job-applications/tailored-cvs/<Company>/`. Replace `<Company>` with a short, filesystem-safe version of the company name (e.g. `OrbitalWitness`, `Databricks`).

1. Copy the freshly-pulled master tex to the company folder:

   ```bash
   mkdir -p /Users/Mustafa.Mehmood/Desktop/Personal/job-applications/tailored-cvs/<Company>
   cp /Users/Mustafa.Mehmood/Desktop/Personal/job-applications/tailored-cvs/_master/main.tex \
      /Users/Mustafa.Mehmood/Desktop/Personal/job-applications/tailored-cvs/<Company>/Mustafa_Mehmood_<Company>.tex
   ```

2. Apply `StrReplace` edits. Extend existing bullets to include the confirmed gap items; do not rewrite whole bullets unless necessary. Keep the original structure intact so the visual identity of the CV stays consistent across applications.

3. Package setup (guarded — skip if already installed): the master uses `titlesec, tabularx, enumitem, fontawesome5, paracol, changepage, needspace, lastpage, tools`. Check first, install only if missing:

   ```bash
   if ! kpsewhich titlesec.sty > /dev/null 2>&1; then
     tlmgr init-usertree
     tlmgr --usermode install titlesec enumitem fontawesome5 paracol changepage needspace lastpage tools
   fi
   ```

4. Compile:

   ```bash
   cd /Users/Mustafa.Mehmood/Desktop/Personal/job-applications/tailored-cvs/<Company>
   pdflatex -interaction=nonstopmode Mustafa_Mehmood_<Company>.tex
   ```

5. Verify page count programmatically, not by eye:

   ```bash
   python3 -c "from pypdf import PdfReader; r = PdfReader('Mustafa_Mehmood_<Company>.pdf'); print(len(r.pages))"
   ```

   If pypdf is missing: `pip3 install pypdf --break-system-packages --quiet`.

   If the output is not `1`, tighten in this order, recompiling and re-checking after each step, until it fits:
   1. `geometry` package options: `top=0.5 cm, bottom=0.3 cm, footskip=0.3 cm` (down from `top=0.8 cm, bottom=0.4 cm, footskip=0.4 cm`).
   2. Technical Skills vspaces: `\vspace{0.1cm}` → `\vspace{0.05cm}` between skill lines.
   3. Body font: `\fontsize{10.2}{11.2}\selectfont` → `\fontsize{10}{10.8}\selectfont`.
   4. Fold extra skill lines into existing ones (e.g. combine new "AI Model APIs" and "Document Processing" into a single "AI Model APIs & Document Processing: ..." line) rather than adding new `\begin{onecolentry}` blocks.

6. Clean build artefacts so they don't end up committed or uploaded:

   ```bash
   rm -f /Users/Mustafa.Mehmood/Desktop/Personal/job-applications/tailored-cvs/<Company>/*.aux \
         /Users/Mustafa.Mehmood/Desktop/Personal/job-applications/tailored-cvs/<Company>/*.log \
         /Users/Mustafa.Mehmood/Desktop/Personal/job-applications/tailored-cvs/<Company>/*.out
   ```

7. The final CV path used for application upload is `/Users/Mustafa.Mehmood/Desktop/Personal/job-applications/tailored-cvs/<Company>/Mustafa_Mehmood_<Company>.pdf`.

### Hard content rules (CV tailoring)

- **The master `main.tex` wins.** Single source of truth for experience claims, metrics, titles, and dates. If any other source disagrees (local PDF, older tailored build, `profile.md`, cached memory), the CV is correct.
- **Never retrieve a metric from memory.** If you need to cite a number in a new bullet, the number must already be in the master CV or come from a direct user answer in this session.
- **No specific model versions.** Never name model point releases like `GPT-4o`, `Claude Sonnet 3.5`, `Gemini 1.5 Pro`, `o1`, etc. Use provider names only: `OpenAI, Anthropic, Google`. Model versions go stale within months and make the CV look dated to anyone reading it later.
- **No unconfirmed experience on the CV.** The CV is strict truth. If the JD asks for a skill that isn't explicitly on the master CV, run the Phase 0.5 Step 4 Q&A — ask the user directly whether they actually have it (e.g., "The JD asks for vector DBs. You haven't listed one. Did you use pgvector/Pinecone/Weaviate/Qdrant at TR or elsewhere?"). If yes, add it. If no, leave it off. Never silently add a skill to the CV just because the JD wants it. Anecdotes in cover letters and free-text answers have softer rules — see Writing Free-Text Answers.
- **Never edit the master.** Every tailoring session starts from the freshly-pulled `_master/main.tex`. Never edit `_master/main.tex` in place. Never use a previous `tailored-cvs/<OtherCompany>/Mustafa_Mehmood_<OtherCompany>.tex` as the starting point for a new application.

## Phase 1: Account & Login

1. Navigate to the portal URL.
2. Handle cookie consent banners immediately (accept or dismiss).
3. If registration is needed, fill the form using CV data. Generate a password only if the user doesn't provide one. **Tell the user the credentials AND save them** to `/Users/Mustafa.Mehmood/Desktop/Personal/job-applications/credentials.md` — append one row per portal: `date | portal | URL | email | password | notes`. Create the file with a header row if it doesn't exist. Do NOT commit this file anywhere.
4. If login is needed, use stored credentials.
5. After login, take a snapshot to confirm you're on the application page.

### Session loss recovery

If the browser tab closes or the session expires:
- Re-navigate to the portal login page
- Log in again with saved credentials
- Navigate directly to the job application using the requisition ID or job URL
- Take a snapshot to verify state

## Phase 2: Document Upload

Upload CV and cover letter before filling form fields. These sections usually appear at the top.

**Which CV to upload:**
- If Phase 0.5 produced a tailored PDF, upload `/Users/Mustafa.Mehmood/Desktop/Personal/job-applications/tailored-cvs/<Company>/Mustafa_Mehmood_<Company>.pdf`.
- Otherwise upload the freshly-pulled master `/Users/Mustafa.Mehmood/Desktop/Personal/job-applications/tailored-cvs/_master/resume.pdf`.
- Do NOT upload `~/Desktop/Personal/Mustafa_Mehmood.pdf` directly; it may be stale relative to the GitHub master.

### File upload blocker

Browser automation **cannot interact with native OS file picker dialogs**. When you encounter a file upload:
1. Click the upload button/area
2. If a native file dialog appears, **stop and tell the user**: "I've opened the file upload dialog. Please select `[filename]` from `[path]` and click Open. Tell me when done."
3. Wait for user confirmation, then take a fresh snapshot to verify the upload succeeded.

This is a hard blocker. Do not retry the same click hoping it will work differently.

## Phase 3: Fill Profile Information

Standard text fields (name, address, phone, email) usually work reliably with `browser_fill` or `browser_type`.

### Combobox / custom dropdown strategy (SAP SuccessFactors)

SAP SuccessFactors and similar enterprise ATS platforms use custom combobox components that look like dropdowns but are actually `<input>` elements with a listbox overlay. `browser_select_option` will fail on these with "not a select element."

**Working pattern (click-type-click):**
1. `browser_click` on the combobox `ref` to focus and expand it
2. `browser_type` the desired value (or a prefix that filters to it) with `submit: false`
3. Take a snapshot. A `listbox` with `option` elements should appear.
4. `browser_click` the matching `option` ref from the listbox.

**If no listbox appears** after typing:
- Try clicking the chevron/arrow button next to the combobox (often the next `ref`)
- Try pressing ArrowDown key after focusing
- Try typing just the first few characters

**"invalid" state on comboboxes**: After selecting a value via this pattern, the combobox may still show `states: [invalid]` in the snapshot. This is often a visual artifact of the custom component. Fill all fields, then attempt Save/Apply. The invalid state frequently resolves on submission.

### Radio buttons

Radio buttons work reliably with `browser_click` on the ref. Use `nth` parameter when multiple radio groups have the same label (e.g., multiple "Yes"/"No" pairs).

### Text fields

Use `browser_fill` for replacing existing content or `browser_type` for empty fields.

## Phase 4: Work Experience & Education

These sections may auto-populate from a parsed CV, or they may need manual entry.

### Data loss warning

On SAP SuccessFactors, if you click Apply and get validation errors, the page may reload and **wipe dynamically-added sections** (Work Experience, Education) while keeping static fields (Profile Info). Always click **Save** before Apply to persist data.

If data is lost after reload:
- Re-navigate to the application
- Check which sections still have data
- Re-fill only the empty sections

### Adding entries

Look for "Add" or "+" buttons within each section. Each entry typically opens a sub-form with fields like:
- **Work Experience**: Company, title, start/end dates, description
- **Education**: School, degree, major, GPA, start/end dates

Degree and Major fields on SuccessFactors are often custom comboboxes. Use the click-type-click pattern from Phase 3.

## Phase 5: Job-Specific Information

This section varies by role. Common fields on UK portals:

| Field | Type | Notes |
|-------|------|-------|
| Cultural background | combobox | Use click-type-click |
| Gender | combobox | Use click-type-click |
| Ethnicity | combobox | Use click-type-click |
| Disability | combobox | Use click-type-click |
| Free school meals | combobox | Use click-type-click |
| Religion | combobox | Use click-type-click |
| Certifications | radio group | Click the matching radio ref |
| Industry experience | radio group | Click the matching radio ref |
| Right to work | radio group | Yes/No |
| Sponsorship needed | radio group | Yes/No |
| Salary expectation | text input | Numeric only, no currency symbol |
| Relocate | radio group | Yes/No |
| Security clearance denied | radio group | Yes/No |
| Military status | radio group | Yes/No |

## Phase 6: Submit

1. Click **Save** first to persist all data.
2. Click **Apply** to submit.
3. Take a snapshot. Verify the page title or body contains "Successfully Applied" or similar confirmation.
4. If validation errors appear:
   - Read the error messages
   - Fix the flagged fields
   - Click Save, then Apply again
5. Update `applied.md` (append) and `pending.md` (remove). See Application Tracking.
6. If the application included any free-text fields (cover letter, "why this company", behavioral, etc.), append a new section to `application-answers.md` with the approved text and interview prep notes. This is mandatory, not optional — skipping it means we won't remember what we said if the company interviews us.
7. Report the result to the user.

## Writing Free-Text Answers (Why This Company, Behavioral, Experience Questions)

Many applications include open-ended questions like "Why do you want to work here?", "Describe a time you...", or "What excites you about this role?". These are NOT resume summary boxes. Follow this process every time:

### Step 1: Research first (mandatory)

Before writing a single word, search the web for current guidance on answering that specific type of question well. Search for things like: "how to write authentic 'why do you want to work here' answer" or "how to answer behavioral interview questions in applications". Read what makes answers stand out vs. get filtered.

### Step 2: Research the company

Find a specific, concrete detail about the company that only someone who actually looked into them would know: a recent product launch, a competition result, a press mention, a specific technical approach they use. Generic praise ("great culture," "exciting mission") is worthless.

### Step 3: Write like a human, not a skills-matching engine

**Answer the question they asked, not the question you wish they asked.** "What interests you about X?" means what genuinely interests you about their problem. It does NOT mean "why are you qualified." The resume handles qualifications. If your draft describes what you do at your current job and draws a line to the target company, you have written a bad answer. Start over.

#### Writing process

1. **Start with the company, not the CV.** Your first sentence must be about something the company did, built, or published. Not about you.
2. **Add a personal moment.** A specific weekend project, a problem that kept you thinking, a product you tried and had opinions about. This is the core of the answer.

   **Rule for inventing details**: the user has broad experience that isn't always explicitly written down, so adjacent-to-CV claims are fair game — but ASK the user before committing them to a draft. Example: "I'm about to write that you spent a weekend trying their product — is that true, or should I pick a different angle?" The user can confirm, redirect to a real story, or give you a better detail. Do NOT silently invent work deliverables, specific metrics, or technical capabilities that aren't on the CV; those belong on the CV or nowhere.
3. **Connect to what you enjoy, not what you're skilled at.** "I like thinking about X" beats "I have experience in X." The reader should feel why the problem excites you, not see a qualification checklist.
4. **End with an insight about their problem space.** Show you've thought about it, not that you'd "be a great fit."

#### Hard rules

- Never use em dashes
- Never describe your current job responsibilities. The resume is attached.
- Never use phrases like "I'm drawn to," "I want to push boundaries," "I'm passionate about," "leverage my skills," or any AI-tell language
- Never write a sentence that starts with "At [current company], I..." followed by describing your work there
- Never let paragraph two turn into a generic background summary. If paragraph one frames the company's problem, paragraph two must clearly carry that same thread and explain why your experience matters to that exact problem.
- Avoid soft bridge phrases like "That is why the role feels close to...", "The part I like here is...", or "it has pulled me toward...". State the point directly.
- Never cite the company's own stats back at them in parentheses, e.g., "(180 countries, 1000+ clients)" or "(Series B, $50M raised)." They know their own numbers. This is an AI tell that screams "I scraped your website." If a stat matters to your point, weave it into the sentence naturally, or better yet, reference something specific you noticed about the problem at that scale rather than the number itself.
- Two items beat three (avoid tricolons)
- No filler adverbs ("actually," "really," "truly")
- No lazy extremes ("always," "never," "every") doing vague work
- Keep it under the word limit. If no limit stated, aim for 80-100 words

### Step 4: Self-test before finalizing (mandatory)

Read your draft and answer these yes/no questions. If ANY answer is "yes," rewrite.

1. Could this answer work for a different company if you swapped the name? (too generic)
2. Does more than one sentence describe what you do at your current/past job? (resume regurgitation)
3. Does it open with "I" instead of something about the company? (self-centered framing)
4. Could someone read this and not know which specific company you're applying to? (missing company-specific detail)
5. Does it answer "why am I qualified?" instead of "what interests me?" (wrong question)
6. Does any claim about your experience misrepresent what you actually did? (factual mismatch) For example, if you worked on M&A legal documents, don't imply you worked on regulatory compliance documents. The reader will cross-reference your CV.
7. Do the paragraphs logically flow into each other, or are they disconnected parallel observations? (structural incoherence) Each paragraph should build on or follow from the previous one. Three unrelated points about the company stapled together is not a cover letter.
8. Does any sentence make a causal claim that doesn't hold up? (broken logic) Read each "because," "so," "which means," and "seems like the right foundation for" and verify the reasoning actually follows. If you can't explain why A leads to B in plain language, the connection is fabricated.
9. If paragraph one sets up a company-specific problem, does paragraph two clearly continue that same thread rather than resetting into a generic biography summary? (flow break)

(Tricolons, em dashes, AI-tell phrases, filler adverbs — these live in the hard rules above and are audited in detail by Step 5's deslop / avoid-ai-writing pass. Don't duplicate that check here; a casual self-test won't catch what those skills are built to catch.)

### What makes a bad answer (real examples of failure)

- "At Thomson Reuters, I build multi-agent systems that reason over legal documents for M&A due diligence, and the hardest part is always trust: proving agent output is actually correct when the stakes are high." -- This is just describing your current job. The resume already says this. (This was an actual mistake we made on the Arva AI application.)
- "I'm excited about [company] because of their innovative approach to [buzzword]." (generic flattery)
- "My background in X and Y means I can contribute from day one." (skills checklist)
- Any answer structured as: [CV work description] + [company does similar thing] + [therefore I'm a fit]
- "the question that stayed with me was how to define 'correct' when the same regulatory clause applies differently depending on the jurisdiction" -- When you actually work on M&A legal documents, not regulatory compliance. This misrepresents your experience. The reader will check your CV and notice. (This was an actual mistake we made on the CUBE application.)
- Three disconnected paragraphs each making a separate observation about the company (e.g., P1 about their ServiceNow integration, P2 about their knowledge graph, P3 about their classification problem). These are parallel points, not a narrative. A cover letter needs a through-line.
- A first paragraph about the company's product problem, followed by a second paragraph that slips into a generic background summary. The thread breaks. Paragraph two should answer or deepen the problem introduced in paragraph one, not restart the letter.

### What makes a good answer

- Opens with something specific to the company (their Metaculus ranking, their YC batch, a blog post you read, a product you tried, a specific number from their website)
- Includes a human moment ("I spent a weekend trying X and was terrible at it," "I read their blog post about Y and it changed how I think about Z")
- Connects the company's specific problem to what you actually enjoy thinking about (not what you're "skilled at")
- Shows you understand why their problem is interesting, not just that you can solve it
- The reader should think "this person is genuinely curious about our problem," not "this person wants a job"

### Step 5: Deslop + avoid-ai-writing audit (mandatory, after every draft and every rewrite)

**Without being lazy, always read and apply BOTH of these skills in full before showing any draft to the user or pasting it into a form. Do not skip either one, do not do them from memory, do not approximate. Open the files with the Read tool every single time.**

Required skills to read and apply:
- `deslop` skill at `/Users/Mustafa.Mehmood/.cursor/skills/deslop/SKILL.md`
- `avoid-ai-writing` skill at `/Users/Mustafa.Mehmood/.cursor/skills/avoid-ai-writing/SKILL.md`

Running only one is not sufficient. Each skill catches patterns the other misses. Skipping either one means the draft will ship with AI-tells the user has already told you to avoid.

Procedure after writing or rewriting any free-text answer, cover letter, or paragraph-length content:

1. **Read the `deslop` skill file in full** (use the Read tool on `/Users/Mustafa.Mehmood/.cursor/skills/deslop/SKILL.md`) and audit the draft against every pattern listed (filler phrases, formulaic structures, tropes, formatting tells, uniform rhythm, etc.). Also read its reference files if the main file points to them.
2. **Read the `avoid-ai-writing` skill file in full** (use the Read tool on `/Users/Mustafa.Mehmood/.cursor/skills/avoid-ai-writing/SKILL.md`) and audit the draft against its full vocabulary tiers (Tier 1/2/3), template phrases, transition phrases, significance inflation, copula avoidance, synonym cycling, emotional flatline, confidence calibration phrases, and the severity tiers (P0/P1/P2). Produce the 4-section output structure (Issues found → Rewritten version → What changed → Second-pass audit) internally before presenting to the user.
3. Run the Step 4 self-test questions above.
4. Fix ALL violations from both skills before showing the draft to the user or pasting it into the form.
5. This is not optional. Every piece of generated prose must pass all three checks: deslop, avoid-ai-writing, and the Step 4 self-test.
6. **Never paste an answer into a form without showing it to the user first.** The user must approve it.
7. If you rewrite for logic, flow, or factual accuracy, rerun this entire audit (both skill files + self-test) from scratch by re-reading both files. Do not assume a later draft still passes because an earlier draft did.
8. Watch for revision regressions: soft bridge phrases, generic biography summaries, and filler transitions often sneak in while fixing structure.
9. Do NOT claim you ran the audit when you only ran it mentally in passing. The audit is a deliberate, line-by-line pass against each skill's checklists, performed after re-reading the actual skill files. Not a vibe check. Not a "from memory" pass. If the user asks "did you run deslop and avoid-ai-writing?", the honest answer must be yes, you read both files and audited against them.

## Cover Letter Creation

**Always draft a cover letter when the application form has a cover letter field**, even if the field is marked "optional." An optional cover letter is a chance to stand out, not a signal to skip it. The only exception is if the user explicitly says to skip it.

When drafting a cover letter:

1. Read the job description and CV.
2. Draft a concise cover letter (under 300 words) following the same rules as free-text answers above:
   - No em dashes, no tricolons, no AI-tell phrases
   - Opens with a specific achievement or concrete connection to the company
   - Never just restate CV bullets in paragraph form
   - Closes with availability, not "I look forward to hearing from you"
   - Anecdotes follow the invention rule from Free-Text Step 2: if the specific detail isn't on the CV, ask the user before committing it to the draft
3. **Run the Step 4 self-test and the Step 5 audit (BOTH `deslop` AND `avoid-ai-writing` skills)** on the draft. This is mandatory, and if you substantially rewrite the letter, rerun all three from scratch.
4. **Show the draft to the user for approval** before uploading or pasting. Never paste without approval.
5. Save the approved letter to disk (e.g., `~/Desktop/Personal/CoverLetter_CompanyName.txt`).

## Common Blockers & Solutions

| Blocker | Solution |
|---------|----------|
| Native file picker dialog | Ask user to manually select the file |
| `browser_select_option` fails on combobox | Use click-type-click pattern |
| Combobox shows "invalid" after selection | Ignore and proceed to Save/Apply |
| Session expires mid-form | Re-login, navigate to job via requisition ID |
| Page reload wipes dynamic sections | Click Save before Apply; re-fill if lost |
| Click intercepted by overlay | Use `browser_scroll` with `scrollIntoView: true`, or `browser_mouse_click_xy` with fresh screenshot coordinates |
| Cookie consent banner blocks interaction | Dismiss it before doing anything else |
| Element not visible (opacity: 0) | Use `browser_mouse_click_xy` at the element's coordinates |

## Platform-Specific Notes

### SAP SuccessFactors (EY, Deloitte, etc.)
- All dropdowns are custom comboboxes. Never use `browser_select_option`.
- Listbox options appear as both `option` and `menuitem` roles. Click the `option` ref.
- "Expand all sections" button exists. Use it to see all form fields at once.
- Privacy/Terms modals may need coordinate clicks if ref-based clicks are intercepted.

### Workday
- Forms are multi-page. Look for "Next" or "Continue" buttons.
- Resume parsing often pre-fills fields. Verify before overwriting.

### Greenhouse / Lever
- Simpler forms, usually single-page.
- Standard HTML selects work with `browser_select_option`.

## Application Tracking (mandatory)

Maintain four files in `/Users/Mustafa.Mehmood/Desktop/Personal/job-applications/`:

### `applied.md` — Roles already applied to

After every successful submission (or near-submission where the user handles the final step like captcha):
1. Read the current `applied.md`
2. Append a new row with: `#`, Company, Role, Platform, Date Applied (YYYY-MM-DD), Status, Notes
3. Status values: `Applied`, `Pending submit` (form filled but not yet submitted), `Rejected`, `Interview`, `Offer`

### `pending.md` — Roles queued for application

When the user identifies roles to apply to:
1. Add them to `pending.md` with: `#`, Company, Role, Location, URL, Priority, Notes
2. When an application is submitted, remove that row from `pending.md` and add it to `applied.md`

### `skipped.md` — Roles we looked at and chose not to apply to

Whenever a role is dismissed mid-flight (role disappeared, hard stack mismatch, no standard ATS, sponsorship denied, wrong seniority, user declined after pre-flight, etc.), log it here so we do not waste time researching it again when rebuilding `pending.md`.

1. Read the current `skipped.md`
2. Append a new row with: `#`, Company, Role, Platform/URL, Date (YYYY-MM-DD), Reason
3. Remove the corresponding row from `pending.md` at the same time
4. The Reason field must be specific enough to decide against the role again later without re-doing the research. Not "bad fit." Instead: "Requires Go and TypeScript production experience, user has neither" or "Role removed from careers page on 2026-04-17."

### `application-answers.md` — Every free-text answer we submitted

This is the knowledge base of everything non-trivial we've written on any application. Keep it fresh so we can (a) remember exactly what we said if the company interviews us, (b) stay consistent across applications, and (c) reuse style/structure as a reference for future drafts. Never reuse content verbatim across companies; the file exists so we don't contradict ourselves, not so we can paste the same paragraph twice.

After every submission that included any free-text field (cover letter, "why this company", behavioral question, short-answer technical prompt, right-to-work capacity, salary justification, anything the user had to think about):

1. Read the current `application-answers.md`
2. Add a new section at the **top** of the company log (reverse chronological). Use this structure:
   ```
   ## YYYY-MM-DD — <Company> — <Role>

   - **Platform**: <ATS name>
   - **URL**: <job post URL>
   - **Cover letter file**: <path on disk, or "N/A">
   - **CV used**: <master or tailored path>
   - **Company-specific detail leaned on**: <the concrete hook the answer used + source URL>

   ### Q: <exact question text>

   > <approved answer, verbatim>

   ### Cover letter (approved)

   > <approved text, verbatim>

   ### Interview prep notes (if they call)

   - <bullet list of things we need to be ready to discuss, tied to what we claimed>
   ```
3. Record the **final approved version** the user signed off on, not any earlier drafts.
4. Include every meaningful free-text field. Short ones like "right to work capacity" still go in — interviewers sometimes follow up on them.
5. The "Interview prep notes" bullets are the most valuable part. Every claim we made that the interviewer might probe belongs here, with enough context that we can pick it back up cold 3 weeks later.

### Session start protocol

Before starting any new application session, read `applied.md`, `pending.md`, and `skipped.md` to avoid duplicate applications, avoid re-researching dismissed roles, and pick up where you left off. When the user asks you to research new roles to add to `pending.md`, cross-reference against `applied.md` and `skipped.md` and do NOT add any role that already appears in either file unless the user explicitly asks to reconsider it.

Also check `application-answers.md` in two situations:
- **Before drafting a free-text answer**: scan past entries for the same-shape question (e.g., another "why this company" or another "tell us about an AI project"). Don't copy the answer — each answer must be grounded in the new company's specifics — but confirm we're not about to contradict something we already told a different employer (e.g., different notice period, different salary story, different project emphasis).
- **When the user says "[Company] called me for an interview"**: open that company's section first and use the Interview prep notes as the starting point for prep.

## Do NOT

- Do not use subagents for form filling. They lose browser context and break the session.
- Do not guess field values. Ask the user if something is ambiguous.
- Do not retry the same failing action more than twice without changing approach.
- Do not assume the form saved successfully without verifying via snapshot.
- Do not skip the pre-flight questions. Missing info mid-form causes delays and errors.
- Do not apply to a role that already appears in `applied.md` unless the user explicitly asks to reapply.
