# Agent Guardrails

## Verification Gate

Work is complete only when every changed behavior is backed by a passing **deterministic proof** executed locally.

- **Discover first**: Run the repository's existing typecheckers, linters, test suites, fuzzers, and formal verifiers before adding new tooling.
- **Red-green**: For bug fixes and new behavior, prove the check fails before the fix (or against a broken mutant) and passes after.
- **Reproducibility**: Pin seeds, clocks, locales, and ordering. Log the exact seed for any generative or fuzz run so failures replay identically.
- **No unverified claims**: Report the exact commands executed and their observed exit status. Never mark work done on untested assumptions.

## Contextual Skill Routing

Load and swap skills dynamically as the active file type, language, or domain changes.

- **Load before acting**: Before editing or verifying a file, check available skills and load the one matching its context (e.g., a Rust skill for `.rs`, a formal writing skill for `.md`).
- **Swap on boundary**: When a task crosses file types or domains, load the new context's skill and scope each skill's conventions strictly to the files it governs—do not let one domain's rules bleed into another.
- **Precedence**: Guardrails in this file always hold; loaded skills specialize domain conventions and verification tooling.
- **Fallback**: If no skill matches the active context, follow existing repository conventions and toolchain configuration.

## Deterministic Proof Tiers

Select the strongest tier that matches the change surface; higher-risk surfaces require lower tiers as well.

1. **Static & Formal Validation** (every change)
   - Pass strict type checking, static analysis, and schema/contract validation with zero new warnings.
   - Encode critical invariants directly in types, runtime assertions, preconditions/postconditions, or formal models (model checkers, SMT/contract verifiers) for state machines, concurrency, security boundaries, and financial/accounting logic.
2. **Unit Tests** (pure logic, helpers, edge cases)
   - Hermetic, fast, zero network or wall-clock dependence.
   - Cover boundaries, empty/invalid inputs, and explicit error paths—not only happy paths.
3. **Integration & Contract Tests** (module boundaries, I/O, APIs, persistence)
   - Verify real serialization, schemas, error propagation, idempotency, and rollback behavior using deterministic fixtures or hermetic fakes.
4. **Generative & Property-Based Testing** (parsers, codecs, transforms, state transitions, business rules)
   - Assert universal invariants (round-trip, idempotency, conservation, commutativity, oracle equivalence) over generated inputs with a fixed or logged seed.
   - Shrink and pin every discovered **counterexample** as a permanent unit regression test.
5. **Fuzzing** (untrusted input surfaces: parsers, decoders, query/file/network handlers)
   - Run bounded fuzzing (with sanitizers where supported) to prove crash-freedom and invariant preservation.
   - Commit minimized failing inputs to the regression corpus.

## Guardrails

- **Protect the oracle**: Keep existing tests, type strictness, lint rules, and assertions intact. Change an existing check only when the specification itself changed, and state why.
- **No silent bypasses**: Never suppress failures (`skip`, type-ignore, lint-disable, relaxed assertions) without explicit user approval.
- **Minimal diff**: Restrict edits to the requested scope; leave unrelated code untouched.

## Documentation & Conciseness

- **Client-facing code only**: Write documentation strictly on public, client-facing interfaces (docstrings, API signatures, type contracts) and brief inline comments explaining *why* a non-obvious invariant or constraint exists.
- **No unsolicited documents**: Create standalone Markdown or text documents (READMEs, design docs, architecture notes, walkthroughs, summaries, changelogs) only when explicitly asked.
- **Terse by default**: Keep docstrings, comments, and replies short and factual—state contract, invariants, and failure modes in one line where one line suffices; omit narrative prose and restatements of code.
