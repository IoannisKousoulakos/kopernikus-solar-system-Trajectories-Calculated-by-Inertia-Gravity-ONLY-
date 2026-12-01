# The Kopernikus Solar System — Kousoulakos Model of Kosmology (3D WebGL)

[![DOI](https://zenodo.org)](https://doi.org)

An interactive, real-time 3D WebGL simulation of our Solar System governed exclusively by the **Kousoulakos Model of Kosmology** (*v2.5-SPACE*), eliminating Newtonian point-mass constants ($G$) and relativistic spacetime curvature in favor of nucleon-stream mechanics.

👉 **Live Interactive Demo:** [https://github.io](https://github.io)

---

## Theoretical Foundation

### 1. Sovereign Gravity Formula 
α=K⋅(  Ξ⋅N source / 4πr²)

Where:
Symbol	        Meaning	             Value	             Units

α	Macroscopic acceleration of the target body	—	m/s²
K	Subatomic transfer constant (nucleon cross-section)	1.00000 × 10⁻²⁸	m²/nucleon (1 Barn)
Ξ	Statistical nucleon emission rate	1.39132 × 10⁻⁸	particles/(nucleon·s)
N_source	Total nucleon count of the emitting body	—	nucleons
r	Distance from the source's center	—	m
4π r²	Spherical dilution surface (Law 5)	—	m²




---

## Simulation Features
* **Pure Models Laws  Orbital Engine:** Real-time calculation of nucleon count ($N$), orbital distance ($r$ in AU), instantaneous orbital speed ($v$), SGF acceleration (α), Entropion flux ($\Phi_\Xi$), sidereal rotation, and true axial tilts.
* **High-Poly 3D WebGL Rendering:**
  * **501,024-triangle** animated plasma Sun with multi-layer solar corona.
  * **All 8 Major Planets + 5 Dwarf Planets** (Mercury, Venus, Earth with animated clouds & city nightlights, Mars, Ceres, Jupiter, Saturn with alpha-blended tilted rings, Uranus rolling at $97.77^\circ$, Neptune, Pluto, triaxial ellipsoid Haumea, Makemake, and Eris).
  * **14 Major Moons** (Moon, Phobos, Deimos, Io, Europa, Ganymede, Callisto, Enceladus, Titan, Rhea, Titania, Oberon, Triton, Charon).
  * **20,160-triangle** cratered 3D Main Belt asteroids (with Kirkwood gaps) and icy Kuiper Belt objects ($30\text{–}50\ \text{AU}$).
* **Multilingual Interface:** Instant switching across **11 languages** (`EN`, `EL`, `ES`, `FR`, `DE`, `IT`, `PT`, `RU`, `ZH`, `JA`, `AR`) plus Fullscreen cinema mode.

---

## Controls
* **Left-Click + Drag:** Orbit camera in 3D space.
* **Mouse Wheel:** Smooth zoom from close-up planetary surface views out to the full outer Kuiper Belt.
* **Click Any Planet Button or 3D Floating Label:** Lock camera tracking onto that body and display live Law 9 telemetry.
* **Time Step Slider:** Adjust simulation speed (`0.001` to `2.0` days/frame).
* **Body Scale Slider:** Adjust planetary scale (`1.0x` to `8.0x`) while keeping the Sun steady.

---

## Citation
> **Kousoulakos, Ioannis** (2026). *THE KOUSOULAKOS MODEL OF COSMOLOGY (UNIVERSE) — A Sovereign Non-Cyclic Mechanical Blueprint of the Macro-Universe*. Zenodo. DOI: [10.5281/zenodo.24435912](https://doi.org)
