# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

Breaking for a dependent of `twin4rust-core`: three of its public modules move
into a `report` module of their own.

### Changed
- `AnalysisReport` and the two records it holds sit in `report/`, beside each
  other, so the `ReportRenderer` port in `traits/` names a sibling folder's
  type rather than one in its parent folder, which cargo-mudball4rust refuses.
  The paths a dependent imports change, and nothing else does:
  - `twin4rust::analysis_report` -> `twin4rust::report::analysis_report`
  - `twin4rust::missing_test_gap` -> `twin4rust::report::missing_test_gap`
  - `twin4rust::unearned_mirror` -> `twin4rust::report::unearned_mirror`
- Stage 2 runs cargo-mudball4rust right behind cargo-shear, on serge4rust 0.3.6:
  every import between a crate's files, and every dependency between the
  workspace's crates, follows the folder tree as one DAG, and no crate's figure
  rises above `mudball4rust-baseline.json`, which holds no offence. CI installs
  the tool.
- Stage 2 runs cargo-octopus4rust right before cargo-mudball4rust, on
  serge4rust 0.3.7: no struct holding injected collaborators writes two of them
  on one path in too many methods, or tangles them beyond a threshold. None
  does, so there is no baseline. CI installs the tool.

### Removed
- `just sync` and `cargo xtask sync`: stage 1 no longer starts with
  `cargo update`. `just ripe` plans each compatible move and the round applies
  it under both stages; a blind sync inside them moved more than the upgrade
  being checked.

## [0.9.0] - 2026-11-28

Breaking for a dependent of `twin4rust-core`: it depends on syn 3 where it
depended on syn 2, so every public function taking or returning syn's types
takes and returns syn 3's, and it no longer turns on syn's `visit` feature for
its dependents. It gains `MethodParts`, a reading of one method's receiver,
parameters and body. `cargo twin4rust` reports what 0.8.0 reported: its output
and exit codes are byte for byte the same on every workspace it was compared
on. syn 2 leaves the dependency tree, and the documentation says what ships.

### Added
- `syntax::method_parts::MethodParts`, what `AccessorClassifier` reads of one
  method: its receiver, how many inputs it takes, its parameters' names and the
  one expression that is its whole body. It opens a `syntax` module, readings
  of syn's tree that apply no rule of their own: `core/src` already held the 20
  files stern4rust's `directory-file-count` allows a directory.
- The root manifest names the two stages as ripe4rust's gates,
  `[workspace.metadata.ripe4rust] gates = ["just stage1", "just stage2"]`, so
  an upgrade can be judged ripe rather than asked; `just ripe` runs
  `cargo ripe4rust plan`, which reports the plan and applies nothing. It names
  `twin4rust-core` as `published`, so a breaking dependency in that crate's
  public API is asked as a breaking change of its own.

### Changed
- `AccessorClassifier` reads a method through `MethodParts` rather than three
  private functions of its own. cargo-iceberg4rust 0.5.0, which counts control
  flow inside a closure, scored `accessor_classifier.rs` 9.29 against the
  gate's ceiling of 9.1; it scores 4.49 now. No change in behaviour.
- `xtask` takes its gates from serge4rust 0.3.2, the house's gate library, from
  crates.io: the technology-free core, stern4rust, cargo-shear, dry4rust,
  crap4rust, iceberg4rust and cargo-deny gates, the stage, the runner, the
  failures, crap4rust's report and the commit scoring. `main.rs` builds
  `stage2`, `sync` and `grip-braintax` from the repository's own constants. The
  self-analysis gate, the one no other repository runs, stays in `xtask/src`
  on serge4rust's `Gate` and `CommandRunner`, with its eight tests; the rest of
  `xtask/src` goes, and its 154 tests with it, since serge4rust holds that code
  and its tests. The stages run the same gates in the same order, and the
  score block reads as before. `serde` leaves the workspace's dependencies, as
  xtask was the only member taking it. The published crates are unaffected.
