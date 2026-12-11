# Spec Failure Modes

Check every specification against all 24 failure modes below, not only the ones that look relevant. Each failure mode here reached a real specification despite a compiler, a custom linter, and several review rounds. Every entry lists the symptom to watch for, one or more concrete examples, and the fix.

Unless an entry names another source, its examples come from a Lean blueprint for a rewriting language over existential graphs, but the failure modes apply to any formal specification. Those historical examples have already been fixed; use them to recognize each pattern and look for new instances in the specification that you are reviewing.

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

- **Symptom:** A property bundle whose clauses no single function can satisfy.
- **Instance:** A policy bundle required both determinism and a parity condition that could not both hold on a pair of equivalent diagrams; it had no valid implementation three revisions in a row. A cost bundle had no valid implementation on ill-formed stores.
- **Why it hides:** The compiler accepts a contradictory proposition, and every theorem that assumes it holds vacuously.
- **Fix:** Build a witness. When the behavior is determined, replace the contract with the property that pins it down, and prove that a construction meets that property (principle 3: characterize determined results and use constructions only as witnesses).

## Degenerate witness

- **Symptom:** A contract that a useless function can satisfy.
- **Instance:** The requirement "if a match exists, the matcher returns one" is satisfied by returning one arbitrary match. Another version was satisfied by a matcher that always returned the empty list.
- **Fix:** State completeness against the full set of expected results ("every match is returned, up to the stated equivalence"), and state separately that the result contains no duplicates.

## Representation in the spec

- **Symptom:** Indices, renumbering, compaction, list order, sentinel values, canonical forms, or any clause that makes sense only for one data layout.
- **Instance:** A normal form sorted atoms and renumbered wires. Another clause constrained how tightly wire IDs were packed. Subtree deletion renumbered surviving wires by rank, so a deleted wire's rank silently became a surviving wire's rank and reattached a port.
- **Fix:** State every rule over a mathematical model with element identity, and relate implementations to it by a translation (principle 2: specify over a mathematical model).

## Identity counts bookkeeping

- **Symptom:** Two states that differ only in how many internal elements represent one observable thing count as distinct states.
- **Instance:** State identity was defined as a bijection of wires, so wires identified with each other were still counted separately. A chain of equalities through extra wires differed from the single equality that it entailed, and a rule that re-derived a fact through a fresh identified wire reached a new state at every firing and never stopped.
- **Second instance:** Isomorphism still counted wires that nothing mentioned, because a map had to send every line somewhere. The repair defined identity as isomorphism plus adding or dropping unused wires — a second relation alongside isomorphism. As a result, a firing no longer carried over to every store of the same state, and the transport theorem was weakened to fit.
- **Fix:** Make state identity an isomorphism up to the model's own equivalences (principle 5: name the standard formalism and state everything through it). When isomorphism counts bookkeeping, change what a map must preserve or send; never add a second relation alongside isomorphism. Test identity in both directions on small examples (principle 2: specify over a mathematical model).

## Determined value stored

- **Symptom:** A field of a state whose value is already determined by the other fields.
- **Instance** (from a tic-tac-toe domain model, not the blueprint): Whose turn it is or who has won is determined by the marks on the board. Kept as a stored field, it creates a second reading of the board that an operation can update wrongly or forget to update; defined as a function of the board, it cannot disagree with the board.
- **Fix:** Follow principle 2 (specify over a mathematical model): store only what the rules leave free in the carriers, and define every determined value once as a function.

## Clause list for a determined result

- **Symptom:** A result described by a long list of "the result contains / does not contain / maps to" clauses when only one result is intended.
- **Instance:** A rewrite result was described in twenty clauses with four renaming maps; nobody could see whether all twenty clauses could hold at once.
- **Fix:** State the property that pins the result down — ideally the universal property of the standard notion — and give a construction only as a witness in a theorem (principle 3: characterize determined results and use constructions only as witnesses).

## Construction as definition

