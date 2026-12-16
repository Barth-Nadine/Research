---
title: "How does a Faraday probe work?"
date: 2026-12-09
excerpt: "A short video explaining how a Faraday probe measures the ion beam, and why we use it to check how much of the beam the ion collector plate misses."
header:
  video: 2026-12-10_Faradayprobeexplanation.mp4
tags:
  - lab-life
---

In the last entry I showed how we set up the Faraday probe. This time I made a short video that explains how it works, for anyone who hasn't used one.

**Why we need it.** Our experiments show a high thrust, but a lower ion beam current than we expected. We measure the ion beam current with the 50x50 cm ion collector plate, and the plate can only count the ions that hit it. The magnetic field conditions in RAIJIN30 are not optimal because of the small inner coil, so we suspect the plume diverges so much that part of the ion beam misses the plate.

**How it works.** The plume of the thruster is a plasma of ions and electrons, and the fast ions in it form the ion beam. A Faraday probe is a small collector that we put into this beam. It measures the ion current that hits its surface. We bias the collector to -40 V, so that electrons are repelled and only the ions are counted. We also tested -20 V and -60 V and saw no visible change. Dividing the collected current by the collector area gives the ion current density at the position of the probe.

We sweep the probe along an arc around the thruster, centered on a rotation axis. This way the distance R to the thruster is the same at every angle, which is essential: only then can we compare the measurements at different angles. One sweep from -90° to +90° gives the ion current density as a function of the angle.

**From the distribution to the total current.** If we integrate this distribution over the whole surface at radius R, we get the total ion beam current. This includes the ions at large angles that never reach the plate. For an axisymmetric beam, the integral is 2πR² times the integral of j(θ) sin θ dθ from 0° to 90°.

**What we compare.** The total from the Faraday probe should be the same ion beam current that the ion collector plate measures. If the two values differ, the difference shows how much of the beam the plate misses.

The video uses a schematic, not measured data.

{% include diary-video.html file="2026-12-10_Faradayprobeexplanation" %}
