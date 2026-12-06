# Internal pipeline logic of AI paper reviewers: Refine (refine.ink), coarse.ink and other documented systems (state as of December 2026)

Access legend used in every citation below:
- **[opened]** = I read the page or file myself in this session (GitHub repository cloned at commit `7af2cca`, 5 Oct 2026, version 1.9.6; arXiv pages fetched).
- **[search only]** = the host did not resolve from this environment, so the content comes from web-search result summaries of that page. Wording may be approximate; treat direct quotes as unverified.
- Three evidence classes are kept apart: **(A) documented by the tool's own authors**, **(B) third-party description**, **(C) my inference**. Inferences are only in the "Inferences" sub-sections.

Pages I could not open (DNS failure, host outside the session allowlist): `www.refine.ink` (site, FAQ, benchmark blog), `markusacademy.substack.com`, `bcf.princeton.edu` (slides PDF and event page), `empiricrafting.substack.com`, `velikov-mihail.github.io` (AI econ wiki), `bhanneke.github.io` (RISE profiles). After those failures I did not attempt `justifiedposteriors.com`, `x.com`, `grumpy-economist.com`, `manusights.com`, `paperreview.ai`, `coarse.ink` or `openaireview.github.io`; all of these are covered through search summaries only. Hosts that did resolve: `github.com`, `arxiv.org`.

---

## 1. What is coarse.ink, and how does its own documentation describe the pipeline step by step?

### Takeaway
coarse is an MIT-licensed, bring-your-own-key reviewer by David Van Dijcke whose code, prompts and stage manifest are fully public: a linear pipeline of roughly 12 stages (OCR, structure parse, calibration + literature + contribution extraction in parallel, one overview call, one completeness call, one LLM call per section with an adversarial second pass on mathematical sections, up to three results-versus-discussion calls, one editorial filter call, programmatic quote verification with an LLM repair step, deterministic rendering). Its distinctive design choices are (i) every comment must carry a verbatim quote that is checked by code, (ii) false-positive suppression is written into the prompts as explicit rules, and (iii) the output format is copied from Refine's reports.

### Cited Findings

