# Development Workflows

## Local build and test
- Install the .NET 11 SDK specified in `global.json` and the .NET 10 runtime to test both supported targets.
- Restore, build, and pack in one step: `dotnet build src/MX.CodDemoReader.slnx` (multi-targets net10.0 and net11.0 and produces the NuGet package on build).
- Run decoder and generated demo-stream regression tests with `dotnet test src/MX.CodDemoReader.slnx`.

## Versioning and releases
- Versioning is managed by Nerdbank.GitVersioning via `version.json`; semantic versions are derived from commit height and tags.
- Release workflows run in two stages: `release-version-and-tag.yml` generates tags and `release-publish-nuget.yml` publishes the package to NuGet using those tags. NuGet publishing uses OIDC Trusted Publishing with the `NUGET_USER` variable in the `NuGet` environment instead of a stored API key.

## GitHub workflows
- `build-and-test.yml` builds the solution and runs the regression tests.
- `pr-verify.yml` validates pull requests with build/test.
- `codequality.yml` runs static analysis/code-quality checks.
- `copilot-setup-steps.yml` guards changes to workflow files.
- `dependabot-automerge.yml` auto-merges approved Dependabot updates.
- `release-version-and-tag.yml` and `release-publish-nuget.yml` handle version tagging and NuGet publishing.
