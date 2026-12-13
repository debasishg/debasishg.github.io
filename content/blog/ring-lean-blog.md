+++
title = "Proving a lock-free ring's arithmetic in Lean, from a Rust implementation"
date = 2026-12-13
description = "The unsafe code in a lock-free ring buffer trusts its index arithmetic completely. How Charon and Aeneas translate that arithmetic from the production Rust into Lean 4, where it is proved for every head, every tail and every power-of-two capacity, and how CI keeps the proofs tied to the code."
template = "page.html"

[taxonomies]
tags = [
  "rust",
  "unsafe-rust",
  "lean",
  "aeneas",
  "charon",
  "formal-verification",
  "theorem-proving",
  "lock-free",
  "spsc-queue",
  "ring-buffer"
]
+++

# Proving a lock-free ring's arithmetic in Lean, from a Rust implementation

`ringmpsc-rs` is a lock free MPSC channel built from one SPSC ring per producer. I have [blogged](https://debasishg.github.io/tags/lock-free/) quite a bit on the various architectural aspects of the ring buffer and the thoughts that went behind making the data structure safe and performant. The core ring buffer crate is hosted on my [github repo](https://github.com/debasishg/ringmpsc-rs/tree/main/crates/ringmpsc). 

A basic understanding of the architecture of the ring-buffer will be useful to get a better feel of how the safety features are plugged into the data structure.

## The Ring Arithmetic

One of the core architectural aspects of any in-memory data structure is its safety. For our ring, one aspect of "safety" implies memory safety in Rust: the ring's unsafe code must never cause undefined behaviour, whatever safe code calls it. Note our ring buffer stores items in a raw buffer of possibly uninitialized data and accessed through pointers. So the compiler can't check these accesses. However we need to ensure the following 3 invariants that must hold for proper safety of the data structure:

1. In bounds: every access stays inside the buffer. Otherwise the ring hands out memory it doesn't own.
1. No overlap: the producer's writable slots and the consumer's readable slots never coincide. Otherwise two threads race on the same slot.
1. Initialized reads only: the consumer reads only slots the producer has written and published. Otherwise it reads garbage, which is what happened in [#17](https://github.com/debasishg/ringmpsc-rs/issues/17) - see below for details.

All the above three invariants depend on the index calculations, what we call the ring arithmetic, explained below. 

1. which slot a sequence number maps to
1. how many slots are free to write or ready to read
1. length of the contiguous window available before the buffer wraps

The `unsafe` blocks trust those numbers completely. When you have a window's starting slot + its length ever run past the end of the buffer, the reservation handler hands out memory past the buffer. On the consumer side, if the readable count is too large, the consumer reads slots that were never written. Both are safety violations. If a producer's window overlaps the consumer's, two threads can race on the same slot.

> A sidenote on scope - these invariants are about memory safety only. They don't address safety in the broader sense of the term e.g. no lost messages or no deadlocks. The arithmetic is necessary but not sufficient. The Acquire/Release ordering on head and tail must be correct too, so that a slot's contents are visible before its index is. Loom and Miri test that part, while Lean proves the arithmetic. 

## Existing Guardrails and where they fall short

The implementation already had guardrails for the above verifications. Miri and loom both run the real ring but only on inputs the tests drive and loom only runs small scenarios. Quint checks every state of the model, but only for a ring of 4 slots. None of the tools proves the arithmetic *for every input*. This post closes the gap with Lean 4, proving the above constraints on the production ring's index arithmetic.

> We also have a separate Verus-verified version of the ring, but it's a hand-written copy rather than the production code, so I leave it out here.

And yet, the subtleties of the implementation of this arithmetic had bitten us before. Here's the exact scenario that slapped us on the face:

1. the consumer keeps a cached copy of `tail`
1. after a batch consume that copy could fall behind `head`
1. the code computed the number of readable items as `tail - head`, which wrapped around to a huge number
1. safe code could ask for an empty ring for data and get back memory that had never been written - [#17](https://github.com/debasishg/ringmpsc-rs/issues/17)

The tests missed it because none of them mixed those 2 calls. Our Quint model missed it because its integers never wrap. The fix was one comparison: if `tail <= head` there's nothing to read. We implemented the change, but any such fix is only as good as the next refactor. And regression tests are only limited to what we thought at that point in time. 

## Filling the Gap

The solution ? Make the fix a theorem - for every head, every tail and every power-of-two capacity, `read_window` returns nothing exactly when `tail <= head`. Otherwise it returns a window that stays inside the buffer and never reaches past tail. If someone brings back the old subtraction based computation of readable items in `window.rs`, the proof no longer goes through and CI fails. Lean didn't find this bug, but it now makes sure that it doesn't come back.

## Lean and Rust

Here are the steps followed to induct Lean 4 proofs in the ring-buffer data structure.

### Step 1: give the arithmetic its own file

Proof tools for Rust work best on small, pure functions. The ring's index math used to be inline in `ring.rs`, mixed in with atomics and raw pointers. The first change was to move all of it into one module, `crates/ringmpsc/src/window.rs`, and have the ring call it. The functions follow a few rules so that the translation to Lean is mechanical:

- safe, pure and non-generic, with no pointers or atomics
- `if`/`else` instead of `min` or `saturating_sub`, so Lean needs no model of those trait methods
- no loops and no early returns
- each function documents its preconditions under `# Requires` and the theorems about it under `# Proves`

Here is the producer's window, the function that decides which slots `reserve(n)` may write:

```rust
/// Buffer window `(idx, len)` for a reservation of up to `n` slots at `tail`.
///
/// # Proves
/// - `idx < cap`
/// - `idx + len <= cap`
/// - `len <= n`
/// - `n >= 1 -> len >= 1`
pub(crate) const fn write_window(tail: u64, n: usize, cap: usize) -> (usize, usize) {
    let idx = slot_index(tail, cap - 1);
    let room = cap - idx;
    let len = if n < room { n } else { room };
    (idx, len)
}
```

`Ring::make_reservation` calls it and passes the result straight to `unsafe` code:

```rust
let (idx, contiguous) = crate::window::write_window(tail, n, self.capacity());
  // SAFETY: ... [idx, idx+contiguous) is within the buffer and disjoint from the
  //    consumer's [head, tail) (INV-MEM-02, INV-SEQ-01, ...)
  //    [lean: write_window_spec, reservation_disjoint, free_space_stale_conservative]
  unsafe {
      let slots = NonNull::new_unchecked(self.slot(idx));
      Reservation::new(slots, contiguous, self)
  }
```

That `[lean: ...]` tag is where the proofs connect to the code. We come back to it below.

### Step 2: setup the Lean generation pipeline

We don't write a Lean copy of `write_window`. Instead we use two tools that generate one from Rust:

1. **Charon**, a compiler frontend, compiles the crate with a pinned nightly `rustc` and extracts the MIR of `ringmpsc_rs::window` into LLBC, a cleaned-up intermediate form.
2. **Aeneas** turns the LLBC into a pure functional Lean program in `lean/RingmpscRs/Funs.lean`.

This is what comes out for `write_window`:

```lean
/-- [ringmpsc_rs::window::write_window]:
    Source: 'crates/ringmpsc/src/window.rs', lines 93:0-98:1 -/
def window.write_window
  (tail : Std.U64) (n : Std.Usize) (cap : Std.Usize) :
  Result (Std.Usize × Std.Usize)
  := do
  let i ← cap - 1#usize
  let idx ← window.slot_index tail i
  let room ← cap - idx
  if n < room
  then ok (idx, n)
  else ok (idx, room)
```

It's ok not to understand the whole stuff. However two details matter here. Every arithmetic step returns a `Result`: `cap - 1#usize` *fails* if `cap = 0`. Note this is exactly where Rust would panic on overflow. And `Std.Usize` has no fixed width, so a theorem about it holds on both 32-bit and 64-bit targets. Nobody edits this file. It is regenerated from `window.rs`, so it can't drift from the code.

### Step 3: state and prove what the `unsafe` code needs

The hand-written theorems live in `lean/RingLean/Window.lean`. Here is the one for `write_window`:

```lean
theorem write_window_spec (tail : U64) (n cap : Usize) (k : Nat) (hcap : cap.val = 2 ^ k) :
    write_window tail n cap ⦃ idx len =>
      idx.val = tail.val % cap.val ∧ idx.val < cap.val ∧
      idx.val + len.val ≤ cap.val ∧ len.val ≤ n.val ∧
      len.val = min n.val (cap.val - idx.val) ∧
      (1 ≤ n.val → 1 ≤ len.val) ⦄ := by
  have hpos : 1 ≤ cap.val := by rw [hcap]; exact Nat.one_le_two_pow
  unfold write_window
  step as ⟨i, hi⟩
  step with slot_index_spec tail i cap k hcap (by omega) as ⟨idx, hidx, hlt⟩
  step as ⟨room, hroom⟩
  split <;> simp only [spec_ok] <;> refine ⟨hidx, hlt, ?_, ?_, ?_, ?_⟩ <;> scalar_tac
```

The `⦃ … ⦄` form says two things at once: the function returns `ok`, so it **cannot panic**, and the result satisfies the postcondition. When you interpret this for a ring, that means: for every `tail`, every `n` and every power-of-two capacity, the window starts at `tail mod cap`, stays inside the buffer, never exceeds what was asked for, and is non-empty whenever `n ≥ 1`.

The proof walks the generated `do` block one step at a time (`step`). It reuses the theorem for `slot_index` for the masked index, then splits on the `if` and lets Aeneas's `scalar_tac` close the integer goals.

In the above `write_window_spec` is a single function theorem. The real power comes in composition where we can use multiple theorems to prove a higher level property. In our example, `reservation_disjoint` composes `free_space_spec` and `write_window_spec` into a property the `unsafe` block actually relies on. It proves a reservation that `free_space` allows, laid out by `write_window`, never maps to a slot in the consumer's range `[head, tail)`. That is "the producer and the consumer never touch the same slot", proved for every head and tail that satisfy the ring's invariants.

### Step 4: one script, from Rust to a checked proof

Everything runs through `crates/ringmpsc/lean/scripts/check.sh`, locally and in CI:

```
window.rs
  │  charon (pinned nightly rustc, own target dir)
  v
ringmpsc_rs.llbc
  │  aeneas -backend lean   (into an empty directory)
  v
RingmpscRs/Funs.lean        - diffed against the committed copy (--check-generated)
  │  lake build             (with RingLean/Window.lean, Mathlib, the Aeneas library)
  v
every theorem checked       - build log grepped for `sorry`
  │  scripts/Audit.lean
  v
axiom audit                 - only propext, Classical.choice, Quot.sound allowed
  │
  v
citation check              - every [lean: name] in src/ must be an audited theorem
```

Each stage closes one way that you may trip on:

- **Stale translation.** With `--check-generated`, the script regenerates the Lean into an empty directory and diffs it against the committed `RingmpscRs/`. If someone changes `window.rs` without regenerating, the check fails. A file Aeneas no longer produces is caught too.
- **Unfinished proofs.** `sorry` lets Lean accept a theorem without a proof, so the build log must contain no "declaration uses sorry" warning.
- **Hidden Axioms.** `Audit.lean` walks every theorem in `RingLean.*`, including private ones, and rejects any that depends on an axiom beyond Lean's standard three. That rules out `sorry`, user-declared `axiom`s and `native_decide`. Every file in `RingLean/` must be imported by the audit, so a new proof file can't skip it. Today it audits 15 theorems: 13 hand-written and 2 match lemmas Lean generates.
- **Citations that drift from the proofs.** Every `[lean: …]` in a `// Safety:` comment must name an audited theorem, matched literally. If a theorem is renamed or deleted, the comment that relies on it fails the build instead of quietly going stale.

CI runs the same script in `.github/workflows/lean.yml`. It triggers on any change to `crates/ringmpsc/src/**`, the Lean project, the manifests, or the workflow itself. The Aeneas release is pinned by tag and SHA-256, and the Lean toolchain and Charon's nightly are pinned as well, so the proof always runs the same way.

## Conclusion

We didn't use Lean to find bugs in the ring; we used it to make one class of bug impossible to reintroduce unnoticed, and left the hunting to Miri, loom and Quint.