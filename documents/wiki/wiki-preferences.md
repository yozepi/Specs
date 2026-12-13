# Wiki Preferences — Specs (Project)

> Project-level preferences for the Specs BDD testing framework.
> Overrides matching sections in the global `wiki-preferences.md`.

## Global Constraints

<!-- Additive with global constraints; entries here win on conflict -->

- This project is a .NET BDD **testing framework** (a library consumed by test projects), not a service. Audience is developers writing tests with Specs.
- Do NOT generate `API-Reference.md` as an HTTP/endpoint reference. Replace it with `Usage-Guide.md` (see the `## Usage-Guide` section below) and link it from `Home.md` and `_Sidebar.md` in place of API Reference.
- Container engine, VPN, and internal-network guidance from global preferences does not apply — the framework has no container, network, or internal-registry dependencies. Omit Rancher Desktop and Zscaler from all pages.
- Do NOT generate `Configuration.md`, `Data-Layer.md`, `Background-Processing.md`, or `Authentication-&-Authorization.md`. Runner settings (`[appname].testconfig.json`, `SpecsBDD__*` environment variables) belong in `Usage-Guide.md`.
- Prefer the method-based `Specifications` API in all examples. Mention the legacy property-based `Spec` class only where needed for completeness.
- All code samples must be compilable C# drawn from or consistent with the repo (e.g. `tests/specs.BDD.IntegrationTests/`, `src/specs.BDD.Templates/templates/`). Do not invent APIs.

### Test Explorer Nesting (verified behavior)

Every page that describes how specs appear in an IDE or on the command line must match this behavior, which was verified in both IDEs on both hosts:

| Where | What it shows | `[Feature]` node label |
|---|---|---|
| Visual Studio + VSTest | namespace › class › `[Feature]` › tests | The `[Feature]` description (`Addition`) |
| Visual Studio + MTP | namespace › class › `[Feature]` › tests | The method name (`describe_addition`) |
| VS Code (C# Dev Kit) + VSTest or MTP | namespace › class › `[Feature]` › tests | The method name (`describe_addition`) |
| `dotnet test` (either host) | A flat list | — |
| `dotnet run -- --list-tests` (MTP) | The full nested tree, contexts included | — |

- In both IDEs, each test's name is its full `Feature → context → spec` path.
- Never claim that contexts appear as tree nodes in an IDE, that the IDE tree is "fully nested", or that MTP gives a deeper IDE tree than VSTest. Contexts appear only in test names and in MTP's console tree.
- Never say VS Code ignores the hierarchy or lists specs directly under their class.
- If you show the tree example in `Usage-Guide.md` (`### In Visual Studio`), keep it four levels deep below the project, ending in a leaf such as `Addition → when adding two positive numbers → returns the sum`. State explicitly that the tree is the same on both hosts, using exactly this wording before and after the tree block:

```markdown
Visual Studio only nests tests four levels deep, and that's true on both hosts: VSTest and MTP give you the same tree shape. It looks like this:

<!-- tree example goes here -->

Everything below the `[Feature]` shows up in the spec's name, so you never lose the context. MTP doesn't add deeper levels here; contexts only show up as their own nodes in `dotnet run -- --list-tests`. The one difference between hosts: on MTP, the `[Feature]` node shows the method name (`describe_addition`) instead of its description.
```

Keep the existing sentence about grouped reports using emoji in Visual Studio right after that paragraph.

### Canonical Examples

Wiki samples must match the READMEs so the two never drift apart.

- **`CalculatorSpecs`** — Whenever a page shows the starter calculator spec, copy the C# and VB samples from `src/specs.BDD.Templates/README.md` (section "Quick Start") exactly: imports, separate field declarations, the constructor `BeforeEach` reset, `describe_addition`, the `"when adding two positive numbers"` context, and the `"returns the sum"` assertion. You may drop the `namespace` line only. Do NOT use the root `README.md` variant (it is C#-only and uses a `Calculator` class that the templates don't have).
- **Pending specs and expected exceptions** — Reuse the C# lines from the root `README.md` ("Pending specs" and "Expected exceptions") verbatim: same spec names (`"is not written yet"`, `"is excluded for now"`, `"a pending scenario"`, `"throws"`, `"explains why"`), exception type, and verifier. A wiki sample may wrap them in a class, `[Feature]`, or context and add extra specs (e.g. `TODOAsync`) to show more, but must not rename or rewrite the README lines. VB versions mirror the same names, types, and behavior.
- **Keep in sync** — When an example changes in either README, update the matching wiki samples in the same change.

### Expandable C#/VB Layout

Every page that shows C# and VB versions of the same example uses the collapsible layout from `src/specs.BDD.Templates/README.md`, with C# first and expanded and VB collapsed:

````markdown
<details open>
  <summary><b>C# Example</b></summary>

```csharp
// C# sample
```

</details>

<details>
  <summary><b>Visual Basic Example</b></summary>

```vb
' VB sample
```

</details>
````

- Keep a blank line after `<summary>` and before `</details>`, or GitHub won't render the fenced block.
- For `.csproj` / `.vbproj` pairs, use the summaries `C# Project` and `Visual Basic Project`.
- Single-language blocks (CLI commands, JSON, `.runsettings` XML, Mermaid, console output) stay as plain fenced blocks.

### Updating an Existing Wiki

These rules apply to pages that already exist, not just to newly generated ones. When the wiki agent updates or refreshes the wiki, it must bring every existing page into compliance:

- Convert any adjacent ` ```csharp ` / ` ```vb ` pairs (and `.csproj` / `.vbproj` pairs) to the expandable layout. Today these are in `Home.md` ("Here's a taste") and `Usage-Guide.md` (Quick Launch, Installation project files, every Writing Specs subsection, Reporting Levels).
- Replace drifted samples with their canonical source. For example, the `Home.md` "Here's a taste" sample must be the full templates README `CalculatorSpecs`, including the constructor `BeforeEach` reset and separate field declarations.
- Rewrite the `Usage-Guide.md` pending and expected-exception samples so they contain the root README lines verbatim. Keep any extra specs that illustrate more behavior.
- Replace the `Home.md` one-line tagline with the `### Opening Section` below, and remove "first release pending" wording.
- Apply `### Audience`, `### Sections to Omit`, `### Using Specs Section`, and `### Contributing Section` (under `## Home`) to the existing `Home.md`. Remove "Architecture at a Glance", "Tech Stack", "Status", "Quick Links", and the "Pages" heading with its "Development" / "Operations" lists. Add `## Using Specs` and `## Contributing`, and move the Tech Stack table to `Building-from-Source.md`.
- On `Home.md`, put the NuGet badges first (each labeled with its package name, including `specs.core`), then the release badge and the license badge in a separate group (see `### Opening Section`, item 3).
- On `Home.md`, remove `## Quick Links` entirely. The source code link moves to `Building-from-Source.md` (see `## Building-from-Source`, `### Source Code Link`).
- On `Home.md`, remove the `## Pages` heading and promote `### Using Specs` to `## Using Specs` (see `### Using Specs Section`), followed by the existing `## Contributing`.
- Group `_Sidebar.md` into two collapsible groups after `Home`, using exactly this layout (no "Development" or "Operations" groups):

```markdown
<!-- GitHub Wiki Sidebar -->

**Specs**

[Home](Home)

---

<details open>
<summary><strong>Using Specs</strong></summary>

- [Usage Guide](Usage-Guide)
- [Troubleshooting](Troubleshooting)

</details>

<details open>
<summary><strong>Contributing</strong></summary>

- [Building from Source](Building-from-Source)
- [Architecture](Architecture)
- [Design Patterns](Design-Patterns)
- [Testing](Testing)
- [Deployment](Deployment)
- [Decision Log](Decision-Log)
- [Contributing Guide](https://github.com/yozepi/Specs/blob/main/.github/CONTRIBUTING.md)
- [Security Policy](https://github.com/yozepi/Specs/blob/main/.github/SECURITY.md)

</details>
```

- Add the Contributing Guide and Security Policy links to the end of the `Home.md` `## Contributing` list (see `### Contributing Section`) and to the end of the `_Sidebar.md` Contributing group (layout above).

- If `Getting-Started.md` exists, rename it to `Building-from-Source.md` (`git mv`, to keep history) and update every link to it, including the wiki pages' Related Pages lists and the root `README.md` (`https://github.com/yozepi/Specs/wiki/Building-from-Source`). Leave no `Getting-Started` links anywhere. See `## Building-from-Source`.
- On `Building-from-Source.md`, apply `### Audience Note`, `### Test Results`, and `### No Leftover TODOs`: replace the consumer blockquote, drop the results column and the solution totals sentence, and remove any `<!-- TODO ... -->` comments.
- On `Home.md`, replace the comparison table with the exact table in `### Introduction Tone`, and replace the closing "Ready to try it?" line with the Quick Launch version.
- On `Usage-Guide.md` (`### In Visual Studio`), replace the sentences around the tree example with the exact wording in `### Test Explorer Nesting`.
- On `Usage-Guide.md`, add `### Which Package Do I Need?` as the first subsection of `## Installation` (see `### 2. Installation` under `## Usage-Guide`).
- Change only what these rules require; leave the rest of each page's prose and structure intact.

## Home

### Audience

`Home.md` is for **consumers**: developers deciding whether to use Specs and getting started writing tests with it. It explains what the framework does and how it feels to use. Contributor material (architecture, build, tech stack, test status, CI/CD) belongs on the contributor pages; Home only links to them from `## Contributing`.

### Sections to Omit

Do NOT include these on `Home.md`:

- `## Architecture at a Glance` (no architecture diagram and no Architecture link outside `## Contributing`)
- `## Tech Stack`, which goes in `Building-from-Source.md` as `## Tech Stack`, placed after the prerequisites
- `## Status`. Don't move it anywhere: test status is covered in `Building-from-Source.md` and `Testing.md`, and build/versioning details are in `Deployment.md`
- `## Quick Links`. Every link it held is already on the page: the Usage Guide and Troubleshooting under `## Using Specs`, and the NuGet packages as badges. The source code link goes to `Building-from-Source.md` instead
- `## Pages`, including its `### Development` and `### Operations` lists. The consumer links get their own `## Using Specs` section (see `### Using Specs Section`)

### Using Specs Section

Place a `## Using Specs` section right before `## Contributing`. Use a bullet list of links with short descriptions, matching the style of `## Contributing`:

- [Usage Guide](Usage-Guide): quick launch, installation, writing specs, running and filtering, settings, cheat sheet
- [Troubleshooting](Troubleshooting): specs not discovered, MTP not used, Test Explorer differences

### Contributing Section

End `Home.md` with a `## Contributing` section: one informal sentence inviting contributors, then a bullet list of links with short descriptions:

- [Building from Source](Building-from-Source): clone, build, and test the repo
- [Architecture](Architecture): C4 context, container, and component views
- [Design Patterns](Design-Patterns): the patterns behind the core and runners
- [Testing](Testing): how the framework's own test suites are organized and run
- [Deployment](Deployment): packaging, versioning, CI, and NuGet releases
- [Decision Log](Decision-Log): architectural decisions and rationale
- [Contributing Guide](https://github.com/yozepi/Specs/blob/main/.github/CONTRIBUTING.md): how to propose changes, coding conventions, and the pull request checklist
- [Security Policy](https://github.com/yozepi/Specs/blob/main/.github/SECURITY.md): supported versions and how to report a vulnerability privately

Link `CONTRIBUTING.md` and `SECURITY.md` with these absolute `https://github.com/yozepi/Specs/blob/main/.github/...` URLs (not repo-relative paths) so they resolve in the GitHub Wiki.

### Opening Section

Open `Home.md` with the opening section of `src/specs.BDD.Templates/README.md` (everything above "Which package do I need?"), adapted to describe the framework rather than the templates package:

1. Title: `# Specs.BDD - Jest-style describe/it testing for .NET`.
2. Keep the wiki publishing HTML comment directly under the title.
3. Badges in two groups separated by a blank line, in this order:
   - NuGet badges (one per line, no blank lines between them) for `specs.BDD.Templates`, `specs.BDD.VSTest`, `specs.BDD.MTP`, and `specs.core`. Each must show its package name on the badge itself. Use `https://img.shields.io/nuget/v/<package>.svg?label=<package>` with alt text `NuGet <package>`, linking to `https://www.nuget.org/packages/<package>`.
   - The release badge (alt text `Release`) using `https://img.shields.io/github/actions/workflow/status/yozepi/Specs/release.yml?label=release`, linking to `https://github.com/yozepi/Specs/actions/workflows/release.yml`, followed on the next line by the MIT license badge (alt text `License`) using `https://img.shields.io/badge/license-MIT-blue.svg`, linking to `https://github.com/yozepi/Specs/blob/main/LICENSE`.
4. Tagline as an `##` heading: `An RSpec and Jest style BDD testing framework for .NET.` Drop the "templates for" wording.
5. The two-column `Isn't this just better | than this?` table with the Specs and NUnit Test Explorer screenshots. Use absolute `https://raw.githubusercontent.com/yozepi/Specs/main/documents/images/...` URLs (`VS-Test-specs-bdd.png`, `VS-Test-NUnit.png`) so the images render in the GitHub Wiki.
6. The summary paragraph, reworded to describe Specs itself (not "the generated project"): `describe` / `context` / `it` specs in C# or VB, nesting under namespace › class › `[Feature]` in Visual Studio and VS Code with the full `Feature → context → spec` path in each test's name (never claim contexts appear as tree nodes), running with `dotnet test`, and that MTP projects also run with `dotnet run`.

The opening section replaces any one-line tagline and comes right before `## What Is This?`. Don't mark packages as unreleased anywhere on the page.

<!-- The rules below apply to the introduction ("What Is This?") on Home.md -->

### Introduction Tone

- Use the same informal, developer-to-developer voice as the Usage Guide.
- Help the reader grasp the intent quickly by relating Specs to popular frameworks they likely know:
  - **RSpec** (Ruby) and **Jasmine / Jest / Mocha** (JavaScript) — the `describe` / `context` / `it` style Specs brings to .NET.
  - **NSpec** — the closest .NET ancestor; Specs keeps its grammar and leads with Test Explorer integration (Visual Studio and VS Code) and support for both test hosts (VSTest and MTP), plus first-class async. Do NOT list pending specs as an advantage: NSpec has had `xit` and `todo` for years.
  - **xUnit / NUnit / MSTest** — what Specs is *not*: flat test methods with a single setup/teardown.
  - **SpecFlow / Reqnroll** — no step-definition glue; specs are plain, refactorable code. Do NOT say "without the Gherkin" or "no `.feature` files"; a Gherkin flavor of Specs is planned.
- Present the comparisons as this exact table, right after the "If you've used any of these, you already get the idea:" sentence:

```markdown
| If you know… | Then Specs is… |
|--------------|----------------|
| **RSpec** (Ruby), **Jasmine / Jest / Mocha** (JavaScript) | That same `describe` → `context` → `it` style, in C# and VB |
| **NSpec** | Its closest .NET relative. Same grammar, plus Test Explorer integration in Visual Studio and VS Code, support for both of .NET's test hosts, and first-class async |
| **xUnit / NUnit / MSTest** | A different shape. Instead of flat `[Test]` methods with one setup/teardown, you get nested contexts and five lifecycle hooks |
| **SpecFlow / Reqnroll** | No step-definition glue. Your specs are plain code you can refactor like any other code |
```

- Keep comparisons factual and brief; don't disparage other frameworks.
- End the introduction (after the "What else comes in the box" list and the "Specs is tested with Specs" line) with exactly: `Ready to try it? Jump to the [Quick Launch](Usage-Guide#quick-launch) in the Usage Guide.` The Quick Launch is the consumer getting-started page; don't link a "Getting Started" page from the introduction.
- Show the intro sample ("Here's a taste") in both C# and VB using the canonical `CalculatorSpecs` and the expandable layout (see `### Canonical Examples` and `### Expandable C#/VB Layout`).

## Building-from-Source

<!-- Replaces the global Getting-Started section. Generate as documents/wiki/Building-from-Source.md; do NOT generate Getting-Started.md -->

Consumers click anything called "Getting Started", so the contributor build page is named **Building from Source**: file `Building-from-Source.md`, title `# Building from Source`, and link text `[Building from Source](Building-from-Source)` everywhere (Home `## Contributing`, `_Sidebar.md`, and every page's Related Pages list). The consumer getting-started path is the Usage Guide's `## Quick Launch`.

### Additional Prerequisites

None beyond the .NET SDK pinned in `global.json`.

### Audience Note

Building-from-Source targets **contributors** (clone, build, run the repo's own tests). Direct consumers to the Quick Launch from a second blockquote right under the contributor note:

```markdown
> **Want to use Specs in your own tests?** Start with the [Quick Launch](Usage-Guide#quick-launch) in the Usage Guide instead — it covers installing the packages, scaffolding a project, and writing specs.
```

### Test Results

Don't list exact test counts (totals, passed, skipped, or per-project numbers); they go stale with every PR. Under `### Expected results` (in `## Running Tests`), use a three-column `Test Suite | Project | Host` table with no results column, one row per test project, followed by exactly:

```markdown
Both solutions should be all green, with pending specs showing as Skipped. Skipped results are expected; failures are not. See [Testing](Testing) for details.
```

### No Leftover TODOs

Don't leave `TODO` comments or other unverified notes in published pages. Verify the fact or drop the claim.

### Source Code Link

Link the repository from the top-of-page contributor note (the blockquote under the title), for example: `Source code: [github.com/yozepi/Specs](https://github.com/yozepi/Specs).` This replaces the "Source code" row formerly in the `Home.md` Quick Links.

### IDE Notes

In the Visual Studio and VS Code steps, describe the test tree according to `### Test Explorer Nesting`. Because `Specs.sln` uses VSTest, Visual Studio shows `Namespace › Class › [Feature]`, while VS Code shows the `[Feature]` method name (for example `describe_addition`). In both, each spec is named `Feature → context → spec`.

## Usage-Guide

<!-- Replaces API-Reference.md. Generate as documents/wiki/Usage-Guide.md -->

Structure the page as progressive disclosure: a quick launch first, then increasing depth. Every section pairs a short explanation with a code sample.

### Audience & Tone

- The audience is strictly **developers writing tests** with Specs. Do NOT include anything about code internals: no framework class names beyond the authoring API (`Specifications`, `[Feature]`, `[ReportingLevel]`, `ReportingLevel`, the lifecycle methods and indexers, `TODO` / `TODOAsync`, `ShouldThrow<T>`), no source-file links into `src/`, no builder/executor/adapter/runner-component discussion, and no "consumed by" columns.
- Write informally, like one developer explaining things to another over coffee: second person ("you"), contractions, short sentences, the occasional light aside. Stay accurate and concise — friendly, not jokey or padded.
- Assume every Specs NuGet package (`specs.BDD.VSTest`, `specs.BDD.MTP`, `specs.BDD.Templates`, and their dependencies) is published and installable from nuget.org. Do not include local-pack, local-feed, or "before the first release" workarounds.

### Visual Basic

- Show every authoring code sample in both C# and VB.NET under the same explanation, using the expandable layout (see `### Expandable C#/VB Layout`): C# expanded first, VB collapsed.
- Samples covered by `### Canonical Examples` must match their README source.
- VB samples must be idiomatic and compilable, and consistent with the VB templates in `src/specs.BDD.Templates/templates/specs-vstest-vb/` and `specs-mtp-vb/` (e.g. `Inherits Specifications`, `<Feature("...")>`, `Sub()` / `Async Function()` lambdas, indexer assignment syntax).
- Command-line samples cover VB where it differs (e.g. `dotnet new specs-vstest -lang VB`).
- Project-file samples show both `.csproj` and `.vbproj` only where they differ, using the expandable layout with `C# Project` / `Visual Basic Project` summaries.

### 1. Quick Launch

- Fastest path from zero to a passing spec in under a minute.
- Use the `dotnet new` templates from `specs.BDD.Templates` (`specs-vstest`, `specs-mtp`; C# and VB variants), then `dotnet test`.
- Show one minimal `Specifications` class with a single `[Feature]`, `Act`, and `It`.
- End with a one-line pointer to [Which Package Do I Need?](#which-package-do-i-need) for readers who aren't using a template.

### 2. Installation

Open with `### Which Package Do I Need?`, adapted from the "Which package do I need?" section of `src/specs.BDD.Templates/README.md`:

- A short lead-in sentence, then the four-row `Package | Use it when` table in this order: `specs.BDD.Templates`, `specs.BDD.MTP`, `specs.BDD.VSTest`, `specs.core`. Link each package name to its nuget.org page.
- Drop the README's "(this one)" marker, and keep the row text from the README.
- Follow the table with the README's note that the `specs-mtp` and `specs-vstest` templates already reference the matching runner package.
- Don't repeat the "specs behave the same on both hosts" sentence or the README's "More:" link. `### Pick a Test Host` already covers both.
- Keep the README and this table in sync, as with `### Canonical Examples`.

Then cover choosing a test host in `### Pick a Test Host`, keeping that exact heading because `src/specs.BDD.Templates/README.md` links to `Usage-Guide#pick-a-test-host` (table: VSTest via `specs.BDD.VSTest` vs Microsoft.Testing.Platform via `specs.BDD.MTP`, with when to pick each). In the MTP row, give filtering by tree path, a console tree from `dotnet run`, and a test project you can `dotnet run` as reasons to pick it. Never offer a deeper IDE tree as a reason (see `### Test Explorer Nesting`). Then:

- **CLI** — `dotnet new install` for templates, `dotnet add package` for existing projects, and the MTP `global.json` `test.runner` setting for `dotnet test` on .NET 10.
- **Visual Studio** — create/open the test project, add the package via NuGet Package Manager, build, run and debug from Test Explorer, and describe how the spec tree nests: namespace › class › `[Feature]`, with the `Feature → context → spec` path in each test's name. Note that on MTP the `[Feature]` node shows the method name (`describe_addition`) instead of its description.
- **VS Code** — required extension (C# Dev Kit), add the package, and run and debug from the Testing view. Say it nests the same way as Visual Studio, down to the `[Feature]`, but labels the `[Feature]` node with the method name on both hosts.

### 3. Core Concepts

- The **Suite → Feature Set → Scenario → Specification** hierarchy and how it maps to classes, `[Feature]` methods, `Describe`/`Context`, and `It`.
- Why a `[Feature]` method is required for discovery.

### 4. Writing Specs (progressive)

Each subsection builds on the previous example:

1. `Act` + `It` assertions
2. Nested `Describe` / `Context` scenarios
3. Lifecycle hooks — `BeforeAll`, `BeforeEach`, `Act`, `AfterEach`, `AfterAll`; execution order (include a sequence diagram) and the once-per-context guarantee for partial runs
4. Async specs and hooks (`ItAsync`, async lifecycle hooks)
5. Expected exceptions — `ShouldThrow<T>()` with and without a verifier
6. Pending specs — `TODO`, `TODOAsync`, `xIt`, `xItAsync`, `xContext`, `xDescribe`, and how they report
7. Assertions — Specs has no built-in assertion library; any exception fails a spec, so use your favorite library (e.g. NFluent) or plain exceptions

### 5. Running and Filtering

- `dotnet test` basics for each host
- VSTest filtering (`--filter IsPending=true|false`)
- MTP tree-node paths and `--treenode-filter` examples, including escaping rules
- Reporting levels — `[Feature(Level = ReportingLevel.Feature)]` and `[ReportingLevel]`

### 6. Runner Settings (MTP)

- `[appname].testconfig.json` `SpecsBDD` section and `SpecsBDD__*` environment variables
- Table of each setting, its effect, and default (no consuming-class column)
- The VSTest `.runsettings` equivalents

### 7. Cheat Sheet

- One-page table of every authoring keyword/method with a one-line description and link back to its section.

## Deployment

<!-- Replaces global Deployment section -->

### Access Requirements

Not applicable — deliverables are NuGet packages (`specs.core`, `specs.BDD.VSTest`, `specs.BDD.MTP`, templates; `specs.BDD` is embedded in the runners). Document packaging/versioning from `Directory.Build.props`, `Directory.Packages.props`, and any CI workflows found; omit Azure, container registry, DNS, and certificate content.

## Troubleshooting

<!-- Replaces global Troubleshooting section -->

### Additional Issues

Focus on consumer-facing issues: specs not discovered (missing `[Feature]`, wrong package for the host), MTP not used by `dotnet test` (missing `global.json` runner setting), multiple solutions at repo root requiring an explicit solution argument, and Test Explorer showing the `[Feature]` node's method name (`describe_addition`) instead of its description. That happens in VS Code on both hosts and in Visual Studio on MTP. Frame it as expected behavior, with every IDE nesting to the `[Feature]` and each test's name starting with the `[Feature]` description (see `### Test Explorer Nesting`). Don't frame it as Visual Studio and VS Code showing different trees.
