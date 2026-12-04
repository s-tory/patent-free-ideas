# 0000: Distributed Orbital Compute Satellite & Migratory Computing

- **ID**: 0000
- **Published**: 2026-12-01
- **Conceived**: 2026-11-27
- **Fields**: Space data centers / spacecraft thermal control / optical interconnects / distributed computing
- **License**: [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/) (public domain)
- **日本語**: [README.md](./README.md) / **简体中文**: [README_CN.md](./README_CN.md)

> This document is a defensive publication. Its purpose is to place the technical concepts below into the public domain as prior art. Anyone may implement, modify, and use them freely without permission or attribution.

## Representative drawing

![Representative drawing](./figure.svg)

FIG. 1: cross-section of satellite 100: sun-facing surface 10 (solar cell layer 11), insulation layer 30, radiator substrate 21 (radiating surface 20), distributed compute dies 40, opto-electronic interconnect 50, optical paths 51, vertical radiator fins 22, inter-satellite optical links 60. FIG. 2: constellation 200. A satellite about to enter eclipse hands its compute context to a sunlit satellite (60, 70) and sleeps through eclipse.

## Summary

A satellite that performs AI inference and training in orbit, in which:

1. the solar-cell sun-facing surface and the heat-radiating surface are separated by a thermal insulation layer;
2. compute dies are thinly tiled across the entire radiating surface, so they are cooled by passive radiation alone, with no liquid cooling loop;
3. the widely spaced dies are directly connected by a co-packaged optics (CPO) 2D mesh or torus; and
4. no large battery is carried. Just before entering eclipse, the satellite hands its compute context over an optical inter-satellite link to another satellite that is still in sunlight ("migratory computing").

## Background

The spread of generative AI has made power, cooling water, and land the limiting factors for terrestrial data centers. One proposed answer is to build data centers in space, where solar energy is steadily available. Conventional concepts place high-power terrestrial processors (GPUs etc.) together inside the satellite bus and use pumped liquid loops or large heat pipes to carry heat out to huge deployed radiator panels.

## Problems addressed

In vacuum, convection and conduction to the environment do not work. Heat can be rejected only by radiation, following the Stefan–Boltzmann law (P = εσA(T⁴ − T_env⁴)). At allowable semiconductor temperatures (roughly 60–80 °C) the radiative flux is low, and in LEO, with Earth infrared and albedo loading, the practical ceiling is about 400–500 W/m² (estimate. Derivation: one-sided emission at 70 °C (343 K) with emissivity 0.85 is σT⁴×ε ≈ 670 W/m²; a surface facing Earth absorbs Earth infrared (about 240 W/m²) and albedo, removing roughly 200 W/m². Not a measurement). Concentrating high-power-density chips in one place therefore causes:

1. **Heat-transport mass**: liquid loops, pumps, and heat spreaders that carry heat to the far end of the radiator are heavy and raise launch cost. The temperature gradient along the transport path lowers the radiator-tip temperature, and the T⁴ law makes efficiency drop sharply.
2. **Single point of failure**: a single micrometeoroid or debris puncture in the large-area coolant plumbing leaks coolant and disables the whole cooling system.
3. **Thermal fratricide**: if the back of the solar panel is simply used as the radiator, chip heat conducts into the cells, raises cell temperature, and lowers power output.
4. **Hinge reliability**: folding large structures for launch puts electrical and optical wiring across hinges, where bending fatigue and thermal cycling degrade it.
5. **Battery mass**: large secondary batteries needed to keep computing through eclipse dominate satellite mass, and deep charge cycling limits satellite life.

## Configuration

### A. Distributed flat-panel satellite (Embodiment 1)

Satellite 100 is a thin flat sheet or panel with two main faces: sun-facing surface 10 and radiating surface 20.

