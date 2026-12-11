---
name: writing-specs
description: Guides writing, revising, and reviewing formal specifications (Lean blueprints, contracts and property bundles, and the theorems that an implementation must satisfy). Use when stating what counts as correct before anything is built, when changing a definition that a spec already relies on, when you keep adding clauses to a definition, when checking whether an existing spec says what was intended, or when writing anything outside the spec that checks, names, or stores what the spec defines.
---

# Writing Specs

State every domain rule once, over a simple mathematical model, so that readers can judge by inspection whether the specification matches what they want. A specification defines what counts as correct so that you can judge an implementation's details against it. Everything outside the specification translates or derives from it without repeating any rule.

The specification is the single place where you state the domain. Inside it, you name the domain's objects, state which parts are free and which are determined by the rest (for example, in tic-tac-toe, the marks on the board are free, while whose turn it is is determined by them), and give the rules. Outside artifacts translate or derive from the specification and never restate its rules — including implementations, storage formats, interfaces, and names for failure cases. Principles 2 (specify over a mathematical model), 3 (characterize determined results), 5 (name the standard formalism), and 12 (keep standard notions separate) apply this structure inside the specification; principle 14 (make the specification the only statement of the domain) applies it at the boundary.

## Fourteen principles for formal specifications

### 1. Keep every definition simple enough to judge by inspection

Every definition that a specification uses is part of the specification, and its complexity is part of the specification's complexity. For example, if a one-line correctness theorem depends on a 100-line helper function, a reader still has to trace all 100 lines to know whether the theorem says what they want. If a statement is too complex for a reader to see that it can be satisfied, it is too complex for a reader to see that it says what was wanted.

### 2. Specify over a mathematical model, never a data structure

State every rule over a simple mathematical object — such as a set, function, relation, or sequence (use a sequence only when order is part of the meaning). The main obligation of an implementation is to agree with that model on what an observer can see.

