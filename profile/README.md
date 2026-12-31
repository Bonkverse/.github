<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.png">
    <img src="./assets/banner-light.png" alt="Bonkverse — Tools, data and community for Bonk.io" width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://bonkverse.io/">Website</a> &nbsp;·&nbsp;
  <a href="https://editor.bonkverse.io/">Skin Editor</a> &nbsp;·&nbsp;
  <a href="https://replays.bonkverse.io/">Replays</a> &nbsp;·&nbsp;
  <a href="https://docs.bonkverse.io/">Docs</a> &nbsp;·&nbsp;
  <a href="https://discord.gg/2Zx7Cwhr4Z">Discord</a>
</p>

Bonkverse is an independent, community-driven ecosystem for Bonk.io. We build web experiences, creative tools, replay infrastructure, and developer resources that help players discover content, express themselves, and better understand the game.

## Explore the ecosystem

| Project | What it does |
| :--- | :--- |
| [Bonkverse](https://github.com/Bonkverse/bonkverse) | The core platform: skin discovery, player search, community data, and public APIs. |
| [Skin Editor](https://github.com/Bonkverse/skin-editor) | A browser-based avatar editor for creating and publishing custom skins. |
| [ReplayRenderer](https://github.com/Bonkverse/ReplayRenderer) | Interactive replay playback, thumbnails, and rendering. |
| [ReplayFetcher](https://github.com/Bonkverse/ReplayFetcher) | Replay collection, lossless compression, and persistent storage. |
| [Documentation](https://github.com/Bonkverse/docs) | Platform documentation, API guides, and engineering decisions. |
| [Bonkverse UI](https://github.com/Bonkverse/ui) | Shared design system, themes, and UI components. |

<details>
<summary><strong>More tools and integrations</strong></summary>

| Project | What it does |
| :--- | :--- |
| [ReplayDecoderTool](https://github.com/Bonkverse/ReplayDecoderTool) | Inspect and encode replay data. |
| [BonkverseMapDecoderTool](https://github.com/Bonkverse/BonkverseMapDecoderTool) | Map data decoding utilities. |
| [BonkverseExtension](https://github.com/Bonkverse/BonkverseExtension) | Browser extension for in-game tools and integrations. |
| [BonxBot](https://github.com/Bonkverse/BonxBot) | Discord community bot. |
| [BLSkinFetcher](https://github.com/Bonkverse/BLSkinFetcher) | Skin collection tooling. |

</details>

## How the pieces fit together

```mermaid
flowchart LR
    F["ReplayFetcher"] --> D[("Replay archive")]
    D --> R["ReplayRenderer"]
    E["Skin Editor"] --> B["Bonkverse platform"]
    R --> V["Replay experience"]
    U["Bonkverse UI"] -. shared interface .-> B
    U -. shared interface .-> V
    U -. shared interface .-> P["Documentation"]
```

The replay pipeline stores compressed replay data instead of video and renders playback on demand. The core platform uses Django and PostgreSQL, while React and Node.js power various browser experiences and tools. A shared design system keeps the sites visually consistent.

## Build with Bonkverse

- **Developers:** Start with the [documentation](https://docs.bonkverse.io/) and [developer portal](https://bonkverse.io/developers/) to discover the platform's APIs.
- **Contributors:** Choose a project above, read its README, and see the [contribution guidelines](../CONTRIBUTING.md).
- **Community:** Join the [Discord server](https://discord.gg/2Zx7Cwhr4Z) to share ideas, report feedback, or connect with other players.

---

<p align="center">
  <sub>Bonkverse is an independent fan project and is not affiliated with Bonk.io.</sub>
</p>
