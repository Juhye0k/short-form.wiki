# Shortform 프로젝트 위키

> 긴 영상에서 후보를 추천받고, 자막을 고쳐 짧은 영상으로 만드는 프로젝트입니다. 이 위키는 제품 사용법과 기술 선택의 이유, 실제로 확인한 검사·실패 기록을 함께 설명합니다.

## 처음이라면 이 순서로 읽으세요

1. [어떤 문제를 해결하나요?](https://github.com/Juhye0k/short-form/wiki/01-product-problem-definition) — 대상 사용자와 제품 가설을 이해합니다.
2. [사용자는 어떻게 영상을 만드나요?](https://github.com/Juhye0k/short-form/wiki/05-development-complete-flow) — 입력부터 편집·출력까지 따라갑니다.
3. [어디까지 구현·검증됐나요?](https://github.com/Juhye0k/short-form/wiki/07-governance-status) — 기능 동작과 실제 품질의 차이를 확인합니다.
4. [왜 이렇게 설계했나요?](https://github.com/Juhye0k/short-form/wiki/03-architecture-system-overview) — API·DB·워커의 역할과 기술 선택을 읽습니다.
5. [직접 실행하려면?](https://github.com/Juhye0k/short-form/wiki/05-development-onboarding) — 도구를 준비하고 로컬 환경을 시작합니다.

## 목적에 맞는 글 찾기

오른쪽 카테고리를 누르면 글 목록이 펼쳐집니다. 글 제목을 누르면 중간 목차를 거치지 않고 해당 글로 이동합니다. 용어가 낯설면 [용어집](https://github.com/Juhye0k/short-form/wiki/05-development-glossary)을 함께 보세요.

| 읽고 싶은 내용 | 시작할 글 |
|---|---|
| 제품 목표와 개발 순서 | [제품 범위](https://github.com/Juhye0k/short-form/wiki/01-product-scope-and-reference), [단계별 계획](https://github.com/Juhye0k/short-form/wiki/02-delivery-roadmap) |
| 영상 입력·편집·다운로드 | [로컬 파일 업로드](https://github.com/Juhye0k/short-form/wiki/05-development-local-video-upload), [전체 사용자 흐름](https://github.com/Juhye0k/short-form/wiki/05-development-complete-flow) |
| 음성 인식·자막·추천 | [전사·추천 설정](https://github.com/Juhye0k/short-form/wiki/05-development-groq-free-ai), [표시 자막](https://github.com/Juhye0k/short-form/wiki/05-development-subtitle-segmentation), [품질 평가](https://github.com/Juhye0k/short-form/wiki/05-development-transcript-quality-evaluation) |
| 시스템과 기술 선택 | [실행 흐름](https://github.com/Juhye0k/short-form/wiki/03-architecture-runtime-flows), [API](https://github.com/Juhye0k/short-form/wiki/03-architecture-api-contract), [설계 결정](https://github.com/Juhye0k/short-form/wiki/04-decisions) |
| AI와 개발·검증하기 | [하네스 시작](https://github.com/Juhye0k/short-form/wiki/05-development-harness), [검사 방법](https://github.com/Juhye0k/short-form/wiki/05-development-harness-verification), [실패 경로](https://github.com/Juhye0k/short-form/wiki/05-development-failure-path-testing) |
| 실패·개선의 실제 근거 | [문제 해결 기록](https://github.com/Juhye0k/short-form/wiki/05-development-harness-changes), [프롬프트와 작업 결과](https://github.com/Juhye0k/short-form/wiki/05-development-harness-records) |
| 운영 준비와 장애 대응 | [점검 절차](https://github.com/Juhye0k/short-form/wiki/06-operations-runbook), [배포·비용](https://github.com/Juhye0k/short-form/wiki/06-operations-deployment-and-cost) |
| 현재 상태와 남은 결정 | [최신 현황](https://github.com/Juhye0k/short-form/wiki/07-governance-status), [미결정 사항](https://github.com/Juhye0k/short-form/wiki/07-governance-open-decisions) |

## 현재 사용할 수 있는 범위

링크·로컬 파일 입력, 한국어 전사와 다중 후보 추천, 후보별 자막 편집·버전 저장, 세로 MP4·SRT 출력과 확인 후 YouTube 연결을 로컬 구현했습니다. Google 로그인과 계정별 자료 보호는 선택적으로 활성화합니다.

합성 영상과 제공자 대역으로 전체 흐름을 검사했습니다. 실제 인식·추천 품질, 최대 업로드 부하와 운영 배포는 별도 검증 대상입니다. 추천 AI와 SNS 업로드는 기본 비활성화이며, 실제 호출·전송에는 설정과 해당 자료에 대한 승인이 필요합니다.

[저장소 README](https://github.com/Juhye0k/short-form/blob/main/README.md) · [문서 작성 규칙](https://github.com/Juhye0k/short-form/wiki/07-governance-document-guide) · [작업 규칙](https://github.com/Juhye0k/short-form/blob/main/AGENTS.md)

## 새로 연결된 검증 기록

[실제 영상 흐름 검증](https://github.com/Juhye0k/short-form/wiki/05-development-harness-records-2026-11-18-real-video-flow) · [실행 환경 반영](https://github.com/Juhye0k/short-form/wiki/05-development-harness-records-2026-11-18-runtime-release) · [이전 검사 이력](https://github.com/Juhye0k/short-form/wiki/07-governance-verification-history)
