# CLI commands

```text
cure <command> [options]
```

| Command | What it does |
|---|---|
| `cure new [api\|worker\|console] [name]` | Create a new project that builds straight away. At a terminal, a kind or name you leave out is asked for. `--no-autoimport` creates it with AutoImport off. `--web svelte` or `--web react` adds a [front end](/reference/web) to an api |
| `cure generate <kind> <name>` | Create the files of a feature in their place: `model`, `service`, `endpoint`, `worker`, `command`, or `feature` for all that fits. Short: `cure g`. Never changes an existing file. See [Creating a feature](/tutorial/generate). `--dry-run` writes nothing |
| `cure upgrade` | Give an older project the `cure/` folder of this version; the old one is kept. See [`cure upgrade`](#cure-upgrade) |
| `cure add [name\|package-id][@version]` | Add a NuGet package. A short name (`Sqlite`) comes from the list that ships with this `cure` version and is printed with its package id; a name with a dot is used as written; a short name not on the list is refused, not sent to NuGet. Packages that belong to a .NET version (ASP.NET Core, Entity Framework) are added in the newest version for the .NET of your project. When the package brings along another one with a known security hole, and a newer version with the same major number exists, that version is added to your project too; `cure` prints what it adds. `--id` takes a name as an exact package id. At a terminal, `cure add` without a name shows the short names to pick from |
| `cure list` | Show the packages in this project, read from the project file. `--all` shows every short name this `cure` version knows, marked `[x]` when the project already has the package |
| `cure map [name]` | Show what the program is made of and who uses what. See [`cure map`](#cure-map) |
| `cure dev` | Run the application (`dotnet run`). See [`cure dev`](#cure-dev) for the keys |
| `cure build` | Build the project (`dotnet build`) |
| `cure test` | Run the tests (`dotnet test`) |
| `cure publish --target <rid>` | Native-first publish with a manifest and a size report |
| `cure smoke --publish-dir <dir>` | Smoke-test a publish output in the target environment |
| `cure doctor` | Check the SDK, the native toolchain, and the environment |
| `cure diagnostics` | Build with the strict profile and summarise the findings |
| `cure benchmark` | Run the benchmark project |
| `cure help [command]` | The list of commands, or the help of one command. The same as `--help` |

Five more commands exist for other programs to call, not for you. The build uses `cure autoimport resolve`,
`cure json resolve`, `cure api resolve`, and `cure wire resolve`; the VS Code extension uses `cure editor`. They are left out of `cure help`; each
still answers `--help`.

A command that does not exist is never guessed. When it is close to a real one, or is the word another
tool uses, the message names the real one: `cure biuld` and `cure run` point at `cure build` and
`cure dev`.

## Global options

| Option | Meaning |
|---|---|
| `--help`, `-h` | Help. Also per command: `cure publish --help` |
| `--verbose`, `-v` | Show the SDK commands being run |
| `--version` | Version |
| `--no-input` | Never ask a question. This is already the case when input or output is not a terminal, or when `CI` is set |

## Questions

`cure` asks a question only when a person is at a terminal, and only for something a command needs and
did not get: the kind and name in `cure new`, the package in `cure add`. You answer with a number or
the name, then Enter. Every question has an argument that answers it, so a script never needs one. In a
script, a pipe, or CI, `cure` does not ask: it stops with exit code 2 and says what is missing.

## `cure dev`

```text
cure dev [--project <csproj>] [--plain] [dotnet run options] [-- application arguments]
```

At a terminal, for an API project, `cure dev` repeats the address the application listens on and reads
three keys while it runs:

| Key | What it does |
|---|---|
| `r` | Stop the application and run it again. It is rebuilt, so this is how you pick up a code change |
| `o` | Open the address in the browser |
| `q` | Quit |

When the application stops with an error, for example a compile error, `cure dev` stays: fix the code
and press `r`, or press `q` to leave with the application's exit code. Nothing restarts by itself when a
file changes.

When the project has a [front end](/reference/web) in `web/`, `cure dev` also runs its dev server
(`npm run dev`), after installing the packages on the first run. Its lines are marked `[web]`, its
address is shown as the one to open, and `o` opens that address. `r` restarts both and `q` stops both.
Without Node.js the application still runs and the message says that only the front end is missing.

`--plain` runs without the keys. That is also what happens without a terminal and for worker and
console projects, which may read the keyboard themselves.

Options that `cure` does not know on `build`, `test`, and `dev` are passed on to `dotnet`, for example
`cure build --no-incremental` or `cure build -p:CureQualityProfile=strict`.

::: tip Quotes around `-p:`
`-p:Name=value` needs no quotes in PowerShell, cmd, or bash. When the value has spaces, use double
quotes: `"-p:Name=two words"`. Single quotes do not work in cmd: it passes them on as ordinary characters.
:::

## `cure map`

Prints the endpoints, workers, services, and models of a project, and how they are connected. It reads the
code; it does not run the program. Build the project once first.

```text
Endpoints (2)
  GET / -> Greeting  Program.cs:3
  GET /todo -> IEnumerable<Todo>  Todo/TodoEndpoints.cs:8
      TodoService (scoped)

Services (1)
  TodoService (scoped)  Todo/TodoService.cs:4
      used by GET /todo
```

`cure map TodoService` shows only the parts with that text in their name. `--json` prints everything for
another program. What Cure cannot read, such as a registration inside a package, is listed as a note instead
of being left out. The [VS Code extension](/start/vscode#the-architecture-panel) shows the same map as a panel
and a drawing.

## Language

Messages are English by default. Set the environment variable `CURE_LANG` to `id` for Indonesian.

::: code-group

```powershell [PowerShell]
$env:CURE_LANG = "id"
```

```bash [bash]
export CURE_LANG=id
```

:::

Only what is printed to the terminal changes. The publish manifest, analyzer messages, and generated
files are always English.

## `cure publish`

Five separate axes. An explicit option wins over `--profile`.

| Axis | Option | Values | Default |
|---|---|---|---|
| Deployment mode | `--mode` | `native`, `self-contained`, `framework-dependent` | `native` |
| Quality | `--quality` | `dev`, `production`, `strict` | `production` |
| Optimization | `--opt` | `size`, `balanced`, `speed` | `size` |
| Processor | `--cpu` | `baseline`, `v3`, `native` | `baseline` |
| Packaging | `--package` | `dir`, `single-file`, `container` | `dir`; `single-file` for self-contained |

`--profile <name>` is a bundle: `lean-production`, `lean-native`, `lean-self-contained`,
`lean-framework-dependent`, `lean-dev`, `lean-strict`.

| Option | Meaning |
|---|---|
| `--target <rid>` | **Required.** For example `win-x64`, `linux-x64`, `linux-arm64`, `linux-musl-x64` |
| `--allow-fallback self-contained` | Allow dropping to self-contained when NativeAOT is not possible. Without it the publish fails |
| `--cross` | NativeAOT for another OS. Experimental: only `linux-x64` from a Windows x64 host. Downloads the zig link toolchain from NuGet; the project file is not changed |
| `--glibc <version>` | The glibc on the server, such as `2.36`. A program that needs a newer one is refused with exit code 4. In the project file: `<CureGlibc>2.36</CureGlibc>` |
| `--ready-to-run` | Startup optimization for the CoreCLR modes. Not for NativeAOT |
| `--no-trim` | Self-contained: keep all of .NET, for libraries that trimming breaks. Trimming is on by default |
| `--no-compress` | Self-contained: do not compress the single file |
| `--invariant-globalization` | Drop the ICU data. Changes culture and sorting behaviour |
| `--build-image` | Build the container image with Docker and measure its size |
| `--save-baseline` | Save this build's size as the comparison point |
| `--project <csproj>` | Default: the only `.csproj` in the working folder |
| `--output <dir>` | Default: `artifacts/publish/<rid>/<mode>` |

NativeAOT cannot cross operating systems: a `linux-*` target has to be built on Linux and a `win-*`
target on Windows. `self-contained` can be published for another OS.

Small is the default. The sample API, without debug symbols:

| | Windows x64 | Linux x64 |
|---|---:|---:|
| NativeAOT, the default | 10.7 MB | 12.3 MB |
| NativeAOT, `--opt balanced` | 12.6 MB | 12.6 MB |
| Self-contained, the default | 13.2 MB | 14.8 MB |

Two API requests were timed with `size` and with `balanced` (`benchmarks/size-vs-balanced`): the medians differed by
3% or less, in both directions.
Code that calls many small functions does get slower with `size`: see [Fast code](/tutorial/fast-code#the-build-options).
On Windows, `size` used about 3 MB more memory (30 instead of 27 MB): packed data is unpacked at start.

### `--cpu`

For NativeAOT only. In the other modes the JIT compiles for the processor it runs on, and the option is ignored
with a warning.

| Value | The program runs on |
|---|---|
| `baseline` | every processor .NET supports |
| `v3` | x64 processors with AVX2, BMI and FMA: Intel since 2013, AMD since 2015. x64 targets only |
| `native` | processors that support everything this machine's does. Only for a target with the same architecture as this machine |

On a processor that lacks what was asked for, the program stops at startup. That includes a virtual machine that
hides these features. The manifest records the choice in `instructionSet` and the requirement in
`abiAssumptions`. Without `--cpu`, `IlcInstructionSet` in the project file still counts.

What it gains depends on the code: `Vector<T>` becomes twice as wide, ordinary loops stay as they were. See
[Fast code](/tutorial/fast-code).

## `cure smoke`

```text
cure smoke --publish-dir <dir> [--timeout <seconds>] [-- application arguments]
```

Runs the published executable with the `--smoke` argument and records the result in the manifest. The
environments tried, in order: Docker, WSL (with QEMU when the architecture differs), then the host with
the .NET variables removed.

| Status | Meaning | Exit code |
|---|---|---|
| `passed-clean` | It ran, and the environment is proven to have no .NET | 0 |
| `passed-unclean` | It ran, but the environment has .NET | 0 |
| `not-applicable` | `framework-dependent` needs a runtime by design | 0 |
| `failed` | The application exited with a non-zero code | 7 |
| `not-run` | No suitable environment | 7 |

Your application has to handle `--smoke`: start, prove it is ready, print something, exit 0. The
templates already do: in an API project `CureApp.Build` handles it (it calls `/health/live` and exits
1 when that fails). In a worker project it passes once every hosted service has started.

## `cure upgrade`

A project carries its own copy of Cure's files in `cure/`. After you install a newer `cure`, this command
brings that folder up to date:

```powershell
cure upgrade
```

```text
updated  cure/Cure.App.targets
updated  cure/CureApp.cs
added    cure/CureWire.cs
...
This project has no record of what Cure wrote, so an edit of yours in cure/ cannot be recognised. The backup has it.
The old folder is in artifacts/cure-backup-20261223-114420. To go back, put it in the place of cure/.
Done. Now run 'cure build': newer checks may find something an older cure did not.
```

- **Your code stays as it is.** `Program.cs`, `cure.json`, `web/`, and your own files are never changed.
- **The old folder is kept** in `artifacts/cure-backup-<time>/`. Delete it when you no longer need it.
- **The project file** only gains import lines it does not have yet. They are shown first, and added after
  you answer `y`. Without a terminal, `--yes` adds them; otherwise the file is left alone and you are told.
- **Your edits in `cure/`** are recognised and named from this version on, because `cure/cure.lock.json`
  records what Cure wrote. In a project without that file they cannot be recognised, only backed up.
- **Unused code** is refused by `cure publish` from this version on, so an older project may need a clean-up.
  See [Unused code](/reference/diagnostics#unused-code).
- **JSON in an API project**: `cure dev` now follows the rules of the native program, and a class or an anonymous
  object inside `Results.Ok(...)` stops the build. See [CURE3002](/reference/diagnostics#cure3002-endpoint-type-not-in-the-json-context).
- `--dry-run` shows what would change and writes nothing. A second run on an up-to-date project writes nothing.
- A folder written by a newer `cure`, or a `cure/` that is a link to another place, is refused.

A program that builds its own host, without `CureApp.Build(args)`, keeps working. The marks `[Service]`,
`[Worker]`, and `[Endpoints]` need `CureApp.Build`, and the command says so.

`cure upgrade` does not update NuGet or npm packages, or the `cure` tool itself.

## Packages with a known security hole

A published program carries its packages with it, and a native one its runtime as well. Updating the server
does not repair them. So `cure publish` asks NuGet about every package, direct and indirect, and stops with
exit code 8 when one has a published advisory, whatever its severity. `NuGetAudit` in the project file does
not switch this off.

To accept one on purpose, name the advisory in the project file:

```xml
<ItemGroup>
  <NuGetAuditSuppress Include="https://github.com/advisories/GHSA-5crp-9r3c-p9vr" />
</ItemGroup>
```

The manifest lists it under `packageAudit.accepted`, and so does a `NU190x` code in `NoWarn`.

Without a connection the publish goes on with a warning, and the manifest says `not-checked`. Two limits: a
package source that has no list of advisories stays silent, and the program is only as safe as the list was on
the day of the publish.

## Exit codes

| Code | Meaning |
|---|---|
| 0 | success |
| 1 | general failure |
| 2 | wrong usage |
| 3 | not compatible with NativeAOT; no new artifact |
| 4 | target not supported from this host, or the server's glibc is older than the program needs |
| 5 | native toolchain missing |
| 6 | build failed |
| 7 | smoke failed or could not be run |
| 8 | a package has a known security hole; no new artifact |

These codes are stable and safe to use in CI scripts.

`cure build`, `cure test`, and `cure dev` are the exception: they pass on the exit code of the SDK or of
your application. A failed `cure build` exits with 1, the code `dotnet build` returns, not 6.
