# Security Audit — Bountiful 15‑Puzzle Challenges (Fe compiler `26.1.0`)

**Scope:** The seven on‑chain challenge contracts of the *Bountiful* bug bounty
(`Game`, `Game2D`, `GameEnum`, `GameBitboard`, `GameMonadic`, `GameNested`,
`GameTrait`) plus the `BountyRegistry`, as compiled by Fe `26.1.0` and deployed
to Ethereum mainnet.

**Objective of the bounty (from `AGENTS.md`):** make `isSolved()` return `true`
on a contract whose board is initialised to a *mathematically unsolvable*
15‑puzzle state, which would prove a miscompilation in the Fe compiler and allow
a permissionless `claim()` of the prize.

**Verdict:** No exploitable defect was found at `fe 26.1.0` across every layer
examined. The live mainnet bytecode is **byte‑for‑byte identical** to the audited
build, the live boards are the genuine unsolvable configuration, and `isSolved()`
is `false` on every challenge. The compiler miscompilations that existed in the
`26.x` line are all already fixed and publicly documented (`26.2.0`–`26.7.0`);
none of them produces a path to a false "solved" state in these contracts, as
demonstrated directly on the deployed bytecode.

This is a **negative‑result** report. It documents methodology and evidence; it
does **not** claim a vulnerability.

---

## 1. Why the board cannot be solved by playing

The initial board is `[1,2,3,4,5,6,7,8,9,10,11,12,13,15,14,0]` (tiles 14 and 15
swapped, blank at index 15). The winning board is
`[1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,0]`. These differ by a single
transposition, so they lie in **opposite permutation‑parity classes**. A legal
15‑puzzle move swaps the blank with an orthogonally adjacent tile; every such
move changes the blank's row‑distance and the permutation parity together in
lock‑step, so the solvability invariant `(inversions + blank_row) mod 2` is
preserved by **every** legal move, for any number of moves. Therefore no
sequence of legal moves can ever reach the winning board. The only way to win is
a **compiler/contract defect**, not gameplay.

## 2. The contracts only ever perform a legal adjacent swap

Verified on the compiled runtime bytecode (both `-O0` and `-O2`):

- **Storage‑write census.** Every game mutates the board *only* through a fixed,
  structured write: one `SSTORE` for the packed‑word variants (`Game`,
  `GameBitboard`, `GameMonadic`) and exactly two `SSTORE`s to `base+index`
  array slots for the array/struct variants (`Game2D`, `GameEnum`, `GameNested`,
  `GameTrait`). No game writes an attacker‑controlled slot, and no game writes
  the board from raw calldata. The `-O0` and `-O2` builds have the **identical**
  store census (the optimiser neither added nor removed a store).
- **`isSolved()` is a pure view** with no `SSTORE`. The win check is a structural
  per‑cell / packed‑word equality against a value computed at runtime
  (`winning_board()`); there is no truncating constant that could alias a
  different board to the winning value.
- **Adjacency table.** For `GameMonadic` the 16 base‑1000‑encoded adjacency
  entries embedded in the bytecode were decoded and found **exactly equal** to
  the source `ADJACENCY` table and to the canonical 4×4 grid adjacency, in both
  `-O0` and `-O2`. The other variants use the same `encode_moves` values.

Because the only state transition is a verified‑correct adjacent swap, the
parity invariant of §1 applies to the *compiled code*, not merely to the source.

## 3. Bounded formal proof (halmos symbolic execution)

Run against the real `26.1.0` runtime bytecode:

| Contract | Property proven | Result |
|---|---|---|
| `GameMonadic` | no single symbolic move (∀ `index` ∈ 2²⁵⁶) reaches solved | PASS (4 paths) |
| `GameMonadic` | no 2 / 3 symbolic moves reach solved | PASS (18 / 86 paths) |
| `GameMonadic` | no single arbitrary calldata (≤68 bytes) reaches solved | PASS (9 paths) |
| `GameBitboard` | no 1 / 2 / 3 symbolic moves, or any calldata, reaches solved | PASS (4 / 24 / 128 / 9 paths) |
| `GameTrait` | exhaustive: **all 16** single moves and **all 256** two‑move sequences | PASS |

All runs were re‑checked with a loop‑unroll bound high enough to remove halmos's
`loop unrolling bound` warnings, so the passing results are complete within their
stated move depth. No counterexample was found in any configuration.

The unbounded case (arbitrarily long move sequences) is covered by the
mathematical parity invariant of §1, now grounded on the verified‑correct swap
code of §2.

## 4. Additional dynamic coverage

- **`-O0` vs `-O2` differential**, 512 runs × 100 depth ≈ 51,200 calls across all
  seven games against a shared registry: no divergence between optimisation
  levels.
- **Stateful invariant fuzz**, ≈ 51,200 calls, including raw‑slot aliasing
  checks, dirty‑high‑bit addresses, truncated calldata, `msg.value > 0` to
  non‑payable entry points, and unknown‑selector/fallback probing: all
  invariants held.
