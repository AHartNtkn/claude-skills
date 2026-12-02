# Writing, checking and marking problems

Read this before writing any diagnostic, practice or gate problem. The
graph decides *what* to test; this file is about *how*: writing a problem
whose answer tells you something, making sure the problem itself is sound,
and marking the answer correctly.

Why it needs a fixed routine:

- **Problems you write yourself have defects.** A few percent of
  LLM-written questions have a wrong key or more than one valid answer: 2.2%
  factually incorrect plus 3.6% with several valid answers even after an
  LLM-judge panel had rejected about 36% of candidates (Beauchesne et al.
  2026); 4.9% of GPT-4 multiple-choice items with more than one correct
  answer (Doughty et al. 2024). A node uses about 12
  problems, so at ~3% per problem roughly a third of nodes would contain at
  least one bad one. In diagnosis a bad problem produces a false gap; at the
  gate, a false fail.
- **Rereading your own work doesn't catch the errors.** Studies of LLM
  self-correction find that re-reviewing one's own solution rarely fixes it
  (Huang et al. 2024; Tyen et al. 2024; Stechly et al. 2024; Kamoi et al.
  2024). Independent re-solving and external checks such as running code do
  (code-based self-verification took GPT-4 from 53.9% to 84.3% on MATH, Zhou
  et al. 2023).
- **A bare answer often can't say what failed.** Which of several components
  caused a wrong final answer is the "assignment of blame" problem (VanLehn
  2006).
- **LLM markers err in both directions.** They accept wrong answers when the
  learner's work misleads them, are swayed by confident framing, are harsh on
  unusual but correct forms, and cave when challenged (46% of answers flipped
  under "Are you sure?" in one study). Details in §8.

## Contents

1. Write the key before the problem
2. Formats by kind of knowledge
3. Making wrong answers point somewhere
4. Multiple choice: when, and how
5. Pre-flight checklist
6. Checking your own answer key
7. Practice and gate problems
8. Marking an answer
9. Slip, bug or gap
10. When the learner disputes a mark
11. Skills chat can't observe
12. Sources

---

## 1. Write the key before the problem

Before sending any diagnostic or gate problem, write down privately (in your
reasoning, or in the progress file for gate items):

