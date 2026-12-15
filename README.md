# WebP Image Converter

A fast, privacy-first batch image converter built to run **100% in your browser** using **WebAssembly (WASM)** and **Web Workers**. Convert JPG, PNG, AVIF, and WebP images into optimized WebP files instantly without ever uploading your files to a server.
<br><br>
Demo: 
**Live Demo:** [webpimageconverterwasm.netlify.app](https://webpimageconverterwasm.netlify.app/)
---

## Features

- **100% Client-Side & Private:** All image decoding, resizing, and WebP encoding happen locally on your device. Zero server uploads and zero cloud file-size limits.
- **Native-Speed WebAssembly Engine:** Powered by [`@jsquash/webp`](https://www.npmjs.com/package/@jsquash/webp) (Google's `libwebp` compiled to WASM) for consistent, high-efficiency compression across all modern browsers—including Safari/iOS.
- **Non-Blocking UI:** Heavy image processing runs in a dedicated background **Web Worker** using `OffscreenCanvas` and zero-copy `ArrayBuffer` transfers so the interface stays smooth at 60 FPS.
- **Adjustable Compression Quality:** Fine-tune quality from `1%` to `100%` or use quick presets (`65%`, `80%`, `90%`), with instant file-size savings calculation.
- **Precision Image Resizing:**
  - **Original Size:** Keep native resolution.
  - **By Percentage (%):** Scale images proportionally with quick presets (`25%`, `50%`, `75%`).
  - **Custom Dimensions (px):** Specify width and/or height with quick presets (`HD 1280px`, `FHD 1920px`), optional **aspect-ratio locking**, and **upscale protection** to prevent smaller images from being enlarged.
- **Batch Processing & ZIP Download:** Drag and drop multiple images at once, reprocess them whenever settings change, and download files individually or bundled together into a single `.ZIP` archive via [`fflate`](https://www.npmjs.com/package/fflate).

## Tech Stack

- **Framework:** [SvelteKit](https://svelte.dev/) (Svelte 5 Runes) + TypeScript
- **Styling:** [Tailwind CSS](https://tailwindcss.com/)
- **WebP Codec (WASM):** [`@jsquash/webp`](https://github.com/jamsinclair/jSquash)
- **ZIP Archiver:** [`fflate`](https://github.com/101arrowz/fflate)
- **Concurrency:** Web Workers API + `OffscreenCanvas`

## Project Structure

```text
Webp-Converter/
├── src/
│   ├── lib/
│   │   ├── assets/              # Static assets & favicon
│   │   └── workers/
│   │       └── webp.worker.ts   # Background Web Worker for resizing & WASM encoding
│   └── routes/
│       ├── about/
│       │   └── +page.svelte     # Product overview, open-source credits & developer info
│       ├── +layout.svelte       # Sticky navigation bar & global layout
│       └── +page.svelte         # Main converter UI, drag-and-drop & batch ZIP export
├── static/                      # Public static files
├── vite.config.ts               # Vite config (excludes @jsquash/webp from pre-bundling)
└── package.json
```

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v18 or newer recommended)
- `npm`

### Installation & Local Development

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/](https://github.com/)<your-username>/Webp-Converter.git
   cd Webp-Converter
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Start the development server:**
   ```bash
   npm run dev
   ```
   Open `http://localhost:5173` in your browser.

### Building for Production

To create a production build:

```bash
npm run build
```

> **Static Hosting Tip:** Because this app runs 100% client-side, you can configure `@sveltejs/adapter-static` with `export const prerender = true` to deploy the compiled `build/` output directly to **GitHub Pages**, **Netlify**, **Cloudflare Pages**, or **cPanel**.

## Open-Source Credits

This project relies on the work of the open-source community:

- **[@jsquash/webp](https://www.npmjs.com/package/@jsquash/webp)** — WebAssembly port of Google's `libwebp` (`Apache-2.0` / `BSD-3-Clause`)
- **[fflate](https://www.npmjs.com/package/fflate)** — High-performance client-side ZIP compression (`MIT`)
- **[SvelteKit](https://svelte.dev/)** & **[Tailwind CSS](https://tailwindcss.com/)** (`MIT`)

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).
