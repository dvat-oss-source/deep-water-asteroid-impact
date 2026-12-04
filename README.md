# Deep Water Asteroid Impact: time-series playback

![LANL Deep Water Impact yA31 at t = 28.4 s](preview.png)

A Jupyter notebook that plays the LANL **Deep Water Impact** simulation (run **yA31**:
a 250 m basalt asteroid striking deep ocean at 45°, no airburst) as an interactive
3D animation with [pyvista-timeseries](https://github.com/dvat-oss-source/pyvista-timeseries).
Each of the 331 frames shows the water surface colored by temperature (log scale)
and the asteroid material in cyan. Frames are loaded one at a time, so the
sequence does not have to fit in memory.

## Data

The 331 prebuilt display surfaces (4.5 GB, one `.pv` file per frame plus
`frames.json`) are attached to the
[`surfaces-v1` release](https://github.com/dvat-oss-source/deep-water-asteroid-impact/releases/tag/surfaces-v1).
The notebook downloads them on first run into `~/pyvista-data/deep-water-impact`;
set `DEEP_WATER_IMPACT_DATA` to use another folder.

To build the surfaces yourself instead, set `use_raw_volumes = True` in the
notebook. It then downloads the raw 300³ volumes from LANL (about 82 GB for the
default 333 evenly spaced steps) and contours them locally.

The surfaces are derived from *Deep Water Impact Ensemble Data Set*,
J. M. Patchett and G. R. Gisler, Los Alamos National Laboratory, LA-UR-17-21595,
[doi:10.25583/2588620](https://doi.org/10.25583/2588620) (IEEE SciVis Contest 2018).
Cite the DOI when you share renders.

## Run it

The notebook's first code cell installs every required library with `%pip`.
Run it once and restart the kernel. To set up an environment from the shell instead:

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter lab deep_water_asteroid_impact.ipynb
```

Run all cells. Use Play / Pause, drag the frame slider, and rotate or zoom the
scene. A working OpenGL context is required.

## Settings

| setting | default | effect |
|---|---|---|
| `use_raw_volumes` | `False` | `True` rebuilds the surfaces from the raw LANL volumes |
| `frame_limit` | `None` | e.g. `6` to play only the first few frames |
| `display_cycle_seconds` | `25.0` | duration of one loop |
| `ram_cap` / `ram_cap_bytes` | `False` / 12 GiB | keep shown frames in RAM between loops |

All 331 frames take about 9.2 GiB in memory. The RAM cache helps only when the cap
holds the whole loop: with a smaller cap, sequential playback evicts each frame
before it comes around again. On an M3 Pro (1200×700 window), the first loop ran at
14 fps without the cache. With a 12 GiB cap, later loops ran at 39 fps and the
process peaked at 6.3 GB RSS. `ram_cap` needs pyvista-timeseries 0.2.0 or later.

## License

The notebook code is MIT licensed (see `LICENSE`). The data belongs to its
authors at Los Alamos National Laboratory; see the citation above.