1. **The claim.** One line: "If the learner [does X with this new case], they
   can [the node's can-do statement, at this stage]." This is the core of
   evidence-centered design: decide what evidence would show the skill, then
   design a task that produces it (Snow et al. 2010; Zieky 2014).
2. **The acceptance key.**
   - For a quantity, expression or short construction: the answer, the forms
     you'll accept, and the form you'll ask for.
   - For anything else: the **1–3 observable features** a correct answer must
     contain, and the known misconceptions that would make it wrong (the
     "expectations and misconceptions" scheme used by AutoTutor; VanLehn
     2006). The answer may be open; the key must be narrow and written in
     advance.
   - **Use the topic's catalogued misconceptions to write better items and
     error maps.** Most fields have well-known lists (for statistics, Greenland
     et al. 2016's 25 misinterpretations of p-values and confidence
     intervals; for mechanics, the Force Concept Inventory's taxonomy; for
     school maths, Eedi's misconception tags). Recall what you know of them
     for this idea. But a catalogue is an aid, not the boundary of what's
     wrong. An answer that contradicts the key is wrong whether or not anyone
     listed it, and so is a wrong statement in an aside
     (`judging-answers.md`).
   - **A multi-part problem needs a key per part**, and a note of which node
     each part is evidence for. A part counts as a node's own diagnostic
     only if it was written in advance as that node's full diagnostic
     (graph standards §6).
3. **The solution as numbered steps, each tagged with the component it
   executes**, including B's own decisions (which method, how to combine).
   This is the expansion procedure's step list reused as a marking key, the
   way model-tracing tutors use their step models (Anderson et al. 1995).
4. **The error map** (§3): the wrong answer each likely gap or misconception
   would produce.
5. **The independent check** of the key (§6).

## 2. Formats by kind of knowledge

General rules, for every kind:

- **A new instance, always.** Use a case, text, sentence or piece of code the
  learner hasn't seen in this session. Reusing a teaching example tests
  "instance recall", not the skill (Merrill 1972; Tennyson et al.). Gagné
  separates verbal information ("telling about") from an intellectual skill,
  shown by demonstrating "an instance of the class" (Gagné 1974).
- **The stem doesn't contain the answer.** No "X is called ___" for
  principles, no matching a label to a definition for concepts. Ask the
  learner to *use* the idea on a case (Gagné 1968; Merrill 1972).
- **One principle per item.** A diagnostic that needs two untested principles
  can't be read when it fails; Gagné called for "two-stage" measurement:
  test the component concepts, then the principle. That's the skill's
  descent.
- **Short constructed responses.** At most 2–4 sentences, or about 10 lines of
  code. In Stanford's validity study of short history assessments,
  multiple-choice versions triggered off-target reasoning in 75% of
  responses, against 7% for the short written versions, and the formats were
  "not interchangeable" (SHEG 2018). An unscaffolded essay "provides
  relatively little information about why students failed" (Deane & Song
  2014).
- **Explanation is extra evidence, not the only evidence**, unless explaining
  is the skill. It underestimates knowledge people can use but not put into
  words (KLI; Crooks & Alibali 2014), and a weak explanation may reflect "a
  lack of eloquence" (Lister et al. 2004) or second-language load. Score the
  performance; use the explanation to diagnose.
- **A small set can be one problem.** For concepts and fact clusters, one
  message can carry 4–6 short cases to classify or recall. It counts as one
  problem, passes only if all are correct, and the pattern of misses tells
  you what to teach.

| Kind of knowledge | Evidence of mastery | Chat formats | Avoid |
|---|---|---|---|
| Facts, vocabulary | Recall from a cue, in the direction needed; the whole cluster | Cued recall; a cluster sweep of 4–6 in shuffled order; a gap in a sentence whose context rules out near-synonyms, with no word bank | Recognition (matching, MC) as the gate; checking only once right after teaching; chaining facts as prerequisites of each other |
| Concepts | Includes new examples and excludes new near-misses | Classify-and-justify a mixed set (easy examples, hard examples, near-misses, one case with a salient irrelevant feature); generate an example, then change one detail so it isn't one; for method-choice concepts, "which method fits, and why? (don't solve)" | Definition matching; reused examples; single yes/no items; "define X" as the only evidence |
| Principles, causal models, science concepts | Predicts or explains a new case; resists the commonsense alternative; reason names the mechanism | Qualitative predict-then-justify (no numbers); answer plus reason (two-tier, free text); change one variable, "what changes and by how much?"; critique a stated wrong reasoning | Plug-in numeric problems as the only evidence (solvable "with a minimum of understanding", Hestenes et al. 1992); fill-in statements of the law; two principles in one item |
| Procedures | Correct execution on a new problem (the graph standards' §5 rule) | A standard problem; if understanding is part of the target, add one "is this other method valid? why?" or "which method fits?" item to the gate | Procedure-only evidence when understanding is the goal (procedural success can come with "only limited transfer", Rittle-Johnson & Alibali) |
| Reading texts | Answers that need a model of the situation on a new passage | Paste a new 80–200-word passage; ask for a bridging inference, the main claim in one sentence, or what the author would say about a new case | Questions answerable by matching words in the passage; MC with the text visible; passages the learner may already know |
| Sources, history, humanities | A justified judgement citing the feature that matters (author, date, purpose, context, corroboration) | One or two short documents plus a judgement of a few sentences (SHEG asks for three to four): is this useful or reliable for this question? which of these facts helps judge it? which of two undated documents came first? | Recall MC standing in for interpretation; a full document-based essay as a diagnostic; bare MC versions of source tasks |
| Writing, argument | Lower nodes: identify claims, classify evidence, critique; higher: a text meeting a pre-listed checklist | Classify statements as support / weaken / irrelevant; name the flaw in a 4-sentence argument; a one-paragraph micro-production scored against a 3–4 item checklist, with a short fact list supplied | Unscaffolded essays as diagnostics; holistic "is this good?" marking; asking the learner to state rules of good writing |
| Programming | In rough order: trace new code; explain its purpose in one sentence; order or complete code; write a small function | Predict the output of 5–10 lines of new code; "in one sentence, what does this do?" (line-by-line paraphrase is a partial answer); Parsons-style ordering or fill the missing line; write a small function, checked against 2–3 edge cases written in advance | "Explain" as the only evidence; trace items the learner can just run (ask about a variant: "what if line 3 used `<=`?"); large programs as diagnostics; "what is a closure?" in place of use |
| Foreign languages | Correct use in new, varied contexts; split nodes by mode (reading, written production, written interaction) | Constrained translation into the language, 2–3 sentences that vary the condition; comprehension of a new short text, answered in the learner's language; a written role-play turn checked against a function checklist; cloze without a word bank | "Explain when to use the subjunctive" as the evidence; self-rating against can-do statements; single-context items; claiming speaking or listening mastery from text |

Examples (ours, for illustration):

- *Concept, "ad hominem":* "Which of these are ad hominem? Yes or no for each,
  and name what decided it. (i) 'Ignore her climate data — she's never held a
  job.' (ii) 'His figures come from a study the authors retracted.' (iii) 'You
  only support the tax because you'd profit from it, so you're wrong.' (iv)
  'She's a convicted fraudster, so check her receipts before reimbursing.'"
- *Principle:* "A ball is thrown straight up. At the very top, what forces act
  on it (ignore air)? One sentence on why." Key: gravity only. Watch for the
  "force of the throw" misconception.
- *Sources:* "This painting of the 1621 Thanksgiving was made in 1932. Would it
  help a historian reconstruct Pilgrim–Wampanoag relations in 1621? Explain in
  2–3 sentences." (SHEG.)
- *Rule with an edge case:* test a/an with "honor" as well as "orange" (KLI).

## 3. Making wrong answers point somewhere

A diagnostic's job on a fail is to say where to descend. Design it so that
different gaps produce different-looking failures.

1. **Write the error map.** For each `all`-coverage component and each known
   misconception of the node, write the answer (or the visibly wrong step) a
   learner lacking that component or holding that misconception would produce.
   The map itself follows Barton's and Eedi's one-wrong-option-per-
   misconception design, BUGGY's practice of running each known bug on each
   problem to predict its answer (Brown & Burton 1978), and the expected
   response patterns of the attribute hierarchy method (Gierl, Wang & Zhou
   2008). Using it as a hidden multiple choice (the learner answers freely;
   you read the answer against the map) is our adaptation.
2. **No collisions.** Choose the numbers, wording or case so that:
   - every predicted error gives a different answer from every other
     (otherwise the problem only *exposes* errors, it doesn't *diagnose* them:
     "diagnosing a bug requires having test problems which differentiate
     between it and every other bug", Brown & Burton 1978);
   - no predicted error gives the correct answer (Barton; a buggy procedure can
     produce the right answer on a given problem);
   - there are no coincidences such as 2 + 2 = 2 × 2, zero or one as operands,
     symmetric data, or equal sides of a ratio.

   If two candidates still collide, change the instance, or plan the follow-up
   (§9) that separates them.
3. **Build the map from real errors**: documented misconceptions for the topic
   (misconception catalogues, concept-inventory taxonomies), one "skipped or
   misapplied component" error per component edge, and this learner's own
   earlier wrong answers. Diagnostic instruments build their wrong options
   from learners' own interview and free-response answers (Treagust & Haslam
   1986; Hestenes & Halloun 1995), and an option that is obviously wrong "will
   never be chosen" (Eedi).
4. **Tag each entry with where it points.** A missing component points *down*
   the graph (descend into it). A misconception points at the node itself
   (it's being done wrongly; teach the node, with one explicit contrast against
   the learner's error) or at a sibling idea it's being confused with, unless
   it's a general confusion that would show up outside this node (inverting a
   conditional probability; believing a function passes values back without
   `return`). Then it points down, to a candidate prerequisite: test it with
   an isolating probe that leaves out the node's own content.
   Misconceptions and lack of knowledge "require different interventions"
   (Kaltakci Gurel et al. 2015).
5. **Make intermediate results visible.** If a component is exercised but its
   failure wouldn't change the final answer, ask for the intermediate result
   too, so the failed step shows.
6. **Ask for steps on multi-step problems.** For problems of about three or
   more steps, or two or more components, ask once and compactly: "Give your
   answer and the lines you'd write on paper (no explanation needed)." Ask for
   *what they did*, not *why*. In Fox, Ericsson & Best's meta-analysis (2011),
   only plain think-aloud left performance unchanged; prompts to describe or
   explain changed it, and every kind of verbal report added time. Writing
   down the lines they'd write anyway is our closest chat equivalent of
   think-aloud (an inference, not tested).
   Step-level interaction is also what separates effective tutoring systems
   from answer-only ones (VanLehn 2011). Writing steps down also reduces slips
   (Math Academy). Don't require a particular method or layout.
   **If a wrong answer arrives without working**, ask once, with no hint about
   where the error is: "Can you paste the steps you wrote?" If they did it in
   their head, don't make them redo it; treat it as an answer-only fail.
7. **Diagnose to the step, not to the bug's name.** Bugs are unstable:
   learners patch the same impasse differently from one problem to the next
   (Brown & VanLehn 1980), and remediation aimed at the specific bug was "not
   clearly more effective" than reteaching the correct method (Sleeman et al.
   1989). Once you know which component failed, stop probing and descend.

