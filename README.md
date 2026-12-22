# Manuscript

An incremental game about writing. Press a typewriter key for letters, spend them on words, and work up through sentences, paragraphs, pages and chapters, each producing the one below it. Then publish, and start again stronger.

**[Play it](https://manuscript-psi.vercel.app)**

![The opening screen of Manuscript](docs/images/start.png)

- Six production tiers, six upgrades and 25 achievements
- A prestige system that makes each run longer than the last
- Offline progress, autosave, and save export and import
- Dark and light themes, with reduced-motion support

It's three files of plain HTML, CSS and JavaScript, with no build step or dependencies. Simulation is separate from rendering, and every balance number lives in one `CONFIG` object at the top of `game.js`.

To run it, open `index.html`. The rules and balance are in [SPEC.md](SPEC.md).