- `xtask` takes serge4rust 0.3.3, which says how a run ended plainly -- `could
  not run, exit code 2`, `could not run, terminated by signal` -- where 0.3.2
  printed the `Option` of its exit code. The self-analysis gate fails as
  "source files without a mirrored test" on the tool's exit code 1 alone; any
  other end, cargo's 101 for a build that failed or a signal, is `could not
  run` with how the run ended, where it was reported as a missing mirror.
- **`twin4rust-core` depends on syn 3 (`3.0.10`) where it depended on syn 2.**
  Its public functions that take or return syn's types take and return syn
  3's: `AccessorClassifier::is_accessor` and `is_plain_constructor`,
  `MethodParts`, `DataHolderDetector`, `HumbleAdapterDetector`,
  `BehaviourlessImplDetector`, `DefinitionAnalyzer::has_test_attrs` and
  `ParseFailure::cause`, so a dependent handing them syn 2's types moves to
  syn 3 with it. syn 3 splits a method's receiver into a `ReceiverKind`: a
  getter still takes `&self` alone, and a step any receiver that is not a
  reference, `self: Self` and `mut self` included, as before. What
  `cargo twin4rust` reports is unchanged: its output and exit codes were byte
  for byte the same on three bookkeeper workspaces and on this one, every
  package of each, as they stood and with every mirror removed or every one
  added. syn 2 leaves the dependency tree, where clap's and serde's derives
  already took syn 3.
- `twin4rust-core` takes syn without its `visit` feature, which no member's
  code uses since xtask's own technology scan moved to serge4rust, which asks
  for it itself; a dependent that walked syn's tree through it names the
  feature itself. What `cargo twin4rust` reports is byte for byte the same on
  the same workspaces.

### Fixed
- The README, `cargo-twin4rust`'s page on crates.io, counted twenty-two of
  stern4rust's rules where thirty-nine are enforced, and left cargo-deny,
  stage 2's eighth gate, out of its list and its tool table.
  IMPLEMENTED-FEATURES.md still described 0.4.0, ROADMAP.md counted five
  exclusions where RULES.md has six, and OPEN_POINTS.md named a function the
  analyzer no longer has and a call it no longer makes. Each says what ships.

## [0.8.0] - 2026-11-25

Three fixes move what the tool reports, each exempting a file it should have
exempted: a humble adapter built by a plain constructor of any name, a record
whose constructor names its type through a module path, and a file of unions.
A mirror of the last two is now reported as unearned, so a run that passed
under 0.7.0 can fail. Minor rather than patch for that, and because
`HumbleAdapterDetector::new` takes an argument and the detector no longer
implements `Default`.

### Added
- `AccessorClassifier::is_plain_constructor`, the data-holder rule's plain
  constructor on its own.
- Seventeen tests answering sentinel4rust's mutation round at `d9f4abb`: the
  accessor shapes no test held on their own, the `#[cfg(test)]` stripping of
  every item kind, an enum beside a record or an adapter, a humble `new` of two
  statements, the text of a flat mirror and `SourcePath`'s `partial_cmp`.
- Every commit message carries `core`'s grip and braintax and their ratio:
  `cargo xtask grip-braintax` scores `core` as staged, and `.githooks/commit-msg`,
  enabled once a clone by `just hooks`, writes the scores in above the trailers.

### Changed
- `HumbleAdapterDetector::new` takes the `AccessorClassifier` it asks, and
  `HumbleAdapterDetector` no longer implements `Default`.
- `TestFileResolver::expected_test_file` joins every mirror through its
  source's parent, a flat source's empty one included, and `DefinitionAnalyzer`
  drops an `Item::Verbatim` arm its wildcard answered; the paths stern4rust's
  `imported-paths` will report are imports. No change in behaviour.

### Removed
- Three tests of records alone, which stern4rust 0.20.0's `behaviour-tests`
  reports for restating what the compiler proves:
  `config_clone_produces_independent_copy`,
  `missing_test_gap_clone_produces_independent_copy` and
  `missing_test_gap_partial_eq_compares_all_fields`. What they checked is
  checked through behaviour.

