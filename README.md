# Hi, I'm Auguste

I'm a computational geometer and postdoc at **LORIA / Inria Nancy-Grand Est**, France. I turn geometry algorithms into open-source software.

[Website](https://augustegezalyan.netlify.app) · [LinkedIn](https://linkedin.com/in/augustelovesmath) · [Email](mailto:oxnar.ag@gmail.com)

## Open-source contributions

**[rgeometry](https://github.com/rgeometry/rgeometry)** · Rust geometry library · [14 merged PRs](https://github.com/rgeometry/rgeometry/pulls?q=is%3Apr+author%3AOtcavo+is%3Amerged)
- Delaunay triangulation on a half-edge structure ([#260](https://github.com/rgeometry/rgeometry/pull/260), [#261](https://github.com/rgeometry/rgeometry/pull/261))
- Minimum enclosing ball, closest pair, rotating calipers, convex polygon clipping and monotone chain hull
- Point location in polygons with holes ([#255](https://github.com/rgeometry/rgeometry/pull/255))

**[apfp](https://github.com/rgeometry/apfp)** · Exact geometric predicates in Rust · [2 merged PRs](https://github.com/rgeometry/apfp/pulls?q=is%3Apr+author%3AOtcavo+is%3Amerged)
- Moved the slow exact stages out of the fast path ([#28](https://github.com/rgeometry/apfp/pull/28))
- Added an exact `i128` shortcut for incircle tests ([#29](https://github.com/rgeometry/apfp/pull/29))

**[Ipe](https://github.com/otfried/ipe)** · Drawing editor for geometry figures · [7 merged PRs](https://github.com/otfried/ipe/pulls?q=is%3Apr+author%3AOtcavo+is%3Amerged)
- Hexagonal and polar grids, Steiner ellipses and polyline splitting
- Symbol previews, picking properties from groups, and a macOS LaTeX path fix

**[Meridian 59](https://github.com/Meridian59/Meridian59)** · Open-source online RPG · [3 merged PRs](https://github.com/Meridian59/Meridian59/pulls?q=is%3Apr+author%3AOtcavo+is%3Amerged)
- Fixed gauntlets vanishing under robes, a graphics gap dating back to ~1996 ([#1553](https://github.com/Meridian59/Meridian59/pull/1553))
  - Extracted the art from the game's own binary sprite format, worked out from its source code
  - Algorithmically fitted gauntlets over the robes' hands across ~300 frames in four sprite sets, then retouched them by hand
- Book and coin sound effects ([#1657](https://github.com/Meridian59/Meridian59/pull/1657), [#1658](https://github.com/Meridian59/Meridian59/pull/1658))

## Also building

- **Hyperbolic surfaces** *(private repo for now)*: C++ software for [CGAL](https://www.cgal.org), built at Inria
- **[Ipelets-Full-Library](https://github.com/Otcavo/Ipelets-Full-Library):** ipelets from three SoCG Media papers (2024–2026)
- **War of the Wormholes: Janitor Duty:** a game on Steam, for which I wrote all the game logic

## Research and teaching

- Ph.D. from the University of Maryland on the Funk and Hilbert metrics, with 11 peer-reviewed papers
- Solved the previously open distance and diameter problems on hyperbolic surfaces (arXiv, 2026)
- Led 7 student research teams (44 students), and all 7 projects were published

**Mostly using:** C++ · Rust · Lua · Python
