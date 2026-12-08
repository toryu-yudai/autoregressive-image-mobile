# Test log — Janus-Pro-1B on a real phone

Real results, including the failures. Updated as testing proceeds.

## Setup

- **Date:** 2026-12-08
- **Device:** Samsung Galaxy A54 (SM-A546E, Exynos 1380, 6 GB RAM)
- **Browser:** Chrome on Android
- **Model:** Janus-Pro-1B (DeepSeek), via Transformers.js / ONNX with WebGPU
- **Test page:** https://muse.ai/s/teste-janus-pro-1b-no-celular-xqd6xoxmuxctvls/HTqXmRqBZvFt8pIA7tbAhW66YYXfxtOHd1T3qiQvksE

## Results

### 1. WebGPU works on this phone

- WebGPU detection: **OK, shader-f16: yes.**
- The phone's Chrome has working WebGPU. The hardware/API side is not the problem.

### 2. Transformers.js never loaded (page bug, diagnosed)

- First attempt: the library failed to load from the CDN (jsDelivr).
- After a 3-CDN fallback was added (jsDelivr, Fastly mirror, unpkg), all three scripts **downloaded fine, within the same second** — but the library never appeared as a global.
- **Diagnosis:** the file the page loads — `dist/transformers.min.js` from `@huggingface/transformers` v3.7.2 — is an **ES module, not a UMD bundle**, so a classic `<script>` tag never exposes a global. Switching CDNs cannot fix it, because all three serve the same file. The fix is loading it as a module (`type="module"` + `import`) or using the v2 UMD build (`@xenova/transformers`).
- Status: diagnosed, fix pending.

### 3. Plan B demo crashes the browser (~8x)

- The external demo (Paul Kinlan's Web AI Showcase, `paulkinlan.github.io/web-ai-showcase`) crashed Chrome about 8 times while downloading the model, never completing.
- **Likely cause:** memory. The model is ~1.4–1.8 GB (q4f16) and the WebGPU render process needs around 4 GB; on a 6 GB phone with Android and Chrome already using part of it, the system kills the tab. This matches a published report of the same demo needing a ~4 GB render process.

## Conclusion so far

- **The browser/WebGPU route is too heavy for a 6 GB phone.** The model never even gets to generate an image — the tab dies during download.
- **The path forward is a native runtime** with real memory control (memory-mapping the model file, quantization, streaming weights) instead of loading everything into a browser tab.
- The embedded test still hasn't actually run a generation. That is the next step: fix the module loading, and — in parallel — start the native prototype (Phase 1).
