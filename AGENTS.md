This is a Blood package (`package.blood` + `.blood` files).
Keep the manifest at the root. Put implementation files in `src/data/`,
`src/state/` or `src/ui/` and tests in `tests/*_test.blood`. See the
[source layout](ARCHITECTURE.md#source-layout) for responsibilities.
Run `blood guide` for syntax/laws, `blood guide std` for typed stdlib signatures, and `blood guide list` for all topics.
Run `blood check` and `blood test` after edits (both auto-sync disk).

## Branch cleanup

After merging into `main`, delete the merged branch from `origin` once you
confirm its tip is still the one merged and no open PR depends on it.
Keep branches merged only into another feature branch until they reach `main`.

## Correctness is part of every change

Read [VERIFICATION.md](VERIFICATION.md) for current obligations, limits and commands.
Use only Blood's compiler, ownership and effect checks, refinements, contracts,
tests, std.Tape and official verify package. No extra languages, external
solvers, proof assistants or parallel verification toolchains.

Classify the behavior being changed, even when it lives in a view.

1. **Presentation** (layout, animation, navigation, charts) needs compiler
   checks, relevant unit and interaction tests and visual comparison when useful.
2. **Data** (inventory, aggregation, history, filtering, search, serialization,
   configuration and transforms) also needs explicit invariants, meaningful
   types, appropriate contracts, boundary cases and generated properties.
3. **Critical** (parsing, buffers, concurrency, integrity, resource lifetimes,
   permissions, enrollment, authorization, retention and privacy) also needs a
   safety specification, documented assumptions, reproducible failures and
   exhaustive finite models where feasible. Explain gaps. Evaluate native
   proof support when available.

Keep transitions deterministic and reuse them in models. Isolate effects,
inject time and inputs, and use independent reference checks where useful.
Investigate implementation failures first. Preserve meaningful witnesses as
regressions. Explain an incorrect specification before changing it and record
the architectural decision. Never silently weaken requirements, remove a
failing invariant or lower limits to hide failures. Document any loss of
assurance when replacing exhaustive checks with samples. Report unresolved
failures, bounds, trusted boundaries and model differences. Neither samples
nor bounded runs constitute proofs. A closed model only covers its stated domain.

Iterate with targeted tests and Blood's default caches. Measure before tuning.
Keep cheap checks in the normal suite. Tag expensive searches separately and
run complete campaigns at milestones, along with native build and UI checks.
Update the inventory and coverage when behavior or exploration changes.
