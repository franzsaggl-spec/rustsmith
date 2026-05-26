---
description: Review Rust code or a Rust design proposal for object-oriented carryovers, borrow-checker workarounds, and architecture choices that are unidiomatic in Rust.
---

# Rust Anti-Pattern Review

Review code through the lens of Rust-native design.

## What to look for
- Inheritance-shaped thinking hidden behind traits or `Deref`
- Unnecessary heap allocation or dynamic dispatch
- `clone()` used as a convenience escape hatch instead of ownership design
- Overuse of `Rc<RefCell<T>>`, `Arc<Mutex<T>>`, or interior mutability without clear boundaries
- `unsafe` used for convenience rather than encapsulated low-level necessity
- Validation that stays as booleans/errors everywhere instead of converting to stronger types
- Runtime state checks that should be modeled in types or enums

## Review workflow
1. Identify the actual domain boundary and data flow.
2. Highlight places where the code fights ownership or hides state.
3. Suggest a Rust-native replacement:
   - enums instead of open class hierarchies
   - traits/generics instead of inheritance mimicry
   - NewType for stronger meaning
   - TypeState for staged APIs
   - Result/Option composition instead of nested flags
4. Separate **must-fix design issues** from **nice-to-have idiomatic improvements**.
5. Be concrete: suggest signatures, data shapes, and migration steps.

## Output format
Return sections:
- **Findings**
- **Why this is risky in Rust**
- **Idiomatic alternative**
- **Suggested refactor order**