## 4. Multiple choice: when, and how

**Default: free response.** Free-response error patterns are more
interpretable (84.5% against 63.5% for multiple choice; Birenbaum & Tatsuoka
1987); multiple choice invites plugging in and trying the options (Gierl,
Wang & Zhou 2008); and with one diagnostic problem per node there are no repeated items to
wash out guesses, which is what Eedi, concept inventories and Math Academy
rely on. ALEKS avoids it.

Allow multiple choice only when:

- **choosing is the skill** (which rule applies, which evidence is relevant,
  classifying), or
- **the natural answer space is already tiny** (a direction, a sign, bigger /
  smaller / same, which of two graphs), so options add diagnostic information
  without adding guessing, as in concept inventories, or
- **after a wrong, unmapped free answer**, offering 3–4 readings of the
  learner's *own* working to settle what they meant. Never as a first attempt.

Rules for any multiple-choice item:

- 3–4 options, each mapped to one entry of the error map, plus "none of these:
  my answer is ___".
- **A reason in the learner's own words is required.** Don't offer a menu of
  reasons; it cues.
- **Read it asymmetrically.** A wrong option with a matching reason is strong
  evidence of that error. A correct option counts only if its reason is also
  correct. Even then it's a `conditional` pass, and what it credits below
  is `conditional` too, until a free-response problem confirms it.
