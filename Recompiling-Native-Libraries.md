# Recompiling Native Libraries

Halcyon's `bin` folder carries a few native (non-.NET) libraries so it runs out of the box. Now and then one needs rebuilding. These notes cover SQLite, the one that has needed it.

> Our licence audit (the [Roadmap](Roadmap), step 1) removes bundled libraries that have no licence file, and the .NET 10 step replaces many with packages. This page will shrink as that happens.

## sqlite3.dll on Windows (64-bit)

1. Get SQLite's "amalgamation" source from sqlite.org.
2. Open a Visual Studio developer command prompt **set up for 64-bit** (x64), not 32-bit.
3. In the folder with `sqlite3.c`, compile it as a DLL that **exports its API**: define `SQLITE_API` as `__declspec(dllexport)` and link with `-dll -out:sqlite3.dll`. SQLite's own "How to compile" page covers the details.
4. Check the result:
   - `dumpbin /headers sqlite3.dll` should say **8664 machine (x64)**. `14C machine (x86)` means you built 32-bit.
   - `dumpbin /exports sqlite3.dll` should list many functions. An empty list means the export definition was missed.

## libsqlite3.so on Linux

Use the 64-bit library from your distribution's packages.

## System.Data.SQLite

Build the managed `System.Data.SQLite` assembly **without** its "interop" native part, against the standard SQLite library, so the one assembly works on every system:

1. Download the System.Data.SQLite source from its project site.
2. Build only its `System.Data.SQLite` project, in Release, with the options that turn the interop library off and use standard SQLite (`UseInteropDll=false`, `UseSqliteStandard=true`).
3. Copy the resulting DLL into Halcyon's `bin`.

After the .NET 10 step this will come from NuGet instead.