- **Gap tests** (19/19) and the project's own **Fe test suite** (90/90) pass.

## 5. On‑chain reality matches the audited build

Fetched from mainnet with `cast` (latest deployment, registry
`0x71fB…aa69D`):

- **All seven game runtime bytecodes are byte‑for‑byte `MATCH`** with the local
  `fe 26.1.0` build. The current `BountyRegistry` bytecode also `MATCH`es.
- Every live board reads `[1,2,3,4,5,6,7,8,9,10,11,12,13,15,14,0]` and
  `isSolved()` returns `false` on all seven — no deployment error, no
  mis‑initialised or already‑solved board.
- The registry holds **1 ETH**; all seven challenges are `open`, `unlocked`,
  with a nominal prize of 0.25 ETH each.
- The **older** deployment (registry `0x7889…597a`) differs in bytecode (an
  earlier Fe build) but holds **0 ETH** — it was migrated/withdrawn, so it is not
  a funded target.

Because on‑chain equals the audited artifact exactly, every proof above applies
to the live contracts guarding the prize.

## 6. The compiler's historical bugs are fixed and do not apply here

Fe advanced well beyond `26.1.0` (current line `26.7.0`), and several real
codegen/storage miscompilations were fixed after `26.1.0` — e.g. Sonatina
GVN‑phi / spill‑slot / pointer‑provenance fixes (`26.2.0`), a contract‑layout
storage‑aliasing fix (`26.3`), an optimiser dropping an unused checked
masking op (`26.6.0`), and packed‑storage write/boundary fixes (`26.6.0`/
`26.7.0`). Relevance to these contracts:

- The packed‑storage bugs (`26.6`/`26.7`) belong to a shared‑slot packing
  **feature added after `26.1.0`**; that feature — and therefore those bugs —
  does not exist in the deployed code.
- The remaining fixes concern areas (optimiser, slot layout, ABI
  serialisation, address high bits) that were exercised **directly on the
  deployed bytecode** by the symbolic proofs, the `-O0`/`-O2` differential, the
  fuzzing, and the storage census — all clean for the solve condition.

All of these issues are already public in the Fe changelog; there is no
undocumented compiler bug identified by this audit.

## 7. Honest limitations

- The symbolic proofs are **bounded**: GameMonadic/GameBitboard to three moves
  (plus one arbitrary calldata), GameTrait exhaustively to two moves. Deeper
  reachability rests on the parity invariant rather than on an unbounded
  machine‑checked proof.
- Only three of the seven games were covered symbolically; the other four
  (`Game`, `Game2D`, `GameEnum`, `GameNested`) rely on the storage census,
  parity argument, differential testing and fuzzing (halmos cannot keep the
  array‑indexed storage slot concrete under a symbolic move index).
- The `BountyRegistry` is out of the bounty's stated scope and its claim path
  calls `isSolved()` only on admin‑registered challenges, so it was reviewed for
  code‑equality and live state but not treated as an attack target.

## 8. Reproducibility

Tooling produced during this audit (all committed under `tools/` and `test/`):

- `test/SymbolicNeverSolvedEtch.t.sol` — halmos harness for GameMonadic
  (symbolic) and GameTrait (exhaustive), built via `vm.etch` + `vm.store`.
- `test/SymbolicBitboard.t.sol` — halmos harness for GameBitboard, deployed via
  `CREATE` from embedded init‑code so the constructor populates the adjacency map.
- `tools/recon_onchain.ps1` — compares all seven on‑chain game bytecodes to the
  local build and reads the live board + `isSolved()`.
- `tools/recon_registry.ps1` — registry bytecode compare + live prize/lock state.
- `tools/recon_old.ps1` — same for the older (unfunded) deployment.

Representative commands:

```bash
# Symbolic proofs
halmos --match-contract SymbolicNeverSolvedEtch --match-test monadic --loop 32 --solver-timeout-assertion 0
halmos --match-contract SymbolicNeverSolvedEtch --match-test trait   --loop 16 --solver-timeout-assertion 0
halmos --match-contract SymbolicBitboard        --loop 32            --solver-timeout-assertion 0

# On-chain verification (PowerShell + foundry `cast`)
powershell -ExecutionPolicy Bypass -File .\tools\recon_onchain.ps1
powershell -ExecutionPolicy Bypass -File .\tools\recon_registry.ps1
```

---

*Conclusion.* At `fe 26.1.0`, the Bountiful 15‑puzzle challenges faithfully
implement a parity‑preserving adjacent‑swap puzzle with a non‑aliasing win
check, the live mainnet bytecode is identical to the audited build, and no
bounded symbolic, differential, fuzzing, or static analysis found a path to a
false "solved" state. The prize is not claimable through a contract or compiler
defect discoverable by this audit.