### Fixed
- A humble adapter's constructor may be any plain constructor, as the
  data-holder rule takes one -- of any name, naming its type or `Self`, building
  a tuple struct -- as well as a trivial `new`, whose fields may be any
  expression. A `fn with_id(id: u8) -> Self { Self { id } }` beside a forwarding
  method made a file want a mirror, while a `new` computing a field beside the
  same method did not; both are humble adapters now, a mirror allowed rather
  than demanded.
- A constructor naming its own type through a module path -- returning
  `crate::records::Holder`, or building `crate::records::Holder { id }` -- is a
  plain constructor: the path's last segment is the type's name, and no segment
  before it names a type, so `Self::Holder` and `Holder::Holder` are still
  variants. A record built that way is a data holder, where it was reported as
  wanting a mirror.
- A `union` is a definition, as a `struct` or an `enum` is: a file of unions,
  or of unions beside other definitions, is definition-only, where it was
  reported as wanting a mirror; a mirror of it is now reported as unearned.
- RULES.md rule 5 asked a data holder for "one primary `struct` or `enum`",
  but an enum can never be one: no accessor shape can be written for it. The
  rule now asks for one `struct`, an enum beside it disqualifying the file.

## [0.7.0] - 2026-11-02

### Added
- A mirrored test file for a source that earns none -- a file of definitions, or
  a data holder -- is reported, in a section of its own headed "Mirrored test
  files for sources that earn none", counted in the summary as
  `unearned_mirrors=`, and fails the run. A humble adapter, and definitions
  carrying a trait's default method, may have a mirror without one being
  demanded. A report with no unearned mirror is unchanged.
  ([ADR-AMirrorMustBeEarned](docs/ADRs/ADR-AMirrorMustBeEarned.md))
- `DefinitionAnalyzer::mirror_expectation`, answering `MirrorExpectation`
  `Required`, `Optional` or `Unearned` for a source; `UnearnedMirror`; and
  `AccessorClassifier`, stern4rust's three accessor shapes.

### Changed
- Rule 5 is the data-holder rule: a single type whose inherent methods are all
  getters, plain constructors or `with_` steps, in stern4rust's shapes, across
  any number of inherent impl blocks, is exempt -- the records of stern4rust's
  `records-and-objects`. A constructor's fields must be bare parameters.
  ([ADR-RecordsFollowStern4rust](docs/ADRs/ADR-RecordsFollowStern4rust.md))
- `TrivialConstructorDetector` is `DataHolderDetector`, its
  `file_has_trivial_constructor` and `impl_is_trivial_constructor_only`
  `file_is_data_holder` and `impl_holds_only_accessors`.
- `AnalysisReport::new` takes the unearned mirrors beside the missing ones, and
  `AnalysisReport::is_empty` counts both.

## [0.6.0] - 2026-10-27

The tool's behaviour and command line are unchanged -- its stdout, stderr and
exit codes are compared byte for byte against 0.5.1 -- with one exception: a
`.rs` file whose path is not UTF-8 now fails the run, naming the file, where
0.5.1 reported it under a lossy name. Such a file cannot be a `mod`
(identifiers are UTF-8), only a `#[path]` target. The repository splits
into a technology-free core and a cli crate
(`docs/history/[IMPLEMENTED] CORE_CLI_SPLIT.md`), which changes how the library
is packaged and much of its API.

### Added
- Stage 2 gains a first gate, "Technology-free core": the core's manifest may
  name only `quote` and `syn`, in any section; its crate root must carry
  `#![no_std]` and `#![forbid(unsafe_code)]`; and no file under `core/src` or
  `core/tests` may reach `std::{env,fs,io,net,os,process}`, the printing
  macros, the file-system methods of `Path` or `extern crate std`. dry4rust
  makes one run over both published crates' sources, and crap4rust, the
  self-analysis and iceberg4rust measure both.
- `.cargo/mutants.toml` scopes cargo-mutants to `core/src`, each mutant
  tested by core's own tests: 244 mutants.

