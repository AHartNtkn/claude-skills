# Wrong beliefs: who owns them, what they count against, how they're cleared

Read this when a learner says something wrong (an answer, an aside, a
question), or when a node passes in parts but fails as a whole.
`judging-answers.md` rule 5 covers *saying* it's wrong. This file covers what
the belief does to the graph.

Three bodies of research agree on most of this, and a fourth speaks to one
part:
- cognitive diagnosis models and knowledge space theory;
- intelligent tutoring systems and bug models;
- conceptual-change research;
- Math Academy's credit system, on which way credit and penalties flow (§3).

Where they differ, it's noted.

## Contents
1. What a wrong belief is
2. Which node owns it
3. What it counts against, and what keeps its credit
4. What counts as evidence about it
5. How to correct it
6. When it's cleared
7. Parts pass, the whole fails
8. The round-4 cases
9. Sources

## 1. What a wrong belief is

- **It's a present piece of knowledge, not a missing one.** Diagnosis models
  moved from coding a misconception as "skill absent" to coding it as its own
  attribute that a learner can *have*. The KLI framework treats it as an
  incorrect knowledge component that competes with the correct one.
- **It can sit beside a correct procedure.** Some learners have "mastered all
  the measured skills but possess some of the measured misconceptions"
  (Kuo, Chen & de la Torre 2018). Correct scientific knowledge "suppresses
  but does not supplant earlier intuitions" (Shtulman & Valcarcel 2012).
  Example: a learner computes yearly compound interest correctly and says
  "it's basically the same as simple interest".
- So keep each belief as **its own entry**, not as a lowered node status:
  - their words;
  - its owner and where it surfaced;
  - its status: `open`, then `corrected`, then `cleared`;
  - the items that tested it.

## 2. Which node owns it

- **The owner is the lowest node whose rule the belief contradicts.** Ask:
  "which node's can-do would have to be true for this to be false?" It is
  not the node you were teaching when it surfaced. Every source agrees:
  - In knowledge space theory, a misconception belongs to the skill it
    replaces. A consistent state never holds "both a skill and any of its
    misconceptions" (Stefanutti et al. 2023).
  - Bug models attach a bug to the subprocedure it replaces (Brown & Burton
    1978).
  - Constraint-based tutors file an error under the principle it violates.
  - Skycak's error list for the Pythagorean theorem puts errors such as
    distributing a square root under a separate heading, "Misconceptions
    About Algebra" (justinmath.com, 4 Oct 2023).
- **When you can't tell which rule it contradicts**, a component's or the
  parent's own, probe the component first, with an item the belief would
  answer differently. (When the contradicted rule is plain, no probe is
  needed to assign it.)
  - Wrong: the component owns it.
  - Right: the component keeps its credit, and the belief belongs to the
    parent's step that tells the cases apart.
- **Two statements at two different steps get two owners.** They may share
  one root idea, such as current treated as a substance. If so, record the
  link and probe that shared prerequisite once. Don't assume the link: test
  each statement with its own item.
- **A patch over a missing step.** A visible error is sometimes a repair at a
  dead end left by a missing step (repair theory, Brown & VanLehn 1980). If
  the belief looks like a fix for something the learner couldn't do, also
  test the node that holds that step.
- **Can-dos are fixed as written.** Never narrow one afterwards to avoid
  owning a belief. If no node's can-do covers the idea, the graph is missing
  a node: add it.

## 3. What it counts against, and what keeps its credit

