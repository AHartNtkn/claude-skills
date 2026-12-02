# Spec failure modes

Failure modes that reached a real specification and survived the compiler, a custom linter, and several review rounds. Each entry gives the symptom to look for, a concrete instance, and the fix. The instances come from a Lean blueprint for a rewriting language over existential graphs, except where an entry names another source; the modes are general. The instances show what each mode looks like; they are fixed, so use them to recognise the mode and hunt for new instances in the spec at hand. Check a spec against every entry, not only the ones that look relevant.

## Contents

- Unsatisfiable contract
- Degenerate witness
- Representation in the spec
- Identity counts bookkeeping
- Determined value stored
- Clause list for a determined result
- Construction as definition
- Per-use maps
- Restated rule
- Standard notion written out by hand
- Domain clauses in a standard notion
- Home-made encoding patched instead of replaced
- Misapplied standard notion
- Regression by repair
- Reading mismatch
- Wrong domain
- Missing or hidden hypothesis
- Coverage gap
- Proxy clause
- Normal-form identity without confluence
- Scope creep
- Overclaim
- Obscured description
- Holdover

## Unsatisfiable contract

- **Symptom:** a property bundle whose clauses no single function meets.
- **Instance:** a policy bundle required both a determinism clause and a parity clause that a pair of equivalent diagrams forced apart; it was uninhabited three times in a row. A cost bundle had no inhabitant on ill-formed stores.
- **Why it hides:** the compiler accepts a contradictory proposition, and every theorem assuming it is vacuously true.
- **Fix:** build a witness. When the behaviour is determined, replace the contract with the property that determines it, and prove a construction meets it (principle 3).

## Degenerate witness

- **Symptom:** a contract met by a function that does nothing useful.
- **Instance:** "if a match exists, the matcher returns one" is met by returning one arbitrary match; a matcher returning the empty list met another version.
- **Fix:** state completeness against the thing itself ("every match is returned, up to the stated equivalence"), and irredundancy separately.

## Representation in the spec

- **Symptom:** indices, renumbering, compaction, list order, sentinel values, canonical forms, or a clause that only makes sense for one data layout.
- **Instance:** a normal form sorted atoms and renumbered wires; a clause fixed how tightly the wire bound was packed; subtree deletion renumbered survivors by rank, and a deleted wire's rank silently became a surviving wire's, reattaching a port.
- **Fix:** state over a model with element identity; relate implementations by a translation.

## Identity counts bookkeeping

- **Symptom:** two states that differ only in how many elements realise one observable thing are distinct states.
- **Instance:** identity was a bijection of wires, so wires identified with each other were counted: a chain of equalities through extra wires differed from the single equality it entails, and a rule re-deriving a fact through a fresh identified wire reached a new state at every firing and never saturated.
- **Second instance:** isomorphism still counted wires nothing mentions, since a map had to send every line somewhere. The repair defined identity as isomorphism plus adding or dropping such wires, a second relation beside isomorphism. A firing then no longer carried over to every store of the same state, and the transport theorem was weakened to fit.
- **Fix:** make identity an isomorphism up to the model's own equivalences (principle 5): where isomorphism counts bookkeeping, change what a map must preserve or send, never add a relation beside it. Test identity both ways on small instances (principle 2).

## Determined value stored

- **Symptom:** a field of a state whose value is a function of the other fields.
- **Instance** (from a tic-tac-toe domain model, not the blueprint): a game's status, whose turn it is or who has won, is determined by the marks on the board. Kept as a field, it is a second reading of the board that an operation can update wrongly or forget to update; as a function of the board it cannot disagree with it.
- **Fix:** principle 2: the carriers hold what the rules leave free; everything determined is a function, defined once.

## Clause list for a determined result

- **Symptom:** a result described by a long list of "the result contains / does not contain / maps to" clauses, when only one result is intended.
- **Instance:** a rewrite result described in twenty clauses with four renaming maps; nobody could see whether they could all hold at once.
- **Fix:** state the property that determines the result, at best the universal property of the standard notion, and give a construction only as a witness in a theorem (principle 3).

## Construction as definition

- **Symptom:** an operation defined as one particular procedure (subtypes for what survives, a sum type for what is fresh, a copy with renamings), so its correctness is read line by line and every implementation must match it up to a separately proved invariance.
- **Instance:** a rewrite defined by erasing, grafting and deleting, which grew to over a hundred lines once copying was added, where the standard notion characterises the same result by two universal properties.
- **Fix:** principle 3: the characterization is the definition, the construction a witness.

## Per-use maps

- **Symptom:** several definitions each spell out their own structure-preserving map (an identity test, a match, a copy check), with their own clauses for areas, lines and atoms.
- **Instance:** identity, matching and the check that a cut was found exactly were three restatements of one idea; four of the match's clauses later told apart states that identity called the same, found only by brute force.
- **Fix:** one notion of map, identity as its isomorphisms, and every other notion stated through it (principle 5). Patching each clause to read identity treats the symptom.

## Restated rule

