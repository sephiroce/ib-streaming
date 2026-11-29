# The Streaming Information Bottleneck

**Towards Resource-Efficient Universal Speech Encoders**

전사를 확정해야 하는 시점까지, 제한된 음향 문맥과 연산·메모리 예산 안에서 어떤 정보를 보존해야 하는가? 이 연구는 이 질문에서 출발해 웨어러블·엣지에서 동작하는 초저지연 다국어 ASR과 멀티모달 LLM에 전이할 수 있는 음성 인코더를 탐구한다. 장기 정확도 목표는 Whisper Large-v3 수준이다. 현재는 선행연구를 검토하고 가설과 파일럿을 구체화하는 Research Discovery 단계다.

## Motivation

### Problem

스트리밍 ASR은 음성이 들어오는 동안 전사를 출력하고 확정해야 한다. 결정에 필요한 단서가 아직 도착하지 않았다면 추가 문맥을 기다리는 만큼 지연이 늘어난다. 이미 도착한 단서도 프레임을 덜 자주 처리하거나 표현의 정밀도를 낮추면서 잃을 수 있다. 예를 들어 짧은 음향 단서를 놓치는 문제와, 뒤이어 나오는 문맥이 있어야 단어의 모호성이 해소되는 문제는 서로 다른 처리를 요구한다. 초저지연은 출력이 처음 나타나는 시점과 사용자가 읽는 전사가 안정적으로 확정되는 시점을 함께 측정해야 평가할 수 있다.

### Previous research and positioning