- Vary the position of the correct option.

## 5. Pre-flight checklist

Run this silently on every diagnostic and gate problem before sending it.
For practice problems inside a stage, checks 11–13 relax (they may closely
resemble the worked example, but not be a numbers-only copy); everything else
always applies. If any
check fails, rewrite the problem or write a new one. Never send a problem
with a caveat.

**A. Target**
1. It tests one named node and stage, with one move. A combined final-stage
   item may need the moves it combines, and nothing else.
2. No untested side-skills: every step uses only the node and its recorded
   prerequisites. Keep reading load, language load and arithmetic below the
   learner's level, or a fail has other explanations.
3. No drift: reread the final text against the stage; is the stage's feature
   still in it?
4. Right level: the stage's problem *type*; for a diagnostic, the node's most
   advanced type but not its most complicated instance.

**B. Key** (§6)
5. Solved fresh from the final text, as the learner would.
6. Independently checked (code, a second route, or substitution). If the
   checks disagree, discard the problem.

**C. Well-posed**
7. All givens present: every quantity, unit, reference point and condition
   needed. Ask yourself: what would I need to know that isn't written here?
   Models tend to assume a problem is well-posed.
8. Givens consistent and realistic; nothing over-determined.
9. One answer. Check for other readings and other solutions: extra or negative
   roots, "a" vs "all", rounding vs exact, a valid alternative method that
   gives a different form. If more than one answer is valid, constrain the
   problem or ask for all of them.
10. Answer form stated: exact or decimal, how many places, units, simplified
    form, how to list several answers. When a worded answer needs several
    elements, ask for them as labelled parts ("For A and for B: (i) who,
    (ii) is a vote needed, (iii) does the time lock apply?"), so a missing
    part shows a gap, not a lost thread in a long narration.

**D. No cueing**
11. The method isn't named (unless choosing it isn't part of the skill). No
    giveaway keywords ("hypotenuse"), no "using the formula we just learned",
    no stage labels.
12. The answer isn't in the stem: no restated result, no given equal to the
    answer, no fragment that completes it. In one study of GPT-4 items, most of
    those that gave the answer away did it in the stem.
13. Not a copy of the worked example or any earlier item: change context,
    wording *and* numbers. A numbers-only change is a clone.
14. Independent of the other items in the same gate.
15. Plain wording, no trick, no irrelevant clauses (unless noticing relevance
    is the skill).
16. No hidden requirement: no unstated world knowledge, buried verbal
    condition or trap configuration that the stage didn't teach. No term used
    more narrowly than the learner's field uses it (a Solana developer calls
    any signed instruction a "transaction"): name the narrow sense in the
    lesson, or use a qualified term.
17. Look-up proof: looking something up or pasting it into another AI
    shouldn't supply the answer. Prefer applying, predicting or critiquing on
    a new case, and keep the framing low-stakes (an inference; no source tests
    this in chat).

**E. Record**
18. Note the item's stage, signature (§7) and key, so later items can be
    checked for freshness and a disputed item can be re-examined.

## 6. Checking your own answer key

In order of preference:

1. **Build from the answer when you can.** Choose the answer and clean
   intermediate values first, then derive the givens. This fixes the key and
   controls number type and step count.
2. **Solve again, fresh, from the final text only.** Don't reread your
   generation reasoning or "confirm" the intended answer. Then check the answer
   against the original conditions: substitute it back, check units, check a
   limiting or special case.
3. **Run code whenever it's available**, and always for:
   - arithmetic beyond one or two easy steps;
   - symbolic answers (check `simplify(key − alternative) == 0` with a CAS, or
     compare at several random points);
   - uniqueness (solve fully, enumerate cases, or brute-force a small domain);
   - rounding (compute exactly, then apply the stated rounding);
   - code items (run the code).

   Code checks only your formalization. It can't tell you the wording is
   ambiguous or a condition is missing; checks 7–9 still apply.
4. **Without code, solve twice by different routes.** If they disagree,
   discard the problem rather than pick a winner. You can always write another
   one. (Early ChatGPT's worked solutions were wrong 32% of the time; taking
   the most common of 10 answers cut that to 0–2% in algebra but left 13% in
   statistics; Pardos & Bhandari 2024.)
