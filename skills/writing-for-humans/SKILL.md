---
name: writing-for-humans
description: Use when writing any document a human will read to understand or decide — status reports, investigation write-ups, design docs, specs under review, explanations, summaries, READMEs. Do not use for plans, prompts, or notes consumed by AI agents.
---

# Writing for Humans

## Overview

The reader scans. They read about 20% of the words, hit the first phrase they cannot parse, and stop there. A document succeeds only if it survives that reading. The single most common failure in AI-written prose is a coined phrase the reader cannot parse; the second is a conclusion the reader cannot find.

## The contract — what the document is

**1. The conclusion opens the document — self-contained, in ordinary words, in short sentences.**
A reader who stops after the opening lines (one to three short sentences) must know the finding or decision and its main reason. Do not cram every qualification into one long sentence; state the decision and the main reason, and let the details follow below. Never deliver the conclusion as a label or a numbered option — "Take option 3" and "recommend the state-cycle guard" convey nothing on their own. Write it as the thing itself: "Stop the settle loop when it revisits a previous state. The other two candidate fixes each break a layout invariant."

**2. The vocabulary is the reader's vocabulary.**
Every multi-word noun phrase in the document satisfies one of:
- (a) it already appears in the reader's own words or in the source material, or
- (b) it is defined in the same sentence where it first appears, or
- (c) it is replaced by its plain description.

This applies doubly to bolded lead-ins, headings, and titles — bolding makes a coinage look like established vocabulary. Keep necessary technical terms (there may be no other correct name for a thing); the rule targets names you made up.

**3. An established technical term keeps its established meaning.**
Using a real term for a different operation (calling definition-unfolding "β"; writing "⊸" for plain equality) is worse than coining a word, because it reads as understood and misleads silently. If the operation is not the standard one, it does not get the standard name.

**4. Back-references re-anchor.**
When referring to something introduced earlier, attach its description at the point of use: "option 3 (stop on a repeated state)", not "option 3". The reader must never scroll to resolve a reference.

**5. One idea per paragraph, stated in its first sentence.**
The paragraph's remaining sentences support that idea; a second idea starts a new paragraph.

**6. Headings and status claims are honest and descriptive.**
A heading names what its section contains, in ordinary words, most informative words first. Any claim of status — "done", "verified", "ready", "approved", "as you requested" — must trace to a specific observed result or a specific prior message from the reader. Unimplemented means say "not implemented".

**7. Every sentence earns its place; cut prose, not content.**
A sentence that adds no fact the reader needs is deleted — connective padding, restated questions, generic significance claims ("this is important for maintainability"). But never delete a needed qualification, warning, or the rebuttal of a false premise to save words: cut the wrapping, keep the load-bearing content.

**8. Say what the thing does, not where it sits in your picture.**
A sentence that characterises a rule, law, mechanism or decision states what it does to concrete objects: what becomes what, which input gives which output. The failure is a sentence that locates the thing in the writer's private mental model instead — "(S3) says only in which scope a quantifier sits, not where inside that scope"; "this layer owns the how, not the what"; "the check is structural, not semantic". It contrasts two abstractions the reader has never been shown, so only someone who already knows the example can decode it, and it reads as meaningful to the writer because the writer does know it. Tell-tales:
- an "only X, not Y" or "X rather than Y" contrast between abstract nouns (*where*, *which*, *how*, *what*, *level*, *side*, *part*, *aspect*);
- question words used as nouns ("the where", "which scope");
- a sentence that stays equally true if you swap its subject for a neighbouring one.

Fix: write the concrete instance first — the equation, the before-and-after pair, the input and its output — then add a one-line gloss only if it still says something the instance does not.

When the instance is already on the page (the sentence glosses a definition stated just above), restating it wastes the reader's attention. There the gloss earns its place only by adding what the definition does not: what several definitions amount to together, a picture of the objects they carve out, or why they were chosen. For a list of structural laws, say what a formula *is* once they are taken for granted ("under each negation sits a collection of conjuncts and the variables quantified at that level"), not what each law says again. If the gloss adds none of these, delete it.

**9. Claims keep their force.**
Any sentence can be made unwrong by making it assert nothing: "this is exactly what the notation draws", "these are handled by the representation", "this relates to X". Such a sentence costs the reader attention and pays nothing back. The pull toward it is strongest right after a correction, when the safest-looking fix is a weaker sentence. Instead, find the strong claim the sentence was reaching for and state it, with its consequence: not "this is what an existential graph draws" but "formulas related by ≡ are drawn as the same graph, so a system that works on graphs never has to apply these laws". If the strong claim is false, fix or drop the sentence rather than diluting it. Test: what would be different if the sentence were false? If nothing, it is empty.

**10. Unpack compressed sentences.**
Model-written sentences come out compressed: optional words dropped, phrases folded into single words. The compressed form is shorter and slower to read. Spend the extra words, in each sentence:
- Keep the optional *that* or *which*: "the accounts a settlement passes" → "the accounts that a settlement passes".
- Give each verb a subject that can literally do it. A function returns, checks or rejects; when the verb is a metaphor ("swallows", "bites", "eats", "owns"), say what happens: "`is_file()` swallows that" → "`is_file()` returns False for that path".
- Use a noun as a verb only where the verb is already common ("bottle the whiskey"); otherwise write the phrase: "footnote it" → "put it in a footnote".
- Break up three or more stacked nouns with *of*, *for* or a clause: "reader-patience budget" → "how long the reader stays patient". A fixed name the reader already knows (rule 2) stays as it is.
- Keep each word close to the word it attaches to: the subject near its verb, the verb near its object. When a long list or clause sits between them, split the sentence or turn the list into bullets.
- Write the word combinations people normally write. A phrase you would not expect to find in human prose gets rewritten in ordinary words.

This does not conflict with rule 7: rule 7 deletes sentences that carry no fact; this rule adds the small words that let the reader parse the facts that remain.

## Verification pass — run before delivering

1. **Skim test:** read only the first sentence of each paragraph (and the headings). Does that alone convey the whole document? If not, restructure.
2. **Term audit:** list every multi-word noun phrase. For each: where has the reader seen it before, or where in this document is it defined? Fix every orphan.
3. **Opening test:** do the first one to three sentences alone tell the reader the conclusion and why, without labels or option numbers, with no sentence over ~25 words?
4. **Status audit:** for every status claim, name the observation or message it traces to.
5. **Instance test:** for every sentence that characterises a rule, law or mechanism, could a reader holding only that sentence write down one concrete case of it? If not, replace the sentence with the case (rule 8) — unless the case is already stated nearby, in which case the sentence must add intuition or go.
6. **Force test:** for every sentence you softened or rewrote after a correction, ask what would be different if it were false. If nothing, restore the strong claim it was reaching for (rule 9).
7. **Compression test:** read each sentence for the six patterns of rule 10: a dropped *that*/*which*, a metaphorical verb on a thing, a noun used as a verb, three stacked nouns, a subject or verb left waiting for its partner across a long stretch, a phrase people would not write. Unpack each one.

## When NOT to use

Plans, prompts, and working notes consumed by AI agents: there, precision and completeness beat restricted style, and these constraints can hurt. This skill is for documents where a human is the reader.
