# Research Project: The Streaming Information Bottleneck

## 1. Research Title

**The Streaming Information Bottleneck: Towards Resource-Efficient Universal Speech Encoders**

위 제목은 현재의 연구 가제이며, 선행연구 조사 및 연구 결과에 따라 변경할 수 있다.

## 2. Research Background

나는 음성인식 모델링, 온디바이스 ASR, 실시간 Streaming ASR 및 Speech-to-Speech 모델 개발 경험을 가진 연구자이다.

이번 연구에서는 기존의 Zipformer, FastConformer, Nemotron, Whisper 등과 경쟁할 수 있는 새로운 Universal Streaming Speech Encoder를 연구하고자 한다.

단순히 기존 기술을 조합하여 음성인식 모델을 개발하는 것이 목적은 아니다. 기존 음성인식 모델의 근본적인 한계를 분석하고, 이를 해결할 수 있는 새로운 이론적 원리와 학습 및 추론 알고리즘을 발견하는 것이 목적이다.

최종적으로 ICML 수준의 학술적 Contribution을 확보하고, 실제 음성인식 성능과 효율성에서도 경쟁력 있는 모델을 개발하고자 한다.

## 3. Research Objectives

다음 일곱 가지 목표를 동시에 추구한다.

### 3.1. High Recognition Accuracy

- Whisper Large-v3 수준의 음성인식 정확도 달성.
- 순수 음성인식에 집중하며 번역 및 범용 텍스트 생성 기능은 고려하지 않는다.
- 다양한 언어, 화자, 도메인 및 음향 환경에서 높은 인식 성능을 유지한다.
- 특정 Benchmark에서만 높은 성능을 보이는 모델이 아닌 범용 ASR을 지향한다.

### 3.2. Ultra-Low-Latency Streaming

본 연구에서 타협할 수 없는 가장 중요한 요구조건이다.

- Algorithmic Delay 최소화.
- Future Lookahead 최소화.
- Token Emission Delay 최소화.
- Stable Transcript Delay 최소화.
- 입력 음성에 대한 연속적이고 안정적인 인식 결과 제공.
- 단순히 RTF가 낮거나 Partial Transcript가 빠르게 출력되는 것을 저지연으로 정의하지 않는다.

반드시 Causal Architecture를 사용해야 하는 것은 아니다.

Non-causal Architecture라도 Simul-Whisper와 같은 Streaming Inference Algorithm 또는 새로운 추론 방법을 통해 실제 지연시간을 충분히 줄일 수 있다면 연구 대상으로 고려한다.

### 3.3. Lightweight and Resource-Efficient

- 최종적으로 Wearable Device에서도 실행할 수 있는 수준의 효율성을 목표로 한다.
- 초기 모델 크기는 50M parameters 전후를 유력한 목표로 고려한다.
- 다만 모델 크기를 미리 제한하여 정확도나 지연시간을 희생하지 않는다.
- Speech Encoder의 최대 크기는 1B parameters로 설정한다.
- 여러 모델 크기에 대한 Scaling 및 Pareto Frontier 분석을 수행한다.
- Parameter 수뿐 아니라 MACs, Peak RAM, Streaming Cache, Memory Bandwidth, Energy Consumption 등을 고려한다.
- INT8, INT4 및 Mixed-precision Quantization을 고려한다.

50M parameters나 50MB 배포 용량은 도전적인 목표이지 반드시 지켜야 하는 고정된 사양은 아니다.

### 3.4. Multilinguality

- 하나의 모델에서 다양한 언어를 인식할 수 있어야 한다.
- 언어 간 Acoustic 및 Linguistic Representation의 공유를 극대화한다.
- 신규 언어 추가 시 모델 크기가 과도하게 증가하지 않는 구조를 지향한다.
- Low-resource Language 및 Code-switching에 대한 성능도 고려한다.
- 사전에 Language ID를 지정하지 않는 인식 방식도 검토한다.

### 3.5. Transferable Speech Encoder

개발된 Encoder는 독립적인 ASR 시스템뿐 아니라 Multimodal LLM의 Speech Encoder로 활용할 수 있어야 한다.

- ASR Decoder와 Encoder를 분리할 수 있어야 한다.
- Encoder를 Freeze하고 작은 Projector 또는 Adapter만 학습하여 LLM에 연결하는 방법을 검토한다.
- ASR에 필요한 정보뿐 아니라 Speech Understanding에 필요한 정보를 적절히 보존한다.
- LLM에 전달되는 Representation의 Temporal Resolution과 Sequence Length도 고려한다.
- 특정 ASR Decoder 또는 Tokenizer에 종속되지 않는 Encoder를 지향한다.