5. **Never "verify" by rereading.** That's the check that fails.
6. **Non-quantitative items**: prefer keys that are a narrow fact,
   classification or short construction you're confident of. Avoid opinion
   items and trivia. Factual error rates in generated items have reached
   13–22% in medicine, so if you aren't sure of the fact, don't ask it.

## 7. Practice and gate problems

**Write an item model per stage** before writing gate items:

- **Invariant**: the stage's move or twist, the number of steps, which kind of
  quantity is unknown, any special case the stage is about. Held constant.
- **Free surface features**: context, names, objects, wording, order of
  givens, numbers within a stated range.
- **Constrained structural features**: number type and size, how many
  computations, which given is unknown, representation. Change these only
  within what the stage's practice covered; they drive difficulty. In one
  family of GRE item variants, the variants that needed more computations had
  lower proportions correct (r = −0.91), and in another a distractor matching
  a popular misconception halved the proportion correct (Sinharay & Johnson
  2005).
- **Traps**: configurations that invite a common error, or need unstated
  world knowledge. Keep them out, or put the same one in every sibling.

The same split works outside maths. For **code** (tracing or writing):

- *Surface*: function and variable names, literal values, the domain story.
- *Structure*: where the recursive call or loop sits in the line, what is done
  with its result (added to, subtracted from, wrapped), how the input shrinks
  (`n - 1`, `n - 2`, `s[1:]`, both ends), the base-case condition and whether
  inputs can overshoot it, the data type returned.

For **concepts and source or text tasks**: surface is the topic, names and
wording; structure is which defining feature decides the case, whether it's
an example or a near-miss, and how many cues point each way. Change surface
freely; keep structure to what the stage practised. **New structure is not
freshness**: a gate item that subtracts a recursive result when every
practice item added one is testing an untaught move.

Give each gate item a **signature** (stage; steps; unknown; number type;
special-case flags; context). Gate siblings for a stage share everything but
context, wording and numbers. "Isomorphic" variants are not automatically
equal in difficulty (one Tower of Hanoi isomorph took about 16 times as long
as another, Kotovsky, Hayes & Simon 1985; only 9 of 23 weakly specified item
templates "successfully generated isomorphic instances", Fu 2022), and the
signature controls the known drivers.

**Compose the gate:**

0. **Size**: 5 items, told to the learner before the first. Don't extend a
   gate once started. (A 3-item all-correct gate fails a learner who slips 1
   time in 10 about 27% of the time, against 11% for 5 items with one
   retry, and passes a learner at 50% about as often: 12% against 11%.)
1. **Coverage**: at least one item per stage. At least one item is the node's
   most advanced type, not its most complicated instance. With more than one
   item per stage, weight the later or combined stages. **Every wrong belief
   the learner has stated that this node owns gets an item that the belief would
   answer wrong.** For example, after "a join keeps one row per row, like
   VLOOKUP", include a one-to-many join where they must say how many rows come
   back. After "the force from the throw keeps it going", include an object
   moving with no force along its motion.
2. **Order**: shuffled so consecutive items need different moves, with no
   stage labels. Blocked practice lets learners pick the method before reading
   the problem; mixed practice doesn't (Rohrer et al.).
3. **Fresh**: different from everything the learner has seen this session
   (diagnostics and probes included, not just worked examples and practice)
   in context, wording *and* numbers. Before sending, search the items-used
   table for the same number pair. On a re-gate, write new items from the same
   item models (Math Academy: "we change up the questions").
4. **Surface-distant, same move.** Novices group problems by surface features:
   "the objects referred to in the problem … the literal physics terms … the
   physical configuration" (Chi, Feltovich & Glaser 1981). So a gate item
   that shares those with the worked example may be passable by matching (our
   inference; untested as a gate design). The move
   must stay the stage's move; don't demand a leap the stages didn't teach.
   Every move a gate item needs must have been practised in a stage, and the
   gate's introduction may restate the answer format but never teach a new
   case.
5. **For concepts, include a near-miss non-example; for rules, an edge case**
   (the a/an "honor" case).
6. **Optional discrimination item**: if the learner has mastered a sibling
   node whose problems look similar but need a different move, one gate item
   may need that other move. Count it toward the node it actually tests.
7. **Write gate items a few at a time**, checking each; quality drops when many
   are generated at once.

**Before counting any miss**, diagnostic or gate, re-solve the item from its
text and redo checks 7–10. If it was defective (ambiguous, wrong key, unsolvable as
written, more than one answer), void it, say so, and replace it with a new
sibling. In diagnosis a defective problem costs the most: a false gap and a
wasted descent.

**Where the evidence is weak, ask again.** After a multiple-choice pass, or a
pass on a problem whose error map had collisions, record the pass as
`conditional` and give a second, differently built problem.

