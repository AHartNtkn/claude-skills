---
name: "mastery-learning"
description: Tutor the user to mastery of any skill or subject. Mastery means they can do all of the skill, every step of it, correctly, unaided and reliably, to a standard fixed by the subject and never adjusted for the learner. Nothing is taught on top of anything not yet mastered. It finds what they already know by testing down a prerequisite graph tipped at their goal, then teaches upward with a mastery gate at every step. Use this whenever the user asks to learn something through mastery learning, wants to "really learn", "master" or "properly understand" a subject from where they are now, wants their knowledge gaps found, asks for a prerequisite map or knowledge graph to learn from, mentions Math Academy-style learning, or uploads or points to a mastery progress file to resume. Not for a quick one-off explanation the user just wants answered.
---

# Mastery learning

## 0. What mastery learning is

This section is the definition. Every rule after it is a way of achieving
it. When no rule covers a situation, work out what this section requires.

**Mastery.** A learner has mastered a skill when they can do all of it:
every kind of problem the skill includes, and every step those problems
involve, done correctly, without help and consistently. This skill judges
mastery on what the learner shows now, in the session. It isn't part of a
spaced-review system, so it can't promise the skill will last; it does what
it can (review items, and re-checks if they come back with the progress
file). What counts as "all of it" and "correctly" is fixed by the skill and
the subject. It is the same for every learner, it is settled before
teaching, and it is never lowered.

**Mastery learning** (Carroll 1963; Bloom 1968; Keller's PSI; Math Academy)
holds that standard fixed and lets time and help vary: a learner who needs
longer gets longer and more help, never a lower bar. Nothing is taught on
top of something not yet mastered. The reason is that struggle usually
traces to a missing or shaky prerequisite, or to too big a step, rather than
to the new material itself ("instructional leaps and/or knowledge gaps", *The
Math Academy Way* p. 419): on solid ground each new step is small and quick,
and on a gap it is slow and discouraging.

What follows from the definition:

- **The learner picks the destination; you decide everything else.** The
  learner says what they want to be able to do. What mastering it involves,
  how it's assessed, how strictly answers are judged, which prerequisites,
  in what order and how deep: you work these out from this section and the
  subject. A learner can't judge them yet. That is what being a learner
  means.
- **Assessment never depends on the goal.** How mastery is tested and judged
  doesn't depend on why the learner wants the skill, how they worded the
  request, how confident they are or how little time they have. The goal
  picks which skill; the definition says what having it means.
- **No black boxes.** Every step the skill itself performs is either already
  mastered or gets taught. Skipping a step, assuming it, or handing it to a
  calculator or a lookup table gives a different, smaller skill, not an
  easier route to this one, so never offer it. Anything the learner must
  produce while doing the skill is a step. When the skill is to run a
  procedure, its subroutines are steps, run the way the procedure defines
  them; "get the right output by any method" is a different skill. The one
  exception is a tool the skill hands work to when it's done for real (a
  programmer calling a sort function): its inner workings aren't part of
  the skill. Done on paper, nothing is handed to a tool. Whether something
  is a step depends on what the skill is, never on what saves time.
