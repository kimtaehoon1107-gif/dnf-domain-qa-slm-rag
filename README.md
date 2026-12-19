# 던전앤파이터 공식 문서 QA

던파 공식 문서에서 질문에 맞는 근거를 찾아 **답변과 원문 인용**을 함께 보여주는 로컬 RAG입니다. 입장과 권장, 표의 행과 열처럼 서로 다른 조건을 구분하고, 필요한 근거가 없으면 답변을 보류합니다.

[제출용 페이지](https://kimtaehoon1107-gif.github.io/dnf-domain-qa-slm-rag/) · [최신 데모 · 68초](https://kimtaehoon1107-gif.github.io/dnf-domain-qa-slm-rag/#demo) · [모델 선택 기록](docs/model-selection.md) · [표 QA 사례](docs/table-qa-case-study.md) · [평가 작업 샘플](docs/evaluation-work-sample.md) · [최신 개발 평가](docs/latest-evaluation.md) · [라벨링 샘플 12개](docs/labeling-samples.md) · [생성·검증 비교](docs/prompt-evaluation.md)

## 평가 작업 샘플

| 최근 개발 비교 | 수정 전 | 수정 후 | 비교 조건 |
| --- | ---: | ---: | --- |
| 12월 18일 표 QA 24문항 | 12/20 | 12/20 | 동일 환경 실검색, 정확 인용 정답 |
| 같은 24문항 후속 검증 | 12/20 | 19/20 | 저장 초안 재검증, 정확 인용 정답 |
| 12월 19일 신규 10문항 | 1/8 | 1/8 | 별도 실검색, 정확 인용 정답 |
| 12월 19일 신규 가격 5문항 | 0/4 | 2/4 | 동일 생성 초안 검증 비교, 정확 인용 정답 |

12월 수치는 별도 개발 세트의 AI 원문 대조 결과입니다. 최신 코드가 공개된 실행본과 다른 로컬 개발 실험이며 표본을 합산하지 않습니다. [평가 조건과 결과](docs/latest-evaluation.md) · [실제 라벨링 사례 12개와 CSV](docs/labeling-samples.md)

| 보려는 내용 | 대표 결과 |
| --- | --- |
| 문항 작성·근거 판정 | 광휘의 순례에서 모델이 상점 보상 수량을 답한 원인을 추적하고, 수정 후 두 모델이 공식 표의 **입장 재료 1개**를 인용하는 것을 확인했습니다. [전후 비교](https://kimtaehoon1107-gif.github.io/dnf-domain-qa-slm-rag/#featured-evaluation) |
| 자동 채점·사람 판정 | **같은 A6 봉인 출력 32건**을 자동 채점하면 7건, 원문을 대조한 사람 최종 판정에서는 20건이 정답이었습니다. [판정 예시와 원본 기록](docs/evaluation-work-sample.md) |
| 생성·검증 분리 | 12월 19일 로컬 개발 8문항에서 프롬프트 생성의 직접 근거 정답이 **3→4/6**, 두 근거 부족 문항의 최종 부분답변·보류는 후속 재검사에서 **2/2**였습니다. [단계별 비교와 남은 오류](docs/prompt-evaluation.md) |
| 모델 선택 | 별도 12월 실검색 개발 표본에서 인용 포함 정답은 Qwen3-8B 6/6, Gemma 4 E4B 5/6이었습니다. 모델 VRAM은 5.61 GiB와 2.78 GiB였습니다. [실험 조건과 선택 이유](docs/model-selection.md) |

## 최신 UI 데모 · 68초

[<img src="docs/assets/dnf-rag-demo-20261214-poster.webp" width="550" alt="아라드 기록 보관소 데모 재생">](https://kimtaehoon1107-gif.github.io/dnf-domain-qa-slm-rag/#demo)

공식 보상표에서 태초 계시의 서 **2,500개·계정당 1회**를 확인하고, 인용 링크로 원문을 엽니다. 미카엘라 레이드 권장 명성 질문은 공식 근거가 부족해 보류합니다. 영상에서 응답 대기 구간을 편집했습니다.

## 전체 파이프라인

[<img src="docs/assets/dnf-rag-pipeline-20261214.webp" width="680" alt="질문 유형이 공식 데이터 조회와 일반 검색으로 갈라지고, 답변 또는 보류로 이어지는 흐름">](https://kimtaehoon1107-gif.github.io/dnf-domain-qa-slm-rag/docs/pipeline.html)

[코퍼스 갱신과 실제 질문의 답변·보류 경로 보기](https://kimtaehoon1107-gif.github.io/dnf-domain-qa-slm-rag/docs/pipeline.html)

## 재현과 기록

모델과 GPU 없이 공개 테스트를 실행할 수 있습니다.

```bash
git -c core.longpaths=true clone https://github.com/kimtaehoon1107-gif/dnf-domain-qa-slm-rag
cd dnf-domain-qa-slm-rag
git config core.longpaths true
python -m pip install -r requirements-lock.txt
python -m pytest tests/v3 -q
```

- [로컬 데모 실행 방법](PORTFOLIO.md#11-기술-스택과-재현) · [GitHub Actions 테스트 이력](https://github.com/kimtaehoon1107-gif/dnf-domain-qa-slm-rag/actions/workflows/tests.yml)
- [기술 보고서](PORTFOLIO.md) · [평가·연구 기록 안내](reports/README.md)

## Data Source Notice

The [MIT license](LICENSE) covers the project code. Neople owns the original Dungeon & Fighter content under `data/`. The repository includes it for non-commercial research and education. Rights holders can request removal by opening an issue.
