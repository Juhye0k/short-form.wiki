# Shortform 프로젝트 위키

> 게시 기준: [PR #5](https://github.com/Juhye0k/short-form/pull/5) 검토 중(main 미병합) · [게시 원본 커밋 0167efd](https://github.com/Juhye0k/short-form/commit/0167efd63d57196b34a80f16ab64aa8ce9773ef8). 본문의 로컬 작업 기록 이후 원격 푸시·Wiki 동기화를 진행했습니다.

> 기준일: 2026-11-15 · 대상: 처음 합류한 개발자와 프로젝트 검토자

롱폼 영상에서 복수 하이라이트를 추천하고, 사용자가 자막을 수정해 숏폼으로 출력하는 서비스를 만든다. 개발 과정에서는 AI 코딩 에이전트의 변경을 검증할 하네스도 함께 개선한다.

**10초 추출과 한국어 전사 기반 하이라이트 추천·선택 추출을 연결했다.** 추천 AI는 기본 비활성화이며 실제 모델 품질은 미평가다. SNS-006은 [확인 후 YouTube 업로드](https://github.com/Juhye0k/short-form/wiki/05-development-youtube-upload)를 추가하며 별도 승인된 합성 영상으로 실제 비공개 Shorts 업로드·Studio 분류를 확인했다. 자막 편집·운영 배포·자동 복구는 후속 단계다. [추천 실행 안내](https://github.com/Juhye0k/short-form/wiki/05-development-highlight-recommendations)와 [현황](https://github.com/Juhye0k/short-form/wiki/07-governance-status)에서 검증 범위를 확인한다.

공식 문서 열람 위치는 [GitHub Wiki](https://github.com/Juhye0k/short-form/wiki)다. 카테고리별 목차와 사이드바에서 세부 문서를 탐색한다. 코드 저장소의 wiki/ 폴더에는 게시 원본을 보관한다.

## 처음 읽는 순서

1. [문제 정의](https://github.com/Juhye0k/short-form/wiki/01-product-problem-definition)와 [범위](https://github.com/Juhye0k/short-form/wiki/01-product-scope-and-reference)
2. [현황과 검증 근거](https://github.com/Juhye0k/short-form/wiki/07-governance-status)
3. [단계별 실행 계획](https://github.com/Juhye0k/short-form/wiki/02-delivery-roadmap)
4. [시스템 구조](https://github.com/Juhye0k/short-form/wiki/03-architecture-system-overview)와 [실행 흐름](https://github.com/Juhye0k/short-form/wiki/03-architecture-runtime-flows)
5. [기술 선택 근거](https://github.com/Juhye0k/short-form/wiki/04-decisions)
6. [개발 환경 시작](https://github.com/Juhye0k/short-form/wiki/05-development-onboarding)과 [하네스 시작하기](https://github.com/Juhye0k/short-form/wiki/05-development-harness)

## 카테고리

| 카테고리 | 찾을 수 있는 내용 |
|---|---|
| [01 제품](https://github.com/Juhye0k/short-form/wiki/01-product) | 문제·사용자·가치·MVP·참고 제품 |
| [02 실행 계획](https://github.com/Juhye0k/short-form/wiki/02-delivery) | 0~6단계 설계와 완료 기준 |
| [03 아키텍처](https://github.com/Juhye0k/short-form/wiki/03-architecture) | 구성도·현재/목표 흐름·데이터·API |
| [04 의사결정](https://github.com/Juhye0k/short-form/wiki/04-decisions) | FastAPI·PostgreSQL·Redis/Celery와 대안 |
| [05 개발](https://github.com/Juhye0k/short-form/wiki/05-development) | 실행·검사·AI 협업·리뷰·용어 |
| [06 운영](https://github.com/Juhye0k/short-form/wiki/06-operations) | 배포·비용·확장·장애 점검 |
| [07 관리](https://github.com/Juhye0k/short-form/wiki/07-governance) | 구현 현황·미결정 사항·문서 규칙 |

## 자주 찾는 질문

- Redis와 Celery는 무엇이 다른가? → [ADR-003](https://github.com/Juhye0k/short-form/wiki/04-decisions-adr-003-redis-celery)
- 지금 호출할 수 있는 API는? → [현재 API](https://github.com/Juhye0k/short-form/wiki/03-architecture-api-contract)
- 다음에 무엇을 구현하는가? → [2단계](https://github.com/Juhye0k/short-form/wiki/02-delivery-phase-02-video-jobs)
- 점수가 좋아졌는지 어떻게 아는가? → [AI 평가](https://github.com/Juhye0k/short-form/wiki/02-delivery-phase-04-ai-evaluation)
- ready는 정상인데 워커가 응답하지 않는다면? → [점검 절차](https://github.com/Juhye0k/short-form/wiki/06-operations-runbook)
- 어디까지 결정됐는가? → [미결정 목록](https://github.com/Juhye0k/short-form/wiki/07-governance-open-decisions)

## 문서 사용 원칙

구현 사실은 코드·검사 근거와 함께, 계획은 완료 조건과 함께 읽는다. 정하지 않은 공급자·일정·품질 목표는 임의로 확정하지 않는다. 문서를 추가할 때는 [작성 규칙](https://github.com/Juhye0k/short-form/wiki/07-governance-document-guide)을 따른다.

[저장소 README](https://github.com/Juhye0k/short-form/blob/0167efd63d57196b34a80f16ab64aa8ce9773ef8/README.md) · [작업 규칙](https://github.com/Juhye0k/short-form/blob/0167efd63d57196b34a80f16ab64aa8ce9773ef8/AGENTS.md) · [아키텍처 SVG](https://github.com/Juhye0k/short-form/blob/0167efd63d57196b34a80f16ab64aa8ce9773ef8/docs/architecture.svg)
