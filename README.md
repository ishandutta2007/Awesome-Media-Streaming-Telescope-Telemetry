<p align="center">
  <img src="assets/banner.svg" alt="Awesome Media Streaming & Telescope Telemetry Banner" width="100%">
</p>

# 🔭 Awesome Media Streaming & Telescope Telemetry [![Awesome](https://awesome.re/badge.svg)](https://github.com/ishandutta2007/Awesome-Awesome-Awesome)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Media-Streaming-Telescope-Telemetry/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Media-Streaming-Telescope-Telemetry?style=social" alt="GitHub_Stars"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Media-Streaming-Telescope-Telemetry/network/members"><img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Media-Streaming-Telescope-Telemetry?style=social" alt="GitHub forks"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Media-Streaming-Telescope-Telemetry/issues"><img src="https://img.shields.io/github/issues/ishandutta2007/Awesome-Media-Streaming-Telescope-Telemetry" alt="Open Issues"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Media-Streaming-Telescope-Telemetry/blob/main/LICENSE"><img src="https://img.shields.io/github/license/ishandutta2007/Awesome-Media-Streaming-Telescope-Telemetry" alt="License"/></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

> 🌌 **A curated index of top-tier SaaS cloud platforms, open-source software, robotic telescope networks, live astrophotography streaming protocols, and observatory telemetry suites.**

---

