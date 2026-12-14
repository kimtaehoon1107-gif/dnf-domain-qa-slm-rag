# 던전앤파이터 공식 문서 QA

던파 공식 문서에서 질문에 맞는 근거를 찾아 **답변과 원문 인용**을 함께 보여주는 로컬 RAG입니다. 입장과 권장, 표의 행과 열처럼 서로 다른 조건을 구분하고, 필요한 근거가 없으면 답변을 보류합니다.

[제출용 페이지](https://kimtaehoon1107-gif.github.io/dnf-domain-qa-slm-rag/) · [데모 영상](https://github.com/kimtaehoon1107-gif/dnf-domain-qa-slm-rag/releases/tag/demo-recording-20260812) · [모델 선택 기록](docs/model-selection.md) · [표 QA 사례](docs/table-qa-case-study.md)

## 답변이 만들어지는 과정

```mermaid
flowchart LR
    A["공식 문서 수집·정규화"] --> B["검색 인덱스"]
    Q["질문"] --> C["질문 유형 분류"]
    B --> D["검색·재순위화"]
    C -->|"최신 공지·이벤트 목록"| E["문서 메타데이터 조회"]
    C -->|"일반 질문"| D
    D --> F["표 행·본문 근거 선택"]
    F --> G["Qwen3-8B가 답안 작성"]
    F -->|"검증 가능한 구조화 근거"| H
    G --> H["주장과 인용 검증"]
    E --> I["답변·보류·공식 인용"]
    H --> I
```

## 평가에서 확인한 점

- **공개 A6 평가**에서 봉인된 출력 32개를 사람이 원문과 대조해 **20개를 정답**으로 판정했습니다. A6 실행 당시의 결과입니다. [평가 방법과 결과](PORTFOLIO.md#8-3막--product-free-rag-현재)
- **2026-12-14 로컬 모델 비교**에서 Qwen3-8B는 표 질문 6/6, Gemma 4 E4B는 5/6을 정확한 인용과 함께 답했습니다. Gemma는 모델 VRAM을 5.61 GiB에서 2.78 GiB로 줄였습니다. 운영에는 Qwen3-8B를 유지했습니다. [실험 조건과 선택 이유](docs/model-selection.md)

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
- [기술 보고서](PORTFOLIO.md) · [평가·실험 기록](reports/v3/) · [초기 SLM 연구 기록](PORTFOLIO_REPORT.md)

## Data Source Notice

The [MIT license](LICENSE) covers the project code. Neople owns the original Dungeon & Fighter content under `data/`. The repository includes it for non-commercial research and education. Rights holders can request removal by opening an issue.
