# 신입 개발자 시작 안내

처음 실행할 때는 PowerShell에서 의존성을 설치하고 개발용 Compose를 켭니다. 생존·준비 응답이 모두 200이면 API와 DB·Redis 연결이 준비된 상태입니다. 실제 워커가 영상을 처리하는지는 격리 통합 검사로 확인합니다.

## 준비 사항

Git, uv, Python 3.12, Docker Desktop Linux 엔진을 준비합니다. 호스트에서 기본 검사를 실행하려면 FFmpeg·FFprobe도 준비합니다. 설치된 패키지 버전은 uv.lock을 따릅니다. 먼저 작업 폴더에서 저장소를 복제한 뒤, 나머지 명령은 복제한 저장소 루트에서 실행합니다. Windows는 PowerShell 기준이며 워커는 Linux 컨테이너를 사용합니다.

```powershell
git clone https://github.com/Juhye0k/short-form.git harness
cd harness
uv sync --locked
uv run python scripts/verify.py
```

<a name="첫날-읽을-순서"></a>

### 함께 읽을 문서

1. [문제 정의](https://github.com/Juhye0k/short-form/wiki/01-product-problem-definition): 무엇을 해결하는가?
2. [현황](https://github.com/Juhye0k/short-form/wiki/07-governance-status): 현재 어디까지 구현했는가?
3. [시스템 구조](https://github.com/Juhye0k/short-form/wiki/03-architecture-system-overview): 어떤 프로세스가 무엇을 맡는가?
4. [실행 흐름](https://github.com/Juhye0k/short-form/blob/main/wiki/03-architecture/runtime-flows.md): 요청은 어디로 이동하는가?
5. 아래 실행 절차를 수행하고 [하네스](https://github.com/Juhye0k/short-form/blob/main/wiki/05-development/harness/workflow.md)를 읽습니다.

## 전체 구성 실행

```powershell
docker compose up --build -d
docker compose ps
curl.exe -i http://localhost:8000/health/live
curl.exe -i http://localhost:8000/health/ready
```

두 상태 API가 200을 반환하는지 확인합니다. 문서는 http://localhost:8000/docs 에서 볼 수 있습니다. 이것만으로 워커 동작이 검증되는 것은 아닙니다. [통합 검사](https://github.com/Juhye0k/short-form/wiki/05-development-harness-verification)를 추가로 확인합니다.

## API를 직접 수정하며 실행

전체 구성을 이미 켰다면 `docker compose stop api`로 8000 포트를 비웁니다. `.env`가 없을 때만 예시를 복사하고 기존 설정을 덮어쓰지 않습니다.

```powershell
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
docker compose up -d postgres redis
uv run uvicorn app.main:app --reload
```

호스트에서 실행하는 API는 localhost, Compose 내부 프로세스는 postgres·redis 서비스 이름을 사용합니다. Compose의 URL은 파일에서 직접 설정하므로 로컬 .env 변경이 컨테이너 설정까지 자동 반영되지는 않습니다.

## 종료와 문제 확인

```powershell
docker compose logs --tail=100 api worker
docker compose down
```

첫 명령은 API·영상 워커의 최근 로그를 보여 주고, 두 번째 명령은 로컬 서비스를 종료합니다. down은 이름 있는 데이터 볼륨을 유지합니다. `down -v`는 데이터를 지우므로 일상 종료 명령으로 사용하지 않습니다.

포트 충돌·Docker 엔진 중단·연결 실패는 [운영 점검](https://github.com/Juhye0k/short-form/wiki/06-operations-runbook)을 참고합니다. 초기 기본 암호는 로컬 개발용이며 이 설정을 인터넷에 노출하지 않습니다.

<details>
<summary>작성 시점과 상태 이력</summary>

> 상태: 현재 실행 절차 · 기준일: 2026-11-15 · 유지관리: 프로젝트 개발자

</details>
