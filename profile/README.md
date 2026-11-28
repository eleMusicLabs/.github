<p align="left">
  <img src="https://raw.githubusercontent.com/eleMusicLabs/.github/main/assets/logo-512.png" width="56" height="56" alt="eleMusic Labs logo" align="left" style="margin-right: 14px;" />
  <strong>eleMusic Labs</strong><br/>
  Open browser MIDI &amp; sheet music tools, clean-room Apache-2.0 Music Information Retrieval (MIR) libraries, and symbolic + audio music research.
</p>

<br clear="left"/>

[![Free MIDI Studio](https://img.shields.io/badge/Browser_DAW-elemusic.studio-2563eb?style=flat-square)](https://elemusic.studio)
[![Hugging Face Hub](https://img.shields.io/badge/Hugging_Face-@elemusic-f59e0b?style=flat-square)](https://huggingface.co/elemusic)
[![HF Collection](https://img.shields.io/badge/HF_Collection-Open_Music_%26_MIR-eab308?style=flat-square)](https://huggingface.co/collections/elemusic/elemusic-open-music-mir-and-yue2-tools-6b0a53fa62edc30a0fe65ec8)
[![eleMusic Studio](https://img.shields.io/badge/AI_Studio-studio.elemusiclabs.com-0f172a?style=flat-square)](https://studio.elemusiclabs.com)

---

## Open-Source Software & Research Catalog

We build practical, license-clean tools for musicians, audio engineers, and MIR researchers - from zero-AI browser notation/MIDI workflows to AGPL-free pitch extractors and AudioSet-free vocal bleed detectors.

| Project | License | Stack | Links | What It Solves |
|---|---|---|---|---|
| **[eleMusic-free-midi-studio](https://github.com/eleMusicLabs/eleMusic-free-midi-studio)** | `MIT` | JS, VexFlow 4.2, PDF.js, Web Audio, FastAPI | [elemusic.studio](https://elemusic.studio) · [HF Space](https://huggingface.co/spaces/elemusic/eleMusic-free-midi-studio) | Zero-login, zero-AI multi-track browser MIDI DAW, Double-Bar Piano Grand Staff editor, client-side scanned-PDF OMR, and `.midi` / Vector PDF / MusicXML 4.0 exporter |
| **[elemusic-melodia](https://github.com/eleMusicLabs/elemusic-melodia)** | `Apache-2.0` | Python, NumPy, SciPy | [HF Card](https://huggingface.co/elemusic/elemusic-melodia-v1) | Clean-room, **AGPL-free** implementation of Salamon & Gomez (2012) predominant-melody `f0` contour extraction (`r = 0.9767`, `42.3x` real-time, `0` weights) |
| **[elemusic-voicedetect](https://github.com/eleMusicLabs/elemusic-voicedetect)** | `Apache-2.0` | PyTorch, Safetensors | [HF Weights (`6.38 MiB`)](https://huggingface.co/elemusic/elemusic-voicedetect-v1) | **AudioSet-free** 2D ResSE + Attentive Pooling vocal & speech bleed detector trained from scratch on `CC BY 4.0` / `CC0` audio (`0.9467` ROC-AUC, `0.0000` solo-lead FPR) |
| **[yue2-sft-kto-trainer](https://github.com/eleMusicLabs/yue2-sft-kto-trainer)** | `Apache-2.0` | PyTorch, Safetensors | [HF Trainer](https://huggingface.co/elemusic/yue2-sft-kto-trainer) | Rejection-sampling SFT-warmup + cadence-preserving (`MUSIC_END`) KTO LoRA trainer & CUDA-graph-safe semantic delta loader for `m-a-p/YuE2-3B` |
| **YuE2-3B Research LoRAs** | `CC BY-NC 4.0` | Safetensors (`YuE2-3B`) | [kto-v3 (Rank-32)](https://huggingface.co/elemusic/YuE2-3B-elemusic-kto-v3) · [lead-v1 (Rank-16)](https://huggingface.co/elemusic/YuE2-3B-elemusic-lead-v1) | Non-commercial research adapters trained strictly on pre-1900 `CC0` / Public-Domain scores to eliminate vocal bleed and runaway `360s` truncations |

---

## Quickstarts

### 1. Predominant-Melody Pitch Extraction (`elemusic-melodia`, Apache-2.0)

```bash
pip install git+https://github.com/eleMusicLabs/elemusic-melodia.git
```

```python
import elemusic_melodia as melodia

# audio_44k: mono float32 waveform at 44,100 Hz
pitch_hz, confidence = melodia.extract_predominant_f0(audio_44k, sr=44100, guessUnvoiced=False)
```

### 2. Vocal & Speech Bleed Detection (`elemusic-voicedetect`, Apache-2.0)

```bash
pip install git+https://github.com/eleMusicLabs/elemusic-voicedetect.git
```

```python
import torch
from voicedetect import from_pretrained

model, extractor, cfg = from_pretrained("elemusic/elemusic-voicedetect-v1", device="cpu")
with torch.no_grad():
    probs = torch.sigmoid(model(extractor(vocal_stem_16k, mix_16k)))  # (B, 3): [voice, speech, sing]
```

---

## Scientific & Open-Source Acknowledgments

We believe open music tooling works best when upstream papers, open datasets, and community builders are credited clearly:
- **Algorithms & Notation:** Justin Salamon & Emilia Gomez (*IEEE TASLP*, 2012), David Robinson (*ReplayGain 1.0*, 2001), **VexFlow** (`MIT`), **Mozilla PDF.js** (`Apache-2.0`), and **Steinberg Bravura SMuFL** (`OFL-1.1`).
- **Open Audio & Score Corpora:** **VocalSet v1.1** (Wilkins et al., ISMIR 2018, `CC BY 4.0`), **LibriSpeech** (Panayotov et al., ICASSP 2015, `CC BY 4.0`), **Deezer Spleeter** (`MIT`), **OpenScore** Quartets & Lieder (`CC0-1.0`), and **VSCO 2 CE / VCSL / Karoryfer** (`CC0-1.0`).
- **YuE2 Research Community:** **HKGAI / HKUST / Multimodal Art Projection (`m-a-p/YuE2-3B`)**, plus **`@stevensu`** and **`@Mothersuperior`** for pioneering community `YuE2` LoRA experimentation.

---

## Products by eleMusic Inc.

- **[elemusic.studio](https://elemusic.studio)** - 100% free, open-source, zero-AI browser MIDI workstation & sheet music converter (`MIT`).
- **[eleMusic Studio](https://elemusiclabs.com)** ([Sign In](https://studio.elemusiclabs.com)) - Full 48 kHz studio song production, custom vocals, brand jingles, clean style parodies, and score-conditioned arrangements.
- **[elemusic.fm](https://elemusic.fm)** - Calm, licensing-clean multi-room background music streaming for healthcare clinics, dental practices, spas, and workplaces.