단, 초기 연구 범위를 불필요하게 Speech-to-Speech Generation이나 범용 Audio Understanding까지 확대하지 않는다.

### 3.6. Easy Adaptation

- 신규 언어 및 도메인에 대한 Fine-tuning이 용이해야 한다.
- 적은 데이터와 학습 비용으로 모델을 적응시킬 수 있어야 한다.
- Fine-tuning 과정에서 기존 언어의 성능이 저하되는 Catastrophic Forgetting도 고려한다.
- 필요하다면 Parameter-efficient Fine-tuning 방법을 검토한다.

### 3.7. Academic Contribution

단순한 Engineering Optimization이나 기존 기술의 조합을 넘어 새로운 학술적 Contribution을 확보한다.

특히 다음 중 하나 이상을 달성하는 것을 목표로 한다.

- 새로운 이론적 문제 정의
- 새로운 학습 원리
- 새로운 Optimization Algorithm
- 새로운 Encoder Architecture
- 새로운 Streaming Inference Algorithm
- 기존 방법의 근본적인 한계에 대한 분석과 해결
- 여러 Architecture에서 일반화 가능한 방법론

---

## 4. Core Research Question

본 연구의 핵심 질문은 다음과 같다.

**How can a streaming speech encoder preserve task-relevant information under strict temporal, computational, and memory constraints?**

실시간으로 입력되는 음성에서 미래 문맥, 모델 용량, 연산량, 메모리, 시간 해상도, 수치 정밀도가 제한된 상황에서도 음성인식과 언어 이해에 필요한 정보를 최대한 보존하는 방법을 연구한다.

현재의 음성인식 연구에서는 다음 문제들이 상당 부분 개별적으로 최적화되고 있다.

- Streaming 및 Future Lookahead 제한
- Encoder 경량화
- Temporal Subsampling
- Knowledge Distillation
- Quantization
- Inference Optimization
- Representation Transfer

이러한 문제들이 실제로 서로 독립적인 문제인지, 아니면 제한된 자원 환경에서 발생하는 정보 손실이라는 공통된 문제로 통합할 수 있는지 조사하고자 한다.

핵심 연구 가설은 다음과 같다.

**시간적·계산적·표현적 제약에서 발생하는 정보 손실을 각각 독립적으로 최적화하는 것보다, 하나의 통합된 학습 및 추론 원리를 통해 공동으로 최적화하는 것이 더 효과적일 수 있다.**

단, 이는 아직 검증되지 않은 연구 가설이다.

---

## 5. Candidate Theoretical Framework

현재 고려하는 이론적 출발점은 다음과 같다.

- Information Bottleneck
- Rate-Distortion Theory
- Rate-Distortion-Delay Theory
- Sequential Information Bottleneck
- Causal Information Theory
- Directed Information
- Predictive Information
- Constrained Optimization
- Adaptive Computation
- Optimal Stopping Theory
- Representation Sufficiency

특히 Streaming Information Bottleneck이라는 관점에서 연구를 통합할 가능성을 검토한다.

다만 Information Bottleneck을 반드시 사용해야 하는 것은 아니다.

선행연구를 조사한 결과 다른 이론이 문제를 더 적절하게 설명하거나 더 강력한 학습 알고리즘을 제공한다면 연구 방향을 변경할 수 있다.

단순히 기존 ASR Loss에 여러 Regularization Term을 추가하거나, Information Theory의 용어를 사용하는 것을 이론적 Contribution으로 간주하지 않는다.

새로운 수학적 정의, 최적화 원리, 분석 가능한 가설, 알고리즘 또는 이론적 성질을 실제로 도출할 수 있는지 검토한다.

---

## 6. Integrated Research Components

다음 다섯 가지 연구 방향은 별개의 독립적인 연구 과제가 아니라 하나의 통합된 연구 프레임워크를 구성하는 후보 요소이다.

### 6.1. Streaming Information Bottleneck

전체 연구를 관통하는 상위 이론이다.

Streaming 환경에서 어떠한 정보를 언제, 얼마나, 어떤 형태로 보존해야 하는지 연구한다.

다음 제약을 고려한다.

- Available Acoustic Context
- Future Lookahead
- Model Capacity
- Computational Budget
- Memory Budget
- Temporal Resolution
- Numerical Precision
- Recognition Delay

