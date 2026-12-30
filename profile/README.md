<p align="left">
  <img src="https://raw.githubusercontent.com/eleMusicLabs/.github/main/assets/logo-512.png" width="52" height="52" alt="eleMusic Labs logo" align="left" />
  <strong>eleMusic: Technology for Musicians</strong><br/>
  We build tools for musicians who want to learn a part, arrange a song or share original music. On GitHub you’ll find our open-source score editor, MIDI tools, audio analysis libraries and streaming API.
</p>

<br clear="left"/>

Looking for [eleMusic MCP](https://elemusiclabs.com/mcp/)? **[Set up eleMusic Create in ChatGPT or Claude](https://create.elemusiclabs.com/mcp-setup)**. We build the connector at eleMusic Labs and [eleMusic Inc.](https://elemusic.io/mcp) publishes it.

[Edit MIDI and sheet music for free](https://elemusic.studio/) · [Write a song in eleMusic Create](https://create.elemusiclabs.com/login) · [Stream original music](https://elemusic.fm/)

[Join the eleMusic Discord (18+)](https://elemusic.io/discord) to play ear games, trade feedback on original songs and tell us what to build next.

What changes when the same melody moves from one genre to another? [Hear six arrangements and explore custom song covers](https://elemusiclabs.com/custom-covers/#listen), including [instrumental covers](https://elemusiclabs.com/custom-instrumental-covers/).

[![eleMusic Labs](https://img.shields.io/badge/eleMusic_Labs-elemusiclabs.com-a94027?style=flat-square)](https://elemusiclabs.com)
[![Remote MCP](https://img.shields.io/badge/Remote_MCP-create.elemusiclabs.com%2Fmcp-1e2420?style=flat-square)](https://create.elemusiclabs.com/mcp-setup)
[![npm @elemusic/mcp](https://img.shields.io/badge/npm-%40elemusic%2Fmcp-cb3837?style=flat-square)](https://www.npmjs.com/package/@elemusic/mcp)
[![Free MIDI Studio](https://img.shields.io/badge/Free_MIDI_Studio-elemusic.studio-2563eb?style=flat-square)](https://elemusic.studio)
[![eleMusic.fm](https://img.shields.io/badge/Stream_%26_OpenAPI-elemusic.fm-0f766e?style=flat-square)](https://elemusic.fm/developers)
[![Hugging Face](https://img.shields.io/badge/Hugging_Face-@elemusic-f59e0b?style=flat-square)](https://huggingface.co/elemusic)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-eleMusic-0a66c2?style=flat-square)](https://www.linkedin.com/company/elemusic)
[![Crunchbase](https://img.shields.io/badge/Crunchbase-eleMusic-0288d1?style=flat-square)](https://www.crunchbase.com/organization/elemusic)

---

## Ecosystem, MCP & Open-Source Catalog

| Project / Surface | License / Access | Stack | Links & Permanent Identifiers | Summary |
|---|---|---|---|---|
| **[elemusic-studio-mcp](https://github.com/eleMusicLabs/elemusic-studio-mcp)** | `MIT` Connector + OAuth 2.1 Remote MCP | Streamable HTTP, OAuth 2.1 + PKCE, MCP Apps | [Setup Guide](https://create.elemusiclabs.com/mcp-setup) · [Tool guide](https://elemusiclabs.com/mcp/) · [MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/com.elemusiclabs%2Fmcp/versions/latest) · [npm `@elemusic/mcp`](https://www.npmjs.com/package/@elemusic/mcp) · [Glama](https://glama.ai/mcp/connectors/com.elemusiclabs/mcp) · [DOI `10.5281/zenodo.25079225`](https://doi.org/10.5281/zenodo.25079225) | Use the official **eleMusic Create** connector (`com.elemusiclabs/mcp`) in Claude, ChatGPT, Codex, Gemini, Copilot, VS Code, Cursor and Antigravity. Create five-part MIDI arrangements with synced WAV stems, write songs, plan albums of 2 to 16 tracks or import your own scores and recordings. |
| **[eleMusic-free-midi-studio](https://github.com/eleMusicLabs/eleMusic-free-midi-studio)** | `MIT` (Zero Login, Zero AI) | JS, VexFlow 4.2, PDF.js, Web Audio, FastAPI | [elemusic.studio](https://elemusic.studio) · [PDF to MIDI](https://elemusic.studio/pdf-sheet-music-to-midi) · [Photo to MusicXML](https://elemusic.studio/sheet-music-photo-to-musicxml) · [MIDI Editor](https://elemusic.studio/online-midi-editor) · [MusicXML Viewer](https://elemusic.studio/musicxml-viewer) · [Ringtone Maker](https://elemusic.studio/free-ringtone-maker) · [HF Space](https://huggingface.co/spaces/elemusic/eleMusic-free-midi-studio) · [DOI `10.5281/zenodo.25079230`](https://doi.org/10.5281/zenodo.25079230) | Deterministic multi-track browser MIDI sequencer, Double-Bar Piano Grand Staff editor, client-side scanned-PDF & photo OMR, and `.midi` / Vector PDF / MusicXML 4.0 exporter |
| **[elemusic-melodia](https://github.com/eleMusicLabs/elemusic-melodia)** | `Apache-2.0` | Python, NumPy, SciPy | [PyPI `elemusic-melodia`](https://pypi.org/project/elemusic-melodia/) · [HF Card](https://huggingface.co/elemusic/elemusic-melodia-v1) · [DOI `10.5281/zenodo.25079220`](https://doi.org/10.5281/zenodo.25079220) | Clean-room, AGPL-free implementation of Salamon & Gomez (2012) predominant-melody `f0` contour extraction (`r = 0.9767`, `42.3x` real-time, `0` weights) |
| **[elemusic-voicedetect](https://github.com/eleMusicLabs/elemusic-voicedetect)** | `Apache-2.0` | PyTorch, Safetensors | [PyPI `elemusic-voicedetect`](https://pypi.org/project/elemusic-voicedetect/) · [HF Weights (`6.38 MiB`)](https://huggingface.co/elemusic/elemusic-voicedetect-v1) · [DOI `10.5281/zenodo.25079222`](https://doi.org/10.5281/zenodo.25079222) | AudioSet-free 2D ResSE + Attentive Pooling vocal & speech bleed detector trained from scratch on `CC BY 4.0` / `CC0` audio (`0.9467` ROC-AUC, `0.0000` solo-lead FPR) |
| **[eleMusic.fm Public Streaming API](https://elemusic.fm/developers)** | Zero-Key Public OpenAPI 3.1 | REST, OpenAPI 3.1, Google Cast, OBS Embeds | [elemusic.fm](https://elemusic.fm) · [Swagger UI](https://elemusic.fm/api-docs) | Public & commercial-venue streaming library of Featured Originals and 8 continuous 24/7 genre stations with embeddable web/OBS players and `elemusic.fm/openapi.json` |

---

## Quickstarts

### 1. Connect eleMusic Create Remote MCP (`Claude`, `ChatGPT`, `Gemini`, `VS Code`, `Cursor`)

For web chat, use **eleMusic Create** with `https://create.elemusiclabs.com/mcp` and **OAuth**. Sign in to Create and review access yourself.

- For **[ChatGPT](https://create.elemusiclabs.com/mcp-setup#chatgpt)**, sign in on a desktop browser. Open **Plugins → Add or + → Add custom MCP server** in the sidebar. From **Settings → Plugins**, choose **Browse directory** first. Review the warning and select **Create as a plugin** if you trust the server. Choose **Continue to eleMusic Create** when offered.
- For **[Claude](https://create.elemusiclabs.com/mcp-setup#claude)**, choose **Add to Claude**, check the server address and select **Continue**. Keep the detected OAuth settings, then select **Confirm and add → Connect**.

Already added it? [Finish connecting your existing plugin](https://elemusiclabs.com/mcp/#q-find-elemusic). Select eleMusic Create in a new chat and ask for a free check.

> Call only `elemusic_account_status` from eleMusic Create. Tell me only whether it worked. Spend no credits.

For command-line clients, use the command for your assistant.

```bash
# Claude Code CLI
claude mcp add --transport http elemusic https://create.elemusiclabs.com/mcp

# OpenAI Codex CLI
codex mcp add elemusic --url https://create.elemusiclabs.com/mcp

# Google Gemini CLI (remote server or full extension bundle)
gemini mcp add --transport http elemusic https://create.elemusiclabs.com/mcp
gemini extensions install https://github.com/eleMusicLabs/elemusic-studio-mcp
```

#### How do I turn a prompt into MIDI and WAV stems?

[Listen to the five parts of Night Bus](https://create.elemusiclabs.com/midi-stems) without signing in. To make your own arrangement, connect an eligible Create account and try this prompt.

> Write a 16-bar soul groove in D minor at 104 BPM with flute, piano, electric piano, bass and drums. Save it as MIDI & Stems and send me the private song link.

In Create, confirm the music is yours or in the public domain. Listen to each part and download the ZIP. It includes the full arrangement, individual MIDI files, five aligned stereo WAV stems, a reference mix and timing information. The instruments play newly composed notes. [See the MCP request options](https://github.com/eleMusicLabs/elemusic-studio-mcp#how-do-i-turn-a-prompt-into-midi-and-wav-stems).

### 2. Predominant-Melody Pitch Extraction (`elemusic-melodia`, Apache-2.0)

```bash
pip install elemusic-melodia
```

```python
import elemusic_melodia as melodia

# audio_44k: mono float32 waveform at 44,100 Hz
pitch_hz, confidence = melodia.extract_predominant_f0(audio_44k, sr=44100, guessUnvoiced=False)
```

### 3. Vocal & Speech Bleed Detection (`elemusic-voicedetect`, Apache-2.0)

```bash
pip install elemusic-voicedetect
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

- **Algorithms & Notation:** Justin Salamon & Emilia Gomez (*IEEE TASLP*, 2012), David Robinson (*ReplayGain 1.0*, 2001), **VexFlow** (`MIT`), **Mozilla PDF.js** (`Apache-2.0`), and **Steinberg Bravura SMuFL** (`OFL-1.1`).
- **Open Audio & Score Corpora:** **VocalSet v1.1** (Wilkins et al., ISMIR 2018, `CC BY 4.0`), **LibriSpeech** (Panayotov et al., ICASSP 2015, `CC BY 4.0`), **Deezer Spleeter** (`MIT`), **OpenScore** Quartets & Lieder (`CC0-1.0`), and **VSCO 2 CE / VCSL / Karoryfer** (`CC0-1.0`).
- **Corporate & Official Links:** Operated by **eleMusic Inc.** (Delaware C-Corp, Sacramento, CA) · [elemusiclabs.com](https://elemusiclabs.com) · [create.elemusiclabs.com](https://create.elemusiclabs.com/login) · [elemusic.studio](https://elemusic.studio) · [elemusic.fm](https://elemusic.fm) · [LinkedIn](https://www.linkedin.com/company/elemusic) · [Crunchbase](https://www.crunchbase.com/organization/elemusic) · [YouTube](https://www.youtube.com/@elemusiclabs)
