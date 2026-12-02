# Changelog

## 1.2.0 (2026-12-03)

- **Instant Blasts** (new panel): pre-baked explosions that play at once, with no bake. *Add at Cursor* sets the
  frame it goes off, its size and its speed; bigger blasts unfold slower, as real ones do (Froude scaling), and the
  smoke keeps its look at any size. Each blast is a Volume object with BlastFX's own fire and smoke material, so
  it renders like a baked blast (measured: 0.1 % mean difference from the original bake). The library is a
  separate download; *Install Library* reads its zip.

- **Blow up your own objects** (*Components > Destruction > Blow Up*): meshes in a chosen collection shatter into
  Voronoi pieces, smaller near the blast, with charred cut faces, and fly on keyframed ballistic paths (thrown
  outward, faster when closer, bouncing on the ground below), each spraying out in its own direction, following the blast's slow motion. Instant, no bake,
  exports anywhere. The originals are only hidden from the detonation frame by a modifier that rebuilding or
  removing the blast takes off again.
- **Scorch mark and crater** under a blast near the ground, appearing at detonation; with *Crater Ground* set, a
  Boolean cuts the crater's hole in your ground at that frame.

## 1.1.0 (2026-11-28)

- Fix: the background bake worker ran inside the installed add-on's folder, where Mantaflow wrote its 24 MB
  noise tile (waveletNoiseTile.bin) on every noise bake. It now runs in the bake job's own folder.
- **Fire grading** (Look, no re-bake): *Fire Exposure* (stops), *Fire Contrast* (pivots on a typical flame, so
  the fire keeps its brightness), *Flame Break-up* (an evolving noise mask that splits the fire into tongues) and
  *Fire Lights Scene* (how strongly the fire lights its surroundings, apart from how bright it looks; Cycles).
  Material only: changes show live and never invalidate the cache; defaults render exactly as before.
- **Smoking Debris** (with Debris): each shard drags a thin smoke trail through the domain, starting once it is
  clear of the fireball. Needs a re-bake.
- **Directed Blast**: a one-sided blast that drives its fireball, debris and sparks into the half-space the
  *Blast Direction* faces (at most 75 degrees from up); the domain shifts that way. Needs a re-bake.
- **Fire Path**: pick a curve and a flame front runs along it at *Path Speed*, like a fuel trail igniting, and
  keeps burning behind the front. Editing the curve asks for a re-bake.
- **Preview Flipbook** (Cache and Bake, after a bake): renders the baked range at half size with few samples into
  the blast's cache folder, then *Play Flipbook* plays it; the scene's render settings are restored.
- **Export Sprite Sheet** (Cache and Bake, after a bake): the baked blast as one transparent flipbook atlas
  (4 x 4, 6 x 6 or 8 x 8 frames) plus a JSON (grid, frame size, playback fps, world size), for camera-facing cards
  and game engines. Rendered through a temporary side-on orthographic camera framed on the blast, lit by the
  scene's lights and world with its other geometry and the compositor off; saved in `blastfx_sprites/` next to
  the .blend.
