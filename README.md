<h1><img src=".github/logo.png" alt="BlastFX logo" width="64" height="64" align="absmiddle">&nbsp;BlastFX</h1>

**Procedural cinematic explosions for Blender** — part of [OpenSimFX](https://www.opensimfx.in),
alongside RainFX, FlowFX and AtmosFX.

![Fuel explosion: the fireball turning to smoke](docs/img/medium_fireball_smoke.png)

| | |
|---|---|
| ![Fuel explosion: the fireball](docs/img/medium_fireball.png) | ![Large ground blast: the fireball inside the dust](docs/img/large_ground_fireball.png) |
| ![Large ground blast: the rising column](docs/img/large_ground_column.png) | ![Nuclear ground burst: fireball, base surge and debris](docs/img/nuclear_groundburst_fireball.png) |

![Nuclear ground burst: the rising column](docs/img/nuclear_groundburst_column.png)

_Cycles renders from the add-on's own render script. No compositing._

BlastFX builds an explosion from three physical settings: the fireball size, the playback speed and the shot
length. One click creates the whole stack: a Mantaflow gas domain sized to the event, the fireball burst, a rising
column, ground surge, shock-raised dust, debris, fire light, a sound-delayed camera shake, exposure and bloom, and
heat distortion. The solver is scaled by Froude similarity, so a 4 m charge and a 170 m nuclear fireball both look
right and only their real-world timing differs. Bakes run in a background Blender process, and caches are
content-addressed: nothing re-bakes unless something that affects the simulation changed.

## Get BlastFX

BlastFX is a paid add-on for Blender 5.2 LTS:

- **[Gumroad](https://arshth.gumroad.com/l/blastfx)**
- **[Superhive](https://superhivemarket.com/products/blastfx)** (formerly Blender Market)

Every purchase is the complete add-on, including its full Python source under GPL-3.0-or-later, and its updates.
Product page: [opensimfx.in](https://www.opensimfx.in/products/blastfx/) · Documentation: [opensimfx.in/docs](https://www.opensimfx.in/docs/blastfx/)

## What this repository holds

This is the public part of BlastFX: its documentation, its presets and its physics core, the pure-Python
models the add-on is built on, with their tests. The core covers fireball and column scaling, Froude similarity for the solver, the burst timing of each preset and the size of the simulation domain.

The Blender add-on itself (operators, interface, scene, node and shader setup, simulation and bake code) is not in
this repository, so the add-on cannot be built or installed from here. Get it from a store above.

| Path | What it is |
|---|---|
| [docs/USER_GUIDE.md](docs/USER_GUIDE.md) | How to use the add-on |
| [docs/PRESETS.md](docs/PRESETS.md) | Every preset and its settings |
| [docs/PHYSICS.md](docs/PHYSICS.md) | The physics behind it, with sources |
| [docs/VALIDATION.md](docs/VALIDATION.md) | What is verified, how, and what is not |
| [docs/REFERENCES.md](docs/REFERENCES.md) | Papers and data used |
| [docs/ROADMAP.md](docs/ROADMAP.md) | What is planned |
| [CHANGELOG.md](CHANGELOG.md) | What changed in each release |
| `blastfx/core/` | The physics core |
| `tests/` | Tests of the physics core |

## Run the tests

```bash
python -m pip install pytest
python -m pytest
```

## Bugs and questions

Open an [issue](../../issues) in this repository. Say which BlastFX version and Blender build you use, and
attach a small .blend file if you can.

## License

GPL-3.0-or-later. See [LICENSE](LICENSE).