### 6.2. Causal Predictability-aware Knowledge Distillation

Offline Teacher는 미래 문맥을 활용할 수 있지만 Streaming Student는 제한된 정보만 사용할 수 있다.

Teacher의 모든 Representation을 Student에게 전달하는 것이 과연 최적인지 검토한다.

연구 후보는 다음과 같다.

- 현재 시점에서 예측 가능한 Teacher 정보의 식별
- 미래 문맥에 의존하는 Representation 분석
- Layer-wise 및 Frame-wise Knowledge Selection
- Capacity-aware Knowledge Distillation
- Alignment 및 Token Emission Time Distillation
- SSL Objective를 활용한 Distillation
- 여러 Teacher로부터의 선택적 지식 전달
- 음향적 정보와 언어적 정보의 분리 및 전달

Whisper Large-v3, XLS-R, HuBERT, WavLM, Nemotron 등의 활용 가능성을 검토한다.

Teacher에서 전달할 수 있는 정보와 Student가 실제로 학습할 수 있는 정보의 차이를 이론적으로 분석할 수 있는지 조사한다.

### 6.3. Information-aware Encoder and Adaptive Temporal Resolution

모든 음성 Frame이 동일한 Temporal Resolution과 동일한 연산량을 필요로 하는지 검토한다.

연구 후보는 다음과 같다.

- Adaptive Temporal Subsampling
- Multi-rate Encoder
- Dynamic Frame Processing
- Adaptive Lookahead
- Dynamic Depth
- Conditional Computation
- State Space Model
- Hybrid Attention-SSM Architecture
- Efficient Long-context Modeling
- Elastic Architecture

Zipformer의 Multi-rate 구조, FastConformer의 효율적인 Subsampling 및 Cache-aware 구조 등을 분석한다.

기존 Architecture를 그대로 조합하기보다는 정보 보존 및 자원 사용 관점에서 새로운 Encoder 설계 원리를 발견하는 것을 목표로 한다.

### 6.4. Joint Temporal-Precision-Compute Optimization

시간 해상도, 수치 정밀도 및 연산량을 개별적으로 최적화하는 것이 최선인지 검토한다.

다음 자원들을 공동으로 최적화하는 방법을 연구한다.

- Temporal Resolution
- Lookahead
- Numerical Precision
- Model Depth
- State and Cache Size
- Re-computation
- Computational Cost

Quantization은 단순한 Post-training Compression에 한정하지 않는다.

- Quantization-aware Training
- Mixed-precision Quantization
- Activation Quantization
- Streaming State Quantization
- Information-aware Precision Allocation

등을 고려한다.

또한 다음과 같은 Streaming Inference 개선 방법을 검토한다.

- Selective Re-computation
- Representation Stability-aware Caching
- Adaptive Context Processing
- Dynamic Resource Allocation
- Uncertainty-aware Emission
- Optimal Token Commitment
- Non-causal Encoder의 Incremental Inference

실제 하드웨어에서 이러한 동적 최적화가 의미 있는 지연시간 및 에너지 절감으로 이어지는지 검증해야 한다.

### 6.5. Transferable and Sufficient Speech Representation

압축 과정에서 어떠한 정보를 반드시 보존해야 하는지 연구한다.

ASR 정확도만 최적화한 Representation이 Multimodal LLM에서도 최적인지 검토한다.

- Linguistic Information Preservation
- Phonetic Information Preservation
- Semantic Information Preservation
- Cross-lingual Representation
- Frozen Encoder Transfer
- Lightweight Projector
- Low-resource Adaptation
- Downstream Speech Understanding

Encoder의 정보 보존 능력을 ASR뿐 아니라 다른 Downstream Task에서도 검증한다.

이를 통해 제안하는 학습 원리가 특정 Decoder에만 유효한 방법이 아닌지 확인한다.

---

## 7. Preliminary Research Hypotheses

다음은 초기 연구 가설이며 선행연구 및 Pilot Experiment를 통해 수정할 수 있다.

### H1. Temporal Predictability

Offline Teacher가 보유한 정보는 현재 시점에서 예측 가능한 정보와 미래 문맥이 필요한 정보로 구분할 수 있다.

이를 고려한 Knowledge Distillation이 기존 Streaming KD보다 효과적일 수 있다.

### H2. Information Heterogeneity

음성 신호의 구간별 정보량과 인식 난이도는 균일하지 않다.