- **Symptom:** An operation defined as one particular procedure (such as subtypes for what survives, a sum type for what is fresh, or a copy with renamings), so readers must verify correctness line by line and every implementation must match it through a separately proved invariance lemma.
- **Instance:** A rewrite operation was defined by erasing, grafting, and deleting, and grew to over a hundred lines once copying was added, even though the standard notion characterizes the same result with two universal properties.
- **Fix:** Follow principle 3 (characterize determined results and use constructions only as witnesses): put the characterization in the definition and the construction in a witness theorem.

## Per-use maps

- **Symptom:** Several definitions each spell out their own structure-preserving map (for example, an identity test, a match, and a copy check) with separate clauses for areas, lines, and atoms.
- **Instance:** Identity, matching, and the check that a cut was found exactly were three separate restatements of one idea. Four of the match's clauses later distinguished states that identity called the same, a bug found only by brute force.
- **Fix:** Define one notion of structure-preserving map, define state identity as its isomorphisms, and state every other notion through those maps (principle 5: name the standard formalism and state everything through it). Patching individual clauses to match identity treats only the symptom.

## Restated rule

- **Symptom:** A rule, or a case split over its hypotheses, written a second time outside its definition — for example, in an interface validator, an error classifier, a storage check, or a test oracle.
- **Instance** (from the same tic-tac-toe model): The move rule was a conjunction of three hypotheses, and the interface checked the rule as a whole, so adding a fourth hypothesis (a house rule) enforced it immediately. Error names, however, came from a separate classifier that tested game-over, then not-your-turn, and otherwise returned "square taken". Because nothing forced that classifier to update, it reported violations of the new house rule as "square taken".
- **Fix:** Follow principle 14 (make the specification the only statement of the domain): index failure names by the rule's own hypotheses so that the rule is the only case split, derive every boundary artifact from the definition, and treat any duplicate copy as a defect.

## Standard notion written out by hand

- **Symptom:** A standard notion of the chosen formalism stated by listing what its pieces expand to instead of using the formalism's own operations.
- **Instance:** A specification defined diagram morphisms `Hom D E f g` (where `f` mapped areas and `g : D.Line → Option E.Line` mapped lines partially), with composition `(f' ∘ f, g >=> g')`, identity `(id, some)`, and morphism equality `Agree` (the same map on areas, and equal on lines up to an equivalence `Same`). Isomorphism was then written out with six fields: the two morphisms; `f` and `f'` mutually inverse; `f D.sheet = E.sheet`; and `∀ c x, Occurs x → InScope c x → ∃ x', (g >=> g') x = some x' ∧ Same c x' x` along with its mirror. The last three fields merely unpacked `Agree (f' ∘ f) id (g >=> g') some` and its mirror, and the `sheet` field did not belong in the definition (it followed from the rest on well-formed diagrams). As a result, pushout uniqueness proofs derived the two `Agree` facts and then had to unpack them into those fields, and transitivity required a thirty-line lemma redoing the line bookkeeping. Once isomorphism was stated as the two morphisms plus `left : Agree D D (f' ∘ f) id (g >=> g') some` and its mirror, transitivity became plain composition and the uniqueness proofs passed their facts directly.
- **Fix:** Follow principle 5 (name the standard formalism and state everything through it): define the notion using its standard definition in the formalism's operations, and delete any clause that the standard definition does not contain.

## Domain clauses in a standard notion

- **Symptom:** A standard notion defined over the domain's own types, with extra fields that the standard definition does not have.
- **Instance:** A specification of rewriting over diagrams defined its cocone over a span `P ← I → C` as a structure containing the two morphisms `p : P → E` and `q : C → E`, the commuting square `i ≫ p = g ≫ q`, and two extra domain fields: `sheet : q.area C.sheet = E.sheet` (the outermost area of `C` goes to the outermost area of `E`) and `fixed : ∀ b, q.line (inl b) (inl b)` (each free variable of `C` goes to the free variable of `E` with the same name). Its isomorphism was also defined as a structure over diagram maps rather than as the isomorphism of a category. Because both lived in the file that defined diagrams, nothing stopped extra fields from being added, and the pushout — whose universal property ranges over cocones — silently became a different notion.
- **Fix:** Follow principle 12 (keep standard notions in modules separate from the domain): put categories, isomorphisms, cocones, and pushouts in a generic module that imports nothing from diagrams, prove pushout uniqueness there, and have diagrams instantiate the category interface. Whatever the extra fields were trying to enforce (keeping free variables and the outermost area fixed) then becomes either a consequence of the universal property or a choice of the objects and morphisms of the instance.

