# On-device autoregressive image generation on a phone

**The goal:** an open-source runtime + app that runs small autoregressive image models 100% on the phone — no cloud, no pay-per-image, no account.

## The problem

1. **To create images with AI today, you either pay per image in the cloud, or you need an expensive PC with a GPU.** Cloud needs good internet, a card, and an account. A GPU PC is out of reach for hundreds of millions of people whose only computer is an Android phone. For them, both paths are closed.

2. **The local-generation apps that exist use diffusion (Stable Diffusion, SDXL and derivatives).** The user has to tune CFG, steps, and sampler by hand, and results often come out "melted". It is an archaic experience: the user does the work the software should do.

3. **There is huge, unmet demand for uncensored models that run on the phone.** In servers and communities, it is one of the most repeated requests — and the supply is almost zero.

## What exists — and what's missing

Autoregressive image models (Grok Imagine / Aurora, GPT-4o image, Nano Banana) work differently: instead of starting from noise and denoising step by step, they predict the image token by token, the way a language model predicts words. Result: prompt in, image out — no CFG, no steps, no hand-tuning.

The best ones are closed and API-only. But open ones exist: Janus-Pro-1B (DeepSeek) and BAGEL (ByteDance). And Janus-Pro-1B already exists as a GGUF of ~1.1 GB (Q4_K_M), ready for phones.

But nobody has shipped it in a phone app. The blocker is technical and specific: mobile runtimes (llama.cpp and friends) were built for text. llama.cpp implemented Janus-Pro only for image *understanding* (PR #16906, November 2025); the VQ decoder is missing — the piece that turns image tokens into pixels. Someone already implemented it on PC (PC-AI project, candle runtime). Nobody has taken it to the phone.

In short: the model exists, the format exists, the proof of concept exists. The mobile runtime and the app around it are missing.

## The project

Build the missing piece: an open-source (MIT) runtime and app that runs small autoregressive image models 100% on the phone.

- **Start:** Janus-Pro-1B (384×384, ~1.1 GB in Q4_K_M), with the VQ decoder implemented for Android.
- **The user downloads the model from Hugging Face and generates offline, on the device.**
- **Distribution:** APK on GitHub — the path this niche already uses for unfiltered content, the way Local Dream does it — with a filtered build on the Play Store, if applicable.
- **Later:** a curated model catalog, presets, and the agent layer: the app understands a request in plain language and handles the details itself. No hand-tuning parameters.

## What this is not

- **Not a wrapped API** (Grok, OpenAI, Gemini): that recreates the paid-cloud model this project exists to break.
- **Not another diffusion / SDXL app** with CFG and steps.
- **Not a promise of Grok Imagine quality in version one.** The first version will be slow and simple. Its goal is to prove it runs.

## Roadmap

- **Phase 0 — Validation:** Janus-Pro-1B generating one image on a Samsung Galaxy A54 (in progress — see [docs/test-log.md](docs/test-log.md)).
- **Phase 1 — Runtime prototype:** VQ decode on Android, one image generated on the device.
- **Phase 2 — Minimal app:** download a model from Hugging Face, type a prompt, generate offline.
- **Phase 3 — Catalog, presets, and agent layer.**
- **Phase 4 — Partnerships and distribution.**

## What I'm looking for

- **Collaborators:** people who know Rust, C++, Kotlin, llama.cpp, ONNX / LiteRT, or have ported a model to a phone before.
- **Testers** with different Android phones — especially low-end devices.
- **A conversation with the developers of Pocket LLM, Blorple, Local Dream, and PocketPal** about integration: the missing piece could live inside an app that already exists; it doesn't have to be a new app.
- **Honest feedback:** where I'm wrong, what I'm underestimating.

## Test log

Real results from a real phone, including the failures: [docs/test-log.md](docs/test-log.md).

## License

MIT. Models keep their original licenses. Unfiltered content is distributed outside the app stores (GitHub / APK), as this niche already does.

---

*Portuguese version: [README.pt-BR.md](README.pt-BR.md) — includes a plain-language summary anyone can understand.*
