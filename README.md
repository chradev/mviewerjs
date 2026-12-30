#  mViewerJS 
**Part of the [O'Club (Omni-directional Skill Club)](https://www.radevs.net/chradev/O-Club/) open STEAM & Edge AI ecosystem.**

mViewerJS is a single-file, zero-backend browser multi-viewer built on **Local-First / Zero-Bloat** principles using pure HTML, JavaScript and bundling additional materials alongside third-party tools and libraries under their own licenses. It renders educational, scientific, and engineering materials — from children's illustrated books to advanced mathematics, physics, computer science, IT, and system blueprints—directly in the client browser.

### 📖 Architectural Context & Multi-Platform Benchmarks

For a deeper look into the real-world motivation, architectural design, and empirical performance of `mViewerJS`, check out the included **[O’Club Master Blueprint v3.7](https://chradev.github.io/mviewerjs/mviewerjs.html?file=./books/mds/O-Club_Master_Blueprint_v3.7.md)** ([raw Markdown](./books/mds/O-Club_Master_Blueprint_v3.7.md)). In particular, **Sections 14.2 & 14.3** detail the reader's *Local-First / Zero-Bloat* integration, real-time hybrid translation architecture, and comparative benchmark results across multiple hardware and virtualized platforms (Intel Core Gen 3/9/11, macOS, Proxmox VE VMs with/without GPU passthrough, and Raspberry Pi 5 ARM64).

### Three-Tier Hybrid Translation & Edge AI Autonomy (New)

mViewerJS features a floating engine-and-language bar (`● Cloud AI / ● WASM AI / ● Built-in AI | Orig | BG | EN | DE | FR | +`) in the top-right corner when viewing Markdown (`.md`) documents:

- **Three-Tier Cascading Translation Engine:**
  1. **`● Cloud AI` (Default Online):** Fast neural translation via cloud endpoints for maximum contextual fluency and instant response.
  2. **`● WASM AI` (Self-Hosted Offline Engine):** Runs quantized 8-bit (`int8`) **Bergamot / Marian NMT** models locally on the user's CPU via 128-bit WebAssembly SIMD (`./libs/bergamot/models/`). Works 100% offline across all modern browsers and operating systems (Windows, Linux, macOS, Android, iOS; Chrome, Firefox, Edge, Safari) with automatic `Cache API` storage.
  3. **`● Built-in AI` (Browser Edge AI):** Uses the native `Translator` and `LanguageDetector` APIs built into desktop Chromium browsers (Chrome 138+ / Edge 148+) with zero server model transfer after initial download.
- **Cached English Pivot Bridge (`EN Pivot Cache`):** For local engines (`● WASM AI` and `● Built-in AI`), English acts as a cached intermediate hub when translating into third languages (e.g., `BG ➔ EN ➔ DE/FR`), avoiding redundant first-pass computation on subsequent switches.
- **Zero-Bloat 3-Tier Model Resolution (Local ➔ radevs.net ➔ Hugging Face CDN):** To keep the repository lightweight without large binary files, WASM models are resolved automatically from local storage (`./libs/bergamot/models/<pair>/`, skipped on `github.io`), falling back to the primary mirror (`radevs.net`) for core pairs (`bgen`, `enbg`, `ende`, `enfr`) and Hugging Face public Mozilla/Bergamot mirrors for extra languages added via **+**. Hovering over the active language button displays the loaded model pair and source.
- **Syntax, Formula & Asset Protection:** Pre-parse guards mask code blocks, KaTeX equations, raw HTML tags (`<img>`, `<a>`), and relative asset paths using tokenization-safe markers (`X99nX`), keeping layouts and images intact across all translation modes.
- **Custom Languages & Print Integrity:** Readers can add extra languages via **+** (persisted in `localStorage`), while `@media print` rules automatically hide UI controls for clean **Print to PDF** exports.
- **Dynamic Table of Contents (`📑 Contents`):** Automatically generates a collapsible, translation-aware Table of Contents from Markdown headings (`H1–H4`) directly beneath the language bar, supporting smooth scrolling, auto-fit dropdown width (`_tocAutoFitWidth`), and automatic hiding in `@media print`.
- **Linux / ARM64 Non-Blocking Language Detection & Warmup Guard:** Prevents translation stalls on platforms where Chromium's native `Translator` or `LanguageDetector` APIs are unsupported or pending (such as Raspberry Pi 5 / Debian 13 `aarch64`), using fast script heuristics in `Cloud AI` mode, a 1-second timeout fallback, and availability checks before native model initialization.
- **KaTeX Math Typography:** Renders inline (`$...$`, `\(...\)`) and display (`$$...$$`, `\[...\]`) LaTeX formulas cleanly via KaTeX, using pre-parse regex guards to protect equations and code blocks.
- **Table & Print Integrity:** Preserves table borders and inline code styling across translations, and hides the toolbar in `@media print` for clean **Print to PDF** exports.

### Directory Layout for Offline WASM Models

To enable `● WASM AI` without external internet access, place the WebAssembly runtime and quantized `int8` language pairs inside `./libs/bergamot/`:

- `./libs/bergamot/bergamot-translator-worker.js` & `bergamot-translator-worker.wasm`
- `./libs/bergamot/models/<pair>/` (`bgen`, `enbg`, `ende`, `enfr`, etc., containing `model.<pair>.intgemm.alphas.bin`, `lex.50.50.<pair>.s2t.bin`, and `vocab.<pair>.spm`)

If the `models/` directory is omitted (such as on GitHub Pages or lightweight clones), `mViewerJS` automatically fetches and caches the required model files on demand from `radevs.net` and Hugging Face CDN.

The main features of mViewerJS are to help in the visualization of files like MD, PDF, MIDI, etc. The visualization is supported by a single file,  mviewerjs.html and includes:
- Markdown viewer
- PDF flip book viewer based on dFlip and ViewerJS libraries
- MP3 and MIDI support for PDF flip book visualization based on dFlip
- Visualization while playing MP3 and MIDI files
- [A polygon and Koch fractals viewer](pgviewer)

 The following libraries are used in the project:
 - <a href="https://github.com/bahadirdogru/Turn.js-5/tree/master" target="_blank"> bahadirdogru / Turn.js-5 </a>
 - <a href="https://github.com/dearhive/dearflip-js-flipbook" target="_blank"> dearhive / dearflip-js-flipbook </a>
 - <a href="https://github.com/jazz-soft/JZZ" target="_blank"> jazz-soft / JZZ </a>
 - <a href="https://github.com/hvianna/audioMotion-analyzer/tree/master" target="_blank"> hvianna / audioMotion-analyzer </a>
 - <a href="https://cdnjs.com/libraries/KaTeX" target="_blank">KaTeX / KaTeX (ver. 0.19.1)</a>
 - <a href="https://github.com/markedjs/marked" target="_blank"> markedjs / marked </a>
 - <a href="https://github.com/fengyuanchen/viewerjs" target="_blank"> fengyuanchen / viewerjs </a>


Find demo on: <a href="https://chradev.github.io/mviewerjs/" target="_blank">https://chradev.github.io/mviewerjs/</a>
 
