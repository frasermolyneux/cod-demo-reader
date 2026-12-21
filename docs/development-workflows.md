# Development Workflows

## Local build and test
- Install the .NET 11 SDK specified in `global.json` and the .NET 10 runtime to test both supported targets.
- Restore, build, and pack in one step: `dotnet build src/MX.CodDemoReader.slnx` (multi-targets net10.0 and net11.0 and produces the NuGet package on build).
- Run decoder and generated demo-stream regression tests with `dotnet test src/MX.CodDemoReader.slnx`.

## Versioning and releases
- Versioning is managed by Nerdbank.GitVersioning via `version.json`; semantic versions are derived from commit height and tags.
- Release workflows run in two stages: `release-version-and-tag.yml` generates tags and `release-publish-nuget.yml` publishes the package to NuGet using those tags. NuGet publishing uses OIDC Trusted Publishing with the `NUGET_USER` variable in the `NuGet` environment instead of a stored API key.
- Changes to `src/**` or `version.json` on main trigger the release workflow.

## Historical .NET 9 consumer notes
- Portal Repository's [API V1](https://github.com/frasermolyneux/portal-repository/blob/1933d8e2ec0dfe3fbcc2b88ff7e3720a09ed9ddd/src/XtremeIdiots.Portal.Repository.Api.V1/XtremeIdiots.Portal.Repository.Api.V1.csproj) and [API V2](https://github.com/frasermolyneux/portal-repository/blob/1933d8e2ec0dfe3fbcc2b88ff7e3720a09ed9ddd/src/XtremeIdiots.Portal.Repository.Api.V2/XtremeIdiots.Portal.Repository.Api.V2.csproj) previously targeted .NET 9 and referenced package version 1.0.50, which contains a .NET 9 asset. A bare `Version="1.0.50"` is a minimum version, not an exact pin. The migration is complete: [PR #1012](https://github.com/frasermolyneux/portal-repository/pull/1012) is merged, the current [API V1](https://github.com/frasermolyneux/portal-repository/blob/bff0e02973f4f54a250d865aec0018bd70e8a8e9/src/XtremeIdiots.Portal.Repository.Api.V1/XtremeIdiots.Portal.Repository.Api.V1.csproj) and [API V2](https://github.com/frasermolyneux/portal-repository/blob/bff0e02973f4f54a250d865aec0018bd70e8a8e9/src/XtremeIdiots.Portal.Repository.Api.V2/XtremeIdiots.Portal.Repository.Api.V2.csproj) target .NET 11, and the stable [v6.0.1 API Client V1 package](https://github.com/frasermolyneux/portal-repository/releases/tag/v6.0.1) contains .NET 10 and .NET 11 assets.
- Versions 1.0.65 and 2.x cannot be restored by .NET 9 applications. For older applications that still need a temporary exact pin, use `Version="[1.0.59]"`; migrate to a supported .NET runtime.

## GitHub workflows
- `build-and-test.yml` builds the solution and runs the regression tests.
- `pr-verify.yml` validates pull requests with build/test.
- `codequality.yml` runs static analysis/code-quality checks.
- `copilot-setup-steps.yml` guards changes to workflow files.
- `dependabot-automerge.yml` auto-merges approved Dependabot updates.
- `release-version-and-tag.yml` and `release-publish-nuget.yml` handle version tagging and NuGet publishing.

Pull request workflows (`pr-verify.yml`, `codequality.yml`, `dependabot-automerge.yml`) run on `opened`, `synchronize`, `reopened` and `ready_for_review`, and skip draft pull requests. They do not run on `labeled` or `unlabeled`, so label and other metadata changes neither start nor cancel builds. Add those event types only for a workflow that makes a genuine label decision.