따라서 모든 Frame에 동일한 시간 해상도, 모델 깊이 및 수치 정밀도를 적용하는 것은 최적의 자원 사용 방식이 아닐 수 있다.

### H3. Joint Resource Allocation

Temporal Resolution, Lookahead, Numerical Precision, Computational Cost를 공동으로 최적화하면 개별 최적화보다 우수한 Accuracy-Latency-Resource Pareto Frontier를 달성할 수 있다.

### H4. Representation Sufficiency

적절하게 학습되고 압축된 Streaming Representation은 ASR 성능을 유지하면서 Multimodal LLM에도 효과적으로 전달될 수 있다.

### H5. Generalizability

제안하는 학습 및 추론 원리는 특정 Encoder Architecture에 종속되지 않고 여러 Sequential Modeling Architecture에 적용할 수 있을 가능성이 있다.

모든 가설을 반드시 하나의 논문에서 증명할 필요는 없다. 실제 연구 결과에 따라 가장 강력한 Contribution을 중심으로 논문을 구성한다.

---

## 8. Research Scope and Exclusions

다음 기술들은 구현 및 실험을 위한 후보이며 핵심 연구 Contribution으로 미리 확정하지 않는다.

- BPE
- BBPE8
- BBPE16
- UBE
- IPA
- CTC
- RNN-T
- Attention-based Decoder
- Conformer
- Zipformer
- Transformer
- Mamba

특히 Tokenizer 개발은 이번 연구의 핵심 범위에서 제외한다.

BBPE16과 UBE는 다국어 ASR 구현에 적절하다면 사용할 수 있지만, 기존 연구와의 연속성을 만들기 위해 억지로 포함하지 않는다.

제안하는 핵심 이론 및 방법론은 가능한 한 Tokenizer-agnostic하게 설계한다.

다만 Tokenizer가 Encoder 학습과 Alignment 및 Emission Delay에 미치는 영향은 실험의 통제 변수로 고려한다.

---

## 9. Competitive Baselines

다음 연구 진영과 공개 모델을 주요 경쟁 대상으로 고려한다.

### ASR Architecture and Training

- Dan Povey: k2, Icefall, Zipformer
- NVIDIA NeMo: FastConformer, Nemotron Streaming ASR
- OpenAI: Whisper Large-v3
- Moonshine Streaming
- Meta: MMS, XLS-R
- Google: Universal Speech Model 및 Streaming ASR
- 기타 최신 Multilingual Streaming ASR

### Streaming Inference

- Simul-Whisper
- SimulStreaming
- Cache-aware Streaming ASR
- Chunk-based Streaming ASR
- Adaptive Lookahead
- Streaming Transducer
- Online CTC
- Two-pass Streaming ASR

### Runtime and Deployment

- sherpa-onnx
- ONNX Runtime
- 기타 ARM CPU 및 NPU 기반 Speech Runtime

이 목록은 초기 조사 대상이다.

2025년 및 2026년에 발표된 최신 연구를 적극적으로 조사하고, 더 적절한 경쟁 모델이 있다면 추가한다.

---

## 10. Experimental Evaluation

단순 WER 비교가 아니라 다차원적인 성능 평가를 수행한다.

### Recognition Performance

- WER
- CER
- Language-wise Performance
- Low-resource Language Performance
- Code-switching Performance
- Noise Robustness
- Domain Robustness

### Streaming Performance

- Algorithmic Delay
- Future Lookahead
- Input Buffering Delay
- Token Emission Delay
- Stable Transcript Delay
- First Token Latency
- Partial Transcript Revision Rate
- End-of-utterance Latency
- P50, P95, P99 Latency

Algorithmic Delay, Computation Delay, Emission Delay를 명확하게 구분한다.

동일한 Streaming 조건과 동일한 인식 결과의 확정 기준에서 Baseline을 비교한다.

### Resource Efficiency

- Encoder Parameters
- Total ASR Parameters
- Model Storage Size
- MACs / FLOPs
- Real-time Factor
- Peak RAM
- Streaming Cache Size
- Energy Consumption
- Sustained Inference Performance

가능하다면 실제 Wearable 또는 Mobile-class Hardware에서 측정한다.

### Representation Transfer

- Frozen Encoder Transfer Performance
- Projector Training Cost
- LLM Input Sequence Length
- Spoken Language Understanding
- Speech-based Question Answering
- Low-resource Fine-tuning Efficiency
- Catastrophic Forgetting