| 연구 흐름 | 앞선 연구가 다룬 문제 |
| --- | --- |
| Information Bottleneck과 순차 정보이론 | 고전적 IB는 입력을 압축하면서 대상 변수 예측에 필요한 정보를 보존한다. Recursive IB는 관측이 추가될 때 예측에 유용한 상태를 갱신하고, nonanticipative rate–distortion은 미래 관측에 접근할 수 없는 순차 부호화의 한계를 분석한다. [Tishby et al., 1999](https://arxiv.org/abs/physics/0004057) · [Still, 2014](https://www.mdpi.com/1099-4300/16/2/968) · [Stavrou et al., 2014](https://arxiv.org/abs/1405.1593) |
| 스트리밍 인코더와 추론 | Cache-aware FastConformer는 제한된 문맥과 activation cache를 활용한다. Zipformer 기반 연구는 여러 right-context 설정에서 정확도와 지연을 비교했다. Moonshine v2는 슬라이딩 윈도우 어텐션으로 저지연 엣지 추론을 겨냥한다. [Noroozi et al., 2024](https://arxiv.org/abs/2312.17279) · [Sharma et al., ACL Industry 2025](https://aclanthology.org/2025.acl-industry.87/) · [Kudlur et al., 2026 preprint](https://arxiv.org/abs/2602.12241) |
| 오프라인 지식 활용과 이른 출력 | Learning from Back Chunks는 self-distillation으로 미래 문맥의 지식을 전달한다. Simul-Whisper는 Whisper의 cross-attention 정렬을 사용해 청크 기반 추론을 수행하고, Whisper U2는 스트리밍 부분 전사와 후속 재평가를 결합한다. Earlybird는 부분 음성으로 단어를 일찍 예측하도록 학습한다. [Yang et al., Interspeech 2024](https://www.isca-archive.org/interspeech_2024/yang24m_interspeech.html) · [Wang et al., Interspeech 2024](https://www.isca-archive.org/interspeech_2024/wang24ea_interspeech.pdf) · [Zhou et al., Interspeech 2025](https://www.isca-archive.org/interspeech_2025/zhou25_interspeech.html) · [Mahendrakar, 2026 preprint](https://arxiv.org/abs/2611.14421) |

우리가 탐구하는 지점은 **전사 확정 시점에 필요한 정보의 손실을 측정하고, 그 측정으로 증류와 추론 중 자원 배분을 개선할 수 있는가**이다. 순차 정보이론은 관측 시점과 표현 제약을 기술하는 출발점이다. 스트리밍 ASR은 여기에 전사 확정의 오류와 지연, 실제 단말에서의 연산·메모리 비용을 연결할 실험 환경을 제공한다. 구체적인 기여와 선행연구와의 중복 범위는 추가 조사와 파일럿을 통해 판단한다.

### Our perspective and hypotheses

| 가설 | 검증할 내용 |
| --- | --- |
| **H1. Temporal Predictability** | 같은 시점까지 관측한 음성에서도 오프라인 Teacher 정보의 예측 가능성은 구간과 표현에 따라 다르다. 예측 가능성과 전사 관련성을 함께 고려한 증류가 일반 KD보다 유리한지 본다. |
| **H2. Information Heterogeneity** | 시간 해상도와 수치 정밀도를 낮출 때 발생하는 손실은 구간마다 다르다. 같은 자원 예산에서 구간별 처리가 고정 설정보다 정보를 더 잘 보존하는지 본다. |
| **H3. Joint Resource Allocation** | Lookahead·시간 해상도·정밀도·연산 예산을 공동으로 최적화하면 독립적으로 조정할 때보다 정확도·지연·자원 사용의 Pareto frontier가 개선될 수 있다. |
| **H4. Representation Sufficiency** | 자원 제약 아래 보존한 스트리밍 표현이 ASR 성능을 유지하면서, 동결 인코더와 작은 projector를 통해 멀티모달 LLM의 음성 이해에도 활용될 수 있다. |
| **H5. Generalizability** | 제안하는 학습이나 자원 배분 원리의 이득을 다른 종류의 스트리밍 인코더에서도 재현할 수 있다. |

## Method

1. **현재 이용 가능한 정보와 압축 손실을 가늠한다.** 같은 발화에서 여러 관측 시점의 음성 prefix와 전체 음성을 준비한다. 정렬된 전사 구간을 대상으로, prefix를 충실하게 표현한 기준 설정과 시간 해상도·정밀도를 제한한 설정의 예측을 비교한다. 관측 시점을 늦췄을 때의 변화와 관측 시점을 고정한 채 표현을 압축했을 때의 변화를 각각 측정한다. 전체 발화 결과는 분석을 위한 참조로 사용하며, 측정값은 선택한 모델과 평가 지표에 의존하는 추정치다.
2. **예측 가능성을 증류에 사용한다.** 전체 음성을 본 Teacher의 예측을 정렬한 뒤, 동일한 관측 시점의 prefix에서 얼마나 일관되게 예측할 수 있는지 측정한다. 전사 관련성이 높은 Teacher 신호를 이 추정치로 가중하는 방법을 일반 KD와 비교한다. 단어 정렬은 초기 실험 도구이며, 학습 원리는 특정 토크나이저에 종속되지 않도록 설계한다.
3. **추론에서 기다림과 처리 비용을 함께 고려한다.** 가용 음성과 인코더 상태로부터 추가 문맥을 기다리거나 표현을 더 세밀하게 처리할 때 기대되는 전사 오류 감소를 추정한다. 첫 파일럿 후보는 lookahead와 시간 해상도다. 이후 활성값·캐시 정밀도와 연산 배분을 포함해 실제 실행 비용까지 측정한다. 전사 확정 규칙은 인코더의 자원 정책과 구분해 기록한다.
4. **표현의 전이 가능성을 검사한다.** 동일한 크기의 projector와 같은 LLM에 동결 인코더를 연결하고, ASR 성능과 출력 길이가 비슷한 인코더끼리 음성 이해 성능을 비교한다.

## Experiment Design

### Benchmarks and experimental conditions

| 비교 대상 | 역할 |
| --- | --- |
| Streaming Zipformer, Cache-aware FastConformer | Right context와 streaming cache를 사용하는 공개 스트리밍 기준선. [Zipformer](https://aclanthology.org/2025.acl-industry.87/) · [FastConformer](https://arxiv.org/abs/2312.17279) |
| Nemotron 3.5 ASR Streaming 0.6B, Moonshine v2 | 다국어 스트리밍 모델과 저지연 엣지 모델의 기준점. Nemotron의 언어 ID 입력 조건을 기록하고 체크포인트가 지원하는 언어에서 평가한다. [Nemotron 모델 카드](https://huggingface.co/nvidia/nemotron-3.5-asr-streaming-0.6b) · [Moonshine v2](https://arxiv.org/abs/2602.12241) |
| Whisper Large-v3, Simul-Whisper, Whisper U2 | 오프라인 정확도 기준과 Whisper의 스트리밍 추론·적응 비교 후보. [Whisper Large-v3](https://huggingface.co/openai/whisper-large-v3) · [Simul-Whisper](https://www.isca-archive.org/interspeech_2024/wang24ea_interspeech.pdf) · [Whisper U2](https://www.isca-archive.org/interspeech_2025/zhou25_interspeech.html) |
| 일반 offline-to-streaming KD, Learning from Back Chunks, Earlybird | 증류의 효과와 이른 출력의 효과를 비교할 후보. 재현 가능한 범위에서 같은 학습·평가 조건을 적용한다. [Learning from Back Chunks](https://www.isca-archive.org/interspeech_2024/yang24m_interspeech.html) · [Earlybird](https://arxiv.org/abs/2611.14421) |

- **데이터 후보** — LibriSpeech의 dev/test clean·other에서 영어 파일럿을 시작하고, FLEURS의 영어·한국어·일본어 등으로 다국어 결과를 확인한다. 언어별 결과를 보고하고, 저자원·코드스위칭·도메인 변화는 후속 평가로 확장한다. 전이 평가에는 Fleurs-SLU의 듣기 이해 과제를 검토한다. 정책과 확정 임계값은 개발 세트에서 선택하고 테스트 세트는 최종 평가에 사용한다. [LibriSpeech](https://www.openslr.org/12/) · [FLEURS](https://arxiv.org/abs/2205.12446) · [Fleurs-SLU](https://arxiv.org/abs/2501.06117)
- **실행 환경** — 공개 체크포인트로 단일 GPU 파일럿을 시작하고, 배포 비용은 동일 ARM CPU 또는 모바일급 장치에서 측정한다. 기본 프로토콜은 batch size 1, 실시간 속도의 PCM 입력, 공통 입력 패킷 간격이다. 모델 내부 청크와 버퍼링, 런타임·커널·스레드, 장치 및 정밀도를 기록한다. 모델별 학습 데이터와 규모 차이가 있는 공개 체크포인트 결과는 시스템 비교로 해석하고, 제안 방법의 효과는 동일 조건 실험에서 확인한다.

### Comparison metrics

| 항목 | 측정 지표 |
| --- | --- |
| 인식 | 언어별 WER/CER와 텍스트 정규화 규칙 |
| 스트리밍 | 입력 버퍼링과 lookahead에 따른 알고리즘 지연, 실제 계산 지연, 첫 토큰 지연, 토큰 출력 지연, 안정된 전사 확정 지연, 수정률, 발화 종료 후 최종 확정 지연. 주요 지연은 P50/P95/P99 보고 |
| 자원 | Encoder 및 전체 파라미터 수, 모델 크기, MACs, RTF, peak RAM, streaming cache 크기, 장치에서 측정 가능한 에너지 |
| 전이 | 동결 인코더 기반 음성 이해 성능, projector 학습 비용, LLM 입력 표현 길이 |

전사 이벤트를 기록하고, 정렬 가능한 참조 단어의 음향 종료 시각부터 그 단어가 출력된 시각과 이후 수정 없이 유지되기 시작한 시각을 각각 잰다. 잘못 인식하거나 누락한 단어로 인해 지연 통계가 치우칠 수 있으므로, WER/CER와 함께 지연 산출에 포함된 참조 단어의 비율을 보고한다. 외부 확정 정책을 적용할 수 있는 시스템은 같은 규칙을 사용하고, 시스템 고유의 확정 이벤트는 별도로 기록한다.

### Major comparison

같은 인코더 계열·초기 체크포인트·학습 데이터·decoder·tokenizer에서 **고정 설정**, **자원별 독립 최적화**, **공동 최적화**를 비교한다. 개발 세트에서 각 기준선에 동일한 튜닝 예산을 주고, 테스트에서는 여러 자원 예산에 걸쳐 성능을 측정한다. 동일한 연산량과 확정 지연에서 WER/CER가 낮아지는지, 또는 동일한 오류율에서 지연이나 자원 비용이 줄어드는지를 비교한다. Pareto frontier와 함께 표본 불확실성을 보고한다.

### Ablations and pilot

- **H1** — KD 없음, 일반 KD, 예측 가능성을 반영한 KD를 비교하고, 관측 시점에 따른 Teacher 예측 차이가 실제 오류와 관계가 있는지 확인한다.
- **H2–H3** — lookahead만, 해상도만, 두 항목을 함께 조정한 결과를 비교한다. 이후 정밀도만 조정한 조건과 정밀도까지 공동 조정한 조건을 추가해 이득이 실제 장치에서도 유지되는지 본다.
- **H4–H5** — 같은 projector 예산에서 전이 성능을 비교하고, 가장 유망한 설정을 다른 인코더 계열에서 반복한다.
- **첫 파일럿** — LibriSpeech 개발 세트 일부와 공개 체크포인트로 관측 문맥·시간 해상도에 따른 오류 및 지연 변화를 측정한다. 측정된 차이가 재현되면 소규모 fine-tuning으로 증류와 공동 정책을 비교하고, 개발 세트에서 선택한 설정을 테스트 세트에서 평가한다.

[연구 지침](RESEARCH.md) · [연구 목표](research/objectives.md) · [선행연구 조사](research/literature_review.md) · [연구 공백](research/research_gap.md) · [실험 계획](research/experiment_plan.md)
