# runvil-plugin-bashkit

The bashkit Plugin for runvil, built as a dynamic library. It depends on `runvil-plugin-sdk`, from `cppalliance/runvil-plugin-api`, and on no Engine, Harness, or Host crate.

## Definitions

These terms have exactly one meaning each, everywhere in this repository, as in the Engine's repository. Write them capitalized.

- **Engine**: the crates that parse a prompt and step a run. They never see a Plugin.
- **Harness**: the crates that step the Engine and perform its effects. The Harness's loader is the only code that calls this Plugin's entry point in production.
- **Host**: an application that runs prompts through the Harness, such as Workshop. The Host chooses which Plugins load.
- **Pack**: code which installs an optional native prelude, an optional Lua prelude, and zero or more tools.
- **Plugin**: an entry point which installs zero or more Packs. A library Plugin is a dynamic library that exports `runvil_plugin`.

Anything else gets a qualified lowercase name, such as Rust's built-in test harness. Names defined outside this repository are used exactly as defined.

## Principles

- Design for human review. A reviewer reads one crate at a time: its code, its surface, and the items it names from other crates. Keep all three small.
- Do more with less. Before building, check whether an existing facility subsumes the work: reuse one, else make the smallest improvement that enables the feature, else add a new facility, which needs a material benefit beyond tidiness.
- Error and status messages assume a model reads them: concise, factual, and self-contained, naming what is missing or unmet with required versus actual.
- There are no users and no stored data to preserve, so backward compatibility does not matter: change formats, schemas, and APIs freely.

## Engineering

- Prefer types and compiler checks, then behavior tests. Gate on yes/no properties, never on a score threshold that ordinary work edits.
- Behavior changes ship with tests in the same change. Preserve behavior tests during refactors.
- The Plugin crate depends on `runvil-plugin-sdk` and outside libraries alone, and writes no `unsafe`. The SDK owns the C boundary.
- The tool's description and parameter schema come from `crates/plugin-bashkit/schemas/shell.json`. `EDITS.md` beside it records every difference from Cursor's definition, and a change to the JSON file changes `EDITS.md` with it.
- Whenever `bash/shell` behavior, schema, limits, or sandbox quirks change, update `docs/tools/shell.md` at the repository root (returned by `Plugin::tool_help` in `crates/plugin-bashkit/src/lib.rs`) in the same change. Describe Pack capabilities independently of the model in `PackInfo::help` (UTF-8 Markdown up to 128 KiB with headings starting at `#`). Never duplicate tool schemas in the documentation. The Harness reads schemas from `Plugin::tools` for help and `Pack::tools` for execution. Both use the same constructor.
- The shell reaches files only through `RunFiles` (`crates/plugin-bashkit/src/files.rs`), which hands each read and each change to the tool call that is running, so every file operation goes through the Host and the run's policy applies to it. No layer of bashkit's sits over it, and bashkit's features that reach the network, the real file system, or another language's interpreter stay off.
- The shell changes files with the six changes the contract has a function for, and the `Shell` tool says that it changes files, so the Host runs the calls of one reply in the order the reply lists them. What bashkit asks beyond the contract, `RunFiles` answers itself and keeps no state to do so: a file has one fixed mode and a directory another, a time is taken and not kept, and no link or named pipe is made.
- A write to a path under `/dev/` is refused on every platform, before it reaches the Host. The reason is a fault in bashkit on Windows, and the comment beside the refusal in `files.rs` cites the issue.
- Each call gets a shell of its own, which the call builds and drops when it ends. A Pack instance holds no shell, so nothing that a call leaves in its shell reaches a later call: a working directory, a variable, or a function. The reason is replay, which answers each call from the record and runs no tool: a run that goes on live after a replay would find none of the state that earlier calls left in a shell.
- bashkit starts a tokio timer for its time limit and for each `sleep`, and it parses some scripts on tokio's blocking pool, so its futures are polled only inside the context of the Plugin's tokio runtime. The Plugin instance owns that runtime, which has one worker thread for the timers and a blocking pool for the parses, and dropping the instance joins every thread of it.
- A step that ends pending parks its call, and the Host sends the next step when the answer to a file request is ready, or when the Plugin wakes the call. So each poll of a script gets the waker of its call: a call that waits on a `sleep` is parked until its timer wakes it, from the runtime's worker thread, and a parse wakes its call from the blocking pool. A step that ends pending with more to do and nothing to wait for wakes the call itself, as the step that stops at `POLL_CAP` in `crates/plugin-bashkit/src/session.rs` does.
- A Plugin shares its process with the Host, so nothing here installs process-global state, such as a panic hook (`clippy.toml` bans `std::panic::set_hook`), and nothing starts a thread that outlives the Plugin's unload. What every run shares lives in the Plugin instance and never in a `static`, so an unload frees it.
- Comments explain a non-obvious constraint, ordering requirement, or workaround. A platform or external-bug workaround cites its upstream issue URL.

## Verification

- Tests, the structural checks among them: `cargo test --locked --workspace --all-features`.
- Lint: `cargo clippy --locked --workspace --all-targets --all-features`, with `CARGO_BUILD_WARNINGS=deny`.
- Format: `cargo fmt --all --check`.
- Docs: `cargo doc --locked --workspace --no-deps --all-features --document-private-items`, with `RUSTDOCFLAGS="-D warnings"`. Almost every item here is private, so the flag is what makes rustdoc check their docs. Clippy does not run rustdoc lints, so never skip this.
- The library Plugin: `cargo build --locked -p plugin-bashkit --release`.

## Structural Rules

- A file holds one concept and has no length limit. Split a file only when it holds a second unrelated concept.
- Size limits sit on functions and types. Clippy holds a function to 100 lines and 7 arguments (`clippy.toml`). `cargo test -p build-checks` holds a type to 25 inherent methods, summed across every `impl` block in its crate, and a struct to 12 named fields. Split an oversized type by responsibility; a new entry in the allowlist in `crates/build-checks/src/type_size.rs` is a design decision with a reason, never a way to make a change pass.
- Production code uses the standard module layout: `foo.rs`, with `foo/bar.rs` for its children. No `#[path]`, and no inline `mod` blocks. A module other than the crate root never has exactly one child file (tests aside): merge it, or make it a peer module `foo_bar.rs` declared beside `foo.rs`.
- Test code goes at the bottom of the file under test in a `#[cfg(test)] mod tests { }` block when practical. Otherwise it goes beside that file, in `foo-tests.rs`, wired with `#[path = "foo-tests.rs"] mod tests;`. A `foo-tests.rs` file is the only kind wired with `#[path]`, so a hyphen in a file name means test code. A helper that the tests of several modules share is a module of its own, declared under `#[cfg(test)]` in the crate root. A top-level `tests/` tree follows Cargo's conventions.
- Pseudo-random test input comes only from a fixed seed that the failure prints.