- **Sun-facing surface 10**: covered with solar cell layer 11 (multi-junction or thin-film cells). The satellite is attitude-controlled to point it at the sun. The cell layer also acts as a sunshade for the radiating side.
- **Radiating surface 20**: on the back side, always in shade and facing deep space or Earth. Radiator substrate 21 carries a high-emissivity coating (e.g., ε ≥ 0.85).
- **Insulation layer 30**: between the two faces. MLI, aerogel, or low-conductance spacers forming a vacuum gap. It blocks heat from flowing back into the cells. Power is delivered locally through minimal-cross-section power vias or low-conductance bus bars that penetrate the insulation.
- **Compute dies 40**: tiled on substrate 21 at roughly uniform density across the whole surface, never concentrated in one spot. Preferably a low-power, high perf-per-watt architecture that integrates on-chip SRAM and low-power memory (GDDR, LPDDR, etc.) rather than relying on hot 3D-stacked memory such as HBM. Each die's power is designed to stay at or below the radiative capacity of its share of the substrate (e.g., about 400 W/m²). Heat travels only millimeters to centimeters, and the whole radiating surface becomes a nearly isothermal radiator.
- **Opto-electronic interconnect 50**: CPO placed next to, or in the same package as, each die. Dies are tens of centimeters to meters apart, which breaks copper wiring on loss, drive power, and mass. Optical paths 51 (waveguides or fine optical fibers) connect the dies directly in a 2D mesh or 2D torus.
- **Degradation controller 41**: the mesh needs no aggregation switch ASIC. If cosmic-ray single-event upsets or debris impacts damage some dies or optical paths, the degradation controller in each die logically isolates the failed node and dynamically reroutes packets and the compute graph through healthy neighbors, so the satellite keeps running in a degraded mode.
- **Temperature-tolerant light sources and modulators**: because of large day/night temperature swings, prefer temperature-insensitive quantum-dot lasers and broadband Mach–Zehnder modulators over micro-ring resonators that need power-hungry tuning heaters.
- **Inter-satellite optical links (ISL) 60**: several on the outer edge of the satellite for free-space optical communication with other satellites. CPO 50 and ISL 60 share the same or a compatible protocol (e.g., a lightweight Ethernet-based protocol) or transparent optical switching, so on-board die-to-die traffic and satellite-to-satellite traffic form one logical wide-area mesh fabric.

### B. Vertical radiator fins (variant)

For higher compute density, radiator fins 22 may project roughly perpendicular from radiating surface 20, away from the sun-facing side. The fins can double as structural ribs (a spine) that stiffen the panel. In vacuum, however, closely packed fins radiate into each other (higher view factor) and add little effective area. So either use a single T-shaped fin, or, with several fins, choose a large spacing-to-height ratio W/H so that the radiative view factor between adjacent fins stays below a set value (e.g., 0.2).

### C. Battery-less migratory computing (Embodiment 2)

Several satellites 100 form a space compute constellation 200.

- No satellite carries a large secondary battery to run the compute dies through eclipse. Only a tiny capacitor or very small battery is carried for attitude control, keeping communications alive, and retaining memory state (effectively battery-less).
- **Migration controller 70** predicts, from orbit propagation and sun-sensor output, when the satellite will pass from sunlight into eclipse.
- A set time before entry (e.g., tens of seconds to a few minutes), it serializes the internal state of running inference or training tasks (Transformer KV cache, state-space model hidden state, checkpoints, pending token queues, etc.) and transfers it at high speed over ISL 60 to a neighboring satellite that is in sunlight.
- Once the receiver confirms that it has resumed the work, the sender cuts power to its compute dies, sleeps, and passes through eclipse.
- On returning to sunlight, when generated power exceeds a threshold, it restarts its dies and accepts tasks from other satellites that are about to enter eclipse.
- The computation keeps moving between satellites, following the sunlight, so the constellation provides continuous 24-hour compute without launching heavy batteries.

### D. Hinge-less formation flying and loosely coupled compute control (Embodiment 3)

- Each satellite is kept small enough to be stacked directly inside the launch fairing (e.g., flat units 1–4 m on a side), and mechanical deployment hinges are eliminated entirely.
- Many flat satellites fly in close formation and use ISL 60 to form a virtual, very large compute surface.
- Light, large-area panels are constantly perturbed in attitude and relative position by solar radiation pressure (the solar-sail effect) and residual atmospheric drag in LEO, so optical links can drop out briefly.
- The software layer therefore does not assume strict synchronization across all nodes (such as All-Reduce). It uses per-expert asynchronous routing in Mixture-of-Experts, pipeline parallelism, and latency-tolerant loosely coupled message passing.
- When a link dropout is detected, migration controller 70 and degradation controller 41 automatically fall back to detour routes on the inter-satellite mesh, absorbing physical attitude disturbances in the compute architecture.

