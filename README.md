# Rustsmith

**Rustsmith** is a Claude Code plugin for forging more idiomatic Rust designs.

It packages the core ideas from the article *Design Patterns in Rust* into reusable Claude Code skills and an architecture-focused agent:

- favor Rust-native patterns over inherited OO structure
- let ownership and borrowing shape architecture
- model state explicitly with enums or TypeState
- use stronger domain types instead of late validation
- treat `clone()`, `Rc<RefCell<T>>`, and convenience `unsafe` as smells unless justified

## Why this plugin exists
Classic design-pattern language is still useful in Rust, but it often needs reinterpretation. Rustsmith helps Claude Code steer toward patterns that feel native to Rust rather than translated from Java or C++.

## Included components

### Skills
- `rust-pattern-advisor`
  - maps a design problem to an idiomatic Rust pattern
- `rust-anti-pattern-review`
  - reviews Rust code/designs for OO carryovers and borrow-checker workarounds
- `rust-refactor-plan`
  - produces staged refactor plans for moving existing code toward more idiomatic Rust

### Agent
- `rust-architect`
  - a deeper architecture reviewer focused on ownership boundaries, explicit state, and incremental migration strategy

## Install locally during development
```bash
claude --plugin-dir /absolute/path/to/rustsmith
```

For this repo specifically:
```bash
claude --plugin-dir /home/franz/hermes-agent/tmp/rustsmith
```

## Example usage
```text
/rustsmith:rust-pattern-advisor How should I model a payment workflow with compile-time state guarantees?

/rustsmith:rust-anti-pattern-review Review this Rust service design that uses Rc<RefCell<T>> across modules.

/rustsmith:rust-refactor-plan Help me refactor a visitor-heavy AST interpreter into a more idiomatic Rust architecture.
```

## Repository structure
```text
rustsmith/
├── .claude-plugin/plugin.json
├── agents/
│   └── rust-architect.md
├── skills/
│   ├── rust-anti-pattern-review/
│   │   └── SKILL.md
│   ├── rust-pattern-advisor/
│   │   └── SKILL.md
│   └── rust-refactor-plan/
│       └── SKILL.md
├── .gitignore
├── LICENSE
└── README.md
```

## Roadmap
- add a Rust editing hook that runs `cargo fmt`
- add async/concurrency-focused review skills
- add more concrete examples for parsers, services, and command pipelines
- publish versioned releases for direct installation/update

## License
MIT
