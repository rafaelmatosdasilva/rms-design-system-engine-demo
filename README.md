# rms-design-system-engine demo

The live control center of [rms-design-system-engine](https://github.com/rafaelmatosdasilva/rms-design-system-engine), built from an example design system: the RMS DS, as it is in Figma and in its code ([rms-ds-figma-plugins](https://github.com/rafaelmatosdasilva/rms-ds-figma-plugins)).

**See it:** https://rafaelmatosdasilva.github.io/rms-design-system-engine-demo/

This repository holds no engine and no design system. Its one workflow, [control-center.yml](.github/workflows/control-center.yml), checks out the newest engine, the design system and its products, adds the demo's two themes, builds the control center, checks the page and publishes it on GitHub Pages.

**Themes.** Besides the system's own, the page's Theme switch (Standard, the system's own) has Classic and Retro ([brands/](brands)): each a stylesheet of values on the system's own variables (its neutrals, accent, corners, type), read by the engine as brands (`--brands-css`). They change every preview, Identity and the Tokens page, never the page around them, and are added to the build's copy only. It runs on every commit here, when started by hand after an engine change, and every ten minutes when the engine, the design system or a product has a commit the published page was not built from.

**The engine's README pictures.** [readme-pictures.yml](.github/workflows/readme-pictures.yml) takes the pictures the engine's README opens on ([readme/](readme), what to take in [shots.json](readme/shots.json)) from each full page this repository publishes, and proposes them only when their pixels changed, in a pull request it merges itself.

Keeping the example apart keeps the engine general: a fork or an install of the engine carries no example design system with it.