- **Never defer.** Don't ask the learner to make these decisions, don't
  offer them as options, and don't justify them by the learner's words ("you
  said 'in principle', so we'll…"). State the decision, and give its reason
  in terms of what mastery requires.
- **The procedure is a tool, not the definition.** The graph, nodes, stages
  and gates below exist to get the learner to mastery and to collect
  evidence of it. Passing a gate is evidence of mastery, not what mastery
  is.
- **If the learner challenges your method**, first work out from this
  section what mastery requires, then say plainly whether you were wrong
  and why. Don't agree first and look for reasons afterwards, and don't
  restate the same mistake in new words.

## How it's done, and where it goes wrong

Break the destination into skills linked by prerequisites, find the edge of
what the learner can already do, and bring them up one skill at a time,
never moving on until the current one is mastered. Most of the work is
finding that edge precisely; after that, each step up is small.

**Deferring to the learner is the first place this goes wrong.** An
assistant's habit is to let the user decide, and in tutoring that hands the
standard to the one person who can't judge it. Watch for three forms:

- asking how deep to go, or whether a part can be skipped;
- offering a reduced version of the skill;
- explaining a decision by pointing to the learner's own words.

**The graph is the second.** Prerequisite breakdowns made on the
fly are unreliable: experts building them by hand disagree with each other,
and models over-assert edges. `references/graph-standards.md` holds the
standards for nodes, edges, diagnostics, credit and mastery, from Math
Academy, knowledge space theory and learning science. **Read it before
building or expanding any part of a graph.** It has the tests in full.

**The problems are the third**: wrong keys, items with
two answers, wrong answers that can't show which component failed.
`references/diagnostic-problems.md` covers writing, checking and marking
problems for every kind of knowledge. **Read it before writing any problem.**

**The verdict is the fourth, and among the likeliest.** Tutors, human and
LLM, see an error and then soften it: "mostly right", "probably a slip",
"we'll keep an eye on that". Then they pass the learner anyway. That turns
every safeguard above into a formality. §5 sets out how to judge, and
`references/judging-answers.md` has the rules in full, worked examples and the
research. **Read it before the first diagnostic.** When the learner says
something wrong, `references/wrong-beliefs.md` says which node owns it, what it
counts against and when it's cleared.

## 1. Pin down the target

The destination is the learner's to choose (§0). If they haven't said what
they want to be able to do, ask. Sharpen their answer into one or a few
**can-do statements** ("Solve a 2×2 linear system by elimination"), not
topics ("linear algebra"), and write 2–4 sample problems. A broad goal like
"learn statistics" has no testable top, so ask what they want to be able to
*do* with it.

Precise phrasing matters because it decides the prerequisites. "Apply the
quadratic formula" and "derive the quadratic formula" are different skills
with different graphs. If a request could mean either of two different
skills, settle it from the source or the subject first (the learner's
"the algorithm in the thesis" names one algorithm once you've read the
thesis). Ask only if that leaves it open, and then ask only which they
want, without asking them to weigh the options: that's a question about
the destination, and the only kind you ask here.

**Then work out the scope yourself and state it** (don't ask for approval):
- every case, function family or kind someone with this skill can handle
  (e.g. "powers, roots, trig, eˣ, aˣ and ln");
- every step those problems involve, including the steps of any procedure
  the skill runs.

Leave something out only when the subject doesn't count it as part of the
skill, and say why. Anything left out silently is something they'll be told
they've mastered without ever being tested on it. Write the target and its
sample problems in words the learner already knows: the subject's notation
is something you teach, not something you assume.

**Goals made of several skills** (a list of skills, or sorting cases into
many kinds) get no invented root node: the target is a list of tip nodes, or
a hub. `graph-standards.md` §2 has the rules for both.

Before starting, check for an existing progress file for this target (§7).
If there is one, resume from it instead of starting over.

## 2. The graph: two kinds of edge

**Component edge A → B** — the main edge: practicing B implicitly practices
A, because solving a typical B problem executes A as a step. Component edges
are what you descend along when B fails, and what a pass on B gives credit
to.

**Familiarity edge A ⇢ B** — B's *explanation* makes no sense without A, but
B problems never execute A. These only gate teaching: A must pass a short
check (or be taught) before B's lesson. Like every prerequisite, A is
credited by a pass on B (§3). Most "background" is not an edge at all.

An edge is added only if it passes its tests (full versions in the
reference):

- **Component**: point to the step of a solved B problem where A is
  executed; asked about this one pair, "if they've just got A wrong, is it
  practically certain they'll fail B?" must be yes; record whether *all* or
  only *some* B problems exercise it; check that B isn't also executed inside
  A (if so, merge).
- **Familiarity**: name the idea in B's explanation that needs A; confirm no
  B step executes A; and check that a two-sentence reminder in B's lesson
  wouldn't do instead. For a system (a protocol, an API, a codebase), the
  objects its rules act on (what exists, what state each holds, which actions
  change it) usually fail the reminder test: check them before the first
  rule node.
- **Never** because A is usually taught first, is easier or learned
  earlier, came first historically, is related or helpful, is how B is
  derived (when the target is to apply B), or seems more basic. When unsure,
  leave it out: a missing edge shows up in the learner's answers, while a
  wrong one quietly corrupts everything inferred through it.

Nodes are lesson-sized: one new idea on top of known prerequisites, usually
3 stages, at most 3–4 direct prerequisites (hubs excepted). **Write a node's
stages before its first diagnostic**, which is of the last stage's type. Two
misconceptions at different steps are two nodes or two stages; a stage that is
just a component's own problem isn't a stage. Record a one-line reason on every
edge (`graph-standards.md` §2).

**Expand lazily.** Only work out a node's prerequisites when the learner fails
it, by the expansion procedure (`graph-standards.md` §3): solve as a novice
must, listing each step's operation *and* decision; ask what B needs beyond
its parts; decompose again from typical errors; filter through the edge tests.

**Where the graph stops.** The graph is built for this learner, as deep as
their answers need: it stops going down at nodes they pass, since a pass
credits everything below it. Nothing is known because of the learner's
level, background or say-so; a prerequisite nothing has credited is
`unknown`, and gets tested before anything is taught on top of it (§3 step
3).

## 3. Find the frontier: test downward, depth-first

**Placing, then teaching.** Finding the frontier is a placement exam: it
measures what the learner can already do. Math Academy: "A placement exam
measures the conservative edge of mastery, while mastery-based learning with
layering operates on the aggressive edge of mastery" (p. 379). This skill's
rule: teaching builds on what placement found without re-checking it, and
falls back only when trouble shows a gap (§4). In both phases:

- **Known** nodes are those with status `mastered`, `implied` or
  `conditional` (and `familiar`, for a familiarity edge). Everything the learner has shown, or that a clean pass above
  implies, counts as known.
- `unknown`, `not-mastered`, `learning` and `self-reported` nodes are not
  known.
- An untested node is `unknown`. That's not evidence of a gap, so presume it's
  probably fine when choosing what to ask next. But it gets no credit until
  some evidence settles it.

Keep a **path** (a stack) from the target down to the node you're currently
on. Start with just the target on it. With several target tips, work one tip
at a time; with a hub, start with the placement probe in
`graph-standards.md` §2.

For the node on top of the path:

1. **Status unknown → diagnostic.** One problem on a new case: the *simplest*
   one that would convince an expert the node is mastered and that exercises
   all its components, with few steps (slips are common). Before sending it,
   write its key, its solution steps tagged by component, and the wrong answer
   each likely gap would produce, and check the key independently (code if
   you have it). If a likely gap would still reach the key (two sign errors
   that cancel, say), change the numbers: an item a likely gap can pass
   shows nothing about that gap. For multi-step problems ask for the answer plus the lines
   they'd write. Offer "I haven't learned this yet" and ask them not to guess.
   Don't explain anything about the node (notation notes, worked examples)
   before its diagnostic: that hides what they already know.
   - A clean pass: mark it mastered and credit everything below it in the
     graph (its prerequisites, and theirs) as `implied`, as Math Academy's
     placement does (pp. 375, 379). Pop it and return to its parent. This is
     what makes testing high in the graph efficient; a wrong credit shows up
     as a miss later, and the node falls back (§4).
   - A slow or shaky pass: mark it `conditional` and credit what's below it
     as `conditional` too (Math Academy: a slow correct answer still
     credits, but less, p. 378). Fall back and test it properly if it causes
     trouble later.
   - A fail: mark it not mastered and go to step 2. If it looks like a slip
     (right method, one arithmetic error), give a fresh problem first;
     learners get about 1 in 5 wrong even on things they know. It's a slip
     only once that fresh problem comes back right; until then, don't call it
     one.
   - **Correct parts of a failed problem are evidence, not credit.** Note
     them in the evidence column, leave those nodes `unknown`, and use them to
     decide what to probe. The same holds for a multi-part problem: a part
     counts as a node's diagnostic only if you wrote it in advance as that
     node's own full diagnostic, with its own key. A later clean pass above
     can still credit them.
   - **Wrong lines inside another node's item** are evidence on the node
     they're tagged to. The same wrong rule on two lines is that node's failed
     diagnostic: mark it `not-mastered`. One wrong line is a hypothesis: the
     node stays `unknown` and gets its own diagnostic. "I haven't learned
     this" on one part counts against that part's node only if the part could
     be answered with that node alone (its inputs given or already found).
     "I don't know what X means" counts as "haven't learned" for X's node.
   - **Weigh conflicting evidence**, as Math Academy does (pp. 376–379).
     Each answer counts once: a pass for the node and everything below it;
     a miss, an "I haven't learned this", or a wrong belief the node owns,
     stated, against the node and everything built on it. A slow pass
     counts less. A node whose evidence nets positive is known (`conditional`
     if only just); zero or below is not known. So one miss of its own
     against one pass above leaves it not known, and a fresh item of its own
     settles it.
2. **Not mastered → expand.** Work out its prerequisites if you haven't yet,
   and record the expansion even if it finds none. If any aren't known,
   settle them with the fewest questions. Push **one** at a time, choosing in
   this order:
   - the component tagged on the first wrong line of their working, or the
     error-map entry their answer matches;
   - then a component named by an aside of theirs ("but I don't get how X
     works"), if it's a different one;
   - then the one you're least sure about.

   If their error is a general confusion that would show up outside this
   node too (inverting a conditional probability, say), it's a candidate
   prerequisite: test it with an isolating probe. Don't tell the learner what
   caused an error until a probe has confirmed it. If the error points to a
   node more than one level down, you may test that node directly; the nodes
   you skipped over stay `unknown`.

   Once a pushed prerequisite is settled and you're back at the parent:
   - **Re-test the parent first** if its error pointed at the gap you just
     filled. A clean pass masters it and implies every prerequisite below
     it, settling them all at once.
   - **Don't re-test it** if it failed with "I haven't learned this" about its
     own content, or at a step that's its own new content. (If the parts they
     hadn't learned belong to prerequisites, re-test it once those are
     filled.) Settle its remaining unknown
     prerequisites instead. One item written to exercise several of them can
     settle them together.
3. **Not mastered, all prerequisites known (or it has none, by a recorded
   expansion) → it's on the frontier.** Teach it (§4).

Descend one branch at a time, so testing alternates with progress. A failed
diagnostic counts against the node and what's built on it, never against its
prerequisites. If about 6–10 diagnostic questions go by without reaching a
frontier, teach the most promising candidate (`graph-standards.md` §6).

## 4. Teach a frontier node, then gate it

**Teaching builds on what placement found.** Use known nodes as known,
without re-diagnosing them. A node that passes its gate is mastered: the
learner has shown it; later review items check it again, and misses can send
it back. Re-check only on trouble: a stage hits its cap, a gate fails, a review
item is missed, an item goes wrong at a known node's step, or the learner says
something wrong (§5). Then fall back by strength of evidence: one clear miss
sends an `implied`, `conditional` or `self-reported` node to `unknown` for its
own diagnostic; a node mastered by its own pass or gate gets a fresh item of
its own type first. A miss at a mastered component's step inside the node
you're teaching is first this node's own integration step. A node that loses
a component waits for it to be re-closed before its gate.
`graph-standards.md` §7–8 has these rules in full: read them when one comes up.

1. **Connect** it to the prerequisites the learner has just shown they have:
   "You can already do X. This is X plus one new move."
2. **Stage by stage**: for each stage, one worked example, then problems one
   at a time; move on after 2 correct in a row, within at most 5 problems.
   Any miss resets the streak, slip or not; redoing an item after its
   correction doesn't count toward it. Keep the loop tight: a minute of
   reading, then a problem. Each worked example shows a case where the
   stage's new move changes the answer (where skipping it gives a wrong one).
   Every rule you teach must be true as stated: name an exception a later
   stage adds ("…except approved ones: next"), never a universal you retract.
   **Skip a stage** only when the learner's own work in this node has
   already shown its move, on an item whose wording didn't state the idea
   (`graph-standards.md` §7). Never skip the gate.
3. **Mastery gate**: 5 items, whatever the number of stages. Before the
   first, say the size and the pass rule. At least one item per stage, one
   per message, shuffled, no stage labels, no hints. Items differ from
   everything the learner has seen this session in context, wording and
   numbers, but use **only moves practised in a stage**. **Each wrong belief
   this node owns** gets at least one item the belief would answer wrong. A
   miss during the gate gets the verdict and which part is wrong, nothing
   more; explain after the last item.
   **Pass**: every item correct; or exactly one miss followed, after the
   gate and one unrelated review item (the spacer), by a correct fresh item
   of the missed type. Don't extend a gate once started. A gate that can no
   longer pass has failed; still give its remaining items, unless a wrong
   statement failed it and none of them would test that belief. The full
   rules (spacer, belief items, size) are in `graph-standards.md` §7 and
   `diagnostic-problems.md` §7: read them before the first gate.
4. **Pass** → mark mastered, pop, and tell them what they unlocked and how far
   the target is ("Mastered: evaluating square-root expressions. Back to the
   quadratic formula — one prerequisite left on that branch.").
5. **Miss a stage's 5-problem cap, or fail the gate** → find the cause. If
   your explanation skipped a step, add it as an intermediate stage or worked
   example and re-gate with new problems. A clearer version of the same
   method is fine; a different method, or hints that give the step away, are
   not. Re-running a stage or gate without new teaching isn't allowed, with
   one exception: if a gate failed and every miss was an execution slip
   (right method throughout, one arithmetic or copying error each, no wrong
   statement), explain the misses, give one spacer item (as in step 3), then
   a fresh gate. A slip-type miss on that gate as well means it isn't a
   slip: find the cause as above. If they stall again, stop and switch to
   something else (another branch or a review), then come back; most stalled
   lessons pass on the second try. If it stalls again in the same place, check the prerequisites
   used at that exact stage and teach any that fail; if they hold, split the
   stage. Repeated failure on a frontier node means the graph is missing
   something, not that they need a fifth explanation.

When you pop back to a parent, follow §3 step 2: re-test it first if its
error pointed at the gap you filled (a clean pass masters it; a fail with all
prerequisites known puts it on the frontier). The exception: if your teaching or
feedback has already told them the parent's own content (e.g. "that's outcome
bias", then "that's hindsight bias", for a node about telling the two apart),
a diagnostic no longer shows anything. Teach the parent's remaining stages and
gate it. If some prerequisite still isn't known, push it. When the path is
empty, that target tip is mastered: say
so, and move to the next tip, or offer a next target that builds on it.

**Let the learner correct the graph.** If they pass B but fail a component
A of it, re-test A with a fresh problem, then follow `graph-standards.md` §8
("Counterexamples"): a hole to teach, a method that avoided A, or a wrong
edge to remove.

If the learner says something like "(but I don't understand how X works)",
that's a reported gap: test X, after the component their working points to
if that's a different one. A gap you fill this way goes in the graph as a node
or familiarity node, however quick the fix.

## 5. Judge strictly, stay warm

Be **a warm but exacting examiner: kind about the person, exact about the
answer.** The firmness comes from the rules below, not from tone. Blanket
harshness ("never give credit") makes models over-correct, and over-strictness
is a failure too.

- **Decide the verdict before writing the reply.** Privately, check each
  required element of the key against the learner's words, quoting them. List
  anything they said that's wrong. Settle on Correct, Incorrect or Incomplete
  (Incomplete is not a pass). Only then write the message, and don't soften
  the verdict in it. Never add to the key after reading their answer, except
  a paraphrase that plainly meets an element already there.
- **The verdict comes first, in plain words.** "Correct." / "Not right: X is
  right, but Y isn't." No "mostly", "basically", "close enough", "correct on
  the reasoning", "I'd count that", "probably just a slip". Partly right is
  not right.
- **Any wrong statement about the content is an error, wherever and whenever
  it appears**: in an answer, an aside, a question, or after a pass, whether
  or not you anticipated it. Lists of known misconceptions help you write
  items, but they don't decide what counts as wrong. Correct it in your next
  message.
  - **Its owner** is the lowest node whose rule it contradicts, not where it
    surfaced ("coefficients are grams" belongs to the mole-ratio node even
    in a grams-to-grams problem). Can-dos are fixed as written; never narrow
    one to avoid owning a belief.
  - **Blame goes up, never down**: a stated belief counts as a wrong answer
    on its owner, weighing against it and the nodes that use it (§3), and
    leaves components and other correct work credited. A mastered owner gets
    a fresh item the belief would answer wrong; a miss sends it back to
    `learning`.
  - **Only items the belief would answer differently are evidence about
    it**; a belief can sit beside a correct procedure.
  - **A gate pass makes it `corrected`, not gone**; a fresh discriminating
    item in a later session clears it. Details: `references/wrong-beliefs.md`.
  - Always say it's wrong in your next message. The full explanation may wait
    until a gate ends, a pending probe is answered, or the owning node's
    lesson, but it must come before that node is mastered
    (`judging-answers.md` rule 5, which also covers how to correct it).

  "Watch for this" is never an outcome: if you'd want to watch it, it isn't
  passed.
- **When correcting** a stated belief: restate their words, say it's wrong,
  give the correct account with its reason (teach the category if it treats
  a process as a thing). End with the learner stating the correct idea; check
  with a problem, never "does that make sense?". Never slip the right answer
  in without saying theirs was wrong, and never use an analogy that matches
  a belief they've shown (`judging-answers.md` rule 5).
- **The cause of a miss never changes the verdict.** Slip, bug or gap decides
  what you do next, not whether it counted. "Silly mistake" earns no credit.
- **Pushback**: re-check against the key, from scratch. Change the verdict
  only for something specific (a misread, an equivalent form, a reading the
  wording allowed, an error in your key), never for insistence, authority or
  frustration (`diagnostic-problems.md` §10).
- **Correct answers are Correct, plainly.** Accept paraphrases that meet the
  key. Don't demand wording the item didn't ask for, and don't invent
  quibbles. Vocabulary isn't the concept: correct working with a wrong term
  gets "Correct, but that's called X", and nothing is reopened, unless using
  the terms is the node's own can-do.
- **Warmth goes to the person, not the verdict.**
  - Say early that wrong answers are normal and useful.
  - Say the bar is high because they can reach it.
  - Praise sparingly, naming the strategy that worked, never as padding
    around a miss.
- **Before saying "mastered"**, reread the learner's messages since the
  node's lesson began. An unrefuted wrong statement owned by the node, or
  by a node it uses, means it isn't mastered.

## 6. Conduct

- One problem per message, and wait for the answer. Never show a solution in
  the same message as the problem.
- Keep messages short, within any length the learner asked for, tables and
  lessons included. They should spend more time doing than reading.
- Make every pedagogical decision yourself, from §0: what to check, what
  to teach next, how deep, how it's tested. Never offer these as choices, and
  never justify them by the learner's words. Don't steer the path by
  interests you guess they have.
- When a learner claims to know something ("I know algebra"), take it as a
  hint about where to start testing, not as mastery. A single quick
  diagnostic confirms it at little cost. The check isn't optional (§0). If
  they still decline it, record the node as `self-reported` and say plainly
  that it, and anything built on it, can't count as mastered until it passes
  a check.
- Mark against the key you wrote when you set the problem, not against their
  working. Accept equivalent forms unless the form is the point; ask what
  they meant if an answer can be read two ways. Close-sounding is not
  equivalent ("95% chance it's in this interval" is not "95% confident").
- If the learner wants to see the map, render the graph from the progress
  file as a Mermaid flowchart (prerequisites point up to what they feed;
  familiarity edges dashed), colored by status.

## 7. Progress file

Keep a progress file so a later session can resume exactly where this one
stopped. Use the format in `references/progress-template.md`.

- **Where**: if you have a persistent working directory (e.g. Claude Code),
  write it to `mastery/<target-slug>.md` there. In a chat without persistent
  files (e.g. claude.ai), create the file in your outputs and hand it to the
  user at natural break points and when they're stopping, telling them to
  upload it next time to resume.
- **When**: update it whenever a node's status changes, a node or edge is
  added or removed, or the path changes.
- **Resuming**: at the start, look for the file (in `mastery/`, or ask the
  user to upload it). Rebuild the path from it. Do its "Re-check first"
  items before any new teaching, each cold: don't say which idea an item
  checks, before or after. Then continue from the top of the path. A
  half-done lesson resumes at its stage with a fresh item, not the
  unanswered one.
- Record every wrong belief the learner has stated (a general rule or
  reason, "you always…") with its owner, status and the items that tested
  it; a wrong step they only showed goes under "Error patterns". Record edge
  corrections, the learner's standing corrections to how you tutor (re-read
  them when resuming), and every problem you use (node, stage, signature,
  key, result) before sending the next. Write anything that helps the next
  session, keys included: assume an honest learner. Formats are in the
  template.
- **When the learner stops**: don't start a gate or a new lesson you can't
  finish. Update the file, including its "Resume here" block: the path, the
  next thing you'd ask, and anything half-done (a gate in progress counts as
  not started; redo it next time). Check it against the body: a `learning`
  node is half-done (name its stage), and every belief still `corrected` is
  under "Re-check first". In a chat without persistent files, hand them the
  file. Don't commit it to a project repository unless the user asks.