### E. Further variants

The following variants may be combined with any of the embodiments above, and all are within the scope of this publication.

**E1. Integrated power / radiator / compute tile**
A section of solar cells on the sun-facing side, the section of radiator substrate directly behind it, one or a few compute dies mounted there, and a local DC-DC converter are integrated into one "tile" that consumes the power it generates on the spot. A satellite is built by tiling these units in rows and columns, removing long power buses. Each tile balances generation, radiative capacity, and consumption per unit area (e.g., 200–300 W/m² generated against 300–500 W/m² of radiative capacity). Tiles can be replaced, added, or isolated individually.

**E2. Radiator orientation**
A radiator facing Earth loses capacity to Earth infrared and albedo. While keeping the sun-facing side on the sun, the satellite may roll about the sun axis so that the radiator normal points away from Earth, or follow an attitude profile that maximizes the time the radiator views deep space over each orbit.

**E3. Temperature- and power-aware control**
Using each die's temperature sensor and each tile's generated power, the frequency, voltage, and number of active cores are varied per die (DVFS) and load is distributed so that the temperature across the radiating surface stays close to uniform. This includes moving tasks from hotter dies to cooler ones and placing work on the mesh to avoid radiator hot spots.

**E4. Cold management during eclipse**
Because the radiator cools quickly once compute stops in eclipse, use one or more of: (a) phase-change material (PCM) or added heat capacity on the insulation side to slow cooling; (b) keep some dies running at minimal power from the small capacitor to stay warm; (c) raise load just before eclipse to store heat, then sleep; (d) choose dies and packaging that tolerate low-temperature operation and storage.

**E5. Early and continuous handover**
Instead of bulk-transferring everything just before eclipse, continuously replicate compute state (KV-cache deltas, checkpoint deltas, hidden states) to candidate receivers while still in sunlight, so only the remaining delta is sent at eclipse entry. Several candidate receivers may be kept for redundancy. If the state is too large, new requests may be steered to sunlit satellites while existing sessions finish naturally (draining).

**E6. Other handover targets**
The receiver need not be a sunlit satellite in the same group. It may be (a) a satellite in another orbital plane, (b) a relay satellite in a higher orbit, (c) a ground station or terrestrial cloud, or (d) the satellite's own non-volatile memory (MRAM, flash, etc.), with the satellite resuming the work itself after returning to sunlight.

**E7. Combination with orbit choice**
The constellation may mainly use orbits with little or no eclipse, such as a dawn-dusk sun-synchronous orbit, and use this handover only for the short seasonal eclipses. Orbital planes may be phased so that enough satellites are in sunlight at every moment.

**E8. Workload scheduling**
Tasks with small handover cost (batch inference, stateless inference, short requests) are assigned preferentially to satellites close to eclipse entry, and tasks with large state (long-context inference, training) to satellites with long remaining sunlight. Each satellite's remaining sunlit time is an input to the scheduler.

**E9. Radiation tolerance**
Use ECC on die memory and triple modular redundancy (TMR) on critical control logic, and use the panel itself (cell layer, insulation, radiator substrate) as radiation shielding. Results may also be cross-checked by redundant execution on neighboring dies.

**E10. Alternative in-panel optical links**
Instead of waveguides or fibers, dies within a panel may be connected by short free-space optical beams along the radiating surface, or by planar optical waveguide sheets.

**E11. Example numeric ranges**
Radiator emissivity 0.75–0.95. Compute areal density 100–600 W/m². Satellite side length 0.5–10 m, thickness 1–50 cm. Handover starts 1 second to 10 minutes before eclipse entry. Upper limit on view factor between adjacent fins 0.05–0.3. Die spacing 1 cm to 2 m.

## Method (in-orbit distributed computing)