- **Blame goes up, never down.**
  - A stated belief counts as a wrong answer on its owner. It weighs against
    the owner and every node that uses the owner, in the same balance as
    any other answer (`graph-standards.md` §6, "Weigh conflicting
    evidence").
  - It never lowers the owner's components or prerequisites. At most it
    prompts a check of them.
  - Math Academy works the same way: credit flows down to components, and
    penalties flow up to the topics that use the failed one (*The Math
    Academy Way*, pp. 364–365).
- **Correct work keeps its credit.** Example: a learner says "coefficients
  are grams" while converting grams↔moles correctly. The grams↔moles node
  stays credited.
- **A mastered owner is checked again.** After the correction and one other
  item, it gets a fresh item the belief would get wrong; a miss sends it back
  to `learning`. An owner known only from passes above it is weighed the same
  way: one pass above against the belief nets to zero, so it isn't known
  until an item of its own settles it.

## 4. What counts as evidence about it

- **Only an item the belief would answer differently.** Before using an item
  to test a belief:
  - write down the answer the belief gives;
  - check that it differs from the correct answer, by a clear margin.

  Wrong strategies "still obtain" correct answers under some conditions
  (Schmidt 1988). Every misconception Q-matrix codes only the items or
  options where the wrong rule changes the answer.
- **Choose the margin.**
  - Coefficients-as-grams: use substances whose molar masses differ a lot.
  - Simple vs compound: use a long horizon, where they diverge, or ask for
    the interest added in year 3.
  - Moles-only items, equal molar masses and one-period interest change
    nothing, so they prove nothing about the belief.
- **Use the specific wrong answer, and their reasons.** Specific answers
  diagnose far better than right/wrong (Lee & Corter 2011). On at least one
  checking item, ask "why?". Wording like "used up", "runs out" or "same as"
  in an otherwise correct answer means the belief is still there.
- **One observation is a suspicion.** Bugs are unstable: they appear,
  disappear and change form between tests days apart (VanLehn 1982).
  - A *stated* belief is still never a slip. Say it's wrong and record it.
  - An *error pattern* you merely infer gets a second discriminating item,
    in a different setting, before you build a lesson around it.

## 5. How to correct it

- **State, refute, explain.**
  1. Restate their words.
  2. Say plainly that it's wrong, and where.
  3. Give the correct account with its reason.

  Refutation beats teaching the right idea alone (refutation-text
  meta-analysis: g ≈ 0.37, Danielson et al. 2024).
- **Re-teach the correct principle; don't analyse the bug at length.**
  Re-teaching worked as well as remediation built for the specific bug
  (Sleeman et al. 1988).
- **Match the remedy to the belief's size** (Chi 2008, 2013).
  - **One wrong statement**, such as "coefficients are grams": refute it and
    explain.
  - **A wrong model**, giving consistent wrong predictions across items:
    - compare their whole model with the correct one, side by side;
    - refute the core assumption, not each symptom.
  - **A category mistake**, treating a process as a substance ("current gets
    used up"):
    - refuting single statements doesn't fix it;
    - name the category error and teach the right category, e.g. current
      as a flow of charge that is conserved;
    - if no node teaches that category, add one.
- **Say where an idea holds, and test both sides.** If the idea is right
  somewhere, give its range, and give one item where it holds and one where
  it fails. Simple and compound interest are equal over one period. Adding
  resistance does lower the current, in the whole loop. Then give an item
  where the boundary matters.
- **Include one anti-patch item.** A learner can pass with a narrow patch
  ("never write A#") instead of the right rule. The gate needs an item where
  the patch fails, e.g. F# major, whose third really is A#.
- **"Oh, right" isn't change.** Restating your correction isn't evidence;
  only a discriminating item is.

## 6. When it's cleared

- **It becomes `corrected`** when, after your correction, the learner answers
  a discriminating item right in this session: the owner's gate item for it
  or, for an owner that was already mastered, its fresh check item. That
  is not `cleared`.
  - Corrected beliefs are suppressed, not erased.
  - High-confidence errors tend to return after a week (Butler, Fazio &
    Marsh 2011).
  - Refutation effects fade at a delay in some studies.
- **Clear it in a later session**, with a fresh discriminating item in a new
  setting (not the setting of your correction; new numbers alone aren't a
  new setting: change the context, the form, e.g. 23 = −9x − 4, or the
  representation). Put it under "Re-check
  first" in the progress file, and give it before new teaching. Don't say
  which idea it checks: "I'll check that once more shortly" or "here's the
  check I mentioned" turns it into a recall test. Don't name its answer in
  your closing message either.
  - Right: mark it `cleared`.
  - Wrong: it counts against the owner again (§3); correct it again, at the
    same size.
  - If it keeps returning, treat it as the next size up (§5).
- **The gate rule doesn't change.** While a belief is `open`, the owner's gate
  includes an item it would answer wrong (SKILL §4.3). A belief owned by a
  component that was re-closed before the parent's gate doesn't need a
  parent gate item (it usually can't change the parent's answers); its
  later-session re-check still stands.
- **Skipping a stage doesn't count as evidence about a belief** if the belief
  gives the same answer on the item you skipped on.
- **If no item within the owner's practised moves can expose it**, the owner's
  gate asks what the idea means (e.g. "in 2H₂ + O₂ → 2H₂O, what does the 2 in
  front of H₂ count?"), and the first node above it whose items can expose it
  (here the grams-to-grams gate, with very unequal molar masses) carries the
  computational check. The belief is `corrected` only when both are right.

## 7. Parts pass, the whole fails

This is the **composition effect**: a two-step problem is "harder than both
of the parts that make it up put together" (Heffernan & Koedinger 1997).

- **Blame the combining step, not a part.** If every component passed on its
  own and the combination fails, the missing piece is the parent's own
  integration step. Leaving a needed skill out of a model biases the
  remaining skills' estimates downward (Im & Corter 2011).
- **Confirm by supplying the step.** Re-ask the same task with the combining
  step done for them, e.g. give the chord's letters. Right means the
  integration step was the gap. This applies once the parts are known. If
  the whole failed in placement, before its parts were settled, and the
  first wrong line is itself a combining decision (dividing first in
  3x + 5 = 26), that line already places the error in the parent: no
  confirming item is needed.
- **Teach the integration step on its own**: a worked example where it
  changes the answer, then isolated practice. Practising a hidden skill on
  its own transferred to the full task (Koedinger & McLaughlin 2016, a
  randomised study with 711 students). That held only for students who
  already had the parts.
- **Count it against a component only** if a fresh item of the component's
  own type, given on its own and not straight after your correction, is also
  missed. One item can't be both parent practice and the component's check.

## 8. The round-4 cases

- **"The coefficients are basically how many grams react"** (said while
  converting grams↔moles correctly).
  - Owner: the mole-ratio node, whose rule it contradicts.
  - Its gate needs a mass-based item with very different molar masses; a
    moles-only item can't show the belief is gone.
  - The belief counts against the owner, and through it against the
    grams-to-grams target. Grams↔moles keeps its credit.
- **"It's basically the same as simple interest"** (said with a correct
  yearly compound calculation).
  - First probe repeated growth with a year-by-year or long-horizon item.
    Wrong: repeated growth owns it. Right: it belongs to the target's step
    that separates simple from compound interest.
  - Either way, the computation credit stands.
  - Teach where the idea holds (one period) and where it fails.
- **"The current gets a bit smaller after each resistor"** and **"each
  resistor gets the full supply voltage".**
  - Two statements, two owners: series current, and voltage division.
  - "Used up" is a category mistake (current as a substance), so teach what
    current is, not just the rule.
  - Test each statement with its own item.
- **Eb major spelled Eb, G, A#**, after 6/6 on "write a pitch on a given
  letter".
  - This is the composition effect. The owner is the chord node's
    letter-choosing step, not the component.
  - Confirm by giving the letters (E, G, B).
  - Include a key where a sharp is right (F# major) to catch an "avoid A#"
    patch.

## 9. Sources

Full notes, with what was and wasn't verified, are in the research files that
accompanied this skill's development (`belief-psychometrics.md`,
`belief-its.md`, `belief-conceptual-change.md`, `belief-math-academy.md`).

- Brown, J. S., & Burton, R. R. (1978). Diagnostic models for procedural bugs
  in basic mathematical skills. *Cognitive Science* 2(2), 155–192.
- Brown, J. S., & VanLehn, K. (1980). Repair theory: a generative theory of
  bugs in procedural skills. *Cognitive Science* 4(4), 379–426.
- Butler, A. C., Fazio, L. K., & Marsh, E. J. (2011). The hypercorrection
  effect persists over a week, but high-confidence errors return.
  *Psychonomic Bulletin & Review* 18(6), 1238–1244. (Abstract only.)
- Chi, M. T. H. (2008). Three types of conceptual change: belief revision,
  mental model transformation, and categorical shift. In S. Vosniadou (Ed.),
  *International Handbook of Research on Conceptual Change*, 61–82.
- Chi, M. T. H. (2013). Two kinds and four sub-types of misconceived
  knowledge, ways to change it, and the learning outcomes. In S. Vosniadou
  (Ed.), *International Handbook of Research on Conceptual Change* (2nd ed.),
  49–70.
- Chi, M. T. H., Slotta, J. D., & de Leeuw, N. (1994). From things to
  processes: a theory of conceptual change for learning science concepts.
  *Learning and Instruction* 4, 27–43.
- Danielson, R. W., et al. (2024). The effectiveness of refutation text in
  confronting scientific misconceptions: a meta-analysis. *Educational
  Psychologist*. doi:10.1080/00461520.2024.2365628.
- Heffernan, N. T., & Koedinger, K. R. (1997). The composition effect in
  symbolizing: the role of symbol production vs. text comprehension. *Proc.
  19th Annual Conference of the Cognitive Science Society*, 307–312.
- Im, S., & Corter, J. E. (2011). Statistical consequences of attribute
  misspecification in the rule space method. *Educational and Psychological
  Measurement* 71(4), 712–731.
- Koedinger, K. R., Corbett, A. T., & Perfetti, C. (2012). The
  Knowledge-Learning-Instruction framework. *Cognitive Science* 36(5),
  757–798.
- Koedinger, K. R., & McLaughlin, E. A. (2016). Closing the loop with
  quantitative cognitive task analysis. *EDM 2016*, 412–417.
- Kuo, B.-C., Chen, C.-H., & de la Torre, J. (2018). A cognitive diagnosis
  model for identifying coexisting skills and misconceptions. *Applied
  Psychological Measurement* 42(3), 179–191.
- Lee, J., & Corter, J. E. (2011). Diagnosis of subtraction bugs using
  Bayesian networks. *Applied Psychological Measurement* 35(1), 27–47.
- Schmidt, H.-J. (1988). *Mind the red herrings: deliberate distraction of
  pupils' strategies solving multiple choice questions in chemistry*. ERIC
  ED291577.
- Schmidt, H.-J. (1992). *Stoichiometric problem solving in high school
  chemistry*. ERIC ED357946. (Abstract only.)
- Shtulman, A., & Valcarcel, J. (2012). Scientific knowledge suppresses but
  does not supplant earlier intuitions. *Cognition* 124(2), 209–215.
- Skycak, J., et al. *The Math Academy Way* (working draft, 2026),
  chapters 4, 18, 21, 29–30 and the FAQ.
- Skycak, J. (2023). Q&A: What are some common errors and misconceptions
  about the Pythagorean theorem? justinmath.com, 4 Oct 2023.
- Sleeman, D., Kelly, A. E., Martinak, R., Ward, R. D., & Moore, J. (1989).
  Studies of diagnosis and remediation with high school algebra students.
  *Cognitive Science* 13(4), 551–568. (Read via the 1988 technical report.)
- Smith, J. P., diSessa, A. A., & Roschelle, J. (1993). Misconceptions
  reconceived. *Journal of the Learning Sciences* 3(2), 115–163.
- Stefanutti, L., Spoto, A., Anselmi, P., & de Chiusole, D. (2023). Towards a
  competence-based polytomous knowledge structure theory. *Journal of
  Mathematical Psychology* 115, 102781.
- VanLehn, K. (1982). Bugs are not enough: empirical studies of bugs,
  impasses and repairs in procedural skills. *Journal of Mathematical
  Behavior* 3(2), 3–71.
