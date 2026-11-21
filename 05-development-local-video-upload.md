# 로컬 영상 파일 업로드 — UPLOAD-001

파일 전송이 끝나면 서버가 실제 영상 형식과 길이를 검사합니다. 최대 500MiB·20분 조건을 통과해 사용 가능 상태가 된 원본만 추출·전사·추천에 재사용합니다. 화면을 다시 열면 기존 전송의 상태를 조회합니다.

## 전송과 검증이 나뉘는 과정

전송률이 100%에 도달한 뒤에도 작업 상태를 확인하세요. 아래 흐름에서 원본을 다음 작업에 쓸 수 있는 지점은 ready입니다.

```mermaid
sequenceDiagram
    actor U as 사용자
    participant B as 브라우저
    participant A as API
    participant D as PostgreSQL
    participant W as 영상 워커
    U->>B: 파일 선택·업로드
    B->>A: POST 크기 선언
    A->>D: 원본 ID·업로드 생성
    A-->>B: 전송 URL·조회 URL
    B->>A: PUT 파일 바이트
    Note over A: 수신 볼륨에 저장·실제 크기·해시 계산
    A->>D: queued 기록·발행 조정
    A-->>B: 202 접수
    Note over W: Redis의 ID 수신 후 상태 선점
    W->>W: 형식·길이·해시 검사
    alt 검사 통과
        W->>D: 관리 원본 저장 후 ready
    else 검사 실패
        W->>D: failed·오류 코드
    end
    B->>A: GET 상태 조회
    A-->>B: ready 또는 failed
```

*그림 1. 파일 수신이 끝나면 워커가 검사합니다. 사용 가능한 원본의 ID는 검사 성공 후 전달할 수 있습니다.*

전송률 100%는 영상 검증 완료가 아닙니다. ready가 된 원본만 추출·분석에 사용합니다. 새로고침은 조회만 하며 연결 중단 시 자동으로 파일을 다시 보내지 않습니다.

## 사용자 흐름

10초 추출 화면과 전사·추천 화면에서 파일을 선택하고 ‘선택한 파일 업로드’를 누릅니다. 실제 전송률과 워커 검증 상태를 표시하며, 원본 검증 완료 후에만 추출·분석을 실행합니다. 새로고침은 URL에 저장한 업로드 번호를 조회할 뿐 파일을 다시 보내지 않습니다. 연결이 끊기면 먼저 상태를 조회합니다. 재개 업로드·자동 재전송은 지원하지 않습니다.

한 파일은 최대 **500MiB·20분**입니다. MP4/MOV·WebM/Matroska 계열의 실제 헤더·영상 트랙·유한한 길이를 FFprobe로 확인하며 확장자나 MIME만으로 통과시키지 않습니다. 원본 전체 디코딩은 업로드 검사의 범위가 아니며, 추출 결과는 기존 길이·트랙·디코딩·원본 보존 검사를 유지합니다. 무음 영상은 추출에서 허용하고 음성이 필요한 분석은 기존 규칙을 따릅니다.

업로드·검증은 외부 AI를 호출하지 않습니다. 검증된 원본을 이후 분석에 사용하면 기존 제공자·비용·데이터 전송 설정이 적용됩니다.

## API와 상태

| 요청 | 동작 |
|---|---|
| POST `/assets/uploads` | `{size_bytes}`로 업로드 생성. 201과 asset_id·upload_url·status_url |
| PUT `/assets/{id}/content` | 파일 바이트 직접 전송. 202 접수 후 비동기 검증 |
| GET `/assets/{id}/upload` | created·receiving·queued·validating·ready·failed, 크기·오류 코드 |
| POST `/jobs/video-extractions` | url 또는 ready인 asset_id 중 하나와 start_seconds로 10초 추출 |
| POST `/analyses` | 기존 asset_id 계약으로 업로드 원본을 전사·추천에 재사용 |

초기 크기는 0 초과·500MiB 이하 정수입니다. Content-Length가 있으면 선언 크기와 일치해야 하며 없어도 실제 바이트를 제한합니다. PUT MIME은 application/octet-stream 또는 video/mp4·video/webm·video/quicktime입니다. 전송 시간은 최대 10분입니다. 크기 불일치는 400/413, MIME 오류는 415, 중복 수신은 409다. worker 발행 실패는 조회 가능한 failed/DISPATCH_FAILED로 남깁니다. 자동 재시도는 없습니다.

일반 JSON 요청의 64KiB 제한은 유지하고 정확한 파일 PUT 경로만 스트리밍합니다. 사용자 파일명·로컬 경로는 저장하지 않습니다. UUID 하위 고정 파일명, 수신 크기·서버 SHA-256·상태만 기록합니다. Redis에는 원본 ID·작업 ID만 전달하고 영상 바이트는 넣지 않습니다.

## 저장·권한·삭제

`UPLOAD_DATA_DIR` 기본값은 `.artifacts/uploads`다. API는 수신 저장소에만 쓰고 기존 원본 볼륨은 읽기 전용으로 유지합니다. Compose는 별도의 upload_data/test_upload 볼륨을 API·영상 worker·cleanup에 연결합니다. Docker 이미지에서 appuser가 해당 수신 경로에 쓸 수 있게 준비합니다.

worker는 수신 파일 크기·해시·형식·20분 제한을 확인한 뒤 관리 원본 폴더에 별도 복사하고 해시를 재검사해 ready로 확정합니다. 기존 파일을 덮어쓰지 않습니다. 기존 video 큐·조기 ACK·자동 재시도 없음 계약을 사용하며 중복 메시지는 다시 검증하지 않습니다.

인증 모드에서 소유권·세션·CSRF와 7일 기한을 유지합니다. 타인의 업로드 조회·전송·재사용을 차단합니다. 사용 중 자료의 삭제는 보류하고 원본 삭제·탈퇴·만료 시 수신 폴더와 receipt도 정리합니다. 만료·탈퇴한 created/queued 업로드는 실행하지 않고 종결합니다. 강제 중단된 receiving/validating과 사용 기록은 실제 프로세스 종료 확인 후 수동 처리합니다. 기존 무인증 개발 자료는 legacy 정책을 유지합니다.

## 검사와 한계

단위 검사: 크기·해시 불일치·20분 초과 시 원본 미공개와 보존. 실제 DB 검사: 64KiB 초과 스트리밍·청크 크기 제한·중복·타인 접근. 실제 Chromium·Celery·FFmpeg: 파일 선택→전송→검증→새로고침 무재전송→10초 추출→저장 원본 전사 재사용.

입력은 생성한 합성 영상이며 실제 AI·SNS를 호출하지 않습니다. 사용자별 총 저장량·일별 한도, 최대 크기 실제 부하, 재개 업로드·객체 저장소는 후속 범위입니다. 검사 결과와 제한은 [작업 기록](https://github.com/Juhye0k/short-form/blob/main/wiki/05-development/harness/records/2026-11-17-local-video-upload.md)을 따릅니다.

<details>
<summary>작성 시점과 상태 이력</summary>

> 상태: 로컬 구현·합성 입력 검증 완료 · 기준일: 2026-11-17

</details>
