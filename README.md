# AI ATENA Models

민원 분류·검색과 답변 초안, 프로젝트 문서 검색과 산출물·채팅 모델의 모델 카드와 평가입니다.

| 용도 | 모델 | 주요 성능 | 배포 |
| --- | --- | --- | --- |
| 민원 부서 추천 | ai-atena-minon-1024-routing-261211 | 2,239건, 1순위 46.72%, 상위 3개 82.00% | [GGUF](https://github.com/jhpark-hue/voc/releases/download/ai-atena-minon-2026.12.10/ai-atena-minon-1024-routing-261211.f16.gguf) · [SHA-256](https://github.com/jhpark-hue/voc/releases/download/ai-atena-minon-2026.12.10/SHA256SUMS-routing-261211) |
| 민원 답변 검색 | ai-atena-minon-1024-public-261211 | 180건, 1순위 73.89%. 별도 공개 민원 327건에서 79.51% | [GGUF](https://github.com/jhpark-hue/voc/releases/download/ai-atena-minon-2026.12.10/ai-atena-minon-1024-public-261211.f16.gguf) · [SHA-256](https://github.com/jhpark-hue/voc/releases/download/ai-atena-minon-2026.12.10/SHA256SUMS-public-261211) |
| 민원 답변 초안 | ai-atena-minon-qwen25-3b-Q4_K_M | 19건, 사실 정확도 98.00%, 필수 안내 누락률 32.08%, 근거 없는 주장 2.00% | [연구·평가용 릴리스](https://github.com/jhpark-hue/ai-atena-models/releases/tag/v2026.12.12) |
| 프로젝트·DB 문서 검색 | ai-atena-embedding-384-recovery-261209 | 질의 100건, 문서 400건. Recall@1 95%, Recall@5 100% (이번 Ollama 재측정) | 학습 자료의 외부 배포 권한 확인 대기 |
| 프로젝트 산출물·채팅 | AI-ATENA:grounded-r2 | 프로젝트 사례 8건. 초안 16/24, 채팅 10/16, 상태·근거 ID 일치 3/4건 | 학습 자료의 외부 배포 권한 확인 대기 |

## 추가 검증

| 모델 | 평가 결과 |
| --- | --- |
| aiatena-aiatena-docs-e5-v2 | 질의 100건, 문서 400건. Recall@1 92%, Recall@5 99% |
| aiatena-intro-qa-test | 초안 4/24, 채팅 6/16, 상태·근거 ID 2/4건 |
| aiatena-sr-deliverables-20261125 | 초안 12/24, 채팅 8/16, 상태·근거 ID 4/4건 |
| aiatena-sr-deliverables-reference-v3-20261125 | 초안 13/24, 채팅 8/16, 상태·근거 ID 4/4건 |
| aiatena-sr-revenue-rule-esb-20261125 | 초안 13/24, 채팅 9/16, 상태·근거 ID 4/4건 |
| aiatena-qwen-db-p1-261127 | 초안 12/24, 채팅 5/16, 상태·근거 ID 0/4건 |
| aiatena-qwen-db-p2-261127 | 완료 산출물과 등록 미확인 |

생성 모델은 같은 프로젝트 평가 문항 8건을 사용했습니다. 일부 구형 모델의 원본 학습 명세가 확인되지 않아 모든 모델에서 해당 문항의 미학습 여부를 확인하기는 어렵습니다.

**Built with Qwen.** 민원 답변 모델은 공공 질의·답변으로 추가 학습하고 GGUF Q4_K_M으로 변환했습니다. Qwen Research License가 적용되는 비상업적 연구·평가용이며, 답변 초안은 담당자 검토를 거칩니다.


## 공개 자료 학습판 · 2026-12-12

기존 Recovery 및 grounded-r2는 학습 원천 자료의 외부 배포 권한이 확인되지 않아 가중치 공개를 보류했습니다. 아래 두 모델은 PostgreSQL 17 공개 문서를 기반으로 새로 학습했습니다.

| 모델 | 같은 미학습 사례의 재평가 | 다운로드 |
| --- | --- | --- |
| ai-atena-embedding-384-public-261212 | 질의 100건·문서 400건. Recall@1 95%, Recall@5 100%, MRR 0.96617. 기존 Recovery는 95%, 100%, 0.96917. | [F16 GGUF](https://github.com/jhpark-hue/ai-atena-models/releases/tag/embedding-public-2026.12.12) |
| ai-atena-project-public-3b-261212 | 프로젝트 문항 8건의 Q8_0 동시 대조 평가. 신규와 기존 모두 초안 12/24, 채팅 13/16, 상태·근거 ID 4/4. | [LoRA 어댑터와 병합 스크립트](https://github.com/jhpark-hue/ai-atena-models/releases/tag/project-public-2026.12.12) |

3B 연구판은 Built with Qwen이며 비상업적 연구·평가용입니다. 생성 모델 수치는 위 표의 과거 실행과 구분되는 이번 동시 대조 평가 결과입니다.
