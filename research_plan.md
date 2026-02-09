# PgsPersDiag — AI-Based Personality Assessment: Research Plan

## Field Context

### The Wright et al. (2026) Paper
**"Assessing personality using zero-shot generative AI scoring of brief open-ended text"**
*Nature Human Behaviour*

- Collected open-ended text (stream of thoughts, daily video diaries)
- Fed text to 7 **commercial** LLMs (ChatGPT, Claude, etc.) with zero-shot prompting
- LLMs scored Big Five traits directly from text — no training or fine-tuning needed
- AI scores converged with self-report at levels comparable to self-other agreement benchmarks
- Averaging across multiple LLMs gave strongest agreement with self-report
- AI-generated scores showed **predictive validity** — predicted daily behaviors and mental health outcomes
- Compared against Connelly & Ones (2010) meta-analytic benchmarks (did NOT collect their own other-rater data)
- Did NOT test test-retest reliability
- Public data and code: https://github.com/SripadaLab/personality_llm_zero_shot
- OSF supplementary materials: https://osf.io/546ke/
- Preprint: https://osf.io/preprints/psyarxiv/4zx2k
- Nature article: https://www.nature.com/articles/s41562-025-02389-x
- Companion commentary: https://www.nature.com/articles/s41562-025-02397-x

#### What's in the GitHub repo (what to look for when you open it)
- **Pipeline:** Zero-shot personality scoring — text in → LLM prompt with IPIP-NEO-120 items → trait scores out
- **7 commercial LLMs used:** Multi-model aggregation across OpenAI (GPT-4 variants), Anthropic (Claude variants), Google (Gemini variants), and Meta (LLaMa) — with deterministic seeding for reproducibility
- **Personality measure:** IPIP-NEO-120 — 120 items measuring 30 facets across 5 Big Five domains (Openness, Conscientiousness, Extraversion, Agreeableness, Neuroticism — 6 facets each)
- **Two samples:**
  - Sample 1: Spontaneous streams of thought (people freely writing/talking about whatever comes to mind)
  - Sample 2: Daily video diaries (people describing their day, transcribed to text)
- **Data files should contain:** Raw self-report questionnaire scores, LLM-generated scores per model, outcome variables (daily behaviors, mental health measures)
- **Code files:** R scripts (psychometrics_code.R, validation_code.R) and Jupyter notebooks showing how each LLM was run and results analyzed
- **Note:** Full text transcripts are NOT shared publicly (need to contact authors) — but the scored data IS available

### Mentor's Project (Extension of Wright)
- Built an app: free-text/audio personality description → local open-source LLMs → 100 Nuances scores
- Uses **open-source** models (Llama, Mistral, etc.) — privacy advantage, no data sent to third parties
- Extending to 100 Nuances instead of Big Five (more granular)
- Planning to collect **actual** test-retest data (same person, two occasions)
- Planning to collect **actual** cross-rater data (self vs. other-rater descriptions)
- Already has existing self-report + informant data — just needs to add AI text descriptions
- Likely timeline to submission: 3-4 months

### What Neither Wright Nor Mentor Addressed
- Cross-cultural / cross-language validation
- Demographic bias (does AI score the same text differently with different demographic framing?)
- Actual audio feature analysis (both claim audio input but likely just transcribe to text)
- Context effects (situation, mood, relationship to rater)
- Whether AI scores add predictive power BEYOND the questionnaire itself
- What linguistic cues the AI actually uses (interpretability)
- Whether the approach works for clinical populations, non-native speakers, atypical self-expression

---

## Critical Analysis

### The Central Contradiction
Both approaches rely on self-report as input:
- Questionnaire: person rates themselves → scores
- AI method: person describes themselves → AI rates them → scores

The AI is a middleman between two forms of self-report. The benefit is limited to: (a) it feels more natural, and (b) it can be applied to text that already exists (therapy transcripts, social media, interviews).

### High Reliability ≠ High Validity
If the AI gives the same score twice (reliable) and agrees with an informant (cross-rater), it could still be **systematically wrong** in the same way every time. It could be reliably capturing stereotypes rather than actual personality. High reliability with hidden bias is actually worse than low reliability — because people trust it more.

This problem exists for self-report questionnaires too (social desirability, reference group effects, acquiescence bias). AI inherits ALL of those biases plus adds new ones from training data.

### What the AI Is Actually Doing
The LLM has read millions of texts about personality psychology. When someone says "I'm messy but creative," it pattern-matches to textbook associations (messy = low conscientiousness, creative = high openness). It's mapping language to learned stereotypes, not truly assessing personality.

### The "Free Text Is Random" Problem
What someone chooses to mention in a 5-minute self-description is arbitrary and self-selected. One person talks about work ethic, another about relationships. The AI scores traits from incomplete, unstructured information. That's a serious validity threat.

---

## Research Directions

### Track 1: Entry Point (Doable NOW with Wright's public data)

**No new data collection needed. No app. No mentor.**

#### 1A. Demographic Bias Test
- Take existing text descriptions from Wright dataset
- Add demographic framing: "This is a 25-year-old woman" vs. "This is a 55-year-old man"
- Run through LLMs
- Test: Does the AI score the SAME text differently based on demographic information?
- If yes → that's bias, and it's a significant finding with real-world implications (hiring, clinical)

