# Installation

A Halcyon grid is a handful of services that work together. Plan which machine runs what before you install anything.

## Standalone or grid

- **Standalone:** one region server works on its own. Good for trying Halcyon or for development.
- **Grid mode:** region servers rely on separate user, grid and messaging services. This is how a real world runs. The two modes behave slightly differently, so **test changes in grid mode.**

## The parts of a grid

| Service | What it does |
| --- | --- |
| Region server (`Halcyon.exe`) | Runs one region: its objects, scripts, physics and the people in it |
| User server | Signs people in and holds their accounts |
| Grid server | Knows every region and where it runs, so regions can find each other |
| Messaging server | Carries instant messages, group messages and other traffic that leaves a region |
| Aperture | Serves textures and meshes to viewers over HTTP. One per machine that runs regions |
| WHIP | Stores assets (textures, sounds, scripts, objects). Assets never change once stored |
| MySQL | Stores everything else: accounts, inventory folders and links, regions, parcels, objects |

Inventory is held in MySQL as folders and links; the assets those links point to are in WHIP.

## The database

Halcyon's tables come in two groups:

- **Core** tables are shared by the whole grid.
- **Region (RDB)** tables hold each region's data. On a large grid they can be spread over several database servers; the core tables `RdbHosts` and `RegionRdbMapping` say which region uses which server.

Create the tables with `hc-database` (see [Configuration](Configuration)). The `bin` folder also has `inworldz-core-base.sql` and `inworldz-rdb-base.sql` if you'd rather create them by hand.

## Installing the services

The original setup ran MySQL and WHIP on a Linux machine, often a virtual machine, and the Halcyon services on Windows. That still works.

### MySQL

1. Install MySQL or MariaDB from your system's packages. *(Untested with current MariaDB releases.)*
2. Let it listen on the address your region servers will reach it by (`bind-address` in its configuration), and restart it.
3. Create a database and a user for Halcyon. Give the user rights on that database only, and only from the addresses your servers use, not from anywhere:

   ```sql
   CREATE DATABASE halcyon;
   CREATE USER 'halcyon'@'10.0.2.%' IDENTIFIED BY '<a strong password>';
   GRANT ALL PRIVILEGES ON halcyon.* TO 'halcyon'@'10.0.2.%';
   ```

### WHIP

Today's WHIP server is a C++ program for Linux (HalcyonGrid's release v5.0). Our roadmap replaces it with a C# server built on WHIP-LRU.

1. Install the Boost libraries it needs (`libboost-all-dev` on Debian and Ubuntu).
2. Make a folder for it and its asset store, and a system user to run it, with no login.
3. Unpack the release into that folder, copy `whip.sample.cfg` to `whip.cfg`, and set it up.
4. Run it as a service. On current Linux that means a systemd unit that runs `whip` as its own user and restarts it if it stops. *(Untested; the original instructions used an `init.d` script.)*

### The Halcyon services

Build Halcyon (see [Development](Development)) or take a release, then follow [Configuration](Configuration).

**Start the grid in this order:** WHIP, then the user server, grid server, messaging server and Aperture, then the regions.

## How big a grid

| Size | What you need |
| --- | --- |
| 1–10 regions | One machine can run MySQL, WHIP, the grid services and the regions |
| 11–100 regions | Separate machines (or virtual machines) for the website, MySQL, the grid services and WHIP, plus one region server for about every 10 regions, each with its own Aperture. A grid management tool starts to pay off here |
| 100+ regions | As above, with more WHIP servers and databases, and shared storage for assets. A management tool becomes essential |

Region servers run on Windows today; after the .NET 10 step they will also run on Linux.

## Firewalls

Open each grid service's port, Aperture's port, and every region's port, to the outside where people connect from.
