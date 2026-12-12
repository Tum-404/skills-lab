# Meme Studio

A static web app for **image & audio processing powered by Rust WebAssembly** — a learning project built hands-on ("learning by doing").

No backend: everything runs in the browser. Rust compiles to WebAssembly, the frontend (Vite + TypeScript) stays 100% static, and the heavy lifting happens off the main thread.

## Features

- **Image / Audio Processing via Rust WebAssembly** — a single Rust engine compiled to Wasm serves both media pipelines
- **Pixel Manipulation** — read and transform raw RGBA pixel buffers (grayscale, invert, blur, sepia, edge detect, …)
- **Audio DSP (Digital Signal Processing)** — process raw sample data: resampling, delay/echo, distortion, filters, FFT-based effects

## Architecture

```
┌─────────────────────────────── Browser ───────────────────────────────┐
│                                                                       │
│  web/ (Vite + TS, static)          meme-engine (Rust → Wasm)         │
│  ┌─────────────────────┐          ┌─────────────────────────────┐     │
│  │ main.ts             │  typed  │  #[wasm_bindgen] exports    │     │
│  │ File → ImageData /  │  arrays │  - process_pixels(u8)       │     │
│  │ AudioBuffer (f32)   │ ──────► │  - process_samples(f32)     │     │
│  │ canvas / audio out  │ ◄────── │  - …                       │     │
│  └─────────────────────┘  results └─────────────────────────────┘     │
└───────────────────────────────────────────────────────────────────────┘
```

### Why this shape?

- **Images** come to the browser as `ImageData` (flat RGBA `u8` arrays) — a perfect fit to hand to Wasm as `Uint8Array`
- **Audio** decodes into an `AudioBuffer` (interleaved `f32` samples) — passed as `Float32Array`
- Wasm runs in a **Web Worker**, so large images / long audio never freeze the UI
- Rust gives performance and memory safety with zero GC jitter; the output is a small, fast binary

## Repository Layout

```
meme-studio/
├── meme-engine/            # Rust → WebAssembly engine
│   ├── Cargo.toml          # crate-type = ["cdylib"] for wasm
│   └── src/lib.rs          # #[wasm_bindgen] exports
└── web/                    # Static frontend (Vite + TypeScript)
    ├── index.html
    ├── vite.config.ts
    └── src/
        ├── main.ts
        └── style.css
```

## Prerequisites

- [Rust](https://rustup.rs) with the wasm target:
  ```sh
  rustup target add wasm32-unknown-unknown
  ```
- [wasm-pack](https://rustwasm.github.io/wasm-pack/):
  ```sh
  cargo install wasm-pack
  ```
- Node.js 20+

## Getting Started

```sh
# 1. Build the Wasm engine → web/src/wasm
cd meme-engine
wasm-pack build --target web --out-dir ../web/src/wasm

# 2. Run the app
cd ../web
npm install
npm run dev          # dev server at http://localhost:5173

# 3. Or build the static bundle (deployable to any static host)
npm run build        # → web/dist
```

## Learning Roadmap (learning by doing)

1. [ ] Wire up Wasm ↔ JS glue: pass an `ImageData` buffer into Rust and back
2. [ ] Pixel manipulation: grayscale, invert, sepia, blur, edge detect
3. [ ] Meme tools: text overlay, borders, classic templates
4. [ ] Audio DSP: delay/echo, distortion, resampling, simple filters
5. [ ] Move processing into a Web Worker for long-running jobs
6. [ ] Export results: PNG (canvas) / WAV (hand-rolled RIFF writer in Rust)

## Notes

- The engine crate panics are forwarded to the browser console via `console_error_panic_hook`
- Wasm is linear-memory: JS and Wasm share buffers by copying `TypedArray` data — keep buffers small or use `memory.grow` patterns as you scale up
