# SNAP (Semantic Normalization via Attached Probes)

SNAP은 문맥 인지형 실시간 음성 전처리(TTS Frontend & ITN) 엔진입니다.  
자체 경량 **12-Layer 한국어 SLM(256d)** 백본과 순수 C++ 네이티브 최적화를 적용한 **한국어 전용 TTS 전처리 엔진 v3.0**을 제공합니다. 일본어/영어는 추후 공개할 예정입니다.

[English](README.md) | [한국어](README_KO.md) | [공식 웹사이트](https://snap-libs.github.io/snap/)

---

## 📢 새 소식 (What's New)

* **[2026.11.30] [SNAP v3.0 (SLM 아키텍처 전환) 업데이트 리포트](docs/SNAP_UPDATE_NOTES_v3_KO.md)** ([English](docs/SNAP_UPDATE_NOTES_v3.md)) — 12-Layer SLM(256d) 백본 전환으로 패키지 용량 절반 축소(88.55 MB → 41.17 MB), 추론 속도(표준문 1.18 ms) 및 발음·정규화 정확도 향상.
* **[2026.11.18] [SNAP-Qwen TTS v1.1 실시간 데모 안내 (Qwen3-TTS 한국어 LoRA)](docs/SNAP_QWEN_DEMO_KO.md)** ([실시간 데모](https://huggingface.co/spaces/softguy777/snap_voice_demo6)) — SNAP의 Qwen 전용 정규화 모드(`tn_for_qwen`)와 한국인 화자 158종을 추가 학습한 Qwen3-TTS `0.6B` 한국어 LoRA 모델 연동 실시간 데모 공개.
* **[2026.11.09] [SNAP 한국어 전처리 엔진 v2.1.3 업데이트 안내 (v2.x 노트)](docs/SNAP_UPDATE_NOTES_KO.md)** ([English](docs/SNAP_UPDATE_NOTES.md)) — Qwen-TTS 지원을 위한 전처리 인터페이스(`tn_for_qwen`) 추가 및 동철이음어 경계·수사 읽기 등 일부 추가 버그 수정.
* **[2026.11.04] [SNAP 한국어 전처리 엔진 v2.1.2 업데이트 안내 (v2.x 노트)](docs/SNAP_UPDATE_NOTES_KO.md)** ([English](docs/SNAP_UPDATE_NOTES.md)) — `-가(價)`·`-권(券·圈·權·拳)` 동철이음이의어 20종 신규 확장, 표준 발음법·외래어 세부 예외 보강 및 다양한 애플리케이션 지원을 위한 SNAP SDK 업데이트.

---

## 🔗 주요 문서 및 데모 링크

### 🚀 SNAP v3.0 (한국어)
* 🆕 **[SNAP v3.0 (SLM 아키텍처 전환) 업데이트 리포트](docs/SNAP_UPDATE_NOTES_v3_KO.md)**: 12-Layer SLM(256d) 백본 전환, C++ 런타임 최적화 및 v2.1 대비 종합 벤치마크
* 📥 **SNAP v3.0 소개서 다운로드 (PDF)**: [한국어](docs/SNAP_v3.0_Overview_KO.pdf) | [영어](docs/SNAP_v3.0_Overview_EN.pdf)
* 🎮 **[SNAP v2.0 실시간 TTS 데모: SNAP-Qwen TTS 연동 데모 (한국어 LoRA · 158 화자)](https://huggingface.co/spaces/softguy777/snap_voice_demo6)** ([소개 문서](docs/SNAP_QWEN_DEMO_KO.md))
* 🎮 **[SNAP v2.0 실시간 TTS 데모: SNAP-Edge-tts 연동 데모](https://huggingface.co/spaces/softguy777/snap_voice_demo4)**
* 🎮 **[SNAP v2.0 실시간 TTS 데모: SNAP-piper tts 연동 데모](https://huggingface.co/spaces/softguy777/snap_voice_demo2)**
* 📑 **[SNAP v2.0 한국어 기술문서](docs/SNAP_White_Paper_v2.0_KO.md)**: Distilled Mini BERT 백본, 고성능 C++ 네이티브 최적화 및 벤치마크
* 📖 **[SNAP v2.0 한국어 기능 명세서](docs/SNAP_KO_v2.0_FUNCTIONAL_SPEC_KO.md)**: 표준 발음법 30개 조항 전수 지원, 문맥 변별 및 단위 정규화 세부 기능 명세
* 📋 **[SNAP v2.0 API 문서](docs/SNAP_REST_API_MANUAL_KO.md)**: 공개 REST API 파라미터 및 연동 규격
* 📊 **[SNAP v3.0 TN CPU 벤치마크](docs/CPU_BENCHMARK_SNAP_TN_KO.md)**: 5종 CPU 마이크로아키텍처별 실측 벤치마크 및 멀티소켓 CCD 바인딩 분석 (Pure CPU Native)
---

## 📌 한국어 v3.0 주요 특징

* **실시간 처리 성능 & 경량 패키지**: 12-Layer SLM(256d, INT8 14.0 MB) 백본과 순수 C++ 네이티브 최적화를 적용하여 표준문(42자) 평균 1.18 ms(초당 약 845문장), 초단문(12자) 0.66 ms(초당 약 1,514문장)로 처리하며, 단일 언어 팩(`snap_ko.spak`) 크기를 41.17 MB(Working Set 81.5 MB)로 경량화
* **발음 및 정규화 정확도**: 
  - 국립국어원 표준 발음법 전수 검증
  - Head 구조 개편을 통한 정밀한 의미 분석으로 높은 정확도 달성
  - 한국인이 발음하는 자연스러운 영어 단어 발음
* **다양한 사용자 옵션**: 
  - **자동 끊어읽기**: 텍스트 분석 기반 자동 마침표, 쉼표 및 운율 쉼표(`[P1]~[P3]`, SSML `<break>`) 생성
  - **대화체 선택 (`speech_style`)**: 정중(`formal` / 하십시오체), 친절(`polite` / 해요체), 반말(`plain` / 해라체)
  - **장단음 표기 (`vowel_length`)**: 한국어 표준 모음 장단음 변별 표기 지원
  - **심볼 읽기 형식 (`unit_style`)**: `km/h` → `키로`, `키로미터`, `키로미터퍼아워` 등 상황에 맞는 단위 표기 선택
* **TTS 학습 및 추론 메타데이터 제공**: 한국어 발음열(G2P) 생성 외에도 형태소/품사(POS) 정보, 문맥 끊어읽기(운율 쉼), 모음 장단음 정보를 함께 전달하여, TTS 음향 모델의 데이터셋 학습 및 고품질 추론에 직접 연동할 수 있는 옵션 제공
* **공개 REST API**: 별도 인증 키 없이 누구나 즉시 테스트 가능한 엔드포인트 제공

---

## 🎙️ SNAP + TTS 연동

TTS 엔진마다 요구하는 텍스트 입력 규격(일반 텍스트, 음소 ID, 자모 단위 등)은 제각각입니다. SNAP은 텍스트 정규화(TN), 음운 변동(G2P), 운율 태그를 표준 발음 텍스트, 음소 시퀀스, NFD 자모 등 다양한 형태로 출력하므로 대부분의 TTS 아키텍처와 쉽게 연동됩니다.

SNAP은 REST API를 사용하여 연동하는 것이 표준이며, 다음과 같은 연동 방식을 지원합니다:
1. **클라우드 REST API를 통한 연동**: 별도 설치 없이 공개 API 엔드포인트를 호출하여 연동
2. **로컬 REST API 서버를 통한 연동**: SNAP Docker 컨테이너를 로컬 서버에 설치 후 연동
3. **SNAP SDK를 이용한 연동**: SNAP C++ Shared Library를 통한 직접 링크 연동 (온프레미스 환경용)

다음은 SNAP API 서버와 주요 TTS 모델들과의 연동 사례입니다.
* **Qwen3-TTS (`0.6B` 한국어 LoRA)**: 발음열(G2P)이 아닌 일반 텍스트 정규화(TN)로 학습된 Qwen3-TTS의 특성에 맞춰 전용 정규화 모드(`tn_for_qwen`)를 추가하고 미학습·누락 음절 발음을 보정했으며, 한국인 화자 158종을 추가 학습한 LoRA 모델과 연동했습니다.
  - 🎮 **실시간 데모**: [SNAP + Qwen3-TTS 한국어 LoRA 데모 (Hugging Face ZeroGPU)](https://huggingface.co/spaces/softguy777/snap_voice_demo6)
  - 📑 **소개 및 기술 문서**: [SNAP-Qwen TTS 데모 상세 안내](docs/SNAP_QWEN_DEMO_KO.md)
* **클라우드 TTS (Edge-TTS)**: Edge-TTS는 일반 텍스트 원문만으로도 어느 정도 수준의 발음을 합성하지만, SNAP을 전처리기로 연동하면 문맥에 따른 수사·단위 변별, 동철이음어 구분, 사용자 정의 사전(`custom_dict`) 등 SNAP의 정밀한 의미 분석 기능이 더해져 훨씬 더 정확하고 완성도 높은 발음을 구현합니다.
  - 🎮 **실시간 데모**: [SNAP + Edge-TTS 데모 (Hugging Face)](https://huggingface.co/spaces/softguy777/snap_voice_demo4)
  - 📑 **기술 문서**: [아키텍처 및 벤치마크 토론글](https://huggingface.co/spaces/softguy777/snap_voice_demo4/discussions/1)
* **Piper TTS**: Piper의 기본 전처리기인 `espeak-ng`는 다국어 지원으로 널리 쓰이지만 한국어·일본어의 복잡한 음운 변동을 처리하기에는 다소 아쉬운 점이 있습니다. SNAP의 음소(Phoneme) ID를 모델 인코더에 직접 매핑하여 이를 보완할 수 있습니다.
  - 🎮 **실시간 데모**: [SNAP + Piper TTS 데모 (Hugging Face)](https://huggingface.co/spaces/softguy777/snap_voice_demo2)
  - 📑 **기술 문서**: [메타데이터를 활용한 화자 모델 학습 가이드](https://huggingface.co/spaces/softguy777/snap_voice_demo2/discussions/1)
* **F5-TTS**: 텍스트를 자모 단위로 처리하는 F5-TTS 특성에 맞춰, SNAP G2P로 음운 변동을 먼저 반영한 뒤 유니코드 NFD(초성·중성·종성)로 분해하여 모델에 전달합니다.

### 모델 학습 시 권장 사항
기존 사전학습 모델의 추론(Inference) 단계에 SNAP을 연결하는 것만으로도 발음을 상당 부분 개선할 수 있습니다. 

다만, **가장 자연스러운 음질과 운율을 얻으려면 음향 모델 학습 단계부터 데이터셋 텍스트 라벨을 SNAP G2P 결과로 통일하여 학습시키는 것이 좋습니다.**

음향 모델은 학습 데이터셋의 전처리 표기 방식에 맞춰 소리의 길이와 억양을 학습합니다. 처음부터 정밀한 한국어 음운 규칙이 반영된 SNAP G2P로 학습 데이터를 구축하면, 모델이 음소 경계와 운율을 더 일관되게 학습할 수 있습니다.

---

## 🚀 SNAP Cloud API

SNAP Cloud API는 SNAP의 표준 연동 API입니다.  
현재 Open SNAP API 서버를 운영하고 있으며, 별도 인증 키 없이 누구나 즉시 호출하여 테스트해 볼 수 있습니다.  
API 주소는 경우에 따라 변경될 수 있으며, 맨 처음 요청(Request) 시에는 Idle 상태에서 깨어나는 시간(Cold Start) 때문에 잠시 딜레이가 생길 수도 있습니다.  
기본 기능은 [SNAP v2.0 실시간 데모](https://huggingface.co/spaces/softguy777/snap_voice_demo4)를 사용하여 확인하는 것이 편리하며, 프로그램 또는 터미널에서 직접 테스트하는 방법은 다음과 같습니다.

* **URL**: `https://snap-api-673324870645.asia-northeast3.run.app/v1/normalize`
* **Method**: `POST`
* **Header**: `Content-Type: application/json`

### Python 예제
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
print("정규화:", res["data"]["normalized_text"])
print("발음  :", res["data"]["phonemes"])
# 정규화: 이천이십육년 팔월 이십오일 오후 세시 삼십분에 이호선 삼번 출구 앞 에이비씨 테크놀로지 본사에서 만나요.
# 발음  : 이처니심늉년 파뤌 이시보일 오후 세시 삼십뿌네 이호선 삼번 출구 압 에이비씨 테크놀로지 본사에서 만나요.
```

### cURL 예제
```bash
curl -X POST "https://snap-api-673324870645.asia-northeast3.run.app/v1/normalize" \
     -H "Content-Type: application/json" \
     -d '{
       "text": "2026년 8월 25일 오후 3시 30분에 2호선 3번 출구 앞 ABCTechnology 본사에서 만나요.",
       "custom_dict": {"ABCTechnology": "에이비씨 테크놀로지"}
     }'
```

더 자세한 설정 및 파라미터는 [SNAP v2.0 API 문서](docs/SNAP_REST_API_MANUAL_KO.md)를 참고하세요.

> [!NOTE]
> **API 호출 한도 안내 (Fair Use Policy)**  
> 안정적인 실시간 데모 환경 보장 및 서버 보호를 위해 현재 무료 API는 C-Class IP 서브넷(/24)당 **일일 1,000건, 분당 최대 100건**으로 요청이 제한됩니다 (분당 100건 초과 시 10분간 쿨다운 페널티 적용).  
> 대규모 배치 전처리나 무제한 트래픽이 필요한 엔터프라이즈 환경의 경우 별도로 문의해 주시기 바랍니다.

---

## 🏢 Enterprise & On-Premise SDK

폐쇄망 환경 및 대규모 처리를 위한 독립 실행형 Docker 컨테이너 및 C++ Native SDK를 제공합니다.

* **오프라인 환경**: 외부 네트워크 통신 없는 로컬 폐쇄망 구동 지원
* **인터페이스**: C ABI 직접 링크(DLL / so) 및 로컬 REST 마이크로서비스 지원
* **배치 처리 API**: 텐서 일괄 처리(`snap_process_batch`) 지원
* **문의**: [snap.leejh@gmail.com](mailto:snap.leejh@gmail.com)

---

## 📜 라이선스

* 본 저장소의 예제 코드 및 문서는 [MIT 라이선스](LICENSE)가 적용됩니다.
* SNAP 코어 엔진, 모델 가중치 및 온프레미스 SDK는 별도 계약 자산입니다.
