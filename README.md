# Spot the difference

An interactive page comparing images from two ray tracers: **Rattle**'s, which comes with a computer-checked proof that it follows the physics of light, and **Intel Embree**, a widely used library with no proof.

Live: https://barvhaim.github.io/rattle-spot-the-difference/

- **Compare:** drag the divider, zoom to 2× or 4× and pan.
- **Differences:** a per-pixel map of where the two renders disagree, computed in your browser.
- **Mini game:** guess which close-up came from the proven renderer.

The renders and benchmark figures come from the [Rattle repository](https://github.com/anthropics/rattle/tree/main/rattle/examples/ray_tracer) (Apache-2.0, © 2026 Anthropic PBC). This is an unofficial demo, not affiliated with Anthropic. See [NOTICE](NOTICE).

It's a single static page with no build step and no dependencies. To run it locally, serve the folder over HTTP (for example `python3 -m http.server`), because browsers block reading pixels from images opened as `file://`.