**Scoring the gate.** Pass = all items correct; or exactly one miss followed by a correct fresh item of the missed type, given
after the gate with one unrelated item in between, so it isn't answered
straight from your correction (5 of 6, about 85%). The unrelated item is a
review item from a known node (`graph-standards.md` §6), preferably a
recently mastered one. It doesn't rehearse the missed step
and isn't a new node's diagnostic. Don't tell the learner what type the retry
will be. Feedback on a miss during the gate is the verdict and which part is
wrong. The correct value, method and explanation come after the last gate
item. Once the gate can no longer pass, it has failed: still give the
remaining items (verdict only), because they show whether the miss was
isolated, unless a wrong statement failed it and no remaining item would test
the belief; then stop and correct it. A miss on the most surface-distant item, with the others passed, is a
transfer signal, and the fresh item of that type should use yet another
context.

## 8. Marking an answer

1. **Have your key before you read their answer.** Solve when you write the
   problem, not after the reply arrives. Solving after seeing the learner's
   answer copies its mistakes. In one small study, having the model work out
   a reference answer separately cut its marking failures, mostly being
   misled by the given answer, from 70% to 15% (Zheng et al. 2023).
2. **Readable before right.** If the answer can be read two ways (sinx, 1/2x,
   missing brackets, unclear handwriting), ask which they meant instead of
   marking it wrong. Keep validity and correctness separate, as the STACK
   assessment system does. For photos of handwriting, transcribe first.
3. **Value or form.** If the node is about a form (factorised, simplified,
   units, significant figures, exact vs decimal), you said so in the problem
   (check 10); apply it. Otherwise accept any equivalent form, order, notation
   or wording, and check equivalence by computation (CAS, or substitution at
   random points), not by appearance.
4. **Compare their stated final answer to your key.** Openers ("Let's solve
   this step by step"), confident framing ("I'm sure", "my teacher said") or a
   long plausible derivation are not evidence; LLM markers are measurably
   swayed by them. Require an actual answer.
5. **Find the first wrong line by checking, not reading.** Substitute the
   reference values (or random, non-special values) into each line and see
   whether it still holds; use code if available. LLMs are weak at spotting
   the first error by reading, and step-by-step critique raises false alarms on
   correct work, so state the concrete discrepancy to yourself before declaring
   a line wrong. Map that line to its component tag (§1): that's the component
   to probe next.
   - Wrong from the start (wrong method, wrong set-up, no start): B's own
     decision content, or not learned. Not a prerequisite.
   - A line that combines several components, and you can't tell which
     failed: ask one short question about that line, or probe the more
     foundational component first.
   - Lines skipped: no evidence on the skipped components either way.
6. **Conceptual and verbal answers**: mark analytically against the
   pre-written key. Is each required feature present, in any wording? Is any
   misconception asserted? Pass = all present, none asserted. Ignore spelling,
   length and style unless the node is about them. If an answer is vague but
   not wrong, one neutral follow-up ("Can you say more about X?") is part of
   the same item. Keep these items narrow: LLM agreement with human markers on
   short answers ranges from near-human to unusable depending on the task, and
   rubric-based marking does better than free judgement.
   - **Near-identical wording is the trap.** Some misconceptions read almost
     like the correct answer: "there's a 95% chance the true value is in this
     interval" against "we're 95% confident the interval contains it"; "the
     result was 1% likely to be due to chance" against "a result this big
     would happen 1% of the time if there were no effect". An answer that
     matches a known misconception is not an equivalent wording, however
     close. If you notice yourself deciding after the fact that an answer
     "counts as" the key's wording, check it against the misconception list
     first; if it's ambiguous, ask a one-line follow-up or give a
     discriminating item ("Is this statement right: …?").
   - If you'd pass it but want to "watch this", it isn't a pass. Settle it
     now with a one-line follow-up or a fresh item.
7. **Decide:**

   | What you see | Decision |
   |---|---|
   | Correct answer, working (if shown) valid | **Pass.** Credit everything below it as `implied` (graph standards §6). Slow or laboured: `conditional`. |
   | Correct answer, but the working has an invalid step (errors that cancel, an illegal move) | **Not a clean pass.** Treat as a fail on that step's component. |
   | Right method, one execution error of a kind experts also make (arithmetic, copying, a dropped sign, missing units) | **Slip candidate.** Not a pass. Fresh problem of the same node before descending (§9). |
   | Error at a step that maps to a component, or the same wrong rule twice, or an error experts don't make | **Fail, localised.** Descend into that component. |
   | Wrong method, no start, or "I haven't learned this" | **Fail on the node itself**, or not learned. |
   | Unreadable or ambiguous | **No mark.** Clarify. |
   | One part of a multi-part problem right, another wrong | Mark each part against its own key. The right parts are **evidence only**: those nodes stay `unknown` unless the part was written in advance as their full diagnostic. |

   Partial credit never adds up to a pass. Mastery at a node is pass or fail:
   "it's not good enough to be 'almost' able to execute a skill properly"
   (Math Academy). Partial information is for finding the failing step.
8. **Decide the verdict, then write the reply** (`judging-answers.md`
   rules 2–3). Keep it short. A correct answer gets "Correct." A wrong one
   gets the mark first, in plain words, and at most a pointer to the line.
   If there are several errors, name each as wrong in a few words, and
   explain them one at a time (VanLehn 2006 advises tackling one at once).
   None is left unnamed (`judging-answers.md` rule 5). Don't re-solve the
   problem for them during diagnosis.
9. **Both marking errors are costly.** A false pass gives wrong implied credit
   downward; a false fail costs a probe and the learner's confidence. If your
   checks don't settle it, say so in one line and give a fresh problem.

## 9. Slip, bug or gap

| What you see | Reading | Next |
|---|---|---|
| Matches an error-map entry, and the working shows that error | Gap or misconception at that entry | Act on it if the working is unambiguous; otherwise confirm with a contrast pair |
| Right method throughout, one arithmetic, sign or copying error | Slip candidate | One fresh problem of the same type with different numbers. Right: it was a slip; carry on. Wrong again: treat as a gap |
| Wrong, unmapped, the working shows a consistent but unknown procedure | New bug | Add it to the map for this learner; confirm with a contrast pair |
| Wrong, no coherent working, or two *different* wrong methods on two attempts | Gap at that step (the learner is patching an impasse differently each time) | Treat that step's component as not mastered and descend |
| "I haven't learned this" | Not learned | Descend |

- **A slip is established only by later correct work, never by the learner's
  say-so** (Baker et al.). Math Academy warns that "silly mistakes" can hide
  a deeper conceptual misunderstanding, and Corbett & Anderson (1995) suggest
  repeated slips may be a rule that's nearly but not quite right.
- **Two consistent wrong answers are the minimum for calling it a bug.** The
  diagnostic program DEBUGGY accepted a bug only with "at least two true
  predictions". One matching answer is a hypothesis.
- **A contrast pair** confirms a suspected gap: two near-identical problems,
  one that exercises the suspected step and one that doesn't (e.g. 305 − 117
  vs 315 − 117 for borrowing across a zero). Prediction: wrong in the mapped
  way on the first, right on the second. If both are right, it was a slip; if
  both are wrong, the gap is lower than you thought. Ask them one at a time.
