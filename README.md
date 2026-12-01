# MustardOS extra

Shader, overlay and filter catalogues for Pickles and Wasabi, plus the optimised game profiles.

Libretro cores now build in Roux (`recipes/libretro/`).

## Shaders, overlays and filters

- `shader/`, `overlay/` and `filter/` hold the presets.
- `data/shaders.json`, `data/overlays.json` and `data/filters.json` list them, read from the `main` branch.
- [Community shaders](data/SHADERS.md) and [community overlays](data/OVERLAYS.md) explain how to add your own.

```sh
./presets.py                    # rebuild filters.json and shaders.json
./presets.py --import <muos>    # also copy the presets muOS ships
```

## Optimised profiles

- `optimised/<system>/*.json` holds per game settings.
- `data/optimised.json` collects them, and devices fetch it from the latest release.

```sh
./optimised.sh                  # rebuild data/optimised.json
```

- Pushing a change under `optimised/` builds, signs and releases `optimised.json`.
- With Roux beside this repository, `optimised.sh` also notes any core name Roux does not build.
