# Optics simulations and notes

Interactive optics simulations by John M. Dudley, developed with the help of Claude (Anthropic), together with slides from the *Reflecting on Optics* series. Each simulation is a single self-contained HTML file. It runs in any web browser from the links below, or can be downloaded and opened locally without an internet connection.

## Simulations

| Simulation | Open in browser | What it shows |
|---|---|---|
| Thin-film interference | [thin-film-simulator](https://john-m-dudley.github.io/thin-film-simulator/) | Colours reflected by a soap film whose thickness varies across the film, for white light (6500 K blackbody) or up to ten narrow laser lines. The reflectance includes all multiple reflections, the Fresnel coefficients and the average over polarisation; colours follow from the CIE 1931 colour-matching functions. |
| Pinhole camera | [pinhole-camera](https://john-m-dudley.github.io/thin-film-simulator/pinhole-camera/) | Image of a candle formed by a pinhole camera, in geometrical optics. The hole diameter d (0.02–50 mm) and screen distance v (250–2000 mm) can be changed, for an object at u = 1000 mm. Each point of the ideal inverted image is spread uniformly over a disc of diameter b = d(1 + v/u). |
| Additive colour mixing | [colour-mixing](https://john-m-dudley.github.io/thin-film-simulator/colour-mixing/) | Red, green and blue lamps of adjustable power project overlapping discs. The CIE 1931 chromaticity diagram shows the chromaticity of each overlap region, with the equations used to compute it. |

Two earlier versions of the thin-film simulator are kept: [original.html](https://john-m-dudley.github.io/thin-film-simulator/original.html) (white light only) and [sources](https://john-m-dudley.github.io/thin-film-simulator/sources/) (white light or up to three lasers).

## Reflecting on Optics (PDF)

| Title | File | Contents |
|---|---|---|
| Interference colours in daily life | [reflecting-on-optics-colours-of-nature.pdf](https://john-m-dudley.github.io/thin-film-simulator/slides/reflecting-on-optics-colours-of-nature.pdf) | Thin-film interference, from the reflectance spectrum to perceived colour, and structural colours in pigeon feathers and Morpho butterflies. Accompanies the thin-film simulator. |
| The Chinese magic mirror | [reflecting-on-optics-chinese-magic-mirror.pdf](https://john-m-dudley.github.io/thin-film-simulator/slides/reflecting-on-optics-chinese-magic-mirror.pdf) | Photographs of the image from a Chinese magic mirror under LED, 532 nm laser and supercontinuum illumination, and Berry's Laplacian image. |

## Repository layout

```
index.html                 thin-film simulator (white light or up to ten lasers)
original.html              earlier version (white light only)
sources/index.html         earlier version (white light or up to three lasers)
pinhole-camera/index.html  pinhole camera simulation
colour-mixing/index.html   additive colour mixing with the CIE 1931 diagram
slides/                    Reflecting on Optics slides (PDF)
```
