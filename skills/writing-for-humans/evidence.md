# Evidence base for writing-for-humans

Why each rule exists. Sources verified with direct quotes at primary source during the 2026-07-26 research session unless marked otherwise.

## The reader scans (Overview)
- Nielsen 1997: 79% of test users scanned; 16% read word-by-word. https://www.nngroup.com/articles/how-users-read-on-the-web/
- Nielsen 2008: users read at most 28% of words per visit, 20% more likely (45,237 page views). https://www.nngroup.com/articles/how-little-do-users-read/

## Rule 1 — conclusion first (BLUF)
- US Army AR 25-50 §1-38: "putting the main point at the beginning of the correspondence (bottom line up front)". https://armypubs.army.mil/epubs/DR_pubs/DR_a/ARN42124-AR_25-50-007-WEB-13.pdf
- Federal Plain Language Guidelines: "Start by stating your purpose and the bottom line." https://digital.gov/guides/plain-language/principles/organize
- Local transcript corpus (session logs, 4 projects, 74 complaints): conclusions delivered as opaque labels/option numbers were a recurring complaint class; baseline test 2026-07-26 reproduced it 3/3.

## Rule 2 — reader's vocabulary
- Local transcript corpus: coined compound noun phrases = 55% of all documented complaints; 36% of complaints open by pasting the unparseable phrase back. This pathology has NO rigorous published literature (searched 2026-07-26) — the corpus is the evidence.
- Federal guidelines "brinulator valve" test — necessary technical terms stay; surrounding verbosity is the jargon: https://github.com/GSA/plainlanguage.gov/blob/main/_pages/guidelines/words/avoid-jargon.md
- Caterpillar lesson: enforced one-sense-per-term (CTE, 70k terms) succeeded where an advisory 850-word list (CFE) died as unenforceable. Kuhn, Computational Linguistics 2014. https://attempto.ifi.uzh.ch/site/pubs/papers/kuhn2014cl.pdf

## Rule 3 — established terms keep meaning
- Local corpus: "β" for definition-unfolding and "⊸" for equality drew explicit accusations of dishonesty — the highest-severity complaint class.

## Rule 5 — one idea per paragraph, topic sentence
- Federal guidelines: skimming topic sentences alone should convey the document. https://github.com/GSA/plainlanguage.gov/blob/main/_pages/guidelines/organize/have-a-topic-sentence.md
- Information Mapping: chunking + "Limit each unit of information to one idea" + labeling. https://www.globaltna.com/upload/InformationMapping.pdf
- ASD-STE100 Issue 9 rules 6.5/6.6 (one topic per paragraph, ≤6 sentences). https://www.asd-ste100.org/assets/files/ASD-STE100_ISSUE9.pdf

## Rule 6 — honest headlines
- Local corpus: headline-contradicts-body = 23% of complaints, the trust-breaking class ("review-ready" over open items; approvals never given).

## Rule 7 — cut prose, not content
- "Be concise" instructions measurably harm factual reliability (−20% misinformation resistance, 11/17 models): Phare, https://arxiv.org/html/2505.11365v1
- Verbose answers correlate with being wrong (27.61% gap, "Verbosity Compensation"): https://arxiv.org/abs/2411.07858
- LLM fingerprint is style-words-without-content, not sparseness ("delves" 28x excess in 15M abstracts): https://pmc.ncbi.nlm.nih.gov/articles/PMC12219543/
- Carroll & van der Meij 1996: naive text-cutting does not produce minimalism; density comes from structural decisions. https://ris.utwente.nl/ws/files/249663536/Caroll1996ten.pdf

## Rule 10 — unpack compressed sentences
- Clark, Martin & Mahowald, "Why is AI-generated language so hard to understand?", arXiv:2610.29162 (read 2026-10-26). https://arxiv.org/html/2610.29162
  - Six patterns, each tied by earlier psycholinguistic work to processing difficulty (§3.1): rare n-grams, long dependencies, object relative clauses (and those without *that*/*which*), stacked noun compounds (three or more nouns), denominal verbs, inanimate subjects with verbs that take animate ones.
  - §3.5: frontier models use rare n-grams, denominal verbs, inanimate subjects and object relatives without *that*/*which* more often than paraphrases of their own sentences do. The comparison is with round-trip translations (English→Japanese→English) of the same sentences, so the meaning is held fixed. Over-use relative to human text holds for inanimate subjects and rare n-grams. Models also under-use object relatives that keep the relativizer, which the authors read as a preference for "skipping optional words".
  - Cause (§1, §4): post-training that rewards correct answers but not clarity, under limited context, favours compression; a length penalty in RL taught a small model to prefer the shorter member of syntactic alternations, including untrained ones.
  - Limits: the paper does not measure human comprehension directly; the difficulty link rests on the cited literature (Gibson 1998/2000 on dependency length, Staub 2010 on object relatives, Staub et al. 2007 on noun compounds, Kim & Osterhout 2005 on animacy), which I have not checked at primary source. Effects are smaller in single-prompt essays than in chat and coding.
  - The paper opens with one sentence that packs in several of the patterns at once: an inanimate subject that "eats", the stack "reader-patience budget", and "footnote it".

## Numeric thresholds are detectors, not definitions
- ISO 24495-1: plain language "focuses on how successfully readers can use the document rather than on mechanical measures such as readability formulas." https://cdn.standards.iteh.ai/samples/78907/35c071a9d3bd4608a23200b512460fba/ISO-FDIS-24495-1.pdf
- Redish 2000: readability formulas mislead on technical, list-heavy text. https://redish.net/wp-content/uploads/Redish_on_Readability_Formulas.pdf

## Skill validation (2026-07-26)
Baseline 3/3 failed (coined labels "state-cycle guard"/"state-cycle detector"; conclusion buried or delivered as "Option 3"). With skill: 5/5 complied. Refactor after reps 1–2: conclusion rule widened from one sentence to 1–3 short sentences (reps crammed ~65-word openings); reps 4–5 confirmed the fix.
