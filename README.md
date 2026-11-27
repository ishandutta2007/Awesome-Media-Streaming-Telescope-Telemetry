# Awesome-Media-Streaming-Telescope-Telemetry

## Top Media Streaming & Telescope Telemetry Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Remote Telescope Control, Astrophotography Streaming & Observatory Telemetry*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Media Streaming & Telescope Telemetry**. These tools enable remote telescope operation, live astronomical imaging, cloud-based astrophotography processing, and observatory automation with real-time telemetry.

**Examples** include Telescope Live, Slooh, iTelescope.net, AstroBin, Stellarium Web, SkySafari Cloud, WorldWide Telescope, Sky-Watcher SynScan, Indigo Cloud, ASCOM Remote, and man15h/tellyscope (the category leaders and notable projects).

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting observatory control, ASCOM/INDI-based automation, and open telescope telemetry — ideal for amateur astronomers, research observatories, and developers building transparent, vendor-neutral astronomy infrastructure.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Telescope Live](https://telescope.live/)**  
  Remote telescope network with observatories in Chile, Spain, and Australia, offering dataset access, one-click observations, and astrophotography tutorials [citation:16][citation:24].

- **[Slooh](https://www.slooh.com/)**  
  Online telescope service with observatories in the Canary Islands, Chile, and Australia, featuring live views, guided Quests, and image collection for hobbyists and educators [citation:17][citation:25].

- **[iTelescope.net](https://www.itelescope.net/)**  
  Global network of remote telescopes including PlaneWave CDK systems, with a Launchpad portal for scheduling and controlling observations [citation:18][citation:26].

- **[AstroBin](https://www.astrobin.com/)**  
  Leading astrophotography image host and social platform with automatic plate-solving, equipment database, and technical metadata for deep-sky images [citation:19][citation:27].

- **[Stellarium Web](https://stellarium-web.org/)**  
  Browser-based version of the popular open-source planetarium software, offering interactive sky visualization without installation.

- **[SkySafari Cloud / Premium](https://skysafariastronomy.com/)**  
  Cloud-synced observing lists, remote plate solving, live light pollution maps, and SkyCast broadcasting for the SkySafari mobile planetarium app [citation:28].

- **[WorldWide Telescope (WWT) Web Client](https://worldwidetelescope.org/)**  
  Microsoft-originated, now open-source astronomical visualization platform with a web client for exploring JWST imagery, 3D universe tours, and planetary data [citation:6][citation:12].

- **[Sky-Watcher SynScan](https://www.skywatcher.com/)**  
  Proprietary GoTo hand controller and app ecosystem for Sky-Watcher telescope mounts, widely used in amateur astronomy for alignments and tracking.

- **[Indigo Cloud](https://www.indigo-datacloud.eu/)**  
  EU-funded cloud platform for astronomical data analysis and distributed archives, used in projects like the Large Binocular Telescope [citation:21].

- **[ASCOM Remote](https://github.com/ASCOMInitiative/ASCOMRemote)**  
  Reference implementation of ASCOM REST APIs, enabling remote control of ASCOM devices over HTTP/JSON from any platform [citation:30].

- **[man15h/tellyscope](https://github.com/man15h/tellyscope)**  
  Android app for managing and debloating smart TVs via ADB, unrelated to astronomy despite the telescope icon [citation:1][citation:8].

## Open-Source GitHub Projects

- **[INDI Library](https://github.com/indilib/indi)**  
  Cross-platform instrumentation control protocol and library for telescopes, cameras, focusers, domes, and filter wheels, with server/client architecture and native remote control [citation:3][citation:10].

- **[Astra](https://github.com/ppp-one/astra)**  
  Fully autonomous robotic observatory control software using ASCOM Alpaca, with plate-solving, autoguiding, and FastAPI web UI; deployed on six production telescopes including SPECULOOS-South .

- **[SensorKit](https://github.com/sensorkit/sensorkit)**  
  Open-source autonomous observatory control system for space domain awareness and time-domain astronomy, with ASCOM Alpaca/PlaneWave/TheSky drivers and NATS-based microservices [citation:11].

- **[Stellarium](https://github.com/Stellarium/stellarium)**  
  Free GPL planetarium software rendering realistic skies in real time with OpenGL, available for Linux, Windows, macOS, and Haiku [citation:7].

- **[OpenSpace](https://github.com/OpenSpace/OpenSpace)**  
  Open-source astrovisualization project for interactive, data-driven universe exploration and planetarium presentations [citation:7].

- **[WorldWide Telescope (GitHub)](https://github.com/WorldWideTelescope)**  
  Full open-source ecosystem including Windows client, web app, and Python/TypeScript toolkits for astronomical visualization and planetarium domes [citation:6].

- **[LUNA](https://github.com/OnStepNinja/LUNA)**  
  ESP32 firmware turning microcontrollers into MCP servers with Lua scripting, enabling AI-assisted telescope control via Claude and NINA integration [citation:9].

- **[RemoteObservatory](https://github.com/gnthibault/RemoteObservatory)**  
  Python-based astronomical observatory control system with automation and device coordination [citation:15].

- **[astrolive](https://github.com/mawinkler/astrolive)**  
  Asynchronous ASCOM integration for Home Assistant, exposing telescope, camera, focuser, and dome telemetry via MQTT [citation:22].

- **[PlanetFlow](https://github.com/CODEJIN/planetflow)**  
  Python-based open-source pipeline for automated planetary image post-processing with cross-platform GUI (denoising, sharpening, color adjustment) [citation:5].

### Additional Strong Open-Source Options

- **[I, Voyager Planetarium](https://github.com/ivoyager/planetarium)** — Open-source planetarium built on Godot Engine, featuring 70,000+ asteroids and solar system simulation [citation:13].
- **[skyplothelper](https://github.com/skyplothelper/skyplothelper)** — Python library for publication-quality all-sky maps, FITS image display, and HEALPix visualization on matplotlib/astropy [citation:23].
- **[KStars](https://github.com/KDE/kstars)** — Desktop planetarium with INDI integration for telescope control (not separately listed above but a core INDI client).
- **[PHD2 Guiding](https://github.com/OpenPHDGuiding/phd2)** — Open-source autoguiding software widely used with INDI and ASCOM.
- **[N.I.N.A.](https://github.com/isbeorn/nina)** — Nighttime Imaging 'N' Astronomy, open-source astrophotography sequencing and automation suite.

**Frameworks for building custom systems**: Combine **INDI Library** for hardware abstraction, **Astra** or **SensorKit** for autonomous observatory orchestration, **LUNA** for AI-assisted scripting, and **astrolive** for telemetry integration into home automation. Use **Stellarium** or **OpenSpace** for visualization and **PlanetFlow** for post-processing pipelines.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Remote telescope services and observatory software must comply with local regulations and facility safety protocols.
- Self-hosted open-source solutions require proper hardware compatibility verification and network security configuration.

---

**Made for amateur astronomers, astrophotographers, observatory operators, and open-science advocates.**  
Let's make telescope telemetry and astronomical streaming more open, accessible, and interoperable.
