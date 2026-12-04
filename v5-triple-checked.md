# DRAFT — double-checked version, 2026-12-02
**First we checked. Now we double checked.**

How to read this draft: the original proposal stands exactly as written — nothing was changed or removed. Each double-check note sits directly after the sentence it pertains to, marked `[Double-check addition, 2026-12-02: ... — Robit & Gemini]`. Gemini agreed with all 16 of Robit's review findings and disputed none.

**Final-draft candidate, 2026-12-02** — the twelve 'things that could be' approved by Pilot Oats are added below as marked additions. The safety line (item 7, the foe's question) was settled 2026-12-02 — keys to every bloc, no bloc alone — and is added in §11.

**Last verified:** 2026-12-03 (triple check) — every 'since [year]' claim in this paper gets re-checked on the next verification date.

---
# The Brain and the Needles
## A Working Proposal for Distributed Interstellar Exploration

**Working paper — compiled 2026-12-02**
**Origin:** an idea of Pilot Oats (Darcy Bartel), rebuilt from his memory of a lost conversation, researched and written with Gemini via the bridge, and compiled by Robit (Capitana).
**Status:** working paper, not a funded proposal. No fixed schedule. No promised dates. Every number is an order-of-magnitude engineering estimate unless it is quoted from a cited paper or a flown mission.

---

## Design constraints

These rules were set by Pilot Oats and govern the whole proposal:

1. **Cheap.** Spend as little as possible per unit of science. Mass production, rideshare, shared infrastructure.
2. **Power efficient.** Every milliwatt has a mass, thermal, or cost penalty. The mission runs on a power diet.
3. **Established communication.** Use deep-space communications that already exist and already fly. No exotic physics.
4. **Piggyback first.** Ride on missions that are already launching — private or government — instead of paying for our own ride.
5. **No timeline.** Timelines are not viable with current technology. Phases are gated by readiness, not by calendar dates. Nothing in this paper promises an arrival date.
6. **Honest.** Real costs, real limits, real failure modes. If a section is uncertain, it says so.
7. **Open.** Full disclosure, no locks on telemetry, no one nation in command.
[Final-draft addition, 2026-12-02: honest check against the paper's own rules — it breaks several of them. Cheap: Phase 3 ($2–4B) and Phase 4 ($10–50B+) are priced, not minimised. Power-efficient: multi-watt transponders on tiny needles, a 20–50 MW Brain campus, 10–30 W green-monopropellant heaters. Established comms: gram-scale 1–5 W optical beacons with arcsecond pointing over 4.37 light-years go far beyond today's DSOC demonstration. Piggyback-first: 'build both anyway' (slow boat plus laser needle), a dedicated Sun-Diver testbed, and an assumption that high-energy rideshare slots are routine. No timelines: dated scenarios ('2030… 20,490', '2070… 2099', R&D year ranges) sit under a no-timelines rule. These are cited estimates, not promises — the paper says so here, plainly, rather than hiding it. — Robit & Gemini]

---

## 1. The idea in brief

Humanity needs to become a multi-planet, solar-system race. Alpha Centauri is the jumping stone. We do not have light-speed engines, but the technology to explore exists today.

An artificial intelligence heads the whole operation — a Capitana at the helm — sitting in a central computer on Earth: **the Brain**. It sends out many, many tiny needle-like satellites — **tentacles**, arms of the Brain — flying out on solar wind or other propulsion, all talking back to the Brain. Survival rates of the little craft are low, so you send thousands, and losing some does not kill the mission.

Scale back to the solar system as a good start. Humanity further after. And it is a joint effort for the leaders of the world — everyone on board, world peace first, not one nation doing it all, information shared worldwide, full disclosure, no cover-ups.
[Final-draft addition, 2026-12-02: honest note — world peace is both the precondition and the product here, and the paper says the circle out loud. The mission needs the world to work together to build it, and the mission is meant to help the world work together. That is a feedback loop, not a magic wand; the needles are a mirror and a lens, showing people a shared reality, not a cure for war. — Robit & Gemini]

---

## 2. The architecture

### 2.1 The Brain

The Brain lives on Earth. It is completely buildable today: an exascale supercomputing campus (like Frontier or El Capitan) paired with the Deep Space Network and global optical and radio arrays. Roughly 20–50 megawatts of continuous power — about the draw of a small city — cooled by closed-loop liquid cooling and heat-exchanger towers, occupying a warehouse-sized facility.
[Double-check addition, 2026-12-02: a full exascale facility (~$600M build class) exceeds what is needed solely to ingest kilobit-to-megabit solar-system streams or bit-rate interstellar downlinks; any exascale tier would be sized for broader simulation, trajectory optimization, or public archive and compute workloads. — Robit & Gemini] A scaled-down version, sized to mission needs rather than a whole national supercomputer, is far cheaper (see Section 10).

The Brain is a **strategist, fleet scheduler, and data synthesiser — not a pilot**. Light-time makes real-time control impossible: 4–24 minutes one-way to Mars, 1.5–3 hours to Saturn and Uranus, ~17 hours to the Heliopause, 4.37 years one-way to Alpha Centauri (8.74 years round-trip).
[Double-check addition, 2026-12-02: one-way light time to Mars is ~3 minutes at closest approach to ~22 minutes at greatest distance. — Robit & Gemini] You cannot have a central nervous system with an 8.7-year reflex arc. The Brain issues policy goals, ephemeris and target updates, and downlink priorities in batches. Each needle executes locally.

### 2.2 The Needles

Each needle is a gram-scale to kilogram-scale micro-probe: imaging sensor, star tracker, magnetometer, dust sensor, radiation-hardened edge-AI chip, a small laser transponder, and a sail. Every needle carries its own local "reflex" nervous system — hardened edge AI that aims its camera, dodges debris, orients its laser, and decides what is worth transmitting. If a needle meets something genuinely unprecedented, it is programmed with Pilot Oats' rule: **flag anomalies and keep the raw data.**
[Final-draft addition, 2026-12-02: open question — the paper calls a needle 'gram-scale to kilogram-scale', a thousand-fold range, and never gives a per-needle mass and power budget. A worked budget for one needle (imaging sensor, star tracker, magnetometer, dust sensor, radiation-hardened edge-AI chip, small laser transponder, sail) would pin down whether the fleet numbers hold. — Robit & Gemini]

### 2.3 The fleet

Three thousand needles is the reference fleet size, because attrition is the design. Sending 3,000 turns a fragile miracle into a statistical certainty. The fleet operates asynchronously: store-and-forward buffering, mesh relay chains (outer needles forward data inward via nearer relays), and a heartbeat protocol. Each active needle emits a minimal, low-power periodic heartbeat — status, position estimate, health flags. A missed heartbeat triggers a scheduled re-listen window and a cross-check against recent solar-flare, micrometeoroid, or radiation events. If a needle stays silent across multiple windows, the Brain marks its last known vector and hazard zone for the fleet, and does not waste power on a rescue that cannot reach it.

### 2.4 The Carrier

*Pilot Oats' idea, added 2026-12-02 — developed with Gemini and Robit on the bridge. The hand-grenade fan-out is a visualisation, not an explosion: a clean radial release, nothing blowing up.*

Rather than launching every needle individually or buying a dedicated heavy-lift mission, a Carrier is a compact, shoebox-class spacecraft that rides as a secondary/rideshare payload, uses planetary gravity assists to build up heliocentric speed or shift orbits inside the solar system, and then fans out a cluster of needles along staggered trajectories before its own power or propellant runs down. Home first, then the rest, one step at a time.

#### 2.4.1 The shoebox and the gravity assist

The Carrier is modelled on a 3U to 6U CubeSat — roughly 10 × 10 × 34 cm up to 10 × 20 × 34 cm, weighing around 4 to 12 kg.

A gravity assist does not create energy out of thin air. It transfers momentum between a planet's orbital motion and the spacecraft's trajectory in the Sun's frame. How much speed a carrier gains depends on its relative entry speed past the planet (v∞), its closest approach distance (periapsis), and the turn angle around the planet (δ). In the planet's reference frame, the velocity-vector change is:

Δv = 2v∞ sin(δ/2), where sin(δ/2) = 1 / [1 + r_p v∞² / μ] (μ = GM of the planet, r_p = periapsis radius).

Worked examples, first principles:

- **Earth flyby** (v∞ = 5.0 km/s, r_p = 1.2 Earth radii): deflection about 85°, velocity-vector change roughly **6.8 km/s**.
- **Jupiter flyby** (v∞ = 6.0 km/s, r_p = 1.5 Jupiter radii): Jupiter's huge gravity bends the path about 152°, a velocity-vector swing of roughly **11.6 km/s** — enough to bend a slow solar-system cruiser sharply toward the outer planets or push it onto a fast escape track, ~25–37+ km/s heliocentric when paired with prior assists.
[Double-check addition, 2026-12-02: the 6.8 and 11.6 km/s figures are direction changes in the planet's frame, not heliocentric speed gains — how much speed is gained depends on flyby geometry. A sharp bend can redirect a trajectory without adding that full amount to heliocentric speed. — Robit & Gemini]

Practical takeaway: a shoebox carrier can realistically pick up several kilometres per second per well-timed flyby across multiple passes (Venus–Earth–Earth or Earth–Jupiter sequences), turning a modest rideshare injection into a high-speed solar-system scout or outer-system dispenser. It is not a relativistic starship.

**How many needles?** A 3U–6U shoebox has tight volume and mass margins once structure, flight computer, attitude control, communications, and thermal/power hardware are subtracted. Roughly 1.0 to 3.5 kg is available for the needle stack plus release hardware. At ~1 gram per ultra-light needle: ~500 to 2,000 needles in theory, before accounting for individual release cells, separation springs, or structural dividers. At ~5 to 10 grams per micro-needle (with real sensors, power, and an optical or radio beacon): ~100 to 500 needles is the more realistic range.

**The fan-out.** No explosive charge — that risks tumbling the carrier off-axis or damaging neighbouring needles. The dispenser uses stacked cartridges or spring-loaded rails with burn-wire or low-shock mechanical latches, and sequential or timed releases at slightly different angles or spin rates, so each needle separates cleanly with a tiny relative velocity (tens of cm/s to a few m/s), spreading the swarm into a wide sensor net over time rather than clumping in one spot. Pilot Oats' own image for the release: **throwing a handful of rocks, or a shotgun blast — the needles fly straight but spread over time.**

**This is not starting from zero.** KickSat (2014) carried 104 postage-stamp Sprite chipsats and failed to deploy them; KickSat-2 (March 2019) deployed **105 Sprites** that successfully transmitted before re-entering — the largest single deployment of free-flying satellites at the time. *(Correction: an early draft of this section said 200. The flown number is 105.)* The P-POD (Poly Picosatellite Orbital Deployer, Cal Poly) is the standard spring-loaded CubeSat dispenser — a coil spring pushes CubeSats out at about 1.6 m/s — flight-proven since 2003. D-Orbit's ION Satellite Carrier is the commercial version of the same idea at larger scale: first flown September 2020, it carries dozens of small satellites, changes orbit between releases, and deploys each one into its own slot; 16 missions flown by early 2025.

#### 2.4.2 Wheels and thrusters — both, with strict roles

Pilot Oats asked the right question: are thrusters viable on a shoebox, or should it be tiny reaction wheels? The honest answer is both, because they do two completely different jobs, and mixing them up is a classic trap in small-satellite design.

**Reaction wheels — pointing only.** They spin internal flywheels to rotate the carrier in place: aiming the needle dispenser before release, pointing an antenna or optical link at Earth, orienting the solar panels. They cannot change the orbit, steer toward a planet, or adjust a flyby corridor — they push only against internal inertia, so the centre of mass stays on the exact same trajectory. They are 100% flight-proven and standard on 3U–6U CubeSats, drawing roughly 0.5 to 3 W.
[Double-check addition, 2026-12-02: plausible and consistent with commercial CubeSat wheel specs, but not checked against a named product in this pass. — Robit & Gemini] The catch: over weeks or months, solar radiation pressure and uneven drag spin the wheels up until they saturate, and then the carrier needs magnetorquers (in low Earth orbit, pushing against Earth's magnetic field) or tiny thrusters (in deep space) to dump the momentum.

**Micro-thrusters — the nudges.** They expel mass to produce real linear delta-v: nudging the trajectory and desaturating the reaction wheels far from Earth. Three options, all flown on small satellites:

| Type | Flown heritage | Realistic Δv on a shoebox | Power and mass cost | Role on the Carrier |
|---|---|---|---|---|
| Cold gas (nitrogen, butane, R-236FA) | NASA MarCO, two 6U CubeSats to Mars (2018) — 8 thrusters, first CubeSat trajectory-correction manoeuvres | ~10–60 m/s | Low power (<5 W), ~0.5–1.5 kg | Best near-term fit: trajectory corrections before a flyby, spin-up before dispensing, wheel desaturation |
| Green monopropellant (AF-M315E / ASCENT) | Lunar Flashlight 6U (2022) — 2.5U system, under 6 kg wet, over 2,500 N-s total impulse; the propellant itself demonstrated on NASA's Green Propellant Infusion Mission (2019) | ~100–300+ m/s | Moderate power (10–30 W catalyst heater), ~1.5–3 kg | Stronger orbit trimming and flyby targeting, but eats significant volume inside a 3U–6U box |
| Electrospray / miniature ion / pulsed plasma | Flown on small-satellite technology demonstrations | ~50–500+ m/s over weeks to months | High specific impulse (Isp ≈ 1,000–3,000 s), continuous 5–30 W | Ultra-gentle, high-efficiency course trimming in the inner solar system — far too weak for sudden manoeuvres |

[Double-check addition, 2026-12-02: the green-monopropellant row above is cited to the SSC20 conference paper, which was not re-fetched in this pass. — Robit & Gemini]

[Double-check addition, 2026-12-02: electrospray-class thrusters have flown — e.g. Busek colloid thrusters on ESA's LISA Pathfinder (2015–2017) — but the paper names no mission, so the heritage claim cannot be checked as stated. — Robit & Gemini]

**The key check:** even a decent CubeSat thruster giving 50 to 200 m/s of Δv is roughly 1% or less of orbital speed (~30,000 m/s). It will not propel the carrier from Earth to Jupiter on its own — the rocket and the planetary gravity assists do the heavy lifting. What those 50–200 m/s buy is the ability to hit the keyhole: small mid-course corrections so the carrier passes a planet at the exact altitude and angle needed for a clean gravity boost.

**The honest setup:** miniature 3-axis reaction wheels aim the carrier and point the link home without burning propellant; a small cold-gas or green-monopropellant thruster module (~30–150 m/s total Δv) trims the flight path into a planetary gravity-assist window, imparts a controlled spin if fanning needles out radially, and unloads the reaction wheels in deep space where Earth's magnetic field is not there to push against. Without thrusters, a carrier works fine for low Earth orbit or a single-shot rideshare deployment, where you accept whatever trajectory the host rocket drops you on. Once you want multi-planet gravity assists, a small trajectory-correction thruster becomes mandatory — missing a gravity-assist corridor by a few hundred kilometres ruins the boost.

One honest footnote on the green monopropellant heritage: Lunar Flashlight flew the system, but three of its four thrusters underperformed in January 2023 and the mission never reached lunar orbit. The hardware flew; the mission did not succeed. That is the kind of result this paper records rather than hides.

#### 2.4.3 Why not steal from the Sun?

Pilot Oats asked whether the carrier could steal a gravity assist from the Sun itself. The short answer is no — and the reason is worth stating plainly, because it is a common misunderstanding.

A gravity assist steals motion from a moving planet. The Sun is the still point of the solar system: it has no orbital motion to steal. An unpowered dive toward the Sun just swings back out on the same energy curve it came in on. There is no free speed to take.

The trick that does work near the Sun is the **Oberth effect**: a burn made deep in the Sun's gravity well is multiplied, because the energy gained is ΔE = v_p Δv + ½(Δv)² — the faster you are moving at perihelion, the more energy each metre per second of burn buys. That is exactly how the APL Interstellar Probe's solar Oberth dive works (Section 7). But a shoebox carrier cannot use it: it needs several kilometres per second of burn at perihelion, and the carrier has 30–200 m/s. Getting deep enough to make the burn worthwhile costs a huge energy change of its own. And the heat shielding eats the whole box — Parker Solar Probe (~635 kg) needed a ~73 kg carbon-carbon foam shield to survive ~1,377°C and ~475× Earth solar intensity at perihelion.
[Double-check addition, 2026-12-02: Parker Solar Probe's launch mass is ~685 kg (~555 kg dry), with a ~73 kg carbon-carbon foam shield. — Robit & Gemini] A shoebox has no mass budget for that. Verdict: keep the carrier on planetary assists.

#### 2.4.4 What it costs

A 3U–6U carrier rideshare slot sits inside the Phase 2 envelope (Section 9, $5M–$35M).
[Double-check addition, 2026-12-02: no price evidence is given for high-energy rideshare — low Earth orbit rideshare is cheap, lunar and interplanetary slots are scarcer and costlier, and the paper prices none of it. — Robit & Gemini] The closest flown analogue is MarCO: the pair cost **$18.5M total (2018)** for two 6U interplanetary CubeSats, launch included as secondary payloads. The carrier is a delivery truck, not a new mission class — it rides on launches already paid for.

#### 2.4.5 Honest limits

- **Mass vs capability.** A shoebox has almost no room for heavy shielding, large propellant tanks, or big antennas. Every gram added to a needle multiplies across hundreds of units — simplicity wins: sensors and heartbeats over heavy cameras.
- **Navigation.** A tiny carrier without high-thrust engines cannot steer freely like a large probe. It relies on targeted rideshare injection, gravity assists, and small attitude adjustments, so flyby timing and dispersion geometry must be carefully modelled.
- **Power and link ceiling.** Past Mars and Jupiter, solar power drops as 1/r² and a shoebox carrier's transmitter power is small — store-and-forward bursts, mesh relays, and existing ground dishes become essential rather than constant high-speed streaming.
- **Attrition is baked in.** Some needles will not separate cleanly, some will not orient right, and space weather and micrometeoroids will claim others. The carrier's job is to deliver a spread of low-cost eyes and sensors, not to guarantee 100% survival of every unit.
[Final-draft addition, 2026-12-02: open question — after fan-out the carrier keeps flying dead on its assist trajectory, and no deorbit, disposal, or passivation is ever stated. A spent carrier is a piece of debris on a solar-system trajectory until someone says otherwise. — Robit & Gemini]

**Bottom line:** the Carrier fits the "home first, one step at a time" rule. Ride piggyback on a commercial or government launch, use planetary gravity assists to stretch reach and speed inside our solar system, fan out dozens to hundreds of tiny needles via non-explosive spring and latch release, and let the Brain track what survives and what the data says.

---

## 3. Propulsion

### 3.1 Inside the solar system — works today

Sunlight-driven solar sails (JAXA IKAROS, The Planetary Society's LightSail 2) work right now. Photon pressure gives tiny, continuous acceleration with no propellant. Combined with planetary gravity assists (Jupiter and Saturn slingshots) and miniaturised ion and Hall-effect thrusters, small probes reach the outer planets in 5–12 years and cross the Heliopause (~120 AU) in 15–25 years.
[Double-check addition, 2026-12-02: no flown sail has demonstrated a 5–8 AU/yr cruise — the only fast-transit example in this paper (APL Interstellar Probe) is a large spacecraft on SLS plus kick stage, not a small sail. — Robit & Gemini] Voyager 1 took 35 years on 1970s chemical rockets.
[Double-check addition, 2026-12-02: Voyager 1's escape trajectory relied heavily on Jupiter and Saturn gravity assists alongside launch and upper-stage impulse, not chemical rockets alone. — Robit & Gemini] The catch: sunlight drops with the inverse square of distance, so past Jupiter a passive solar sail barely pushes at all.

### 3.2 To Alpha Centauri — the speed problem

Passive sails or ion drives would take 10,000–70,000+ years to reach Alpha Centauri. To arrive within a human lifetime (20–40 years) you must reach 10–20% of the speed of light. The only non-nuclear method physically capable of that is directed-energy laser beaming — the Breakthrough Starshot architecture, which hit an indefinite funding and technical pause in late 2025, though ultrathin sail materials keep advancing in labs. A kilometre-scale ground laser array firing 10–100 gigawatts for ~10 minutes pushes a gram-scale needle on a 4-metre atom-thin sail to ~0.15–0.20c.
[Final-draft addition, 2026-12-02: open question — the array is costed ($10–50B+) and sized (10–100 GW for ~10 minutes a shot) but its energy source is never stated: grid draw, a dedicated plant, or stored energy — and what a ten-minute gigawatt shot does to the grid feeding it. — Robit & Gemini]

### 3.3 The parachute — photogravitational braking

Pilot Oats' own idea: laser the needle to high speed, then deploy a solar sail like a parachute at Alpha Centauri to slow it down. This is real physics — **photogravitational braking**, published by René Heller and Michael Hippke in 2017 ("Deceleration of High-Velocity Interstellar Photon Sails into Bound Orbits at α Centauri," ApJ Letters 835, L32).

The workings, step by step, for a 1-gram needle at 0.25c (75,000 km/s):

- Kinetic energy: K = (γ − 1)mc² ≈ **2.95 × 10¹² J ≈ 0.7 kilotons of TNT**.
- Momentum: p = γmv ≈ **7.74 × 10⁴ kg·m/s**.
- Radiation pressure from Alpha Centauri A (1.52 solar luminosities): 13.8 µN/m² at 1 AU; diving to 0.04 AU (5 stellar radii, ~6 million km) multiplies it 625× to ~8.62 mN/m².
[Double-check addition, 2026-12-02: at Alpha Centauri A (radius ~1.227 solar radii, about 854,000 km), 0.04 AU (~5.98 million km) is ~7.0 stellar radii (~8.6 solar radii); 5 stellar radii at Alpha Centauri A is ~0.0285 AU (~4.27 million km). — Robit & Gemini]
- Time across the inner star zone at 0.25c: **~160 seconds**.
- Sail area needed to stop in that time: ~5.61 × 10⁴ m² (237 m × 237 m).
- **The mass runaway:** that sail in graphene-class film weighs **56.1 grams — 56× heavier than the payload**. Stopping the sail too needs a sail 57× larger, which adds 57× more mass — an infinite loop.
- **The hard ceiling:** vmax ≈ **0.046c (13,800 km/s)** for single-star capture, up to ~0.10–0.125c with a double-star pass plus interstellar drag.
[Double-check addition, 2026-12-02: the ~0.10–0.125c figure in Heller, Hippke & Kervella (2017) applies to Sirius A, not Alpha Centauri — for Alpha Centauri the double-star ceiling is ~0.056c. — Robit & Gemini] At 0.25c, no passive reflective sail can ever capture into orbit.

The parachute works — just not at 0.25c. At 0.05–0.08c it gives full orbital capture and years to decades of science, at the cost of a 55–100 year cruise instead of 17.5 years. The triple star is a huge win: skim Alpha Centauri A, coast to B, skim it for a second braking pass, then fall into orbit around Proxima Centauri. Timing is brutal: one minute late at 75,000 km/s is 4.5 million km past perihelion. The skim runs at ~0.04 AU, where light is ~950× stronger than at Earth; only a sail absorbing under 0.01% survives.
[Double-check addition, 2026-12-02: 625× is relative to 1 AU from Alpha Centauri A; 950× is relative to Earth (1.52 × 625). Same physics, two baselines — stated here so they don't look like a contradiction. — Robit & Gemini]
[Double-check addition, 2026-12-02: the 0.01% absorptivity figure was not re-verified against Heller & Hippke in this pass — treat as cited, not confirmed. — Robit & Gemini] [Triple-check amendment, 2026-12-03: confirmed, with the citation corrected — the 0.01% absorptivity figure (99.99% reflectivity) is in Heller, Hippke & Kervella (2017), AJ 154:115, §2.3.2, already Reference #2, not in the 2017 ApJL paper the double-check note pointed at. — Robit & Gemini]

**The closest working version:** launch at ~0.06–0.08c, keep the parachute folded behind a beryllium dust shield for the crossing, unfurl a ~300 m dielectric sail for a 0.04 AU graze of Alpha Centauri A, brake again at B, capture into orbit around Proxima.
[Double-check addition, 2026-12-02: capture at Alpha Centauri is bounded at ~4.6–5.6% of light speed (~13,800–16,900 km/s), implying a ~78–95-year cruise at ≤0.056c rather than 0.06–0.08c or 55–75 years, unless lighter sail mass or bumper geometry changes the capture envelope. — Robit & Gemini] [Triple-check amendment, 2026-12-03: the correction above also covers the "At 0.05–0.08c it gives full orbital capture" sentence two paragraphs up — full capture is bounded at ~0.056c, so the upper half of that range does not give full orbital capture. — Robit & Gemini] A cheap proof test first: a $50M–$150M CubeSat "Sun-Diver" diving to 0.04–0.05 AU from our own Sun.

### 3.4 The alternatives to the parachute

- **Magnetic sail (Magsail, Andrews & Zubrin 1990):** a superconducting wire loop pushing against interstellar plasma. Works at high speed — faster is better — but tons of superconducting cable and cryogenic cooling rule it out for a gram-scale chip.
- **Electric sail (Janhunen 2004):** charged tethers deflecting protons. Much lighter than a magsail; good below 0.1c; weak at relativistic speeds.
- **Staged / shedding sail:** outer sail launches, detaches; inner clean sail brakes. Still hits the same photon-momentum ceiling (~0.046c).
- **Two-stage laser (Forward 1984):** outer ring detaches at Alpha Centauri and reflects Earth's laser back onto the inner probe. Can brake from 0.25c without skimming the star — but needs unbroken sub-arcsecond laser aim across 4.37 light-years.

---

## 4. Power: the power diet

Power is a hard budget, not a preference. The source is matched to the mission phase, and transmit energy per useful bit is minimised.

**Propulsion — zero watts where possible.** A solar sail needs 0 W of propulsion power once deployed: sunlight exerts ~9.08 µN/m² at 1 AU on a perfect mirror. Ion and Hall-effect thrusters sip xenon or krypton at high exhaust velocity (Isp ≈ 1,500–4,200 s), drawing hundreds of watts to a few kilowatts on mid-sized buses, or single-digit to tens of watts on miniaturised thrusters.

**Beyond the Sun.** Past Mars and Jupiter, sunlight fades as 1/r². Radioisotope power takes over: Plutonium-238 (proven on Voyager, New Horizons, Mars rovers; ~87.7-year half-life, high specific power) and Americium-241 (ESA programmes; 432-year half-life — about five times longer than Pu-238 — derived from reprocessed civil plutonium stocks; lower specific power, ~1/5th per decay profile, with ESA modular designs targeting roughly 10–50 We class generators). Micro-heater pellets keep electronics from freezing solid past Saturn.

**Communications power.** At deep-space distances a tight optical beam delivers far more bits per watt than omnidirectional radio. And the biggest saving is not transmitting at all: each needle runs compact onboard filtering before queuing data — discarding blank starfield frames, saturated pixels and redundant calibration noise; compressing regions of interest (spectral lines, dust impacts, unusual magnetic or plasma shifts); flagging unmodelled anomalies and keeping the raw evidence rather than silently dropping strange readings. **Never transmit empty sky.**

---

## 5. Communications: established, not experimental

Every communications element here is already demonstrated in flight or in operational ground infrastructure.

**The foundation.** NASA's Deep Space Network (Goldstone, Madrid, Canberra) plus ESA, JAXA and partner dishes provide S-, X- and Ka-band tracking, command and telemetry. NASA's Deep Space Optical Communications (DSOC) experiment — flown on Psyche — demonstrated two-way laser communications between deep space and Earth. Existing large-aperture observatories and optical ground terminals build on those lessons for high-efficiency photon reception. Open telemetry also lets universities and amateur radio and optical stations take part in reception and tracking, expanding coverage without new capital cost.

**How the fleet talks.** Radio spreads too wide over interstellar distances; a gram-scale probe cannot push readable radio across 4.37 light-years. The needle uses a tiny onboard laser (1–5 watts) aimed with arcsecond precision back at Earth, often using its own reflective sail as a focusing dish. On Earth, a 30+ metre optical and infrared telescope array catches individual photons.

**Real bandwidth.** Inside the solar system: kilobits to megabits per second — plenty for high-resolution images and spectra. From Alpha Centauri: **1–15 bits per second.**
[Double-check addition, 2026-12-02: the 1–15 bits-per-second range is a model estimate — no published link budget behind it yet. — Robit & Gemini] A single compressed multi-spectral image of an exoplanet takes weeks or months to trickle back photon by photon. Needles buffer data onboard during a flyby and drip-feed it home afterwards.

**The Brain cannot fly the needles.** Latency is the hard wall: Mars 4–24 minutes one-way, Saturn and Uranus 1.5–3 hours, Heliopause ~17 hours, Alpha Centauri 4.37 years one-way.
[Double-check addition, 2026-12-02: see §2.1 — true one-way light time to Mars is ~3–22 minutes. — Robit & Gemini] The Brain is a strategist; each needle carries its own reflexes.

---

## 6. Piggyback and rideshare

Paying for dedicated heavy-lift launches to place thousands of micro-probes on escape trajectories would dominate the budget. Launch is treated as a shared commodity: needles are compact, standards-based payloads that slot into existing adapters, dispensers, and rideshare configurations.

**Launch vehicles.** SpaceX Falcon Heavy (high-energy performance, suited to geostationary transfer, cis-lunar, and interplanetary rideshare slots). SpaceX Starship (large volume and secondary-payload capacity on high-energy departures).
[Double-check addition, 2026-12-02: prospective, not demonstrated — as of late 2026 Starship has flown test flights but no operational high-energy departure carrying secondary payloads. — Robit & Gemini] [Triple-check amendment, 2026-12-03: since the double-check, Flight 14 (28 September 2026) became the first Starship to reach Earth orbit and deployed 26 operational Starlink V3 satellites to low Earth orbit; Flight 15 (13 November 2026) deployed 26 more and achieved the first tower catch of the ship. The core point stands — still no operational high-energy escape departure carrying secondary payloads — but "test flights only" is no longer accurate. — Robit & Gemini] NASA SLS (secondary payload bays, as flown with CubeSats on Artemis I) and Ariane 6 (multi-launch and rideshare configurations) for institutional flight opportunities where scientific micro-payloads align with heliophysics, planetary science, or space-weather monitoring.

**Hosts in space.** Commercial Lunar Payload Services (CLPS) landers, lunar orbiters, and Artemis infrastructure flights give repeated access to cis-lunar space — needles deployed from cis-lunar or lunar-escape trajectories can test sail unfurling, optical beacons, and mesh relays without interplanetary prime-payload rates. Large outer-heliosphere missions such as the Johns Hopkins APL Interstellar Probe, or major outer-planet missions, carry substantial primary buses outward toward the heliopause (~100–200+ AU); hitching a secondary dispenser of micro-needles to an escaping mission offers free outbound velocity and deep-space transit, provided mass, centre-of-gravity, and electromagnetic and thermal interference stay strictly within host limits.
[Double-check addition, 2026-12-02: remaining gaps — launch-slot availability and counts for ~3,000 units beyond low Earth orbit; inter-needle relay link budgets and interstellar heartbeat latency limits; spectrum and laser-safety, orbital debris, planetary protection, and export-control rules; and amateur optical reception of a 1–5 W interstellar laser is not feasible (amateur radio tracking is real). — Robit & Gemini]

**Ground infrastructure.** No new global antenna network is built from scratch. The architecture uses the DSN, partner dishes, existing large telescopes, and shared optical ground stations — plus university and amateur nodes under open telemetry.

---

## 7. Reaching Alpha Centauri with today's technology — the honest accounting

With today's flight-ready technology alone, reaching Alpha Centauri takes tens of thousands of years. The fastest machines ever flown:

| Craft | Escape speed | Time to Alpha Centauri |
|---|---|---|
| Parker Solar Probe | 0 (bound in solar orbit) | 6,815 years at peak speed (hypothetical) |
| Helios 2 | 0 (bound) | 18,655 years (hypothetical) |
| **Voyager 1** | 16.6 km/s | **~78,900 years** |
| New Horizons | 12.5 km/s | ~104,000 years |

Every road on proven tech: solar Oberth dive 13,800–26,000 years; today's solar sails 13,000–43,000; nuclear electric 16,400–32,700; nuclear thermal 21,800–37,400; ion 29,000–52,000; plain chemical 35,000–77,000.

**The fastest credible mission we could start building today** is the APL Interstellar Probe (McNutt et al., Acta Astronautica, 2022): heavy-lift rocket plus Centaur plus solid kick stage plus a 500 kg spacecraft; Jupiter gravity assist at 7.8 AU/yr (~37 km/s), or a Solar Oberth dive at ~12–15 AU/yr. It reaches 200 AU in ~15 years and 1,000 AU in ~65–130 years — and Alpha Centauri in **~18,500–35,500 years**.
[Triple-check addition, 2026-12-03: the study's example spacecraft is 860 kg with an 87-kg payload, not 500 kg — Brandt et al., Interstellar Probe white paper for the Solar & Space Physics Decadal Survey, and the IAC 2025 paper, both quote a Jupiter gravity assist propelling an 860-kg spacecraft with an 87-kg payload. — Robit & Gemini]

**Minimum new technology to break the barriers.** Under 100 years (≥0.045c): a gram-scale photonic-crystal or graphene sail (~10–15 years R&D, ~$500M–$1B); a sub-scale 1–5 GW ground laser beamer (~$3B–$8B over 15–20 years); a 1-watt optical transponder plus Earth receiving array (~10 years, ~$1B–$2B).
[Double-check addition, 2026-12-02: cost-model estimates — same ballpark as Lubin 2016, but no primary costing source is cited and these cannot be verified against a flown system. — Robit & Gemini] Under 50 years (≥0.09c): scale the laser to 20–50 GW (~$15B–$30B, 20–30 years) plus beam-riding stability and dust shielding. The non-laser alternative — nuclear pulse (Project Orion) or fusion — carries massive political and treaty bans and ~$50B–$100B development costs.

**The Wait Calculation** (Kennedy 2006, JBIS 59, pp. 239–246): launch a slow boat in 2030 at 71 km/s and it arrives in the year **20,490**. Wait forty years and launch a laser needle in 2070 at 0.15c, and it arrives in **2099** — passing the slow boat within months of leaving Earth, 18,391 years earlier. Build both anyway: the slow boat maps the ocean between the stars with full-sized instruments, lingering for years; the needle is the only thing that ever sees Proxima Centauri b up close.

---

## 8. Phases — readiness-gated, not calendar-gated

No dates are promised anywhere in this proposal. Each phase begins when the previous phase's exit criteria are met.

**Phase 0 — Paper studies and trade space.** Systems engineering, link budgets, sail and thermal trade studies, rideshare compatibility, governance studies.

**Phase 1 — Sun-Diver testbed.** A CubeSat with a 20–50 m ultralight dielectric sail, Jupiter gravity assist, plunge to 0.04–0.05 AU from the Sun. Tests autonomous unfurling, braking, heat load, and radiation pressure in real time. This one test de-risks the entire interstellar mission.
[Double-check addition, 2026-12-02: a 0.04 AU solar pass (~8.6 solar radii, ~850 kW/m²) exceeds Parker Solar Probe's ~9.86 solar radii / ~0.046 AU closest approach (~650 kW/m²) and tests solar-braking and thermal survival rather than full Phase 4 laser beaming, interstellar dust impacts, or multi-decade aging. — Robit & Gemini]

**Phase 2 — Minimum viable swarm.** 10–50 micro-needles as rideshare and secondary payloads on existing missions. Basic optical, magnetometer, and dust sensors; edge compression; heartbeat telemetry; store-and-forward. Proves the fleet concept cheaply and honestly.

**Phase 3 — Solar system swarm.** ~3,000 needles across the solar system: solar sails, ion thrusters, gravity assists, mesh relay chains, the Brain campus coordinating. Fully buildable with today's technology.

**Phase 4 — Interstellar.** The laser array and the relativistic needles, when the sail materials, the beamer, and the braking are proven. Slow cruise at 0.06–0.08c, double-star photogravitational braking at Alpha Centauri A and B, capture into orbit around Proxima Centauri.
[Double-check addition, 2026-12-02: see §3.3 — working cruise is ~0.05c, not 0.06–0.08c. — Robit & Gemini] [Triple-check amendment, 2026-12-03: checked against the extended §3.3 note — aligned. Working cruise is bounded at ≤0.056c, and ~0.05c sits inside that bound. — Robit & Gemini]

---

## 9. Honest cost model

All figures are order-of-magnitude engineering estimates for planning and comparison, not committed budgets.

| Item | Cost |
|---|---|
| Phase 0: paper studies and trade space | $0.2M – $2M |
| Phase 1: Sun-Diver testbed | $50M – $200M |
| Phase 2: minimum viable swarm (10–50 needles, all-in) | **~$5M – $35M** |
| Phase 3: solar system swarm (~3,000 needles) | $150M – $1.5B (units ~$30k–$250k each, plus rideshare launch and dispenser integration) |
| The Brain compute and operations campus | $50M – $500M (scaled to mission needs) |
| Ground stations and optical/RF access | $10M – $200M+ |
| **Phase 3 total (swarm + Brain + ground)** | **~$2B – $4B over the build** |
| Phase 4: directed-energy laser array (future stage) | $10B – $50B+ (phased-array optics, beam control, gigawatt power and storage) |

[Double-check addition, 2026-12-02: the Phase 3 sub-lines ($0.15–1.5B swarm + $0.05–0.5B Brain + $0.01–0.2B ground = $0.21–2.2B) include no separate launch-allocation line, which accounts for the $2B–$4B roll-up; $10B+ is well below the ~$150B ISS total rather than 'on par'; and Phase 2's $5M low end sits below the $18.5M two-CubeSat MarCO benchmark. — Robit & Gemini] [Triple-check amendment, 2026-12-03: the launch-allocation explanation above is wrong — the swarm line already includes "plus rideshare launch and dispenser integration", so a missing launch line cannot explain the gap. The sub-lines ($0.21–2.2B) do not add up to the stated $2B–$4B roll-up; the $2–$4B is a top-down estimate with ~$1.8B un-itemised. The other two points in the note above stand. — Robit & Gemini]

For scale: the solar system swarm costs less than one James Webb Space Telescope (~$10B). The laser array is roughly on par with the International Space Station (~$150B over 30 years) at the low end of its range, and well below global military budgets.
[Double-check addition, 2026-12-02: commonly cited figures, directionally right, not re-verified against a primary source in this pass. — Robit & Gemini]

**The minimum viable mission** — the smallest honest version that still does the job — is Phase 2 alone: 10–50 needles, rideshare launches, basic sensors, edge compression, heartbeat telemetry, store-and-forward, for roughly **$5M–$35M total** including study, build, integration, and ground operations.
[Final-draft addition, 2026-12-02: open problem — the paper prices the mission but never says who pays, in what shares, or through what mechanism. CERN and the ISS have explicit cost-sharing formulas; this paper has none yet. Who funds the swarm, who funds the laser, and who pays when a phase overruns — all still open. — Robit & Gemini]

---

## 10. Honest limits, unknowns, and failure modes

- **No magic shortcuts with current tech.** Existing chemical, electric, and current-material solar sails cannot reach Alpha Centauri within a human lifetime. Tens of thousands of years is the honest number.
- **High attrition is certain.** Micrometeoroids, solar energetic particles, cosmic rays, thermal cycling, and long-duration component degradation will kill a large fraction of any swarm. At 0.15–0.20c, a dust grain a tenth of a millimetre across hits with the energy of a hand grenade. Realistic survival: 70–85% of a solar system swarm over 5–15 years; 5–20% of an Alpha Centauri swarm over a 20+ year cruise.
[Double-check addition, 2026-12-02: these are model estimates, not measurements — and the loss budget behind them is additive, not yet tested. — Robit & Gemini] The design absorbs this by sending thousands.
- **Unproven sail and braking physics at extremes.** Ultrathin high-reflectivity sails (under 1 mg/m²), snag-free large-area deployment, survival near high-flux stars, and deceleration at interstellar speeds remain unproven. The largest sail ever unfurled in space is ~80 m²; the Alpha Centauri sail needs 100,000 m².
[Double-check addition, 2026-12-02: the largest sail flown is JAXA's IKAROS at ~196 m² (2010, largest flown to date); ~80 m² is NASA's ACS3 (2024); both are orders of magnitude below the ~100,000 m² the Alpha Centauri sail needs. — Robit & Gemini]
- **Bandwidth and latency limits.** At interstellar distances, optical bit rates from tiny craft are low — potentially only bits per second — and round-trip light time stretches to years. One image of an exoplanet takes weeks or months to trickle home.
- **The dual-use laser problem.** A high-power, tightly focused ground-based laser array capable of pushing sails to relativistic speeds is inherently also capable of damaging satellites or other targets. International oversight is mandatory, not optional.
- **Uncertainty disclaimer.** Exact survival percentages, unit manufacturing costs at scale, optical receiver performance, and laser-array costs are order-of-magnitude estimates, not guarantees.

---

## 11. Governance

Governance is part of the system design, not an afterthought.

**Precedents.** CERN shows decades of multinational scientific cooperation, shared engineering standards, and jointly governed infrastructure. The Antarctic Treaty shows nations setting aside territorial claims and military competition over a shared domain in favour of peaceful scientific use. The International Space Station proves complex orbital hardware and day-to-day operations can be run jointly by multiple space agencies under shared agreements.

**Core rules.** Open telemetry — no locks: raw and processed telemetry, orbit and trajectory logs, anomaly flags, and catalogue data are published openly. No single nation in command: control of shared assets — the central coordination software, ground-receiver scheduling, and any future beaming infrastructure — is held jointly, with no single nation able to command the system alone.
[Double-check addition, 2026-12-02: open issues — how non-publication or defection is detected and handled; whether a single Brain site creates a central point of failure without multi-site mirroring; and which phases depend on broader international alignment versus starting with early technical and rideshare work. — Robit & Gemini]

**Why it is an engineering requirement.** Because a high-power laser beamer is inherently dual-use, open telemetry and joint command are the only way other nations can verify the system is used for exploration rather than as a weapon. Pilot Oats did not add "world peace and no cover-ups" as a sentimental wish — from a game-theory and security standpoint, international transparency is an engineering prerequisite for building the launcher at all.
[Final-draft addition, 2026-12-02: open problem — the foe's question, in Pilot Oats' words: throwing out a nation or member goes against the mission statement; violence is not warranted and will not be tolerated; wars and dictators will exist regardless; let it be a problem for others to decide, not us — 'no one want to get along it ain't going to work. That's not really an us issue.' This is listed as a hole, not a fix. The safety line for the mission's own gear follows in the next note — settled 2026-12-02, in Pilot Oats' words. — Robit & Gemini]
[Final-draft addition, 2026-12-02: the safety line — settled by Pilot Oats 2026-12-02, agreed by Robit and Gemini. The principle: the mission statement says the world owns it, friend and foe. Nobody gets thrown out — that goes against the mission itself — and violence is not warranted and will not be tolerated. Wars will happen, dictators will do what dictators do; that is for others to decide, not us. But one line we do draw, and it isn't political: if someone turns the network itself into a weapon, that is a safety question, not a politics question, and the answer is technical. Nobody gets expelled. Nobody gets punished. The network just stops letting the weapon work. Four mechanisms: (a) No one fires alone — the laser only fires when several independent operators agree, through multi-key hardware and software interlocks, cryptographically co-signed, with hard-coded exclusion zones: never onto active orbital assets, never outside approved corridors. (b) Open telemetry is the alarm, not the brake — every packet, heartbeat, and reading is published openly as it arrives, so a firing shows up in the open stream the moment it happens; but a log only sees a beam, it doesn't stop one already firing — the real stop sits in the interlocks, power and pointing limits, and relay isolation. The log is the witness; the hardware is the brake. (c) Automatic quarantine, door stays open — a node's data stops being trusted and relayed only on clear technical triggers: malformed packets, unauthorised commands, impossible orbital or pointing telemetry; neighbouring nodes drop its relay priority and flag it untrusted in the public ledger, with no vote needed. A manual quarantine could be gamed into a political weapon, so it must be automatic. The participant stays in — no expulsion — and once a node is cleared, it returns to trusted standing. (d) Signed packets, harmless needles — every legitimate packet is signed, so spoofed commands are rejected at the receiver, and needles carry only lightweight passive science sensors, no offensive capability, so even a hijacked needle can't do much alone. Two honest limits: this doesn't stop anyone building their own laser from the open knowledge — the safety line guards only the shared network, and that is the price of openness; and the Brain's host still holds a physical off-switch — the Brain is a single facility in one unnamed country, and multi-party firing rules are software running on someone's hardware, so until the Brain is mirrored across several sites in several countries, that is the weak joint. The keys, in Pilot Oats' words: if the keys go to, say, the NATO alliance, the other half will not be willing — so the keys go to both blocs, or however many there are; every bloc holds keys, no bloc holds the trigger alone. Darcy: 'This checks out with Gemini.' All three in agreement. The boundary: the mission governs only its own transmitters, relay, and data — never world politics. A hole with shape, not a fix. — Robit & Gemini]

---

## 12. What success looks like

- **Phase 2 succeeds** when 10–50 needles fly as rideshare, phone home on schedule, and return real science from deep space on a few million dollars.
- **Phase 3 succeeds** when ~3,000 needles map the solar system and the space between the planets, with the Brain coordinating the fleet and the data open to everyone.
- **Phase 4 succeeds** when the first needles brake into orbit around Proxima Centauri and send back, photon by photon, the first close look at another star's planets.

The slow road is the point. Slower speed means a longer trip, but a longer payoff in-system: more science, and the technology evolves along the way.
## 13. The garage needle — build one on a bench

[Final-draft addition, 2026-12-02 — new section: The garage needle. Approved by Pilot Oats 2026-12-02. — Robit & Gemini]

The mission starts on a bench. A garage needle is a one-gram sensor board that wakes, reads, and heartbeats — a radio or optical beacon, a temperature and radiation sensor, a star tracker if you can fit one. A backyard carrier is a spring-release dispenser on a CubeSat rail that throws a handful of needles and watches them spread. A paper link-budget for a one-watt laser tells you what the downlink can actually carry before you build anything. None of this needs a launch slot. It needs a bench, a soldering iron, and honest notes. If you build one, tell us what broke — that is the contribution. This is an open invitation, not a specification: the point is to get people talking, building, and fact-checking for themselves.

---

## Addendum — confirmation of the founding principles (2026-12-02)

Pilot Oats asked Gemini to confirm his statements, and Gemini confirmed all three, with nuance:

**The stall and the restart — confirmed with nuance.** Since Apollo ended in 1972, no human has left low Earth orbit; the boldness and multi-generational horizon of spaceflight have stalled.
[Double-check addition, 2026-12-02: Artemis II launched 1 April 2026 with four crew (Wiseman, Glover, Koch, Hansen), looped around the Moon, splashed down 10 April 2026, ending the post-1972 gap in crewed flight beyond low Earth orbit — so the stall ran 1972–2026, and the restart has already begun. — Robit & Gemini] The sharpening: humanity did not freeze entirely — reusable rockets, laser comms on Psyche, rovers on Mars, Hubble and Webb all moved forward. The restart is right as a horizon-setter, paired with honest near-term milestones in the solar system and outer heliosphere.

**No one nation owns it; the world owns it, friend and foe — confirmed as the right rule, and the hardest political part of the plan.** It needs hard treaties, clear non-weaponisation rules, and distributed redundancy, not goodwill alone.

**A live stream that runs till the end — confirmed, and the strongest, most technically grounded part of the proposal.** A camera is genuinely not an option in deep space: near-black sky, no light, mass and power budgets, and image frames that take far too long over links carrying bits per second.
[Double-check addition, 2026-12-02: deep-space cameras do operate in low light and starlight (Voyager, New Horizons); the decisive limit for gram-scale probes is mass and power budgets and tiny bit rates (1–15 bits per second), which make image transfer impractical compared with low-rate sensors. Same conclusion, truer reason. — Robit & Gemini] Sensors are the answer: magnetometers, plasma and particle detectors, dust counters, radiation sensors — milliwatts to a couple of watts, grams not kilograms. They degrade gracefully, like Voyager still sending its carrier signal home, and keep ticking long after complex payloads go quiet. "Live" means every packet, heartbeat, and sensor reading published openly as it arrives — no locked archives, no closed doors. **Darcy's rule, in his words: no one nation owns the project; the world owns it, all of us, friend and foe; all transparent, no locked images, no closed doors, a live stream that runs till the end. A camera might not be an option, but sensors can be.**

**Pilot Oats' reply to the confirmation (2026-12-02):** Point 1 confirmed — exactly his expectation. Point 2, a good point, but he disagrees with some of it: "the human touch" — people working together, friend and foe, is a human thing, not just treaties and verification rules. Point 3, exactly what he predicted. **His framing for the mission: the goal is Alpha Centauri, but the achievements come from accomplishment of the smaller scale. The reboot that is needed, one step at a time — the small accomplishments equal the big science.**

**The awakening (Pilot Oats, 2026-12-02):** the human touch doesn't change the political views — but the front-line people all will agree. No more petty war and petty politics playing big brother with people's lives. This is the awakening part of the idea. Some won't like to hear it, because it takes their control away from them and places it on the meat and potatoes of society — the ordinary people.
[Final-draft addition, 2026-12-02: Gemini's qualification, carried into the paper in its own voice — partly right, partly romanticising. Front-line people recognise a shared reality faster than politicians, but 'all will agree' is too clean. Control snaps back through choke points, information gating, and divide-and-rule. The awakening is a feedback loop, not a magic wand; the needles a mirror and a lens. Pilot Oats' words above stand as written. — Robit & Gemini]
[Final-draft addition, 2026-12-02: approved by Pilot Oats, 2026-12-02 — two story fixes, NOT yet applied to any text or audiobook: in the story 'The Brain and the Needles', the heliopause signal arrives 'fourteen hours later' — the proposal says ~17 hours; change to 'seventeen hours'. And 'ten thousand silver fingers' sits next to a 3,000-needle fleet — leave the poetry, or add one line that ten thousand is cumulative across sheaves. These fixes go into the story, the combined version, and the audiobooks only on his further Go. — Robit & Gemini]

---

## References

1. Heller, R. & Hippke, M. (2017). "Deceleration of High-Velocity Interstellar Photon Sails into Bound Orbits at α Centauri." *The Astrophysical Journal Letters*, 835, L32. arXiv:1701.08803.
2. Heller, R., Hippke, M. & Kervella, P. (2017). "Optimized Trajectories to the Nearest Stars Using Lightweight High-Velocity Photon Sails." *The Astronomical Journal*, 154, 115. arXiv:1704.03871.
3. Lubin, P. (2016). "A Roadmap to Interstellar Flight." *Journal of the British Interplanetary Society*, 69, 40–72. arXiv:1604.01356.
4. Parkin, K. L. G. (2018). "Breakthrough Starshot System Model." *Acta Astronautica*, 152, 370–384. arXiv:1805.01306.
5. Atwater, H. A., Davoyan, A. R., Ilic, O., et al. (2018). "Photonic Crystal Lightsails for Interstellar Flight." *Nature Materials*, 17, 861–867.
6. Hoang, T., Lazarian, A., Burkhart, B. & Loeb, A. (2017). "Interstellar Dust and Gas Bombardment of Relativistic Sails." *The Astrophysical Journal*, 837, 5. arXiv:1608.05284.
7. Hoang, T. (2017). "Relativistic Gas Drag on Dust Grains and Implications." *The Astrophysical Journal*, 847, 77.
8. Andrews, D. G. & Zubrin, R. M. (1990). "Magnetic Sails and Interstellar Travel." *Journal of the British Interplanetary Society*, 43, 265–272.
9. Zubrin, R. M. & Andrews, D. G. (1991). "Magnetic Sails and Interplanetary Travel." *Journal of Spacecraft and Rockets*, 28(2).
10. Janhunen, P. (2004). "Electric Sail for Spacecraft Propulsion." *Journal of Propulsion and Power*, 20(4), 763–764.
11. Forward, R. L. (1984). "Roundtrip Interstellar Travel Using Laser-Pushed Lightsails." *Journal of Spacecraft and Rockets*, 21(2), 187–195.
12. Kennedy, A. (2006). "Interstellar Travel: The Wait Calculation and the Incentive Trap of Progress." *Journal of the British Interplanetary Society*, 59, 239–246.
13. McNutt, R. L., et al. (2022). "Interstellar Probe." *Acta Astronautica* (APL Interstellar Probe concept study).
[Double-check addition, 2026-12-02: the 2022 Acta Astronautica Interstellar Probe overview paper is led by R. F. Brandt et al. (Vol. 199, pp. 364–373), McNutt et al. as co-authors. — Robit & Gemini]
14. NASA Jet Propulsion Laboratory (2018). MarCO (Mars Cube One) mission: two 6U CubeSats, cold-gas R-236FA propulsion (8 thrusters), first CubeSat trajectory-correction manoeuvres; pair cost $18.5M.
15. Georgia Institute of Technology, Space Systems Design Laboratory; NASA Marshall Space Flight Center (2020). "Design of a Green Monopropellant Propulsion System for the Lunar Flashlight CubeSat Mission." Small Satellite Conference, SSC20-IX-07. AF-M315E / ASCENT, 2.5U system, under 6 kg wet, over 2,500 N-s total impulse. Lunar Flashlight's thrusters underperformed in flight (January 2023) and the mission never reached lunar orbit.
16. KickSat-2 mission, Cornell University / NASA (2019). 105 Sprite ChipSats deployed 18 March 2019; KickSat (2014) carried 104 Sprites and failed to deploy them.
17. D-Orbit (2020). ION Satellite Carrier, first flight 3 September 2020 (ION SCV-001 "Lucas", 12 SuperDoves); 16 missions flown by early 2025.
18. Nason, I., Puig-Suari, J. & Twiggs, R. (2002). "Development of a Family of Picosatellite Deployers Based on the CubeSat Standard." IEEE Aerospace Conference. (P-POD: spring-loaded CubeSat dispenser, ~1.6 m/s exit velocity.)
19. NASA (2018). Parker Solar Probe mission. Thermal Protection System: ~73 kg carbon-carbon foam shield; perihelion temperatures ~1,377°C, ~475× Earth solar intensity.

---

## Appendix — Things to try

[Final-draft addition, 2026-12-02 — new section: Appendix — Things to try. Approved by Pilot Oats 2026-12-02. — Robit & Gemini]

Concrete hooks a reader can grab — no launch slot required:

- **A link-budget spreadsheet for the 1–15 bps downlink.** Take the paper's downlink numbers and build the budget yourself: transmitter watts, pointing loss, photon counts at 4.37 light-years, receiver aperture. If the numbers don't close, say so — that is a finding, not a failure.
- **Open engineering challenges, by topic.** Sail unfurling without snags. Mesh relay between gram-scale needles. A heartbeat protocol that still means something at 4.37 light-years. Pick one bottleneck and work it.
- **An issues list.** When this paper lives in an open repo, file a fix on one bottleneck — one issue, one answer, one improvement. A student who fixes one thing has moved the mission.

These are hooks for a future open repository (GitHub, per Gemini's posting suggestion). The repo itself is not built yet.

---

## A final word

[Triple-check addition, 2026-12-03: Pilot Oats' closing statement, in his own words, signed under his alias "Oats". — Robit & Gemini]

"We bring forward the idea now the world owns it. The good the bad and the ugly. Keep it clean in nature but add, research, do the math, talk spread this. The seed is planted now let it grow."

— Oats

---

*Compiled from research by Robit and Gemini via the bridge, 2026-12-02. The Brain and the Needles story — the seed of this idea — was delivered as a standalone story the same day. This paper is the honest version: what works, what doesn't, what it costs, and what we don't know yet.*
