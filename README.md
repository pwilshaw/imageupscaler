# Image Upscaler

A local fork of **Upscayl** — the free and open-source AI image upscaler built with Real-ESRGAN.

Upscayl lets you enlarge and enhance low-resolution images using advanced AI models, running entirely on your machine with GPU acceleration via Vulkan.

---

## Prerequisites

- **Node.js** (v18+ recommended) — install via [Volta](https://volta.sh) or [nvm](https://github.com/nvm-sh/nvm)
- **A Vulkan-compatible GPU** — required for AI upscaling. Most dedicated GPUs work; most integrated GPUs do not.
- **Git** (optional, for cloning)

## Getting Started

### 1. Install dependencies

```sh
npm install
```

### 2. Run the development server

```sh
npm run start
```

This launches the Electron app in development mode. Logs will appear in your terminal.

### 3. Build for production

```sh
# Package the app for your platform
npm run dist
```

Built artifacts will appear in the `dist/` directory.

## Usage

1. Open Upscayl.
2. Select an image (or a folder for batch processing).
3. Choose an AI model:
   - **General Photo (Real-ESRGAN)** — best all-round model
   - **General Photo (Fast Real-ESRGAN)** — faster, slightly lower quality
   - **General Photo (Remacri)** — good for photos with fine detail
   - **Digital Art** — optimised for illustrations and anime
   - **High Fidelity (HFA2k)** — high-fidelity photo enhancement
   - **Ultrasharp / Ultramix Balanced** — community sharpening models
4. Choose an output scale (2x or 4x).
5. Set an output folder.
6. Click **Upscayl** and wait for the magic.

### Batch Upscaling

Select a folder instead of a single image. Upscayl will process all supported images in that folder sequentially.

> **Note:** When using batch mode, post-processing (compression, format conversion) happens *after* all images have been upscaled. Let the full process complete before checking results.

### Custom Models

You can load additional NCNN models from [upscayl/custom-models](https://github.com/upscayl/custom-models) or convert your own — see the [Model Conversion Guide](https://github.com/upscayl/upscayl/wiki/%F0%9F%96%A5%EF%B8%8F-Model-Conversion---Create-more-AI-models!).

## Troubleshooting

- **No GPU detected / upscaling fails:** Ensure you have a Vulkan-compatible GPU and up-to-date drivers installed.
- **Image looks the same after upscaling:** Upscayl enhances resolution and sharpness of low-res/pixelated images. It cannot fix out-of-focus or motion-blurred photos.
- **macOS: app won't open:** Right-click the app in Finder → Open → confirm in the dialog.
- **Windows SmartScreen warning:** Click "More Info" → "Run Anyway".

For more help, see the [Upscayl Troubleshooting Wiki](https://github.com/upscayl/upscayl/wiki/Troubleshooting).

## Project Structure

```
electron/       # Electron main process
renderer/       # Next.js frontend (React + Tailwind)
common/         # Shared types and utilities
models/         # Bundled AI model definitions
resources/      # Platform-specific binaries (upscayl-ncnn)
scripts/        # Build and test scripts
```

## Documentation

Full documentation is available at [docs.upscayl.org](https://docs.upscayl.org/).

---

## Credits

This project is a fork of [**Upscayl**](https://github.com/upscayl/upscayl) by **Nayam Amarshe** ([@NayamAmarshe](https://github.com/NayamAmarshe)) and **TGS963** ([@TGS963](https://github.com/TGS963)).

- **Original project:** [https://github.com/upscayl/upscayl](https://github.com/upscayl/upscayl)
- **Website:** [https://upscayl.org](https://upscayl.org)
- **Backend (upscayl-ncnn):** [https://github.com/upscayl/upscayl-ncnn](https://github.com/upscayl/upscayl-ncnn)

### Additional Credits

- [Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN/) — Copyright (c) 2021, Xintao Wang
- [HFA2k model](https://openmodeldb.info/models/4x-HFA2k) by Helaman (included as "High Fidelity")
- [Remacri model](https://openmodeldb.info/models/4x-Remacri) by Foolhardy
- [Ultrasharp & Ultramix Balanced models](https://openmodeldb.info/models/4x-UltraSharp) by Kim2091

## License

This project is licensed under the **GNU Affero General Public License v3.0 (AGPL-3.0)** — see [LICENSE](LICENSE) for details.

Real-ESRGAN is licensed separately — see [Real-ESRGAN_LICENSE.txt](Real-ESRGAN_LICENSE.txt).
