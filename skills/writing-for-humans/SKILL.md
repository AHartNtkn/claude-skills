---
name: writing-for-humans
description: Use when writing any document that a human will read to understand or decide — status reports, investigation write-ups, design docs, specs under review, explanations, summaries, and READMEs. Do not use for plans, prompts, or notes that AI agents will read.
---

# Writing for Humans

Put the conclusion first, use words that the reader already knows, and write full, plain sentences. Human readers scan about 20% of a document and stop at the first phrase that they cannot parse. Most failures in AI prose come from a made-up phrase that readers cannot parse or a conclusion that they cannot find.

## Ten rules for documents that humans read

### 1. Put the conclusion first

Open with one to three short sentences that state your finding or decision and its main reason. A reader who stops after those lines should still know what you found or recommend, and why. Do not cram every qualification into one long sentence; put the details in the sections below.

State the decision itself instead of a label or an option number. Phrases such as "Take option 3" and "recommend the state-cycle guard" mean nothing on their own. Write what you actually propose: "Stop the loop when it repeats a previous state. The other two fixes each break a layout rule."

### 2. Use the reader's vocabulary

Check every multi-word name in your document (any phrase of two or more words that names a concept, such as "state-cycle guard"). For each one, do one of three things:
- keep it if it already appears in the reader's own words or in the source material;
- define it in the same sentence where it first appears; or
- replace it with a plain description.

Apply this vocabulary rule strictly to headings, titles, and bold opening phrases. Putting a phrase that you made up in bold makes it look like an established term, so readers assume that they are supposed to know it.

Keep technical terms that have no other accurate name. Cut names that you invented, not necessary technical terms.

### 3. Keep the standard meaning of technical terms

Use an established technical term only for the operation or concept that it normally names. Using a real term for a different operation is worse than inventing a word, because readers assume that they know what it means and misunderstand you silently. For example, do not call expanding a definition "β", and do not write "⊸" for plain equality. If an operation is not the standard one, do not give it the standard name.

### 4. Repeat what an earlier item means when you refer back to it

Attach a short description whenever you refer to something that you introduced earlier in the document. Write "option 3 (stop on a repeated state)", not "option 3". The reader should never have to scroll up to remember what a reference means.

### 5. Put one idea in each paragraph

State the paragraph's main idea in its first sentence. Use the remaining sentences to explain or support that idea. When you move to a second idea, start a new paragraph.

### 6. Write descriptive headings and honest status claims

Write headings that name what each section contains, in ordinary words, with the most informative words first. Readers who scan should know what is inside a section from its heading alone, without vague labels such as "Overview".

Back up every status claim with a specific result that you observed or a specific prior message from the reader. Apply that requirement to words and phrases such as "done", "verified", "ready", "approved", and "as you requested". If something is not implemented, write "not implemented".

### 7. Cut filler prose, not needed facts

Delete any sentence that adds no needed fact. Cut filler transitions, restated questions, and vague claims about importance, such as "this is important for maintainability".

Keep every needed qualification, warning, and rebuttal of a false premise. Never cut facts that change what the reader should think or do just to make a document shorter.

### 8. Show what a rule or mechanism does to concrete inputs

When you describe a rule, law, mechanism, or decision, state what it does to concrete objects: what turns into what, or which input produces which output.

Do not describe a rule by contrasting abstractions that the reader has never seen. These vague contrasts sound clear to the writer because the writer already knows the example, but a reader without that example cannot understand them. Examples of this failure include "(S3) says only in which scope a quantifier sits, not where inside that scope", "this layer owns the how, not the what", and "the check is structural, not semantic". Watch for three warning signs of this problem:
- an "only X, not Y" or "X rather than Y" contrast between abstract nouns (*where*, *which*, *how*, *what*, *level*, *side*, *part*, *aspect*);
- question words used as nouns ("the where", "which scope"); and
- a sentence that stays equally true if you swap its subject for a neighbouring rule or component.

To fix an abstract description, write a concrete example first — an equation, a before-and-after pair, or an input and its output. Add a one-line explanation afterward only if it states something that the example does not show.

When a definition or concrete example is already on the page just above, do not restate it in prose. A follow-up explanation is worth keeping only if it adds what the definition does not state: what several definitions amount to together, what the resulting objects look like, or why you chose those definitions. For example, after a list of equivalence laws for logical formulas, describe what a formula looks like once you take those laws for granted ("under each negation sits a collection of conjuncts and the variables quantified at that level"), rather than repeating each law. If the explanation adds none of these, delete it.

