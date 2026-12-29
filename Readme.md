# School Project

책을 찾는 대화형 사서, 학생의 풀이 기록에 맞춰 힌트를 주는 분수 교실, 한신대학교 경기캠퍼스를 둘러보는 3D 지도. 세 프로젝트는 교과에서 배운 에이전트 설계와 웹 기술을 실제 사용 흐름에 적용한 결과물입니다.

| 프로젝트 | 무엇을 체험할 수 있나요? | 실행 환경 |
| --- | --- | --- |
| [AI Librarian Agent](https://github.com/kenitoa/school-project/tree/AI-Librarian-Agent) | 한국어로 책을 찾고, 앞서 찾은 책에 대해 다시 질문하고, 독서 선호를 기억시키기 | Windows 명령창, Python, 로컬 Ollama |
| [분수 탐험 교실](https://github.com/kenitoa/school-project/tree/final-project-my-own-multi-agent-project) | 같은 분수 질문에 감정 표현이나 최근 풀이 기록을 바꿔 힌트가 어떻게 달라지는지 비교하기 | Python 로컬 서버와 브라우저 |
| [한신대학교 경기캠퍼스 3D 조감도](https://github.com/kenitoa/school-project/tree/hanshin_Univesary) | 캠퍼스를 한눈에 보고 건물과 시설을 검색한 뒤 3D·2D·문자로 탐색하기 | 브라우저, 전체 기능은 Node.js 서버 사용 |

## AI Librarian Agent · 책을 찾고 다음 질문까지 이어가는 AI 사서

“이 저자의 책을 찾아줘”라고 물어본 뒤 “그 책 대출 가능해?”라고 이어서 질문해 보세요. 수업용 목록에 있는 11권을 제목이나 저자로 조회하고, 앞선 대화에서 가리킨 책을 찾아 후속 질문을 처리하는 한국어 사서 보조 에이전트입니다.

- **목록을 근거로 답변.** 제목과 저자를 조회하고, 목록에 대출 정보가 없을 때는 확인할 수 있는 범위를 안내합니다.
- **독서 취향을 대화에 반영.** 선호를 저장해 같은 프로그램의 새 대화에서도 확인할 수 있습니다. 기억은 실행 중에만 유지됩니다.
- **처리 과정을 살펴보는 시연.** 일반 모드에서는 한국어 대화가 표시됩니다. `--trace`를 사용하면 호출한 도구와 최종 회신 검수 상태도 볼 수 있습니다.

**시작하기.** 브랜치 안내에 따라 로컬 Ollama와 `qwen-local` 모델을 준비한 뒤 Windows에서 `start.cmd`를 실행합니다. Python 3.14에서 검증된 절차와 예시 질문이 제공됩니다.

[실행 방법 및 시연 질문](https://github.com/kenitoa/school-project/blob/AI-Librarian-Agent/README.md)

## 분수 탐험 교실 · 같은 질문에도 풀이 이력에 맞는 힌트

![분수 탐험 교실의 분수 비교 질문과 안내 화면](https://raw.githubusercontent.com/kenitoa/school-project/a39264a9eaf5bd9b427e1b51da9031d81d9211d4/docs/screenshots/fraction-tutor.webp)

*예제 학생으로 분수 비교 질문을 제출한 로컬 웹 앱 화면입니다.*

초등 3~4학년 분수 학습용 멀티 에이전트 시제품입니다. “분모가 같은 분수는 어떻게 비교해?”라는 질문을 그대로 두고 걱정 표현이나 가상 학생의 최근 풀이 기록을 바꾸면, 설명과 힌트가 각각 어떤 근거로 결정되는지 비교할 수 있습니다.

- **설명 근거와 학생 기록을 함께 확인.** 문서 워커는 분수 학습 자료에서 관련 내용을 찾고, MCP 시스템 워커는 로컬 SQLite에서 가상 학생의 최근 기록을 조회합니다.
- **공감과 난이도를 각각 조절.** 질문에 담긴 표현에 따라 답변의 말투를 조절하고, 풀이 기록에 따라 기초 또는 심화 확인 문제를 선택합니다.
- **답변의 결정 과정을 공개.** 자료 출처, 선택된 문제, 단계별 실행 기록과 최근 두 응답을 화면에서 대조할 수 있습니다. 교사 승인·수정·이관은 로컬 시뮬레이션으로 체험합니다.

**시작하기.** Python 가상환경에 `requirements.txt`의 의존성을 설치하고 `web.py`를 실행한 뒤 브라우저에서 `http://127.0.0.1:8765`를 엽니다. 예제 학생 기록을 이용하며 API 키 없이 시연할 수 있습니다.

[실행과 단계별 시연](https://github.com/kenitoa/school-project/blob/final-project-my-own-multi-agent-project/README.md) · [에이전트 설계 문서](https://github.com/kenitoa/school-project/blob/final-project-my-own-multi-agent-project/DESIGN.md)

## 한신대학교 경기캠퍼스 3D 조감도 · 캠퍼스 전체에서 건물 내부까지

![한신대학교 경기캠퍼스 전체 3D 조감도와 건물 탐색 패널](https://raw.githubusercontent.com/kenitoa/school-project/2165ba3fff106a69a840bcaf46d3bb1a85575078/evidence/screenshots/desktop-refinement-default.png)

*실제 캠퍼스 조감도 화면. 건물과 외부 공간을 한 화면에서 탐색할 수 있습니다.*

[건물 내부 상세 화면 보기](https://raw.githubusercontent.com/kenitoa/school-project/2165ba3fff106a69a840bcaf46d3bb1a85575078/evidence/screenshots/desktop-interior.png)

Babylon.js 기반 캠퍼스 탐색 프로젝트입니다. 경기캠퍼스 전체를 위에서 살펴보고, 건물이나 시설을 검색해 해당 위치로 이동한 뒤 외관과 내부 상세를 볼 수 있습니다.

- **넓은 부지와 세부 공간을 이어서 보기.** 16개 건물과 함께 운동장, 주차 구역, 보행로, 출입구 등을 탐색합니다. 조감도, 수직으로 내려다보는 화면, 자유 탐색 보기를 이용할 수 있습니다.
- **찾은 장소를 다시 열기.** 건물명·번호·별칭으로 검색하고, 공간을 3D·2D·문자로 살펴볼 수 있습니다. 즐겨찾기, 가상 투어, 공유 링크와 QR 기능을 제공합니다.
- **공간 자료를 관리하고 검토.** 서버 실행 환경에서는 자료 변경 비교, 제보 검토, 승인·공개 및 복구 흐름을 확인할 수 있습니다. 공개 자료에는 출처와 확인 수준을 표시합니다.

**시작하기.** Windows에서 Node.js 22.22.3 이상을 준비한 뒤 브랜치의 `start.cmd`를 실행합니다. 조감도에는 추정한 건물 형상과 지형이 포함되며, 최신 현장 접근성은 별도 검증이 필요합니다.

[실행 및 탐색 안내](https://github.com/kenitoa/school-project/blob/hanshin_Univesary/ReadMe.md) · [자료의 출처와 정확도](https://github.com/kenitoa/school-project/blob/hanshin_Univesary/docs/accuracy.md)
