<img src="banner.svg" alt="변성진, 화면부터 서버까지 만드는 웹 개발자" width="100%" />

React로 화면을 만들고, Spring Boot와 FastAPI로 서버까지 직접 만드는 웹 개발자입니다.<br>
써 보면서 불편했던 점을 찾아 고치고, 그 과정을 README에 기록합니다.

## 프로젝트

<table>
<tr>
<td width="260" align="center"><a href="https://github.com/byun970/wms-api"><img src="https://raw.githubusercontent.com/byun970/wms-api/main/docs/picking.png" width="150" alt="WMS 피킹 내비 화면" /></a></td>
<td>

### [WMS 피킹 내비게이션](https://github.com/byun970/wms-api)

물류센터에서 일한 경험으로 만들고 있는, 덜 걷는 피킹 순서를 안내하는 서비스

- 통로 구조를 반영한 경로 계산으로 샘플 주문의 이동 거리 **약 21% 감소**
- 동시 주문의 재고 초과 차감을 **비관적 락**으로 해결
- 재고 조회 N+1 해결 (**쿼리 46번 → 1번**)

`Spring Boot` `JPA` `MySQL` `Docker` `Vue 3` · [화면 레포](https://github.com/byun970/wms-web)

</td>
</tr>
<tr>
<td width="260" align="center"><a href="https://fctactics.vercel.app"><img src="https://raw.githubusercontent.com/byun970/fctactics/master/public/og-image.png" width="240" alt="FC TACTICS" /></a></td>
<td>

### [FC TACTICS](https://github.com/byun970/fctactics)

FC온라인 전적, 스쿼드, 플레이 스타일을 보여주는 전적 검색 사이트

- 서버리스 프록시로 **API 키를 서버로** 옮기고, 데이터 성격별로 캐시 기간 분리
- [AI 코치 서버](https://github.com/byun970/fctactics-ai): 전술 문서를 근거로 답하는 **RAG 챗봇**. SSE 스트리밍 응답, 출처 표시, 관련 문서가 없으면 답을 지어내지 않도록 유사도 기준 적용

`React` `TypeScript` `TanStack Query` `FastAPI` `LangChain` `Chroma` `Gemini` · [사이트 바로가기](https://fctactics.vercel.app)

</td>
</tr>
</table>

## 기술

**Frontend**<br>
<img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React" />
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
<img src="https://img.shields.io/badge/Vue_3-35495E?style=flat-square&logo=vuedotjs&logoColor=4FC08D" alt="Vue 3" />
<img src="https://img.shields.io/badge/Tailwind_CSS-0B1120?style=flat-square&logo=tailwindcss&logoColor=06B6D4" alt="Tailwind CSS" />

**Backend**<br>
<img src="https://img.shields.io/badge/Java-437291?style=flat-square&logo=openjdk&logoColor=white" alt="Java" />
<img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot" />
<img src="https://img.shields.io/badge/JPA-59666C?style=flat-square&logo=hibernate&logoColor=white" alt="JPA" />
<img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL" />
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
<img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />

**Infra**<br>
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
<img src="https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white" alt="Vercel" />
<img src="https://img.shields.io/badge/Render-000000?style=flat-square&logo=render&logoColor=white" alt="Render" />

## 연락처

byun970@gmail.com