### Changed (packages)
- `cargo-twin4rust` is now the command-line crate (`cli/`): the
  `cargo-twin4rust` binary and a library, `twin4rust_cli`. The analysis library
  `twin4rust` is published by a new package, `twin4rust-core` (`core/`); a
  dependent replaces `cargo-twin4rust` with `twin4rust-core`, and paths under
  `twin4rust::` stay for what remains there. Both crates share the workspace's
  version.
- `args::Args` moves to `twin4rust_cli::invocation::args::Args` and gains
  `config()`, the `Config` the core reads.
- `runner::Runner::run(Args)` is `Runner::new(&dyn WorkspaceReader, &dyn
  SourceTree, &dyn ReportRenderer)` then `run(&self, &Config)`, which returns a
  `run_outcome::RunOutcome` -- the rendered report and whether any mirror is
  missing -- instead of printing it and ending the process with `exit(1)`. The
  argv fix-up, the parsing, the choice of cargo metadata and the real file
  system, printing and the exit code are
  `twin4rust_cli::invocation::entry_point::EntryPoint`'s.
- `report_printer::ReportPrinter` is
  `text_report_renderer::TextReportRenderer`, an implementation of the new port
  `traits::report_renderer::ReportRenderer`: `print(&self, &[AnalysisReport])`,
  which wrote to stdout, is `render(&self, &[AnalysisReport]) -> String`, the
  same bytes.
- `Config` loses `manifest_path`: the manifest a run reads is
  `twin4rust_cli::system::cargo_workspace_reader::CargoWorkspaceReader::new(Option<PathBuf>)`'s.
- `manifest_resolver::ManifestResolver::new(Config)` is `new(&dyn
  WorkspaceReader)`, the new port `traits::workspace_reader::WorkspaceReader`
  (`describe`) that `CargoWorkspaceReader` implements over `cargo metadata
  --no-deps`; `resolve(&self)` is `resolve(&self, &Config)`, and
  `select_packages` takes the core's
  `workspace::workspace_description::WorkspaceDescription` and returns
  `workspace::package_description::PackageDescription`s where it took
  cargo_metadata's `Metadata` and returned its `Package`s. A workspace that
  cannot be described fails with
  `workspace::workspace_read_failure::WorkspaceReadFailure`.
- `target_root_collector::TargetRootCollector::collect_from_targets` and
  `is_production_target` take `workspace::target_description::TargetDescription`
  where they took `cargo_metadata::Target`. The library no longer depends on
  cargo_metadata, clap or walkdir.
- The library is `#![no_std]`, with `alloc`, and depends on quote and syn
  only: anyhow leaves it. `Runner::run`, `ManifestResolver::resolve` and
  `select_packages`, and `Analyzer::analyze_package` and `analyze_packages`
  fail with `run_failure::RunFailure` instead of `anyhow::Error`;
  `DefinitionAnalyzer::is_definition_only_source` and `mod_file_is_import_only`
  with `parse_failure::ParseFailure`. Every message reads as before, over the
  same cause.
- `source_walker::SourceWalker` is gone: the new port
  `traits::source_tree::SourceTree` (`rust_files`, `read_source`, `contains`)
  is implemented on disk by `twin4rust_cli::system::walkdir_source_tree::WalkdirSourceTree`.
- `analyzer::Analyzer::new()` is `Analyzer::new(&dyn SourceTree)`: it lists,
  reads and looks for the mirrored test file through the tree it was given, and
  no longer implements `Default`.
- Paths in the library are `workspace::source_path::SourcePath`, text with `/`
  as its only separator: `PackageContext`'s `manifest_dir` and `source_roots`,
  `ManifestResolver::relative_file(&SourcePath, &SourcePath)`,
  `TestFileResolver::expected_test_file(&SourcePath, &SourcePath) ->
  Option<SourcePath>`, `TargetRootCollector::ensure_fallback(&SourcePath)` and
  `into_roots() -> Vec<SourcePath>`. A file the tree cannot list or read fails
  with `workspace::source_read_failure::SourceReadFailure`.

