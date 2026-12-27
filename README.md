# tungsten

Tungsten is a Rust terrain renderer and prop editor built on SDL3 GPU. It raycasts a heightmap, streams nearby terrain tiles and glTF props, and draws water meshes and an ocean plane.

## Quick start

Run all commands from the repository root. Install the following before building any of the binaries.

- A current stable Rust toolchain (2024 edition) and C/C++ compilers
- SDL3 development libraries discoverable through `pkg-config`
- Shaderc's `glslc` on your `PATH` to compile the shaders to SPIR-V

The renderer and editor also need a display and a Vulkan-capable GPU and driver.

**On a fresh clone, [prepare a worldmap from World Machine exports](#build-a-worldmap-from-world-machine-exports)** or [generate a demo island](#optional-demo-without-world-machine). Git excludes the source maps in `assets/untracked/` and the generated packages in `assets/worldmaps/`.

Both applications read [config.toml](config.toml) at startup. If you already have a worldmap package, set `worldmap` to its `manifest.toml`. The checked-in configuration uses `assets/worldmaps/continent_water/manifest.toml`.

### Run the renderer

```sh
cargo run --release --bin tungsten
```

### Run the prop editor

```sh
cargo run --release --bin tungsten_editor
```

To build all six binaries without launching them, run `cargo build --release --bins`. Run the test suite with `cargo test`.

## Build a worldmap from World Machine exports

Export four maps covering the same area from **World Machine**. Save them in `assets/untracked/`, then use `build_worldmap` to turn them into a tiled package for Tungsten.

| World Machine output | Tool argument | Format |
| --- | --- | --- |
| Terrain height | `--height-input` | Raw, unsigned 16-bit little-endian samples (R16) |
| Diffuse color | `--color-input` | PNG matching the terrain dimensions |
| Water height | `--water-height-input` | Grayscale PNG with nonzero water along at least one edge for ocean detection |
| Water flow | `--water-flow-input` | PNG matching the water height dimensions. Tungsten uses the red and green channels. |

Adapt these filenames and sizes to your exports. Choose a new output directory to avoid overwriting an existing map. The `--` separator passes the remaining arguments to `build_worldmap`.

```sh
cargo run --release --bin build_worldmap -- \
  --height-input "assets/untracked/continent Height Output 16384.r16" \
  --height-size 16384x16384 \
  --color-input "assets/untracked/continent Material Output 16384_diffuse.png" \
  --water-height-input "assets/untracked/continent_Height Output_16384_water.png" \
  --water-flow-input "assets/untracked/continent Water Flowmap 16384.png" \
  --output assets/worldmaps/continent \
  --tile-size 1024 --tile-padding 2 \
  --far-height-size 2048x2048 --far-color-size 4096x4096 \
  --horizontal-scale 0.5 --height-scale 535.5 \
  --water-simplify-error 0.5 --name continent
```

Replace the active `worldmap` line in [config.toml](config.toml) with the path to the generated manifest.

```toml
worldmap = "assets/worldmaps/continent/manifest.toml"
```

- Each terrain dimension must be divisible by the tile size and the corresponding dimensions of both far maps. Water can use a different resolution as long as its dimensions are divisible by the terrain tile counts.
- `--horizontal-scale` sets world units per terrain pixel. `--height-scale` sets the world height of an R16 sample of 65535.
- `--water-simplify-error` defaults to `0.0`, which disables simplification. A positive value limits water surface simplification error in world units while preserving rims, tile borders and skirts.

See [Worldmaps](docs/worldmaps.md) for the package layout, water generation and tile formats.

## Renderer controls

The renderer starts in freecam with the mouse captured.

| Input | Action |
| --- | --- |
| Mouse or arrow keys | Look around |
| `Q` / `E` | Turn left / right |
| `W` `A` `S` `D` | Move horizontally |
| `R` / `F` | Rise / descend in freecam |
| `G` | Switch between freecam and walking with gravity |
| `Space` | Jump in gravity mode |
| Scroll / `Shift` + scroll | Adjust eye height / movement speed in gravity mode |
| `F3` | Cycle height sources, ray hits, normal lighting, depth and off when `render_debug_visuals = true` |
| `F11` | Start or stop recording a camera trace |
| `Esc` | Quit |

## Prop editor

The editor opens the same worldmap as the renderer. Newly generated maps have an empty prop catalog. To add a prop, create `props/assets/` inside the worldmap directory, put a glTF or GLB model there, and add a TOML file to `props/catalog/` before starting the editor. For example, `props/catalog/rock.toml` can reference a model relative to the worldmap root.

```toml
id = "rock"
model_path = "props/assets/rock.glb"
```

1. Fly to the area using the freecam controls. Press `Tab` to toggle between flying and using the cursor.
2. Press `M` to release the cursor and open **Props**. Choose a prop, then `Shift` + left-click on loaded terrain to place it.
3. Left-click an instance to select it. Press `W`, `E` or `R` to move, rotate or scale it with the on-screen handles. Use **Selected Prop** for precise values and click **Apply metadata** after editing TOML metadata.
4. Press `Ctrl` + `S` to write changed tiles to `props/tiles/`. Press `Esc` to quit. If tiles have unsaved changes, the editor offers to save, discard or cancel.

Git ignores editor saves under `assets/worldmaps/`. Back up your prop files separately. See [Worldmaps](docs/worldmaps.md#props) for catalog and instance formats.

## Runtime settings

Restart the application after editing [config.toml](config.toml). Missing keys use [built-in defaults](src/config.rs).

| Setting | Effect |
| --- | --- |
| `start_x`, `start_y`, `start_height` | Initial camera position in world units. Adjust these for the size and elevation of your map. |
| `tile_cache_radius` | `1` keeps up to 3 × 3 near tiles resident. `2` keeps up to 5 × 5 and uses more VRAM. |
| `performance_render_scale` | Internal rendering resolution relative to the window. Lower it for speed or use `1.0` for full resolution. |
| `present_mode` | `"vsync"` for display pacing, `"immediate"` for throughput, or `"mailbox"` for low latency without tearing where supported. |
| `max_framerate` | CPU-side frame cap. Set to `0.0` to disable the cap. |

See [Terrain renderer](docs/terrain-renderer.md) for ray traversal, height LOD, normal detail and debug views.

## Camera benchmarks

`F11` records camera position and orientation every 10 submitted frames to `recordings/camera-*.tsv`. Replay a checked-in trace or substitute your own file.

```sh
cargo run --release --bin tungsten -- --replay-camera recordings/camera-1783262251962.tsv
```

Replay runs fullscreen, interpolates between samples and exits after the last frame. It honors `present_mode` and `max_framerate`. The terminal FPS summary skips the first 10 frames. Replay also writes average, minimum and maximum FPS in 10-frame groups to `/tmp/tungsten-replay-fps-*.csv`.

## Heightmap and colormap tools

These optional tools process individual files. The examples use the [demo source files](#optional-demo-without-world-machine). For World Machine exports, substitute your paths and dimensions. R16 files have no header, so specify their size as `WIDTHxHEIGHT`.

### max_height_mip

Reduce a heightmap by keeping the highest point in each block. Each output dimension must divide the input dimension evenly. `build_worldmap` already generates its own far height map.

```sh
cargo run --release --bin max_height_mip -- \
  --input assets/untracked/demo/height.r16 --input-size 2048x2048 \
  --output assets/untracked/demo/max.r16 --output-size 256x256
```

### upsample_heightmap

Enlarge an R16 heightmap using bilinear interpolation.

```sh
cargo run --release --bin upsample_heightmap -- \
  --input assets/untracked/demo/height.r16 --input-size 2048x2048 \
  --output assets/untracked/demo/height-4k.r16 --output-size 4096x4096
```

### upsample_colormap

Enlarge a PNG using 4 × 4 Bayer dithering to preserve the original palette. The tool reads the input dimensions from the PNG and writes an RGBA PNG.

```sh
cargo run --release --bin upsample_colormap -- \
  --input assets/untracked/demo/color.png \
  --output assets/untracked/demo/color-4k.png --output-size 4096x4096
```

## Optional demo without World Machine

If you don't have terrain data, use ImageMagick 7 to create a small island with a constant ocean level.

```sh
mkdir -p assets/untracked/demo
magick -size 2048x2048 radial-gradient:white-black -depth 16 -endian LSB gray:assets/untracked/demo/height.r16
magick -size 2048x2048 radial-gradient:'#557644-#d9c489' -depth 8 assets/untracked/demo/color.png
magick -size 512x512 xc:'gray(20%)' -depth 16 assets/untracked/demo/water.png
magick -size 512x512 xc:'gray(50%)' -depth 8 assets/untracked/demo/flow.png
```

Package the four files with `build_worldmap`. The map spans 8192 × 8192 world units, so you can keep the camera position in `config.toml`.

```sh
cargo run --release --bin build_worldmap -- \
  --height-input assets/untracked/demo/height.r16 \
  --height-size 2048x2048 \
  --color-input assets/untracked/demo/color.png \
  --water-height-input assets/untracked/demo/water.png \
  --water-flow-input assets/untracked/demo/flow.png \
  --output assets/worldmaps/demo \
  --tile-size 512 \
  --far-height-size 256x256 \
  --far-color-size 512x512 \
  --horizontal-scale 4.0 \
  --height-scale 400.0
```

Replace the active `worldmap` line in [config.toml](config.toml) and launch either application using the [quick start commands](#quick-start).

```toml
worldmap = "assets/worldmaps/demo/manifest.toml"
```
