# Development

How to build Halcyon from source. These steps are for Halcyon **as it is today** (.NET Framework 4.7.1). They will be replaced when the .NET 10 step of the [Roadmap](Roadmap) is released.

## Windows

1. Install Visual Studio with the .NET desktop development workload. The free Community edition is enough.
2. Clone the repository.
3. Run `runprebuild.bat` in the top folder. It puts the files the build needs into `bin`.
4. Open the solution in Visual Studio and build it.

**If the build complains:**

- About a missing `VersionInfo.cs`: build again. The build creates it.
- About missing libraries the first time: build again; NuGet sometimes needs a second pass. If it fails twice, you probably skipped `runprebuild.bat`.
- Programs that won't start after building from a downloaded zip: unblock them (see [Configuration](Configuration)).

## Linux

Today Halcyon builds on Linux under Mono but isn't reliable there; that is what the .NET 10 step fixes. If you want to try:

1. Install Mono from the Mono project's own packages, not your distribution's older ones.
2. Clone the repository and run `runprebuild.sh`.
3. Build the solution.

## After building

See [Installation](Installation) and [Configuration](Configuration).

## Changing Halcyon

See [Contributing](Contributing): branch, change, test in grid mode, and open a pull request.
