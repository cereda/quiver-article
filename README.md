# Quiver: a term-rewriting language for adaptive automata

This repository holds the source of the paper *Quiver: a term-rewriting
language for adaptive automata*, by Paulo Roberto Massa Cereda.

| File | Role |
|---|---|
| `cereda-quiver-2026.tex` | the paper |
| `quiver.bib` | the bibliography |
| `LICENSE` | the licence of the paper |

The figures are drawn with `tikz`, so there are no image files to keep.

## Building

The paper is built with `pdflatex` and `bibtex`, in four passes:

```sh
pdflatex cereda-quiver-2026.tex
bibtex cereda-quiver-2026
pdflatex cereda-quiver-2026.tex
pdflatex cereda-quiver-2026.tex
```

The build artefacts (`*.aux`, `*.log`, `*.blg`, `*.bbl`, `*.pdf`) are not kept
in the repository.

The paper is set in the standard `article` class, in one column, on letter
paper, with one-inch margins.

## The language

Quiver is a small, type-safe term-rewriting language for adaptive automata.
The reference implementation of the language is in
`https://github.com/cereda/quiver`, under the GNU General Public License,
version 3 or later; it ships with a normative language reference, with the
twenty-seven example files and with a test suite.  The reference is the
document that fixes the semantics of the language, and the paper follows it.

## The formalisation

The results of the paper have been formalised in Lean 4.  The formalisation
is the package `quiver`, whose source is at
`https://github.com/cereda/quiver-lean`, under the GNU General Public
License, version 3 or later.  It is built with Lean 4.36 and Mathlib,
pinned to the version of the toolchain, and the build is warning-free.

The formalisation is not a transcription of the paper: it is a development of
its own, in which the definitions are executable, the unbounded evaluation
excepted, and the statements of the paper are consequences of the definitions
rather than remarks about them.  The paper has a section on the
formalisation that describes the correspondence in full; the notes below
summarise it, for the reader who comes to this repository first.

Two remarks are worth repeating here:

* the Lean semantics is the semantics of the **reference interpreter**, not a
  reading of the prose: the twenty-seven example programs of the paper are run
  by both, and their traces are compared byte for byte;
* the claims of the paper that are about the *implementation* rather than
  about the language — the cost model of Section "Complexity and termination" —
  are not statements about the language, and are not what the Lean development
  formalises; the lemmas about the loader and the interactive loop *are*
  formalised, in `Quiver/Loader.lean` and `Quiver/Repl.lean`, because they are
  statements about the behaviour of the loader and of the completion;
* the parser of the reference implementation is formalised as well, in
  `Quiver/Parser.lean`, and the loader is composed with it: the programs of
  the paper are read by the formalised parser, and the checks of
  `Quiver/ParserExamples.lean` compare what it reads with the transcriptions
  of `Quiver/Programs.lean`;
* the budget of a run is a parameter of the semantics, and not a constant of
  it: the module `Quiver/Budget.lean` gives the record `Budget`, whose three
  fields are the fuel of the evaluation, the fuel of the rewriting and the
  number of transitions the run may follow.  Every function of the semantics
  takes the budget as its last argument, and the theorems of the paper hold
  for every budget; the conditions on a counter machine — `CounterMachine.FitsBudget`
  and `CounterMachine.Encodable` — are relative to the budget the run is
  given, and not to a constant of the model.  The budget the encoding of a
  machine needs is derived from the machine, and is `CounterMachine.budget`;
  the theorems that state the theorem of the paper itself — `turing_completeness`,
  `diagonal_termination_iff` and `no_diagonal_termination_decider` — use it,
  and have no condition on the budget of the run;
* the fuel of the evaluation does not change the outcome of an evaluation of a
  term, and the formalisation proves it, in `Quiver/EvalMono.lean`: an
  evaluation that succeeds with a given fuel succeeds with any larger fuel,
  with the same value, the same automaton and the same trace
  (`evalExpr_mono`);
* the fuel of the rewriting does not change the outcome of the application of
  the clauses of a rule either, and the formalisation proves it, in
  `Quiver/RewriteMono.lean`: the application of the clauses of a rule that
  succeeds with a given fuel succeeds with any larger fuel, with the same
  environment, the same automaton and the same trace (`applyClauses_mono`);
  the two monotonicities are the monotonicities of the two functions, and not
  of the whole run, for a budget whose fuel of the rewriting is too small
  keeps the rules of the program from firing; the termination of the unbounded
  computation is therefore stated with the thresholds that the program needs,
  and the predicate is `Terminates`;
* the number of transitions the run may follow does not change its outcome
  either, and the formalisation proves it, in `Quiver/RunMono.lean`: a run that
  terminates within a given number of transitions terminates with the same
  result, and with the same trace, when it is allowed any larger number of
  transitions (`recognizeAux_mono`); `Quiver/RunCong.lean` proves that the
  semantics reads the budget through its fuels only (`recognizeAux_cong`),
  and states the theorem at the level of the budget (`recognize_mono`,
  `acceptedResult_mono`); the number of transitions is therefore the only
  part of the budget whose increase never changes the behaviour of the run;
