# Neon Fabry-Pérot

Interactive Fabry‑Pérot interferometer visualizer — multiple reflections between two partially silvered mirrors produce sharp transmission fringes.

The Fabry‑Pérot cavity acts as a frequency filter: transmitted intensity peaks when round‑trip phase is an integer multiple of 2π. The finesse ℱ = π√R/(1−R) determines peak sharpness. This tool plots the Airy transmission curve as you adjust cavity spacing d, mirror reflectivity R, and wavelength λ.

Controls:
- **Spacing (d)** — mirror separation (pixel units)
- **Reflectivity (R)** — mirror reflectivity (0.1–0.99)
- **Wavelength λ** — input wavelength
- **Glow** — neon bloom
- **Color mode** — three neon palettes
- **Reset** — restore defaults
- **Pause/Resume**

Stats show FSR (free spectral range) and FWHM (full width at half maximum).

---

Built with vanilla HTML/CSS/JS — Canvas 2D Airy function plot with schematic.

Live demo: https://kiloooai.github.io/neon-fabry-perot/
