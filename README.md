# Kiyoame

![Kiyoame](media/poster.jpg)

**Kiyoame** is an independently developed open-world rhythm game set in a fictional Japanese coastal city. Built with Unity 6 and the Universal Render Pipeline (URP), it combines urban exploration, railway travel, narrative progression and a trackless, two-layer rhythm system.

The current Unity prototype includes a navigable city, a railway network, district discovery, story interactions and an integrated rhythm mode. This repository documents the project and contains an earlier browser implementation of the rhythm system and its chart editor.

[December 2026 MV (1440p)](https://github.com/buchunneku-dot/kiyoame-demo/releases/tag/v0.4-mv) · [Browser rhythm prototype](https://buchunneku-dot.github.io/kiyoame-demo/) · [Chart editor](https://buchunneku-dot.github.io/kiyoame-demo/play/editor.html)

## World and exploration

Kiyoame is built around a harbour town of approximately 470 × 420 m, within a world map of roughly 1 × 1 km. The city extends into hills, villages, farmland and coastal infrastructure.

- **Six railway districts and 34 passenger stations:** elevated, underground and surface routes connect the city and its surroundings. Players board trains, travel between stations and alight to explore new areas.
- **2,875 planned building lots:** streets, parcels and neighbourhood layouts follow the coastline, river and terrain. The world includes shopping streets, narrow residential lanes, bridges, expressways and rural settlements.
- **Progressive discovery:** the story opens access to new districts. Alighting or visiting a station reveals its surrounding streets; simply passing through does not unlock the area.
- **Navigation:** a live minimap and city map provide route guidance across streets, pavements, station stairs and transfers.
- **Presentation:** a custom toon shader, changing daylight and weather, left-hand road traffic, working trains and district-specific ambient soundscapes establish the visual and acoustic character of the city.

### December 2026 in-engine screenshots

| | | |
|---|---|---|
| [![Harbour city and railway network](media/2026-12/bay-aerial.jpg)](media/2026-12/bay-aerial.jpg)<br>Harbour city and railway network | [![City skyline at sunset](media/2026-12/central-sunset.jpg)](media/2026-12/central-sunset.jpg)<br>City skyline at sunset | [![Waterfront and elevated infrastructure](media/2026-12/harbour-quay.jpg)](media/2026-12/harbour-quay.jpg)<br>Waterfront and elevated infrastructure |
| [![Brick quarter and clock tower](media/2026-12/brick-clock.jpg)](media/2026-12/brick-clock.jpg)<br>Brick quarter and clock tower | [![Central station plaza in the rain](media/2026-12/central-station.jpg)](media/2026-12/central-station.jpg)<br>Central station plaza in the rain | [![Elevated railway platform](media/2026-12/rail-platform.jpg)](media/2026-12/rail-platform.jpg)<br>Elevated railway platform |
| [![Old town avenue and pagoda](media/2026-12/old-town-avenue.jpg)](media/2026-12/old-town-avenue.jpg)<br>Old town avenue and pagoda | [![Shopping street at blue hour](media/2026-12/rainy-shopping-street.jpg)](media/2026-12/rainy-shopping-street.jpg)<br>Shopping street at blue hour | [![Illuminated shopfronts and wet pavement](media/2026-12/night-shopfronts.jpg)](media/2026-12/night-shopfronts.jpg)<br>Illuminated shopfronts and wet pavement |

*Captured in the December 22 Windows prototype. Select an image to view it at full resolution.*

### Player navigation

![Third-person exploration, minimap and route guidance](media/2026-12/player-navigation.jpg)

*Live third-person exploration with the minimap, active destination and ground-level route markers.*

## Rhythm gameplay

![Trackless rhythm gameplay](media/rhythm-1.jpg)

*Standalone browser rhythm prototype.*

The rhythm system uses a continuous horizontal playfield with two overlapping note layers, rather than fixed lanes. Notes occupy variable-width regions across 24 cells and converge on a shared judgement line. The system supports taps, holds, slides, drags, flows, Ex notes and linked pairs across layers.

Judgement is driven by the song timeline and timestamped pointer events. The Unity implementation uses `AudioSettings.dspTime` and scheduled audio playback, with separate input and visual calibration offsets. Mouse and multitouch input are supported; pause, resume and restart are handled by the rhythm session.

The results screen reports score, combo, judgement counts, timing distribution, early/late bias and performance by section and note type.

## Chart editor

![Chart editor](media/chart-editor.jpg)

*Standalone browser chart editor.*

The desktop browser editor supports both layers and all note types. Charts can be authored and imported, edited on a beat grid, previewed with audio and hit sounds, and tested from arbitrary positions.

The editor runs the rhythm engine's chart validation and autoplay checks as the chart changes, highlighting invalid or problematic notes. This makes the editor a practical tool for chart authoring, iteration and rule verification.

[Chart editor documentation](docs/ChartEditor.md) · [Chart format and validation](docs/ChartValidation.md)

## Technical architecture

| System | Implementation |
|---|---|
| Procedural city generation | A reproducible city-planning pipeline generates roads, railway routes, building parcels, land use and terrain-aware layouts. |
| Runtime world loading | Windows builds precompute the static city geometry, city index and walking graph. Runtime loads nearby street detail and maintains live traffic, railway and shop systems. |
| World navigation | Street-level routing, station access points and map discovery support walking and railway travel without rebuilding the world when switching game modes. |
| Rhythm engine | Judgement rules, session state, audio timeline, native input and presentation are separate modules. Unity rule outcomes are checked against the web reference. |
| Automated verification | Rule-boundary tests cover chart validation, judgement, input, timing and result analysis. Unity smoke checks exercise exploration, navigation, travel and packaged Windows builds; timing checks cover frame stalls, input timestamps, audio transport and pause/restart. |

## Demos and development status

| Artifact | Scope |
|---|---|
| Current Unity / Windows prototype | December 2026. City exploration, railway travel, story interactions and integrated rhythm gameplay. A current desktop build is not distributed through this repository yet. |
| [December 2026 MV (1440p)](https://github.com/buchunneku-dot/kiyoame-demo/releases/tag/v0.4-mv) | A 106-second showcase cut to Ams, the original soundtrack, combining the browser rhythm prototype and chart editor with current Unity city exploration, railways and weather. |
| [November in-engine video](https://github.com/buchunneku-dot/kiyoame-demo/releases/tag/v0.1-demo) | An earlier 90-second demonstration of the harbour town, weather, lighting, interiors and rhythm gameplay. |
| [Browser rhythm prototype](https://buchunneku-dot.github.io/kiyoame-demo/) | The earlier standalone rhythm system, with two original songs and Standard/Showcase charts for each. |
| [Browser chart editor](https://buchunneku-dot.github.io/kiyoame-demo/play/editor.html) | Chart authoring, validation, preview and playtesting for the standalone rhythm prototype. |

The Unity prototype is under active development. The browser demo is a separate implementation of the rhythm mode, not a web build of the full city. Story content, environment detail and release packaging are still being developed.

### Try the browser prototype locally

Open [`play/index.html`](play/index.html) or serve this repository locally to load both songs and use the editor:

```sh
python -m http.server
```

Visit `http://localhost:8000/play/index.html` to play or `http://localhost:8000/play/editor.html` to edit charts. Use a mouse or touch screen in landscape. The original browser charts are designed for at most two simultaneous touches.

| Song | BPM | Standard notes | Showcase notes |
|---|---:|---:|---:|
| Kiyoame Theme | 120 | 247 | 351 |
| Ams | 136 | 454 | 620 |

## Technical documentation

The following documents describe the standalone browser rhythm system and its test suite.

| Document | Content |
|---|---|
| [Game Overview](docs/GameOverview.md) | Original concept and design pillars |
| [Core Gameplay](docs/CoreGameplay.md) | Field, layers, note types, charts, results and settings |
| [Judgement and Scoring](docs/JudgementAndScoring.md) | Timing windows, conflict resolution and scoring rules |
| [Boundary Test Report](docs/BoundaryTestReport.md) | Expected and actual outcomes at rule boundaries |
| [Chart Validation](docs/ChartValidation.md) | Chart format, validation errors and authoring rules |
| [Chart Editor](docs/ChartEditor.md) | Chart creation, checks and testing |

```text
play/    Standalone browser game and chart editor
src/     Browser implementation, build script and tests
docs/    Rhythm system specifications and test reports
media/   Showcase images
```

Rebuild the browser pages with `python src/build.py`. Run the test suite using Node.js 18 or later:

```sh
node src/tests/judgement-rules.test.js
node src/tests/trackless-core.test.js
node src/tests/song.test.js
node src/tests/projection.test.js
node src/tests/trackless-touch.test.js
node src/tests/trackless-audio.test.js
node src/tests/editor-model.test.js
node src/tests/result-analysis.test.js
```

Use `node src/tests/judgement-rules.test.js --report` to regenerate the boundary test report.

## Music

Kiyoame Theme and Ams are original music for this game.

## License

Copyright © 2026 buchunneku-dot. All rights reserved. See [LICENSE](LICENSE).
