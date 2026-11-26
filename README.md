# Waybranch

**Deterministic branching maps for Unity.** Generate Slay-the-Spire-style route maps,
overworld webs, and chapter gates from rules; author them by hand when you want to;
traverse, save, and present them without writing rendering code.

> Documentation only. The product source is not in this repository.

---

## Learn it from scratch

The site is published at <https://lamplightstudiogames.com/docs/waybranch/>. Read these in order. Each one ends where the next begins.

| # | Tutorial | You will be able to |
| --- | --- | --- |
| 1 | **[Install and run the samples](docs/tutorials/install-and-samples.md)** | Open both samples and walk a generated map |
| 2 | **[Experience Studio](docs/tutorials/experience-studio.md)** | Preview a preset, apply or undo changes, and create a demo scene |
| 3 | **[Generate a map in Map Studio](docs/tutorials/generate-a-map.md)** | Write rules, reproduce a map from its seed, audit a seed range |
| 4 | **[Add a map to your scene](docs/tutorials/add-a-map-to-your-scene.md)** | Build a working map hierarchy in a scene you own |
| 5 | **[Restyle your map](docs/tutorials/restyle-your-map.md)** | Make the map look like *your* game |

Then, as you need them:

| Guide | You will be able to |
| --- | --- |
| **[Core concepts](docs/explanation/architecture.md)** | Explain rules, graph, session, presenter, and why they are separate |
| **[Write map rules](docs/how-to/write-map-rules.md)** | Shape a rule set, and read it when generation fails |
| **[Drive traversal from code](docs/how-to/drive-traversal-from-code.md)** | Handle traversal events, payloads, and progression state |
| **[Save and load progress](docs/how-to/save-and-load.md)** | Write and read save slots, and plan migrations |
| **[Troubleshooting](docs/how-to/troubleshooting.md)** | Fix the errors you are most likely to hit |
| **[API reference](docs/reference/index.md)** | Look up any public type or member |

**If you have 10 minutes:** tutorial 1, then the five-minute loop in tutorial 4.

---

## What it actually does

You give Waybranch **rules** (how many layers, how wide, which node types may
connect to which). It gives you a **graph**: nodes, edges, layers, all deterministic
from a seed. The same seed and rules always produce the same map, on every machine
and every platform.

A **session** then owns traversal: where the traveller is, which nodes are legal to
enter next, what has been completed. A **presenter** draws it. Those three stay
separate on purpose, and the separation is enforced by tests rather than convention:

- `Waybranch.Core` is compiled with `noEngineReferences: true`. It cannot touch a
  `GameObject`, a `Transform`, or `UnityEngine.Random` even by accident. That is what
  makes the determinism auditable instead of aspirational.
- The presenter reads state and draws. It never decides what is legal.
- Styles are presentation-only. Restyling a map can never change the map.

## What ships

- Rule-driven generation with a preflight that tells you *why* a rule set is
  unsatisfiable, instead of hanging or returning a broken map.
- Hand-authoring and hybrid authoring: pin nodes, lock regions, regenerate the rest.
- **Map Studio**, an editor window for previewing and editing maps without touching
  your project's assets.
- Traversal with fog of war, save/load with schema migrations, and stable IDs treated
  as compatibility contracts.
- Four Experience Studio backends: Canvas (screen space), World2D, World3D, and UI Toolkit.
- Four editable Experience Studio examples: Illustrated Expedition, Neon Network, Tabletop
  Journey, and World Trail.
- Four shipped visual styles, plus a Style Browser that turns any of them into an
  asset you own.
- No third-party dependencies. No DRM, no telemetry, no online activation.

## Requirements

- **Verified Unity versions:** **Unity 6000.3 LTS (`6000.3.25f1`)** and **Unity 6000.6 (`6000.6.7f1`)** with **Built-in** and **URP** (`17.3.0` / `17.6.0`), including **Domain Reload disabled** (`0` compiler errors, `0` warnings, `0` exceptions in clean buyer-import validation). Clean import, EditMode tests, and IL2CPP Linux player build are also validated on **Unity `6000.4.5f1`**.
- **Required Unity package:** `com.unity.ugui` (declared automatically inside `Waybranch-1.0.0.unitypackage` via `packagemanagermanifest`; optional URP demos require URP; `com.unity.inputsystem` is optional).
- `Waybranch.Core` is engine-free (`noEngineReferences: true`) with no third-party dependencies, no DRM, no telemetry, and no online activation.

Core generated visuals use a signed-distance-field shader and procedural geometry, so they stay
crisp at any zoom. Experience examples may also include authored sprites and prefabs that you can
replace.

## Support

Open an issue on this repository for documentation problems. For product issues,
include your Unity version, render pipeline, and the seed plus rules asset that
reproduces it -- determinism means a seed is usually enough to reproduce exactly.

<!-- public-repo-support:start -->
Support this project: [Buy me a coffee](https://www.buymeacoffee.com/fernandosluz).
<!-- public-repo-support:end -->