* the rewriting of a step is always finite — a sweep fires once per matching
  transition — and the formalisation proves it, in `Quiver/RewriteFinite.lean`:
  the application of the clauses is given without a fuel, as a well-founded
  recursion (`applyClausesFinite` and its three companions), and the theorem
  `fuel_correspondence` says that the bounded application agrees with it as
  soon as the fuel is large enough; the theorems `applyClauses_finite` and
  its three companions say that the bounded application reaches the result of
  the unbounded one after a finite number of fuel units, and stays there.  The
  fuel of the rewriting is therefore an artefact of the formalisation, and not
  a bound of the language;
* the scheme of the article — the one that gives a state to each instruction
  of the machine — is formalised in `Quiver/Literal.lean`, and the simulation
  it describes is proved in `Quiver/LiteralSim.lean` and
  `Quiver/LiteralRun.lean`: the theorem `acceptedResult_qcomputation` says
  that the program the scheme gives accepts the word when the machine accepts
  it, and `articleMachine_acceptedResult` is the same statement for the
  program of the article, `counter-machine.quiver`, and the machine of the
  example; the budget of the run is derived from the machine, as
  `QMachine.budget` says, and the only part of it the theorem leaves free is
  the number of transitions; the two modes of the interpreter agree on that
  program too, and `Quiver/LiteralNondet.lean` proves it: the automaton of the
  run of the scheme is functional at every state the run reaches, because the
  insertion of a transition clears the transitions that have the same key, and
  the theorem `literal_acceptedResultNondet_eq_recognize` is the agreement of
  the two modes for the scheme, trace included;
* the simulation is efficient, and the formalisation says how efficient it is,
  in `Quiver/Steps.lean`: the run of the encoded program needs one transition
  per symbol of the word, one per instruction of the machine, and two more
  besides (`CounterMachine.steps_suffice`), and a run that accepts within a
  given number of transitions yields a computation of the machine that fits in
  that number (`CounterMachine.steps_needed`);
* the non-deterministic mode of the interpreter is formalised too, and the two
  modes agree on the encoded program: `Quiver/Nondet.lean` proves that the
  non-deterministic recognition of a program whose automaton stays functional
  at the states the run reaches is the deterministic recognition of it
  (`recognizeNondet_eq_recognize`), and `Quiver/NondetAdequate.lean` applies
  the theorem to the encoded program of a counter machine: the theorem
  `acceptedResultNondet_eq_some_iff` says that the non-deterministic
  recognition of the encoded program accepts the encoded word exactly when the
  machine accepts the word it reads, and `turing_completeness_nondet` and
  `turing_completeness_accepts_nondet` are the reduction and the theorem of
  Turing-completeness in that mode, with no condition on the budget of the
  run;
* the evaluation of a term may diverge — the interpreter bounds the number of
  steps of a run, and not the evaluation of the terms of the rules — and the
  formalisation says so explicitly, in `Quiver/Divergence.lean`: the
  self-application, the term that applies a closure to itself, has no value at
  any fuel (`evalExpr_omega_none`), and so it has no value in the unbounded
  model either;
* the divergence gap is stated exactly, in `Quiver/EvalUnbounded.lean`: the
  module gives the evaluation of the terms without a fuel, the unbounded
  evaluation being the limit of the bounded evaluations, and the theorem
  `evalUnboundedExpr_none_iff` says that the unbounded evaluation of a term
  fails if and only if its evaluation fails at every fuel; the first-order
  fragment has no divergence at all, and the theorem
  `evalUnboundedExpr_firstOrder` says that the unbounded evaluation of a
  first-order term is decided by the bounded evaluation with the fuel of the
  depth of the term;
* the rewriting of a step needs no fuel of the evaluation either, and the
  formalisation proves it, in `Quiver/RewriteUnbounded.lean`: the module is a
  parallel one, which gives the application of the clauses with a
  *parameterised evaluator* — the evaluator is what evaluates the terms of the
  clauses, and the unbounded evaluator is the evaluator of the reference
  implementation — and the two models agree
  (`applyClausesFiniteUnbounded_eq_some_iff`); the divergence gap of the
  rewriting is stated exactly as well
  (`applyClausesFiniteUnbounded_none_iff`): the application without a fuel
  fails if and only if the bounded application fails at every fuel of the
  rewriting and at every fuel of the evaluation;
* the fuel of the evaluation is not needed by the terms that mention no
  function, and the formalisation says so explicitly, in
  `Quiver/FirstOrder.lean`: the evaluation of a first-order term does not
  change when the fuel grows, as soon as the fuel is at least the depth of
  the term (`evalExpr_firstOrder_stable`), and gives the same result with
  any larger fuel (`evalExpr_firstOrder_mono`); the terms of the encoding of
  a counter machine are first-order, and their depth is at most the number of
  the counters of the machine plus five (`encoding_terms_firstOrder`), so the
  fuel of the evaluation that the budget of the machine gives — the number of
  the counters plus eight — is more than enough
  (`eval_machinePattern_depth` and `eval_machineTerm_depth`); the constant
  eight of `CounterMachine.budget` is an artefact of the bounded model, and
  not a bound of the language;
