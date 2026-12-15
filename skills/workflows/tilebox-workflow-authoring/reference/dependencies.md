# Dependencies, Packaging, And Runtime Assets

All workflow runtime dependencies must live in `pyproject.toml` (`[project].dependencies`) with a committed `uv.lock` so managed runners reproduce the environment cleanly. Never rely on ad hoc `pip install`, notebook state, or editable/local-path dependencies (`file://`, `../lib`, or `[tool.uv.sources]` with `path`/`editable`) — local paths do not exist on extracted release artifacts or remote runners. Keep reusable helpers inside the released package tree or publish them to an index.

## Keep Tilebox Packages Current

Plain `uv sync` honors the existing lockfile and does not upgrade packages; `workflow init --template` also preserves the template's older lockfile. After cloning, copying a template, or resuming work, check outdated Tilebox packages and refresh only the Tilebox packages the project uses:

```bash
uv pip list --python .venv/bin/python --outdated
uv lock --upgrade-package tilebox-workflows --upgrade-package tilebox-datasets --upgrade-package tilebox-storage
uv sync
```

Drop any package from `--upgrade-package` that the project does not depend on. Verify imports and `tilebox workflow build-release --json` after upgrading.

## Declare Lazy Optional Task-Input Libraries

Tilebox loads codecs for geospatial task-field types lazily, without installing those libraries. Explicitly list every library imported by workflow code:

- `odc-geo>=0.5` (`odc.geo.*` grids, `GeoBox`, `GeoboxTiles`, `write_cog`)
- `shapely>=2` (`shapely.*` geometries)
- `pyproj>=3.4` (`pyproj.CRS`)
- `affine>=2` (`affine.Affine`)
- `rasterio` (`rasterio.windows.Window`, warping, non-COG formats)
- `async-geotiff` (`async_geotiff.Window`, COG reads via `tilebox-storage`)
- `cloudpickle` (only if a `Cache` uses `codec="cloudpickle"`)

## Platform-Specific Wheels (PyTorch / ML)

Dynamic runners often execute on Linux CPU or specific CUDA nodes different from a local laptop. Pin explicit `uv` indexes with OS/architecture markers matching the target runner fleet and verify `uv.lock` resolves for Linux:

```toml
[tool.uv.sources]
torch = [
  { index = "pytorch-cu128", marker = "sys_platform == 'linux' and platform_machine == 'x86_64'" },
  { index = "pytorch-cpu", marker = "sys_platform != 'linux' or platform_machine != 'x86_64'" },
]
torchvision = [
  { index = "pytorch-cu128", marker = "sys_platform == 'linux' and platform_machine == 'x86_64'" },
  { index = "pytorch-cpu", marker = "sys_platform != 'linux' or platform_machine != 'x86_64'" },
]

[[tool.uv.index]]
name = "pytorch-cu128"
url = "https://download.pytorch.org/whl/cu128"
explicit = true

[[tool.uv.index]]
name = "pytorch-cpu"
url = "https://download.pytorch.org/whl/cpu"
explicit = true
```

## Keep Large Model Weights Out Of Releases

Exclude checkpoints, weights, and downloaded data in `tilebox.workflow.toml` (`models/**`, `checkpoints/**`, `data/**`, `**/*.ckpt`, `**/*.pt`, `**/*.pth`, `**/*.onnx`). Instead:

- Store private weights in a registered Tilebox storage location accessible to runners (if none exists, ask the user to connect one first).
- Fetch lazily on first task execution (never at import/build time) into a deterministic runner-local cache such as `~/.cache/tilebox/models/<name>/<version>/...`.
- Validate checksum (or minimum byte size) before loading, redownloading corrupt files, and wrap model loading with `@functools.lru_cache(maxsize=1)`. Correctness must hold on a cold runner.
