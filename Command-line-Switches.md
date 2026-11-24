# Command-line Switches

The region server, `Halcyon.exe`, takes these options. Write them Windows-style (`/key:value` or `-key`) or Unix-style (`--key=value` or `-key value`).

| Switch | Takes | Default | What it does |
| --- | --- | --- | --- |
| `inimaster` | A file path (relative to the program) or a web address | none | The base settings file. Others override it |
| `inidirectory` | A folder path | none | Loads every `.ini` file in the folder |
| `inifile` | A file path or a web address | `Halcyon.ini` (then `Halcyon.xml` if that's missing) | The settings file with the last word |
| `logconfig` | A file path | `Halcyon.exe.config` beside the program | Another log4net logging configuration |
| `background` | `true` or `false` | `false` | `true` turns off the local console |
| `gridmode` | `true` or `false` | | Run in grid mode |
| `physics` | A physics plugin's name | | `basicphysics` or `InWorldz.PhysxPhysics` today |
| `gui` | `true` or `false` | `false` | |
| `console` | `basic`, `rest` or `local` | `basic` without `gui`, `local` with it | Which console to use (below) |
| `save_crashes` | `true` or `false` | `false` | Write a report for each crash into `crash_dir` |
| `crash_dir` | A folder path | `crashes` | Where crash reports go; created if missing |

## Which settings win

`inifile` overrides `inidirectory`, which overrides `inimaster`.

## Consoles

- **local:** the log in colour in the terminal, and you type commands there.
- **basic:** the same log without colour.
- **rest:** the console is reached over a REST interface instead; the terminal still shows the log. See the repository's `doc` folder for how to connect.
