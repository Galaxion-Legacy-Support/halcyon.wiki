# What Each Part Does

Halcyon is more than one program. The source holds the region server, three grid services and the plugins the region server loads; a few more programs live in their own repositories. This page says what each part is for. To set the services up, see [Installation](Installation).

## How the parts connect

- A **viewer** talks to three parts only: the **user server** to sign in, the **region server** for the world itself (over UDP and HTTP capabilities, "CAPS"), and **Aperture** for textures and meshes.
- The **region server** asks the **grid**, **user** and **messaging** services about regions, people and messages, keeps its regions in **MySQL**, and reads and writes assets through **WHIP**.
- **Aperture** reads the textures and meshes it sends from **WHIP**.
- Voice, web pages (map, profiles, land, currency) and cloud asset storage are optional extras a grid can add.

## Programs in this repository

| Part | What it does | Where in the source |
| --- | --- | --- |
| Region server (`Halcyon.exe`) | Runs one or more regions: land, objects, avatars, chat, groups and the world map | `InWorldz/Halcyon`, with most of its code in `OpenSim/Region` |
| User server | Signs people in, holds their accounts and sessions | `OpenSim/Grid/UserServer` |
| Grid server | Knows every region, where it runs and where it sits on the map | `OpenSim/Grid/GridServer` |
| Messaging server | Carries instant messages and online status between regions | `OpenSim/Grid/MessagingServer` |
| Test suite | Signs in crowds of test bots, for load testing | `OpenSim/TestSuite` |

## Inside the region server

The region server loads these as plugins. Which ones it uses is set in `Halcyon.ini` (see [Configuration](Configuration)).

| Part | What it does | Where in the source |
| --- | --- | --- |
| Phlox | Runs LSL scripts. They are compiled to Phlox's own bytecode, and their state is kept across restarts. The compiler and virtual machine come from the separate `phlox` repository. | `InWorldz/InWorldz.Phlox.Engine` |
| PhysX physics | Physics through NVIDIA PhysX 3: collisions, vehicles, avatars walking and riding on objects | `InWorldz/InWorldz.PhysxPhysics` |
| Basic physics and meshing | A simple fallback physics engine, and the code that turns prim and sculpt shapes into meshes | `OpenSim/Region/Physics` |
| Thoosa | Packs objects into a compact binary form. It is used to store regions and inventory, to move objects between regions, and in OAR backups. | `InWorldz/InWorldz.Region.Data.Thoosa` |
| Stratus | The asset client. It decides whether each asset is read from and written to WHIP, Rackspace Cloud Files or both, and keeps a local cache. | `InWorldz/InWorldz.Data.Assets.Stratus` |
| Inventory store | Keeps people's inventory in MySQL. It replaced InWorldz's earlier Cassandra store; notes on the move are in its `docs` folder. | `Halcyon/Halcyon.Data.Inventory.MySQL` |
| Remote admin | Commands grid operators send over XML-RPC, after signing in with a password or a token: console commands; restarting, shutting down, backing up and restoring a region; loading and saving OARs; region alerts; parcel flags | `InWorldz/InWorldz.RemoteAdmin` |
| Application plugins | A web address for sending commands to avatars, a bad-word filter for chat and IMs, a chat log written to a file, and guest sign-ins with fewer rights | `InWorldz/InWorldz.ApplicationPlugins` |
| Vivox voice | Voice chat through Vivox's service, which needs an account from Vivox *(untested)* | `InWorldz/InWorldz.VivoxVoice` |
| FreeSWITCH voice | Voice chat through a FreeSWITCH server the grid runs itself *(untested)* | `MOSES/FreeswitchVoice` |
| Profiles | Avatar profiles kept in a web database | `OpenSimProfile/Modules` |
| Arbiter | The compact object format (FlatBuffers) for InWorldz's unfinished browser viewer. Nothing uses it today; see [Historical Design Notes](Historical-Design-Notes). | `InWorldz/InWorldz.Arbiter` |

## Separate programs

These live in HalcyonGrid's repositories, all under the Apache 2.0 licence. Earlier copies of Halcyon carried ready-built copies of some of them in `bin` and `lib`; this copy no longer does, so get them from their own repositories.

| Part | What it does | Repository |
| --- | --- | --- |
| Aperture | A small web server, written in C++, that sends textures and meshes to viewers. It shares a token with the region server (`aperture_server_caps_token` in `Halcyon.ini`). | [aperture](https://github.com/HalcyonGrid/aperture) |
| WHIP | The asset server, written in C++. It stores every asset, can keep replicas on other servers, and grows by adding servers. | [whip-server](https://github.com/HalcyonGrid/whip-server) |
| WHIP client | The library the region server uses to talk to WHIP | [whip-dotnet-client](https://github.com/HalcyonGrid/whip-dotnet-client) |
| Phlox | The LSL compiler and virtual machine | [phlox](https://github.com/HalcyonGrid/phlox) |
| `hc-database` | Creates the core and region database tables | [halcyon-setuptools](https://github.com/HalcyonGrid/halcyon-setuptools) |
| `hc-import` | Converts OpenSimulator objects into Halcyon's form, to bring content across | [halcyon-import-export](https://github.com/HalcyonGrid/halcyon-import-export) |

The web pages a grid offers (map tiles, profile pages, and the land and currency scripts `Halcyon.ini` points to) are not in any of these repositories. Each grid sets up its own.
