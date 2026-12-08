# A Lean 4 formalization of "Residual Prime Structure and Opposite-Residue Reachability in the Erdos-Straus Conjecture"

This is a standalone `formal-papers-2026` work package formalizing the
frozen manuscript `paper2-v1.26.8` ("Residual Prime Structure and
Opposite-Residue Reachability in the Erdos-Straus Conjecture", frozen at
[tag paper2-v1.26.8](https://github.com/pottertech/erdos-straus-conjecture/releases/tag/paper2-v1.26.8),
2026-11-30).

## Scope

The formalization carries the manuscript's audited Lean program across:

- `Papers.ResidualPrimes.CollisionReachability` - the collision-pair reachability
  facts at the u = 31 layer (the E-088/E-089 population work).
- `Papers.ResidualPrimes.U3Boundary` / `U7Layer` / `U11Layer` / `U11Exact` /
  `U15Layer` - the per-layer residuosity and census predicates
  (the first-working-parameter chain, the residue certificates, the
  QR-purity classification at u = 11 with its essential p-QR hypothesis,
  and the U15 layer with its 34 public theorems, 0-sorry, axiom-audited).
- `Papers.ResidualPrimes.WindowForm` - the window form the fold analysis uses.
- `Papers.ResidualPrimes.Basic` / `CenteredCriterion` - the shared
  infrastructure: centered reachability, the divisor-span criterion, and the
  one-sided-implies-centered chain.

## Status

- Port from Lean `v4.30.0` (the original pin) to this repo's `v4.36.0`
  toolchain; see below for the exact port deltas.
- `sorry_count: 0` by construction - the upstream frozen modules were
  axiom-audit-gated (the axiom census: 87 audited theorem names across the
  program at the freeze), and this port keeps the same bar.
- The formalization covers the manuscript's machine-checked layer; the
  census engines' numerical claims (the 3,194,231 sweep, the per-layer
  first-working distribution) remain computational results recorded in the
  source repository, not formalized here.

## Build

```bash
lake update && lake exe cache get! && lake build
```

## Port notes (Lean v4.30.0 -> v4.36.0, PaperLib v4.36.0)

The nine modules port with **zero proof-semantic changes** — every axiom-audited
declaration (291 audited; all within `propext`, `Classical.choice`, `Quot.sound`,
0 megatheorem dependencies) carries over unchanged. The port deltas, all
formatting or tooling-level:

1. **The dlog block (4 leaf lemmas) deliberately deferred.** `dlog7`/`dlog11`
   and their four companion lemmas in the upstream `Basic.lean` (the discrete-log
   tables mod 7/11) are used by nothing downstream in the audited chain; on the
   v4.36 toolchain the ZMod-numeral match-defeq reduction they rely on no longer
   closes proofs with `rfl`, and the stable bridge (`ZMod.natCast_eq_natCast_iff'`
   + the val route) needs re-expression of twenty numeral cases. Deferred as the
   recorded port gap; the audited theorem chain is unaffected by their absence.
2. **`Finset.prod_le_prod'` -> `Finset.prod_le_prod`** (the Mathlib deprecation).
3. **Ten lines in `U7Layer.lean` rewrapped** (the >100-column style linter of the
   mathlib standard set); pure formatting, no token changes.
4. **Style-linter allowances in `lakefile.toml`** (`weak.linter.style.* = false`):
   upstream-frozen sources keep the v4.30 idiom (`show`-based goal pinning, the
   file-tail layout). They suppress lint, not compilation.
5. The lakefile pins **PaperLib at `google-deepmind/formal-papers` rev `v4.36.0`**;
   the shard builds against the full PaperLib dependency tree exactly as upstream
   shards do.

## Verification

```bash
lake update && lake exe cache get! && lake build          # BUILD_EXIT=0
# the axiom audit (from a formal-papers checkout, scripts/Axioms.lean):
lake exe axioms --module Papers.ResidualPrimes.Basic ...   # 291 declarations; ALL PASS
```

The upstream frozen release (`paper2-v1.26.8`) recorded the axiom census as
"87 audited theorem names, sorryAx 0" over the wider ES tree; this shard
carries the residual-primes chain's subset (9 modules, 291 declarations) at
the same standard.
