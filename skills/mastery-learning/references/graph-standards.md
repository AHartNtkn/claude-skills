# Standards for building and testing the knowledge graph

Read this before you build or expand any part of a graph. These rules keep an
on-the-fly prerequisite breakdown from going wrong, which is the most common
way this kind of tutoring fails.

Why the rules are strict:

- **Experts disagree.** Five expert teachers who built structures for the same
  50 high-school maths items agreed on which items were harder, but their
  structures were "not as consistent as one might expect or hope" (Kambouri
  et al. 1994). Our own re-analysis of published expert-elicited structures
  (the Dowling datasets) gives pairwise agreement of about κ ≈ 0.3–0.5, with
  experts differing more than twofold in how many prerequisites they assert.
  ALEKS treats any expert structure as only a "first draft" to be refined with
  student data.
- **Annotators and models do worse with loose criteria.** Annotators labelling
  concept-prerequisite pairs agree only moderately (κ ≈ 0.3–0.7 across
  datasets), even on a loose "does A help you learn B?" question. LLMs asked
  that question say yes too often, apparently because concepts from one domain
  all look related (Yang et al. 2024). A company that hand-builds physics
  graphs says LLM-made graphs "tend to be very bad" (Physics Graph).
- **Experts leave things out.** Experts describing their own skill omit much
  of what they do, especially decisions: about a third to three-quarters of
  decision steps in surgical task-analysis studies (Yates, Sullivan & Clark
  2012).
- **Wrong edges do more damage than missing ones.** A wrong edge corrupts
  every inference drawn through it; even a small rate of wrong "yes" answers
  strongly distorts an expert-elicited structure (Schrepp & Held 1995). A
  missing edge only makes the structure less informative (Falmagne et al.
  1990).

A model building a graph is in the expert's position and has all of these
failure modes. So every node and edge must pass explicit tests, every edge
records why it exists, and every edge is a hypothesis the learner's answers
can overturn.

Sources are at the end, with how directly each was checked.

## Contents

1. Two kinds of edge
2. What a node is
3. Procedure for expanding a node
4. Edge tests
5. Diagnostic problems
6. Choosing what to probe, and reading the answers
7. Teaching a node and the mastery gate
8. Checking the graph while you teach
9. Failure-mode checklist
10. Sources

---

## 1. Two kinds of edge

**Component edge A → B** (the main edge): practicing B implicitly practices
A. Solving a typical B problem executes A as a step. This is what Math
Academy calls *encompassing*.

- Used for **descent**: when B fails, B's component skills are where to look.
- Used for **credit**, like every prerequisite: a pass on B credits A (§6).
- Gates teaching: B is not taught until its components are mastered.

**Familiarity edge A ⇢ B**: B's *explanation* doesn't make sense without A,
but solving B problems never executes A. Example: "Compute a definite
integral with the Fundamental Theorem of Calculus" needs "interpret a definite
integral as accumulated area", or the procedure is meaningless; but the
problems themselves never compute a Riemann sum or an area any other way.
Another, from Math Academy: a proof that replaces Av with λv uses eigenvectors
"but this does not actually provide practice calculating
eigenvectors/eigenvalues".

- Gates teaching: A must be passed before B's lesson. Math Academy unlocks a
  topic only when every prerequisite has been passed, including ones the topic
  merely needs familiarity with.
- A's check can be lighter than a full mastery gate: one or two problems at
  the level B's explanation uses. (This is our adaptation, not Math Academy
  practice.) If A was never learned, teach it as a node.
- **Credit**: a pass on B credits A, as it credits every prerequisite below
  B (§6). If B is already mastered, its familiarity prerequisites needn't be
  tested.