### Scaling and Pareto Analysis

하나의 모델 크기에서만 성능을 비교하지 않는다.

예를 들어 25M, 50M, 100M, 300M, 600M 규모의 모델을 검토하되 실제 모델 크기는 연구 결과에 따라 결정한다.

Accuracy, Latency, Memory, Compute 및 Transferability 사이의 Pareto Frontier를 분석한다.

Baseline 비교에서는 학습 데이터, Teacher, 모델 크기, Quantization 조건 및 평가 환경의 차이를 명시한다.

---

## 11. Research Resources

현재 사용할 수 있는 학습 자원은 다음과 같다.

- NVIDIA H100 GPU 약 40장까지 활용 가능
- 초기 분석 및 소규모 실험을 위한 별도 GPU 환경 활용 가능

구체적인 GPU 사용 가능 기간, 분산학습 환경, Storage 및 Network 환경은 추후 확정한다.

GPU 자원이 존재한다는 이유만으로 불필요한 대규모 학습을 수행하지 않는다.

가능하면 공개 체크포인트와 소규모 Pilot Experiment를 먼저 활용하여 연구 가설의 타당성을 검증한다.

학습 데이터는 아직 확정하지 않았다.

논문의 재현성을 위해 공개 데이터와 연구 목적에 적합한 라이선스를 가진 데이터를 우선 조사한다.

---

## 12. Target Conferences

### Primary Target

ICML 2027

- 새로운 이론적 문제 정의
- 일반화 가능한 학습 및 추론 원리
- Constrained Sequential Representation Learning
- Information Theory와 연결되는 실질적인 알고리즘
- 체계적인 실험 및 분석

### Secondary Target

Interspeech 2027

- 새로운 Streaming Speech Encoder
- 음성인식 성능 및 효율성
- 다국어 모델링
- Streaming Inference
- 실제 단말에서의 경량화
- Speech Representation Transfer

두 학회의 정확한 제출 일정과 정책은 공식 CFP를 확인한다.

ICML을 우선적인 도전 목표로 설정하되 일정이나 연구 성과가 충분하지 않다면 Interspeech를 고려한다.

동일하거나 실질적으로 중복되는 논문을 동시에 투고하지 않는다.

---

## 13. Research Principles

다음 연구 원칙을 반드시 준수한다.

1. 기술을 먼저 선택하지 말고 해결해야 하는 문제를 먼저 정의한다.
2. 기존 연구의 미해결 문제가 실제로 존재하는지 확인한다.
3. 제안한 아이디어가 이미 존재하는지 적극적으로 조사한다.
4. 최신 논문뿐 아니라 관련 분야의 근본적인 이론 및 고전 연구도 조사한다.
5. 기존 연구가 동일한 문제를 해결했다면 해당 연구를 활용하거나 연구 방향을 수정한다.
6. Novelty를 과장하지 않는다.
7. 연구 가설과 검증된 사실을 명확하게 구분한다.
8. 수학적 정식화 자체를 새로운 이론으로 간주하지 않는다.
9. 복잡한 Architecture를 도입하는 것 자체를 Contribution으로 간주하지 않는다.
10. 모든 기술적 선택에 대해 필요성과 실험적 근거를 확보한다.
11. 정확도, 지연시간, 경량화, 범용성 간의 Trade-off를 명확하게 분석한다.
12. 실험은 재현 가능해야 하며 실패한 실험도 기록한다.
13. 관련 논문의 제목, 저자, 학회, 발표 시점, DOI, URL 및 실제 실험 수치를 반드시 원문에서 확인한다.
14. 확인되지 않은 논문이나 실험 결과를 생성하지 않는다.
15. 연구 주제나 핵심 Architecture를 내 동의 없이 확정하지 않는다.

나의 가설이나 제안이 잘못되었다면 적극적으로 비판하고 근거를 제시한다.

---

## 14. Research Project Management

연구 프로젝트의 모든 중요한 결정과 결과를 지속적으로 기록한다.

초기 Repository 구조는 다음과 같이 구성하는 것을 검토한다.