## Home-made encoding patched instead of replaced

- **Symptom:** A definition that models a concept differently from the standard treatment, surrounded by exceptions, extra fields, and helper constructions that were each added to fix a problem caused by that encoding.
- **Instance:** A graph-rewriting specification gave each diagram a separate type `B` of free-variable lines instead of using the standard treatment (an open diagram is a diagram paired with a morphism from an interface, and its free variables are where that morphism lands). That custom encoding caused three problems, each patched where it appeared:
  1. Morphisms mapped only lines that something used, and interface lines are used by nothing, so "free variables are always used" was added as an exception.
  2. The pushout cocone gained an extra field forcing the glued diagram's free variables to match the complement's own, and the store had to be "opened" into a diagram with free variables before a rewrite and "closed" afterward so that the rewrite could land on them.
  3. Dropping unused wires failed to respect isomorphism: an isomorphism can turn a free variable into a wire quantified on the outermost area (both are in scope everywhere), yet dropping kept the first and removed the second.

  Only the third problem was traced back to the encoding. Replacing the custom encoding with the standard one removed the exception, the extra cocone field, and the opening and closing operations, and made the dropping theorem provable.
- **Fix:** Follow principle 13 (justify any departure from standard form, and replace it when it causes patches): record why a definition departs from standard form, use the standard form if there is no recorded reason, and test the departure before writing any patch near it.

## Misapplied standard notion

- **Symptom:** A standard notion used without verifying its hypotheses, or its consequences assumed where those hypotheses fail.
- **Instance:** Double-pushout rewriting assumed unique pushout complements, but with atoms modeled as a set relation, `"A"` can be glued from both the empty complement and `"A"` itself. In another case, exactness was stated as the union of two equivalence relations instead of their joint closure.
- **Fix:** Check the hypotheses under which the standard result holds. When a hypothesis fails, repair it inside the notion using a canonical choice that the notion supplies (such as the initial complement) and keep the notion (principle 5: name the standard formalism and state everything through it).

## Regression by repair

- **Symptom:** A defect fixed by removing the structure in which it was found — such as a standard formalism, a characterization, or a property that the goal requires.
- **Instance:** Non-unique pushout complements (a real defect) led the authors to replace the categorical description with a concrete construction and per-use maps. Those per-use maps later broke state identity, and the original defect returned when the categorical description was restored without the canonical choice.
- **Fix:** Follow principle 10 (preserve the reasons behind any definition that you change): list what the existing structure guaranteed and why it was chosen, and repair the defect inside that structure.

## Reading mismatch

- **Symptom:** State identity reads one thing (such as what is visible, a closure, or an equivalence class) while a definition over states reads another (such as what is drawn, a concrete representative, or a single member).
- **Instance:** State identity ignored an atom drawn again where it was already visible, but rule firing removed what was drawn, so two representatives of the same state fired to different states. In another case, a reflexive identification `w = w` out of scope was invisible to identity but visible to well-formedness, which made "isomorphism preserves well-formedness" false.
- **Fix:** Make every definition read the exact same information that state identity reads, or restrict the operation to a representative that every state has (principle 6: use one reading of state).

## Wrong domain

- **Symptom:** A clause quantifies over only part of the object that it is supposed to constrain.
- **Instance:** Exactness of a matched cut checked identifications only between lines that the pattern named, so a store cut asserting `a = z` with a wire that the pattern never named still matched, making firing on that cut unsound.
- **Fix:** Make every clause quantify over everything in the constrained object (principle 8: quantify over the whole object, state the true direction, and check every part).

## Missing or hidden hypothesis

- **Symptom:** A theorem holds only under an assumption that its current callers happen to supply, or a relation is defined without the condition that makes it well defined.
- **Instance:** Transporting a firing along an isomorphism required the target store to contain no copies, and a step relation was not a relation on states until firings were required to start from a representative without copies.
- **Fix:** State the hypothesis explicitly on the theorem, and check that every caller supplies it.

