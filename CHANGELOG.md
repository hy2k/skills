# Changelog

All notable changes to this package are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this package uses
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.6.0] - 2026-12-04

### Added

- `agent-conventions` treats `agentpm.toml` as a generated tree, documents `local` directories as checked-in source, and names `agentpm check` alongside `apm audit`.

### Changed

- Install and update prompts choose `agentpm` or APM from the repo manifest, bootstrap the missing tool with mise, and stop instead of converting a mixed tree. The package manager version stays the consumer's choice.

## [0.5.3] - 2026-12-03

### Changed

- `domain-modeling/adr-format.md` separates decision rationale from change history: the body keeps the why, `Consequences` holds durable constraints, changelog-style lines are banned, and the delete test keeps the rationale. `domain-modeling/SKILL.md`, `grilling`, and `agent-conventions/domain.md` point at that rule.

## [0.5.2] - 2026-11-22

### Fixed

- `agent-conventions/quality-gates.md` scope bullets answered the same question two ways: a dependency-only change hit the full sequence as a dependency and the targeted checks as a bump with no code change. The scope now keys on whether the code, build or tests consume the dependency, not on whether the bump changed code.

## [0.5.1] - 2026-11-22

### Fixed

- `implement` resolves each ticket on the default sequential path: a local ticket edit rides in its per-ticket commit, a remote ticket closes through the tracker's own operation, and `docs/agents/issue-tracker.md` stays the authority on what closure records. The catch-all "once done" paragraph now resolves tickets for both modes, and parallel mode no longer repeats the tracker-doc read.
- `issue-tracker-local.md` removes an archived feature's `<feature-slug>/NN` refs from every other feature's `blocked_by` before the directory goes. A ref to a deleted file never resolves, so it would gate a ticket forever; a ref to a resolved ticket stays, because resolution already satisfies the gate.
- `artifact-paths.md` makes archiving the user's call: a finished feature's directory becomes eligible for deletion, but resolving the last ticket never triggers it and no skill deletes it unbidden.

## [0.5.0] - 2026-11-16

### Added

- `agent-conventions/metadata-format.md` defines one YAML frontmatter block for ADRs, research records, and local tickets: typed keys per artefact, partial retirement with scope bullets, the ticket status vocabulary and frontier test, ref syntax, YAML style, native-only remote trackers, and the one-commit migration.
- ADR-0004 records the frontmatter container and ADR-0005 the ticket lifecycle vocabulary.

### Changed

- `ADR-FORMAT.md` and `GLOSSARY-FORMAT.md` are `adr-format.md` and `glossary-format.md`; lowercase is the preference, and uppercase stays a preference for widely recognized filenames such as `README.md`, `AGENTS.md`, `SKILL.md`, `CHANGELOG.md`, and `ISSUE-TEMPLATE.md`. Every reference follows.
- Artefact templates carry the frontmatter block. `adr-format.md` retires a record through `status` and `superseded_by`, adds `partially-superseded` with one scope bullet per edge, and allows metadata conversion on retired records. The local ticket template and tracker seed use `type`, `status`, `blocked_by`, `recommended_order`, and `subsumed_by`; the frontier skips `deferred`, `resolved`, `subsumed`, and `wontfix`. ADR-0001 to ADR-0003 convert, and the `agent-conventions` refresh converts every artefact in one commit per repo.

## [0.4.0] - 2026-11-16

### Changed

- `domain-modeling` replaces the loose ADR guidance with a four-condition gate (three criteria plus one question per record), a revise/supersede/no-record test, append-only numbering with a single duplicate-number repair, exact retirement status wording, a ban list for record content, and a rule that measured sweeps go to `docs/research/` with a commit column per table. `SKILL.md` restates none of it; `agent-conventions/artifact-paths.md` points at the format file instead of paraphrasing the rule.
- `agent-conventions` and `domain-modeling` declare glossary paths in `docs/agents/domain.md`, default to `docs/glossary.md` and `docs/glossary-map.md`, place context glossaries at `src/<context>/docs/glossary.md`, and migrate root `GLOSSARY.md` / `GLOSSARY-MAP.md` during setup. Every skill that named a glossary path now reads the declaration first; a declared path with no file means no glossary, and the file is created lazily. Migration rewrites the README, `docs/**`, and `AGENTS.md`, and reports code references without editing them.
- `agent-conventions` asks one vocabulary question on first setup for multi-context instead of inferring from monorepo shape. A yes collects the contexts and writes `docs/glossary-map.md`; a no writes the single-context layout.
- `glossary-format.md` states alphabetical order by default within each section, owner-chosen sections, no size threshold, and exempts the glossary map from the ordering rule.

## [0.3.0] - 2026-11-15

### Added

- `mise.toml` requests the latest APM CLI and `mise.lock` pins the resolved version and checksums. `mise run release <version>` cuts a release end to end: changelog section, `apm.yml` and `plugin.json` bumps, README tag pins, `apm install` / `compile --validate` / `audit` / `pack`, a `chore(release)` commit, and the annotated tag. It prints the push commands and never pushes.
- `to-tickets` writes an advisory `Recommended order` line (`<n> of <total> | <NN> → <NN> → …`) when proposed tickets share a surface, records the shared surfaces and reasons in each ticket's Comments, and reserves `Blocked by` for dependencies that would make the blocked work wrong or wasted. A single ticket or a set with no shared surface carries no order line, and `Recommended order` is never encoded as a blocking link.
- `implement` runs a set that carries `Recommended order` sequentially, one writer per shared surface, and asks for an explicit override before parallel mode on a set that shares one.

### Changed

- `to-tickets` and the local tracker conventions write ticket metadata as a bullet list (`- **Status:** …`), never bare `Field: value` lines, which merge into one paragraph in a Markdown preview. The local ticket template gains `## What to build` and `## Acceptance criteria` headings, with metadata under the title. Existing tickets are left as they are.
- `to-tickets` and `implement` bind the frontier, and with it the stop condition, to the set the user named: the feature's `issues/` directory locally or the parent issue's children on a real tracker. Other feature directories and unrelated parent issues are not frontier candidates, so a run ends when that set is empty rather than roaming the repo.

## [0.2.1] - 2026-11-11

### Changed

- `asking.md` documents the separate option-note channel omp returns with HTML form answers (`notes[]`, plus `Option notes:` in the result text); `grilling` names the decision's rationale rather than a per-option note.

## [0.2.0] - 2026-11-10

### Added

- `agent-conventions` can refresh an existing `docs/agents/` setup from updated seed templates.
- README update prompt for applying a new release tag to an installed repo.

### Changed

- `asking.md` detects the question tool by schema shape (`html` form vs `questions[]`) and documents omp's HTML form contract.
- `grilling` asks for rationale explicitly when a decision needs more than the pick.

## [0.1.0] - 2026-11-09

### Added

- Initial release: engineering workflow skills for grilling, specs, tickets, implementation, review, diagnosis, domain modeling, research, PRs, handoffs, and provisioning.
