<div align="center">

# whiplash-1:flash

**Type a sound. Get a sound.**

A small text-to-sound-effects model that fits in a single 1.7 GB file.

**Powered by Stability AI**

[Download](https://github.com/isaiahagi/whiplash/releases/tag/whiplash-1-flash) · [Prompting](#prompting) · [License](#license-and-credits)

</div>

---

> [!IMPORTANT]
> **whiplash-1:flash is not a new or fine-tuned model.** It is [Stable Audio 3 Small SFX](https://huggingface.co/stabilityai/stable-audio-3-small-sfx) by Stability AI, in a third-party 8-bit GGUF conversion, redistributed under a new name. We have not changed the weights.

## At a glance

| | |
|---|---|
| **Task** | Text to sound effects |
| **Base model** | Stable Audio 3 Small SFX (433M parameters) |
| **Text encoder** | T5Gemma (`t5gemma-b-b-ul2`) |
| **Format** | GGUF, `q8_0` (8-bit) |
| **File** | `whiplash-1-flash-q8_0.gguf` |
| **Size** | 1,683,576,512 bytes (about 1.7 GB) |
| **Maximum clip length** | 120 seconds |
| **Prompt language** | English |

## Download

Get `whiplash-1-flash-q8_0.gguf` from the [release page](https://github.com/isaiahagi/whiplash/releases/tag/whiplash-1-flash), or from [`models/`](models/) with Git LFS (`git lfs pull`). Downloading it means you accept the [model terms](licenses/MODEL-TERMS.md).

Check that the file arrived intact (PowerShell):

```powershell
(Get-FileHash .\whiplash-1-flash-q8_0.gguf -Algorithm SHA256).Hash.ToLower()
```

Expected:

```text
bfe435d2c5841868a7025433929ee250e51e491be369a279f341221539c71841
```

## Running it

The file is packaged for [audio.cpp](https://github.com/AtomicBot-ai/audio.cpp) runtimes and uses its `stable_audio` model family.

We have not yet tested this renamed release in any runtime. It is not an Ollama model: `whiplash-1:flash` is the release name, not an `ollama run` target.

## Prompting

Describe the source, the action and the space. These are starting points, not tested samples:

| Goal | Prompt |
|---|---|
| Sports | `basketball bouncing on a hardwood court, empty gym, natural reverb` |
| Impact | `heavy wooden door slamming shut, close microphone` |
| Interface | `short bright confirmation chime, clean, no reverb` |
| Ambience | `light rain on a metal roof, distant thunder` |

Useful settings:

| Setting | Default | What it does |
|---|---|---|
| `duration_sec` | 120 | Clip length. Set it low for one-shot effects. |
| `num_inference_steps` | 8 | Diffusion steps. |
| `seed` | random | Fix it to repeat a result. |

## Limitations

- Made for sound effects, not songs or speech.
- Prompts in languages other than English are not supported.
- Quality and speed of this release have not been benchmarked.

## License and credits

**Powered by Stability AI.**

- The model is distributed under the [Stability AI Community License](https://stability.ai/community-license-agreement). A copy is in [`licenses/`](licenses/). Commercial use requires [registering with Stability AI](https://stability.ai/community-license), and organizations above USD 1,000,000 in annual revenue need an enterprise license.
- Use is also subject to Stability AI's [Acceptable Use Policy](https://stability.ai/use-policy).
- The text encoder is covered by the [Gemma Terms of Use](https://ai.google.dev/gemma/terms), including the use restrictions in Section 3.2. By downloading the model you agree to the [model terms](licenses/MODEL-TERMS.md), which include those restrictions, and you must pass them on if you redistribute it.
- The required attribution is in [`NOTICE`](NOTICE).
- The MIT license in [`LICENSE`](LICENSE) covers only the original text in this repository. **It does not apply to the model weights.**

Original model: Stability AI. This project is not affiliated with or endorsed by Stability AI or Google.