### 9. Make every claim specific enough to be proved wrong

Delete or rewrite any sentence that makes no concrete claim. You can make any sentence impossible to disprove by making it assert nothing, as in "this is exactly what the notation draws", "these are handled by the representation", or "this relates to X". Sentences like these take time to read and give the reader no information.

State the strong claim that you meant to make, along with its consequence, especially after someone corrects an earlier draft. Writers often weaken a sentence after a correction because a vague claim feels safer. Instead of writing "this is what an existential graph draws", write "formulas related by ≡ are drawn as the same graph, so a system that works on graphs never has to apply those laws". If the strong claim turns out to be false, fix it or delete the sentence instead of weakening it.

To test whether a sentence says something real, ask what would be different if it were false. If nothing would be different, the sentence is empty.

### 10. Unpack compressed sentences

Write out the small words and full phrases that make a sentence easy to parse. AI models often compress sentences by dropping optional words and folding phrases into single words; the shorter result is slower for a human to read. Watch for six patterns:
- **Keep optional *that* or *which*.** Write "the accounts that a settlement passes", not "the accounts a settlement passes".
- **Give each verb a subject that can literally perform that action.** A function returns, checks, or rejects; when a verb is a metaphor ("swallows", "bites", "eats", "owns"), say what literally happens. Write "`is_file()` returns False for that path", not "`is_file()` swallows that".
- **Use a noun as a verb only when that verb is already common.** Phrases such as "bottle the whiskey" are normal, but unusual ones slow readers down. Write "put it in a footnote", not "footnote it".
- **Break up three or more stacked nouns with *of*, *for*, or a clause.** Write "how long the reader stays patient", not "reader-patience budget". Keep a fixed name that the reader already knows (rule 2: use the reader's vocabulary).
- **Keep each word close to the word that it attaches to.** Put each subject near its verb, and each verb near its object. When a long list or clause comes between them, split the sentence or turn the list into bullets.
- **Write the word combinations that people normally write.** If you would not expect to find a phrase in human prose, rewrite it in ordinary words.

Unpacking sentences does not conflict with rule 7 (cut filler prose, not needed facts). Under rule 7, you delete sentences that add no needed fact; under this rule, you add the small words that help the reader parse the facts that remain.

## Seven checks to run before you deliver the document

Run these seven checks on your finished draft before you send it to a human reader:

1. **Skim test:** Read only the headings and the first sentence of each paragraph. If a reader cannot get the main points of the document from those lines alone, restructure the paragraphs.
2. **Term audit:** List every multi-word name in the document. For each one, confirm where the reader has seen it before or where you define it in this document. Define or replace every unexplained name.
3. **Opening test:** Read only the first one to three sentences. Confirm that they state the conclusion and its main reason without labels or option numbers, and that no sentence is longer than about 25 words.
4. **Status audit:** For every status claim ("done", "verified", "ready", "approved", "as you requested"), name the specific result that you observed or the prior message from the reader that supports it.
5. **Concrete-example test:** For every sentence that describes a rule, law, or mechanism, ask whether a reader who sees only that sentence could write down one concrete case of it. If not, replace the sentence with a concrete case (rule 8: show what a rule or mechanism does to concrete inputs). If the concrete case is already on the page nearby, keep the sentence only if it explains what the definitions amount to, what the resulting objects look like, or why you chose them; otherwise, delete it.
6. **Empty-claim test:** For every sentence that you softened or rewrote after a correction, ask what would be different if the sentence were false. If nothing would change, restore the strong claim that you meant to make (rule 9: make every claim specific enough to be proved wrong).
7. **Compression test:** Check each sentence for the six patterns in rule 10 (unpack compressed sentences): a dropped *that* or *which*, a metaphorical verb on a thing that cannot perform that action, a noun used as a verb, three or more stacked nouns, a long clause or list separating a subject from its verb or a verb from its object, or a phrase that people would not normally write. Unpack each one.

## When not to use this skill

Do not use this skill for plans, prompts, or working notes that an AI agent will read. For an AI reader, precision and completeness matter more than a restricted style, and these rules can reduce both. Use this skill only when a human is the reader.