### Changed
- **`AnalysisReport` and `Args` keep their fields private.** In 0.5.1 both
  had `pub` fields. Each carries behaviour of its own --
  `AnalysisReport::is_empty` and `missing_count`,
  `Args::without_cargo_subcommand` -- so under stern4rust's coming
  `records-and-objects` rule they are objects, and an object's fields are
  private. `AnalysisReport` is read through `package_name()` and `missing()`;
  `Args` is parsed as before, or built by `Args::new(manifest_path, packages)`,
  and read through `manifest_path()` and `packages()`. Code that named either
  type's fields uses those methods instead.

### Removed
- `twin4rust::constructor_scan_state`: `constructor_scan_state` is gone:
  `ConstructorScanState` is a private struct of `trivial_constructor_detector`,
  its only user, for stern4rust's coming `record-home` rule.

## [0.5.1] - 2026-10-10

How the code is held to the house rules, and one more gate. No behaviour
changed: same CLI, same output, same exit codes, so nothing this tool reports
about your code moves. Patch rather than minor because no `pub` item of the
`twin4rust` library changed signature or was removed; the library's only change
is an addition, the plain-data `ConstructorScanState`.

### Added
- `twin4rust::constructor_scan_state::ConstructorScanState`: the type seen so
  far and the number of trivial-`new` impls naming it, which
  `TrivialConstructorDetector` threads through its walk over a file's items.
  Plain data in its own file, so the tool's own rule exempts it from a mirror
  test.

### Changed
- **`TrivialConstructorDetector` returns its scan state instead of writing it
  through `&mut` parameters**, so the tree satisfies stern4rust 0.14.0's
  `returned-mutations`. Each step takes the state by value and hands it back;
  the counter moves in exactly the branches it did before, including the one
  that rejects a second constructor impl. Beyond the 193 tests, the 0.5.0 binary
  and this one gave byte-identical output and the same exit code on this
  workspace, on stern4rust's, and on a fixture of fourteen constructor shapes.
- **All twenty-two stern4rust rules are enforced**, with nothing skipped, nothing
  unconfigured and no baseline. Six offences were fixed: `returned-mutations` 5,
  all in the detector above, and `test-file-structure` 1, a blank line between
  two constants in an xtask test file, which stern4rust 0.13.0 packs like
  imports.
- **Stage 2 gains a fifth gate, `cargo dry4rust`, second after the house
  rules**: no duplicated code in `core/src` beyond `dry4rust-baseline.json`,
  counting units of 25 AST nodes or more. It is a `DryGate` against the
  `CommandRunner` seam like the other four, pinned by six integration tests.
  `core/src` had no duplicate group at that floor, so the baseline records none
  and any duplication added fails the gate. CI installs `cargo-dry4rust` with
  the other stage-2 tools.

## [0.5.0] - 2026-08-24

How the gates are run, and where the crate lives. No rule changed, so nothing
this tool reports about your code moves. Minor rather than patch because the
published crate moved to `core/` and the repository became a workspace.

### Added
- `xtask/`, a real crate replacing the stage 2 PowerShell script. Each of the
  four gates is a `Gate` implementation constructed against a `CommandRunner`
  trait, so the argument lists and failure messages are covered by 67
  integration tests rather than being unobservable shell. It is a workspace
  member and the house rules cover it -- the crate that runs the gates is not
  exempt from them.
- `.github/workflows/ci.yml`: both stages on Ubuntu, Windows and macOS, for
  every pull request and every push to `main`. CI runs `just stage1` /
  `just stage2` -- the same two commands a developer runs -- so there is no
  second definition of the gates to drift out of step.

### Changed
- Gates run through `just stage1` / `just stage2` on all three platforms.
- **The repository is a workspace: `core/` holds the published crate, `xtask/`
  runs the gates.** The split is load-bearing rather than tidy-minded. While the
  crate sat at the repository root, its package directory *was* the repository
  root, so `cargo stern4rust` walked `xtask/tests/**` and reported 78 offences
  for test functions "in the source tree" -- files belonging to a different
  package entirely. `--package` does not narrow it, because the scope is the
  directory. Giving each crate its own directory took that to zero.

  The published crate is unaffected: same name, same lib name, same binary, and
  `cargo package` still verifies.
