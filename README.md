# Advanced Ontology – 시설물 업무일지 구조화 PoC

> 📌 **인턴십 PoC 기록용 저장소입니다.** 고객사 업무일지 데이터와 RDF 파일이 포함되지 않아 그대로는 실행되지 않습니다.

<p align="center">
  <img src="docs/images/ontology_based_chatbot.png" alt="LINK FMS Main" width="100%">
</p>

<p align="center">
  <img src="docs/images/graph_search1.png" alt="LINK FMS Main" width="100%">
</p>

<p align="center">
  <img src="docs/images/graph_search2.png" alt="LINK FMS Main" width="100%">
</p>

> 첫 번째 화면은 PoC 당시 구현한 질의응답 UI(Python 기반 웹 UI)입니다. 이 저장소에는
> 데이터 구조화 · NL→SPARQL · 그래프 시각화에 해당하는 스크립트만 포함돼 있고,
> **UI 코드는 포함돼 있지 않습니다.** 2·3번째는 pyvis 그래프 시각화 결과입니다.

<br>

대기업 시설물 관리팀의 수기 업무일지를 **Ontology 기반 지식 그래프**로 변환하고, GPT + SPARQL 조합으로 질의응답을 수행하는 PoC 프로젝트입니다. 자유서술형 텍스트를 자동으로 추출·정제해 일자·작업자·작업시간·장소·업무내용·업무계획·자재 관계를 명시적으로 표현하고, RDF 그래프를 통해 탐색할 수 있도록 설계했습니다.



## 🧾 프로젝트 개요

- **데이터**: 2024년 이전 업무일지(PDF → 엑셀/CSV로 추출, 추출 스크립트는 저장소에 없음)에 기록된 자유서술형 텍스트
- **목표**:
  1. 일자·작업자·작업시간·장소·업무내용·업무계획·자재(품명/규격/수량) 등의 핵심 속성을 자동 추출
  2. Ontology(OWL/RDF)로 구조화해 관계를 명시
  3. GPT가 자연어 질문을 SPARQL 질의로 변환해 RDF 그래프를 조회하고, 조회 결과를 문장형 답변으로 돌려주는 질의 인터페이스 구현 (맨 위 스크린샷 — 이 저장소에 포함된 `2sparql_gpt.py`는 SPARQL 생성·실행까지의 CLI 버전입니다)
  4. 그래프 시각화로 업무 관계를 탐색할 수 있는 PoC 제공

---

## 🛠 기술 스택

- **Python**: 데이터 전처리, RDF 생성, SPARQL 실행
- **GPT API**: 자연어 질의 → SPARQL 변환
- **rdflib**: RDF/TTL 파일 생성 및 질의
- **Protégé**: Ontology 설계 및 관리
- **pyvis**: RDF 그래프 시각화
- **Regex/Pandas**: 자유서술형 텍스트에서 속성 추출

---

## 📁 주요 파일

<div align="center">
  <img src="docs/images/architecture.svg" alt="FMS 온톨로지 PoC 전체 아키텍처" width="900">
</div>

| 파일 | 설명 |
| --- | --- |
| `automatic_classification.py` | CSV 업무일지를 읽어 일자·작업자·작업시간·장소·업무내용·업무계획·자재(품명/규격/수량)를 추출하고 FMS Ontology 개체로 RDF 트리플 생성 |
| `2sparql_gpt.py` | 사용자 질문을 GPT-4o로 SPARQL 쿼리로 변환 후 RDF 그래프를 조회하는 CLI |
| `1sparql.py` | 직접 SPARQL을 작성해 RDF 그래프를 조회하는 예제. 기본 입력은 `1122.rdf`이며 `FMS_SPARQL_RDF`로 바꿀 수 있음 |
| `3pyvis.py`, `4pyvis_search.py`, `5pyvis_search.py` | RDF 그래프를 pyvis로 시각화. `3`은 기본 시각화, `4`·`5`는 검색/하이라이트 기능 포함. `3`·`4`는 `11final_merge.ttl`, `5`는 `owl_vol1_clean.ttl`을 입력으로 사용 |
| `*.rdf`, `*.ttl` | Protégé에서 관리하는 Ontology 및 병합 데이터 (`11final_merge.ttl` 등) — **로컬 파일이며 이 저장소에는 포함돼 있지 않음** (아래 참고사항) |

---

## 🚀 실행 방법

