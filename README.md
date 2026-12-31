# RDNA2 Accelerator for ComfyUI

[**Download v1.0.242 for Windows**](https://github.com/Lokkefey/rdna2-accelerator/raw/refs/heads/main/RDNA2-Accelerator-1.0.242.zip) · [Project page](https://lokkefey.github.io/rdna2-accelerator/) · [Setup and troubleshooting](RDNA2_Setup.txt) · [SHA-256](RDNA2-Accelerator-1.0.242.zip.sha256)

Speed up supported **Wan video** and **Krea2 image** workflows on AMD RDNA2 GPUs. The extension tests your GPU on first use and saves its choices locally. Your prompt, seed, resolution, step count and frame count stay unchanged. Image detail and motion can differ.

## Before you install

**Hardware tested on the Radeon RX 6700 10 GB.** Other RDNA2 cards and integrated GPUs are experimental. All four kernel modules compiled for each target from `gfx1030` to `gfx1036`. Compilation alone cannot verify performance or compatibility on your card.

You need a working Windows portable ROCm setup for your GPU with Python 3.12, PyTorch 2.14.0+rocm10.1.0, HIP 7.16.26385 and gguf 0.19.0. Tested with ComfyUI 0.48.0. Some optimizations require matching ComfyUI or GGUF loader files. Drivers, models and third-party loaders are separate.

## Install

1. Close ComfyUI. Download the **release ZIP** linked above. GitHub’s green Code button downloads the website repository.
2. Extract beside the `ComfyUI` and `python_embeded` folders. Follow the [upgrade instructions](RDNA2_Setup.txt) if an older version is installed.
3. Double-click `Start_RDNA2.cmd`. Press Enter for **Stable** and leave the GPU free during calibration. Allow up to 150 seconds.
4. Look for `READY`, then generate as usual. An `In use` message confirms that a feature ran.

Your regular launcher bypasses the extension. Calibration uses synthetic inputs and runs locally. A failed calibration leaves the accelerator inactive.

## Earlier results on the RX 6700

| Test | Off | Accelerated | Reduction |
| --- | ---: | ---: | ---: |
| Wan GGUF, one clip | 22 min 11 s | 7 min 26 s | **66.5% time** |
| Wan peak PyTorch allocation during sampling | 6,571 MiB | 4,639 MiB | **29.4% memory** |
| Krea2 FP8, three images | 316.14–325.47 s | 307.16 s | **2.8–5.6% time** |

The Wan run used 480 × 704, 37 frames cropped to 34 and 4 + 4 steps. Universal, now called Stable, took 445.98 seconds versus 1,331.02 seconds with the extension off. Fine detail and brightness changed. Timings include loading, sampling and decoding and exclude startup, pre-reads and export.

These benchmarks predate automatic calibration. Results vary. In another four-image Krea2 test with prompt changes, Fast took 3.5% longer overall.

## Presets

| Preset | When to use it |
| --- | --- |
| Stable | Start here for everyday use. |
| Auto | Adapt attention and memory choices to the Wan video size. |
| Fast | Try additional speed optimizations. Check fine details and motion. |
| Precision | Use fewer shortcuts. |
| Off | Compare results using the same launch flags. |

The extension unpacks supported GGUF weights on the GPU, processes Wan attention in smaller pieces and can reduce periodic brightness jumps during decoding. For Krea2, it reuses text calculations and manages reloads between prompts.

## Reporting problems

Include the GPU model, architecture, ComfyUI and ROCm versions, preset and a short description of the failure. Remove private paths, prompts, images and credentials before sharing any logs.
