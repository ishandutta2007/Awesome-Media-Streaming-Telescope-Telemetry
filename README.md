# Awesome-Media-Streaming-Telescope-Telemetry

## Top Media Streaming & Telescope Telemetry Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Remote Telescope Control, Astrophotography Streaming & Observatory Telemetry*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Media Streaming & Telescope Telemetry**. These tools enable remote telescope operation, live astronomical imaging, cloud-based astrophotography processing, and observatory automation with real-time telemetry.

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting observatory control, ASCOM/INDI-based automation, and open telescope telemetry — ideal for amateur astronomers, research observatories, and developers building transparent, vendor-neutral astronomy infrastructure.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [Sector Overview & Market Dynamics](#sector-overview--market-dynamics)
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

---

## Sector Overview & Market Dynamics

The global market for smart telescopes, remote observatory telemetry, and astronomy streaming software is estimated at **$220M to $1.5B** (with the dedicated astronomy software & stargazing app sector projected to reach ~$1.5B by 2033 at a 12.5% CAGR, alongside a $220M+ smart telescope segment). The sector is **moderately fragmented**: specialized hardware vendors and robotic hosting networks retain dedicated regional moats (e.g., Atacama, Canary Islands, Australia), while astronomy cloud streaming, collaborative imaging platforms, and community standards (ASCOM/Alpaca, INDI) are consolidating around a few dominant platforms and open ecosystems.

---

## SaaS/Hosted Platforms

| Company / Platform | Market Valuation / Estimated Revenue | Pricing (Starting Tier) | Free Tier Limits / Free Trial | Description |
| :--- | :--- | :--- | :--- | :--- |
| **[Sky-Watcher SynScan](https://www.skywatcher.com/)** | ~$150M–$200M parent net revenue (Synta Technology Corp.) | Free with hardware; mounts start at ~$350 | Free forever for companion app (requires Sky-Watcher GoTo hardware mount to control physical telescope) | Proprietary GoTo hand controller and app ecosystem for Sky-Watcher telescope mounts, widely used in amateur astronomy for alignments and tracking. |
| **[Telescope Live](https://telescope.live/)** | ~$12M–$15M valuation (Spaceflux subsidiary; £9M total funding) | $5.00/month (Bronze Plan, includes 5 monthly credits) | 7-day free trial with 20 credits to access and process archived datasets (card required) | Remote telescope network with observatories in Chile, Spain, and Australia, offering dataset access, one-click observations, and astrophotography tutorials. |
| **[Slooh](https://www.slooh.com/)** | ~$5.95M total funding raised (Est. revenue: ~$3M–$5M/yr) | $4.95/month (Explorer Plan, billed annually) | Free basic membership tier to browse community feed, live stream channels, and curated event broadcasts | Online telescope service with observatories in Canary Islands, Chile, and Australia, featuring live views, guided Quests, and image collection for hobbyists and educators. |
| **[SkySafari Cloud / Premium](https://skysafariastronomy.com/)** | ~$2M–$4M estimated annual revenue (Simulation Curriculum Corp.) | $6.99 one-time (Basic app); $2.99/month or $29.99/year (LiveSky Premium subscription) | 7-day free trial for LiveSky Premium; offline app usage is perpetual, but free tier restricts LiveSky cloud sync and web browser access | Cloud-synced observing lists, remote plate solving, live light pollution maps, and SkyCast broadcasting for the SkySafari mobile planetarium app. |
| **[iTelescope.net](https://www.itelescope.net/)** | ~$1.5M–$3M estimated annual revenue (Bootstrapped / Self-funded) | $39.95/28-day cycle (Plan-40, includes 40 points) | Free demonstration account with 3 trial imaging sessions (approx. 20–30 minutes total, no credit card required) | Global network of remote telescopes including PlaneWave CDK systems, with a Launchpad portal for scheduling and controlling observations. |
| **[AstroBin](https://www.astrobin.com/)** | ~$500K–$1M estimated annual revenue (Independent / Self-funded) | $28.50/year (Lite Plan, allows up to 25 image uploads) | 30-day free trial; free tier is capped at viewing, forums, search, and maximum 10-image public gallery without plate-solving revisions | Leading astrophotography image host and social platform with automatic plate-solving, equipment database, and technical metadata for deep-sky images. |
| **[Stellarium Web](https://stellarium-web.org/)** | Community / Open-source foundation backed ($100K–$300K donations & app support) | $0.00 (100% Free Web Client) | 100% Free forever (browser-based client has no paywalls; optional free account syncs observing logbooks and settings) | Browser-based version of the popular open-source planetarium software, offering interactive sky visualization without installation. |

---

## Open-Source GitHub Projects

*Sorted by GitHub Star Count (Descending)*

1. **[Stellarium](https://github.com/Stellarium/stellarium)** [![GitHub stars](https://img.shields.io/github/stars/Stellarium/stellarium?style=social&color=white)](https://github.com/Stellarium/stellarium/stargazers)  
   Free GPL planetarium software rendering realistic skies in real time with OpenGL, available for Linux, Windows, macOS, and Haiku.

2. **[OpenSpace](https://github.com/OpenSpace/OpenSpace)** [![GitHub stars](https://img.shields.io/github/stars/OpenSpace/OpenSpace?style=social&color=white)](https://github.com/OpenSpace/OpenSpace/stargazers)  
   Open-source astrovisualization project for interactive, data-driven universe exploration and planetarium presentations.

3. **[OpenAstroTracker](https://github.com/OpenAstroTech/OpenAstroTracker)** [![GitHub stars](https://img.shields.io/github/stars/OpenAstroTech/OpenAstroTracker?style=social&color=white)](https://github.com/OpenAstroTech/OpenAstroTracker/stargazers)  
   Open-source 3D-printed motorized equatorial tracking mount for astrophotography with stepper motors, autoguiding, and ASCOM/INDI support.

4. **[Astrometry.net](https://github.com/dstndstn/astrometry.net)** [![GitHub stars](https://img.shields.io/github/stars/dstndstn/astrometry.net?style=social&color=white)](https://github.com/dstndstn/astrometry.net/stargazers)  
   Robust blind astronomical plate-solving engine that takes an astronomical image and returns celestial pointing coordinates (RA/Dec), field orientation, and angular scale.

5. **[INDI Library](https://github.com/indilib/indi)** [![GitHub stars](https://img.shields.io/github/stars/indilib/indi?style=social&color=white)](https://github.com/indilib/indi/stargazers)  
   Cross-platform instrumentation control protocol and library for telescopes, cameras, focusers, domes, and filter wheels, with server/client architecture and native remote control.

6. **[Astroberry Server](https://github.com/rkaczorek/astroberry-server)** [![GitHub stars](https://img.shields.io/github/stars/rkaczorek/astroberry-server?style=social&color=white)](https://github.com/rkaczorek/astroberry-server/stargazers)  
   Ready-to-use software suite and Linux distribution for Raspberry Pi designed for remote control of all astronomical equipment through INDI and web interfaces.

7. **[PHD2 Guiding](https://github.com/OpenPHDGuiding/phd2)** [![GitHub stars](https://img.shields.io/github/stars/OpenPHDGuiding/phd2?style=social&color=white)](https://github.com/OpenPHDGuiding/phd2/stargazers)  
   Standard open-source telescope autoguiding software providing calibration, sub-pixel drift tracking, and tight adaptive closed-loop mount adjustments.

8. **[KStars](https://github.com/KDE/kstars)** [![GitHub stars](https://img.shields.io/github/stars/KDE/kstars?style=social&color=white)](https://github.com/KDE/kstars/stargazers)  
   Full-featured desktop planetarium suite integrated with Ekos for complete robotic observatory automation, autofocusing, autoguiding, and image capture.

9. **[N.I.N.A.](https://github.com/isbeorn/nina)** [![GitHub stars](https://img.shields.io/github/stars/isbeorn/nina?style=social&color=white)](https://github.com/isbeorn/nina/stargazers)  
   Nighttime Imaging 'N' Astronomy, open-source astrophotography sequencing and automation suite with deep hardware support, advanced sequence caching, and plate-solving.

10. **[WorldWide Telescope (Client)](https://github.com/WorldWideTelescope/wwt-windows-client)** [![GitHub stars](https://img.shields.io/github/stars/WorldWideTelescope/wwt-windows-client?style=social&color=white)](https://github.com/WorldWideTelescope/wwt-windows-client/stargazers)  
    Full open-source ecosystem including Windows client, web client, and toolkits for astronomical visualization, multi-channel planetarium domes, and time-domain exploration.

11. **[Astra](https://github.com/ppp-one/astra)** [![GitHub stars](https://img.shields.io/github/stars/ppp-one/astra?style=social&color=white)](https://github.com/ppp-one/astra/stargazers)  
    Fully autonomous robotic observatory control software using ASCOM Alpaca, with plate-solving, autoguiding, and FastAPI web UI; deployed on six production telescopes including SPECULOOS-South.

12. **[I, Voyager Planetarium](https://github.com/ivoyager/planetarium)** [![GitHub stars](https://img.shields.io/github/stars/ivoyager/planetarium?style=social&color=white)](https://github.com/ivoyager/planetarium/stargazers)  
    Open-source planetarium built on Godot Engine, featuring 70,000+ asteroids, high-precision orbital physics, and full solar system simulation.

13. **[rDUINOScope](https://github.com/dEskoG/rDUINOScope)** [![GitHub stars](https://img.shields.io/github/stars/dEskoG/rDUINOScope?style=social&color=white)](https://github.com/dEskoG/rDUINOScope/stargazers)  
    Arduino and TFT-touchscreen based standalone telescope GoTo control system featuring autonomous celestial tracking, stellar database navigation, and motor drives.

14. **[ASCOM Remote](https://github.com/ASCOMInitiative/ASCOMRemote)** [![GitHub stars](https://img.shields.io/github/stars/ASCOMInitiative/ASCOMRemote?style=social&color=white)](https://github.com/ASCOMInitiative/ASCOMRemote/stargazers)  
    Reference implementation of ASCOM REST APIs (Alpaca), enabling network-based remote telescope, camera, and observatory control over HTTP/JSON from any platform.

15. **[astrolive](https://github.com/mawinkler/astrolive)** [![GitHub stars](https://img.shields.io/github/stars/mawinkler/astrolive?style=social&color=white)](https://github.com/mawinkler/astrolive/stargazers)  
    Asynchronous ASCOM integration for Home Assistant, exposing telescope, camera, focuser, and dome telemetry via MQTT for smart home and observatory automation dashboards.

16. **[SensorKit](https://github.com/sensorkit/sensorkit)** [![GitHub stars](https://img.shields.io/github/stars/sensorkit/sensorkit?style=social&color=white)](https://github.com/sensorkit/sensorkit/stargazers)  
    Open-source autonomous observatory control system for space domain awareness and time-domain astronomy, with ASCOM Alpaca/PlaneWave/TheSky drivers and NATS-based microservices.

17. **[LUNA](https://github.com/OnStepNinja/LUNA)** [![GitHub stars](https://img.shields.io/github/stars/OnStepNinja/LUNA?style=social&color=white)](https://github.com/OnStepNinja/LUNA/stargazers)  
    ESP32 firmware turning microcontrollers into MCP servers with Lua scripting, enabling AI-assisted telescope control via Claude and NINA integration.

18. **[RemoteObservatory](https://github.com/gnthibault/RemoteObservatory)** [![GitHub stars](https://img.shields.io/github/stars/gnthibault/RemoteObservatory?style=social&color=white)](https://github.com/gnthibault/RemoteObservatory/stargazers)  
    Python-based astronomical observatory control system with device coordination, camera automation, and remote telemetry logging.

19. **[PlanetFlow](https://github.com/CODEJIN/planetflow)** [![GitHub stars](https://img.shields.io/github/stars/CODEJIN/planetflow?style=social&color=white)](https://github.com/CODEJIN/planetflow/stargazers)  
    Python-based open-source pipeline for automated planetary image post-processing with cross-platform GUI (denoising, sharpening, color adjustment).

---

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing tabular and listed format).
3. Include: name, link, pricing/free limits (for SaaS), star badge (for OSS), and 1–2 sentence description.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Remote telescope services and observatory software must comply with local regulations and facility safety protocols.
- Self-hosted open-source solutions require proper hardware compatibility verification and network security configuration.

---

**Made for amateur astronomers, astrophotographers, observatory operators, and open-science advocates.**  
Let's make telescope telemetry and astronomical streaming more open, accessible, and interoperable.
