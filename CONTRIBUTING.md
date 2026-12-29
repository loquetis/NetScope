# Contributing to NetScope

Thanks for helping improve NetScope. This document explains how to report problems, suggest features, and submit changes.

Please read and follow the [Code of Conduct](CODE_OF_CONDUCT.md).

## Report a bug or suggest a feature

Use [GitHub Issues](https://github.com/loquetis/NetScope/issues):

- **Bug reports:** include the NetScope version, Windows version, steps to reproduce, expected and actual behavior, and any logs or screenshots.
- **Feature requests:** describe the problem you want solved and how you would like NetScope to behave.

Do not open a public issue for a security problem. Follow [SECURITY.md](SECURITY.md) instead.

Scan only networks you own or are authorized to test. Do not include credentials, private keys, or scan results from networks you are not allowed to share.

## Development workflow

1. Fork [loquetis/NetScope](https://github.com/loquetis/NetScope) and clone your fork.
2. Create a branch from `main` for your change.
3. Make the change, then build and test locally.
4. Push the branch to your fork and open a pull request against `main`.
5. Describe the change, link any related issue, and note how you tested it.

## Build, run, and test

Install the [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0). The WinForms app targets `net8.0-windows`. `EnableWindowsTargeting` is set so that project can compile on Linux and is published for `win-x64`.

Run the unit tests (Windows or Linux):

```bash
dotnet test
```

Build the tests and publish the self-contained Windows exe:

```bash
./build.sh
```

On Windows:

```powershell
.\build.ps1
```

Both scripts run `dotnet test` on `NetScope.sln` in Release, then publish `artifacts/publish/NetScope.exe`.

To publish only the exe:

```bash
dotnet publish src/NetScope/NetScope.csproj -c Release -r win-x64 --self-contained true \
  -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true \
  -p:EnableCompressionInSingleFile=true
```

On Windows you can run from source:

```powershell
dotnet run --project src/NetScope/NetScope.csproj
```

Scanning, Remote Desktop, SSH launch, and SMB share listing need Windows. The core library and unit tests do not.

## Coding style

- Match the existing C# in this repository: file-scoped namespaces, nullable reference types, and implicit usings (`Directory.Build.props`).
- Keep scanning, parsing, export, and other non-UI logic in `src/NetScope.Core`. Keep WinForms UI in `src/NetScope`.
- Add or update xUnit tests in `tests/NetScope.Tests` when you change core behavior.
- Keep pull requests focused. Do not mix unrelated refactors with a bug fix or feature.

## Pull requests

Before you open a pull request, confirm that the solution builds and `dotnet test` passes. Fill in the pull request template, including the related issue, the type of change, and the testing you did.