## 📑 Table of Contents
- [✨ Overview](#-overview)
- [📈 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS & Hosted Platforms](#️-saas--hosted-platforms)
- [💻 Open-Source GitHub Projects](#-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [💖 Support](#-support)
- [📊 Star History](#-star-history)
- [⚠️ Disclaimer](#️-disclaimer)

---

## ✨ Overview

Welcome to **Awesome Media Streaming & Telescope Telemetry**! Whether you are an amateur astrophotographer operating an automated backyard rig, a university operating a robotic dark-sky observatory, or an engineer developing cloud-based astronomical data pipelines, this repository curates the best tools in the space.

### 🎯 Key Focus Areas
- 📡 **Robotic Telescope Automation & Scheduling**: Multi-target sequencing, weather safety monitors, dome synchronization, and plate-solving.
- 🚀 **Real-Time Astronomical Streaming**: Low-latency video transmission, live sky broadcasting, and virtual star party infrastructure.
- 📊 **Observatory Telemetry & IoT**: Sensor arrays (cloud sensors, SQM, anemometers), MQTT bridges, Alpaca/INDI REST microservices, and metrics monitoring.
- 🖼️ **Cloud Astrophotography Processing**: Collaborative deep-sky image post-processing, calibration, and automated sub-exposure stacking.

---

## 📈 Sector Overview & Market Dynamics

The global market for smart telescopes, remote observatory telemetry, and astronomy streaming software is estimated between **$220M and $1.5B** (with the dedicated astronomy software & stargazing app segment projected to expand toward ~$1.5B by 2033 at a 12.5% CAGR, coupled with rapid adoption in the $220M+ smart telescope sector). 

The industry demonstrates a **moderately fragmented** ecosystem:
- **Hardware & Robotic Observatories**: Fragmented across specialized telescope hosting facilities (e.g., Atacama Desert in Chile, Canary Islands in Spain, Western Australia, and the American Southwest) and proprietary mount manufacturers.
- **Software & Protocol Standards**: Undergoing rapid consolidation around open communication frameworks—most notably **ASCOM Alpaca** and the **INDI Library**—which unify cameras, filter wheels, focusers, and weather stations into interoperable, network-addressable REST/TCP services.

---

## ☁️ SaaS & Hosted Platforms

*Commercial and managed telescope networks, cloud planetariums, and image repositories sorted by company size/valuation.*

| 🏢 Platform / Vendor | 💰 Market Valuation / Revenue | 🏷️ Pricing (Starting Tier) | 🎁 Free Tier Limits / Free Trial | 📝 Core Capabilities |
| :--- | :--- | :--- | :--- | :--- |
| **[Sky-Watcher SynScan](https://www.skywatcher.com/)** | ~$150M–$200M parent net revenue *(Synta Technology Corp.)* | Free companion software; GoTo mounts start at ~$350 | **Free forever companion app** (Requires Sky-Watcher motorized mount hardware to operate) | Mobile and PC telescope mount alignment, object catalog tracking, and dual-axis GoTo control over Wi-Fi/Serial. |
| **[Telescope Live](https://telescope.live/)** | ~$12M–$15M valuation *(Spaceflux subsidiary; £9M total funding)* | **$5.00/month** *(Bronze Plan, includes 5 monthly credits)* | **7-day free trial** with 20 credits to access, calibrate, and download archived FITS datasets (payment details required) | Global network of remote observatories across Chile, Spain, and Australia providing automated imaging datasets and interactive masterclasses. |
| **[Slooh](https://www.slooh.com/)** | ~$5.95M total funding raised *(Est. $3M–$5M annual revenue)* | **$4.95/month** *(Explorer Plan, billed annually)* | **Free community membership** to explore live public celestial streams, past mission logs, and community galleries | Live telescope feeds with gamified Quests, educational classroom astronomy curricula, and automated robotic scope time. |
| **[SkySafari Cloud / Premium](https://skysafariastronomy.com/)** | ~$2M–$4M estimated annual revenue *(Simulation Curriculum Corp.)* | **$6.99 one-time** *(Basic app)*; **$2.99/mo or $29.99/yr** *(LiveSky Premium)* | **7-day free trial** for LiveSky Premium; perpetual offline mobile planetarium with local logs (cloud sync and browser tools require paid upgrade) | Cloud-synced observation planning, remote telescope pointing (via Alpaca/INDI), live light pollution overlays, and interactive SkyCast streaming. |
| **[iTelescope.net](https://www.itelescope.net/)** | ~$1.5M–$3M estimated annual revenue *(Bootstrapped & Self-funded)* | **$39.95/28-day cycle** *(Plan-40, provides 40 account points)* | **Free demonstration account** with 3 trial imaging sessions (approx. 20–30 minutes total session exposure, no credit card required) | Global internet-connected research observatories (PlaneWave CDK, Takahashi, SBIG) with browser-based Launchpad telescope console. |
| **[AstroBin](https://www.astrobin.com/)** | ~$500K–$1M estimated annual revenue *(Independent community platform)* | **$28.50/year** *(Lite Plan, up to 25 image uploads)* | **30-day free trial**; free accounts provide full viewing, discussions, and maximum 10 public images with no image plate-solving revision history | The premier astrophotography social platform with automatic blind plate-solving, gear databases, integration logs, and high-res image hosting. |
| **[Stellarium Web](https://stellarium-web.org/)** | Community & Open-Source backed *($100K–$300K donations/grants)* | **$0.00** *(100% Free Web Client)* | **100% Free forever** without paywalls; optional free account syncs observing targets, locations, and personal observation logs | Zero-install web planetarium featuring 3D celestial sky maps, constellation art, satellite tracking, and real-time planetary position calculations. |

---

## 💻 Open-Source GitHub Projects

*Leading open-source telescope control systems, planetariums, autoguiders, and telemetry frameworks, sorted in descending order of GitHub Stars_Count.*

1. **[Stellarium](https://github.com/Stellarium/stellarium)** [![GitHub_Stars](https://img.shields.io/github/stars/Stellarium/stellarium?style=social&color=white)](https://github.com/Stellarium/stellarium/stargazers)  
   ⭐ Real-time 3D OpenGL planetarium rendering realistic skies with atmosphere, planets, deep-sky catalogs, and telescope control plugins for desktop operating systems.

2. **[OpenSpace](https://github.com/OpenSpace/OpenSpace)** [![GitHub_Stars](https://img.shields.io/github/stars/OpenSpace/OpenSpace?style=social&color=white)](https://github.com/OpenSpace/OpenSpace/stargazers)  
   ⭐ Interactive astrovisualization engine designed to visualize the known universe and dynamic space missions using real-time data feeds for planetariums and research facilities.

3. **[OpenAstroTracker](https://github.com/OpenAstroTech/OpenAstroTracker)** [![GitHub_Stars](https://img.shields.io/github/stars/OpenAstroTech/OpenAstroTracker?style=social&color=white)](https://github.com/OpenAstroTech/OpenAstroTracker/stargazers)  
   ⭐ Open-source 3D-printed motorized equatorial tracking mount for DSLRs and small telescopes, featuring autoguiding, GoTo positioning, and INDI/ASCOM compatibility.

4. **[Astrometry.net](https://github.com/dstndstn/astrometry.net)** [![GitHub_Stars](https://img.shields.io/github/stars/dstndstn/astrometry.net?style=social&color=white)](https://github.com/dstndstn/astrometry.net/stargazers)  
   ⭐ Blind astronomical plate-solving engine that analyzes raw astrophotography images and accurately resolves celestial pointing coordinates (RA/Dec), scale, and field rotation.

5. **[INDI Library](https://github.com/indilib/indi)** [![GitHub_Stars](https://img.shields.io/github/stars/indilib/indi?style=social&color=white)](https://github.com/indilib/indi/stargazers)  
   ⭐ Cross-platform instrumentation control protocol and hardware driver library for telescopes, CCD/CMOS cameras, focusers, filter wheels, and observatory domes.

6. **[Astroberry Server](https://github.com/rkaczorek/astroberry-server)** [![GitHub_Stars](https://img.shields.io/github/stars/rkaczorek/astroberry-server?style=social&color=white)](https://github.com/rkaczorek/astroberry-server/stargazers)  
   ⭐ Complete Linux-based observatory control environment optimized for Raspberry Pi, offering preconfigured INDI servers, KStars/Ekos, and browser-accessible remote desktop controls.

7. **[PHD2 Guiding](https://github.com/OpenPHDGuiding/phd2)** [![GitHub_Stars](https://img.shields.io/github/stars/OpenPHDGuiding/phd2?style=social&color=white)](https://github.com/OpenPHDGuiding/phd2/stargazers)  
   ⭐ Gold-standard telescope autoguiding software providing sub-pixel drift analysis, adaptive calibration, and closed-loop pulse corrections for high-precision deep-sky exposures.

8. **[KStars](https://github.com/KDE/kstars)** [![GitHub_Stars](https://img.shields.io/github/stars/KDE/kstars?style=social&color=white)](https://github.com/KDE/kstars/stargazers)  
   ⭐ Full-featured desktop planetarium suite bundling the Ekos observatory automation engine for automated autofocusing, autoguiding, dome control, and sequencing.

9. **[N.I.N.A. (Nighttime Imaging 'N' Astronomy)](https://github.com/isbeorn/nina)** [![GitHub_Stars](https://img.shields.io/github/stars/isbeorn/nina?style=social&color=white)](https://github.com/isbeorn/nina/stargazers)  
   ⭐ Comprehensive astrophotography automation suite for Windows, providing multi-camera sequencing, flat-panel coordination, advanced focus curves, and robotic device management.

10. **[WorldWide Telescope (Client)](https://github.com/WorldWideTelescope/wwt-windows-client)** [![GitHub_Stars](https://img.shields.io/github/stars/WorldWideTelescope/wwt-windows-client?style=social&color=white)](https://github.com/WorldWideTelescope/wwt-windows-client/stargazers)  
    ⭐ Open-source astronomical visualization platform featuring multi-wavelength sky surveys, immersive tour creation, and full planetarium dome projection control.

11. **[Astra](https://github.com/ppp-one/astra)** [![GitHub_Stars](https://img.shields.io/github/stars/ppp-one/astra?style=social&color=white)](https://github.com/ppp-one/astra/stargazers)  
    ⭐ Fully autonomous robotic observatory orchestration software built on ASCOM Alpaca and FastAPI, managing automated plate-solving and observations across professional facilities.

12. **[I, Voyager Planetarium](https://github.com/ivoyager/planetarium)** [![GitHub_Stars](https://img.shields.io/github/stars/ivoyager/planetarium?style=social&color=white)](https://github.com/ivoyager/planetarium/stargazers)  
    ⭐ Open-source planetarium and space simulator built on the Godot Engine, featuring 70,000+ minor planets, accurate orbital mechanics, and realistic celestial physics.

13. **[rDUINOScope](https://github.com/dEskoG/rDUINOScope)** [![GitHub_Stars](https://img.shields.io/github/stars/dEskoG/rDUINOScope?style=social&color=white)](https://github.com/dEskoG/rDUINOScope/stargazers)  
    ⭐ Arduino and touch-screen powered standalone telescope GoTo controller delivering celestial object tracking, star alignment algorithms, and stepper motor motion control.

14. **[ASCOM Remote](https://github.com/ASCOMInitiative/ASCOMRemote)** [![GitHub_Stars](https://img.shields.io/github/stars/ASCOMInitiative/ASCOMRemote?style=social&color=white)](https://github.com/ASCOMInitiative/ASCOMRemote/stargazers)  
    ⭐ Reference server implementation of the ASCOM Alpaca REST standard, enabling cross-platform network control of telescopes, cameras, and observatory sensors via HTTP/JSON.

15. **[astrolive](https://github.com/mawinkler/astrolive)** [![GitHub_Stars](https://img.shields.io/github/stars/mawinkler/astrolive?style=social&color=white)](https://github.com/mawinkler/astrolive/stargazers)  
    ⭐ Asynchronous ASCOM-to-MQTT bridge exposing real-time telescope, camera, focuser, and dome telemetry into Home Assistant and Grafana IoT dashboards.

16. **[SensorKit](https://github.com/sensorkit/sensorkit)** [![GitHub_Stars](https://img.shields.io/github/stars/sensorkit/sensorkit?style=social&color=white)](https://github.com/sensorkit/sensorkit/stargazers)  
    ⭐ Autonomous observatory management software tailored for space domain awareness and time-domain astronomy, utilizing NATS microservices and ASCOM Alpaca integrations.

17. **[LUNA](https://github.com/OnStepNinja/LUNA)** [![GitHub_Stars](https://img.shields.io/github/stars/OnStepNinja/LUNA?style=social&color=white)](https://github.com/OnStepNinja/LUNA/stargazers)  
    ⭐ ESP32 firmware running Model Context Protocol (MCP) servers and Lua engines, enabling AI-assisted telescope control workflows through Claude and N.I.N.A.

18. **[RemoteObservatory](https://github.com/gnthibault/RemoteObservatory)** [![GitHub_Stars](https://img.shields.io/github/stars/gnthibault/RemoteObservatory?style=social&color=white)](https://github.com/gnthibault/RemoteObservatory/stargazers)  
    ⭐ Python-powered astronomical observatory automation suite coordinating mount slew, image acquisition sequences, weather telemetry, and safety shutdowns.

19. **[PlanetFlow](https://github.com/CODEJIN/planetflow)** [![GitHub_Stars](https://img.shields.io/github/stars/CODEJIN/planetflow?style=social&color=white)](https://github.com/CODEJIN/planetflow/stargazers)  
    ⭐ Automated planetary image processing pipeline featuring cross-platform GUI utilities for wavelets, alignment sharpening, background neutralization, and color balancing.

---

## 🤝 How to Contribute

Contributions make the open-science astronomy community thrive! Here is how you can help:

1. 🍴 **Fork the repository** on GitHub.
2. 🌿 **Create a feature branch**: `git checkout -b feature/new-astronomy-tool`.
3. 📝 **Add your entry**: Ensure entries adhere to alphabetical or star-ranked order with factual descriptions, pricing/free-tier specifics for SaaS, and verified links.
4. 🚀 **Submit a Pull Request**: Provide a concise summary of the software or service added.

---

## 💖 Support

Thank you for visiting and using **Awesome Media Streaming & Telescope Telemetry**! 🌟

If you found this curated directory useful for your observatory, research, or astrophotography setup, please consider supporting the project:
- ⭐ **Star this repository** to help others discover it.
- 🍴 **Fork and contribute** tools, libraries, or guides.
- 📢 **Share with fellow astronomers, clubs, and developers**.
- ☕ **Buy a coffee & sponsor the author**: Support ongoing open-source maintenance via the [GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007).

---

## 📊 Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Media-Streaming-Telescope-Telemetry&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Media-Streaming-Telescope-Telemetry&type=date&legend=top-left)

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Media-Streaming-Telescope-Telemetry&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Media-Streaming-Telescope-Telemetry&type=date&legend=top-left)

---

## ⚠️ Disclaimer

- This repository is an independently curated community resource and does not constitute formal endorsement of any listed commercial service or software.
- Operating remote robotic observatories requires rigorous fail-safes (e.g., hardware interlocks, rain sensors, roof closure overrides) to safeguard optics and mechanical assemblies.
- Always verify equipment specifications, communication drivers, and network firewall protocols prior to unattended robotic operations.

---

<p align="center">
  <sub>🔭 Built for amateur astronomers, astrophotographers, observatory directors, and open-space explorers.</sub>
</p>
