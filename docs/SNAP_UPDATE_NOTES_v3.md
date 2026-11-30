# SNAP v3.0 (SLM Architecture Migration) Update Report

> **Date**: 2026-11-30  
> **Target Engine**: SNAP Korean Preprocessing Engine **v3.0.0** (`snap_cpp.dll`, `models/ko`, `snap_ko.spak`)  
> **Backbone Model**: `snap_ko_slm_rtd_12l_v1.0_int8.onnx` (12-Layer SLM-RTD, 256d, INT8, **14.00 MB**)  
> **Benchmark Environment**: Windows 11 x64, 13th Gen Intel Core i7-13700KF, Pure CPU Native (ONNX Runtime CPU, MSVC Release)

[English](SNAP_UPDATE_NOTES_v3.md) | [한국어](SNAP_UPDATE_NOTES_v3_KO.md) | [v2.x Update Notes](SNAP_UPDATE_NOTES.md) | [Back to Main README](../README.md)

---

## 1. Overview (v2.1 vs v3.0 Summary)

**SNAP v3.0** migrates the Korean preprocessing engine from the legacy 4-Layer 768d BERT (`58.45 MB`) backbone to a dedicated **12-Layer 256d Korean SLM-RTD (`14.00 MB`, INT8) backbone + 24 pure C++ FMA Probing Heads + `MorphTrie v3.0` morphology head**, alongside C++ runtime optimizations across thread pooling, memory layout, and single-pass `.spak` archive loading.

| Metric | Legacy 4L BERT (768d) | New v3.0 (12L SLM 256d) |
| :--- | :---: | :---: |
| **Backbone ONNX Size (INT8)** | `58.45 MB` | **`14.00 MB`** |
| **Total Probing Heads Size (25 Heads)** | `~11.5 MB` | **`4.53 MB`** |
| **Encrypted Language Pack (`snap_ko.spak`)** | `88.55 MB` | **`41.17 MB`** *(zlib: 20.83 MB)* |
| **Memory Footprint (Working Set / Private)** | `152.6 MB` / `217.0 MB` | **`81.5 MB`** / **`97.5 MB`** |
| **Engine Initialization Time (Disk)** | `517.1 ms` | **`167.8 ms`** *(3.08× faster)* |
| **OS Worker Threads (Default 4T)** | `+6` *(v2.x runtime)* | **`+3`** *(0 leak on destroy)* |
| **Short Sentence Latency (12 chars, CPU 4T)** | `1.13 ms` (`883 FPS`) | **`0.66 ms` (`1,514 FPS`)** |
| **Standard Sentence Latency (42 chars, CPU 4T)** | `1.84 ms` (`545 FPS`) | **`1.18 ms` (`845 FPS`)** |
| **8 Counter Units Golden E2E (560 cases)** | `99.11%` | **`99.82%`** (`559/560`) |
| **8 Semiotic Classes Golden E2E (560 cases)** | `98.21%` | **`99.29%`** (`556/560`) |
| **9 Heteronyms Golden E2E (873 cases)** | `97.25%` | **`98.74%`** (`862/873`) |
| **30 Pronunciation Articles / TN / 3 Styles** | `100.00%` | **`100.00%`** |
| **50k Blind Hold-out Compliance** | — | **`99.9988%`** *(0 regressions)* |
| **Internal Morphology Head (`NIKL_MP_2019` 3k)** | `93.84%` | **`97.44%`** |

---

## 2. Inference Speed Comparison (4L BERT vs 12L SLM on Identical v3.0 C++ Runtime, CPU 4T)

Measured side-by-side on the exact same v3.0 C++ runtime (`i7-13700KF`, P-core 4T) comparing the 4L BERT (`58.45 MB`) and 12L SLM (`14.00 MB`) backbones:

| Length Bucket / Workload | 4L BERT (`58.45 MB`) | New v3.0 (`12L SLM`) |
| :--- | :---: | :---: |
| **Very Short (12 chars)** | `1.13 ms` (`883 FPS`) | **`0.66 ms`** (`1,514 FPS`) |
| **Short (20 chars)** | `1.35 ms` (`742 FPS`) | **`0.79 ms`** (`1,262 FPS`) |
| **Standard (42 chars)** | `1.84 ms` (`545 FPS`) | **`1.18 ms`** (`845 FPS`) |
| **Medium (84 chars)** | `2.64 ms` (`380 FPS`) | **`1.82 ms`** (`548 FPS`) |
| **Long (163 chars)** | `4.37 ms` (`229 FPS`) | **`3.22 ms`** (`310 FPS`) |
| **1,000 News Sentences Avg (72 chars)** | `2.30 ms` (`435.2 FPS`) | **`1.72 ms`** (`582.5 FPS`) |
| **10,033 News Baseline (All 3 Styles)** | — | **`537~552 FPS`** (`1.81~1.86 ms`) |
| **50,000-Sentence Batch (16 Workers)** | — | **`1,924.9 FPS`** (`26.0 s`) |

