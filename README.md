# SNAP (Semantic Normalization via Attached Probes)

SNAP is a real-time, context-aware speech pre-processing (TTS Frontend & ITN) engine.  
Powered by our lightweight **12-Layer Korean SLM (256d)** backbone and pure C++ native optimizations, we introduce **Korean TTS Frontend Engine v3.0**. Japanese and English updates will follow in subsequent releases.

[English](README.md) | [한국어](README_KO.md) | [Official Website](https://snap-libs.github.io/snap/)

---

## 📢 What's New

* **[2026.11.30] [SNAP v3.0 (SLM Architecture Migration) Update Report](docs/SNAP_UPDATE_NOTES_v3.md)** ([한국어](docs/SNAP_UPDATE_NOTES_v3_KO.md)) — Migrated to a 12-Layer SLM (256d) backbone, cutting pack size in half (88.55 MB → 41.17 MB) while improving latency (1.18 ms standard sentence) and pronunciation/normalization accuracy.
* **[2026.11.18] [SNAP-Qwen TTS v1.1 Live Demo Guide (Qwen3-TTS Korean LoRA)](docs/SNAP_QWEN_DEMO.md)** ([Live Demo](https://huggingface.co/spaces/softguy777/snap_voice_demo6)) — Launched live demo integrating SNAP's Qwen normalization mode (`tn_for_qwen`) with a 158-speaker Korean LoRA model of Qwen3-TTS `0.6B`.
* **[2026.11.09] [SNAP Korean Preprocessing Engine v2.1.3 Update (v2.x Notes)](docs/SNAP_UPDATE_NOTES.md)** ([한국어 업데이트 노트](docs/SNAP_UPDATE_NOTES_KO.md)) — Added preprocessing interface (`tn_for_qwen`) for Qwen-TTS support and fixed additional heteronym boundary & numeral reading bugs.
* **[2026.11.04] [SNAP Korean Preprocessing Engine v2.1.2 Update (v2.x Notes)](docs/SNAP_UPDATE_NOTES.md)** ([한국어 업데이트 노트](docs/SNAP_UPDATE_NOTES_KO.md)) — Added 20 context-dependent heteronyms (`-가(價)` & `-권(券·圈·權·拳)`), reinforced pronunciation & loanword edge cases, and updated SNAP SDK to support diverse applications.

---

## 🔗 Key Documentation & Live Demos

### 🚀 SNAP v3.0 (Korean)
* 🆕 **[SNAP v3.0 (SLM Architecture Migration) Update Report](docs/SNAP_UPDATE_NOTES_v3.md)**: 12-Layer SLM (256d) backbone migration, C++ runtime optimizations, and v2.1 vs v3.0 benchmarks
* 📥 **SNAP v3.0 Overview Presentation (PDF)**: [Korean](docs/SNAP_v3.0_Overview_KO.pdf) | [English](docs/SNAP_v3.0_Overview_EN.pdf)
* 🎮 **[SNAP v2.0 Real-time TTS Demo: SNAP-Qwen TTS Integration Demo (Korean LoRA · 158 Voices)](https://huggingface.co/spaces/softguy777/snap_voice_demo6)** ([Demo Guide](docs/SNAP_QWEN_DEMO.md))
* 🎮 **[SNAP v2.0 Real-time TTS Demo: SNAP-Edge-tts 연동 demo](https://huggingface.co/spaces/softguy777/snap_voice_demo4)**
* 🎮 **[SNAP v2.0 Real-time TTS Demo: SNAP-piper tts 연동 demo](https://huggingface.co/spaces/softguy777/snap_voice_demo2)**
* 📑 **[SNAP v2.0 Korean Technical White Paper](docs/SNAP_White_Paper_v2.0.md)**: Distilled Mini BERT backbone, high-performance C++ native optimizations, and latency benchmarks
* 📖 **[SNAP v2.0 Korean Functional Specification](docs/SNAP_KO_v2.0_FUNCTIONAL_SPEC.md)**: Complete coverage of 30 NIKL standard pronunciation articles, contextual disambiguation, and unit normalization
* 📋 **[SNAP v2.0 API Manual](docs/SNAP_REST_API_MANUAL.md)**: Public REST API parameters and integration specifications
* 📊 **[SNAP v3.0 TN CPU Benchmark](docs/CPU_BENCHMARK_SNAP_TN.md)**: Pure-CPU benchmark across 5 CPU microarchitectures & EPYC CCD affinity analysis
---

## 📌 Korean v3.0 Key Features

* **Real-Time Processing Throughput & Compact Footprint**: 12-Layer SLM (256d, INT8 14.0 MB) backbone with pure C++ native optimizations achieves 1.18 ms average latency on standard sentences (~845 FPS, 42 chars) and 0.66 ms on short sentences (~1,514 FPS, 12 chars), shrinking the single encrypted pack (`snap_ko.spak`) to 41.17 MB (81.5 MB Working Set).
* **Pronunciation & Normalization Accuracy**: 
  - Exhaustive verification against the National Institute of Korean Language (NIKL) Standard Pronunciation Rules
  - Restructured Probing Heads for refined semantic analysis and superior disambiguation accuracy
  - Natural loanword pronunciation as spoken by native Korean speakers
* **Versatile User Configuration Options**: 
  - **Automatic Prosodic Phrasing**: Algorithmic generation of punctuation and 3-tier pause tags (`[P1]~[P3]`, SSML `<break>`)
  - **Speech Style Selection (`speech_style`)**: Formal (`formal` / Hasipsio-che), Polite (`polite` / Haeyo-che), Plain (`plain` / Haera-che)
  - **Vowel Length Notation (`vowel_length`)**: Standard Korean phonological vowel length marking
  - **Unit Reading Styles (`unit_style`)**: Flexible reading conversions (e.g., `km/h` → `kiro`, `kiromiteo`, or `kiromiteopeoawa`)
* **Acoustic & Prosodic Metadata for TTS Training & Inference**: In addition to standard G2P phonetic sequences, SNAP provides structured metadata—including POS tags, prosodic pause boundaries, and vowel length markers—which can be fed directly into TTS acoustic models during both dataset training and inference for natural rhythm and breathing.
* **Public REST API**: Openly accessible endpoint for instantaneous evaluation without requiring authentication keys.

---

## 🎙️ SNAP + TTS Integration

TTS engines have varied requirements for text input representations—ranging from raw text to phoneme IDs and graphemes. SNAP flexibly exports normalized text, G2P phoneme sequences, prosodic break tags, and decomposed NFD jamo, making it seamlessly compatible with virtually any TTS architecture.

REST API communication is the standard integration paradigm for SNAP, supporting three deployment modes:
1. **Cloud REST API Integration**: Immediate invocation via the public API endpoint without local installation.
2. **Local REST API Server Integration**: On-premise deployment via standalone SNAP Docker containers.
3. **SNAP SDK Direct Linkage**: Ultra-low-latency direct linking via SNAP C++ Shared Libraries (`.so`, `.dll`).

The following are real-world integration examples connecting SNAP with major TTS architectures:
* **Qwen3-TTS (`0.6B` Korean LoRA)**: Added a dedicated normalization mode (`tn_for_qwen`) suited for TN-trained Qwen3-TTS along with pronunciation calibration for unlearned/missing Korean syllables, integrated with a 158-speaker Korean LoRA model.
  - 🎮 **Interactive Demo**: [SNAP + Qwen3-TTS Korean LoRA (Hugging Face ZeroGPU)](https://huggingface.co/spaces/softguy777/snap_voice_demo6)
  - 📑 **Demo & Technical Guide**: [SNAP-Qwen TTS Demo Overview](docs/SNAP_QWEN_DEMO.md)
* **Cloud TTS (Edge-TTS)**: While Edge-TTS handles raw Korean text reasonably well, integrating SNAP as a frontend provides precision contextual numeral readings, heteronym disambiguation, and dynamic custom dictionaries (`custom_dict`), substantially elevating overall pronunciation quality.
  - 🎮 **Interactive Demo**: [SNAP + Edge-TTS (Hugging Face)](https://huggingface.co/spaces/softguy777/snap_voice_demo4)
  - 📑 **Technical Note**: [Architecture & Benchmark Discussion](https://huggingface.co/spaces/softguy777/snap_voice_demo4/discussions/1)
* **Piper TTS**: Piper's default pre-processor `espeak-ng` provides broad multilingual support but lacks comprehensive handling of complex Korean phonological mutations. Directly mapping SNAP phoneme IDs into Piper's encoder resolves these pronunciation artifacts.
  - 🎮 **Interactive Demo**: [SNAP + Piper TTS (Hugging Face)](https://huggingface.co/spaces/softguy777/snap_voice_demo2)
  - 📑 **Technical Note**: [Model Training with Acoustic & Prosodic Metadata](https://huggingface.co/spaces/softguy777/snap_voice_demo2/discussions/1)
* **F5-TTS**: Tailored to F5-TTS's character/jamo-level flow matching pipeline, SNAP pre-applies phonological variations and decomposes results into Unicode NFD (Leading Consonant, Vowel, Trailing Consonant) prior to synthesis.

### Best Practices for Acoustic Model Training
While hooking SNAP into the inference pipeline of pre-trained models immediately resolves major pronunciation errors, **we strongly recommend standardizing training dataset text labels with SNAP G2P representations during the acoustic model training phase.**

Acoustic models learn duration and pitch contours directly from the transcript conventions of the dataset. Training on consistent, phonologically accurate SNAP G2P transcripts ensures tighter phoneme alignment boundaries and more natural prosodic cadence.

---

## 🚀 SNAP Cloud API

SNAP Cloud API is the standard integration interface for SNAP.  
A public Open SNAP API server is currently operational, allowing anyone to test text normalization in real time without authentication keys.  
*Note: The API endpoint is subject to change, and initial requests may experience brief cold-start latency if the instance is waking from an idle state.*  
For interactive evaluation, using the [SNAP v2.0 Live Demo](https://huggingface.co/spaces/softguy777/snap_voice_demo4) is recommended. Alternatively, test the API via script or terminal as shown below:

* **URL**: `https://snap-api-673324870645.asia-northeast3.run.app/v1/normalize`
* **Method**: `POST`
* **Header**: `Content-Type: application/json`

### Python Example
```python
import requests

url = "https://snap-api-673324870645.asia-northeast3.run.app/v1/normalize"
payload = {
    "text": "2026년 8월 25일 오후 3시 30분에 2호선 3번 출구 앞 ABCTechnology 본사에서 만나요.",
    "custom_dict": {
        "ABCTechnology": "에이비씨 테크놀로지"
    },
    "config": {
        "lang": "ko",
        "prosody_format": "tags"
    }
}

res = requests.post(url, json=payload).json()
print("Normalized:", res["data"]["normalized_text"])
print("Phonemes  :", res["data"]["phonemes"])
# Normalized: 이천이십육년 팔월 이십오일 오후 세시 삼십분에 이호선 삼번 출구 앞 에이비씨 테크놀로지 본사에서 만나요.
# Phonemes  : 이처니심늉년 파뤌 이시보일 오후 세시 삼십뿌네 이호선 삼번 출구 압 에이비씨 테크놀로지 본사에서 만나요.
```

### cURL Example
```bash
curl -X POST "https://snap-api-673324870645.asia-northeast3.run.app/v1/normalize" \
     -H "Content-Type: application/json" \
     -d '{
       "text": "2026년 8월 25일 오후 3시 30분에 2호선 3번 출구 앞 ABCTechnology 본사에서 만나요.",
       "custom_dict": {"ABCTechnology": "에이비씨 테크놀로지"}
     }'
```

For complete parameter specifications and advanced configurations, please consult the [SNAP v2.0 API Manual](docs/SNAP_REST_API_MANUAL.md).

> [!NOTE]
> **Rate Limits & Fair Use Policy**  
> To protect public demo stability and prevent resource exhaustion, the free Cloud API is rate-limited to **1,000 requests/day and max 100 requests/minute** per /24 subnet (exceeding 100 req/min activates a 10-minute cooldown penalty).  
> For large-scale batch processing or dedicated enterprise endpoints, please reach out to us.

---

## 🏢 Enterprise & On-Premise SDK

For air-gapped environments, strict data privacy, and ultra-high-throughput enterprise workloads, SNAP provides standalone Docker containers and native C++ SDK binaries.

* **Air-Gapped Operation**: Full offline deployment without external network egress
* **Flexible Interfaces**: Direct C ABI linking (`.dll`, `.so`) and local REST microservices
* **Batch Processing**: Zero-overhead batch tensor inference (`snap_process_batch`)
* **Inquiries**: [snap.leejh@gmail.com](mailto:snap.leejh@gmail.com)

---

## 📜 License

* Client examples, scripts, and documentation in this repository are licensed under the [MIT License](LICENSE).
* The SNAP Core Engine, model weights, and On-Premise SDKs are proprietary assets governed by separate commercial agreements.