- Not a descent path for a failed B diagnostic, unless the learner's error
  shows the misunderstanding (e.g. they can't say what their answer means).

Why two relations. They differ in where to look when B fails and in what
B's lesson needs first, not in placement credit. Math Academy keeps a
prerequisite graph ("what you're ready to learn next") separate from an
encompassing graph ("how your work on later topics should trickle back to
award credit to earlier topics"), and reports that running review credit
along prerequisites gave "a lot of incorrect repetition credit trickling
down". That split governs its review credit; its placement diagnostic passes
positive credit from a correct answer to all of a topic's prerequisites
(*The Math Academy Way*, pp. 375, 379), and so does this skill's placement.
The older hierarchy literature also separates the two directions: "prediction
downward and learning facilitation upward … are not necessarily completely
correlated" (Resnick & Wang 1969).

Familiarity edges carry the higher bar (§4.2): each must name the idea in B's
explanation that needs A. Don't force a component edge where the step test
fails, though: "prerequisites are often not fully encompassed", especially in
higher-level and proof-based material (Math Academy). What is *not* an edge
is "helpful background" that names no specific idea.

## 2. What a node is

A node is one skill, stated as a **can-do statement**: a verb phrase with a
checkable outcome. State what the learner can *do*, never what they *know
about*. Gagné: "one must carefully record statements of 'what the individual
can do,' and just as carefully avoid statements of 'what the individual
knows.'"

Each node has:

- **2–4 sample problems**, written before any edges are chosen. They pin down
  the node's scope; edges are judged against them (Metacademy uses a node's
  goals the same way). Make them differ one feature at a time (numbers,
  representation, which quantity is unknown); comparing variants exposes
  components a single problem hides (Smith 1972; Koedinger & Nathan 2004).
  If you can't write a concrete problem with a checkable answer, the node is
  mis-specified: rewrite it. (For concepts, principles, texts, writing and the
  like, "checkable" means a key of 1–3 features a correct answer must contain,
  written in advance; see `diagnostic-problems.md` §2.) DLM requires nodes to be "observable and
  measurable", and rejects ones that "only occur within the student's mind".
  Two nodes may not share a sample problem; if they would, merge them.
- **Stages**, usually 3 (Math Academy's "knowledge points": "typically it's
  three is the ideal, sometimes four", with two or five only "in extreme
  cases"; Physics Graph's topics have a median of 3, and 84% have 2–4).
  - Stage 1 is the simplest, "vanilla" case. Each later stage adds one
    twist, a harder case or variant; the last may combine them.
  - A stage that is just a component's own problem in this node's wording
    isn't a stage of this node: write down the decision it adds beyond the
    component, or drop it. Two misconceptions that show up at different
    steps are two nodes, or at least two stages that each target one, both
    covered by the gate.
  - Each stage's rule is true as stated. When a later stage adds an
    exception, the earlier stage names it as coming ("…except approved
    vault transactions: next stage"). A real session taught "a stale
    transaction can't go ahead; create a new one" at stage 2, planning the
    exception (approved ones still execute) for stage 3: it taught the very
    belief its own placement item was built to detect.
  - Each stage has one worked example, and its own **key prerequisites**: the
    earlier nodes actually used at that stage, which may be several levels
    down.
  - Together, the stages must cover every problem type a learner "could
    reasonably be expected to solve if they truly know the topic" (Math
    Academy).
  - **Write the stages before the node's first diagnostic.** The diagnostic
    is then of the last stage's type (§5), so a pass is evidence for the whole
    node, not just its first case. In test runs, a tutor that planned stages
    later diagnosed only stage 1's type and would have credited the rest
    untested.

Size and shape rules:

- **Learn-as-a-unit.** If part of the node is useful on its own, split it. If
  two nodes only make sense learned together, merge them (Metacademy).
- **One new idea.** Once its prerequisites are mastered, a node must be
  learnable in one step. If teaching it needs two new ideas at once, split it
  or add the missing node. Knowledge space theory assumes learning proceeds
  one item at a time ("learning smoothness"), and its authors stress the item
  set must be built to make that true. When ALEKS finds items learners rarely
  master from a ready-to-learn state, its first suspect is a missing
  intermediate item.
- **Similar grain size.** A node should be "a single concept or skill", "of a
  similar grain size to the surrounding nodes", and no edge should be "an
  overly large leap in complexity" (DLM). When one is, insert a node between,
  asking "What do learners need to know to progress from Node A to Node B?"
- **Lesson-sized.** About 2–5 practice problems per stage, roughly 10 in all
  (a Math Academy lesson is "somewhere in the ballpark of 10 questions"). More
  than about 5 stages means split. One trivial stage with no standalone use
  means merge it into a neighbour.
- **Apply and derive are different nodes.** They have different
  prerequisites, and "most concepts which depend on the theorem don't actually
  depend on the proof" (Metacademy). Math Academy: "just because a topic is
  introduced in a course, doesn't mean the proof/derivation is also within
  scope".
- **Facts cluster, skills chain.** Hierarchies of dependency hold for
  intellectual skills, not for verbal information (White 1974). Group facts
  that must be known together into one node rather than chaining them.
- **Match pace to the learner, not node size.** Too-fine steps cap a fast
  learner: "the curriculum would be too granular relative to their
  generalization ability … thereby creating a ceiling effect" (Skycak). Math
  Academy keeps topic size fixed and varies the number of practice problems.
  If a learner breezes through, cut practice to the 2-in-a-row minimum and
  move on; don't re-plan the graph mid-lesson.

### Targets that are several skills

Some goals aren't one skill with prerequisites under it. Two shapes need their
own rules; test runs showed tutors improvising "family" and "capstone" nodes
whose edges failed the step test.

- **A list of tips.** "Trace recursive functions, write them, and handle
  nested lists"; "read p-values, confidence intervals and ratio measures".
  Record the target as a list of tip nodes. Don't create a root node to hold
  them, and don't invent edges between tips; add an edge between two tips
  only if it passes §4 on its own. The goal is reached when every tip is
  mastered. Work one tip at a time, starting with the one the others build
  on (if any), else the one closest to what the learner said they want.
  Record the reason for the order in the progress file.
- **A hub: sorting cases into many kinds.** "Spot the 12 common fallacies in
  an op-ed"; "identify the tense of a verb"; "classify these organisms". The
  hub's components are each kind (a concept node, tested with the concept
  formats in `diagnostic-problems.md` §2) plus the hub's own skill of choosing
  between kinds in mixed material. A hub is exempt from the fan-in limit
  (§3 step 8). Add a grouping node between the hub and some kinds only when it
  has a skill of its own, such as telling two confusable kinds apart, with
  that skill as the edge reason. "These are all causal fallacies" is
  relatedness, not a skill.
  - **Start with a placement probe, not one diagnostic.** No single problem
    exercises a dozen kinds, so "the simplest convincing problem" doesn't
    exist. Give a short set (one or two messages) sampling the kinds, weighted
    toward the misconceptions you'd expect and including near-miss sound
    cases. The probe places the learner; it masters nothing. Kinds handled
    correctly in it stay `unknown` with the evidence noted, and get a quick
    diagnostic of their own later.
  - **The hub is mastered** when every kind is mastered or implied and a
    final mixed set, in the target's own format, passes as a gate.

## 3. Procedure for expanding a node

Do this when a node fails and you need its prerequisites. Do it in your own
reasoning; show the learner only the outcome.

1. **Write the sample problems and the stages** (§2) if the node doesn't have
   them yet.
2. **Solve one sample problem step by step, as a novice must.** For each step
   write down:
   - the operation performed;
   - the **decision** made there: the alternatives, the criterion for choosing
     among them, and the cue that triggers it;
   - how the result is checked.

   Experts omit most of their decisions unless asked for them explicitly; one
   structured task-analysis interview recovered more than several experts'
   free accounts (Clark et al. 2012; Clark et al. 2008).
3. **Look for what B needs beyond its parts.** Ask: if the learner could do
   every component separately, what else would solving B require (choosing
   which component when, ordering them, combining results)? That is B's own
   new content, not a prerequisite edge. Make sure B's stages teach it; if it
   is large, split it out as an intermediate node. Learners who can do both
   halves of a two-step problem often still fail the whole (the "composition
   effect", Koedinger & McLaughlin 2016; "integrative" knowledge components,
   KLI).
4. **Decompose a second time, independently**, from a different angle: the
   other sample problems, and the errors learners typically make on B and what
   each error reveals they can't do. Do it without looking at the first pass,
   so it isn't anchored on it. Task analysis needs three to four experts to
   capture most of a procedure, interviewed "separately to avoid premature
   consensus" (Yates et al. 2012; Clark et al. 2008).
5. **Cross-edit the two passes** for what's missing *and* for "the fewest steps
   necessary for a novice" (Clark et al. 2008). Take the union of candidates.
   If the learner's errors so far show two different misconceptions at two
   different steps, those are two candidate nodes, not one: merging them
   leads to telling the learner one cause explains errors it doesn't.
6. **Filter every candidate through the edge tests** (§4). Expect most to fail.
7. **Remove indirect edges.** If A is only exercised through some other
   component C of B (A → C → B), record A → C, not A → B. Keep A → B only if
   B also uses A directly at a step of its own; long-range uses like that
   belong on the stage where they occur.
8. **Check fan-in, per node and per stage.** More than 3–4 direct
   prerequisites means B is probably several nodes, or some candidates are
   indirect. Math Academy's curriculum director: "three or four is probably I
   start getting feeling uncomfortable when it's anything more than that." If
   every stage needs three or four key prerequisites, "this is feeling like
   cognitive overload". Split B or insert an intermediate node. A hub
   (§2, "Targets that are several skills") is exempt; DLM's maps average about
   2.2 incoming connections per node.
9. **Record each edge with its reason**: the step it's executed at
   (component) or the idea in the explanation that needs it (familiarity).
   This is mandatory here (in Metacademy it's optional), because the reason is
   what the learner's answers are checked against. An edge whose reason you
   can't state concretely is probably spurious. Record an edge whatever its
   prerequisite's status: "they've mastered it anyway" is not a reason to
   leave an edge out, and a missing edge breaks credit and remediation later.
   Record the expansion even when it finds no prerequisites, so the node's
   frontier status rests on something written down.
10. **Self-review** before using the expansion. Rate each item met / partially
    met / not met, and fix anything not met:
    - Each new node: essential to the target; distinct from its neighbours
      (it extends its predecessor and isn't duplicated); a single skill of
      similar grain size; observable.
    - Each edge: passes §4; origin simpler than or similar to the
      destination; no overly large leap; has a stated reason.

    The node criteria are DLM's; the rating scale is from I-SMART, a sister
    project of the same team. Neither rubric checks necessity; that's ours.
11. **Validate the graph** after any change: no cycles; every edge points at
    the node you meant; no gaps (a prerequisite of a planned node that is
    neither mastered nor in the plan). Math Academy runs "maybe like a hundred
    validations"; without them, editing was "like playing Russian roulette
    knowledge graph edition".

## 4. Edge tests

### 4.1 Component edge A → B — all of these must pass

1. **Point to the step.** In a solved sample B problem, point to the step where
   A is *executed*. Not "A is the idea behind this step": the learner actually
   does A there. No step, no edge.
2. **Failure implies failure.** Ask, about this single pair: "Suppose a
   learner has just got A wrong. Is it practically certain they will also fail
   B, assuming no slips or lucky guesses?" This is the question knowledge space
   theory uses to elicit prerequisites from experts (the QUERY procedure;
   Falmagne et al. 1990). Ask it one A at a time; answers about sets ("if they
   fail A₁ and A₂ …") are "less reliable". Its authors warn that "practically
   certain" "may vary from one day to the next", which is why test 1 comes
   first. The same idea from Skycak: "if a student solves problems in the
   'post'-requisite topic, does that mean we can be reasonably sure they truly
   know the prerequisite topic? … is the prerequisite really a component skill
   here that we're sure the student is practicing?" And Achieve the Core's
   Coherence Map defines its arrows as "a student who cannot meet A is not
   likely to be able to meet B".
3. **Coverage.** Is A executed in *every* typical B problem (`all`) or only
   in some (`some`)? Record which; for `some`, note which kind of B problem
   exercises it. Coverage tells you which B problems can show a gap in A,
   for descent and for writing items.
4. **Direction.** Is B executed inside A's problems? If that holds too, A
   and B overlap: merge or re-scope them. Run this per stage of B too: if one
   of B's stages is just A's problem in B's wording, either write down the
   decision the stage adds beyond A or drop the stage. Otherwise A's evidence
   will be used to skip that stage, and B's beliefs about it will be filed
   under A. Prerequisite datasets that models
   learn from allow two-way and transitive edges, and models confuse "is a
   kind of" or "is part of" with "is a prerequisite of" (TutorialBank;
   Graphusion). So check direction explicitly.
5. **Alternative methods.** If B can be done by method M1 *or* M2, neither
   method's components are required for B. Decide which method you will teach
   this learner, record that choice on the node, and take components from that
   method only. Don't take the union of both methods' prerequisites (knowledge
   space theory models these as alternative prerequisite sets). Math
   Academy's director of curriculum makes a similar point: whether a topic
   assumes a prerequisite "depends on a particular pedagogical goal (you
   could have multiple topics on the Pythagorean theorem if you want the
   ability to achieve both goals)" (Alex Smith,
   x.com/ninja_maths/status/1961807483535569159). Don't test a skill through
   a method the learner may never have used: Math Academy notes a student
   "might know how to do long division just fine but not be familiar with
   the "box model" approach" (p. 411). (Its remedy there is not to test that
   material at all; this skill's is to test it in a method the learner
   uses.)

