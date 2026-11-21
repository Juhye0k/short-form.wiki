# Shortform 개발자 안내

Shortform은 긴 영상에서 공유할 만한 장면을 추천하고, 제작자가 자막을 수정한 뒤 세로 영상으로 내려받을 수 있게 합니다. 프로젝트가 처음이라면 10초 추출로 실행 환경을 확인하고, 관심 있는 흐름을 따라가세요.

## 처음 읽기

- [어떤 편집 부담을 줄이나요?](https://github.com/Juhye0k/short-form/wiki/01-product-problem-definition)에서 제품 가설과 평가할 지표를 확인합니다.
- [입력부터 자막 편집과 다운로드까지](https://github.com/Juhye0k/short-form/wiki/05-development-complete-flow)에서 사용자가 선택하고 확인하는 지점을 따라갑니다.
- [구현 현황과 실제 검증](https://github.com/Juhye0k/short-form/wiki/07-governance-status)에서 대역 검사와 실제 영상·게시 결과를 확인합니다.

## 직접 실행

[개발 환경을 시작](https://github.com/Juhye0k/short-form/wiki/05-development-onboarding)한 뒤 `http://localhost:8000/extract`에 링크나 파일과 시작 시각을 입력합니다. 성공한 작업은 10초 MP4를 내려받을 수 있습니다. 후보를 찾으려면 [전사·추천 설정](https://github.com/Juhye0k/short-form/wiki/05-development-groq-free-ai)을 확인한 뒤 제작실을 시작합니다.

## 설계 이해

[작업 번호 하나가 거치는 과정](https://github.com/Juhye0k/short-form/wiki/03-architecture-system-overview#10초-추출-요청은-어디를-거치나)을 따라가면 API·PostgreSQL·Redis·워커의 역할을 구분할 수 있습니다. 직접 요청을 보내려면 [API 응답과 오류](https://github.com/Juhye0k/short-form/wiki/03-architecture-api-contract)를 참고합니다.

## 문제 해결

- [준비 상태가 503일 때](https://github.com/Juhye0k/short-form/wiki/06-operations-runbook)는 DB·Redis와 워커 상태를 차례로 확인합니다.
- [영상은 재생되는데 자막이 두 번 보일 때](https://github.com/Juhye0k/short-form/wiki/05-development-harness-records-2026-11-18-final-output-e2e)는 MP4 화면과 SRT를 따로 검사한 사례를 확인합니다.
- [기본·통합 검사 실행](https://github.com/Juhye0k/short-form/wiki/05-development-harness-verification)에서 변경한 부분에 맞는 검사를 선택합니다.
