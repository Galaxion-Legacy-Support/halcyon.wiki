# Configuration

Once Halcyon is built, three things need setting up before it runs: the database tables, `Halcyon.ini`, and each region's own settings.

## 1. Create the database tables

From Halcyon's `bin` folder:

```
hc-database.exe --init --type core -h <database host> -u <database user> -p <password>
```

On Linux today this runs under Mono (`mono hc-database.exe …`); after the .NET 10 step it will run directly.

> **Windows:** if you downloaded a release as a zip file, unblock it (right-click, Properties, Unblock) before you extract it. Otherwise Windows blocks every program in `bin` and Halcyon won't start. PowerShell's `Unblock-File` does the same for files already extracted.

## 2. Halcyon.ini

Copy `Halcyon.sample.ini` in `bin` to `Halcyon.ini`, and set at least where MySQL and WHIP are. The sample file explains each setting.

### Voice

Halcyon supports Vivox voice, which needs an account with Vivox, and a FreeSWITCH voice module (MOSES).

### Economy

Halcyon has three ways to run money, set in the `[Economy]` section:

| Mode | How | Use it when |
| --- | --- | --- |
| No economy (the default) | Leave the economy settings out | Your world has no money; everything sells for 0 |
| Prices as permissions | Set `PriceUpload` and `PriceGroupCreate` above 0, and give money only to the people who should upload or make groups | You want only staff or trusted members to upload or create groups |
| Full economy | Set the prices you want, and run a website that handles money and land sales | Your world has a real economy |

The settings involved:

- `LandServer`: the web address the viewer calls to check and complete a land sale. Leave it empty if you don't sell land.
- `PriceUpload`: what an upload costs.
- `PriceGroupCreate`: what creating a group costs.
- `CurrencyAccount`: the id of the account that receives fees. Money has to go somewhere, even upload fees.

## 3. Regions

Each region runs as **its own process with its own folder** for its data and settings. That differs from servers that run many regions in one process.

A tidy layout names each region's folder after its port:

```
C:\MyGrid\
    bin\      grid services and their settings
    9500\     region 1
    9501\     region 2
    ...
```

One `Halcyon.ini` can sit in `C:\MyGrid\` and be shared by every region on that machine. Each region folder then has a small `Region.ini` with only what differs: where to load the region's details from, and its port.

```ini
[Startup]
    ; Load the region's details from files in a folder (the default)...
    region_info_source = "filesystem"
    regionload_regionsdir = "Regions"

    ; ...or from a web address that returns them:
    ; region_info_source = "webserver"
    ; regionload_webserver_url = "https://<your website>/<region page>?Region=<internal address>:9500"

[Network]
    http_listener_port = 9500
```

Loading region details from a website means a region can be moved or replaced from the website alone, without changing files on the server.

Start a region with both files:

```
Halcyon.exe --inimaster=..\Halcyon.ini --inifile=Region.ini
```

See [Command-line Switches](Command-line-Switches) for how the files override each other.

## Keeping regions running

Halcyon tells whoever started it why it stopped, through its exit code:

| Exit code | Meaning |
| --- | --- |
| 0 | The region asked to restart |
| 1 | The region crashed |
| 63 | Restart given at the console |
| 64 | Shutdown given at the console |

So a start-up script can loop: run Halcyon, and start it again unless it exits with 64. On Windows that's a short batch file; on Linux, a systemd unit with `Restart=on-failure` and `RestartPreventExitStatus=64` does the same. *(The systemd form is untested until the .NET 10 step.)*