## Coverage gap

- **Symptom:** A covering or completeness contract excludes cases that it must handle, or an independence test misses one kind of interference.
- **Instance:** A critical-pair set was required to cover every pair of overlapping rewrites (every peak), but could list only dependent ones. Later, a firing that added an identification enlarged what another firing read, yet did not count as interfering.
- **Fix:** Enumerate every way in which one operation can change what another operation reads, including through the equivalences that the specification reads up to.

## Proxy clause

- **Symptom:** A clause stands in for the property that you actually meant, making it stricter or looser than intended.
- **Instance:** "Proper ancestor" stood in for "survives the firing". Elsewhere, a quantifier-motion condition required non-identification where non-use was enough, and its docstring claimed that a fixture proved the stronger form necessary.
- **Fix:** State the property that you actually mean. Check every necessity claim against the witnesses that are actually cited, and keep two claims separate: a condition that cannot be dropped (at least one case fails without it) versus a condition that is exact (every case that it forbids fails). Witnesses for the first claim say nothing about the second.

## Normal-form identity without confluence

- **Symptom:** State identity is decided by normalizing and comparing results, while confluence of the normalizer is assumed or asserted without proof.
- **Instance:** Deleting copied cuts and collapsing double cuts reached non-isomorphic normal forms from the same diagram. Even without cuts, deleting copies is incomplete because the right normal form for conjunctive queries is the core.
- **Fix:** Define state identity directly. Use normalization only where confluence is proved, and never include normalization in a specification merely because someone suggested it earlier.

## Scope creep

- **Symptom:** Chapters, components, or guarantees that nobody asked for.
- **Instance:** A cost model and complexity theorems were added to a specification whose goal was a semantics; they were the least inspectable part of the specification and were deleted.
- **Fix:** Trace every chapter and component back to a stated goal.

## Overclaim

- **Symptom:** A docstring, headline, or theorem name claims more than its formal statement proves.
- **Instance:**
  - A heading claimed "each condition is necessary" above a theorem proving only two of three conditions.
  - A coverage clause was described as strong joinability when it was only an implication that a witness had to prove.
  - An agreement lemma was stated as an if-and-only-if when only one direction held.
  - A spec claimed that identity ignored a structure after checking how one field was read without checking what another field counted.
- **Fix:** Make the prose say exactly what the formal statement says, and move anything unproved to the open list (principle 7: keep theorems true to the goal). When reporting a change, lead with any guarantee that the change gave up; a headline claiming that a request is implemented above a body saying that identity is no longer isomorphism is an overclaim.

## Obscured description

- **Symptom:** A definition's description cannot be understood unless the reader already knows what the definition means.
- **Instance:** A specification had a relation `atom c R ys` (area `c` contains the atom `R(ys)`) and an equivalence `Same c` on the lines of area `c`, and defined `Carries c R xs := ∃ ys, atom c R ys ∧ Forall₂ (Same c) xs ys`. Its description said: "`R(xs)` is drawn in area `c` on lines the same in `c` as `xs`. A morphism's image atom must be carried, not drawn on exactly the image lines, so which of two identified lines an atom is drawn on does not matter." Neither "drawn" nor "carried" was defined anywhere, and the sentence about morphisms belonged in the description of morphism. The description should have said: "`Carries` is `atom` taken up to `Same`: it holds for `xs` when `atom` holds for lines that are `Same`-related to `xs`, entry by entry."
- **Fix:** Follow principle 11 (open each definition's description by stating what it is): start with one sentence saying what the definition is in terms that the reader already knows, move the reason why it exists to the definition that uses it, and cut anything that the first sentence already implies.

## Holdover

- **Symptom:** A clause, docstring, or check still assumes a design decision that has since been reversed.
- **Instance:** After multiset counting was replaced with sets, a change metric still counted duplicates; comments also kept describing a strict layer after that layer was removed.
- **Fix:** After every design change, search for every artifact that encoded the old decision. Whenever an artifact can derive directly from the decision, make it derive (principle 14: make the specification the only statement of the domain) so that the next change leaves nothing to search for.
