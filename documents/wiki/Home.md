# Specs.BDD - Jest-style describe/it testing for .NET

<!--
  PUBLISHING: .github/workflows/wiki.yml syncs documents/wiki/ to the GitHub Wiki on every push to main
  that touches this folder (or on manual dispatch). One-time setup: enable the Wiki tab and create any
  first page so the wiki repository exists.
-->

[![NuGet specs.BDD.Templates](https://img.shields.io/nuget/v/specs.BDD.Templates.svg?label=specs.BDD.Templates)](https://www.nuget.org/packages/specs.BDD.Templates)
[![NuGet specs.BDD.VSTest](https://img.shields.io/nuget/v/specs.BDD.VSTest.svg?label=specs.BDD.VSTest)](https://www.nuget.org/packages/specs.BDD.VSTest)
[![NuGet specs.BDD.MTP](https://img.shields.io/nuget/v/specs.BDD.MTP.svg?label=specs.BDD.MTP)](https://www.nuget.org/packages/specs.BDD.MTP)
[![NuGet specs.core](https://img.shields.io/nuget/v/specs.core.svg?label=specs.core)](https://www.nuget.org/packages/specs.core)

[![Release](https://img.shields.io/github/actions/workflow/status/yozepi/Specs/release.yml?label=release)](https://github.com/yozepi/Specs/actions/workflows/release.yml)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/yozepi/Specs/blob/main/LICENSE)

## An RSpec and Jest style BDD testing framework for .NET.

| Isn't this just better | than this? |
|---|---|
| ![Specs.BDD example](https://raw.githubusercontent.com/yozepi/Specs/main/documents/images/VS-Test-specs-bdd.png) | ![NUnit example](https://raw.githubusercontent.com/yozepi/Specs/main/documents/images/VS-Test-NUnit.png) |

Write `describe` / `context` / `it` specs in C# or VB. In Visual Studio and VS Code, specs nest under namespace › class › `[Feature]`, and each test's name is its full `Feature → context → spec` path. They also run with `dotnet test`. Projects on Microsoft.Testing.Platform (`specs.BDD.MTP`) also run with `dotnet run`.

## What Is This?

Ever written an RSpec or Jest test and wished .NET felt like that? That's Specs.

You know how it goes with flat test methods. Ten tests share most of their setup, differ in one tiny detail, and you end up with either a pile of copy-paste or a helper method nobody can follow. Specs lets you write tests as a tree instead. You nest `Describe` and `Context` blocks, set things up once at the right level, and every `It` underneath picks that setup up automatically. Your tests end up reading like a description of how the code behaves, because that's literally what they are.

If you've used any of these, you already get the idea:

| If you know… | Then Specs is… |
|--------------|----------------|
| **RSpec** (Ruby), **Jasmine / Jest / Mocha** (JavaScript) | That same `describe` → `context` → `it` style, in C# and VB |
| **NSpec** | Its closest .NET relative. Same grammar, plus Test Explorer integration in Visual Studio and VS Code, support for both of .NET's test hosts, and first-class async |
| **xUnit / NUnit / MSTest** | A different shape. Instead of flat `[Test]` methods with one setup/teardown, you get nested contexts and five lifecycle hooks |
| **SpecFlow / Reqnroll** | No step-definition glue. Your specs are plain code you can refactor like any other code |

Here's a taste:

<details open>
  <summary><b>C# Example</b></summary>

```csharp
using NFluent;
using specs.BDD;
using specs.BDD.Attributes;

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

What else comes in the box:

- **Pick your host.** Add `specs.BDD.VSTest` for the classic `dotnet test` / Test Explorer setup, or `specs.BDD.MTP` for Microsoft.Testing.Platform. Your specs behave the same either way.
- **Async everywhere.** Every hook and spec takes an `async` lambda.
- **Pending specs.** `TODO`, `xIt`, and `xContext` keep unfinished work visible as Skipped, so you don't have to comment it out.
- **Exception specs without the boilerplate.** `It["throws"] = ShouldThrow<DivideByZeroException>();`
- **One-command start.** `dotnet new specs-vstest` (or `specs-mtp`, add `-lang VB` for VB) gives you a project that's already green.

Oh, and Specs is tested with Specs. Its own unit tests are Specs suites.

Ready to try it? Jump to the [Quick Launch](Usage-Guide#quick-launch) in the Usage Guide.

## Using Specs

- [Usage Guide](Usage-Guide): quick launch, installation, writing specs, running and filtering, settings, cheat sheet
- [Troubleshooting](Troubleshooting): specs not discovered, MTP not used, Test Explorer differences

## Contributing

Want to dig into how Specs works, or help make it better? Pull requests are welcome, and these pages will get you up to speed:

- [Building from Source](Building-from-Source): clone, build, and test the repo
- [Architecture](Architecture): C4 context, container, and component views
- [Design Patterns](Design-Patterns): the patterns behind the core and runners
- [Testing](Testing): how the framework's own test suites are organized and run
- [Deployment](Deployment): packaging, versioning, CI, and NuGet releases
- [Decision Log](Decision-Log): architectural decisions and rationale
- [Contributing Guide](https://github.com/yozepi/Specs/blob/main/.github/CONTRIBUTING.md): how to propose changes, coding conventions, and the pull request checklist
- [Security Policy](https://github.com/yozepi/Specs/blob/main/.github/SECURITY.md): supported versions and how to report a vulnerability privately