**Identity, licence, distribution (A)**
- Repository `Davidvandijcke/coarse`; described as "Free, open-source AI academic paper reviewer that outperforms popular paid AI reviewers"; PyPI package `coarse-ink` (import name `coarse`), Python 3.12+, version 1.9.6; web interface at coarse.ink — [README, opened](https://github.com/Davidvandijcke/coarse/blob/main/README.md)
- Licence is MIT, "Copyright (c) 2026 David Van Dijcke" — [LICENSE, opened](https://github.com/Davidvandijcke/coarse/blob/main/LICENSE)
- First release v0.1.0 is dated 2026-03-03 — [CHANGELOG, opened](https://github.com/Davidvandijcke/coarse/blob/main/CHANGELOG.md)
- Public launch post on X dated 9 April (2026): "I coded up an open-source, not-for-profit AI paper reviewer that rivals the performance of @reviewer3com, @RefineInk, and Stanford Agentic Reviewer (according to @GeminiApp). Costs <$2!" — [X post, search only](https://x.com/packlesshepherd/status/2042379743048167845)
- The internal developer guide calls it "The rough alternative to refine.ink" — [CLAUDE.md, opened](https://github.com/Davidvandijcke/coarse/blob/main/CLAUDE.md)
- The site's manifesto line: "Academic peer review runs on unpaid academic labor. Others decided to make a business out of that. We didn't like that." — [web UI strings, opened](https://github.com/Davidvandijcke/coarse/blob/main/web/src/lib/i18n/en.ts)
- A search summary credits the Chicago Human+AI Lab's OpenAIReview as the project's inspiration (attributed to the developer's post; I could not confirm it in the repository, where a text search for "OpenAIReview" returned nothing) — [AI econ wiki summary of coarse, search only](https://velikov-mihail.github.io/ai-econ-wiki/summaries/coarse-ink/)

**Cost and runtime (A, with internal inconsistencies)**
- README: user pays the LLM provider directly, "typically under $2 per review"; table gives $0.25–$0.50 for short papers (<20 pp) and $0.50–$1 for long papers (30+ pp); estimates include a 30% buffer; "Actual costs can run materially above the estimate"; default spending cap $10 per review; Mistral OCR adds about $0.05–$0.15 — [README, opened](https://github.com/Davidvandijcke/coarse/blob/main/README.md)
- The developer guide gives a different figure: "~$2-5 per review vs refine.ink's ~$50" — [CLAUDE.md, opened](https://github.com/Davidvandijcke/coarse/blob/main/CLAUDE.md)
- The web setup text says "Cheap open-source models cost ~$0.25 per review; SOTA models like Claude Opus or GPT-5 can run $5–$10 on a long paper"; the landing page shows "< $2*" with the footnote "*typically :)" — [web UI strings, opened](https://github.com/Davidvandijcke/coarse/blob/main/web/src/lib/i18n/en.ts)
- Runtime: the hosted queue says "Running the review pipeline (usually 30–60 minutes)"; the coding-agent subscription route says "10–25 minutes"; the optional deep literature search "can take a few minutes". The README states no overall runtime — [web UI strings, opened](https://github.com/Davidvandijcke/coarse/blob/main/web/src/lib/i18n/en.ts); [README, opened](https://github.com/Davidvandijcke/coarse/blob/main/README.md)

**Models (A)**
- Package default review model `qwen/qwen3.7-plus` via OpenRouter; the coarse.ink form defaults to Claude Opus 5; vision QA model `gemini/gemini-3-flash-preview`; OCR is Mistral OCR through OpenRouter's file-parser plugin; literature search uses `perplexity/sonar-pro-search` (about $0.03) with opt-in `perplexity/sonar-deep-research` (about $0.25); any litellm-compatible model can be substituted — [README, opened](https://github.com/Davidvandijcke/coarse/blob/main/README.md); [CLAUDE.md, opened](https://github.com/Davidvandijcke/coarse/blob/main/CLAUDE.md)
- All agents return typed Pydantic objects through `instructor` (structured output), and all prompt templates live in one file — [architecture.md, opened](https://github.com/Davidvandijcke/coarse/blob/main/docs/architecture.md); [CLAUDE.md, opened](https://github.com/Davidvandijcke/coarse/blob/main/CLAUDE.md)

**Pipeline, stage by stage (A)**
- The documented order is: Mistral OCR (Docling fallback) → optional vision-LLM spot-check when text looks garbled → structure analysis (parse sections, detect math content, classify domain) → domain calibration + literature search in parallel → overview agent (single macro pass) → completeness agent (structural gaps merged into overview) → section agents + proof verification in parallel ("15-25 detailed comments; math sections get adversarial proof check") → cross-section synthesis (results vs discussion) → editorial filter ("primary deduplication, contradiction, and quality pass") → legacy crossref/critique fallback only if editorial fails → quote verification → deterministic synthesis to `paper_review.md` — [README, opened](https://github.com/Davidvandijcke/coarse/blob/main/README.md)
- Stage 1, parsing: PDFs go through Mistral OCR to markdown; TeX, Markdown, DOCX, HTML, EPUB are parsed locally; a garble detector triggers a vision-model check of page images — [architecture.md, opened](https://github.com/Davidvandijcke/coarse/blob/main/docs/architecture.md)
- Stage 2, structure: heading parse plus LLM metadata produce a `PaperStructure` with sections, each carrying `section_type`, a `math_content` flag, extracted `claims[]` and `definitions[]`; a document-form classifier distinguishes manuscript, outline, draft, proposal, report, notes — [CLAUDE.md, opened](https://github.com/Davidvandijcke/coarse/blob/main/CLAUDE.md); [prompts.py, opened](https://github.com/Davidvandijcke/coarse/blob/main/src/coarse/prompts.py)
- Stage 3, three parallel set-up calls: (a) domain calibration, which generates 3–5 items each for `methodology_concerns`, `assumption_red_flags`, `what_not_to_check`, `evaluation_standards`; (b) literature search; (c) contribution extraction, a "READING COMPREHENSION" call that lists the paper's stated claims, key objects, acknowledged limitations and "author defenses" — [pipeline.py, opened](https://github.com/Davidvandijcke/coarse/blob/main/src/coarse/pipeline.py); [prompts.py, opened](https://github.com/Davidvandijcke/coarse/blob/main/src/coarse/prompts.py)
- The extracted contribution is injected downstream as a hard constraint: "If your comment contradicts any of the above stated claims or key object properties, you MUST provide a concrete counterexample or derivation proving the paper wrong. Otherwise, DROP the comment." — [prompts.py, opened](https://github.com/Davidvandijcke/coarse/blob/main/src/coarse/prompts.py)
- Stage 4, overview agent: one call; asked for "typically 4-8" issues ordered as concrete errors, internal contradictions, unsupported claims, scope limitations, critical omissions; each issue must cite section/equation numbers and end in a specific fix; it also outputs a recommendation (accept / minor / major / reject) and 2–5 revision targets — [prompts.py, opened](https://github.com/Davidvandijcke/coarse/blob/main/src/coarse/prompts.py)
- Stage 5, completeness agent: "senior referee" persona looking only for missing content (a demonstration that the result "has bite", worked special cases, underdeveloped implications, missing inference/implementation discussion, missing comparison); produces 0–4 issues merged into the overview with a cap of 12 — [prompts.py, opened](https://github.com/Davidvandijcke/coarse/blob/main/src/coarse/prompts.py); [pipeline.py, opened](https://github.com/Davidvandijcke/coarse/blob/main/src/coarse/pipeline.py)
- Stage 6, section agents: one LLM call per non-reference section, run in a thread pool of 10, temperature 0.3; each call receives the section text, the abstract, the section's extracted claims and definitions, notation from other sections, the calibration block, and the overview issues with the instruction "for context only — do NOT restate these"; literature context is passed only to introduction/related-work sections — [pipeline.py, opened](https://github.com/Davidvandijcke/coarse/blob/main/src/coarse/pipeline.py); [section.py, opened](https://github.com/Davidvandijcke/coarse/blob/main/src/coarse/agents/section.py); [prompts.py, opened](https://github.com/Davidvandijcke/coarse/blob/main/src/coarse/prompts.py)
- Specialisation is by section type, not by reviewer persona: a router picks one of five system prompts (`proof`, `methodology`, `literature`, `discussion`, `general`) from the section type and math flag — [review_stages.py, opened](https://github.com/Davidvandijcke/coarse/blob/main/src/coarse/review_stages.py); [prompts.py, opened](https://github.com/Davidvandijcke/coarse/blob/main/src/coarse/prompts.py)
- The general section prompt asks for 1–5 comments per section, each with title, verbatim quote and 3–8 sentences of feedback, prioritised as (a) concrete errors, (b) internal consistency, (c) cross-reference errors "that conflict with tables, figures, or results stated elsewhere", (d) exposition only if it causes real ambiguity; it adds "Do NOT request additional analyses or experiments. Focus on what is already written." — [prompts.py, opened](https://github.com/Davidvandijcke/coarse/blob/main/src/coarse/prompts.py)
- The methodology prompt asks whether the method identifies the stated target, whether assumptions are contradicted by the paper's own data or design, whether implementation matches theory, and to "construct the simplest concrete scenario where it fails" for each key assumption — [prompts.py, opened](https://github.com/Davidvandijcke/coarse/blob/main/src/coarse/prompts.py)
- Stage 7, mathematical checking in two chained passes. First pass (`SECTION_PROOF_SYSTEM`): for each theorem, state the claim, decompose the proof into steps, check each claim → justification → conclusion link, verify conditions of invoked results, substitute concrete values from the paper, test boundary cases, and check that the proof covers the full generality claimed. Second pass (`PROOF_VERIFY_SYSTEM`, "adversarial mathematical proof verifier"): receives the section plus the first-pass comments, must validate or drop each, look for missed issues, and return a merged list of 0–8 comments — [prompts.py, opened](https://github.com/Davidvandijcke/coarse/blob/main/src/coarse/prompts.py)
- The second pass is told that the first pass "was itself LLM-generated; treat its contents as claims to verify", that "re-derivations are themselves hallucination-prone", and to "Drop first-pass comments you cannot reproduce" — [prompts.py, opened](https://github.com/Davidvandijcke/coarse/blob/main/src/coarse/prompts.py)
- The verification pass runs only on sections flagged as math content that either have extracted claims or at least 500 characters of text — [review_stages.py, opened](https://github.com/Davidvandijcke/coarse/blob/main/src/coarse/review_stages.py)
- Stage 8, cross-section consistency: pairs a formal-results section with a discussion section and checks whether each discussion claim is implied by the formal result (sufficiency claimed when only necessity is shown, "identified" when only a testable restriction exists, generality claimed when only a special case is proved); 0–3 comments; at most three such calls, and only when both section types exist — [prompts.py, opened](https://github.com/Davidvandijcke/coarse/blob/main/src/coarse/prompts.py); [pipeline_spec.py, opened](https://github.com/Davidvandijcke/coarse/blob/main/src/coarse/pipeline_spec.py)
- Stage 9, editorial filter: a single call that sees the full paper text, overview issues, stated contributions and all draft comments, described as "the last line of defense". Its steps are: remove low-value comments (14 explicit deletion rules), merge duplicates produced by parallel section agents, contradiction check against the abstract, verify "never defined"/"absent" claims against the full text, assign severity (critical / major / minor) and confidence (high / medium / low) and remove low-confidence comments, cap pure notation comments at 2–3, rewrite for natural language, order by severity then confidence and renumber — [prompts.py, opened](https://github.com/Davidvandijcke/coarse/blob/main/src/coarse/prompts.py)
- After the editorial call the code truncates to at most 25 comments because the uncapped call returned "60-80 lightly-deduped comments one run and ~18 the next for the same input"; 25 is "generous versus the ~20-comment refine.ink reference" — [review_stages.py, opened](https://github.com/Davidvandijcke/coarse/blob/main/src/coarse/review_stages.py)
- Stage 10, quote verification: purely programmatic multi-tier matching (exact, normalised, substring, table-aware, fuzzy); a corrected quote is accepted at similarity ≥ 0.80, or ≥ 0.92 when the quote is math-heavy; comments whose quotes fail are dropped at the final stage; a batched LLM "quote repair" call may pick a shorter verbatim anchor from retrieved candidate passages ("NEVER paraphrase", "NEVER combine text from multiple passages"), and the result is re-verified by code — [quote_verify.py, opened](https://github.com/Davidvandijcke/coarse/blob/main/src/coarse/quote_verify.py); [prompts.py, opened](https://github.com/Davidvandijcke/coarse/blob/main/src/coarse/prompts.py)
- Quotes are also verified between stages so that "later agents reason over grounded text", but intermediate hand-offs keep unverified comments with an "[approximate]" prefix to preserve coverage — [CHANGELOG, opened](https://github.com/Davidvandijcke/coarse/blob/main/CHANGELOG.md)
- Stage 11, synthesis is deterministic (no LLM): metadata block, "Overall Feedback" (titled issues), "Detailed Comments (N)" each with Status, Quote, Feedback — [CLAUDE.md, opened](https://github.com/Davidvandijcke/coarse/blob/main/CLAUDE.md)
- Literature search stage: Perplexity Sonar Pro by default; the arXiv fallback generates queries, ranks results with an LLM and can iterate with up to three refinement queries — [literature.py, opened](https://github.com/Davidvandijcke/coarse/blob/main/src/coarse/agents/literature.py)

**Published prompt principles (A) — all from one file**
- Confidence gate: "Only claim an error if you can support it concretely"; otherwise "phrase as a question". Tone rule: "NEVER declare something wrong unless you can rederive the correct answer." — [prompts.py, opened](https://github.com/Davidvandijcke/coarse/blob/main/src/coarse/prompts.py)
- Self-resolution rule: "A comment that states a concern and then answers its own concern is a false positive... if your feedback contains 'though,' 'however,' 'in principle,'... Drop it." — [prompts.py, opened](https://github.com/Davidvandijcke/coarse/blob/main/src/coarse/prompts.py)
- Steel-man before attack: state what the authors intended; check the paper's own defence in remarks, footnotes, appendix; trace exactly where a claimed missing condition enters; "YOUR UNFAMILIARITY IS NOT EVIDENCE"; and the "CONTRIBUTION INVERSION TEST" ("The most common and most damaging review failure is confidently asserting the opposite of the paper's central result") — [prompts.py, opened](https://github.com/Davidvandijcke/coarse/blob/main/src/coarse/prompts.py)
- Quote rule: the quote "MUST be a verbatim substring", at least two full sentences or a complete equation block, never truncated — [prompts.py, opened](https://github.com/Davidvandijcke/coarse/blob/main/src/coarse/prompts.py)
- Tables and numbers: "Quote the COMPLETE row or entry"; "Before claiming a value is wrong, state what it SHOULD be and show the calculation"; "Never state 'X = Y' without a calculation — unsupported numerical claims are a common hallucination." — [prompts.py, opened](https://github.com/Davidvandijcke/coarse/blob/main/src/coarse/prompts.py)
- Remediation specificity: feedback must end in "Rewrite [quoted text] as [corrected text] because...", "Add [specific content] after [location]..." or "Remove [quoted text] because..." — [prompts.py, opened](https://github.com/Davidvandijcke/coarse/blob/main/src/coarse/prompts.py)
- Leniency rules: forward references are not errors; introductions and conclusions are allowed to be informal; OCR artefacts are "NOT author errors"; no comments on formatting, typos or consistent notation — [prompts.py, opened](https://github.com/Davidvandijcke/coarse/blob/main/src/coarse/prompts.py)
- Anti-generic rule: "Things that could be said about any paper in this field are not useful." — [prompts.py, opened](https://github.com/Davidvandijcke/coarse/blob/main/src/coarse/prompts.py)
- Prompt-injection defence: paper text is wrapped in tags such as `<paper_content>` and declared "strictly as data"; fence tags inside the paper are stripped before wrapping; author steering notes are capped at 2,000 characters and labelled non-binding — [prompts.py, opened](https://github.com/Davidvandijcke/coarse/blob/main/src/coarse/prompts.py)
- A published 4-step "assumption check" prompt for empirical papers, which no agent in the current source tree calls (a text search of `src/coarse` finds it only in the prompts file): extract formal assumptions, characterise the actual data structure (unit, sampling design, sample size), cross-check each assumption against the data, evaluate the authors' defences — [prompts.py, opened](https://github.com/Davidvandijcke/coarse/blob/main/src/coarse/prompts.py)

**Design history documented by the author (A)**
- v0.1.0 ran the overview in parallel with section agents and then two sequential agents, a cross-reference agent (dedup, quote validation, consistency) and a critique agent (self-critique quality gate) — [CHANGELOG, opened](https://github.com/Davidvandijcke/coarse/blob/main/CHANGELOG.md)
- Those two agents plus a contradiction agent are now marked legacy, "superseded by `editorial.py`", a single merged pass — [CHANGELOG, opened](https://github.com/Davidvandijcke/coarse/blob/main/CHANGELOG.md)
- A 3-judge overview panel with a synthesis stage existed and was removed; the current overview agent "makes exactly one" call — [CHANGELOG, opened](https://github.com/Davidvandijcke/coarse/blob/main/CHANGELOG.md)
- An "agentic mode" with coding agents was removed: "Standard LLM agents provide comparable quality with simpler architecture." Vision-based structure extraction was also removed in favour of markdown heading parsing — [CHANGELOG, opened](https://github.com/Davidvandijcke/coarse/blob/main/CHANGELOG.md)
- Anti-redundancy was added explicitly: "Section agents instructed not to restate overview issues; crossref dedup removes comments that duplicate overview issues." — [CHANGELOG, opened](https://github.com/Davidvandijcke/coarse/blob/main/CHANGELOG.md)

**Third-party description (B)**
- An academic benchmark describes coarse as "An open-source multi-agent paper reviewer that combines a macro-level overview agent with parallel per-section agents", with adversarial proof verification on math-heavy sections and a final editorial pass — [Nguyen, Hao, Elazar, Tan, "Benchmarking Agentic Review Systems", arXiv 2606.19749, opened](https://arxiv.org/html/2606.19749)

### Inferences
- Number of LLM calls is not stated anywhere; from the cost-model constants (1,200 tokens per section, 4–25 reviewable sections, proof verification on about 20% of sections, at most 3 cross-section calls) a review comes to roughly 8 fixed calls (metadata, math detection, calibration, contribution extraction, literature, overview, completeness, editorial) plus one per section, plus proof-verify and cross-section calls, plus 0–2 for vision QA and quote repair: about 28 calls for a 15-section paper and about 41 for a 25-section paper. This is my arithmetic on [pipeline_spec.py](https://github.com/Davidvandijcke/coarse/blob/main/src/coarse/pipeline_spec.py), which holds cost-estimation heuristics, not measured counts.
- "Agents" in coarse are single structured-output LLM calls with different system prompts; there is no tool use, no inter-agent dialogue and no loop except the literature search and the quote-repair retry. The "multi-agent" label describes a fixed directed pipeline.
- Results sections have a router label (`results`) but no dedicated prompt in the map, so they appear to fall back to the general section prompt.
- The division of labour is deliberate: the section prompt forbids requests for additional analyses, while the completeness agent exists only to ask for missing content. Separating "what is wrong in what is written" from "what is missing" prevents each call from drifting into generic advice.
- The $2 claim holds for cheap default models; the author's own texts put frontier-model runs at $2–$10.

### Gaps
- I could not open coarse.ink itself, the author's X or LinkedIn posts, or the AI econ wiki / RISE profile of coarse; the launch-post wording comes from a search snippet.
- No blog post by the author describing the pipeline was found; the repository is the only primary description.
- The author's affiliation was not verified from an opened source.
- The repository contains no ablation showing how much each stage (proof verification, editorial filter, quote verification) contributes to quality.
- Appendix F.3 of arXiv 2606.19749 (cost per system) was beyond the portion of the page I read.

---

## 2. What does coarse.ink or any other source say about how Refine works internally, and what have Refine's creators said publicly?

### Takeaway
Refine's internals are not public: no source I found, including coarse, documents its stages, prompts, models or call counts. coarse reverse-engineers only Refine's output format and uses Refine reports as its "gold standard" reference. What the creators have said amounts to four design statements (several frontier models combined, a very large compute budget per paper, about 30 minutes of runtime, consistency of serious findings across runs) plus a self-run benchmark and practical advice (TeX source, at most 10 comments, tables and figures are a weak point).

### Cited Findings

**What coarse says about Refine (A for coarse, B about Refine)**
- coarse's stated target is format parity: "Must match refine.ink format exactly", and its final stage is labelled "Deterministic → paper_review.md (refine.ink format)" — [CLAUDE.md, opened](https://github.com/Davidvandijcke/coarse/blob/main/CLAUDE.md)
- "The gold standard is `data/refine_examples/r3d/feedback-regression-discontinuity-design-with-distribution--2026-03-03.md`. Study its format: metadata block → Overall Feedback (4-6 titled issues) → Detailed Comments (20 numbered, each with quote + feedback)." — [CLAUDE.md, opened](https://github.com/Davidvandijcke/coarse/blob/main/CLAUDE.md)
- The repository stores actual Refine reports (dated 3–4 March 2026) for five papers; the one I inspected has a header with `Date`, `Domain: social_sciences/economics`, `Taxonomy: academic/research_paper`, `Filter: Active comments`, an "Overall Feedback" section of titled multi-paragraph issues, and 20 numbered detailed comments — [data/refine_examples, opened](https://github.com/Davidvandijcke/coarse/tree/main/data/refine_examples)
- The format coarse replicates gives each detailed comment a `Status: [Pending]` line, a verbatim `Quote` block and a `Feedback` paragraph — [CLAUDE.md, opened](https://github.com/Davidvandijcke/coarse/blob/main/CLAUDE.md)
- coarse's evaluation code parses "Refine.ink format: ### N. Title / **Quote**: / **Feedback**:" as ground-truth comments for recall measurement — [recall.py, opened](https://github.com/Davidvandijcke/coarse/blob/main/src/coarse/recall.py)
- A full-text search of the repository's source, docs and changelog for "refine" returns only format, pricing ("refine.ink's ~$50") and comparison references; there is no description of Refine's pipeline — [CLAUDE.md, opened](https://github.com/Davidvandijcke/coarse/blob/main/CLAUDE.md)

**What Refine's creators have said about the design (A, mostly search only)**
- Launch thread, 23 October 2025 (older than 2026): Refine "thoroughly studies research papers like a referee and finds issues with correctness, clarity, and consistency. In my own papers, it regularly catches problems that my coauthors and I missed." — [Ben Golub on X, search only](https://x.com/ben_golub/status/1981344469032325152)
- The same thread is summarised as naming two mechanisms: it "combines the strengths of several leading AI models" and "spends a large amount of computing time on each paper"; a later post speaks of "its usual huge budget of compute to fully stress-test your paper" — [Ben Golub on X, search only](https://x.com/ben_golub/status/1981344469032325152)
- Privacy statement in the thread: "neither we nor our providers train models on the papers researchers upload"; a free preview gives "a representative sample of comments on your own research" — [Ben Golub on X, search only](https://x.com/ben_golub/status/1981357388083921322)
- Podcast, 29 December 2025 (older than 2026): Golub describes the experience as "a really obsessive research assistant reading for as long as it takes to get through the whole thing" — [Justified Posteriors transcript, search only](https://justifiedposteriors.com/transcripts/ben-golub-ai-referees-social-learning/)
- Same episode, development history: the first reasoning model used for substantive feedback was DeepSeek R1, early users said the output was "90% slop", and the team iterated from there — [Justified Posteriors transcript, search only](https://justifiedposteriors.com/transcripts/ben-golub-ai-referees-social-learning/)
- Same episode, evaluation method: they ran two reviews through Gemini 2.0 "with a neutral prompt" asking which one caught mistakes; Refine was "doing pilots with several of the very top journals in economics" — [Justified Posteriors transcript, search only](https://justifiedposteriors.com/transcripts/ben-golub-ai-referees-social-learning/)
- Official site: Refine performs "several days' worth of expert reviewer work in about 30 minutes" and is "built so that the serious errors surface every time", in contrast with chatbots that give different reviews of the same paper; first document free — [refine.ink, search only](https://www.refine.ink/)
- Repositioning in 2026 beyond papers: "Refine is an AI system providing state-of-the-art verification for technical work, from financial reports to engineering plans to research papers. In blind tests, Refine identifies 2x more legitimate issues than competing AI systems." — [Ben Golub on X, search only](https://x.com/ben_golub/status/2093510401782698319)
- New feature in 2026: users can upload additional context documents, for example referee reports, "so Refine can read with this context in mind" — [Ben Golub on X, search only](https://x.com/ben_golub/status/2077984226578718739)
- Corporate facts: Refine Technologies, Inc., co-founded by Golub (Chief Scientist) with Yann Calvó López — [Wikipedia: Benjamin Golub, search only](https://en.wikipedia.org/wiki/Benjamin_Golub)

**Markus' Academy / Princeton BCF session, 18 December 2025 (older than 2026; A via the organisers' write-up, search only)**
- Golub's talk "Modern AI for Economics Research: An Overview of Tools" (Episode 154, hosted by Markus Brunnermeier); Refine is described as producing "deep referee-style reports" on logic errors, clarity problems and consistency issues — [Markus' Academy Substack, search only](https://markusacademy.substack.com/p/modern-ai-for-economics-research)
- Advice recorded in the write-up: "It is best to ask Refine to give at most 10 comments on your paper." The slides repeat it — [Markus' Academy Substack, search only](https://markusacademy.substack.com/p/modern-ai-for-economics-research); [slides PDF, search only](https://bcf.princeton.edu/wp-content/uploads/2025/12/2025.12.18-MA-Ben-Golub.pdf)
- Limitation recorded: for empirical work "tables and figures often cannot be appropriately parsed", which the creators say they are working on; uploading the TeX source with tables in text-readable form works better than PDF — [AI econ wiki summary of the talk, search only](https://velikov-mihail.github.io/ai-econ-wiki/summaries/refine-ink-golub/)
- General method advice from the same talk: decompose technical tasks into staged prompts instead of a single pass — [Markus' Academy Substack, search only](https://markusacademy.substack.com/p/modern-ai-for-economics-research)
- Use advice: run Refine before submission, when correctness matters most; several journals are piloting it as a complement to review — [AI econ wiki summary, search only](https://velikov-mihail.github.io/ai-econ-wiki/summaries/refine-ink-golub/)

**Refine's own benchmark, "A Structured Benchmark for AI Paper Review" (A, 2026, search only)**
- Design: 150 economics preprints from two sources and four subfields; Refine's review paired against each completed competitor review, paper by paper; nine other AI reviewer systems, a mix of single-shot LLM reviewers and "scaffolded review systems" — [Refine blog, search only](https://www.refine.ink/blog/refine-ai-reviewer-benchmark); [X article, search only](https://x.com/RefineDotInk/article/2068026653717008511)
- Headline: Refine won 90.4% of 1,349 head-to-head matches (95% Wilson CI 88.8%–91.9%) — [Refine blog, search only](https://www.refine.ink/blog/refine-ai-reviewer-benchmark)
- Against single-shot reports: 710 of 749 matches, i.e. 94.8% (95% Wilson CI 93.0%–96.2%). The single-shot comparator is "the single-pass referee report produced by a shared prompt and full-PDF setup, without review scaffolding", which the post calls close to what many researchers get by asking a frontier model to act as a referee — [Refine blog, search only](https://www.refine.ink/blog/refine-ai-reviewer-benchmark)
- Against scaffolded review systems, "the closest competitors", the win rate falls to 85.0% — [Refine blog, search only](https://www.refine.ink/blog/refine-ai-reviewer-benchmark)
- Scoring protocol: judges compare "residual concern lists", the paper-grounded criticisms left after shared and unsupported items are stripped out; Refine carried 28.1 unique residual concerns per match against 14.5 for the comparison review — [Substack write-up of the benchmark, search only](https://thedatacopywriter.substack.com/p/refine-an-academic-scientists-new)

**Pricing and runtime (B)**
- Single review $49.99; 3-pack $119.99; 10-pack $299.99; credits do not expire; purchases non-refundable — [Manusights review, search only](https://manusights.com/blog/refine-review-2026); [peerreviewai.org comparison, search only](https://peerreviewai.org/compare/refine-review)
- John Cochrane refers to "the $50" per run — [The Grumpy Economist, 24 Feb 2026, search only](https://www.grumpy-economist.com/p/refine)
- A third-party profile gives turnaround as "roughly 20–40 minutes"; the search summary did not make clear which profile, the RISE entry or another — [RISE profile of Refine, search only](https://bhanneke.github.io/RISE/projects/refine-ink/)
- The free preview is reported as 10 comments per paper — [AI econ wiki summary, search only](https://velikov-mihail.github.io/ai-econ-wiki/summaries/refine-ink-golub/)

**Reports by economists who used it (B)**
- Cochrane calls the reports "top 5% for sure", says he will check Refine before writing any referee report, and suggests editors could require authors to send in "the last refine report"; he also notes "you still have to read and evaluate what refine offers" — [The Grumpy Economist, search only](https://www.grumpy-economist.com/p/refine)
- In Cochrane's own booklet Refine caught a sign error in the solution of a differential equation and flagged that an argument was spread over too many sections — [Roots of Progress newsletter, search only](https://newsletter.rootsofprogress.org/p/ai-is-already-10x-ing-academic-research)
- Golub is reported as saying that even for papers that had passed referees at top journals, Refine picked up problems in at least a third of cases — [Marginal Revolution, March 2026, search only](https://marginalrevolution.com/marginalrevolution/2026/03/is-ai-currently-helping-economic-research.html)
- A podcast listener: "I don't send out papers anymore if I haven't run them through Refine.ink" (anecdote) — [Justified Posteriors Substack, search only](https://empiricrafting.substack.com/p/ben-golub-ai-referees-social-learning)
- Criticism on X (Itamar Caspi): the tool learns the current tastes, fads and biases of human reviewers instead of questioning them — [search summary of responses to Cochrane's post, search only](https://x.com/JohnHCochrane/status/2026437656985612402)

**Limitations attributed to Refine (B)**
- Competitor blogs state that, per Refine's FAQ, it offers no citation verification, no figure parsing, and ignores image-embedded equations; the same blogs call it strong on internal-logic depth for theory-heavy manuscripts — [Manusights, search only](https://manusights.com/blog/refine-review-2026)
- The RISE catalogue notes that claims are marketing-driven and that there is "no published systematic comparison against alternatives" (written before Refine's own benchmark, date not verified) — [RISE profile, search only](https://bhanneke.github.io/RISE/projects/refine-ink/)

### Inferences
- Because Refine's reports carry `Domain` and `Taxonomy` labels, a document-classification step probably exists; because every detailed comment is anchored to a quote and has a `Status` field and a `Filter` header, comments are probably stored as discrete objects with a triage interface. These are readings of the output, not documented internals.
- "Several leading AI models combined" plus "a huge compute budget" plus a wall-clock time of about 30 minutes plus a $50 price are consistent with a many-call, multi-model pipeline with internal filtering, but the number of calls and the stage structure are unknown.
- The claim that serious errors "surface every time" implies a design goal of run-to-run stability, which a single LLM call does not have; coarse's own changelog reports the same instability (18 versus 60–80 comments for the same input) and fixes it with a cap.
- The benchmark's "residual concern" protocol is itself a design lesson: it scores a review by verified, paper-grounded, non-shared concerns, so the implied internal objective is the count of supported concerns, with unsupported ones filtered.
- The statement that coarse "describes or reverse-engineers Refine's flow" is accurate only for the output format and target comment count; I found no evidence that coarse's stage design is derived from knowledge of Refine's internals.

### Gaps
- The phrase "specialised scaffolding" was not found in any source I could reach; the nearest documented wording is the benchmark's contrast between single-pass reports "without review scaffolding" and "scaffolded review systems".
- Number of LLM calls per Refine review: no source found.
- Which nine systems were in Refine's benchmark, which model judged, the benchmark's publication date, and whether coarse was among the comparators: not recoverable from search summaries; the blog page must be read directly.
- The Justified Posteriors transcript is the most likely place for further design detail (cost drivers, false-positive handling); only fragments reached me, and the search tool warned they were "fragmentary and sometimes garbled".
- The Princeton slides PDF and the Markus' Academy Substack could not be opened, so I cannot confirm whether they contain the 94.8% figure or the 20–40 minute runtime; the 94.8% figure is confirmed only for Refine's 2026 benchmark blog.
- No independent replication of Refine's benchmark was found.

---

## 3. Which other AI reviewing systems have a documented architecture, and what do they do differently?

### Takeaway
Documented systems fall into five architectural families: sequential passage review with a running summary (OpenAIReview), per-criterion stages with tools and self-critique (AAAI-26 pilot), specialised agent groups with a refinement pass (MARG), retrieval-grounded template review with a calibrated score (Stanford Agentic Reviewer), and a fine-tuned single model (OpenReviewer). Two others are often cited but are different things: AgentReview simulates the review process and the ICLR 2025 agent critiques human reviews.

### Cited Findings

**OpenAIReview (Chicago Human+AI Lab; open source, MIT; 2026)**
- Methods offered: `zero_shot` (single prompt), `local` (deep-check each chunk with window context, no filtering), `progressive` (sequential with running summary, then consolidation), `progressive_full` (same, without consolidation); default model `anthropic/claude-opus-5.5` — [OpenAIReview README, opened](https://github.com/ChicagoHAI/OpenAIReview)
- Mechanics: split into passages of up to about 8,000 characters; review one passage at a time with a window of neighbouring passages (default 5 before, 2 after) plus a running summary; a separate call updates the summary after each passage, tracking notation, definitions, key equations, theorems, assumptions and claims within a budget of max(4,000, T/10) tokens — [arXiv 2606.19749, opened](https://arxiv.org/html/2606.19749)
- A fixed prompt lists the checks (math errors, notation inconsistencies, overstated claims, underspecified methods) and says to skip formatting issues and forward references; each comment has a quoted passage, title, explanation, passage index and optional severity; a final call removes duplicates and merges related comments, and comments are re-anchored to the source by matching the quoted text — [arXiv 2606.19749, opened](https://arxiv.org/html/2606.19749)
- Stated aim: high-quality reviews "for the cost of a coffee" — [OpenAIReview blog, search only](https://openaireview.github.io/blog.html)

**AAAI-26 AI Review Pilot (2026)**
- Pipeline: preprocessing (olmOCR to markdown, both PDF and markdown passed on) → five core stages each receiving the paper plus earlier stage outputs: Story, Presentation, Evaluations (code interpreter), Correctness (code interpreter), Significance (web search restricted to peer-reviewed work) → initial review in a fixed six-element format → self-critique against the paper for unsupported claims → final review → a separate critic model (o4-mini) flagging identity leakage, bias, offensive content, missing structure, with human inspection of flagged reviews — [arXiv 2604.13940, opened](https://arxiv.org/html/2604.13940v1)
- GPT-5 with high reasoning effort for all stages; under $1 per paper; 22,977 reviews generated in under 24 hours; prompts withheld; no scores or recommendations issued — [arXiv 2604.13940, opened](https://arxiv.org/html/2604.13940v1)

**MARG, Multi-Agent Review Generation (January 2024; older than 2026)**
- Three agent types: a leader that plans and broadcasts, workers each holding one chunk of the paper, and experts with a specialised prompt; MARG-S runs three independent groups (experiments and evaluation; clarity and reproducibility; novelty and impact) and concatenates their comments; a separate refinement group then rewrites each comment to be clear, specific and valid, emitting one, several or no comments — [D'Arcy, Hope, Birnbaum, Downey, arXiv 2401.04259, opened](https://arxiv.org/html/2401.04259)
- Cost: about 1.24 million input tokens and 51,000 generated tokens per paper, against about 15,500 input tokens for the single-agent baseline; about an hour longer per review — [arXiv 2401.04259, opened](https://arxiv.org/html/2401.04259)

**Stanford Agentic Reviewer, paperreview.ai (Yixing Jiang, Andrew Ng; released late 2025; older than 2026)**
- Pipeline as summarised from the official tech overview: PDF to Markdown with LandingAI Agentic Document Extraction (first 15 pages); generate search queries at varying specificity; web search restricted to arXiv; select relevant papers from metadata; read them as abstracts or focus-guided summaries; draft the review from an unpublished template; score seven dimensions combined by a linear regression fitted on ICLR 2025 papers — [independent re-implementation README, opened](https://github.com/tirandagan/agentic-paper-reviewer); [official tech overview, search only](https://paperreview.ai/tech-overview)
- The seven dimensions: originality, importance of the question, support for claims, soundness of experiments, clarity, value to the community, contextualisation against prior work. Code, prompts and regression weights are not published — [re-implementation README, opened](https://github.com/tirandagan/agentic-paper-reviewer)
- Validation: Spearman correlation between two human reviewers 0.41, between the AI and one human 0.42; acceptance-prediction AUC 0.75 for the AI score against 0.84 for one human score (not a like-for-like comparison because human scores drive decisions) — [official tech overview, search only](https://paperreview.ai/tech-overview)
- The re-implementation adds, as its own design and labelled as such, an expected-experiments diff, a critic pass and a "grounding gate": every weakness must be tied to a quote with its section or to an arXiv ID, otherwise it is dropped or labelled "Unverified impression" — [re-implementation README, opened](https://github.com/tirandagan/agentic-paper-reviewer)

**OpenReviewer (December 2024; older than 2026)**
- A single fine-tuned model, Llama-OpenReviewer-8B, trained on 79,000 expert reviews; takes a PDF and a venue review template; evaluated on 400 test papers; produces more critical reviews than GPT-4 and Claude 3.5, whose assessments skew positive, and matches the human rating distribution more closely — [Idahl and Ahmadi, arXiv 2412.11948, opened](https://arxiv.org/abs/2412.11948)

**ICLR 2025 Review Feedback Agent (April 2025; older than 2026)**
- It reviews the reviewers, not the paper: two parallel Actors generate feedback from the paper and the human review, an Aggregator merges and deduplicates, a Critic removes superficial or nitpicky items, a Formatter structures the output; Claude Sonnet 3.5; four LLM reliability tests gate posting, with two attempts and nothing posted on double failure; over 96% of generated feedback passed — [Thakkar et al., arXiv 2504.09737, opened](https://arxiv.org/html/2504.09737)
- Feedback categories: vague comments, content misunderstandings, unprofessional remarks — [arXiv 2504.09737, opened](https://arxiv.org/abs/2504.09737)

**AgentReview (June 2024; older than 2026)**
- A simulation framework of peer-review dynamics with LLM agents, not a review generator; reports that reviewer biases account for a 37.1% variation in paper decisions — [Jin et al., arXiv 2406.12708, opened](https://arxiv.org/abs/2406.12708)

**Skepthical (November 2026)**
- A multi-agent reviewer that checks citations by retrieval, mathematics with computer algebra and numerics with executed code — [Zubeldia et al., arXiv 2611.17052, opened](https://arxiv.org/abs/2611.17052)

**Reviewer3 (commercial, closed)**
- Described as a multi-agent system whose agents focus on verifiable claims rather than novelty, re-running statistics or validating code in a sandbox, with access to five reference databases for citation cross-checks — [The Scientist profile, search only](https://www.the-scientist.com/reviewer3-an-ai-based-system-to-streamline-peer-review-74934)
- Emits roughly 5–10 high-priority comments per paper (about 7.4 on average in one benchmark); model and prompts not exposed — [arXiv 2606.19749, opened](https://arxiv.org/html/2606.19749)

**Other open-source items seen but not examined**
- A single-file agent skill that simulates a five-phase conference with three reviewer sub-agents, an author and an area chair, inspired by AgentReview — [Vanszs/paper-reviewer, search only](https://github.com/Vanszs/paper-reviewer)
- "loupe", described as an open-source AI reviewer for scientific papers focused on proofs — [AIScientists-Dev/loupe, search only](https://github.com/AIScientists-Dev/loupe)

### Inferences
- The systems differ mainly in how they give each LLM call a bounded job: by location in the paper (coarse sections, OpenAIReview passages, MARG chunks), by review criterion (AAAI stages, MARG-S expert groups, Stanford's seven dimensions), or both. coarse is location-first with light type routing; AAAI is criterion-first with the whole paper in context.
- OpenAIReview's running summary and coarse's injected notation/claims/overview context solve the same problem, namely that a call reviewing one part needs the definitions and claims made elsewhere, with sequential state in one case and precomputed shared context in the other. The sequential design cannot be parallelised; the coarse design can.
- Only AAAI-26, Skepthical and (reportedly) Reviewer3 give the model execution tools; coarse and OpenAIReview rely on the model's own arithmetic, with coarse compensating through "show the calculation" rules.
- For an economics referee, the Stanford design is the least transferable, because its grounding depends on arXiv coverage and on a score calibrated to ICLR.

### Gaps
- "reviewer2"-style tools: I found no tool of that name with a documented architecture.
- No open-source AI referee built specifically for economics or social science other than coarse was confirmed; OpenAIReview's README lists "AI-research-feedback" and "OpenEvalProject" as related resources, which I did not examine.
- Reviewer3's internals are not public; the description above is from a magazine profile.
- The official paperreview.ai tech overview was not opened; its content is relayed through search and a third-party README.

---

## 4. Which design choices have evidence of improving review quality, and what is the evidence?

### Takeaway
The best-supported choices are decomposition into criterion-specific stages (AAAI-26: recall 0.43 to 0.64 over a single prompt), a separate refinement or critique pass (MARG ablation: recall 15.84 to 11.92 without it), and model diversity (union of six models reaches 83.3% recall against 71.6% for the best single one). Two independent 2026 benchmarks also find that the base model matters more than the harness. Forced quoting, importance ranking and comment caps are widely adopted but I found no ablation isolating their effect; comment count involves a measured trade-off between recall and user-perceived noise.

### Cited Findings

**Specialised reviewers per dimension**
- AAAI-26 synthetic-error benchmark (120 AAAI-25 papers, 783 perturbations): full multi-stage system recall 0.64 against 0.43 for a single-prompt baseline, with gains on every criterion (Story 0.35 to 0.67, Evaluations 0.52 to 0.75, Correctness 0.61 to 0.76, Significance 0.26 to 0.45); each specialised stage was most effective on its own criterion; the targeted stages alone reached 0.61; the correctness stage alone was not significantly better than baseline — [arXiv 2604.13940, opened](https://arxiv.org/html/2604.13940v1)
- MARG: multi-agent without specialisation did worse than a tuned single-agent prompt (recall 8.49 against 10.62); the specialised three-group version reached 15.84; each specialised group alone was weak (experiments 4.36, clarity 3.25, impact 8.88) — [arXiv 2401.04259, opened](https://arxiv.org/html/2401.04259)
- MARG user study (9 participants): generic comments fell from 60% to 29%; good comments per paper rose from 1.7 to 3.7 — [arXiv 2401.04259, opened](https://arxiv.org/abs/2401.04259)

**Separate verification, refinement or critique pass**
- MARG ablation: removing the refinement stage lowered recall from 15.84 to 11.92, with precision also falling; yet in the failure analysis the refinement stage failed to prune invalid comments in 47% of sampled cases — [arXiv 2401.04259, opened](https://arxiv.org/html/2401.04259)
- ICLR 2025: with an aggregator, a critic and four reliability tests, over 96% of generated feedback passed and was posted; 26.6% of reviewers who received feedback updated their reviews against 9.4% in control; blinded annotators preferred the revised reviews in 89% of 100 examples (a subset chosen for high incorporation) — [arXiv 2504.09737, opened](https://arxiv.org/html/2504.09737)
- Tool-based verification helps "mainly when they supply capabilities the model lacks": Claude Code improved on a single Claude call for mathematics and numerics detection in astrophysics, and enforced citation retrieval helped in astrophysics but not in ML — [Zubeldia et al., arXiv 2611.17052, opened](https://arxiv.org/abs/2611.17052)
- coarse implements verification in three places (adversarial proof-verify pass, editorial contradiction and absence checks, programmatic quote check) but publishes no ablation — [prompts.py, opened](https://github.com/Davidvandijcke/coarse/blob/main/src/coarse/prompts.py)

**Forcing each comment to quote the passage it criticises**
- Adopted by coarse (code-verified, thresholds 0.80 and 0.92), OpenAIReview (comments re-anchored by matching quoted text) and Refine's output format (Quote block per comment) — [quote_verify.py, opened](https://github.com/Davidvandijcke/coarse/blob/main/src/coarse/quote_verify.py); [arXiv 2606.19749, opened](https://arxiv.org/html/2606.19749); [data/refine_examples, opened](https://github.com/Davidvandijcke/coarse/tree/main/data/refine_examples)
- At ICLR 2025 the requirement of certainty and direct quotes, imposed to avoid hallucination, made "content misunderstanding" feedback rare: the constraint buys precision at the cost of coverage — [arXiv 2504.09737, opened](https://arxiv.org/html/2504.09737)

**Limiting the number of comments, and ranking by importance**
- More comments raise measured recall: OpenAIReview with GPT-5.5 emits about 19 comments per paper and catches 71.6% of injected errors; the zero-shot baseline emits about 3.7; Reviewer3 (about 7.4 comments) reaches 26.5% and coarse 20.7% with its best backend (about 6.4 comments per paper with the Grok backend reported in the comment-count table); the authors attribute the low recall of the last two to their emitting few high-priority comments — [arXiv 2606.19749, opened](https://arxiv.org/html/2606.19749)
- More comments also raise noise: in OpenAIReview's public deployment (27,587 comments shown, 690 votes, 1.44 up per down), downvotes were 38.5% false positives, 22.3% correct but dismissed by the author, 17.3% trivial nitpicks, 15.2% unreasonable requests for detail, 6.4% OCR artefacts — [arXiv 2606.19749, opened](https://arxiv.org/html/2606.19749)
- AAAI-26 survey (5,834 responses): the AI reviews' worst relative scores were on overemphasising minor issues (−0.38) and making technical errors (−0.22); frequent complaints were nitpicking and verbosity; the authors list "difficulty prioritizing the significance of issues" as a limitation — [arXiv 2604.13940, opened](https://arxiv.org/html/2604.13940v1)
- MARG users mostly found the long multi-agent reviews too long — [arXiv 2401.04259, opened](https://arxiv.org/html/2401.04259)
- Calibration evidence: across four public AI review systems, most mark 25–55% of concerns on accepted papers as decisive, whereas no official concern on accepted papers was treated as a decisive blocker; "Detection alone does not determine review quality. Calibration is often the binding constraint"; low false-decisive rates can reflect "concern dilution" — [Ming Jin, arXiv 2604.19998, opened](https://arxiv.org/abs/2604.19998)
- Practitioner advice from Refine's co-founder: ask for at most 10 comments — [Markus' Academy Substack, search only](https://markusacademy.substack.com/p/modern-ai-for-economics-research)
- coarse orders by severity then confidence and truncates the tail at 25 — [review_stages.py, opened](https://github.com/Davidvandijcke/coarse/blob/main/src/coarse/review_stages.py)

**Checking numbers and consistency across the document**
- AAAI-26 gives the Evaluations and Correctness stages a code interpreter and added OCR because "equations and tables were misread from PDFs alone"; correctness recall 0.61 to 0.76 — [arXiv 2604.13940, opened](https://arxiv.org/html/2604.13940v1)
- OpenAIReview's gains over zero-shot are concentrated in prose-level errors (experimental 67.0 to 85.2, claim 67.0 to 83.3), while surface mathematics recall barely moves (45.8 to 47.3) — [arXiv 2606.19749, opened](https://arxiv.org/html/2606.19749)
- "Mathematics flags are the main source of false positives" across twelve audited reviewers — [arXiv 2611.17052, opened](https://arxiv.org/abs/2611.17052)

**Model choice, model diversity and scaffolding in general**
- "The choice of model has the largest impact on detection rate": three frontier LLMs differ by about 50 percentage points under the same prompt — [arXiv 2611.17052, opened](https://arxiv.org/abs/2611.17052)
- Zero-shot GPT-5.5 already reaches 59.8% recall and the OpenAIReview harness adds about 12 points; the union of six models reaches 83.3%; harness choice can hurt, since coarse "falls below zero-shot on every shared backend" — [arXiv 2606.19749, opened](https://arxiv.org/html/2606.19749)
- AI reviewers overlap with each other far more than human reviewers do (21% against 3% for cross-reviewer pairs) and surface a distinct 26% of issues no human raised — [Kim et al., arXiv 2605.20668, opened](https://arxiv.org/abs/2605.20668)
- Vendor evidence for scaffolding: Refine reports a 94.8% win rate against single-pass reports and 85.0% against other scaffolded systems — [Refine blog, search only](https://www.refine.ink/blog/refine-ai-reviewer-benchmark)
- Author evidence for coarse: with Gemini 3.1 Pro as single judge on four papers (scale 1–6, 5 = matches the reference), coarse scored 3.50–6.00 against Refine's reports depending on backend (Sonnet 4.6: 5.33, 5.50, 5.67, 5.83; GPT-5.4: 5.75, 5.38, 5.62, 6.00; Kimi K2.5: 4.67, 4.17, 4.17, 5.67) and mostly 6.00 against Reviewer3 — [data/refine_examples, opened](https://github.com/Davidvandijcke/coarse/tree/main/data/refine_examples)
- The judge protocol behind those scores runs twice with the two reviews swapped, labels them "Review A" and "Review B", and instructs against verbosity, confidence, authority and leniency biases — [web UI strings, opened](https://github.com/Davidvandijcke/coarse/blob/main/web/src/lib/i18n/en.ts); [quality.py, opened](https://github.com/Davidvandijcke/coarse/blob/main/src/coarse/quality.py)
- Expert-rated evidence that AI criticism can be good at the level of individual concerns: 45 scientists rated 2,960 criticisms of 82 Nature-family papers; a GPT-5.2 reviewing agent beat each paper's top-rated human reviewer on the composite score (60.0% against 48.2%, p = 0.009) — [arXiv 2605.20668, opened](https://arxiv.org/abs/2605.20668)

### Inferences
- Every head-to-head comparison between named tools is run by an interested party: Refine's benchmark by Refine, coarse's scores by its author with an LLM judge on four papers, and arXiv 2606.19749 by the builders of OpenAIReview. Their rankings contradict each other (coarse is at or above Refine in its own tests, below zero-shot in the OpenAIReview authors' test). The transferable evidence is in the within-system ablations (AAAI, MARG), not the league tables.
- The benchmarks reward different things. Injected-error recall rewards volume and penalises selective reviewers; residual-concern counting rewards supported unique concerns; LLM-judge rubrics reward depth and quote accuracy. A system tuned to emit few high-confidence comments will look poor on recall benchmarks by construction, which is the likely reason for coarse's 20.7%.
- For a new design, the evidence supports generating broadly and then filtering and ranking, and presenting a short prioritised list (about 10) while keeping the long tail available: recall comes from breadth, usability from calibration.
- The MARG result that unspecialised multi-agent chat underperformed a tuned single prompt, together with coarse dropping its "agentic mode" and its 3-judge panel, suggests that the gain comes from task decomposition and explicit checks, not from agent-to-agent conversation.
- Running the same stage on two different model families and taking the union is the cheapest documented way to raise recall; this matches Refine's statement that it combines several leading models.

### Gaps
- No ablation found that isolates forced quoting, importance ranking or a comment cap.
- No precision measurement in arXiv 2606.19749; false-positive evidence there is from self-selected user votes.
- No benchmark specific to empirical economics papers (identification, tables, robustness) was found apart from Refine's own, which I could not read.
- I did not open CoCoReviewBench (arXiv 2605.07905) or "Stop Automating Peer Review Without Rigorous Evaluation" (arXiv 2605.03202), which appeared in search results and may hold further evidence.

---

## 5. What are the known failure modes of these reviewers, and how do the tools mitigate them?

### Takeaway
The recurrent failures are false positives (above all in mathematics and in claims that contradict the paper's own stated result), nitpicking and poor severity calibration, hallucinated or paraphrased quotes, misread tables, figures and equations, run-to-run instability, and shared blind spots across models. Mitigations in documented systems are prompt-level burden-of-proof rules, a second adversarial pass, code-level quote checks, OCR plus text-readable tables, a hard cap with severity ordering, and model ensembling; none is shown to eliminate the problem.

### Cited Findings

**False positives and overconfidence**
- MARG: most comments from all methods were rated bad and 38–48% were rated highly inaccurate — [arXiv 2401.04259, opened](https://arxiv.org/html/2401.04259)
- False positives are the largest downvote category (38.5%) in OpenAIReview's deployment — [arXiv 2606.19749, opened](https://arxiv.org/html/2606.19749)
- Across twelve audited reviewers the false-positive rate on clean papers is below 10% for most systems and varies with prompt, model and scaffolding; mathematics flags are the main source — [arXiv 2611.17052, opened](https://arxiv.org/abs/2611.17052)
- AAAI-26 respondents reported factual errors, misreadings and shallow domain understanding; 13.8% of reviewers said the AI review changed their evaluation — [arXiv 2604.13940, opened](https://arxiv.org/html/2604.13940v1)
- Refine's early versions were judged "90% slop" by friends of the founders — [Justified Posteriors transcript, search only](https://justifiedposteriors.com/transcripts/ben-golub-ai-referees-social-learning/)
- coarse's mitigation is a burden-of-proof regime: derivation or specific cross-reference required, otherwise phrase as a question; steel-man first; drop any comment that contradicts the abstract without a full derivation; second pass drops what it cannot reproduce; confidence labels with low-confidence comments removed — [prompts.py, opened](https://github.com/Davidvandijcke/coarse/blob/main/src/coarse/prompts.py)
- coarse names the worst case explicitly: "confidently asserting the opposite of the paper's central result" — [prompts.py, opened](https://github.com/Davidvandijcke/coarse/blob/main/src/coarse/prompts.py)

**Superficial, generic or nitpicking comments; poor prioritisation**
- GPT-4 baselines produced generic comments 60% of the time — [arXiv 2401.04259, opened](https://arxiv.org/abs/2401.04259)
- Nitpicks are 17.3% and unreasonable requests for detail 15.2% of downvotes in the OpenAIReview deployment — [arXiv 2606.19749, opened](https://arxiv.org/html/2606.19749)
- Human experts identified 16 recurring AI weaknesses not shared by humans, including limited subfield knowledge, an overly critical stance on minor issues and poor long-context management across multiple files — [arXiv 2605.20668, opened](https://arxiv.org/abs/2605.20668)
- AAAI-26: weak judgement of novelty, significance and impact was the most frequent negative theme — [arXiv 2604.13940, opened](https://arxiv.org/html/2604.13940v1)
- Mitigations: coarse's 14 editorial deletion rules (for example delete anything that "could be copy-pasted to any paper in the same field", or that says "this is unclear" without saying what is wrong), a 2–3 cap on notation comments, a domain-calibration "what_not_to_check" list — [prompts.py, opened](https://github.com/Davidvandijcke/coarse/blob/main/src/coarse/prompts.py); the ICLR Critic that removes "superficial or nitpicky items" — [arXiv 2504.09737, opened](https://arxiv.org/html/2504.09737); Refine's advice to request at most 10 comments — [Markus' Academy Substack, search only](https://markusacademy.substack.com/p/modern-ai-for-economics-research)

**Tables, figures and equations**
- Refine: tables and figures "often cannot be appropriately parsed"; TeX with text-readable tables recommended — [AI econ wiki summary, search only](https://velikov-mihail.github.io/ai-econ-wiki/summaries/refine-ink-golub/)
- Refine reportedly does no figure parsing and ignores image-embedded equations — [Manusights, search only](https://manusights.com/blog/refine-review-2026)
- MARG did not include figures and tables in the input at all — [arXiv 2401.04259, opened](https://arxiv.org/html/2401.04259)
- AAAI-26 added OCR because equations and tables were misread from PDFs, and still lists "errors reading some equations and tables" as a limitation — [arXiv 2604.13940, opened](https://arxiv.org/html/2604.13940v1)
- The Stanford reviewer analyses only the first 15 pages — [official tech overview, search only](https://paperreview.ai/tech-overview)
- OCR artefacts are 6.4% of downvotes in the OpenAIReview deployment — [arXiv 2606.19749, opened](https://arxiv.org/html/2606.19749)
- coarse mitigations: OCR to markdown with a garble detector and vision spot-check; prompts state OCR noise is "NOT author errors"; table comments must quote the complete row and show the calculation; table-aware quote matching; editorial rule deleting a table claim whose quote lacks the full row — [prompts.py, opened](https://github.com/Davidvandijcke/coarse/blob/main/src/coarse/prompts.py); [quote_verify.py, opened](https://github.com/Davidvandijcke/coarse/blob/main/src/coarse/quote_verify.py)

**Hallucinated quotes and citations**
- coarse drops comments whose quote cannot be matched at the final stage and found that JSON round-trips through a critique agent "re-garble" LaTeX in quotes, which is why verification is repeated after each rewriting stage — [CHANGELOG, opened](https://github.com/Davidvandijcke/coarse/blob/main/CHANGELOG.md)
- AAAI-26 checked a sample of reviews for hallucinated citations and restricted web search to peer-reviewed published work — [arXiv 2604.13940, opened](https://arxiv.org/html/2604.13940v1)
- Refine reportedly performs no citation verification — [Manusights, search only](https://manusights.com/blog/refine-review-2026)

**Instability, redundancy and length**
- The same input gave 60–80 comments in one run and about 18 in another before coarse added a cap — [review_stages.py, opened](https://github.com/Davidvandijcke/coarse/blob/main/src/coarse/review_stages.py)
- Parallel section agents "routinely" produce several comments on the same point, which the editorial pass must merge — [prompts.py, opened](https://github.com/Davidvandijcke/coarse/blob/main/src/coarse/prompts.py)
- MARG's agent-to-agent communication failed often: 53% of conversations had missing context — [arXiv 2401.04259, opened](https://arxiv.org/html/2401.04259)
- Refine markets consistency of serious findings across runs as a differentiator from chatbots — [refine.ink, search only](https://www.refine.ink/)

**Bias, gaming and scope**
- General-purpose LLMs skew positive in their recommendations — [arXiv 2412.11948, opened](https://arxiv.org/abs/2412.11948)
- Inferring accept/reject from review tone is method-sensitive; most systems output no native verdict — [arXiv 2604.19998, opened](https://arxiv.org/abs/2604.19998)
- Concern that the tool reproduces referees' current tastes and biases — [responses to Cochrane's post, search only](https://x.com/JohnHCochrane/status/2026437656985612402)
- Users must still evaluate each comment themselves — [The Grumpy Economist, search only](https://www.grumpy-economist.com/p/refine)
- coarse defends against instructions embedded in the manuscript by fencing all paper text as data — [prompts.py, opened](https://github.com/Davidvandijcke/coarse/blob/main/src/coarse/prompts.py)
- coarse's judge panel for self-evaluation is an LLM; one of its own evaluation files lists as a weakness that "Some comments may be overly critical of the paper's assumptions without fully considering the context of the model" — [data/refine_examples, opened](https://github.com/Davidvandijcke/coarse/tree/main/data/refine_examples)

### Inferences
- The failure that matters most for an empirical economist, cross-checking numbers in tables against the text, is exactly where the documented tools are weakest: the input is degraded (PDF tables), the models' arithmetic is unreliable, and only AAAI-26 and Skepthical execute code. A design for empirical papers should ingest TeX or machine-readable tables and run numeric checks in code, not in the model.
- Mitigation is asymmetric: prompt rules and filters reduce false positives at the price of recall (coarse's low recall in the independent benchmark; the rarity of misunderstanding feedback at ICLR). No documented tool reports both precision and recall for the same configuration.
- The 47% failure of MARG's refinement stage to prune invalid comments and the instruction in coarse that re-derivations are "hallucination-prone" both point to the same limit: a verifier from the same model family, given the same parsed text, shares the generator's blind spots. Different models, access to the full paper text and code execution are the documented ways to make the verifier independent.

### Gaps
- No measured false-positive rate for Refine or coarse on real papers from a disinterested party.
- Whether Refine's table and figure limitation still holds in late 2026 was not confirmed; the statement dates from December 2025 and competitor blogs of 2026.
- The paper on gaming AI review through presentation-only revisions (arXiv 2606.13044) appeared in search results and was not read.
- The 16 AI-specific weaknesses catalogued in arXiv 2605.20668 are listed in the full paper, which I did not read beyond the abstract.