- `AGENTS.md`: 연구 목적 및 지속적인 연구 지침
- `README.md`: 프로젝트 개요 및 현재 상태
- `research/objectives.md`: 연구 목표
- `research/literature_review.md`: 선행연구 조사
- `research/research_gap.md`: 기존 연구의 한계 및 미해결 문제
- `research/hypotheses.md`: 연구 가설
- `research/theory.md`: 수학적 정의 및 이론적 연구
- `research/decisions.md`: 연구 방향에 대한 의사결정 기록
- `research/experiment_plan.md`: 실험 계획
- `research/experiment_log.md`: 실험 결과 및 실패 기록
- `research/references.bib`: 검증된 논문 정보
- `src/`: 모델 및 알고리즘 구현
- `configs/`: 실험 설정
- `scripts/`: 학습 및 평가 실행 도구
- `tests/`: 단위 및 통합 테스트
- `results/`: 실험 결과
- `paper/`: 향후 논문 작성

기존 파일이 있다면 내용을 먼저 확인하고 임의로 삭제하거나 덮어쓰지 않는다.

대규모 GPU 학습, 유료 자원 사용 및 되돌리기 어려운 변경은 사전에 협의한다.

---

## 15. First Task: Research Discovery

지금부터 연구의 첫 번째 단계를 시작한다.

아직 새로운 모델 Architecture를 설계하거나 학습 코드를 구현하지 않는다.

우선 다음 연구를 수행한다.

### Task 1. State-of-the-Art Literature Review

다음 분야의 주요 논문을 조사한다.

- Ultra-low-latency Streaming ASR
- Lightweight Multilingual ASR
- Streaming Speech Encoder
- Speech Foundation Encoder
- Streaming Knowledge Distillation
- Causal Self-supervised Learning
- Adaptive Temporal Resolution
- Adaptive Computation
- Joint Quantization and Temporal Optimization
- Streaming Inference Optimization
- Speech Representation Transfer

최근 2025~2026년 연구를 우선하되 관련 핵심 선행연구도 포함한다.

### Task 2. Theoretical Literature Review

다음 이론이 본 연구에 적합한지 조사한다.

- Information Bottleneck
- Rate-Distortion-Delay Theory
- Sequential Information Bottleneck
- Causal and Directed Information
- Predictive Information
- Optimal Stopping
- Resource-constrained Sequential Learning

특히 이미 Streaming Information Bottleneck 또는 유사한 문제를 정의하고 해결한 연구가 존재하는지 확인한다.

### Task 3. Competitive Model Analysis

Zipformer, FastConformer, Nemotron, Whisper Large-v3, Moonshine 및 기타 최신 경쟁 모델을 비교한다.

비교 항목은 다음과 같다.

- Architecture
- Model Size
- Training Data
- Multilinguality
- Streaming Mechanism
- Algorithmic Delay
- Recognition Accuracy
- Computational Cost
- Quantization
- Fine-tuning
- Encoder Transferability

서로 다른 데이터셋이나 평가 조건의 수치를 직접적인 순위로 해석하지 않는다.

### Task 4. Research Gap Identification

선행연구를 토대로 다음 질문에 답한다.

- 현재 Streaming ASR의 근본적인 병목은 무엇인가?
- Whisper Large-v3 수준의 정확도와 초저지연 Streaming을 동시에 달성하기 어려운 이유는 무엇인가?
- 정보 손실이라는 관점에서 기존 연구를 통합할 수 있는가?
- 기존 이론으로 충분히 설명할 수 없는 새로운 문제는 무엇인가?
- 현재 제시한 H1~H5 중 이미 해결된 문제는 무엇인가?
- ICML 수준의 Contribution으로 발전시킬 수 있는 미해결 문제는 무엇인가?
- 실제 Wearable Deployment와 LLM Encoder Transfer를 동시에 만족시키려면 어떤 연구가 필요한가?

### Task 5. Initial Research Proposal

위 조사 결과를 바탕으로 다음 내용을 제안한다.

1. 명확하게 검증된 Research Gap
2. 가장 유망한 Research Question 후보 3~5개
3. 각 후보의 Novelty 및 기존 연구와의 차이
4. 이론적 Contribution 가능성
5. 실험적 검증 가능성
6. 예상 데이터 및 연산 자원
7. 최소 규모의 Pilot Experiment
8. ICML 및 Interspeech 적합성
9. 예상되는 연구 실패 요인
10. 우선 연구할 방향에 대한 추천

첫 번째 단계의 목적은 논문을 쓰거나 모델을 구현하는 것이 아니라, **실제로 풀 가치가 있는 미해결 연구 문제를 찾는 것**이다.

연구의 최종 목표는 고정하되 방법론은 유연하게 유지한다.

선행연구 조사 결과와 초기 연구 제안을 정리한 후 나와 논의하여 다음 연구 단계로 진행한다.
