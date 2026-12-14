# ☀️ Sunshine Logger · Compteur de soleil

[Lire en français](README.fr.md)

**When does sunlight actually reach this spot?**

A **TRM Open Hardware Studio** project from [The Rebel Marketer](https://therebelmarketer.jlkreiss.com). We publish the designs, tests and their limits so others can check and improve them.

> **The idea:** Set it where you’d like to put a plant or drink your coffee. The log shows when the sun reaches that exact spot, not just whether the sky is clear. Example: **10:20–11:45 · 1 h 25 min** (illustration, not a reading).

**Current status: unbuilt v0.4 bench.** The software records two raw channels as CSV over USB. The screen, weekly log and automatic detection are not implemented. Seven simulated-bus tests passed. No test has been done behind a real window.

## Explore the bench

- [Wiring and acquisition](BENCH.md): two matched VEML7700 sensors, a Pico and a small shade disc.
- [MicroPython program](main.py) and [tests](test_main.py): two raw channels, no camera or cloud.
- [Workshop test sheet](WINDOW-TEST.md): diffuse light, an observed direct beam and a reflection. The question is whether contrast can separate them behind a real window. If not, the result is indeterminate.

## Licences

- Optics and wiring: [CERN-OHL-S-2.0](LICENSE-CERN-OHL-S-2.0.txt).
- Documentation and test sheet: [CC BY-SA 4.0](LICENSE-CC-BY-SA-4.0.txt).
- Software and tests: [MIT](LICENSE-MIT.txt).

[Explore The Rebel Marketer](https://therebelmarketer.jlkreiss.com) · [Also from the Studio: Vibration Compass](https://github.com/jlkreiss/vibration-compass)
