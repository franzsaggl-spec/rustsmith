---
description: Use when a Rust codebase or design needs to be refactored from brittle, overly object-oriented structure into more idiomatic Rust architecture.
---

# Rust Refactor Plan

Turn an existing Rust design into a staged refactor plan that preserves behavior while moving toward idiomatic Rust.

## Goals
- Reduce borrow-checker friction by improving ownership boundaries
- Replace OO carryovers with Rust-native abstractions
- Make invalid states harder or impossible to represent
- Keep migration incremental and testable

## Planning process
1. Summarize the current design in terms of state, ownership, mutation, and extension points.
2. Identify the biggest friction points:
   - repeated `clone()`
   - shared mutable state
   - trait object sprawl
   - ad-hoc validation
   - unsafe workarounds
3. Propose a sequence of small refactors. Prefer this order when applicable:
   - tighten domain types with NewType / parse-don't-validate
   - make states explicit with enums or TypeState
   - collapse fake inheritance into traits, generics, or enums
   - reduce shared mutability and push data flow downward
   - isolate truly necessary interior mutability or unsafe blocks behind small APIs
4. For each step, specify:
   - files or modules likely affected
   - expected API changes
   - test coverage needed
   - main migration risk
5. End with a short “after” architecture description.

## Output format
- **Current smell map**
- **Refactor stages**
- **Safety checks/tests per stage**
- **Expected end-state**