- **Symptom:** a rule, or a case split over its hypotheses, written a second time outside its definition: a validator at an interface, an error classifier, a storage check, a test oracle.
- **Instance** (from the same tic-tac-toe model): the move rule was a conjunction of three hypotheses and the interface checked it whole, so a fourth hypothesis, a house rule, was enforced the moment it was written. The error names came from a separate classifier that tested game-over, then not-your-turn, and otherwise said "square taken"; nothing forced it to change, and it reported the house rule as "square taken".
- **Fix:** principle 14. Index the names by the rule's hypotheses, so the rule is the only case split; derive every boundary artefact from the definition, and treat any copy as the defect.

## Standard notion written out by hand

- **Symptom:** a definition that is a standard notion of the chosen formalism, stated by listing what it amounts to instead of through the formalism's operations.
- **Instance:** a spec had morphisms of diagrams `Hom D E f g`, with `f` mapping areas and `g : D.Line → Option E.Line` mapping lines partially, composition `(f' ∘ f, g >=> g')`, identity `(id, some)`, and equality of morphisms `Agree`: the same map on areas, and on lines equal up to an equivalence `Same`. Isomorphism was defined by six fields: the two morphisms; `f` and `f'` mutually inverse; `f D.sheet = E.sheet`; and `∀ c x, Occurs x → InScope c x → ∃ x', (g >=> g') x = some x' ∧ Same c x' x` with its mirror. The last three fields were `Agree (f' ∘ f) id (g >=> g') some` and its mirror spelled out, and the sheet field was not part of the notion (it follows from the rest on well-formed diagrams). The uniqueness proofs for pushouts derived the two `Agree` facts and then unpacked them into these fields, and transitivity needed a thirty-line lemma redoing the line bookkeeping. Stated as the two morphisms plus `left : Agree D D (f' ∘ f) id (g >=> g') some` and its mirror, transitivity became composition and the uniqueness proofs handed their facts over directly.
- **Fix:** principle 5. Define the notion by its standard definition in the formalism's operations, and delete any clause that definition does not contain.

## Domain clauses in a standard notion

- **Symptom:** a standard notion, defined over the domain's own types, with fields the standard definition does not have.
- **Instance:** a spec of rewriting over diagrams defined its cocone over a span `P ← I → C` as a structure with the two morphisms `p : P → E`, `q : C → E`, the commuting square `i ≫ p = g ≫ q`, and two more fields: `sheet : q.area C.sheet = E.sheet` (the outermost area of `C` goes to the outermost area of `E`) and `fixed : ∀ b, q.line (inl b) (inl b)` (each free variable of `C` goes to the free variable of `E` with the same name). Its isomorphism was likewise a structure over diagram maps rather than the isomorphism of a category. Both lived in the file that defined diagrams, so nothing stopped the extra fields from being written, and the pushout, whose universal property ranges over cocones, silently became a different notion.
- **Fix:** principle 12. A module defining categories, isomorphisms, cocones and pushouts, importing nothing from diagrams, with pushout uniqueness proved there; diagrams instantiate the category class. What the extra fields were for (keeping free variables and the outermost area in place) is then either a consequence of the universal property or a choice of the objects and morphisms of the instance.

## Home-made encoding patched instead of replaced

- **Symptom:** a definition that models something differently from the standard treatment, surrounded by exceptions, extra fields and helper constructions, each added to fix one problem it caused.
- **Instance:** a spec of graph rewriting over diagrams gave each diagram a separate type `B` of free-variable lines, instead of the standard treatment, where an open diagram is a diagram with a morphism from an interface and its free variables are where that morphism lands. The encoding caused three problems, each patched where it appeared:
  1. Morphisms mapped only the lines something used, and the interface's lines are used by nothing, so "free variables are always used" was added as an exception.
  2. The pushout cocone got an extra field forcing the glued diagram's free variables to be the complement's own, and the store had to be "opened" into a diagram with free variables before a rewrite and "closed" after, so the rewrite could land on them.
  3. Dropping unused wires turned out not to respect isomorphism: an isomorphism may turn a free variable into a wire quantified on the outermost area, both being in scope everywhere, and dropping keeps the first and removes the second.

  Only the third was traced back to the encoding. Replacing the encoding with the standard one removed the exception, the cocone field and the opening and closing, and made the dropping theorem provable.
- **Fix:** principle 13. Record why a definition departs from the standard one; with no reason, use the standard one. When a patch appears near a departure, test the departure before writing the patch.

## Misapplied standard notion

- **Symptom:** a standard notion used without its hypotheses, or its consequences assumed where they fail.
- **Instance:** double-pushout rewriting assumed unique pushout complements, but with atoms as a set relation, "A" is glued from both the empty complement and "A" itself. Exactness was stated as the union of two equivalence relations instead of their joint closure.
- **Fix:** check the hypotheses under which the standard result holds. Where one fails, repair inside the notion with the canonical choice it supplies, such as the initial complement, and keep the notion (principle 5).

## Regression by repair