To prove that an implementation agrees with the model, map each implementation state `s` to a model state with a function `to_model` (data refinement, using Hoare's abstraction function). For every operation, translating before or after the step must give the same outcome: `to_model(impl_step(s))` matches `model_step(to_model(s))`. Require this only on reachable states or under a stated invariant, because correct implementations may behave arbitrarily in unreachable states.

Keep representation bookkeeping out of the specification. Bookkeeping includes indices, renumbering, compaction, the order of unordered items, out-of-range defaults, and how many internal elements represent one observable thing (such as duplicate entries in a list that represents a set). Because an implementation can change these details without changing meaning, putting them in a specification embeds a data structure in disguise.

Define state identity inside the model, and test it in both directions on small examples. States that the model calls the same must mean the same thing, and states that differ only in bookkeeping (such as the same set stored in two different array orders) must count as the same state.

Store in the model's fields (its carriers) only what the rules leave free. Define every determined value once as a function of the state, never as a stored field (for example, whose turn it is or who has won). A stored field for a determined value creates a second reading of the state that can disagree with the first (principle 6: use one reading of state).

### 3. Characterize determined results; use constructions only as witnesses

When the rules determine the result of an operation, state the property that pins it down — ideally the universal property of the standard mathematical notion that it instantiates. For example, define `sort(xs)` as the sorted permutation of `xs` (or define graph gluing as a pushout), rather than writing out a merge-sort algorithm or a step-by-step copying procedure. Every implementation that meets that property conforms, and readers recognize the property directly instead of tracing code.

Put a concrete construction in a theorem ("merge-sort returns a sorted permutation of `xs`"), never in the definition. A construction fixes one particular implementation and forces readers to verify it line by line, whereas in a theorem it serves as a witness showing that the property can be satisfied.

Do not describe a determined result with a long list of clauses stating what the result contains (such as twenty separate "the result contains / does not contain / maps to" clauses). A clause list is long, hides whether all clauses can hold at once, and signals that you have not yet found the right characterization.

Where the design leaves real freedom (such as which match, order, or strategy to pick), pass that choice as a parameter governed by a property contract instead of hard-coding one strategy.

When you define an object by equations that it must satisfy (such as a recursion through negation), prove its existence and uniqueness as theorems. Until you prove that a solution exists, any theorem saying "for every object `x` satisfying the equations, property `P(x)` holds" is vacuously true even if `P` is nonsense.

### 4. Enforce only required clauses, not arbitrary design choices

Include a clause only if the source formalism or a stated modification of it requires that clause; otherwise, it is a design choice and does not belong in the specification. For example, do not require a specific tie-breaking order unless the source formalism or your explicit requirements ask for one.

Never treat an idea as required just because someone mentioned it. A remark about the model, whoever made it, is evidence of a defect to diagnose using these principles, not wording to copy into the specification. For example, if someone says "add a flag tracking whether a node was visited", diagnose which principle failed instead of blindly adding the flag. Implement the repair that the principles call for instead of the remark's wording, and recommend dropping an idea if it proves untenable.

When the least-committing reading would hurt the client — for example, an editor specification that leaves "undo with nothing to undo" unspecified — work out from the goal and first principles which reading serves the client best. Present that reading as the likely right choice along with your argument, rather than defaulting silently either way.

### 5. Name the standard formalism and state everything through it

Before writing custom clauses, ask which standard mathematical notion they instantiate — such as a category and its morphisms, a universal property, data refinement, a fixed point, an equational theory, or a normal-form theorem — and reuse its definitions, its theorems, and the hypotheses that those theorems need.

Pick one notion of structure-preserving map for the model, and define state identity as an isomorphism built from those maps. Every other notion that must respect state identity is then defined as a property of those maps, so it respects identity automatically by composition instead of needing a separate check on each clause. For example, if state identity is graph isomorphism and pattern matching is defined as a graph morphism, composing a match with an isomorphism automatically gives a match on any isomorphic state.

State each standard notion directly in the formalism's own operations, never by expanding what it unfolds to. For example, define an isomorphism as a pair of maps whose composites equal the identity maps, using the formalism's equality of maps. When you write a standard notion out by hand ("inverse on areas, inverse up to identification on lines"), readers can no longer recognize it, general lemmas no longer apply, and it becomes easy to add extra clauses that do not belong. Stating notions through the formalism concentrates design choices in the definition of the maps, makes the rest visibly right, and lets most proofs still hold after a change to the underlying representation.

When a standard notion's hypothesis fails in your model, repair it inside the notion by using a canonical choice that the notion supplies (such as the least, greatest, initial, or final object) instead of abandoning the notion. For example, if a graph rewrite has multiple valid pushout complements instead of a unique one, pick the initial complement rather than throwing away pushouts.

When isomorphism distinguishes states that differ only in bookkeeping, or equates states that differ in meaning, the maps are wrong: change what a map must preserve or send. Never define state identity as a second relation alongside isomorphism (such as isomorphism closed under extra moves, or a quotient taken afterward), because that splits one reading of state into two and breaks theorems proved for isomorphism (principle 6: use one reading of state). Treat the claim "the maps cannot express it" as a hypothesis to test by revising the maps, not as a reason to work around them.

### 6. Use one reading of state across every definition

Decide what state identity compares, then make every definition that inspects a state read exactly that same information. If state identity ignores a detail, no clause may depend on it; otherwise, the same state can produce different results depending on how it is written. For example, if state identity ignores duplicates (treating `[a, a]` and `[a]` as the same state), an operation that deletes only one copy of `a` turns `[a, a]` into `[a]` and `[a]` into `[]` — two equal states produce unequal results.

Following principle 5 (name the standard formalism and state everything through its maps) keeps every definition on one reading by construction. When a clause needs patching to match what state identity reads, a definition is bypassing the maps that state identity uses; fix it by restating that definition through those maps.

### 7. Keep theorems true to the goal instead of weakening them

When a stated theorem turns out to be false, fix the broken definition or add the hypothesis that is genuinely needed — never weaken the claim just to make it hold. For example, if "every isomorphic state allows the same rewrite" fails because the rewrite depends on a representation detail, fix the rewrite definition instead of weakening the theorem to "some representative of the state allows the rewrite". Record every goal that the specification cannot yet satisfy in one open list, written in plain words.

### 8. Quantify over the whole object, state the true direction, and check every part

When a clause constrains an object, quantify over every element in that object, not only the elements that a pattern names. For example, if a matching rule checks equalities only between wires that the pattern mentions (`a = b`), a state with an extra equality (`a = z`) on an unnamed wire `z` will still match even when that extra equality makes the rewrite unsound. Quantify over every wire in the state.

State an implication or equivalence lemma only in the direction that actually holds. Do not write "implementation state `s` is valid if and only if `to_model(s)` is valid" when only one direction (`s` valid → `to_model(s)` valid) holds.

Claim a property of a definition only after checking every field and clause in it, not just the part that a question pointed at. For example, do not claim "state identity ignores unused wires" after checking only how the atom relation treats them, if the wire-mapping field still counts unused wires.

### 9. State what happens outside every precondition

For each partial operation, state explicitly whether out-of-domain input is rejected or left unconstrained — for example, state whether `pop` on an empty stack must return an error or has unspecified behavior. If you leave an out-of-domain case unconstrained, verify that it cannot make another clause unenforceable, because an implementation can hide a violation behind input that the specification never constrains (such as returning a corrupt stack that breaks a size invariant).

When possible, put the precondition in the operation's hypotheses (for example, require `stack` to be non-empty) so that the mathematical model has no out-of-domain case at all. That lets you answer how invalid input is handled once, at the boundary (principle 14: make the specification the only statement of the domain).

### 10. Preserve the reasons behind any definition that you change

Before you change a definition, list the reasons why its current form was chosen — such as one of these principles, a standard formalism, or a property that the goal requires — and check your change against every one of them.

A repair that removes a local defect by discarding one of those reasons is a regression. Examples include trading a characterization for a construction, replacing a standard formalism with custom clauses, or replacing a reading up to state identity with a reading on concrete representatives. A change that makes a stated theorem false is itself a defect (principle 7: keep theorems true to the goal).

When no repair keeps every reason intact, the underlying structure is wrong somewhere. Work out from the goal and first principles which part of the structure is wrong, and present the principled choice along with your argument before making the change. Anything that looks like a patch (a second relation, an extra clause, or a special case) is a sign that you have not yet found the principled fix.

### 11. Open each definition's description by stating what it is

Start every definition's description with one sentence that says what the defined thing is, using only terms that the reader already knows from earlier definitions or from standard mathematics — for example, "`Reachable` is the reflexive-transitive closure of `Edge`." A description fails when it uses the defined term's own vocabulary before explaining it ("a node is reachable when it can be reached from..."), or when an explanation of why the definition exists replaces the statement of what it is.

Explain why a definition exists in the description of the other definition that uses it. For example, if `Reachable` exists because deadlock freedom is defined as "every reachable state can take a step", explain why reachability matters where you define deadlock freedom, and let the description of `Reachable` state only what reachability is.

### 12. Keep standard notions in modules separate from the domain

Define each standard mathematical notion (such as a category, an isomorphism, a cocone, a pushout, or a fixed point) in its own module that imports nothing from the domain. Make the module generic over the formalism's interface (for a category: objects, morphisms, identity, composition, and the category laws), and prove its general theorems there once. Have the domain supply an instance with its objects, its morphisms, and proofs of the laws.

Separating standard notions from the domain prevents domain conditions from sneaking into a standard definition (such as adding a domain-specific "preserves the outermost area" field to a cocone), because the generic module cannot even name domain types. Anything extra that the domain needs must then be expressed by choosing the objects and morphisms of the instance, which is where it belongs. By contrast, defining a standard notion in the same file as the domain, over the domain's own types, makes it easy to slip in extra domain clauses.

### 13. Justify any departure from standard form, and replace it when it causes patches

When the literature has a standard way to model something, use that standard form unless a stated requirement cannot be met with it — for example, model open graphs as a graph with a morphism from an interface, a quotient by a relation, or a fixed point as a least solution. If you depart from the standard form, write that requirement down right where you make the departure. Noticing that a definition is non-standard is enough reason to act: the burden is on you to justify the departure, not on the standard form to show that the departure is wrong.

Treat even a justified departure as the first suspect whenever nearby definitions need an exception, an extra field, a special case, or a helper construction that the standard treatment does not need. Trace each patch to its cause before writing it. A second patch caused by the same departure is enough reason to replace that departure with the standard form, no matter how local and reasonable each patch looked on its own.

### 14. Make the specification the only statement of the domain

Keep dependencies running in one direction: standard notions, then the domain specification, then boundary artifacts (an implementation, a storage format, or an interface). Each layer instantiates the layer before it, and no earlier layer names a later one. Every boundary relates to the model through a translation (principle 2: specify over a mathematical model) or derives directly from it, and never restates a rule — when you write a rule in two places, one copy will fall out of sync.

Expose only the domain's operations in an interface. If the domain has no concept of an operation, omit it from the interface rather than offering it and forbidding it.

Treat every received or stored value as a representation that you read back through a checked translation. If the rules say that a value cannot exist, report an error at the boundary and never serve it. Ask the user how to handle invalid stored records (for example, storing a rules version with each record, or closing the record).

Index failure names by the rule's own hypotheses, so adding a hypothesis to the rule automatically gives it a failure name by construction. A separate classifier that picks error names by running its own tests restates the rule: for example, a tic-tac-toe server named three errors by testing the move rule's three hypotheses in turn and otherwise returning "square taken"; when a fourth hypothesis was added, the server enforced the new rule right away but reported it as "square taken".

## Seven steps to write or revise a specification

Copy this checklist and track progress as you work:

```
- [ ] 1. Object and identity fixed
- [ ] 2. Formalism and maps named
- [ ] 3. Characterized vs free split
- [ ] 4. Every clause tested
- [ ] 5. Satisfiability, vacuity and identity checked
- [ ] 6. Adversarial review converged
- [ ] 7. Open list written
```

When you revise an existing specification, start by listing the reasons behind every definition that your change touches (principle 10: preserve the reasons behind any definition that you change). Find those reasons in the specification's own documentation and in the record of how it was decided. Finish this preparation when you have written down the reasons for every touched definition.

1. **Object and identity.** Write the model's fields (its carriers) and relations, plus one sentence saying when two states count as the same. Done when no field is bookkeeping or determined by the other fields (principle 2: specify over a mathematical model).
2. **Formalism and maps.** For each concept, name the standard mathematical notion that it instantiates, or write "none". Name the single notion of structure-preserving map, and define state identity as its isomorphisms (principle 5: name the standard formalism and state everything through it). Done when every definition has a named standard counterpart or an explicit "none", and every notion that must respect identity is stated through those maps.
3. **Characterized vs. free.** For each operation, write the property that determines its result, or the contract that bounds its freedom (principle 3: characterize determined results and use constructions only as witnesses). Done when every construction appears only as a witness in a theorem, and every contract names the freedom that it leaves open.
4. **Test every clause.** Check five questions for each clause:
   - Is it required by the source formalism or by a stated modification of it (principle 4: enforce only required clauses)?
   - Is it stated through the chosen maps, so that it reads what state identity reads (principles 5 and 6: use the formalism's maps and one reading of state)?
   - Does it quantify over the whole object rather than just named pieces (principle 8: quantify over the whole object, state the true direction, and check every part)?
   - Does it state what happens outside its precondition (principle 9: state what happens outside every precondition)?
   - Is this its only statement, with every boundary deriving from it (principle 14: make the specification the only statement of the domain)?

   Done when every clause passes all five checks or is cut. In a review, find the source formalism and stated modifications in the specification's documentation first; if none are stated, write down the ones that you assume.
5. **Satisfiability, vacuity, and identity.** Run three checks before moving to review:
   - Build or plan a witness for every contract: a contract that no function can satisfy makes every theorem over it vacuously true, and nothing else catches it. Because an unsatisfiable contract also hides defects in the definitions that its theorems use, review those definitions as if the contract were repaired.
   - Check every stated theorem on all small instances, using a finite-model checker if one exists or a scratch script or hand enumeration if not. If your checker runs on a concrete data structure rather than the mathematical model, its results count as evidence for the model only if you have proved that the two agree. Whenever you test that two Boolean properties agree (such as `valid_impl(s) ↔ valid_model(to_model(s))`), verify that your test inputs produce both true and false cases — otherwise two properties that are always true appear to agree for no reason.
   - Check state identity in both directions (principle 2: specify over a mathematical model), and verify that every definition over states returns the same answer on states that identity calls the same.

   Done when every theorem is checked or listed as unchecked.
6. **Adversarial review.** Run reviewers in parallel, assigning one reviewer to each area. Ask each reviewer for concrete counterexamples checked clause by clause against the source specification. Verify every finding yourself before acting on it. Repair each verified defect while keeping the reasons behind every touched definition (principle 10: preserve the reasons behind any definition that you change), and repeat until a round finds nothing new.
7. **Open list.** Put every claim that a reviewer or check has cast doubt on into one open list, and confirm that no headline or docstring claims more than its formal statement proves. In a read-only review, include the open list in the report. Done when the open list is complete and every headline and docstring matches its statement.

## How to review an existing specification

To review an existing specification, read [failure-modes.md](references/failure-modes.md) and run steps 4 through 7 above against every failure mode listed there. Report each defect once, under the failure mode whose fix repairs it. Treat a design-level violation as one finding with its consequences listed — for example, an entire file written over a data structure — rather than reporting one finding per clause.
