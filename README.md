# nuget-fetched-from-test-fixtures

Acceptance / regression fixtures for the NuGet `FetchedFrom` extractor in
[apiiro/lim](https://github.com/apiiro/lim) (LIM-40673).

The extractor parses lines from `dotnet restore --verbosity normal` output of
the form:

```
Installed <PackageId> <Version> from <SourceUrl> to <Path> with content hash <hash>.
```

If NuGet ever changes that format, our regex silently stops matching and every
NuGet dependency in production gets classified as `Unknown`. These fixtures +
their CI job exist to catch that drift the moment a new `dotnet` SDK ships.

## Cases

| Directory              | Feed shape                                            | Expected classification              |
|------------------------|-------------------------------------------------------|--------------------------------------|
| `public-registry/`     | Only `api.nuget.org` in `nuget.config`                | `PublicRegistry`                     |
| `project-reference/`   | Solution with one project referencing another         | ProjectReference → `Local` downstream (no `Installed` line — restore-flow scope) |
| `multi-target/`        | Multi-target (`net8.0` + `net6.0`)                    | `PublicRegistry` on both TFMs        |

## CI

The workflow lives at [`docs/verify-installed-line-format.yml`](docs/verify-installed-line-format.yml) —
move it to `.github/workflows/` to enable it (my initial push didn't have the
`workflow` OAuth scope). It runs `dotnet restore --packages ./_pkgs --verbosity
normal` in each fixture and asserts that:

1. The regex from `NuGetRestoreOutputParser` in lim still matches — same shape,
   same named capture groups (`name`, `version`, `url`).
2. Known-good packages produce `Installed` lines pointing at
   `https://api.nuget.org/v3/index.json`.
3. A second restore against the same `_pkgs` folder emits zero `Installed`
   lines — the warm-cache scenario lim's retry-loop accumulator handles.

## Running locally

```bash
cd public-registry
rm -rf ./_pkgs ./obj ./bin
dotnet restore --packages ./_pkgs --verbosity normal | grep -E 'Installed .+ from '
```

Expected output (abridged):

```
Installed Newtonsoft.Json 13.0.3 from https://api.nuget.org/v3/index.json to ./_pkgs/newtonsoft.json/13.0.3 with content hash ...
Installed Serilog 3.1.1 from https://api.nuget.org/v3/index.json to ./_pkgs/serilog/3.1.1 with content hash ...
```