- The self-analysis gate passes `--package` to the tool. The workspace root is a
  virtual manifest, which names no single package, so the tool refuses to guess
  and exits asking for one. Two flags that look alike now sit either side of the
  `--`: cargo gets `--bin` to choose what to build, the tool gets `--package` to
  choose what to analyse.
- CI checks formatting instead of applying it (`cargo fmt --check` when `CI` is
  set), so drift fails the build rather than being silently rewritten where
  nobody is there to review it. A local `just stage1` still formats in place.

### Removed
- `scripts/run_stage_1.ps1` and `scripts/run_stage_2.ps1`. A Windows-only gate
  is not a gate contributors on Linux or macOS can run.

## [0.4.0] - 2026-08-17

A false negative closed, so files that passed yesterday are reported today. That
is a behaviour change rather than a fix to an error path, hence a minor.

### Fixed

- **A trivial `new` no longer exempts a file from whatever else its `impl` blocks
  do.** The trivial-constructor rule waved every `Item::Impl` through as an
  allowed neighbour, so a file holding one trivial-`new`-only impl was excluded
  no matter what sat beside it — a trait impl with three methods, a second
  inherent impl with real logic, or a top-level macro invocation. Rule 5 has
  always asked for "exactly one inherent `impl` block" and "no other top-level
  behaviour", and the documented "what stays in scope" list has always named "a
  trait impl that carries at least one method" as reported. Only the code
  disagreed.

  This is the shape of nearly every adapter behind a seam: hold a collaborator in
  a `new`, implement the seam's trait, put the behaviour in the trait impl. Such
  files were silently exempt. The rule now admits exactly the constructor impl
  plus method-free trait impls, which rule 4 already calls inert.

  Three existing tests looked like they covered this and did not.
  `struct_with_trait_impl_returns_false`,
  `struct_with_multiple_impls_returns_false` and
  `impl_on_wrong_target_name_returns_false` all pass for an unrelated reason —
  none contains a `new` whose body is a struct-construction expression, so the
  constructor count never reaches one and the file is rejected before the extra
  impl is weighed. A fourth,
  `struct_with_multiple_impl_blocks_is_not_definition_only`, asserted the
  opposite of what its own name said and pinned the defect; its assertion is now
  what the name always claimed.

### Added

- `BehaviourlessImplDetector`, holding the one question both the definition-only
  rule and the trivial-constructor rule need answered: does this `impl` block
  carry a method? It was private to `DefinitionAnalyzer`, which is why the other
  rule had no way to ask it. The definition is asymmetric on purpose — a trait
  impl with no methods is behaviourless, an inherent impl is not even when empty,
  because an inherent impl is the block the counting rules count.

## [0.3.0] - 2026-08-17

A new exclusion, so a minor rather than a patch: files that were reported
yesterday can be exempt today.

### Added

- **Humble adapters are excluded.** A file holding a single type whose inherent
  methods are all either the trivial `new` of the previous rule or a *forwarding
  method* no longer needs a mirrored test. Forwarding means: returns nothing —
  no return type or `-> ()` — with a body of exactly one statement, and that
  statement is a call. At least one method must actually forward, so an empty
  `impl` earns nothing and a constructor-only file is still answered by the
  trivial-constructor rule under its own stricter conditions.

  The return type carries the decision. A method that returns a value *produces*
  something worth asserting, so `to_label(&self) -> String` stays in scope
  however short its body; a method that returns nothing only says where an
  effect lands, and where it lands is visible by reading it.

  This is the trivial-constructor rule one method further along: that one exempts
  a type that only *holds* what it was given, this one also exempts a type that
  *forwards* it. The motivating case is a boundary a unit test cannot cross — a
  probe flashing a board, a clock, a random source — where the reflex is to
  invert the dependency behind a trait. A seam does not remove untestable code,
  it concentrates it, and at a zero-logic boundary there is nothing to
  concentrate: it buys a trait, a dynamic dispatch and a fake, in exchange for a
  test asserting that a one-line delegation delegates, and the adapter behind the
  new seam is itself a file with no mirror. Reasoning recorded in
  `docs/ADRs/ADR-HumbleAdaptersAtUntestableBoundaries.md`.

  The exemption is self-policing: add a branch, a retry, an error interpretation
  or a second statement and the file is reported again, at exactly the point it
  starts carrying a decision.

