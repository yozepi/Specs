# specs.BDD.MTP - Jest-style describe/it testing for .NET

[![NuGet](https://img.shields.io/nuget/v/specs.BDD.MTP.svg)](https://www.nuget.org/packages/specs.BDD.MTP)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/yozepi/Specs/blob/main/LICENSE)
[![Release](https://img.shields.io/github/actions/workflow/status/yozepi/Specs/release.yml?label=release)](https://github.com/yozepi/Specs/actions/workflows/release.yml)

The [Microsoft.Testing.Platform](https://learn.microsoft.com/dotnet/core/testing/microsoft-testing-platform-intro) (MTP) runner for [Specs.BDD](https://github.com/yozepi/Specs), an RSpec and Jest style BDD testing framework for .NET. This package discovers and runs `Specifications` tests in Visual Studio Test Explorer, VS Code, dotnet run, and `dotnet test` (configuration required), with source navigation, Test Explorer nesting down to the `[Feature]`, and `testconfig.json` / environment-variable configuration.

| Isn't this just better | than this? |
|---|---|
| ![Specs.BDD example](https://raw.githubusercontent.com/yozepi/Specs/main/documents/images/VS-Test-specs-bdd.png) | ![NUnit example](https://raw.githubusercontent.com/yozepi/Specs/main/documents/images/VS-Test-NUnit.png) |

Write `describe` / `context` / `it` specs in C# or VB. In Visual Studio and VS Code, specs nest under namespace › class › `[Feature]`, and each test's name is its full `Feature → context → spec` path. `dotnet test` lists the same paths, and `dotnet run -- --list-tests` prints the whole tree.

## Which package do I need?

| Package | Use it when |
|---|---|
| [`specs.BDD.Templates`](https://www.nuget.org/packages/specs.BDD.Templates) | You want a fully configured, ready-to-run Specs.BDD project without manual setup. Run `dotnet new specs-mtp` or `dotnet new specs-vstest`, or select a Specs template in Visual Studio's **Add New Project** dialog. Each template includes the corresponding runner package and test project configuration |
| [`specs.BDD.MTP`](https://www.nuget.org/packages/specs.BDD.MTP)&nbsp;(this&nbsp;one) | You're setting up a project manually instead of using a template, and want to use the [Microsoft.Testing.Platform](https://learn.microsoft.com/dotnet/core/testing/microsoft-testing-platform-intro) (MTP) |
| [`specs.BDD.VSTest`](https://www.nuget.org/packages/specs.BDD.VSTest) | You're setting up a project manually instead of using a template, and want to use the classic VSTest setup. |
| [`specs.core`](https://www.nuget.org/packages/specs.core) | You're building your own runner or host and want the same lifecycle semantics as the built-in runners |

The `specs-mtp` and `specs-vstest` templates already reference the corresponding runner package; you don't need to add it separately.

Your specs behave the same on both hosts, so switching later only means swapping the package.

More: [Pick a Test Host](https://github.com/yozepi/Specs/wiki/Usage-Guide#pick-a-test-host)

## Installation

Start from a template:

```shell
dotnet new install specs.BDD.Templates           # This only needs to be done once.
dotnet new specs-mtp -n MyApp.Specs              # add -lang VB for Visual Basic
```

Or add the runner to an existing project:

```shell
dotnet add package specs.BDD.MTP
dotnet add package NFluent          # optional: use any assertion library you like
```

The package turns your project into a test application (`OutputType=Exe`, `IsTestProject=true`) and generates its entry point, so you don't need `Microsoft.NET.Test.Sdk`.

If you want `dotnet test` to use MTP on the .NET 10 SDK, add this to the `global.json` that covers your project:

```json
{
  "test": {
    "runner": "Microsoft.Testing.Platform"
  }
}
```

More: [From the Command Line](https://github.com/yozepi/Specs/wiki/Usage-Guide#from-the-command-line)

## Quick Start

Here is an example of a specifications test (included when you use a template):


<details open>
  <summary><b>C# Example</b></summary>

```csharp
using NFluent;
using specs.BDD;
using specs.BDD.Attributes;

namespace MyApp.Specs;

public class CalculatorSpecs : Specifications
{
    int num1;
    int num2;
    int result;

    public CalculatorSpecs()
    {
        BeforeEach(() => num1 = num2 = result = 0);
    }

    [Feature("Addition")]
    public void describe_addition()
    {
        Act(() => result = num1 + num2);

        Context["when adding two positive numbers"] = () =>
        {
            BeforeEach(() => { num1 = 2; num2 = 3; });

            It["returns the sum"] = () => Check.That(result).IsEqualTo(5);
        };
    }
}
```

</details>

<details>
  <summary><b>Visual Basic Example</b></summary>

```vb
Imports NFluent
Imports specs.BDD
Imports specs.BDD.Attributes

Public Class CalculatorSpecs
    Inherits Specifications

    Private num1 As Integer
    Private num2 As Integer
    Private result As Integer

    Public Sub New()
        BeforeEach(
            Sub()
                num1 = 0
                num2 = 0
                result = 0
            End Sub)
    End Sub

    <Feature("Addition")>
    Public Sub describe_addition()
        Act(Sub() result = num1 + num2)

        Context("when adding two positive numbers") =
            Sub()
                BeforeEach(
                    Sub()
                        num1 = 2
                        num2 = 3
                    End Sub)

                It("returns the sum") = Sub() Check.That(result).IsEqualTo(5)
            End Sub
    End Sub
End Class
```

</details>


Every suite needs at least one `[Feature]` method, or Specs won't discover it.

More: [Writing Specs](https://github.com/yozepi/Specs/wiki/Usage-Guide#writing-specs)

## Usage

### Run in your IDE

In Visual Studio's Test Explorer, specs nest as namespace › class › `[Feature]` method (for example `describe_addition`), and the rest of the path (`Feature → context → spec`) is shown in each test's name. Double-click a spec to jump to its `It` line, and use the CodeLens links above each `[Feature]` method to run or debug it.

![VS Test Explorer showing specs](https://raw.githubusercontent.com/yozepi/Specs/main/documents/images/VS-test-explorer.png)

VS Code (with C# Dev Kit) shows the same tree: namespace › class › `[Feature]` method, with the full `Feature → context → spec` path as each test's name.

![VSCode Test Explorer showing specs](https://raw.githubusercontent.com/yozepi/Specs/main/documents/images/VSCode-test-explorer.png)

More: [In Visual Studio](https://github.com/yozepi/Specs/wiki/Usage-Guide#in-visual-studio) · [In VS Code](https://github.com/yozepi/Specs/wiki/Usage-Guide#in-vs-code)

### Filter by tree path - Available in MTP only!

Every spec has a path: `/<assembly>/<namespace>/<class>/<Feature>/<context>/…/<spec>`. Use `*` for one level and `**` for any depth.

```shell
dotnet run -- --list-tests                                          # show every path
dotnet run -- --treenode-filter "/*/*/CalculatorSpecs/Addition/**"  # a whole [Feature]
dotnet test --treenode-filter "/*/*/*/*/when dividing by zero/*"    # one scenario everywhere
```

In names, escape `(`, `)`, `*`, `|`, `&`, `[`, `]` with `\`, write `/` as `%2F`, and write `%` as `%25`.

More: [Filtering on MTP](https://github.com/yozepi/Specs/wiki/Usage-Guide#filtering-on-mtp---treenode-filter)

### Group a feature into one result

You can switch between two reporting styles: **test-level reporting** (default) or **feature-level reporting**. Feature-level reporting rolls every test in a `[Feature]` into one test result. Actual tests and contexts are listed in the result's `Test Details Summary`.

<figure>
    <figcaption>An example of feature level reporting</figcaption>

![Feature level reporting](https://raw.githubusercontent.com/yozepi/Specs/main/documents/images/VS-Test-specs-bdd-summary.png)

</figure>

The reporting level can be set at multiple hierarchical locations, with each one overriding the higher levels.
- Via configuration (see [Configuration](#configuration))
```json
{
  "SpecsBDD": {
    "ReportingLevel": "Feature"
  }
}
```

- Via an assembly-level `[ReportingLevelAttribute]`
  (overrides configuration)
```csharp
[assembly:ReportingLevel(ReportingLevel.Feature)]
```

- Via a class-level `[ReportingLevelAttribute]`
  (overrides configuration and assembly level `[ReportingLevelAttribute]`)
```csharp
    [ReportingLevel(ReportingLevel.Feature)]
    public class OidcService : Specifications
```

- Via the `[FeatureAttribute]`
  (overrides configuration, class, and assembly level `[ReportingLevelAttribute]`)
```csharp
// Feature level grouping
[Feature("Authorize", Level = ReportingLevel.Feature)]
public void describe_authorize() { /* ... */ }
```

More: [Reporting Levels](https://github.com/yozepi/Specs/wiki/Usage-Guide#reporting-levels)

### Write your own entry point (MTP package only)

By default the package generates `Main` for you. To host the framework yourself, set `<GenerateTestingPlatformEntryPoint>false</GenerateTestingPlatformEntryPoint>` in your project and call `AddSpecsBDD()`:

```csharp
using Microsoft.Testing.Platform.Builder;
using specs.BDD.TestingPlatform;

var builder = await TestApplication.CreateBuilderAsync(args);
builder.AddSpecsBDD();
using var app = await builder.BuildAsync();
return await app.RunAsync();
```

`AddSpecsBDD()` registers the Specs test framework for the entry assembly and enables `--treenode-filter`.

## Configuration

Put settings in a `[appname].testconfig.json` next to your test app (e.g. `MyApp.Specs.testconfig.json`), or set them as `SpecsBDD__*` environment variables.

```json
{
  "SpecsBDD": {
    "ReportingLevel": "Feature",
    "ShowSourceLocations": true,
    "ColorOutput": false
  }
}
```

| Setting | Environment variable | Default | Description |
|---|---|---|---|
| `SpecsBDD:ReportingLevel` | `SpecsBDD__ReportingLevel` | unset (→ `Test`) | Fallback reporting level (`Test` or `Feature`) when no attribute sets one |
| `SpecsBDD:ShowSourceLocations` | `SpecsBDD__ShowSourceLocations` | `false` | Adds `at <file>:line <n>` under each spec in grouped reports |
| `SpecsBDD:ColorOutput` | `SpecsBDD__ColorOutput` | `true` | Set to `false` for plain markers when your log shows escape codes |

Full list: [Runner Settings on MTP](https://github.com/yozepi/Specs/wiki/Usage-Guide#on-mtp)

## Compatibility

- Package target framework: `netstandard2.1`. Templates target `net10.0`.
- Built on Microsoft.Testing.Platform 2.5.1.
- `dotnet test` in MTP mode needs the .NET 10 SDK and the `global.json` runner setting. `dotnet run` works without it.
- Nullable annotations and XML docs included. Symbols are published as `.snupkg` with SourceLink.

## Learn More

- [Wiki home](https://github.com/yozepi/Specs/wiki)
- [Usage Guide](https://github.com/yozepi/Specs/wiki/Usage-Guide)
- [Troubleshooting MTP](https://github.com/yozepi/Specs/wiki/Troubleshooting#microsofttestingplatform)
- [Release notes](https://github.com/yozepi/Specs/releases)

## License

MIT — see [LICENSE](https://github.com/yozepi/Specs/blob/main/LICENSE).
