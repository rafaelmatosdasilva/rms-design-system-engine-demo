# rms-design-system-engine demo

The live control center of [rms-design-system-engine](https://github.com/rafaelmatosdasilva/rms-design-system-engine), built from an example design system: the RMS DS, as it is in Figma and in its code ([rms-ds-figma-plugins](https://github.com/rafaelmatosdasilva/rms-ds-figma-plugins)).

**See it:** https://rafaelmatosdasilva.github.io/rms-design-system-engine-demo/

This repository holds no engine and no design system. Its one workflow, [control-center.yml](.github/workflows/control-center.yml), checks out the newest engine, the design system and its products, builds the control center, checks the page and publishes it on GitHub Pages.

**Themes.** Classic and Retro are themes of the design system, made in the control center's theme editor: each extends Standard and gives some of its tokens another value (its neutrals, accent, corners, type). They are kept with the design system ([themes/](https://github.com/rafaelmatosdasilva/rms-ds-figma-plugins/tree/main/themes)) and chosen in the page's Theme menu.

**When it runs.** It runs on every commit here, when started by hand after an engine change, and every ten minutes when the engine, the design system or a product has a commit the published page was not built from.

**The engine's README pictures.** [readme-pictures.yml](.github/workflows/readme-pictures.yml) takes the pictures the engine's README opens on ([readme/](readme), what to take in [shots.json](readme/shots.json)) from each full page this repository publishes, and proposes them only when their pixels changed, in a pull request it merges itself.

Keeping the example apart keeps the engine general: a fork or an install of the engine carries no example design system with it.