- `HumbleAdapterDetector`, taking parsed `syn` items and no resolver, manifest or
  filesystem, alongside `TrivialConstructorDetector` in `DefinitionAnalyzer`.

## [0.2.1] - 2026-08-17

Two defects in how binaries are handled, both found by pointing the tool at the
first crate to declare a `[[bin]]` under `src/bin/`. A patch rather than a
minor: neither changes policy, and each only stops the tool reporting something
it should never have reported.

### Fixed

- A binary under `src/bin/` is no longer reported as missing a mirrored test.
  Entry points were excluded by matching three literal paths — `src/lib.rs`,
  `src/main.rs`, `build.rs` — so `src/bin/board_ctl.rs` fell through and was
  asked for `tests/bin/board_ctl_tests.rs`, a mirrored test for a `fn main`.
  `src/bin/` is where cargo looks for a package's extra binaries, so a file
  directly under it is an entry point in the same sense `src/main.rs` is. Depth
  is what distinguishes them: `src/bin/tool/parser.rs` is a module of a binary,
  not a binary, and stays in scope.
- A source root nested inside another no longer causes every file beneath it to
  be walked, read, parsed and reported twice. `TargetRootCollector` contributes
  each target's parent directory, so a crate with a lib and a `[[bin]]` under
  `src/bin/` yielded both `src` and `src/bin`; the walk recurses, so everything
  under `src/bin` was reached through both. Nested roots are now dropped.
  Nesting is compared component-wise rather than as text, so a sibling directory
  named `src_generated` is not mistaken for something inside `src`.

Measured on a 312-function crate with two binaries: 76 reported gaps, of which
one was a duplicate of another and one was a `fn main`.

## [0.2.0] - 2026-08-17

### Fixed

- Files whose only declarations are `const` or `static` are now excluded as
  definition-only. A module of lookup tables was previously reported as missing
  a mirrored test, even though `docs/ADRs/ADR-StructuralExclusionsOverSemanticImportance.md`
  cites "a 200-line const table needs no test" as a motivating case: `const`
  and `static` were treated as ignorable filler that could accompany a type
  declaration but never qualify a file on its own. A file whose top-level items
  are all `use` statements is still reported — it declares nothing, so the new
  allowance does not reach it.

### Changed

- A top-level macro invocation or verbatim item now keeps a file in scope.
  Both were previously ignorable, so a file pairing a `struct` with an opaque
  macro body was excluded without the analyzer ever seeing what that macro
  expanded to. A macro-only file was already reported; the change is to files
  that mix a macro with declarations.
- `OPEN_POINTS.md` moved to `docs/OPEN_POINTS.md`, alongside the other
  long-form documentation. The published 0.1.0 tarball carries it at the root.

## [0.1.0] - 2026-08-16

First standalone release. The tool previously lived inside a private workspace
as `etheram-test-gap-gate`; this extracts it as a general-purpose cargo
subcommand with no ties to the repository it grew up in.

### Added

- `cargo twin4rust` reports source files under `src/` that have no mirrored
  test file at the corresponding path under `tests/`.
- `--manifest-path` and repeatable `--package` selection, resolved through
  cargo workspace metadata. Only production targets contribute source roots;
  `test`, `bench`, `example` and `custom-build` targets are excluded.
- Exit code `1` when any mirror is missing and `0` otherwise, for direct use
  as a CI gate.
- Exclusions for `lib.rs`, `main.rs`, `build.rs`, `mod.rs`, definition-only
  files, single-type files whose only `impl` is a trivial `new`, and packages
  whose name ends in `-validation`.

### Changed

- Relicensed from Apache-2.0 to MIT, matching the other published tools in
  this family.
