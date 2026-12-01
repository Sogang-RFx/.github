<p align="center">
  <img src="./assets/hero.svg" width="100%" alt="AutoRFx — 다국어 자동차 부품 RFQ를, 원문 각주부터 사전원가 판단까지." />
</p>

<p align="center">
  <b>서강대학교 빅데이터종합설계(캡스톤디자인) 3조 × (주)겁쟁이사자들</b><br>
  <sub>Immutable Source Preservation · Clause-Level Citation Enforcer · Pre-Cost Intelligence</sub>
</p>

<p align="center">
  <a href="https://github.com/Sogang-RFx/AutoRFx"><b>프로젝트</b></a> &nbsp; · &nbsp;
  <a href="https://github.com/Sogang-RFx/AutoRFx/tree/main/src">소스코드</a> &nbsp; · &nbsp;
  <a href="https://github.com/Sogang-RFx/AutoRFx/tree/main/docs">아키텍처 문서</a> &nbsp; · &nbsp;
  <a href="https://github.com/Sogang-RFx/AutoRFx/issues">이슈 · 마일스톤</a>
</p>

---

## 배경

자동차 부품 협력사(Tier-1/Tier-2)는 글로벌 완성차(OEM)로부터 수백 페이지에 달하는 다국어 견적요청서(RFQ)를 접수합니다. OEM과 계약이 체결되면 3~6년 이상 장기 납품이 이어지기 때문에, 단일 조항이나 공차(Tolerance)·독소조항을 오역·누락할 경우 수년간 막대한 손실로 직결됩니다. 또한 부서별(연구개발·구매·품질·원가 등) 요구조건 분류와 중소기업이 가장 어려워하는 **사전원가(Pre-cost) 산출** 과정에서 극심한 실무 병목이 발생합니다.

## 개요

**AutoRFx는 대용량 다국어 자동차 부품 RFQ(PDF·DOC·DOCX·XLSX)를 원본 훼손 없이 계층 파싱하여, 부서별 조항 라우팅·문서 간 정합성 점검·정밀 원문 각주(Citation) 추적·사전원가(Go/No-Go) 판단을 지원하는 플랫폼입니다.**

원본 불변(Immutable Original)과 규칙 우선·검증 인용 원칙 아래, 분석 결과나 번역·챗봇 답변을 클릭하면 원본 문서의 정확한 페이지와 문장 위치로 즉시 역추적할 수 있습니다. 로그인 기반 부서별 권한 분리(RBAC)·평탄화 원문 PDF 보안, 하이브리드 검색 기반 Citation-First 챗봇, 9단계 사전원가 시뮬레이터, 3D RFQ 흐름도를 FastAPI 백엔드와 Next.js 웹 워크벤치로 제공합니다.

## 팀

<table>
  <tr>
    <td align="center" width="20%" valign="top">
      <a href="https://github.com/HongminYun"><img src="https://avatars.githubusercontent.com/HongminYun?s=200" width="80" height="80" alt="윤홍민" /></a><br>
      <b>윤홍민</b><br>
      <a href="https://github.com/HongminYun"><sub>@HongminYun</sub></a><br><br>
      <sub>PM · 프로젝트 총괄<br>산학 조율 · 기획</sub>
    </td>
    <td align="center" width="20%" valign="top">
      <a href="https://github.com/PJH720"><img src="https://avatars.githubusercontent.com/PJH720?s=200" width="80" height="80" alt="박재현" /></a><br>
      <b>박재현</b><br>
      <a href="https://github.com/PJH720"><sub>@PJH720</sub></a><br><br>
      <sub>Tech Lead · 아키텍처<br>풀스택 · 보안 · UX</sub>
    </td>
    <td align="center" width="20%" valign="top">
      <a href="https://github.com/hyeonmocho"><img src="https://avatars.githubusercontent.com/hyeonmocho?s=200" width="80" height="80" alt="조현모" /></a><br>
      <b>조현모</b><br>
      <a href="https://github.com/hyeonmocho"><sub>@hyeonmocho</sub></a><br><br>
      <sub>AI 검색 · 임베딩<br>하이브리드 · 평가</sub>
    </td>
    <td align="center" width="20%" valign="top">
      <a href="https://github.com/kangms0509"><img src="https://avatars.githubusercontent.com/kangms0509?s=200" width="80" height="80" alt="강명서" /></a><br>
      <b>강명서</b><br>
      <a href="https://github.com/kangms0509"><sub>@kangms0509</sub></a><br><br>
      <sub>사전원가 · 가격표<br>도메인 · 데이터셋</sub>
    </td>
    <td align="center" width="20%" valign="top">
      <a href="https://github.com/bhbh0403"><img src="https://avatars.githubusercontent.com/bhbh0403?s=200" width="80" height="80" alt="손채민" /></a><br>
      <b>손채민</b><br>
      <a href="https://github.com/bhbh0403"><sub>@bhbh0403</sub></a><br><br>
      <sub>서비스 기획 · 문서<br>발표자료 · 도메인</sub>
    </td>
  </tr>