* the fuel of the evaluation does not change the outcome of the *run* either,
  and the formalisation proves it, in `Quiver/EvalFuel.lean`: two budgets that
  evaluate the terms of the rules of the program the same way give the same
  run, with the same answer and the same trace (`recognize_stable`,
  `acceptedResult_stable`); the terms of the first-order fragment are
  evaluated the same way by every budget whose fuel is large enough
  (`clauseStableAt_of_firstOrder`), and the answer of the run of the encoded
  program of a counter machine does not depend on the fuel of the evaluation
  as soon as the fuel is at least the number of the counters of the machine
  plus five (`acceptedResult_encoded_cong`,
  `acceptedResult_encoded_budget_cong`);
* the thresholds of the predicate `Terminates` are necessary, and the
  formalisation proves it, in `Quiver/Sharpness.lean`: there is a program whose
  run terminates with every budget whose fuels are above the thresholds that
  the program needs, and whose run does *not* terminate with any budget whose
  fuel of the rewriting is below its threshold, whatever the number of
  transitions the run is allowed to follow (`Terminates_needs_thresholds`);
* the budget is an artefact of the bounded model, and the answer of the run of
  the encoded program does not depend on it: `Quiver/BudgetIndependent.lean`
  proves that two budgets in which the machine is encodable give the same
  answer (`CounterMachine.accepts_budgetIndependent`), and that the answer is
  the outcome of the computation of the machine
  (`CounterMachine.answer_of_budget`); the module contrasts the bounded
  question, which is decidable (`boundedDecide_correct`), with the unbounded
  one, which is not (`no_unbounded_decider`, given the theorem of Minsky);
* the trace of a run is a certificate of its outcome, and the formalisation
  proves it, in `Quiver/TraceCert.lean`: a certificate is the list of the steps
  of the run, one per transition, and the module gives the certified run, the
  mirror of the run that keeps its certificate, and proves that the two agree
  (`cert_agree`); the certificate is finite data that can be checked against
  the program, and the checker is sound (`checkCert_sound`) and complete
  (`checkCert_complete_run`): every run that terminates has a certificate that
  checks; the certified run and the run terminate together (`cert_terminate`),
  and the rendering of the certificate is the trace of the run
  (`certRun_render`);
* the cycle guard of the reference interpreter is formalised in
  `Quiver/Guard.lean` **in its corrected form**, and the modules
  `Quiver/GuardSound.lean`, `Quiver/GuardClauses.lean` and
  `Quiver/GuardCycle.lean` prove that the refusal of the guard is sound: the
  program the guard refuses never accepts.  The module
  `Quiver/GuardNondet.lean` proves the same for the non-deterministic mode,
  where the closure follows every internal transition that leaves a state and
  not only the first one.  The analysis of the reference interpreter has three
  holes, which the formalisation exposes and closes; the paper records them,
  in the section on the cycle guard and in the section on the formalisation.

## Citing

The paper is a preprint, deposited on Zenodo:

```bibtex
@misc{cereda2026quiver,
  author    = {Cereda, Paulo Roberto Massa},
  title     = {Quiver: a term-rewriting language for adaptive automata},
  month     = dec,
  year      = 2026,
  version   = {v1},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.25138881},
  url       = {https://doi.org/10.5281/zenodo.25138881},
}
```

Every part of the project has a DOI of its own:

| Work | Where it is |
|---|---|
| The paper (preprint) | [10.5281/zenodo.25138881](https://doi.org/10.5281/zenodo.25138881) |
| The reference implementation | [10.5281/zenodo.25149560](https://doi.org/10.5281/zenodo.25149560), [release `v3.0.2`](https://github.com/cereda/quiver/releases/tag/v3.0.2) |
| The formalisation | [10.5281/zenodo.25149728](https://doi.org/10.5281/zenodo.25149728), [release `v0.1.0`](https://github.com/cereda/quiver-lean/releases/tag/v0.1.0) |
| The Rust implementation | [10.5281/zenodo.25149735](https://doi.org/10.5281/zenodo.25149735), [release `v3.0.2`](https://github.com/cereda/ruiver/releases/tag/v3.0.2) |

The Rust implementation is an independent implementation of the language; the
paper does not discuss it.

The metadata of the citation is in [`CITATION.cff`](CITATION.cff), which GitHub
renders under "Cite this repository".

## Licence

The source of the paper is free software, under the GNU General Public License,
version 3 or later; the text of the licence is in the `LICENSE` file.  The
paper itself is deposited on Zenodo under the Creative Commons Attribution 4.0
International licence.

