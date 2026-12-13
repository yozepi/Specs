# Contributing to Specs

Thanks for your interest in improving Specs! Bug reports, documentation fixes and code
contributions are all welcome.

## Before you start

- **Found a bug?** Search [existing issues](https://github.com/yozepi/Specs/issues) first, then
  open a new one with the package and version, what you expected, what happened, and a minimal
  repro if you can.
- **Planning a feature or a larger change?** Please open an issue to discuss it before writing
  code, so we can agree on the approach first.
- **Found a security problem?** Don't open an issue. Follow [SECURITY.md](SECURITY.md) instead.

Small fixes (typos, obvious bugs) can go straight to a pull request.

## Branches

| Branch | Purpose |
|--------|---------|
| `next` | Default branch. **Open pull requests against `next`.** |
| `main` | Release branch. Releases are tagged from here by the maintainer. |

## Building and testing

You'll need the .NET SDK version pinned in [global.json](../global.json). The repo root has two
solutions, so always name one:

```powershell
dotnet build Specs.sln
dotnet test Specs.sln

# Microsoft.Testing.Platform suites
cd tests/mtp
dotnet test --solution ../../Specs.Mtp.slnx
```

See [Building from Source](https://github.com/yozepi/Specs/wiki/Building-from-Source) and
[Testing](https://github.com/yozepi/Specs/wiki/Testing) for the full guide.

## Pull request guidelines

- Keep each PR focused on one change.
- Add or update specs/tests for any behavior change, and make sure everything passes locally.
- **Don't edit the wiki or `memory-bank/`.** The documentation in [`documents/wiki/`](../documents/wiki)
  and the files in [`memory-bank/`](../memory-bank) are updated automatically from code changes.
  Instead, describe any behavior change clearly in your PR description, so it's picked up
  for the docs.
- Package versions are managed centrally in [Directory.Packages.props](../Directory.Packages.props).
  Don't add `Version=` to a `PackageReference`.
- Write the PR title as a short imperative sentence (e.g. "Report teardown failures instead of
  hiding them"). PRs are squash-merged, so the title becomes the commit message.
- CI must pass before a PR can be merged. Workflows from first-time and outside contributors
  need maintainer approval before they run, so don't worry if checks don't start right away.

## License

By contributing, you agree that your contributions will be licensed under the
[MIT License](../LICENSE) that covers this project.
