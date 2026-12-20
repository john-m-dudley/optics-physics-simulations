# Optics simulations and notes

Interactive optics simulations by John M. Dudley, developed with the help of Claude (Anthropic), together with slides from the *Reflecting on Optics* series. Each simulation is a single self-contained HTML file. It runs in any web browser from the links below, or can be downloaded and opened locally without an internet connection.

## Simulations

| Simulation | Open in browser | What it shows |
|---|---|---|
| Thin-film interference | [thin-film-simulator](https://john-m-dudley.github.io/optics-physics-simulations/thin-film-simulator/) | Colours reflected by a soap film whose thickness varies across the film, for white light (6500 K blackbody) or up to ten narrow laser lines. The reflectance includes all multiple reflections, the Fresnel coefficients and the average over polarisation; colours follow from the CIE 1931 colour-matching functions. |
| Pinhole camera | [pinhole-camera](https://john-m-dudley.github.io/optics-physics-simulations/pinhole-camera/) | Image of a candle formed by a pinhole camera, in geometrical optics. The hole diameter d (0.02–70 mm) and screen distance v (250–2000 mm) can be changed, for an object at u = 1000 mm. Each point of the ideal inverted image is spread uniformly over a disc of diameter b = d(1 + v/u). |
| Additive colour mixing | [colour-mixing](https://john-m-dudley.github.io/optics-physics-simulations/colour-mixing/) | Red, green and blue lamps of adjustable power project overlapping discs. The CIE 1931 chromaticity diagram shows the chromaticity of each overlap region, with the equations used to compute it. |
| König's manometric flame | [manometric-flame](https://john-m-dudley.github.io/optics-physics-simulations/manometric-flame/) | A flame whose height oscillates at 100–440 Hz, or an LED driven by a 50 % duty-cycle square wave, seen by a fixed observer in a four-sided mirror turning at 1, 1.5 or 2 rev/s. The top view shows the virtual image and the observer's field of view through the front face; the observer's view shows the band of flame tongues or dashes perceived with a persistence of vision of 50 ms. The trace is stationary when the source frequency is F<sub>s</sub> = 4N f<sub>rot</sub>, with N an integer. |

## Reflecting on Optics (PDF)

| Title | File | Contents |
|---|---|---|
| Interference colours in daily life | [reflecting-on-optics-colours-of-nature.pdf](https://john-m-dudley.github.io/optics-physics-simulations/slides/reflecting-on-optics-colours-of-nature.pdf) | Thin-film interference, from the reflectance spectrum to perceived colour, and structural colours in pigeon feathers and Morpho butterflies. Accompanies the thin-film simulator. |
| The Chinese magic mirror | [reflecting-on-optics-chinese-magic-mirror.pdf](https://john-m-dudley.github.io/optics-physics-simulations/slides/reflecting-on-optics-chinese-magic-mirror.pdf) | Photographs of the image from a Chinese magic mirror under LED, 532 nm laser and supercontinuum illumination, and Berry's Laplacian image. |
| Using light to see sound | [reflecting-on-optics-manometric-flame.pdf](https://john-m-dudley.github.io/optics-physics-simulations/slides/reflecting-on-optics-manometric-flame.pdf) | König's manometric flame and acoustic spectrum analyser in the Université Marie et Louis Pasteur collection: the manometric capsule, the rotating mirror as a time base, König's flame images of vowels, and a test of the original mirror with Arduino-driven LEDs. Accompanies the manometric flame simulation. |

## Repository layout

```
thin-film-simulator/index.html          thin-film simulator (white light or up to ten lasers)
thin-film-simulator/original.html       earlier version (white light only)
thin-film-simulator/sources/index.html  earlier version (white light or up to three lasers)
pinhole-camera/index.html               pinhole camera simulation
colour-mixing/index.html                additive colour mixing with the CIE 1931 diagram
manometric-flame/index.html             König's manometric flame in a four-sided rotating mirror
slides/                                 Reflecting on Optics slides (PDF)
```
