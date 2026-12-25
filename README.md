# ZURA ABC GPU Importer

**A faster way to turn Alembic poly-mesh animation into native Blender shape-key animation.**

ZURA ABC GPU Importer reads `.abc` mesh samples directly through a compiled Alembic backend instead of asking Blender to evaluate the Alembic cache frame-by-frame through the usual modifier/depsgraph path. The result is a streamlined bake workflow for VFX artists working with large, stable-topology caches.

## Version 0.2.2

New bakes now start on the correct pose, including when **Skip Identical** skips several samples at the beginning. Re-bake an existing cache to apply the fix.

![Fast Baker Direct after baking 24 samples in Blender 5.3.0](docs/fast-baker-direct.png)

## Why it exists

Alembic is excellent for moving geometry between DCCs, but heavy caches can become frustrating when you need the animation converted into editable Blender data. This add-on is designed around that specific bottleneck.

## Key features

- Direct `.abc` sample reads through the Alembic C++ library
- Builds the result mesh once, then bakes animation into shape keys
- Applies Alembic parent transforms during sampling for more faithful orientation
- Optional CUDA max-delta comparison for **Skip Identical** on supported NVIDIA GPUs
- Scan-first workflow showing mesh, sample, vertex and face information
- Configurable start/end timeline range
- Cancellable bake with progress/status feedback
- Leaves already baked shape keys intact if a bake is cancelled

## Current scope

We tested clean installations of this ZIP in Blender 5.1.1 and 5.3.0 on 64-bit Windows. Both versions passed the 24-sample playback check, repeated samples, custom frame ranges and rejection of changing topology. CUDA comparison and cancellation were not tested.

- Windows 64-bit, CPython 3.13, built for Blender 5.1
- Poly-mesh Alembic caches
- Stable / non-heterogeneous topology required for shape-key baking
- Defaults to the first poly mesh found, with optional explicit mesh path

The native Alembic reader works without CUDA. With **Skip Identical** enabled, the optional GPU comparison checks each sample against the starting shape.

## Install

1. Download [ZURA_ABC_GPU_Importer_Blender51_Win64.zip](https://github.com/ZURAVFX/ZURA-ABC-GPU-Importer/raw/refs/heads/main/dist/ZURA_ABC_GPU_Importer_Blender51_Win64.zip) and leave it zipped.
2. In Blender, open **Edit → Preferences → Add-ons**.
3. Choose **Install from Disk…** and select the ZIP file.
4. Enable **Fast Baker Direct ABC GPU**.
5. In the 3D Viewport, press **N** if the sidebar is hidden, select **Fast Baker** and open **Fast Baker Direct**.
6. Choose an Alembic file, run **Scan Alembic**, set the frame range, then use **Bake Direct Alembic**.

> The internal add-on name is currently **Fast Baker Direct ABC GPU**. ZURA ABC GPU Importer is the public project/release name.

## Notes

- Shape keys require matching vertex topology across samples. Heterogeneous-topology caches are rejected rather than producing unsafe geometry.
- GPU comparison is optional. The direct Alembic reader is the main acceleration path.
- This is an early public release. Please use GitHub Issues for reproducible bugs and compatibility reports.

## Credits

Created by **ZURA VFX** for production VFX and motion-design workflows.

Alembic, Imath, pybind11, Blender and NVIDIA/CUDA are third-party projects/trademarks belonging to their respective owners.