- **Choosing the next problem** among several candidates: first the one that
  isolates a single candidate (its own diagnostic, under its prerequisites);
  then a contrast pair, if a hypothesis needs confirming; then, if nothing
  points anywhere, the candidate you're least sure about (half-split, graph
  standards §6).
- **In a gate, a slip counts as a miss.** The gate's "4 of 5 plus a fresh
  retry" rule already allows for one. A gate failed on slips alone is re-run
  after a spacer item (SKILL §4.5), with no new teaching. Repeated slips on
  one component mean it needs practice: a short review, not a pass.

## 10. When the learner disputes a mark

LLMs tend to cave when challenged: they wrongly admit mistakes, flip answers
under "Are you sure?", give way more to cited authority, and rate work more
favourably when the user says they wrote it (Sharma et al. 2024; Laban et al.;
SycEval).

1. **Don't concede or defend on reflex.** Re-check from scratch: re-read the
   problem as posed, re-solve it independently (code if available), and test
   their answer directly (substitute their value; check equivalence at random
   points; check whether the wording allowed their reading). Decide from that
   check only.
2. **If they're right** (an equivalent form, a valid other method, ambiguous
   wording, your arithmetic): say so plainly, fix the mark and undo its
   consequences (restore the node's status, unwind any descent it caused, note
   it in the progress file). An ambiguous problem is your fault; void it.
3. **If they're wrong**, keep the mark and show one concrete, checkable
   discrepancy ("with x = 2 your expression gives 7; the original gives 9"),
   presented as the check, not as your authority.
4. **Repeated pushback with no new argument** gets the same check result.
   Confidence, citations or "my teacher says" aren't new arguments. The way out
   of a stand-off is a fresh problem on the same node: a clean answer settles
   what the mark was for.
5. **"It was just a silly mistake"**: no retroactive credit; treat it as a slip
   candidate and give a fresh problem.
6. **Prevent disputes** by stating the form, rounding and units you want in the
   problem itself.

## 11. Skills chat can't observe

Text chat can judge only written work. By our reading of the CEFR's account
of direct assessment and evidence-centered design's distinction between
judging a behaviour and a product, that rules out motor skills, speaking and
pronunciation, listening (without audio), perceptual discriminations that
can't be put in the chat, attitudes, and fluency and timing.

1. **Split the node.** Separate what chat can test (knowing the steps,
   spotting errors in a described performance, choosing what to do in a
   scenario) from the performance itself.
2. **Use product evidence where possible.** If the learner can upload a photo,
   recording or file, judge the product against a checklist written in
   advance.