- **Symptom:** a defect removed by removing the structure it was found in: a formalism, a characterization, a property the goal requires.
- **Instance:** non-unique pushout complements, a genuine defect, led to the categorical description being replaced by a construction and per-use maps; those maps later broke identity, and the defect returned when the categorical description was restored without the canonical choice.
- **Fix:** principle 10: list what the removed structure guaranteed and why it was chosen, and repair the defect inside it.

## Reading mismatch

- **Symptom:** state identity reads one thing (what is visible, a closure, a class) while a definition over states reads another (what is drawn, a representative, a member).
- **Instance:** identity ignored an atom drawn again where it was already visible, but firing removed what was drawn, so two representatives of one state fired to different states. A reflexive identification `w = w` out of scope was invisible to identity but not to well-formedness, so "isomorphism preserves well-formedness" was false.
- **Fix:** make every definition read what identity reads, or restrict the operation to a representative every state has.

## Wrong domain

- **Symptom:** a clause quantifies over part of what it constrains.
- **Instance:** exactness of a matched cut checked identifications only between lines the pattern names, so a store cut asserting `a = z` with a wire the pattern never names matched, and firing on it was unsound.
- **Fix:** quantify over everything in the constrained object.

## Missing or hidden hypothesis

- **Symptom:** a theorem true only under an assumption its consumers happen to supply, or a relation defined without the condition that makes it well defined.
- **Instance:** transport of a firing along isomorphism needed the target store to be free of copies; a step relation was not a relation on states until firings were required to start from a representative without copies.
- **Fix:** state the hypothesis on the theorem, and check each consumer supplies it.

## Coverage gap

- **Symptom:** a covering or completeness contract that excludes cases it must handle, or an independence test that misses a kind of interference.
- **Instance:** a critical-pair set had to cover every peak but could only list dependent ones; later, a firing that added an identification enlarged what another firing took, yet did not count as interfering.
- **Fix:** enumerate every way one operation can change what another reads, including through the equivalences the spec reads up to.

## Proxy clause

- **Symptom:** a clause standing in for the property actually meant, stricter or looser than it.
- **Instance:** "proper ancestor" stood in for "survives the firing"; a quantifier-motion condition required non-identification where non-use sufficed, and its docstring claimed a fixture proved the stronger form necessary.
- **Fix:** state the property meant. Check each necessity claim against the witnesses actually cited, and keep two claims apart: a condition that cannot be dropped (some case fails without it) versus one that is exact (every case it forbids fails). Witnesses for the first say nothing about the second.

## Normal-form identity without confluence

- **Symptom:** state identity decided by normalising and comparing, with confluence of the normaliser assumed or merely stated.
- **Instance:** deleting copied cuts and collapsing double cuts reached non-isomorphic normal forms from one diagram; and deleting copies is incomplete even without cuts, since the right normal form for conjunctive queries is the core.
- **Fix:** define identity directly; normalise only where confluence is proved, and never make normalisation part of the spec because it was once suggested.

## Scope creep

- **Symptom:** chapters, components or guarantees nobody asked for.
- **Instance:** a cost model and complexity theorems added to a spec whose goal was a semantics; it was the least inspectable part of the spec and was deleted.
- **Fix:** trace every chapter to a stated goal.

## Overclaim

- **Symptom:** a docstring, headline or theorem name promising more than the statement delivers.
- **Instance:** "each condition is necessary" over a theorem proving two of three; a coverage clause described as strong joinability when it was an implication a witness had to prove; an agreement lemma stated as an iff when only one direction held; identity said to ignore a structure after a check of how one field was read, never of what another field counted.
- **Fix:** make the prose say exactly what the statement says, and move anything more to the open list. A report of a change leads with any reason the change gave up; a headline saying a request is implemented, above a body saying identity is no longer isomorphism, is an overclaim.

## Obscured description

- **Symptom:** a definition's description that a reader could not understand without already knowing what the definition means.
- **Instance:** a spec had a relation `atom c R ys` (area `c` contains the atom `R(ys)`) and an equivalence `Same c` on the lines of area `c`, and defined `Carries c R xs := ∃ ys, atom c R ys ∧ Forall₂ (Same c) xs ys`. Its description read: "`R(xs)` is drawn in area `c` on lines the same in `c` as `xs`. A morphism's image atom must be carried, not drawn on exactly the image lines, so which of two identified lines an atom is drawn on does not matter." Neither "drawn" nor "carried" was defined anywhere, and the morphism sentence belonged to the definition of morphism. The description should have been: "`Carries` is `atom` taken up to `Same`: it holds of `xs` when `atom` holds of lines `Same`-related to them, entry by entry."
- **Fix:** principle 11. Open with one sentence saying what the definition is, in terms the reader already has; move the reason it exists to the definition that uses it; cut what that sentence already implies.

## Holdover

- **Symptom:** a clause, docstring or check that assumes a decision since reversed.
- **Instance:** after multiset counting was replaced by sets, a change metric still counted duplicates; comments kept describing a strict layer after it was removed.
- **Fix:** after every design change, search for every artefact that encoded the old decision. Where an artefact could have derived from the decision, make it derive (principle 14), so the next change has nothing to search for.