> **파일 흐름**: 업무일지 CSV → (2단계) `protege_ready_fms_data.rdf` 생성 → Protégé에서 병합·정제 → `11final_merge.ttl` / `owl_vol1_clean.ttl` 스냅샷 → (3·4단계 스크립트가 이 스냅샷을 읽음). 스크립트별 기본 경로는 `FMS_*` 환경변수로 바꿀 수 있습니다.

1. **가상환경 구성 및 패키지 설치**
   ```bash
   python -m venv .venv
   source .venv/bin/activate  # Windows: .venv\Scripts\activate
   pip install -r requirements.txt  # rdflib, openai, pyvis 등
   ```

2. **업무일지 → RDF 변환**
   ```bash
   python automatic_classification.py
   ```
   - 기본 입력은 스크립트와 같은 디렉토리의 `최종업무일지데이터.csv` (환경변수 `FMS_SOURCE_CSV`로 다른 경로 지정 가능)
   - 결과 RDF는 스크립트와 같은 디렉토리에 `protege_ready_fms_data.rdf`로 저장됨 (환경변수 `FMS_RDF_OUTPUT`으로 변경 가능)

3. **GPT 기반 SPARQL 질의**
   ```bash
   python 2sparql_gpt.py
   ```
   - `.env` 파일에 `OPENAI_API_KEY` 필요
   - 자연어 질문 입력 → GPT가 SPARQL 생성 → RDF 그래프 질의 결과 출력

4. **그래프 시각화**
   ```bash
   python 3pyvis.py          # 기본 시각화
   python 4pyvis_search.py   # 검색/하이라이트 기능 포함
   ```
   - 결과 HTML(`rdf_graph_grouped.html` 등)을 브라우저에서 열어 관계 탐색

---

## 📊 Ontology 구조

- 네임스페이스: `http://linkfms.kr/ontology/fms#`
- 클래스 (`RDF.type`으로 생성하는 개체)
  - `Work`: 개별 작업 (일자/시간/작업자/내용 연결)
  - `Worker`: 작업자 및 이름
  - `Date`: 작업 일자
  - `Material`: 자재 (품명·규격·수량)
- 속성 (리터럴로 작업에 붙는 값)
  - `hasLocation`, `hasPlan`, `hasTime`, `hasWorkContent`, `hasName`, `hasSpecification`, `hasQuantity` 등
  - 장소·업무계획·시간은 별도 클래스가 아니라 `Work`의 속성값이다
- Ontology는 Protégé에서 관리하며 `11final_merge.ttl`, `owl_vol1_clean.ttl` 등 파일명으로 구분한 로컬 스냅샷으로 관리됩니다. **원본 업무일지 CSV와 RDF/TTL 스냅샷은 고객사 데이터라 이 저장소에 포함하지 않았습니다** — 따라서 저장소를 클론한 것만으로는 시각화·질의 스크립트를 바로 실행할 수 없고, 동일 스키마의 CSV(필수 컬럼: `일자`, `작업자`, `작업시간`, `업무내용`, `업무계획`, `품명`, `규격`, `수량`)를 `FMS_SOURCE_CSV`로 지정해 `automatic_classification.py`부터 실행해야 합니다. 단, `automatic_classification.py`는 RDF/XML(`.rdf`)로 저장하고 `2sparql_gpt.py`·`3pyvis.py`·`4/5pyvis_search.py`는 Turtle(`format="turtle"`)로 읽으므로, 생성된 `.rdf`를 Protégé 등에서 Turtle(`.ttl`)로 변환한 뒤 경로를 지정해야 합니다 (`2sparql_gpt.py`: `FMS_RDF_PATH`, `3pyvis.py`·`4pyvis_search.py`: `FMS_VIS_RDF`, `5pyvis_search.py`: `FMS_VIS_CLEAN_RDF`). `1sparql.py`만 확장자로 포맷을 추론하므로 `.rdf`를 그대로 읽을 수 있습니다(`FMS_SPARQL_RDF`). 시각화 결과 HTML 경로는 `FMS_VIS_OUTPUT`(3), `FMS_VIS_SEARCH_OUTPUT`(4), `FMS_VIS_CLEAN_OUTPUT`(5)으로 바꿀 수 있습니다.

---

## 🔮 향후 개선 아이디어

- 자동 추출 정확도 향상을 위한 NER/ML 모델 도입
- 문장형 답변 단계(UI)를 이 저장소 코드로 이식
- 관계 시각화 대시보드 웹앱 전환

---

## 📩 문의

- maintainer: danielshin (Internship 프로젝트)
- 용도: PoC / 연구 목적

언제든지 issue나 PR로 개선점을 제안해 주세요! 😊