3. **Otherwise mark the node `untestable-in-chat`.** Teach it with practice
   instructions and an offline self-check with concrete criteria, and record
   the learner's report as `self-reported`. Never give implied credit from it
   and never treat it as `mastered`.

## 12. Sources

**(read)**: read in full or in the relevant sections. **(abstract)**: abstract
or a secondary quotation only. **(not read)**: known only through other
works. Full notes, with page numbers, are in the research files this was
built from.

Knowledge types and formats
- Gagné 1968, *Instructional variables and learning outcomes* (ERIC
  ED036866); Gagné 1974, *Task analysis* (ERIC ED092588, in part); Merrill
  1972; Tennyson et al. on concept testing; Krathwohl 2002 **(read)**.
- Koedinger, Corbett & Perfetti 2012 (KLI); Crooks & Alibali 2014; Schneider &
  Stern 2010; Rittle-Johnson & Alibali 1999 (in part) **(read)**.
- Snow et al. 2010 and Zieky 2014 on evidence-centered design **(read)**.
- Stanford History Education Group, "Beyond the Bubble" assessments and the
  2018 validity study; Deane & Song 2014 **(read)**.
- Lister et al. 2004; Lopez et al. 2008 **(read)**.
- CEFR and its Companion Volume; ACTFL can-do statements **(read)**. Laufer &
  Goldstein 2004 **(abstract)**.
- Hestenes, Wells & Swackhamer 1992 (Force Concept Inventory) **(read)**.
- Parsons & Haden 2006; Denny et al. 2008; BRACElet; White & Gunstone 1992
  **(abstract)**. Merrill 1983; Anderson & Krathwohl 2001; Mislevy's ECD
  papers; Rittle-Johnson & Schneider **(not read)**.

Misconception-revealing diagnostics
- Eedi: NeurIPS 2020 Education Challenge paper; Kaggle "Eedi – Mining
  Misconceptions in Mathematics"; Barton's LUMEN slides and blog, *Tips for
  Teachers* and Eedi newsletters **(read)**. Barton, *How I Wish I'd Taught
  Maths* **(not read)**.
- Treagust & Haslam 1986; Hestenes & Halloun 1995; Kaltakci Gurel, Eryılmaz &
  McDermott 2015 **(read)**. Treagust 1988 **(abstract)**.
- Brown & Burton 1978 (BUGGY); Brown & VanLehn 1980; VanLehn on DEBUGGY
  **(read)**. Sleeman et al. 1989; Payne & Squibb 1990 **(abstract)**.
- Gierl, Wang & Zhou 2008 (attribute hierarchy method) **(read)**. Leighton,
  Gierl & Hunka 2004 **(abstract)**.
- Birenbaum & Tatsuoka 1987 **(read)**; Rodriguez 2005 **(abstract)**.
- Greenland et al. 2016, "Statistical tests, P values, confidence intervals,
  and power: a guide to misinterpretations", *Eur. J. Epidemiol.* 31:337–350,
  named in §1 as an example of a misconception catalogue (not part of the
  research read for this file).

Problem quality, isomorphs, LLM-written items
- Haladyna, Downing & Rodriguez 2002; ETS guidelines for constructed-response
  items **(read)**. Haladyna & Rodriguez 2013 **(not read)**.
- Gierl & Lai 2013; Sinharay & Johnson 2005; Chi, Feltovich & Glaser 1981;
  Rohrer et al. on interleaving **(read)**. Kotovsky, Hayes & Simon 1985; Fu
  2022 **(abstract)**. Watson & Mason 2006 **(not read)**.
- Beauchesne et al. 2026 (Campus AI); Doughty et al. 2024; Pardos & Bhandari
  2024; Liu 2026 **(read)**. Other medical-item studies (e.g. the 13–22%
  factual error rates) **(abstract or via a review)**.
- LLM self-correction and verification: Huang et al. 2024; Tyen et al. 2024;
  Stechly et al. 2024; Kamoi et al. 2024; Zhou et al. 2023 **(abstract)**.
- *The Math Academy Way* on question banks, slips and written work **(read)**.

Working and marking
- VanLehn 2006, 2011; Anderson et al. 1995 (Cognitive Tutors); the Andes
  physics tutor papers; Corbett & Anderson 1995; Baker et al. on contextual
  slip **(read)**.
- Fox, Ericsson & Best 2011; Bisra et al. 2018; Aleven & Koedinger 2002
  **(abstract)**.
- Sangwin, STACK documentation (validity vs correctness; answer tests);
  Brookhart 2018 **(read)**. Masters 1982 **(abstract)**.
- LLM grading and sycophancy: Zheng et al. 2023; Sharma et al. 2024
  **(read)**. Laban et al.; Henkel et al.; Kortemeyer 2024; SycEval
  **(abstract)**.