- **Re-bake Noise** (Cache and Bake): after a Final bake, change Noise and bake only the noise pass again; the
  simulation data is kept (a fraction of a full bake's time). Final bakes now use a modular, resumable cache
  (data, then noise): Blender 5.2.3 writes empty noise in a modular cache that is not resumable (measured), so
  resumable is required; it takes about 2.6x the disk for the data cache, not more bake time. A setting that
  changes the simulation itself still needs a full bake; the button refuses.
- Sparks cool over their life (blackbody from about 1900 K towards 800 K, dimming as T^4) instead of glowing at
  one temperature.
- Debris from a surface blast is thrown up and out (an ejecta curtain); before, half the shards were thrown into
  the ground and landed within a few frames. Landed shards and sparks now lose most of their speed instead of
  bouncing like rubber.

## 1.0.1 (2026-11-19)

Fixes from the Superhive (Blender Market) review.

- **Cache safety.** A blast's cache folder is built from the controller's `blastfx_id`, which a .blend can carry
  with any value. Cache recovery on file load, *invalidate* and *prepare cache* now:
  - accept only IDs in the generated format (8 hexadecimal characters) and generation markers in theirs (32);
  - check that the folder resolves inside the cache root and is not a symlink;
  - delete nothing that does not carry a BlastFX marker, and refuse to replace an unmarked folder;
  - remove only bake-snapshot folders (32-hex names) when cleaning stale jobs.

  Previously a file with `blastfx_id` set to `..` or an absolute path could delete that folder when opened. An
  empty or `.` *Cache folder* setting is now refused (it made the project folder the cache root).
- **Windows**: the bake worker imported the POSIX-only `resource` module, so bakes failed on Windows. The import is
  guarded; the peak-memory metric is simply not recorded there.
- The bake no longer leaves *Preferences > File Paths > Relative Paths* turned off: it is switched off only while
  the bake snapshot is saved (and in the worker process) and restored afterwards.
- The extension zip now contains the GPL-3.0 `LICENSE`.

Further fixes from a review of the whole add-on:

- **Bake status no longer trusts a path stored in the file.** The panel read the status JSON from a path kept on the
  controller, on every redraw; a crafted .blend could point it at a device that never ends (Blender hangs) or, on
  Windows, a network share (Windows sends the user's credentials). The path is now rebuilt from the validated blast
  and job IDs, and only known fields with the right types are used.
- **Free Cache** only frees a domain whose cache folder is this blast's own BlastFX cache. Mantaflow's free deletes
  the cache subfolders of whatever folder the .blend names.
- **Cache recovery on load now actually runs**: the load handler lacked `@persistent`, so Blender dropped it the first
  time a file was opened (stale bake snapshots were never cleaned).
- **Saved presets**: the preset ID becomes the file name, so it must be lowercase letters, digits and underscores
  (an ID like `../x` wrote outside the preset folder); preset files are read and written as UTF-8 (Windows' default
  encoding broke non-ASCII labels); a preset can only set preset settings (not, for example, the cache folder), and a
  wrongly typed value is skipped instead of aborting the load; a saved preset's *Camera FX* choice is applied again.
- The panel caches the cache status for a second instead of listing the cache folder and opening every grid file on
  each redraw.

Cross-platform:

- **Windows**: the bake status file is replaced atomically while the panel may be reading it, which Windows refuses
  ("Access is denied"); the rename is now retried, and the add-on and its worker no longer share one temp file name.
- CI runs the Blender checks on Windows and macOS as well as Linux, including a new end-to-end test
  (`tools/addon_bake_smoke.py`) that bakes through the background worker and checks the cache-safety rules.
- New README renders: six frames from three presets at 1280 x 720 under a low evening sun (fireballs, the fireball
  in its dust, rising columns), replacing three flat-lit 960 x 540 validation renders.
- `tools/render_preview.py`: optional environment settings for resolution, sun height and azimuth, ground colour,
  camera distance and height, AgX, camera FX off for sharp stills, and several moments from one bake
  (`BLASTFX_MOMENTS`). Without them it renders exactly as before.

## 1.0.0 (2026-11-16)

First stable release.

- Camera FX no longer takes over your camera: your scene camera stays active and the BlastFX camera (blast
  framing, sound-delayed shake) is added beside it. New **Use BlastFX Camera** switches to it; Rebuild and
  Remove give your camera back. A scene with no camera still renders through the BlastFX camera.
- Saved presets live in the add-on's user data folder (`bpy.utils.extension_path_user`), kept across updates,
  instead of next to the add-on inside Blender's extension folder; presets saved there by 0.2 and 0.3 still load.
- Fix: **Save as Preset** wrote the file, then failed ("load_presets_from_directory is not defined") and the
  new preset only appeared after a restart.
- Fix: creating a blast in an unsaved file, saving it, then baking failed ("Blast cache has no active
  generation"): the cache folder moves next to the .blend on save. Bake now prepares the cache there.
- Disabling or updating BlastFX during a bake stops the background Blender worker and the progress timer; before,
  the worker kept baking and the timer fired into the unloaded add-on.
- The version is read from `blender_manifest.toml` (one place to change it); the legacy `bl_info` block is gone.
- Continuous integration: the tests run on Linux, Windows and macOS (Python 3.11 and 3.13), and a Linux job
  validates the built zip and runs the Mantaflow bake-and-render smoke test and the physics checks in Blender
  5.2.3 and 5.2.4.
- Verified on desktop Blender 5.2.3: a .blend made with 0.3.0 opens, rebuilds and bakes in this version; install,
  create, save, bake and disable work from the installed extension.
- Verified: every factory preset bakes and renders at Final quality at its full size (Apple M4 CPU, 14 min for
  Small to about 3.5 h for Heavy; see docs/VALIDATION.md).

## 0.3.0-beta.1 (2026-11-16)

### Repository layout

The four OpenSimFX add-ons now share one repository layout (see CONTRIBUTING.md, Repository conventions).

- Docs renamed to the shared names: `ARCHITECTURE.md` -> `SYSTEM_DESIGN.md`, `HISTORY.md` -> `ROADMAP.md`,
  `REALISM_PLAN.md` -> `VALIDATION.md` (its sources moved to the new `REFERENCES.md`). Every add-on now has the same
  nine docs: USER_GUIDE, PRESETS, PHYSICS, SYSTEM_DESIGN, DEVELOPMENT, VALIDATION, REFERENCES, ROADMAP, UI_STYLE.
- New `docs/USER_GUIDE.md`, `docs/PRESETS.md` (generated by the new `tools/gen_preset_docs.py`) and
  `CONTRIBUTING.md`.
- `tools/package.py` -> `tools/build_extension.py`, which writes `dist/blastfx-<version>.zip` (was
  `blastfx_v<version>.zip`) and reads the version from the manifest.
- `pytest.ini` -> `pyproject.toml`.
- Development leftovers are no longer published: the 0.2.0 before/after turntables (`examples/before`,
  `examples/after`, 10 MB) and working research notes.
- README renders live in `docs/img/` (new Preview renders); `tools/render_preview.py` takes a quality and the
  moment of the shot to render.
- Fix: `tools/render_preview.py` framed its camera on the evaluated fluid domain (only the active smoke box), so
  the camera sat inside the domain and rendered a flat, smoke-filled frame; it now frames from the fireball
  radius (15 R out, aimed 2.6 R up) under a dim daylight sky.

### Nuclear retune

Preview review of the 15 kt ground burst (R = 86 m, T = 3 s) against the old tuning.

- The fireball is a smooth dome of about one radius instead of a spiky urchin three times
  too big: the burst now flies at 1.2 U for 0.5 T with little random spread (was 2.6 U for
  1.1 T, fuel reaching ~3 R).
- It no longer stays white-hot: fuel 2.5 burning at 0.5 (was 3.5 at 0.22) turns orange by
  1 T, leaves glowing pockets at 2 T and is out by about 2.4 T (was still burning at 4 T).
- The cap rolls into a rounded mushroom instead of flattening: the stem waits 1 T and pushes
  gently (0.25 U, was 0.5 U from 0.5 T) so the cloud rises as a plume, and the ground burst's
  domain moves 1 R of unused space from below the ground to the top (bottom 0.5 R, top 7 R,
  same height), so the cap stays clear of the closed top through the shot.
- The air burst keeps room below the burst (bottom 1.5 R, top 6 R) and bursts as a full
  sphere (its lower half no longer fires upward like a ground burst, which left a seam across
  the fireball) through a new per-preset profile override (`PRESET_PROFILE_OVERRIDES`,
  `profile_for(type, preset_id)`).
- Fix: the shock-dust ring sat at the burst, so an air burst had a glowing flat disc around
  the fireball's middle; it now sits on the ground (`ground_top_z`), unchanged for ground bursts.
- Bake time and resolution are unchanged (Preview ~7 min at res 105 on a 10-core Mac).
- Camera FX framing checked for every preset, early and late in the shot: Nuclear sits 16 R out (was 33 R,
  `camera_distance_factor` 5.5 -> 2.7; the fireball was a speck and the finished cap filled a third of the frame)
  and Fuel 18 R (was 13 R, 2.2 -> 3.0; by the end the column left the top of the frame). Fuel caches re-bake once.

Realism and bake-time work. Plan: Phase 0 measure, Phase 1 bugs and speed, then shading, then nuclear.

- Fix: burst particles never received the profile's burst speed. `burst_normal_velocity` and
  `burst_random_velocity` were computed but not applied, so every blast left at Blender's default
  particle speed. They now set `normal_factor` and `factor_random`. All profiles were look-tuned
  without this, so expect to retune them.
- Fix: the lower-cap flip was applied to both burst caps; it now applies to the lower cap only.
- Fix: the ground collider added the blast's height twice (`ground_top_z` is already a world Z),
  misplacing it for any blast above Z=0.
- Bake cost is now set per quality tier in one table (`TIER_SOLVER` in
  `simulation/physical_config.py`): Draft skips the noise pass and uses Blender's default-like
  adaptive-domain and timestep settings; Final keeps full fidelity. Values are starting points
  until timed.
- New: bake metrics. Each worker bake writes `.blastfx_metrics.json` into the cache (wall time,
  peak memory, cache bytes, per-phase span, solver settings), outside `job/` so recovery keeps it.
- New: `tools/bake_benchmark.py` times a bake for a preset and tier in desktop Blender.

### Phase A: scale-correct physics (Froude scaling)

Measured in Blender 5.2.3 (`docs/VALIDATION.md`): Mantaflow divides buoyancy by the
domain size, so big blasts barely rose; `velocity_normal` is in grid units, so dust and
shock pushes changed with resolution; per-solver-time rates (burning, vorticity) ran faster
on bigger domains.

- New `core/froude.py`: every blast runs as a reference-sized model with
  `time_scale = playback x sqrt(S / 4 m)`; flow velocities, particle velocity factor,
  `velocity_normal` (grid units), burning rate, vorticity and dissolve are converted from
  real values. A 4 m and a 40 m blast now match within ~15% in plume height, spread, smoke
  mass and flame lifetime at Froude-scaled frames (the old code diverged 2-5x).
- Profiles are scale-free: velocities in `U = sqrt(gR)`, times in `T = sqrt(R/g)`, domain
  shape in R. Shot length no longer changes how fast the blast moves; smoke fade is a
  profile property, not half the shot.
- Domain is a fixed shape in fireball radii; resolution is automatic from voxels per
  radius (Draft 8 / Preview 14 / Final 24). Old presets had 4-10 voxels per radius in
  domains up to 62x the fireball.
- Presets are real-world sizes (4 m charge ... 80 m heavy burst) with explicit playback
  speed (slow motion). `Scale` is now "Fireball Size" (diameter, m), `Speed` is "Playback
  Speed". Presets no longer pin resolution (0 = auto).
- Very large blasts that exceed the time-scale limit get a warning with the buoyancy
  shortfall (nuclear presets).
- One planning function (`core/blast_plan.py`) replaces three copies of the
  derive/config/envelope sequence in create, rebuild, simulation and animation.
- Fix: repo-root JSON presets silently replaced factory presets with stale values
  (`large_ground.json` forced 24 s). Factory ids now win.
- Fix: Rebuild left an emitter active, so Bake / Rebuild right after failed with "Select a
  Blast FX controller". Rebuild also reports plan warnings now.
- Fix: `tools/physics_validation.py` imported from a stale hard-coded path.
- Profiles need visual retuning on top of this (expected; values were tuned around the
  scale bug).

### Phase B: shading and fire light

- Smoke extinction is normalised by fireball radius (`optical_depth` per profile), so a
  4 m and a 40 m blast render alike; before, small blasts were see-through haze and big
  ones opaque blobs.
- Fire colour comes from a Blackbody node fed by the flame grid mapped to a per-profile
  temperature range (white-hot core, orange body, red edges) instead of one flat colour.
- Fire emission follows Kirchhoff's law (extinction x brightness x flame^gamma): an
  optically thick core glows at the same radiance at any size and density. Per-metre
  emission had left dense fireballs as dim as the sky.
- Smoke albedo ramp spans the measured density range (0-3) and is darkened where flame
  burns (soot is black); dense smoke keeps ~0.04 albedo so the fire lights it. The volume
  Fresnel term (no surface normal in a volume) is gone.
- AgX compensation: under Blender's default AgX view the fire gets a hue/saturation grade
  and lower brightness, because AgX turned raw blackbody orange salmon-pink (measured
  against Filmic on the same bake). Other views get the raw colour.
- Fire light replaces the flash: a 1-2 frame detonation flash then the fire's glow over
  the measured fire lifetime (`fire_light_T`), energy proportional to R^2, colour by
  temperature. The old light ramped over 5% of the shot at 50 kW per metre and lasted
  35% of it, washing out every frame.
- The rising column starts once the fireball has lifted (`stem_delay_T`) at normal
  density; fed from frame 1 it rendered as a black chimney.

### Phase C: cinematic layer

- Fix: debris and sparks never rendered. Emitters were `hide_render`, which hides their
  particle instances too (measured); sparks used the HALO type, which Cycles does not
  draw; debris shards were sized twice (~1 cm on a 4 m blast) with a viewport-only colour.
  Emitters now hide via `show_instancer_for_render`, prototypes live in a view-layer-
  excluded collection, sparks are emissive blackbody instances, debris is charred and
  thrown at multiples of U with playback-scaled gravity.
- Fix: removing or rebuilding a blast now deletes its prototype collections instead of
  orphaning them (they piled up on every Rebuild).
- Shockwave: the flat dusty disc that crawled outward over most of the shot is replaced
  by a refraction ripple sweeping out at 343 m/s (at least 3 frames on screen), and the
  shock dust comes from an annulus with lift instead of a filled cylinder that stamped a
  dark pancake under the fireball.
- Heat haze is a refraction shell (Cycles volumes cannot refract) with animated noise,
  faded toward its silhouette, camera-only, hidden outside the fire's lifetime. The old
  "haze" was a grey Principled Volume fog ball.
- Camera shake: noise on rotation starting when the blast wave reaches the camera
  (distance / 343 m/s), amplitude by distance relative to fireball size, decaying over
  ~1 s of event time. The old shake was four Bezier keys drifting over 75% of the shot.
- Camera framing in fireball radii for every profile; the old radius rule parked the
  Large Ground camera ~2.4 R out, inside the smoke.
- Exposure reacts relative to the scene's own exposure (one frame +1 stop, a slight iris
  dip, recovery over ~1.5 T) instead of forcing +3 stops and ending at 0.
- Compositor: Bloom instead of the default Streaks, no hue shift, no second denoise
  without passes, and a scene with its own compositor tree is no longer wiped
  (`nodes.clear()` ran on whatever tree the scene had). Built with "Exposure & Bloom".
- Create no longer forces `film_transparent`, which hid the artist's world.
- Labels: "Fire Light", "Exposure & Bloom".

### Smoke banding

- Fix: horizontal bands in rising smoke (Medium, Large Ground). Bisected with renders and
  grid slices: the simulation's own density had no layers, and denoising, samples and
  volume step size did not change them; the adaptive domain did. Its moving box clips
  rising smoke every step (margins 4 and 12 banded, 20 mostly not), and inside the tight
  Froude envelope it saved little time (Draft medium: margin 4 38 s, off 48 s, margin 20
  53 s). Adaptive domain is now off by default (`SimulationConfig.use_adaptive_domain`).
- The rising column is mostly buoyant now (`stem_speed_U` 0.25-0.5, was 1.0-2.2): an
  imposed jet shed regular sheets (strong at 1.2 U, faint at 0.5 U, none without a jet).

### Phase D: bake speed (tiers)

- Measured on medium at Preview (first 46 frames): 257-322 s before; the noise pass was
  ~50% of the cost, CFL 4 saved ~20-30%, max substeps 3 ~20%. Preview now skips the
  noise pass and Draft and Preview use CFL 4 (`TIER_SOLVER`); Final keeps noise and
  CFL 2. Same 46 frames: 104 s, same shape and timing, smoother billows without fine
  soot detail. Full medium Preview (193 frames): 242 s, where 91 frames took 470 s.
- Fix: Final simulated a weaker explosion than Draft. Mantaflow sizes particle fuel
  injection in cells, so each burst particle injected ~1/27 the volume at Final and the
  tier's 4x particle count did not make it up (small, frame 11: smoke -23%, flame -33%;
  fire gone by 1 T at Final). Each particle now has a fixed radius in metres, shrunk as the
  tier adds particles, so injected volume matches Draft: tiers now agree within ~4-7%.
- Shock dust: lighter (0.6x) with more lift (0.8 U), and the emitter ring now sweeps out
  from inside the fireball over `shock_sweep_T` instead of stamping the whole annulus in
  one frame; the flat glowing disc under the fireball became billowing dust.

### Tuning (Preview review of every preset)

- Large Ground: the whole cloud glowed peach through 2 T (burning 0.22, fuel 4.5); now
  burning 0.45, fuel 3.5, fire light 3 T, so it goes dark with pockets of fire.
- Heavy: the "long-burning" burst burned out by 2 T with pale smoke (burning 1.2); now
  burning 0.4, more soot, darker smoke ramp.
- Nuclear: the domain shrinks to 3.5 R per side (was 5.4 R, 932 m), cutting the buoyancy
  shortfall from ~37% to ~9% so the cloud rises; fuel 3.5 (the core stayed white past
  2 T) and less random burst spread (fewer spikes). The domain top is closed for Nuclear
  (`ceiling`), so the plume spreads under it like a cap at its stabilisation altitude
  instead of being sliced off by the open border; fire range 1500-5000 K at brightness 35
  (was 1800-6500 K at 60). Still open: the fireball stays bright for over 2 T and the cap
  is flattish.

### UI

- Sidebar rebuilt to the shared OpenSimFX UI conventions (`docs/UI_STYLE.md`, identical in
  all four add-ons): preset dropdown with wrapped description, large Create button, the
  selected blast's Rebuild / Duplicate with Remove separated, then Explosion, Components,
  Look, Cache and Bake, Readout, Diagnostics and Preset Files sub-panels.
- Nuclear yield and Rapatronic Skin were missing from the UI; both show for Nuclear.
- New Readout: fireball diameter, T, event length, frames, solver time scale, resolution,
  voxels per radius, voxel size and noise, from the same plan Create uses; plan warnings
  (buoyancy shortfall) show in Readout and Diagnostics.
- Cache and Bake shows state, frames, a progress bar, elapsed/remaining time and failure
  messages; Draft/Preview explain that they skip the noise pass.
- Duration displays in seconds; "Resolution Override" is "Resolution" (0 = automatic).
- Removed the stale "Noise is enabled for Draft quality" warning (tiers ignore it).
- The free-text preset field and the list of preset buttons are replaced by the dropdown;
  the unused Reference Energy field is no longer shown.

## 0.2.0-beta2 (2026-10-19)

Nuclear support on top of the beta1 rework.

- New Nuclear Burst type: the `Yield (kt)` property (kilotons) drives the
  fireball diameter via the cube-root law compressed 8x (15 kt ≈ 173 m),
  overriding the manual scale at Create and Rebuild.
- Two presets: Nuclear Air Burst (14 s; place the 3D cursor at burst
  height — the ground collider drops to the envelope bottom) and Nuclear
  Ground Burst (16 s; full fallout column, dust surge and debris). Both
  render at resolution 256 / noise 2 and share the Trinity-style profile
  (buried 5-second fireball, shock factor ~4, inside the 5-psi relation).
- Nuclear double flash: the flash light dips (shock front overtakes the
  fireball) and re-brightens before the burn decay — the bhangmeter
  signature.
- Rapatronic skin: shader-only speck shell (two Voronoi masks over a
  transparent icosphere) keyed visible for the first 6 frames of any
  nuclear fireball, re-creating the classic early-fireball mottled look;
  new `Rapatronic Skin` toggle, on by default in the nuclear presets.
- Fallout-grey smoke shading (near-white incandescent core) for nuclear
  types; tests 44 green.
- Fix: nuclear builds ignored the yield scale in the animation rig, leaving
  the add-on camera 2.6 m from a 172 m fireball (and the flash, shockwave
  ring and heat sphere metre-scale). Animation config now uses the effective
  nuclear scale.
- Fix: long timelines starved their smoke column — the stem fed for 2 s only
  and a cold dust sheet ran for the full shot, flattening the blast into a
  pancake. Stems are now wider/hotter, fed for up to 4 s (a quarter of the
  timeline), and the nuclear dust surge is shorter and lighter.

## 0.2.0-beta1 (2026-10-19)

First beta of the cinematic simulation rework, aligned with the Mantaflow
research catalogue (`examples/before/` vs `examples/after/` turntables).

- Particle-driven fireball burst: equator-split hemisphere emitters feed the
  Mantaflow domain directly (particle-sourced flows replace the old mesh-inflow
  fireball), with deterministic per-variant seeds and per-profile burst
  windows; fireball visibility now scales with blast size (~2 s small,
  ~3 s fuel-scale, ~5 s large presets).
- Shading rebuilt per profile: density ColorRamp (near-black cores, light
  wisps), Fresnel edge lightening, and the Mantaflow flame grid driving
  volume emission instead of the temperature-x400 blackbody hack; unused
  fire/dust materials removed.
- Physics in the expert-researched bands: domain vorticity cap 0.2,
  profile-derived flame ignition temperature, timeline-derived smoke dissolve.
- Ground interaction: Mantaflow ground effector with particle COLLISION
  deflection, cool negative-temperature dust hugging the floor, and a
  keyframed expanding dust donut ring.
- Presets rebased: small/medium/large/large-derived timings inside the
  100-200 frame research band, draft-quality resolution pre-scaling, and the
  long-burning Heavy Ground Burst preset (renamed from MOAB) with its own
  profile (burst windows 36/40, debris on).
- Hero burst counts scale with render quality (up to 9,600 particles FINAL).
- Background bake queue with live per-frame verify + recoverable cache
  generations; core/render settings applied at Create; glass/compositing
  chain ends in NodeGroupOutput (Blender 5.2 API).
- dist zip is versioned from the controller's stored version.

Earlier milestones are documented in `docs/ROADMAP.md`.
