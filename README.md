# 김국환 | AI 활용 및 소프트웨어 개발 포트폴리오

| 포트폴리오 | 담은 내용 | 파일 |
| --- | --- | --- |
| **[바이브 코딩 개발](./docs/01-development.pdf)** | 개인 소프트웨어 6개를 기획하고 구현한 과정과 실제 제품 화면 | [PDF 다운로드](https://github.com/kimkuk067-bit/ai-portfolio/raw/refs/heads/main/docs/01-development.pdf) 7쪽 |
| **[비개발 문제 해결과 AI 활용](./docs/02-ai-in-practice.pdf)** | 자료 검색, 에이전트 협업, 제품 기획, 오류 분석 등 11개 사례 | [PDF 다운로드](https://github.com/kimkuk067-bit/ai-portfolio/raw/refs/heads/main/docs/02-ai-in-practice.pdf) 13쪽 |

제목을 선택하면 GitHub에서 미리 볼 수 있습니다. 문서 안의 목차와 외부 링크는 PDF를 내려받아 이용해 주세요.

기업 IT 운영 현장에서 사용자 지원과 프로젝트 관리를 맡았습니다. 두 문서는 개인 프로젝트와 연구 기록입니다. 제가 문제와 검증 기준을 정하고, AI에 구현과 자료 대조를 맡긴 뒤 실행 기록과 원문을 확인해 어떤 변경을 적용할지 결정했습니다.

## 개발 프로젝트 6개

프로젝트 이름을 누르면 설계와 검증 과정을, 이미지를 누르면 실제 화면을 크게 볼 수 있습니다.

| 제품 화면 | 제가 내린 판단과 확인한 결과 |
| :--- | :--- |
| [<img src="./screens/workflow-console.png" alt="Workflow Console AI 작업 관리 화면" width="245">](./screens/workflow-console.png) | **[Workflow Console](https://github.com/kimkuk067-bit/workflow-console)**　AI 작업 관리<br><br>코드 수정 직전에 멈춘 개발 사본을 두 번 열었습니다. 첫 번째에는 남은 수정과 시험이 한 번씩 실행됐고, 두 번째에는 추가 실행이 없었습니다. |
| [<img src="./screens/global-cycle-map.png" alt="Global Cycle Map 글로벌 자산 비교 화면" width="245">](./screens/global-cycle-map.png) | **[Global Cycle Map](https://github.com/kimkuk067-bit/global-cycle-map)**　글로벌 자산 비교<br><br>새 공시가 없는 ETF를 수집 오류로 분류해 30종이 빠졌습니다. 공통 마감일과 개별 공시일을 구분해 비교 대상이 58종에서 88종으로 복원된 것을 확인했습니다. |
| [<img src="./screens/market-atlas-v2.jpg" alt="Market Atlas v2 시장 신호 분석 화면" width="245">](./screens/market-atlas-v2.jpg) | **[Market Atlas v2](https://github.com/kimkuk067-bit/market-atlas-v2)**　시장 신호 분석<br><br>40개 종목의 1년치 자료로 매수 등급을 비교했습니다. 새 등급의 표본이 16건에 그쳤고 평균 변화율도 낮아 적용을 보류했습니다. [CMC 해커톤 제출본](https://github.com/kimkuk067-bit/market-atlas-cmc-hackathon) |
| [<img src="./screens/trading-desk.png" alt="Trading Desk 차트와 모의 거래 화면" width="245">](./screens/trading-desk.png) | **[Trading Desk](https://github.com/kimkuk067-bit/trading-desk)**　차트와 모의 거래<br><br>지표 계산에 쓰는 과거 자료의 시작점을 고정했습니다. 서버를 재시작한 뒤 모의 거래 34건의 내역과 비용, 자산 곡선이 일치했습니다. |
| [<img src="./screens/studiodeck.jpg" alt="StudioDeck 콘텐츠 제작 화면" width="245">](./screens/studiodeck.jpg) | **[StudioDeck](https://github.com/kimkuk067-bit/studiodeck)**　콘텐츠 제작<br><br>출력이 중단되면 기존 작업 번호로 이어서 처리하도록 설계했습니다. 격리 환경에서 복구한 영상의 240프레임을 끝까지 읽어 확인했습니다. |
| [<img src="./screens/ai-it-helpdesk.jpg" alt="AI IT Helpdesk 사내 IT 문의 처리 화면" width="245">](./screens/ai-it-helpdesk.jpg) | **[AI IT Helpdesk](https://github.com/kimkuk067-bit/ai-it-helpdesk)**　사내 IT 문의 처리<br><br>서버가 문의를 접수한 뒤 앱이 빈 응답을 실패로 처리하는 문제를 재현했습니다. 접수와 답변 완료를 구분하고 Outlook 문의로 최종 답변까지 확인했습니다. |

## 비개발 사례에서 확인한 세 가지

**같은 근거를 찾는 데 문서 전체가 필요할까?**　2쪽  
찾을 문구를 아는 문서 11개에서 전체 읽기와 문구 검색을 비교했습니다. 두 차례 모두 같은 단락을 찾았고, 반환된 본문은 115,098바이트에서 6,023바이트로 **94.77% 감소**했습니다. 문서마다 응답 시간 차이가 커서 속도 개선에 대한 판단은 보류했습니다.

**출처를 찾은 AI가 틀린 주장도 찾아냈을까?**　9쪽  
기사 12건에서 뽑은 주장 16개를 같은 시간과 도구로 검증했습니다. 일반 검색과 주장별 검증 모두 근거 링크 15개를 확인했습니다. 실제 오류 3건을 기준으로 다시 채점하자 일반 검색은 1건, 주장별 검증은 0건을 찾았습니다. 이 표본에서는 추가 도구를 도입할 근거가 부족했습니다.

**모바일에서 대화가 사라진 걸까, 이름이 달라진 걸까?**　10쪽  
PC와 모바일에서 같은 대화 43건을 ID로 대조했습니다. 모바일 그룹명은 43건 모두 작업 폴더명과 일치했지만, PC의 프로젝트 표시명과 비교하면 **27건이 달랐습니다**. 확인한 조건과 재현 절차를 [OpenAI Codex 공개 이슈 #63632](https://github.com/openai/codex/issues/63632)에 남겼습니다.

---

2026년 12월 작성. 검증 결과는 각 문서에 명시한 개인 개발 환경과 표본을 기준으로 합니다.
