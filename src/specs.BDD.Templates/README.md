# specs.BDD.Templates - Jest-style describe/it testing for .NET

[![NuGet](https://img.shields.io/nuget/v/specs.BDD.Templates.svg)](https://www.nuget.org/packages/specs.BDD.Templates)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/yozepi/Specs/blob/main/LICENSE)
[![Release](https://img.shields.io/github/actions/workflow/status/yozepi/Specs/release.yml?label=release)](https://github.com/yozepi/Specs/actions/workflows/release.yml)

`dotnet new` templates for [Specs.BDD](https://github.com/yozepi/Specs), an RSpec and Jest style BDD testing framework for .NET.

| Isn't this just better | than this? |
|---|---|
| ![Specs.BDD example](https://raw.githubusercontent.com/yozepi/Specs/main/documents/images/VS-Test-specs-bdd.png) | ![NUnit example](https://raw.githubusercontent.com/yozepi/Specs/main/documents/images/VS-Test-NUnit.png) |

Write `describe` / `context` / `it` specs in C# or VB. In Visual Studio and VS Code, the generated project's specs nest under namespace › class › `[Feature]`, and each test's name is its full `Feature → context → spec` path. Both templates run with `dotnet test`, and `specs-mtp` projects also run with `dotnet run`.

## Which package do I need?

| Package | Use it when |
|---|---|
| [`specs.BDD.Templates`](https://www.nuget.org/packages/specs.BDD.Templates)&nbsp;(this&nbsp;one) | You want a fully configured, ready-to-run Specs.BDD project without manual setup. Run `dotnet new specs-mtp` or `dotnet new specs-vstest`, or select a Specs template in Visual Studio's **Add New Project** dialog. Each template includes the corresponding runner package and test project configuration |
| [`specs.BDD.MTP`](https://www.nuget.org/packages/specs.BDD.MTP) | You're setting up a project manually instead of using a template, and want to use the [Microsoft.Testing.Platform](https://learn.microsoft.com/dotnet/core/testing/microsoft-testing-platform-intro) (MTP) |
| [`specs.BDD.VSTest`](https://www.nuget.org/packages/specs.BDD.VSTest) | You're setting up a project manually instead of using a template, and want to use the classic VSTest setup |
| [`specs.core`](https://www.nuget.org/packages/specs.core) | You're building your own runner or host and want the same lifecycle semantics as the built-in runners |

The `specs-mtp` and `specs-vstest` templates already reference the corresponding runner package; you don't need to add it separately.

Your specs behave the same on both hosts, so switching later only means swapping the package.

More: [Pick a Test Host](https://github.com/yozepi/Specs/wiki/Usage-Guide#pick-a-test-host)

## Which template do I need?

| Template | Runner package | Use it when |
|---|---|---|
| `specs-vstest` | `specs.BDD.VSTest` | You want the classic `dotnet test` / Test Explorer setup |
| `specs-mtp` | `specs.BDD.MTP` | You want filtering by tree path, a console tree report, or a test project you can `dotnet run` |

Both come in C# (default) and VB. Your specs behave the same on both hosts, so switching later only means swapping the package.

More: [Pick a Test Host](https://github.com/yozepi/Specs/wiki/Usage-Guide#pick-a-test-host)

## Installation (one time action)

```shell
dotnet new install specs.BDD.Templates
```

To update or remove the templates later:

```shell
dotnet new update
dotnet new uninstall specs.BDD.Templates
```

## Quick Start

```shell
dotnet new specs-vstest -n MyApp.Specs              # VSTest, C#
dotnet new specs-vstest -n MyApp.Specs -lang VB     # VSTest, VB
dotnet new specs-mtp -n MyApp.Specs                 # MTP, C#
dotnet new specs-mtp -n MyApp.Specs -lang VB        # MTP, VB
```

Then run it:

```shell
cd MyApp.Specs
dotnet test        # specs-vstest
dotnet run         # specs-mtp
```
Or run directly in Visual Studio or VS Code.

Each project contains a `CalculatorSpecs` class to start from:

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


Learn more: [Quick Launch](https://github.com/yozepi/Specs/wiki/Usage-Guide#quick-launch)

### Template options

| Option | Default | Description |
|---|---|---|
| `-n`, `--name` | Current folder name | Project name, also used as the root namespace |
| `-lang`, `--language` | `C#` | `C#` or `VB` |
| `--specsVersion` | The version of this template package | Version of the `specs.BDD.VSTest` / `specs.BDD.MTP` package the project references |

Templates and runner packages from the same release always match. To pin a different runner version, pass `--specsVersion`:

```shell
dotnet new specs-vstest -n MyApp.Specs --specsVersion 1.2.3
```

Run `dotnet new specs-vstest --help` or `dotnet new specs-mtp --help` for the full list.

## Usage

### Running an MTP project with `dotnet test`

The `specs-mtp` project is a test application, so `dotnet run` always works. To use `dotnet test` on the .NET 10 SDK, add this to the `global.json` that covers your project:

```json
{
  "test": {
    "runner": "Microsoft.Testing.Platform"
  }
}
```

More: [Microsoft.Testing.Platform troubleshooting](https://github.com/yozepi/Specs/wiki/Troubleshooting#microsofttestingplatform)

## Configuration

Both templates read the same three settings. Where you put them depends on the template.

| Setting | Default | Description |
|---|---|---|
| `ReportingLevel` | unset (→ `Test`) | Fallback reporting level (`Test` or `Feature`) when no attribute sets one |
| `ShowSourceLocations` | `false` | Adds `at <file>:line <n>` under each spec in grouped reports |
| `ColorOutput` | `true` | Set to `false` for plain markers when your log shows escape codes |

### `specs-mtp`

Put settings in a `[appname].testconfig.json` next to your test app (e.g. `MyApp.Specs.testconfig.json`), or set them as `SpecsBDD__*` environment variables (e.g. `SpecsBDD__ColorOutput=false`).

```json
{
  "SpecsBDD": {
    "ReportingLevel": "Feature",
    "ShowSourceLocations": true,
    "ColorOutput": false
  }
}
```

More: [Runner Settings on MTP](https://github.com/yozepi/Specs/wiki/Usage-Guide#on-mtp)

### `specs-vstest`

Put settings in a `SpecsBDD` element in a `.runsettings` file:

```xml
<RunSettings>
  <SpecsBDD>
    <ReportingLevel>Feature</ReportingLevel>
    <ShowSourceLocations>true</ShowSourceLocations>
    <ColorOutput>false</ColorOutput>
  </SpecsBDD>
</RunSettings>
```

```shell
dotnet test --settings specs.runsettings
```

More: [Runner Settings on VSTest](https://github.com/yozepi/Specs/wiki/Usage-Guide#on-vstest)

## Compatibility

- Generated projects target `net10.0`.
- Requires the .NET 10 SDK.
- Generated projects reference `NFluent` for assertions; swap in any assertion library you like.

## Learn More

- [Usage Guide](https://github.com/yozepi/Specs/wiki/Usage-Guide)
- [Writing Specs](https://github.com/yozepi/Specs/wiki/Usage-Guide#writing-specs)
- [Running and Filtering](https://github.com/yozepi/Specs/wiki/Usage-Guide#running-and-filtering)
- [Troubleshooting](https://github.com/yozepi/Specs/wiki/Troubleshooting)
- [Release notes](https://github.com/yozepi/Specs/releases)

## License

MIT — see [LICENSE](https://github.com/yozepi/Specs/blob/main/LICENSE).
