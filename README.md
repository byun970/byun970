## 변성진

React로 화면을 만들고, Spring Boot와 FastAPI로 서버까지 직접 만드는 웹 개발자입니다.<br>
써 보면서 불편했던 점을 찾아 고치고, 그 과정을 README에 기록합니다.

### 프로젝트

**[WMS 피킹 내비게이션](https://github.com/byun970/wms-api)** · Spring Boot, JPA, MySQL, Docker, Vue 3 ([화면 레포](https://github.com/byun970/wms-web))<br>
물류센터에서 일한 경험으로 만들고 있는, 덜 걷는 피킹 순서를 안내하는 서비스
- 통로 구조를 반영한 경로 계산으로 샘플 주문의 이동 거리 약 21% 감소
- 동시 주문의 재고 초과 차감을 비관적 락으로 해결
- 재고 조회 N+1 해결 (쿼리 46번 → 1번)

**[FC TACTICS](https://github.com/byun970/fctactics)** · React, TypeScript, TanStack Query, Vercel ([사이트 바로가기](https://fctactics.vercel.app))<br>
FC온라인 전적, 스쿼드, 플레이 스타일을 보여주는 전적 검색 사이트
- 서버리스 프록시로 API 키를 서버로 옮기고, 데이터 성격별로 캐시 기간 분리

**[FC TACTICS AI](https://github.com/byun970/fctactics-ai)** · FastAPI, LangChain, Chroma, Gemini<br>
전술 문서를 근거로 답하는 RAG 챗봇 서버
- SSE 스트리밍 응답, 출처 표시, 관련 문서가 없으면 답을 지어내지 않도록 유사도 기준 적용

### 기술

- **Frontend**: React, TypeScript, Vue 3, Tailwind CSS
- **Backend**: Java, Spring Boot, JPA, MySQL, Python, FastAPI
- **Infra**: Docker, Vercel, Render

### 연락처

byun970@gmail.com
