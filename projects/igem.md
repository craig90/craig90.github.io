---
layout: default
title: iGEM Guelph 2026
---

[← Back](../)

# iGEM Guelph 2026

[iGEM](https://igem.org/) is an international synthetic biology competition. In 2026, the iGEM Guelph project worked on the bio-engineering of duckweed, a fast-growing aquatic plant, as a potential slow-release, sustainable fertilizer. 

I was an advisor on the software team, working alongside the wet lab and engineering teams. I guided architecture of the **cultivator dashboard app** and built components and endpoints for it. I also built components for the team wiki and moved write-ups onto it.

## Cultivator Dashboard App (full-stack)

A web dashboard for monitoring and controlling a duckweed cultivator in real time: adjusting the red/blue LED grow-light settings and viewing telemetry from the device (temperature, pH, biomass).

- Angular front end that talks only to the back end
- The back end sanitizes data, throttles requests and is the only part that talks to the database
- The device's microcontroller sends readings to the back end every 10 seconds

<video autoplay loop muted playsinline controls width="100%">
  <source src="../assets/images/dashboard-demo.mp4" type="video/mp4">
  Your browser doesn't support embedded video.
</video>

*Cultivator dashboard running with simulated sensor data.*

## Team Wiki

**[View the iGEM Guelph 2026 Project Wiki](https://2026.igem.wiki/guelph/)**

iGEM teams document their project on a wiki. Ours is built with **React + TypeScript + Vite**, under iGEM's hosting rules.

