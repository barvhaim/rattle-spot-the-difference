# Spot the difference

Two hands-on demos of why mathematically proven code matters: find the bug that tests miss, then compare a proven renderer (**Rattle**) with an unproven one (**Intel Embree**).

Live: https://barvhaim.github.io/rattle-spot-the-difference/

- **Find the bug:** test a small function, then let a checker try every input and add a promise that rules the bad ones out.
- **Compare:** drag the divider, zoom to 2× or 4× and pan.
- **Differences:** a per-pixel map of where the two renders disagree, computed in your browser.
- **Mini game:** guess which close-up came from the proven renderer.

The renders and benchmark figures come from the [Rattle repository](https://github.com/anthropics/rattle/tree/main/rattle/examples/ray_tracer) (Apache-2.0, © 2026 Anthropic PBC). This is an unofficial demo, not affiliated with Anthropic. See [NOTICE](NOTICE).

It's a single static page with no build step and no dependencies. To run it locally, serve the folder over HTTP (for example `python3 -m http.server`), because browsers block reading pixels from images opened as `file://`.
