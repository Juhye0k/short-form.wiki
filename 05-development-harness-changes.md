# 하네스 개선 기록

> 게시 원본: [코드 커밋 94f2474](https://github.com/Juhye0k/short-form/commit/94f2474a5b971296e0890fe8ecc5d594750fee64) · `feat/integrate-transcript-quality` · 2026-11-17. [해당 커밋 CI](https://github.com/Juhye0k/short-form/actions/runs/44034513345)의 checks·integration이 통과했습니다. 본문의 미게시·로컬 상태는 각 기록 작성 당시 이력이며 이 페이지는 해당 커밋의 게시본입니다. 실제 계정 검증·운영 배포와 구분합니다.

> 상태: 수동 기록 기준 · 기준일: 2026-11-15 · 유지관리: 프로젝트 개발자

[위키 홈](https://github.com/Juhye0k/short-form/wiki/Home) · [하네스 목차](https://github.com/Juhye0k/short-form/wiki/05-development-harness)

같은 실패를 다시 잡을 수 있도록 검사·지침·실행 환경을 개선한 경우 기록한다. 단순 파일명 수정마다 문서를 만들지는 않는다. 제품 실행 JSON이나 원본 대화를 이곳에 복사하지 않는다.

- [기록 양식](https://github.com/Juhye0k/short-form/wiki/05-development-harness-changes-template)
- [RECO-EVAL-001: 선택 피드백과 종료 조건 기반 개선 루프](https://github.com/Juhye0k/short-form/wiki/05-development-harness-changes-recommendation-improvement-loop)
- [TR-001: 전사 검수 자동 분류와 판정 저장](https://github.com/Juhye0k/short-form/wiki/05-development-harness-changes-transcript-review-v1)
- [TR-001 후속: 실제 전사 응답 복구와 SNS 선점 경쟁 수정](https://github.com/Juhye0k/short-form/wiki/05-development-harness-changes-transcription-response-recovery)
- [전사 평가·단어 정렬 통합과 실제 샘플 품질](https://github.com/Juhye0k/short-form/wiki/05-development-harness-changes-transcript-quality-integration)
- [자막·SNS 변경 통합과 검사 환경 복구](https://github.com/Juhye0k/short-form/wiki/05-development-harness-changes-integration-subtitles-sns)
- [VIDEO-001: 시간 초과 후 자식 프로세스가 남는 문제](https://github.com/Juhye0k/short-form/wiki/05-development-harness-changes-video-001-process-timeout)
- [VIDEO-005: Groq 무료 모드와 통합 이미지 검사](https://github.com/Juhye0k/short-form/wiki/05-development-harness-changes-video-005-groq-free)
- [VIDEO-005-SUBTITLES: 긴 전사 구간의 표시 자막 분리](https://github.com/Juhye0k/short-form/wiki/05-development-harness-changes-video-005-subtitles)
- [SNS-006: 확인된 출력만 한 번 업로드하기](https://github.com/Juhye0k/short-form/wiki/05-development-harness-changes-sns-006-upload)

새 기록은 작업 ID를 파일명에 포함하고 이 목차에 추가한다. 목적·실패 재현·원인·수정·관측 결과·남은 제한을 구분한다. 현황 문서에는 요약과 링크만 남긴다. 커밋·모델·비용 등 확인할 수 없는 값은 미확인으로 적는다.