### 4.2 Familiarity edge A ⇢ B — all of these must pass

1. **Name the idea.** Name the specific claim or step in B's *explanation*
   that is unintelligible without A.
2. **Not executed.** Confirm A fails test 4.1(1): no step of a B problem
   executes A. (If one does, it's a component edge.)
3. **Reminder test.** Would a two-sentence reminder inside B's lesson cover
   it? If yes, put the reminder in the lesson and don't add an edge. Math
   Academy often puts such a refresher "within B itself". (Using it to *avoid*
   an edge is our choice; Math Academy keeps the edge too.)

**Systems.** When the target is the rules of a system (a protocol, an API, a
codebase, an institution's procedures), its object model (which objects
exist, what state each holds, which actions create or change each) is a
familiarity prerequisite of every rule node about those objects, and a
reminder won't cover it. Check it with a short item ("after X, which of the
two accounts changed?") before the first rule node. In a real session the
tutor ruled out "what a vault is" by the step test alone; three nodes later
the learner asked "what is the actual difference between the two?"


### 4.3 Not grounds for any edge

- **A is usually taught before B.** Teaching order isn't evidence of
  dependency. Nine of ten algebra textbooks teach equations before story
  problems, though students find story problems easier (Koedinger & Nathan
  2004). Learners' pass/fail patterns largely mirror the order they were
  taught in, so a standard hierarchy statistic "validated" a shuffled order
  almost as well as the designed one (Phillips & Kane 1974). Curriculum order
  *is* a reasonable hint about what a conventionally schooled learner already
  knows (ALEKS's assessment uses it that way), so use it at most to choose
  what to probe first.
- **B is harder than A, or is usually learned later.** Order of acquisition is
  weaker than dependency: stages can be "increasing complex, but not in a way
  that necessitate acquisition of one before another" [sic] (cited in Thompson &
  Nash 2019). DLM's own arrows encode acquisition order, so don't import
  DLM-style ordering as an edge test.
- **A came first historically**, or B was developed from A.
- **A helps motivate B, is related to B, or "mutually reinforces" B.** Record
  it as see-also if useful, not as an edge (Metacademy).
- **A is how B is derived or proved**, when the target is to *apply* B.
- **A particular textbook or explanation assumes A.** That's a property of the
  resource, not of the skill (Metacademy). Exception: if you have *chosen*
  that method for this learner (§4.1(5)), record the edge as belonging to that
  choice.
- **A seems more formal or basic than B.** Experts' sense of what's "easier"
  is unreliable, and subject experts specifically tend to treat the
  formal/symbolic version as a necessary prerequisite of the applied one
  (Nathan & Petrosino 2003).
- **A is something nearly everyone can do** (basic arithmetic, reading). Such
  skills look like prerequisites of everything (Resnick & Wang 1969). Add the
  edge only if A is executed at a specific step and is plausibly not yet
  mastered.

**When an edge is borderline, leave it out** (Metacademy: "err on the side of
conservatism"). The learner's answers will reveal a missing edge (§8). A
wrong edge is harder to notice and does more damage, because every conclusion
drawn through it inherits the error. When an edge is refuted, retract
everything you inferred through it.

**Conservatism is about doubtful edges, not unexpected ones.** If the step
test finds A executed in B, keep the edge even when A looks unrelated or comes
from much earlier material: "the rational roots theorem, synthetic division,
and polynomial factoring might not seem relevant but it's actually necessary
to compute eigenvalues of 3x3 matrices" (Math Academy).

### 4.4 Worked example

Example — some edges for the target "Solve ax² + bx + c = 0 with the
quadratic formula":
- Component, all: evaluate an expression with a square root (every problem
  with real solutions takes √(b² − 4ac)).
- Component, some: rearrange into standard form (only when the equation
  isn't given that way).
- **Not** an edge: factoring quadratics (usually taught first, but applying
  the formula never factors); completing the square (how the formula is
  derived, but applying it doesn't practice it). If the target were "derive
  the quadratic formula", completing the square *would* be a component.

## 5. Diagnostic problems

This section says *which* problem to ask for a node. How to write it, check
its key and mark the answer is in `diagnostic-problems.md`; read that before
writing any problem. In particular, write the key, the solution steps tagged
by component, and the error map *before* asking (its §1 and §3), and run its
pre-flight checklist (§5).

- **The simplest problem that would convince an expert the node is mastered,
  and that exercises all its prerequisites.** This is Math Academy's rule.
  - It must be of the node's most advanced problem *type*, which is the last
    stage's type (write the stages first, §2): "we can't place a student out
    of a topic if they only know how to do the simpler cases".
  - It should not be the most complicated *instance*: "the more complicated a
    question, the higher the likelihood that a student might make a silly
    mistake".
  - Exercise as many of its components as one short problem can, so a
    likely gap shows up as a wrong answer. Where `some`-coverage components
    can't all fit, note which ones it exercised.
- **A new case, a short free response, and a key written in advance.** For
  quantities, the key is the answer and its acceptable forms; for concepts,
  principles, texts and the like, it is the 1–3 features a correct answer must
  contain (see the format table in `diagnostic-problems.md` §2). Free response
  by default; multiple choice only in the cases in `diagnostic-problems.md`
  §4, always with a reason in the learner's own words. Not true/false, not
  essays, not "do you know X?" ("Learners have a tendency to massively
  overestimate self-reported knowledge", Math Academy.) Skycak, trying an LLM
  as a tutor, had to correct it away from essay and true/false questions.
- **Wrong answers that point somewhere.** Choose the instance so that each
  likely gap or misconception gives a different wrong answer, and none gives
  the right one (`diagnostic-problems.md` §3). For multi-step problems, ask
  for the answer plus the lines they'd write.
- **Few operations.** Free response doesn't prevent slips: in ALEKS data the
  median item is got wrong by about 1 learner in 5 who knows it, and slips
  concentrate on easy items and on items with several arithmetic steps (Cosyn
  et al. 2013, 2021).
- **No untested side-skills.** The problem shouldn't depend on skills outside
  the node's own subtree; otherwise a failure doesn't tell you which skill is
  missing (competence-based knowledge space theory).
- **Not answerable by copying** from anything you just showed them, and not
  guessable from context clues ("you need to force me to pull the information
  out of my head, not just transcribe", Skycak's correction to an LLM tutor).
- **Offer "I haven't learned this yet" during diagnosis, and keep it
  low-stakes.**
  - ALEKS added its "I don't know / I haven't learned it yet" button because a
    wrong answer can't be trusted (it may be a slip). Learners rarely use it on
    things they know, so it is stronger evidence than a wrong answer; people
    avoid it when the stakes feel high. Math Academy's placement diagnostic
    and Physics Graph have one too.
  - Ask the learner not to guess, and to skip anything they can't do fairly
    quickly (Math Academy: "Skip questions you can't solve quickly (3 minutes
    max)").
  - **Not during lessons.** There, a stuck learner goes back to the worked
    example, and after several minutes stuck on a step submits a best guess
    and studies the worked solution. Math Academy has no such button outside
    the diagnostic: in a lesson "the information that a student needs to
    solve the problem should always be there" in the worked example, and on
    quizzes students abuse the button, sometimes because "underconfident
    learners may underestimate their ability and give up too early"
    (pp. 464–465).
- **One problem per message.**

## 6. Choosing what to probe, and reading the answers

**Placement first, then teaching.** Finding the frontier is a placement
exam. Math Academy: "a student really has a 'zone of mastery' that is bounded
below by a conservative edge of mastery and above by an aggressive edge of
mastery. A placement exam measures the conservative edge of mastery, while
mastery-based learning with layering operates on the aggressive edge of
mastery" (*The Math Academy Way*, p. 379). The rules for each phase below
are this skill's.

- **What counts as known.** Known means `mastered`, `implied` or
  `conditional`. This is the learner's knowledge profile: in knowledge space
  theory, a state that contains every prerequisite of everything in it. The
  frontier is the nodes not known whose prerequisites all are (KST's "outer
  fringe"; Math Academy p. 212).
- **Inference, not assumption.** A clean pass raises the node and
  everything below it. A wrong answer counts against the node and what's
  built on it, never against its prerequisites (Math Academy's plus-minus
  balance, p. 379; the ALEKS likelihood update).
  - An untested node is `unknown`: no credit, but no evidence of a gap
    either. Math Academy credits nothing on a zero balance, and ALEKS leaves
    "uncertain" items out of the state and fast-tracks them later.
  - The graph is built for this learner, as deep as their answers need. It
    stops going down at nodes they pass.
- **Weigh conflicting evidence.** Math Academy "carefully weight[s] positive
  and negative evidence against each other" in a plus-minus balance at each
  topic: a correct answer adds to the topic and its prerequisites, a wrong
  one subtracts from the topic and its post-requisites, and a slow correct
  answer adds less (pp. 376–379). Here each answer counts once: a pass for
  the node and everything below it; a miss, an "I haven't learned this", or
  a stated wrong belief the node owns, against the node and everything built
  on it. A node whose evidence nets positive is known; if it only just nets
  positive it is `conditional` (Math Academy's "conditionally completed",
  p. 377); at zero or below it isn't known. One miss of its own against one
  pass above leaves it not known; a fresh item of its own settles it.

**What to probe.** The skill's descent is depth-first: test the target; on a
fail, expand it and test one component; continue down that branch. Within it:

- Pick the next component in this order:
  1. the component tagged on the first wrong line of their working, or the
     error-map entry their answer matches (`diagnostic-problems.md` §8–§9);
     if a hypothesis needs confirming, a contrast pair does it;
  2. a component named in an aside of theirs ("but I don't get how X works"),
     if it differs from (1);
  3. the one you're least sure about (closest to 50/50): ALEKS's
     "half-split" rule; a costlier information-based rule did no better.
- **A misconception may live below the node.** If the error is a general
  confusion that would show up outside this node (inverting a conditional
  probability; believing values pass back without `return`), test it as a
  candidate prerequisite with an isolating probe that leaves out the node's
  own content.
- **Don't tell the learner the cause before a probe confirms it.** "That's
  exactly what's going wrong" followed by a probe they pass costs trust.
- **Skipping levels.** If the evidence points at a node more than one level
  down, you may test it directly; the intermediate nodes stay `unknown`, not
  `not-mastered`.
- Make the first question one the learner can reasonably attempt; a
  hopeless opener costs motivation.
- Keep it short: ALEKS's predictions barely improve after about 10 questions,
  and learners tire. If the descent passes about 6–10 diagnostic questions
  without reaching a frontier, teach the most promising frontier candidate
  and continue testing later.

**A clean pass on B** marks B `mastered` and credits every prerequisite
below it (along both kinds of edge, and on down) as `implied`, unless that
node's own evidence nets otherwise (§6, "Weigh conflicting evidence"). Math
Academy's diagnostic does the same: "A correct answer increases the
plus-minus balances of the answered topic and its prerequisites (and their
prerequisites, and so on)" (p. 379).

Implied credit is reliable but not certain. Human learners who solved a
question had also solved its expert-defined prerequisites about 94% of the
time (Cui et al. 2026). The checks in §8 catch the rest.

**Correct parts of a failed problem give no credit.** They are evidence,
noted in the evidence column; the nodes stay `unknown` and still get their
own diagnostic, which can be short. In test runs, every tutor that credited
parts of a failed problem later relied on that credit, and in one case it
recorded a misconception as mastery. A part of a multi-part problem counts
as a node's diagnostic only if it was written in advance as that node's own
full diagnostic, with its own key and error map.

**A slow, laboured or shaky pass**: mark B `conditional`. Proceed as if it's
known, but at the first sign of trouble with it, fall back and test it
properly. Credit what's below it as `conditional` too: on Math Academy's
diagnostic a slow correct answer "still gives the student positive credit,
but the slower the student is to solve the problem … the smaller the amount
of credit" (p. 378), and that credit flows to prerequisites (p. 379). Math
Academy treats topics that "just barely" place out as "conditionally
completed" (p. 377): given tasks on the assumption they're known, with a
fall back if the student struggles. A `conditional` node that causes trouble
gets a lighter check rather than a full lesson.
A pass you have doubts about marking (you'd note "watch this") is not a
pass. Settle the doubt with a follow-up or a fresh item before recording
anything (`judging-answers.md`).

**A fail on B** is weak evidence on its own:

- Don't conclude more than "B is not yet mastered". A fail counts against B
  and everything built on it, never against B's prerequisites. Math Academy
  propagates an incorrect answer only to "the answered topic and its
  post-requisites".
- ALEKS, with a validated structure, weights a correct answer about seven
  times as heavily as a wrong one (update factors about 35 versus 5; 50 for "I
  don't know"). Learners get about 1 in 5 wrong on items well inside what they
  know, and answers are noisiest right at the frontier.
- So **never fix the frontier on a single wrong answer.** If the wrong answer
  looks like a slip (right method, one arithmetic error), give a fresh problem
  before descending. `diagnostic-problems.md` §9 has the slip / bug / gap
  table. When the descent settles on a frontier node F (F failed, all its
  prerequisites known), F's own lesson is the confirmation (§7).

**Returning to a parent.** Once a gap below a failed node is filled, give the
node a fresh diagnostic of its own before teaching it. Its failure may have
been entirely that gap: a clean pass marks it `mastered`; a fail puts it on
the frontier. Re-test it first when its error pointed at the gap you
filled: one clean pass masters it and implies every prerequisite below
it. If it failed by "I haven't learned this", or at its own new
content, settle its remaining unknown prerequisites instead, with one item
that exercises several where you can. If your teaching or feedback has
already told the learner the parent's own content, a diagnostic shows
nothing: teach its remaining stages and gate it.

**A wrong statement after a pass.** If the learner later says something that
contradicts a mastered node's content, it counts as a wrong answer on that
node (§6, "Weigh conflicting evidence"). Correct the belief at once. After
one other item, give a fresh item the belief would get wrong; a miss sends
the node back to `learning` (`judging-answers.md` rule 5).

## 7. Teaching a node and the mastery gate

- **Teach only frontier nodes**: not yet known, every component and
  familiarity prerequisite known (§6), and the node's expansion recorded (§3
  step 9).
- **Teaching works on the aggressive edge** (§6):
  - Build on known nodes without re-diagnosing them.
  - A gated node is mastered on what the learner showed; later reviews check
    it again, and a miss reopens it. No retention is promised: the skill
    isn't a spaced-repetition system.
  - Re-check only on trouble (a stage cap, a failed gate, a missed review, a
    wrong statement).
  - Fall back by strength of evidence. One clear miss sends an `implied`,
    `conditional` or `self-reported` node back to `unknown`, for its
    own diagnostic; teach it if that fails. A node mastered by its own pass
    or gate gets a fresh item **of its own type** first (on its own, not
    inside the node you're teaching, and not straight after your correction:
    one other item first), and becomes `learning` on a second miss.
  - If the node you're teaching loses a component (a miss or a wrong
    statement takes it below known), push the component. Its re-close item may come
    inside this lesson; this node's gate waits until it's re-closed.
  - Math Academy prunes low-confidence credit "quickly" and strong credit
    slowly (pp. 377, 417, 448). ALEKS counts items as learned
    "temporarily" until progress assessments confirm them.
  - In ALEKS elementary maths, for the median topic, 93% of attempts to learn
    it from the ready-to-learn set ended in mastery (10th percentile 83%;
    Cosyn et al. 2013). Math Academy cites learners being "about 3-4x as
    likely" to master a topic on their frontier than beyond it.
  - Gagné's group tested downward to find missing prerequisites, then taught
    upward; 18 of 20 learners then solved a task only 3 of 10 untaught
    controls solved (Gagné 1970).
  - Fill only gaps that block the target. Meanwhile teach target-side nodes
    that don't depend on a gap: Math Academy starts students on course topics
    that don't depend on their missing foundations (p. 304), and for a
    university-level student calls front-loading all missing background "a
    mistake" (p. 457).
- **Connect** the node to the prerequisites just shown: "You can already do X.
  This is X plus one new move."
- **Stage by stage.** For each stage: one worked example, then problems one at
  a time. Pass the stage on 2 correct in a row within at most 5 problems
  (Math Academy's lesson rule; Physics Graph uses the same loop). If they
  don't get there within 5, stop the lesson (failure steps below) rather than
  adding problems indefinitely. Any miss resets the streak, slip or not;
  redoing an item after its correction doesn't count toward it. Each worked
  example shows a case where the stage's new move changes the answer, and
  every rule taught is true as stated (§2).
- **Skipping a stage**: only when the learner's own work in this session has
  already shown that stage's move done correctly, on an item of that stage's
  type in this node (its diagnostic or an earlier stage), whose wording
  didn't state the stage's key idea. A prerequisite's item doesn't count:
  in round-4 testing, a yearly-interest stage was skipped on a
  repeated-growth item whose stem said "worked out on whatever the balance
  is", and the learner's "same as simple interest" belief surfaced only in
  the gate. One correct instance is enough, and a later stage's move covers
  the earlier stages it contains. When unsure, give the stage's first
  practice item with no worked example. Otherwise it gets its worked example
  and 2 in a row. A
  fast learner gets fewer problems (the 2-in-a-row minimum), not fewer
  stages. Never skip the gate.
- **Tight loop.** About a minute of reading, then a problem; repeat. Not a wall
  of explanation followed by a batch of questions. Skycak's correction to an
  LLM tutor: "too much information at once. My eyes are glazing over".
- **Mastery gate at the end:** fresh, mixed problems across the stages,
  free-response, no hints. Details in `diagnostic-problems.md` §7.
  - **Size: 5 items, told to the learner before the first.** Don't extend a
    gate once started; a failed gate is handled by the failure steps below.
    (v8 allowed 3 all-correct items for small nodes. With a 10% slip rate
    that fails a real master 27% of the time, against 11% for 5 items with
    one retry, and catches no more non-masters, so it was dropped.)
  - At least one item per stage, written from per-stage item models,
    shuffled without stage labels, and different from everything the learner
    has seen in context, wording *and* numbers. Items use **only moves
    practised in a stage**: new structure is not freshness.
  - **Every wrong belief the learner has stated that this node owns** gets at
    least one item that the belief would answer wrong. A gate that someone
    holding the belief could pass can't show the belief is gone. This is
    driven by what this learner said, not by a catalogue.
  - The gate's introduction may restate the answer format; it never teaches a
    new case (a case first explained in the gate's intro hasn't been
    practised). No hints; if they ask for help, help, and count the item as
    missed.
  - Before counting a miss, re-solve the item; void and replace a defective
    one.
  - **Pass**: all items correct; or exactly one miss followed by a correct fresh item of the missed type, given after the gate
    with one unrelated item in between (so it isn't answered straight from
    the correction). The unrelated item is a review item from a
    known node (§6), preferably a recently mastered one, or else an
    `implied` or `conditional` one so the review also checks it. There is
    always one once anything is known; if nothing is yet, use a short item
    from outside this node, and don't score it.
    It doesn't use the missed step, it's not a rehearsal of that step, and
    it's not a new node's diagnostic (which would derail the descent) or a
    component's own diagnostic. It may double as a belief's later-session
    re-check if it meets both rules. A miss on it is a review miss, not a
    gate miss. That is 5 of
    6, about 85%. Feedback on a miss during the gate is the verdict and which
    part is wrong; the explanation comes after the last item.
  - **A gate that can no longer pass has failed.** Still give its remaining
    items (verdict only): they show whether a miss was isolated. The
    exception: a wrong statement failed it and no remaining item would test
    that belief. Then stop, name it wrong and correct it.
  - Per-unit standards of 85% and 95% beat no standard, and 75% did not (Block
    1972); stricter criteria give larger effects (Kulik & Kulik 1987). Bloom's
    original mastery learning gives no percentage.
  - Read the sequence, not just the count: a late error after early successes
    is worse than an early error followed by successes (Math Academy).
  - This gate checks baseline mastery ("well enough to solve problems
    successfully (and do this consistently)"), not automaticity.
- **If they miss a stage's cap or fail the gate:**
  0. **Slips only.** If every miss was an execution slip (right method
     throughout, one arithmetic or copying error each, no wrong statement),
     no new teaching is needed: explain the misses, give one spacer item
     (the review item from a known node, as above), then a fresh gate. A slip-type miss on that gate too means
     it isn't a slip; go to step 1. (Without this, tutors relabel old
     teaching as "new" to satisfy the no-re-run rule.)
  1. Find the cause. Math Academy: struggle traces to "instructional leaps
     and/or knowledge gaps". Did the explanation skip a step (a leap)? Add the
     missing step as an intermediate stage or worked example, and re-gate with
     new problems. A clearer version of the *same* method is fine; a
     different method is not, unless you also change the node's recorded
     method (§4.1(5)). Never lower the bar with hints that give the step away:
     Math Academy's remediation "keep[s] the bar where it's at", and an
     explanation that "clicks" by avoiding a prerequisite is often "reducing
     the topic to a simpler case".
  2. If they stall again, stop the lesson. Switch to something else (another
     branch, or review) and come back later. About 80% of Math Academy's
     halted lessons pass on the second attempt with no other intervention.
  3. If it stalls again in the same place, review the key prerequisites of
     **the stage where they get stuck** (they may be several levels down). If
     a review fails, teach that prerequisite as a node, then return ("if the
     student fails those remedial reviews, then they will be given the
     corresponding lessons, and so on"). If the prerequisites hold, split the
     stage: "if that's not the issue, it's because you're trying to do too
     much at one time" (Roberts).
  4. Don't keep re-explaining. Repeated failure on a frontier node means the
     graph is missing a prerequisite or a step.

## 8. Checking the graph while you teach

Treat the graph as a hypothesis the learner can falsify. ALEKS's structures
are refined over "a prolonged period of successive revisions"; an on-the-fly
graph should expect revision per learner.

- **Only boundary data tests an edge.** For one learner, an edge A → B is
  tested only when they have one end and not the other. Both passed or both
  failed says nothing about it (Phillips & Kane 1974). Only "passes B, fails
  A" counts against it (ordering theory).
- **Counterexamples: passes B, fails a component A.** Re-test A with a fresh
  problem before believing it; hierarchy tests use two or three items per
  skill to allow for slips. If they fail again, look at how they solved B:
  - **(a) Their B solution did execute A's step.** This is a **knowledge
    hole**: they got through B without fully grasping A. Teach A, and mark B
    `conditional`. Math Academy's default reading: "it is sometimes possible
    to solve questions from a topic despite not fully grasping a prerequisite,
    this indicates the presence of 'holes'".
  - **(b) Their method avoided A.** Record their method on B (§4.1(5)).
  - **(c) A and B are near neighbours** and hard to tell apart. In DLM's
    validation, reversals clustered among the closely spaced top levels, which
    the authors attribute partly to those levels being "closer together
    conceptually" and possibly "not completely distinct". Re-scope or merge
    them.
  - **(d) No reasonable B solution executes A.** The edge is wrong: remove it
    or change it to familiarity, retract any credit given through it, and note
    it in the progress file.
- **A miss at a mastered component's step, inside the parent.** First ask
  whether the parent had to feed the component its input. In round-4
  testing a learner who had just passed "write a pitch on a given letter"
  (6 of 6 on its own items) spelled Eb major as Eb, G, A#: the counting was
  right, but the chord's letter pattern (E, G, B) should have chosen the
  letter. That is the parent's integration step, not the component. Teach
  it with a worked example where it changes the answer, and reset the
  stage streak. To confirm, re-ask with that step done for them (give the
  letters). Count the miss against the component only if a fresh item
  of the component's own type, given on its own and not straight after
  your correction, is also missed. One item can't be both parent practice
  and the component's fresh item: a miss on it can't be attributed.
- **Over-credit from placement.** Expect the placement to be slightly off,
  more often too low than too high (Math Academy p. 447: "slightly behind or
  ahead (but more likely behind)"). Over-credit shows
  up as trouble while teaching. Handle it locally: fall back the
  low-evidence node, teach it if its own diagnostic fails, then resume (§7).
  - If an implied credit fails soon after it was given and B doesn't really
    need that skill (Counterexamples above), the edge is wrong: fix it, and
    withdraw everything credited through it.
  - After a long break, re-test the most recent nodes on the path and fall
    back node by node on what fails. Math Academy peels back a knowledge
    profile gradually through failed tasks, slowly where the evidence was
    strong (p. 417).
- **Nodes that never come apart.** If A and B are always passed and failed
  together across several probes, consider merging them: "If the nodes are
  unique, we should see cases where the mastery status on the two nodes
  differs" (DLM).
- **Difficulty inversion.** If B is plainly easier for the learner than its
  component A, the edge or A's scope is suspect: "if one attribute is
  dependent on another, the former attribute should be more difficult"
  (Thompson & Nash 2022).
- **Frontier failures.** A frontier node should go smoothly; expect roughly one
  in ten to stall anyway. If the learner can do each component separately but
  still fails B, suspect, in order:
  1. B's integration step (choosing or combining the parts) isn't being
     taught: teach it explicitly or split it out (§3 step 3).
  2. A missing prerequisite.
  3. The lesson itself.

  Before changing the graph, rule out the problems: ALEKS traces high slip
  rates mostly to inconsistent or ambiguous problem instances, or to problems
  with many steps.
- **Recently taught nodes failing a later diagnostic is expected.** Passing a
  lesson puts a node on the aggressive edge of mastery; a placement-strength
  problem measures the conservative edge. Review briefly; it isn't a graph
  error. Math Academy: "A placement exam measures the conservative edge of
  mastery, while mastery-based learning with layering operates on the
  aggressive edge of mastery."
- **Credit check.** A skill credited as `implied` that fails falls back
  (§7). If it fails *soon after* the credit, also ask whether B really needs
  it (Counterexamples above): if no reasonable B solution uses it, fix the
  edge, not just the status. If it fails much later, consider forgetting
  first, and re-test B as well.
- **Too easy.** Near-perfect from the start means the node is below the
  learner's level: mark it mastered and move on.
- **Learner asides.** A remark like "(but I don't understand how X works)" is
  a reported gap: test X and descend if needed. Skycak had to explicitly ask
  his LLM tutor to backfill after such remarks.

## 9. Failure-mode checklist

Before expanding a node, and whenever something feels off:

- Edges added because of teaching order, history, relatedness, difficulty, or
  "helpful background" (§4.3).
- Too many edges: experts and LLMs both over-assert. Is fan-in ≤ 3–4?
- Direction not checked; "is a kind of" or "is part of" mistaken for a
  prerequisite.
- Indirect edges recorded as direct.
- Missing decisions: does the decomposition include *choosing* the method,
  not just executing it?
- Missing integration: what does B need beyond its parts?
- Node too big: does it need two new ideas at once?
- The union of alternative methods' prerequisites.
- Credit from a slow or shaky pass recorded as `implied` instead of
  `conditional`.
- Concluding "not mastered" from one wrong answer, especially at the frontier.
- Asking "if they fail A₁ and A₂, will they fail B?" instead of single pairs.
- Graph-edit errors: cycles, edges pointing at the wrong node, gaps.
- Diagnostics that are essays, bare multiple choice, self-reports, or
  answerable by copying or guessing from context.
- Credit taken from correct parts of a failed problem, or from a part that
  wasn't written in advance as that node's diagnostic.
- A worded answer accepted as "equivalent" when it says something different
  from the key, however close it sounds.
- A verdict softened or deferred: "mostly right", "correct on the
  reasoning", "probably a slip", "we'll watch that". A node declared mastered
  while a wrong statement the learner made that it owns stands unrefuted
  (`judging-answers.md`).
- A gate that someone still holding the learner's stated wrong belief could
  pass.
- An analogy that matches a wrong belief the learner has shown.
- A root, "family" or "capstone" node invented to hold a goal made of several
  skills, with edges that fail the step test.
- A node diagnosed before its stages were written.
- A frontier node with no recorded expansion.
- Two misconceptions merged into one node, or one cause claimed for errors it
  doesn't explain.
- A gate resized mid-way; gate items with structure no stage practised; a new
  case taught in the gate's introduction.
- Stages skipped without the learner's own work having shown their moves.
- Teaching a parent without first re-diagnosing it after its gap was filled;
  or re-diagnosing it after your feedback already gave its content away.
- Scope narrowed silently (e.g. leaving aˣ out of "the chain rule"), so the
  learner is told they've mastered something never tested.
- A problem sent without its key, tagged solution steps and error map written
  first; an error map with collisions.
- A key "verified" by rereading instead of a fresh solve, substitution or code.
- A gate item that's a numbers-only clone of the worked example, or a stem
  that names the method.
- Marking from the learner's working instead of your own prior solution;
  counting an equivalent but unrequested form as wrong; crediting a right
  answer reached through an invalid step.
- Conceding a disputed mark without re-checking, or defending it without one.
- Chasing the exact name of a bug after the failing step is already known.
- Several questions in one message; chunks too big, or too thin to support a
  non-trivial question.
- Hints that give the step away; re-explaining instead of checking
  prerequisites.
- Ignoring a learner's "(but I don't understand …)".
- Steering the path by guessed interests ("Don't try to tailor the learning
  path to what you think I'm interested in", Skycak).
- Asking the learner to make pedagogical choices they can't judge ("which
  prerequisite should we check?", "how deep should we go?", "do you need
  the base procedures, or can they be black boxes?"). That's your job
  (SKILL §0).
- Offering a reduced version of the skill: a step it performs skipped,
  black-boxed or handed to a calculator.
- Justifying a scope, depth or assessment decision by the learner's goal or
  wording ("you said 'in principle'") instead of by what mastery requires.
- Asking the learner to confirm the scope instead of stating it.
- Agreeing with a challenge to your method before working out what mastery
  requires.
- Verbosity and praise ("if I do it well then just say 'Correct' and move
  on", Skycak).
- Forgetting the learner's standing corrections between sessions. Keep them
  in the progress file and re-read them; for Skycak, "reminding it of the
  particular critical feedback I had given it in previous sessions" was "the
  game-changing trick".
- Skipping a stage on a prerequisite's item, or on an item whose stem stated
  the stage's idea.
- Relabelling old teaching as "new" to re-run a gate that failed on slips
  (use the slips-only path instead).
- Sending a component back to `learning` for a miss at the parent's own
  integration step, or using one item as both parent practice and the
  component's fresh check.
- Keeping a belief's gate item in the node's usual form when the belief
  doesn't change that form's answer.
- A stage rule that a later stage contradicts, taught without naming the
  exception.
- A system's rules taught before its object model was checked.
- A key that uses a term more narrowly than the learner's field does
  ("transaction" for one kind of transaction).

## 10. Sources

**(read)** means read in full or verbatim from the original. **(abstract)**
means only the abstract or a reliable secondary quotation was available.

Math Academy
- Skycak, *The Math Academy Way* (working draft, 13 Aug 2026), ch. 4, 13, 14,
  16, 21, 29, 30 and the FAQ: key prerequisites and encompassings; selecting
  good diagnostic questions; conservative vs aggressive edge of mastery;
  targeted remediation; why Math Academy doesn't use LLM dialogue **(read)**.
  https://www.justinmath.com/files/the-math-academy-way.pdf
- Skycak, "Optimized, Individualized Spaced Repetition in Hierarchical
  Knowledge Structures" (FIRe; now titled "Hierarchical Spaced Repetition"),
  2023, with 2024 Q&A **(read)**.
  https://www.justinmath.com/individualized-spaced-repetition-in-hierarchical-knowledge-structures/
- Math Academy, "How Our AI Works", "How It Works", "Pedagogy", FAQ **(read)**.
  https://www.mathacademy.com/how-our-ai-works
- Skycak, "How Math Academy Creates its Knowledge Graph", 2024 **(read)**.
- Math Academy Podcast #4 part 2: fan-in limit (Alex Smith), "typically
  three" knowledge points (Jason Roberts) **(read)**. Chalk & Talk ep. 42 (Alex
  Smith); AEI Report Card podcast **(read)**.
- Skycak, "How I Would Go About Learning an Arbitrary Subject Where No
  Full-Fledged Adaptive Learning System is Available", 2024: corrections needed when using
  an LLM as a tutor **(read)**.
- Skycak, "Student bite size vs curriculum portion size" **(read)**.

Other knowledge maps
- Metacademy content wiki, "Editing guidelines" and "Database format" (Grosse
  & Reed): learn-as-a-unit; "need" not "helpful"; optional reason field;
  conservatism; apply vs prove; resource-specific dependencies; transitivity
  **(read)**. https://github.com/metacademy/metacademy-content/wiki
- Dynamic Learning Maps technical manuals (2021–22 YE/IE ch. 2 and 10;
  2022–23, 2024–25 ch. 10): node and connection criteria, review procedures
  **(read)**. Schuster & Swinburne Romine, NCME 2019 **(read)**.
- Swinburne Romine et al. 2025, *Education Sciences* 15(3):365: construction
  questions, I-SMART panel rubric, uniqueness test **(read)**.
- Thompson & Nash, NCME 2019 and *Frontiers in Education* 2022 (doi
  10.3389/feduc.2021.714736): reversals at closely spaced levels **(read)**.
  Chen, Clark & Swinburne Romine, AERA 2015: reversal and over-specification
  tests **(read)**.
- Physics Graph (physicsgraph.com, all pages; Sutherland's Substack; Hecker
  2025): Math Academy-style graph for physics; no published node or edge
  methodology; diagnostic evidence rules **(read)**.
- Achieve the Core Coherence Map: arrow definition **(read)**.

Knowledge space theory and ALEKS
- Falmagne, Koppen, Villano, Doignon & Johannesen 1990, *Psych. Review*
  97:201–224: QUERY wording and its caveats **(read)**. Doignon & Falmagne,
  arXiv:1511.06757 **(read)**.
- Koppen & Doignon 1990; Kambouri, Koppen, Villano & Falmagne 1994; Schrepp &
  Held 1995 **(abstract)**.
- Falmagne, Cosyn, Doignon & Thiéry 2006; Falmagne et al., "Assessing
  mathematical knowledge in a learning space: validity and/or reliability";
  Cosyn et al. 2013 (the 0.93 figure; 19% median slip rate); Doble et al.
  2019; Cosyn et al. 2021 (update weights, "I don't know", 80%/20%
  assessment thresholds); Matayoshi et al. 2021–2025 **(read)**.
- Ünlü & Sargin 2010, *J. Stat. Software* 37(2); R packages `pks`, `kst`,
  `kstMatrix`, `CbKST` **(read)**. The expert-agreement κ figures are our own
  computation on the Dowling datasets in `kstMatrix` (Dowling 1993), not a
  published statistic.
- Cui, Do & Sachan 2026, arXiv:2609.05245: prerequisite satisfaction rate of
  human learners **(read)**.

Instructional design and learning science
- Gagné's derivation question as quoted from his 1968 address (Walbesser &
  Eisenberg 1972, ERIC ED059900); Gagné 1970 final report (ED039611); Resnick
  & Wang 1969 (ED043376); White's six problems via Passmore 1974 (ED099419);
  Phillips & Kane 1974 **(read)**. Gagné 1962, Gagné & Paradise 1961, White
  1973/1974 **(abstract)**.
- Bloom 1968 (ED053419); Block 1972 (ED065605); Guskey 2007, 2010 **(read)**.
  Kulik & Kulik 1987; Kulik, Kulik & Bangert-Drowns 1990 **(abstract)**.
- Clark, Feldon, van Merriënboer, Yates & Early 2008, "Cognitive task
  analysis", *Handbook of Research on Educational Communications and
  Technology* **(read)**. Yates, Sullivan & Clark 2012; Sullivan et al. 2008,
  2014; Clark et al. 2012 **(abstract)**. The often-quoted "~70% of decisions
  omitted" is Clark's estimate extrapolated from about 30% expert recall, not
  a direct measurement; direct surgical measurements range from 34% to 77%.
- Koedinger, Corbett & Perfetti 2012 (KLI); Koedinger & Nathan 2004; Nathan &
  Petrosino 2003; Koedinger & McLaughlin 2016 **(read)**. Smith 1972
  (ED081571) **(read)**.
- TutorialBank; LectureBank; R-VGAE; Liang et al. 2017; Yang et al. 2024;
  Graphusion 2024 **(read)**. These label "learning A helps learn B",
  sometimes by curriculum order or by the union of annotators, which is looser
  than the component definition used here.
