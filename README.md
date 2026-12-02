# apps — 서비스 앱, 가명처리 파이프라인, Lambda 소스

온프렘 k3s에서 원본 DB를 가명처리하고 적정성 검토를 통과한 회차만 S3 반입 버킷으로 반출한다.
AWS에서 Macie 검사를 거친 데이터만 정제 버킷에 남고, 정책기획팀은 서비스 앱에서 등록된 분석 템플릿으로만 데이터 분석을 신청한다.
배포 매니페스트는 [gitops](https://github.com/KT-Coconut-Cloud/gitops) 저장소에서 관리한다.

```
[k3s pii-job ns]  Argo Workflows (WorkflowTemplate pii-pipeline)
  pseudonymize ── primary-db 읽기, Vault Transit HMAC 토큰화
   → review     ── 적정성 검토 (adequacy_review.json)
   → export-gate ── 통과: CSV + 검토 결과 반출 / 탈락: 검토 결과만 반출
        │  Tailscale → 중계 EC2 → S3 VPC 엔드포인트
        ▼
[AWS]  coconut-ingest ─ EventBridge ─▶ Step Functions
         pii-check → Macie 작업 → pii-classify ─┬▶ coconut-clean      (PASS)
                                                └▶ coconut-quarantine (FAIL, ERROR)

[k3s app ns]  서비스 앱 ─ Invoke ─▶ analysis-request ─▶ Athena
                                   analysis-finalize ◀─ EventBridge (쿼리 종료)
                                   └▶ coconut-clean/results/requests/<요청ID>/
```

## 구성

| 폴더 | 내용 | 이미지 / 배포 |
| --- | --- | --- |
| `result-app/` | 서비스 앱. 데이터 분석 신청과 결과 조회 (FastAPI) | `ghcr.io/kt-coconut-cloud/result-app` |
| `pii-pipeline/` | 가명처리, 적정성 검토, 반출, 실패 기록 | `ghcr.io/kt-coconut-cloud/pii-pipeline` |
| `rules/` | 가명처리 규칙 `pii-rules.yaml`, 스키마, 원본 조회 SQL, Vault 정책 | pii-pipeline 이미지에 포함 |
| `lambda/` | pii-check, pii-classify, analysis-request, analysis-finalize | zip 업로드 (AWS 콘솔) |
| `testdata/` | CI 유출 검사용 합성 데이터. 실제 데이터 저장 금지 | - |

세부 내용은 [`result-app/README.md`](result-app/README.md), [`lambda/README.md`](lambda/README.md)

## 1. 서비스 앱 (result-app)

| 팀 | 메뉴 |
| --- | --- |
| 정책기획팀 | 분석 신청, 신청 현황, 분석 결과, 분석 데이터 현황 |
| 정보보호팀 | 반출 기록, 검토 중단 및 탐지 현황, 분석 신청 기록 |

- 자유 SQL 없음. `app/catalog.py`에 등록된 템플릿만 신청 가능 (쿼리는 `lambda/catalog.py`, 두 파일 함께 수정)
- 집계값 5 미만은 Athena 쿼리 안에서 NULL 처리 (소규모 셀 억제)
- 조회 범위: 정제 버킷 `results/`, `reports/`. `data/`는 앱에서 접근하지 않음
- 환경변수 기본값이 `local`이라 S3, Lambda 없이 `sample-data/`로 실행됨

## 2. 가명처리 파이프라인 (pii-pipeline)

`python -m pipeline <command>` 하나의 이미지로 워크플로 단계를 모두 실행한다.

| 명령 | 단계 | 내용 |
| --- | --- | --- |
| `pseudonymize` | 가명처리 | `rules/mysql/*.sql`로 원본 조회, 규칙 적용 후 `/work/out`에 CSV 작성 |
| `review` | 적정성 검토 | 출력 CSV 검사 결과를 `adequacy_review.json`으로 작성. 탈락해도 종료 코드 0 |
| `export` | 반출 | 통과 시 CSV 업로드, `export_record.json`은 마지막에 업로드 (AWS 쪽 트리거) |
| `report-failure` | 실패 기록 | 가명처리나 검토에서 중단된 회차의 기록만 반입 버킷에 업로드 |
| `validate-rules` | CI | 규칙 파일을 JSON Schema로 검사 |
| `leakcheck` | CI | 합성 데이터에 규칙 적용 후 원본 값이 출력에 남았는지 검사 |

- 규칙 action: `tokenize`(Vault Transit HMAC, 키 `payment-id`, `household-id`), `drop`, `generalize`, `ratio_band`, `keep`
- Vault 인증은 Kubernetes Auth (role `pii-pipeline`). 키 값과 토큰은 저장소에 두지 않음
- 단계마다 `{"event":"pipeline_stage", "run_id", "stage", "status", "count"}` JSON 한 줄을 stdout에 출력 (Loki 수집용, 행 값 없음)
- 규칙은 이미지에 고정. 규칙이 바뀌면 이미지 태그도 바뀜

### 환경변수

| 단계 | Secret | 키 |
| --- | --- | --- |
| pseudonymize | `pii-pipeline-db` | `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME` |
| export, report-failure | `pii-pipeline-aws` | `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_DEFAULT_REGION`, `LANDING_BUCKET`, `S3_ENDPOINT_URL` |

DB 접속 정보와 Vault 권한은 pseudonymize 단계에만, AWS 키는 반출 단계에만 둔다.

## 3. CI (Jenkins)

폴더별 `Jenkinsfile`을 쓴다. 모든 브랜치에서 검사와 빌드를 하고, `main`에서만 push와 gitops 수정을 한다.

| 단계 | result-app | pii-pipeline | 실패 조건 |
| --- | --- | --- | --- |
| Secret scan | O | O | Gitleaks v8.28.0, 커밋 이력 전체에서 키, 토큰 탐지 |
| SAST | O | O | Semgrep `p/python`, `p/dockerfile` ERROR 등급 |
| Test | O | O | pytest (python:3.12-slim) |
| Validate rules | - | O | `pii-rules.yaml` 스키마 불일치 |
| Leak check | - | O | 합성 데이터 출력에 원본 값 잔존 |
| Build | O | O | 태그는 커밋 SHA 7자리 |
| Scan | O | O | Trivy HIGH, CRITICAL (`--ignore-unfixed`) |
| Push | main | main | GHCR |
| Update gitops | main | main | jenkins-bot이 `kustomization.yaml`의 `newTag` 수정 후 커밋 |

- Discord 알림: 실패는 모든 브랜치, 성공은 `main`만
- pii-pipeline 이미지는 빌드 컨텍스트가 저장소 루트 (`rules/` 포함): `docker build -f pii-pipeline/Dockerfile .`

## 작업 규칙

- `main` 직접 push 금지. PR과 승인 1명 필요
- `rules/`는 CODEOWNERS로 보안 담당 리뷰 지정
- 브랜치: `feat/<대상>-<내용>`, `fix/<대상>-<내용>`
- 커밋: `feat(result-app): 로그인 추가`

## 로컬 테스트

```bash
cd result-app && pip install -r requirements-dev.txt && pytest
cd pii-pipeline && pip install -r requirements-dev.txt && pytest
python -m pytest lambda        # 저장소 루트, boto3 "moto[s3]" pytest 필요
```