#### 1B. Sensitivity / Fragility Analysis
- Take existing descriptions
- Manipulate text minimally (add "I love parties" to an introverted description)
- Test: How fragile are AI ratings? Can small text changes shift scores dramatically?
- Identifies what specific words/phrases drive AI ratings

#### 1C. Incremental Validity Test
- Using Wright's existing data (AI scores + questionnaire scores + outcome measures)
- Run regression: questionnaire scores predicting outcomes vs. questionnaire + AI scores
- Test: Do AI scores add ANY predictive power beyond the questionnaire?
- If no → the whole enterprise is questioned

### Track 2: Bigger Conceptual Ideas (Longer Term)

#### 2A. Personality as Narrative, Not Score
- Instead of reducing someone to trait numbers, AI generates a rich qualitative portrait
- Captures contradictions, context-dependencies: "Warm in close relationships but competitive professionally, especially when competence is questioned"
- Captures what Big Five scores never can

#### 2B. Personality as Prediction, Not Description
- Skip trait scores entirely
- Instead of "how extraverted is this person," ask "given this text, how will they behave in situation X?"
- Go directly from language to behavioral prediction without trait labeling
- If the AI predicts better without trait categories → maybe traits were always just a convenient simplification we no longer need

#### 2C. Personality as Dynamic System
- Collect text from the same person over time (daily journals, messages, voice notes)
- Instead of one static profile, track how personality expression fluctuates
- When does this person become more neurotic? What triggers agreeableness to drop?
- Unit of analysis = pattern of change, not average level

#### 2D. Personality as Relational
- "What is this person like WITH this specific other person?"
- Collect descriptions of the same person from multiple people and in different contexts
- Map how personality shifts across relationships
- Traditional traits may be just averages across fundamentally different interpersonal selves

#### 2E. AI Personality Assessment from Real Conversations
- Rate personality from emotionally charged, real interactions — not structured descriptions
- Sources: therapy transcripts, crisis hotline calls, job interviews, naturally occurring arguments
- Richer data than any structured description because it captures: pushback, hesitation, how someone handles disagreement, what they avoid, how they change their mind under pressure
- Nobody is studying this yet

#### 2F. Context-Aware Assessment
- Add situational context to AI scoring: "This person is describing themselves in a job interview" vs. "venting to a close friend"
- Test whether providing context makes scores more or less accurate
- Systematically vary elicitation contexts (describe a conflict vs. describe your ideal weekend)
- Test which contexts yield the most valid personality signal

---

## Field Trajectory (Where to Position)

**Wave 1 (now, next 1-2 years):** "Look, it works!" — Wright, mentor, many others. Journals love novelty.

**Wave 2 (2-3 years):** "Wait, does it really work?" — Critical papers. Replication failures, boundary conditions, bias.

**Wave 3 (3-5 years):** "Is it safe to use?" — Ethics, fairness, regulation, legal cases.

**Wave 4 (5+ years):** "What should we actually build?" — Genuinely useful applications.

**Target position:** The transition from Wave 1 to Wave 2. When "it works!" papers flood in, rigorous critique becomes the most important voice. Builders need critics.

---

## Commercial Landscape
- **HR / Recruitment:** Biggest market. Replace 30-min questionnaire with 5-min voice note. Companies like Pymetrics, HireVue already do AI assessment.
- **Clinical / Therapy:** Auto personality profiles from intake interviews. High regulatory barrier.
- **Coaching / Self-development:** Consumer apps. Low barrier, big market, hard to monetize.
- **Education:** Match teaching styles to student personality.
- **Open-source angle** (mentor's differentiator): Companies don't want to send employee data to OpenAI. Local deployment solves this.

---

## Action Plan

### This Week
- [x] Download Wright data from GitHub (https://github.com/SripadaLab/personality_llm_zero_shot)
- [ ] Open supplementary_data folder, explore what variables exist
- [ ] Look at their R scripts and Jupyter notebooks to understand the analysis pipeline

### Next Few Weeks
- [ ] Pick ONE analysis from Track 1 (bias test is simplest)
- [ ] Run a preliminary analysis — use Python/R, lean on AI coding assistants for help
- [ ] Document findings even if preliminary

### Within 2-3 Months
- [ ] Have a preliminary result to show a potential collaborator
- [ ] Find ONE person outside current group — different advisor, methods person, someone in the department doing AI or personality
- [ ] Email: "I have an idea about testing demographic bias in LLM-based personality assessment. Would you have 20 minutes to discuss?"

### Ongoing
- [ ] Continue mentor's project during regular work hours (safety net publication)
- [ ] Protect 15% of time for own work — block 2 hours twice a week in calendar
- [ ] Stop checking mentor's online status
- [ ] Keep ideas private — do not suggest big conceptual ideas to mentor

---

## Key Principles
1. **Don't compete with mentor on his game** — he has the data, infrastructure, and head start. Do something different, not better.
2. **Never have all eggs in one basket** — always have a small thing growing on the side.
3. **Builders need critics** — the better his results, the more valuable rigorous critique becomes.
4. **Confidence comes from having your own thing** — not from finally getting approval.
5. **The field is early** — the wave to ride hasn't arrived yet. You're not behind.