---

## 3. End-to-End TTS Preprocessing Accuracy & Large-Scale Verification

### 3.1. Official Golden E2E Gates & Pronunciation Style Parity

| Evaluation Gate | Cases | v3.0 Accuracy | Details |
| :--- | :---: | :---: | :--- |
| **1. 8 Counter Units (Counter)** | `560` | **`99.82%`** (`559/560`) | 7/8 units at `100.00%` |
| **2. 8 Semiotic Classes (Semiotic)** | `560` | **`99.29%`** (`556/560`) | 7/8 classes at `100.00%` (4 parenthesized `range` skipped by TTS policy) |
| **3. 9 Heteronyms (Heteronym)** | `873` | **`98.74%`** (`862/873`) | 3 words at `100.00%`, all words ≥ `95.8%` |
| **4. 30 Standard Pronunciation Articles** | `150` | **`100.00%`** (`150/150`) | Full coverage across Articles 5–30 |
| **5. 15 Normalization Edge Patterns** | `120` | **`100.00%`** (`120/120`) | Dates, currency, fractions, ratios, English, units |
| **6. 21 Daily Numeral Patterns** | `126` | **`100.00%`** (`126/126`) | Phone numbers, time, floors, ages, quantities |
| **7. Demo 30 Benchmark** | `30` | **`100.00%`** (`30/30`) | Full exact match on composite demo sentences |
| **8. 3 Pronunciation Styles Consistency** | `159` | **`100.00%`** (`159/159`) | `strict_standard` / `modern_standard` / `colloquial` |
| **9. `.spak` ↔ Disk Bit-Exact Parity** | `1,433` | **`100.00%`** (`1,433/1,433`) | 100% identical output to disk model directory |

### 3.2. 10,033-Sentence News Baseline (All 3 Pronunciation Styles)

Evaluated across all three pronunciation styles against the legacy v2.1 (4L BERT) 10,033-sentence news baseline (avg. 72 chars):

| Pronunciation Style (`pronunciation_style`) | Text Normalization Match | Final Phonology Match | Consonant+`ㅢ` Errors | Speed (Single 4T) |
| :--- | :---: | :---: | :---: | :---: |
| **`strict_standard`** | **`99.60%`** (`9,993/10,033`) | **`98.46%`** (`9,878/10,033`) | `0` | `537.4 FPS` |
| **`modern_standard`** | **`99.60%`** (`9,993/10,033`) | **`98.25%`** (`9,857/10,033`) | `0` | `544.4 FPS` |
| **`colloquial`** | **`99.60%`** (`9,993/10,033`) | **`97.82%`** (`9,814/10,033`) | `0` | `552.3 FPS` |

### 3.3. Large-Scale Corpus Audits (1M Sentences & 50k Blind Hold-out)

| Audit Track | Scale | Result |
| :--- | :---: | :--- |
| **1M-Sentence Standard Pronunciation Audit** | `1,000,000` sentences *(57,157,113 rule triggers)* | **`99.9981%`** overall compliance *(14/20 articles at `100.0000%`)* |
| **50k Blind Hold-out Independent Audit** | `50,000` unseen sentences *(2,841,677 rule triggers)* | **`99.9988%`** overall compliance *(15/20 articles at `100.0000%`, `0` regressions)* |

---

## 4. Internal Morphology Head (`MorphTrie v3.0`) Summary

The internal morphology head driving phonological boundary detection was upgraded to a `Residual Conv1d (k=3)` architecture (`2.02 MB`, 158 composite BIO-POS tags). Results on strictly held-out, zero-leakage validation sets (`NIKL_MP_2019` 3,000 unseen sentences):

| Metric (Zero-Leakage Unseen Hold-out) | Legacy v2.1 (4L BERT) | New v3.0 (12L SLM) |
| :--- | :---: | :---: |
| **Syllable BIO-POS Accuracy** (`NIKL_MP_2019` 3,000 sents) | `93.84%` *(error `6.16%`)* | **`97.44%`** *(error `2.56%`, Pure POS `97.73%`)* |
| **Predicate↔Noun Confusion (`VV/VA↔NNG`)** | — | **`0.10%`** *(84 / 86,555 chars)* |
| **Phonology-Critical Hard Boundaries (57 targets)** | `71.93%` (`41/57`) | **`96.49%`** (`55/57`) |

---

## 5. Conclusion

Building on the proven real-time stability of the v2.x 4-Layer BERT engine, SNAP v3.0 advances the architecture to a **12-Layer Korean SLM (`256d`) backbone** paired with C++ runtime optimizations.

As a result, v3.0 cuts single-pack deployment size by more than half (`88.55 MB → 41.17 MB`) and trims Working Set RAM nearly in half (`152.6 MB → 81.5 MB`), while raising inference speed and contextual pronunciation precision even further.