</table>

## 담당 범위 상세

| 담당 | 영역 | 상세 |
| :--- | :--- | :--- |
| **윤홍민** | PM · 산학협력 총괄 | 팀 일정·예산·행정 총괄, 산학 멘토((주)겁쟁이사자들) 요구사항 조율 및 기업 제공 자료·OpenAI API·AWS EC2 인프라 확보, 초기 계획 발표, 테스트용 공개 RFQ 추가 수집 및 시연 구성 조율 |
| **박재현** | Tech Lead · 아키텍처 · 풀스택 · 보안 · UX | E2E 파이프라인(원본 불변·기준 PDF 변환·문장/조항 파서·문서 간 정합성·Citation Enforcer) 및 FastAPI·Next.js(JSON Schema 계약) 구축, 로그인·부서별 RBAC·평탄화 범위 원문 PDF 보안 구현, 문장 단위 번역 및 다국어 Citation-First 챗봇 재설계, 잉크 입자·3D RFQ 흐름도·SSE 진행 스트림·음성 API 구현, AWS EC2 배포 및 PR 리뷰·자동화 테스트 체계 구축 |
| **조현모** | AI 검색 · 임베딩 · 검색 평가 | 다국어 임베딩(`BAAI/bge-m3` → OpenAI `text-embedding-3-large`) + BM25 하이브리드 검색 파이프라인 구축, 검색 비교 CLI(`compare-search`) 및 정답 표 기반 자동 채점·모델별 근거 임계값 보정(`score-search`) 구현, 임베딩 장애 시 키워드 검색 폴백·번역 표지 버그 수정 및 배포 서버 LLM 연동 지원 |
| **강명서** | 도메인 설계 · 사전원가 · 데이터셋 | 제조·유통 9단계 사전원가 Go/No-Go 산식·1차 넉아웃 Q&A·회사 단가표 설정 구현, 다양한 양식의 PDF·Excel 다중 가격표 자동 파싱 및 미인식 열 매핑 UI 개발, 8개 부서·10개 업무 영역(`work_areas.yaml`)·커스텀 부서 매핑 설계, 공공조달 및 OEM 표준 기반 합성 RFQ(개발·평가 세트 분리)와 정답지 초안 구축 |
| **손채민** | 서비스 기획 · 발표자료 · 도메인 협업 | 초기 계획 및 최종 멘토링 프로젝트 소개서·발표 덱(PPT) 제작 및 반복 개편 총괄(문제 정의·전체 워크플로우·커스텀 부서·사전원가 흐름·시연 영상 및 QR 연동), 사용자 시나리오·기대효과·보완점 정리 및 도메인 기준·정답지 검토 협업 |

## 리포지토리

| 이름 | 설명 | 링크 |
| :--- | :--- | :--- |
| **AutoRFx** | 다국어 RFQ 분석 파이프라인(FastAPI), 원문 인용 검증·RBAC 보안, 하이브리드 검색, 사전원가 Go/No-Go 및 Next.js 웹 워크벤치 통합 저장소 | [저장소 보기](https://github.com/Sogang-RFx/AutoRFx) |
| **.github** | 팀 소개, 최종 R&R 및 프로젝트 개요를 게시하는 GitHub Organization 프로필 | [저장소 보기](https://github.com/Sogang-RFx/.github) |

---

<p align="center">
  <b>Team Sogang-RFx</b><br>
  <sub>Sogang University Capstone Design 2026 · Automotive RFx Intelligence</sub>
</p>