1. Supply power generated on each satellite's sun-facing surface to the compute dies distributed across the whole radiating surface on the opposite side of the insulation layer, and compute while cooling them by passive radiation from that surface.
2. Within each satellite, exchange data between the dies over the opto-electronic interconnect mesh.
3. Hand the compute context over the inter-satellite optical link from a first satellite that is moving from sunlight into eclipse to a second satellite that remains in sunlight.
4. After the handover completes, suspend computation on the first satellite and continue it on the second.

## Effects

- Because the heat sources themselves are spread thinly across the whole radiator, heavy liquid loops and heat spreaders are unnecessary, and the risk of losing the whole cooling system to a single debris puncture is eliminated in principle.
- Connecting distant dies with a CPO mesh instead of copper greatly cuts wiring mass and transmission loss, and mesh rerouting tolerates partial radiation-induced failures.
- Handing compute across eclipse removes the need for large batteries and greatly raises compute per launched mass (FLOPS/kg).

## Disclosed technical features (scope of this defensive publication)

Each of the following is intended to be disclosed both on its own and in any combination.

1. A space compute satellite having a sun-facing surface with a solar cell layer, an opposite radiating surface, and an insulation layer between them, with multiple compute dies spaced apart across the entire radiating surface and cooled by passive radiation without active liquid circulation.
2. Optically connecting those dies in a 2D mesh or torus with an opto-electronic (co-packaged optics) interconnect.
3. Placing inter-satellite optical links on the outer edge or ends of the radiating surface.
4. Radiator fins projecting roughly perpendicular from the radiating surface, where, with several fins, the spacing is set relative to fin height so that the radiative view factor between adjacent fins is at or below a set value; and using the fins as structural ribs.
5. Degradation control in which dies talk directly to neighbors without an external aggregation switch, and compute tasks and routes are dynamically reconfigured around radiation-induced failed nodes.
6. Using light sources tolerant of wavelength drift (e.g., quantum-dot lasers) and tuning-free or broadband modulators (e.g., Mach–Zehnder modulators).
7. Unifying on-board die-to-die optical links and inter-satellite optical links through a common protocol or transparent optical switching, treated as one mesh fabric.
8. A space compute constellation without large secondary batteries that computes only in sunlight and, before entering eclipse, transfers the internal state or context of running work (KV cache, hidden state, checkpoints, pending queues, etc.) over inter-satellite optical links to another satellite in sunlight, then suspends itself (migratory computing).
9. Hinge-less, single-flat-panel satellites flying in formation, with asynchronous, loosely coupled compute control that continues computation and transfer over alternate inter-satellite mesh routes when links drop out or degrade because of relative attitude changes from solar radiation pressure or residual drag.
10. An in-orbit distributed computing method comprising steps 1–4 above.
11. Building the satellite from tiles that integrate a solar-cell section, a radiator section, compute dies, and a local power converter, balancing generation and consumption per tile (E1).
12. Attitude control that increases the time the radiator views deep space, and per-die DVFS and load distribution to keep the radiator isothermal (E2, E3).
13. Cold management during eclipse (PCM, keep-warm operation, pre-eclipse heat storage) (E4).
14. Continuous replication of compute state while in sunlight, multiple candidate receivers, draining, and handover to other orbital planes, relay satellites, the ground, or the satellite's own non-volatile memory (E5, E6).
15. Combination with low-eclipse orbits, and workload assignment using remaining sunlit time as input (E7, E8).

## Applications

AI inference infrastructure in space, real-time in-orbit edge processing of satellite observation data, and low-environmental-impact global computing infrastructure.

## Reference numerals

| No. | Element |
| :--- | :--- |
| 10 | Sun-facing surface |
| 11 | Solar cell layer |
| 20 | Radiating surface |
| 21 | Radiator substrate |
| 22 | Vertical radiator fin |
| 30 | Insulation layer |
| 40 | Compute die |
| 41 | Degradation controller |
| 50 | Opto-electronic interconnect |
| 51 | Optical path |
| 60 | Inter-satellite optical link (ISL) |
| 70 | Migration controller |
| 100 | Distributed orbital compute satellite |
| 200 | Space compute constellation system |

## License

This document is dedicated to the public domain under [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/).
