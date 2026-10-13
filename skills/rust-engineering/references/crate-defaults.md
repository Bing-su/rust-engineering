# Crate Defaults

Read when implementing support functionality, selecting a dependency, or reviewing custom helpers. Apply [Dependency Selection](../SKILL.md#dependency-selection) first: explicit choices, suitable existing implementations, and directly suitable std functionality take precedence. Use the defaults below for remaining choices instead of hand-writing support code; add only what the task needs.

## Common Defaults

| Use when                                                                       | Default crate                    | Selection constraints                                                                                                                       |
| ------------------------------------------------------------------------------ | -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| Custom errors callers distinguish                                              | `thiserror`                      | Preserve typed errors for recovery decisions.                                                                                               |
| Varied errors need context at application/CLI boundaries                       | `anyhow`                         | Retain typed errors where callers need recovery decisions.                                                                                  |
| Structs, functions, or methods need builders with named or optional parameters | `bon`                            | Generate builders instead of hand-writing them; use simple constructors or struct literals when sufficient, and preserve domain validation. |
| Byte buffers need sharing, splitting, or protocol cursors                      | `bytes`                          | Use `Vec<u8>` or `&[u8]` for simple owned or borrowed data.                                                                                 |
| CLI options, flags, subcommands, help, or argument validation                  | `clap`                           | A single positional argument can stay in std.                                                                                               |
| Operational logging or async/request-scoped diagnostics                        | `tracing` + `tracing-subscriber` | Libraries emit events; applications configure subscribers.                                                                                  |
| Named combinable bit masks                                                     | `bitflags`                       | Preserve required representation and unknown-bit behavior.                                                                                  |
| Parsing, resolving, or modifying URLs and query parameters                     | `url`                            | Validate destination authorization separately.                                                                                              |
| Regular-expression matching                                                    | `regex`                          | Compile reusable patterns once; use string methods for literals.                                                                            |
| Temporary files/directories need lifecycle cleanup                             | `tempfile`                       | Use a dev dependency when only tests need it.                                                                                               |
| Recursive directory traversal                                                  | `walkdir`                        | Preserve explicit error and symlink policy.                                                                                                 |
| Iterator grouping, combinations, or joins missing from std                     | `itertools`                      | Use equivalent std iterator methods when available.                                                                                         |
| Calendar dates/times, timestamps, parsing, or formatting                       | `chrono`                         | Use `std::time` for elapsed time and simple durations.                                                                                      |
| Exact decimal arithmetic with variable scale, such as prices/rates             | `rust_decimal`                   | Fixed-scale integer minor units remain valid; define rounding and overflow policy.                                                          |

## Development Defaults When the Technique Applies

Use Rust's built-in test harness for ordinary tests. Apply [Tests](../SKILL.md#tests) before adding specialized dev dependencies.

| Use when                                                        | Default dev dependency | Selection constraints                                                                                   |
| --------------------------------------------------------------- | ---------------------- | ------------------------------------------------------------------------------------------------------- |
| Named input/output cases or reusable fixtures reduce repetition | `rstest`               | Use parameterized cases and fixtures instead of a custom case runner.                                   |
| Properties cover many parser, transform, or invariant inputs    | `proptest`             | Use generated inputs and shrinking instead of a custom randomized harness.                              |
| Large stable output is best checked through diff review         | `insta`                | Review snapshots intentionally, normalize nondeterminism, and use focused assertions for small results. |
| Repeated performance comparisons                                | `criterion`            | Use benchmark sampling and comparisons instead of a custom timing harness.                              |
