# Snowman Colony

[![Snowman Colony — the project's original snowman, shown in its game materials](showcase/images/banner.jpg)](https://daktotakoymesh.github.io/shite/)

A small colony simulator built in Unreal Engine 5. The player plans the settlement on a grid. Snowmen choose their own work, carry finite supplies, share construction sites, and stop to eat or sleep. Gameplay runs in Blueprints. The repository also contains the original Blender-exported character mesh and the Python scripts used for editor tests.

**[Visit the project showcase](https://daktotakoymesh.github.io/shite/) · [Open the playable project branch](https://github.com/daktotakoymesh/shite/tree/shite1.1)**

## Presentations

Four university talks in Russian. The PDFs open in the browser. The editable PowerPoint files include speaker notes.

| Presentation | What it covers | Read | Edit |
| --- | --- | --- | --- |
| Project overview | Follow a building order through delivery, construction and the daily life of a colonist. | [PDF](showcase/decks/general.pdf) | [PowerPoint](showcase/decks/general.pptx) |
| Game architecture in Unreal Engine 5 | Blueprint class ownership, job contracts, building registration and runtime verification. | [PDF](showcase/decks/architecture.pdf) | [PowerPoint](showcase/decks/architecture.pptx) |
| AI for games | Weighted A*, job priorities, work positions, resource reservations and personal needs. | [PDF](showcase/decks/ai.pdf) | [PowerPoint](showcase/decks/ai.pptx) |
| Digital graphics and the 2D/3D workflow | The Blender mesh, silhouette, topology, material groups and visual feedback in Unreal. | [PDF](showcase/decks/graphics.pdf) | [PowerPoint](showcase/decks/graphics.pptx) |

## A construction site in play

[![Two colonists work on separate cells beside a site whose material requirement has been met](showcase/images/construction.webp)](showcase/images/construction.webp)

The inspector tracks delivered materials and labour separately. Each hauler reserves part of the remaining demand. Builders reserve distinct cells and contribute to the same progress total. A solid building can finish only when it is safe to close its footprint.

## Explore the Blueprints

[![Overview of the job-selection graph in BP_JobManager](showcase/images/job-search.webp)](showcase/images/job-search.webp)

| Open in Unreal | What to follow |
| --- | --- |
| `BP_GridManager.FindPath` | An eight-direction A* search compares travel time across roads and terrain. Diagonal steps check both neighbouring side cells. |
| `BP_JobManager.FindJobForWorker` | The manager scores reachable jobs by priority and travel time, then reserves a work position. |
| `BP_Job_DeliverMaterials.PerformWork` | Pickup and delivery update the worker’s cargo, the source pile and the amount still owed to the building. |
| `BP_ProductionStation.WorkOnProduction` | Labour produces a batch and places its output in the station’s bounded resource pile. |
| `BP_Job_Need.PerformWork` | Food and rest use personal jobs. Accessible tables and beds speed up recovery. |

[Construction and production notes](https://github.com/daktotakoymesh/shite/blob/shite1.1/Docs/AutonomousBuilders.md) · [Pathfinding](https://github.com/daktotakoymesh/shite/blob/shite1.1/Docs/Pathfinding.md) · [Visual assets](https://github.com/daktotakoymesh/shite/blob/shite1.1/Docs/VisualPolish.md) · [Saved test results](https://github.com/daktotakoymesh/shite/tree/shite1.1/Tests/Unreal/Results)

## Run it

1. Clone the polished branch with `git clone --branch shite1.1 --single-branch https://github.com/daktotakoymesh/shite.git`.
2. Open `shite.uproject` in **Unreal Engine 5.8.2** and press **Play** on the default map.
3. Choose a building, press **R** to rotate it and click a free tile to place it. **B** cancels placement. **T** cycles simulation speed through 1×, 2×, 4× and 8×.

A new session starts with two snowmen and two material piles. The screenshots show a demonstration settlement assembled during play.
