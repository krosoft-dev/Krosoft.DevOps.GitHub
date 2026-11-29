# Krosoft.DevOps.GitHub

Reusable GitHub Actions workflows for npm packages and .NET projects.

## Workflows

### `npm-build.yml`

Installs dependencies and builds the package.

The build step runs the `build` npm script by default. Override `build-script`
to run another one — for instance `storybook:build` to build a Storybook.

### `npm-publish.yml`

Builds, versions and publishes the package to npm. The version is read from the
registry and bumped by one patch — it is never committed back, so `package.json`
stays at its repository value.

### `dotnet-build.yml`

Restores, builds and tests a .NET solution found at the repository root.
Coverage is collected with `coverlet.msbuild` (the test projects must reference
it) and summarized in the job summary; `coverage-threshold` fails the job below
that line coverage. Set `collect-coverage: false` to skip it.
Override `dotnet-version` (default `10.0.x`) or `configuration` (default
`Release`), and set `run-tests: false` to skip the test step.
