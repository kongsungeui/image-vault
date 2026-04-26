# ImageVault MVP Specification

개인용 이미지 수집/아카이브 웹 애플리케이션.

ImageVault는 개인적으로 수집한 이미지를 저장하고, 분류하고, 메모하고, 이후 AI 자동 태깅/검색/분석 기능까지 확장하기 위한 로컬 웹 애플리케이션이다.

## 1. Product Goal

ImageVault의 목적은 개인 Pinterest, 이미지 아카이브, AI Vision DB 역할을 하는 로컬 앱을 만드는 것이다.

주요 사용 사례:

- 최근 재미있는 밈 수집
- 1980~1990년대 한국/일본 광고 이미지 수집
- 1970~1980년대 미국 컴퓨터/전자제품 광고 이미지 수집
- 1940~1950년대 미국 잡지 광고 이미지 수집
- 개인 이미지 레퍼런스, 디자인 레퍼런스, 시대별 광고/밈 아카이브 구축

## 2. Operating Assumptions

- 개인용 앱이다.
- 집에 있는 Ubuntu 서버에 Docker Compose로 배포한다.
- 외부 공개는 하지 않는다.
- 별도 도메인은 필요 없다.
- LAN 또는 Tailscale 내부망에서 접속한다.
- 복잡한 사용자/권한 관리는 MVP에서 제외한다.
- 접근 통제를 위해 단일 관리자 로그인은 필요하다.
- MVP 기본 관리자 계정은 `admin` / `Kk16040&` 이다.
- 운영 환경에서는 원본 이미지 파일을 로컬 디스크에 영구 저장하지 않는다.
- 운영 환경에서는 원본 이미지를 Google Drive 앱 전용 폴더에 저장한다.
- 개발 환경에서는 Google Drive 대신 local storage adapter를 사용한다.
- PostgreSQL에는 storage file id와 이미지 메타데이터만 저장한다.
- 이미지는 Backend proxy 방식으로 제공한다.
- AI 자동 태깅, OCR, 유사 이미지 검색을 나중에 붙일 수 있도록 DB 구조를 미리 열어둔다.

## 3. Tech Stack

### Frontend

- Next.js
- TypeScript
- Tailwind CSS
- 이미지 그리드 UI
- 이미지 상세 뷰어

### Backend

- FastAPI
- Python
- Google Drive API 연동
- PostgreSQL 연동

### Database

- PostgreSQL
- 추후 `pgvector` 사용 가능

### Storage

- 운영: Google Drive
- 개발: local storage adapter
- 운영에서는 `ImageVault/originals/` 폴더에 원본 이미지 저장
- 개발에서는 `backend/.dev-storage/originals/`에 원본 이미지 저장
- 운영 MVP에서는 별도 썸네일 파일을 저장하지 않고 Google Drive `thumbnailLink`를 활용한다.
- 개발 MVP에서는 원본 파일 proxy를 썸네일 대체로 사용한다.

## 4. Core Features

### 4.1 Image Upload

사용자는 웹 UI에서 이미지를 업로드할 수 있다.

처리 흐름:

1. 사용자가 이미지 파일을 선택한다.
2. Frontend가 `multipart/form-data`로 Backend에 업로드한다.
3. Backend가 이미지 파일을 수신한다.
4. Backend가 이미지 크기와 기본 메타데이터를 읽는다.
5. Backend가 현재 storage backend에 원본 이미지를 업로드한다.
6. Backend가 storage file id를 저장한다.
7. Backend가 이미지 메타데이터를 PostgreSQL에 저장한다.
8. 업로드 완료 후 이미지 목록에 표시한다.

저장할 기본 정보:

- 원본 파일명
- 제목
- MIME type
- 파일 크기
- 이미지 width / height
- storage backend
- storage file id
- 컬렉션
- 태그
- 메모
- 출처 URL
- 생성일
- 수정일

### 4.2 Image List

이미지를 카드/그리드 형태로 보여준다.

기본 표시 항목:

- 썸네일 또는 원본 proxy 이미지
- 제목 또는 파일명
- 컬렉션
- 태그
- 간단 메모
- 업로드 날짜

필터:

- 컬렉션별 필터
- 태그별 필터
- 검색어
- 업로드 날짜
- AI 태그는 추후 추가

정렬:

- 최신순
- 오래된순
- 파일명순
- 랜덤 보기

### 4.3 Image Detail Viewer

이미지를 클릭하면 모달 상세 뷰어를 연다.

이미지 표시 방향:

- 가능한 한 원본 크기 또는 큰 프리뷰로 표시한다.
- viewport를 넘는 이미지는 화면 안에서 비율을 유지하며 축소한다.
- 메타데이터/편집 패널보다 이미지 확인 경험을 우선한다.

상세 화면 표시 항목:

- 원본 이미지
- 파일명
- 제목
- 컬렉션
- 태그
- 메모
- 출처 URL
- storage file id
- 업로드 날짜
- AI 분석 결과 영역

상세 화면 작업:

- 메모 수정
- 제목 수정
- 태그 추가/삭제
- 컬렉션 변경
- 출처 URL 수정
- 이미지 삭제
- 원본 Google Drive 링크 열기

### 4.4 Collections

이미지는 하나의 컬렉션에 속할 수 있다.

추천 초기 컬렉션:

- `meme`
- `retro`

추후 세분화 예시:

- `retro_korea_japan_80s_90s`
- `retro_us_computer_70s_80s`
- `vintage_us_ads_40s_50s`

### 4.5 Tags

이미지는 여러 태그를 가질 수 있다. 태그는 자유롭게 생성 가능해야 한다.

예시 태그:

- `funny`
- `cursed`
- `reaction`
- `korean_ad`
- `japanese_ad`
- `american_ad`
- `computer`
- `magazine`
- `typography`
- `apple`
- `ibm`
- `sony`
- `samsung`
- `1980s`
- `1990s`
- `1950s`
- `retro`
- `vaporwave`
- `nostalgia`

### 4.6 Memo

각 이미지에는 개인 메모를 저장할 수 있다.

메모 예시:

- 왜 저장했는지
- 어떤 부분이 재미있는지
- 디자인적으로 참고할 점
- 시대적 맥락
- 나중에 블로그/Obsidian 노트로 확장할 아이디어

### 4.7 Source URL

가능하면 이미지의 출처 URL을 저장한다.

MVP 필드:

- `source_url`

추후 확장 필드:

- `source_title`
- `source_site`

## 5. Data Model

### `images`

| Column | Type | Notes |
| --- | --- | --- |
| `id` | `uuid` | Primary key |
| `storage_backend` | `text` | `local` or `google_drive` |
| `storage_file_id` | `text` | Backend-specific file id |
| `thumbnail_url` | `text` | Nullable, backend-specific thumbnail URL |
| `filename` | `text` | Original filename |
| `title` | `text` | Nullable |
| `mime_type` | `text` | Image MIME type |
| `size_bytes` | `bigint` | File size |
| `width` | `int` | Image width |
| `height` | `int` | Image height |
| `collection_id` | `uuid` | Nullable FK to `collections.id` |
| `memo` | `text` | Nullable |
| `source_url` | `text` | Nullable |
| `deleted_at` | `timestamp with time zone` | Nullable, soft delete |
| `created_at` | `timestamp with time zone` | Created time |
| `updated_at` | `timestamp with time zone` | Updated time |

### `collections`

| Column | Type | Notes |
| --- | --- | --- |
| `id` | `uuid` | Primary key |
| `name` | `text` | Unique |
| `description` | `text` | Nullable |
| `created_at` | `timestamp with time zone` | Created time |

### `tags`

| Column | Type | Notes |
| --- | --- | --- |
| `id` | `uuid` | Primary key |
| `name` | `text` | Unique |
| `created_at` | `timestamp with time zone` | Created time |

### `image_tags`

| Column | Type | Notes |
| --- | --- | --- |
| `image_id` | `uuid` | FK to `images.id` |
| `tag_id` | `uuid` | FK to `tags.id` |

Primary key:

- `image_id`
- `tag_id`

### `ai_annotations`

| Column | Type | Notes |
| --- | --- | --- |
| `id` | `uuid` | Primary key |
| `image_id` | `uuid` | FK to `images.id` |
| `caption` | `text` | AI-generated description |
| `style_tags` | `jsonb` | AI-generated style tags |
| `detected_objects` | `jsonb` | Detected objects |
| `ocr_text` | `text` | Extracted text |
| `model_name` | `text` | AI model used |
| `created_at` | `timestamp with time zone` | Created time |

추후 `pgvector` 사용 시 `ai_annotations` 또는 별도 `image_embeddings` 테이블에 embedding 컬럼을 추가한다.

## 6. API Design

### Authentication

MVP에서는 복잡한 사용자 계정/권한 관리는 구현하지 않는다. 대신 앱에 들어오는 접근을 통제하기 위해 단일 관리자 로그인을 둔다.

기본 관리자 계정:

- username: `admin`
- password: `Kk16040&`

권장 구현:

- `POST /auth/login`에서 username/password를 검증한다.
- 로그인 성공 시 HTTP-only signed cookie를 발급한다.
- Frontend route와 Backend API는 로그인 세션이 없으면 접근을 막는다.
- 로그인하지 않은 사용자는 login 화면으로 이동시킨다.
- `GET /auth/me`로 현재 로그인 상태를 확인한다.
- `POST /auth/logout`으로 세션을 종료한다.
- MVP에서는 사용자 등록, 권한 분리, 비밀번호 변경 UI는 제외한다.
- 실제 구현 시 username/password는 코드에 직접 박지 않고 환경변수로 주입한다.
- `SESSION_SECRET`은 긴 랜덤 문자열로 설정한다.
- 쿠키 만료 기간은 MVP 기준 30일로 시작한다.

### Images

#### `POST /images`

이미지 업로드.

Request:

- `multipart/form-data`
- `file`
- `collection_id` optional
- `tags` optional, comma-separated text
- `memo` optional
- `source_url` optional

Response:

```json
{
  "id": "uuid",
  "storage_backend": "google_drive",
  "storage_file_id": "google_drive_file_id",
  "filename": "example.jpg"
}
```

#### `GET /images`

이미지 목록 조회.

Query params:

- `collection_id`
- `tag`
- `search`
- `sort`
- `limit`
- `offset`

#### `GET /images/{id}`

이미지 상세 조회.

#### `PATCH /images/{id}`

이미지 메타데이터 수정.

수정 가능 항목:

- `title`
- `collection_id`
- `memo`
- `source_url`
- `tags`

#### `DELETE /images/{id}`

이미지 삭제.

MVP에서는 soft delete를 기본으로 한다.

- DB record는 삭제하지 않고 `deleted_at`을 기록한다.
- storage backend의 원본 파일 삭제는 옵션으로 남긴다.

### Image File Proxy

#### `GET /images/{id}/file`

현재 storage backend의 원본 이미지를 Backend가 proxy해서 반환한다.

#### `GET /images/{id}/thumbnail`

썸네일 이미지를 반환한다.

운영 MVP에서는 Google Drive `thumbnailLink`를 활용한다. Frontend는 Google Drive URL을 직접 사용하지 않고 `GET /images/{id}/thumbnail`을 호출한다. Backend는 저장된 `thumbnail_url`로 redirect 또는 proxy하고, 실패하면 Drive metadata를 다시 조회해서 thumbnail URL을 갱신한다. 개발 local storage에서는 원본 파일 proxy를 썸네일 대체로 사용한다.

### Collections

#### `GET /collections`

컬렉션 목록 조회.

#### `POST /collections`

컬렉션 생성.

#### `PATCH /collections/{id}`

컬렉션 수정.

#### `DELETE /collections/{id}`

컬렉션 삭제.

MVP에서는 컬렉션에 속한 이미지가 있는 경우 삭제를 허용하지 않는다. 컬렉션을 삭제하려면 먼저 해당 이미지들을 다른 컬렉션으로 옮기거나 컬렉션을 비워야 한다.

### Tags

#### `GET /tags`

태그 목록 조회.

#### `POST /tags`

태그 생성.

## 7. Storage

Backend는 storage adapter 인터페이스를 통해 파일 저장소를 다룬다. API와 DB는 storage provider에 직접 의존하지 않는다.

Storage backends:

- `local`: 개발용. Google Drive 인증 없이 로컬 디렉터리에 저장한다.
- `google_drive`: 운영용. Google Drive 앱 전용 폴더에 저장한다.

공통 동작:

- `upload(file)`은 원본 파일을 저장하고 `storage_file_id`, `thumbnail_url`을 반환한다.
- `open(storage_file_id)`는 원본 파일 stream을 반환한다.
- `get_thumbnail(storage_file_id)`는 썸네일 redirect 또는 stream을 반환한다.
- `delete(storage_file_id)`는 MVP에서는 기본 호출하지 않는다.

### 7.1 Local Development Storage

개발 환경에서는 Google Drive 대신 local storage adapter를 사용한다.

로컬 구조:

```text
backend/.dev-storage/
  originals/
```

정책:

- `STORAGE_BACKEND=local`이면 업로드 파일을 `backend/.dev-storage/originals/`에 저장한다.
- DB의 `storage_backend`에는 `local`을 저장한다.
- DB의 `storage_file_id`에는 local adapter가 생성한 파일 id를 저장한다.
- 개발 local storage는 디버깅 편의를 위한 예외이며, 운영에서는 사용하지 않는다.
- `backend/.dev-storage/`는 git에 커밋하지 않는다.

### 7.2 Google Drive Storage

Google Drive에 ImageVault 전용 폴더를 만든다.

MVP 구조:

```text
ImageVault/
  originals/
```

추후 구조:

```text
ImageVault/
  originals/
  thumbnails/
```

DB에 저장하는 핵심 값:

- `storage_backend`
- `storage_file_id`
- `thumbnail_url`
- `filename`
- `mime_type`
- `size_bytes`

이미지 표시 방식:

- Backend가 현재 storage backend에서 파일을 가져와 proxy한다.
- Frontend는 Backend API URL을 이미지 `src`로 사용한다.

예시:

- `GET /images/{id}/file`
- `GET /images/{id}/thumbnail`

## 8. MVP Scope

1차 구현 목표:

- Next.js + FastAPI + PostgreSQL 기본 구조
- 이미지 업로드
- local 개발 storage와 Google Drive 운영 storage
- DB 메타데이터 저장
- 이미지 그리드 목록
- 이미지 상세 뷰어
- 컬렉션 지정
- 태그 추가/삭제
- 메모 저장
- 출처 URL 저장
- Docker Compose 배포

MVP에서 제외:

- AI 자동 태깅
- OCR
- 유사 이미지 검색
- 고급 사용자/권한 관리
- 외부 공개
- 모바일 최적화

## 9. Future AI Features

### Auto Caption

이미지를 AI 모델에 보내 설명을 생성한다.

예시:

- 1980년대 일본 전자제품 광고 스타일
- 고대비 타이포그래피가 강조된 레트로 잡지 광고
- 인터넷 밈 반응 이미지

### Auto Tagging

AI가 이미지에서 태그를 추천한다.

예시:

- `retro`
- `1980s`
- `computer`
- `japanese_ad`
- `typography`
- `meme`
- `reaction_image`

### OCR

광고 이미지나 밈에 포함된 텍스트를 추출한다.

### Similar Image Search

이미지 임베딩을 생성하고 `pgvector`에 저장한다.

사용 사례:

- 비슷한 디자인 찾기
- 비슷한 밈 찾기
- 같은 시대 광고 스타일 찾기
- 내 취향 클러스터링

## 10. Deployment

Ubuntu 서버에서 Docker Compose로 실행한다.

서비스:

- `frontend`
- `backend`
- `postgres`

예상 포트:

- `frontend`: `8002`
- `backend`: `4002`
- `postgres`: `5432`

접속 방식:

- LAN 내부 IP
- Tailscale MagicDNS

외부 공개는 하지 않는다.

## 11. Implementation Plan

### Phase 1: Backend Foundation

- FastAPI 프로젝트 스캐폴딩
- 단일 관리자 로그인/signed cookie 구현
- PostgreSQL 연결
- SQLAlchemy 2.x 기반 모델 구성
- Alembic migration 구성
- DB schema 생성
- 초기 컬렉션 seed: `meme`, `retro`
- storage adapter 인터페이스 구현
- local storage adapter 구현
- Google Drive API 인증 설정
- Google Drive storage adapter 구현
- Google Drive `ImageVault/originals` 폴더 확인 또는 생성
- 이미지 업로드 API 구현
- 이미지 목록 API 구현
- 이미지 파일 proxy API 구현

### Phase 2: Frontend MVP

- Next.js 프로젝트 스캐폴딩
- Tailwind CSS 설정
- 로그인 화면 구현
- 로그인 session 확인 및 route guard 구현
- 이미지 업로드 UI
- 이미지 그리드 UI
- 이미지 상세 뷰어
- 메모/태그/컬렉션/source URL 편집 UI
- Backend API client 구성

### Phase 3: Search, Filters, Delete, Deployment

- 검색/필터/정렬 구현
- soft delete 구현
- Dockerfile 구성
- Docker Compose 구성
- 환경변수 문서화
- Ubuntu 서버 배포 확인

### Phase 4: AI Extension

- AI caption pipeline 설계
- AI tag recommendation 설계
- OCR 설계
- `pgvector` 기반 유사 이미지 검색 설계

## 12. Implementation Review Before Coding

구현 전에 다음 결정을 먼저 확정하는 것이 좋다.

### 12.1 Google Drive Authentication

개인 서버에서 안정적으로 돌릴 목적이면 OAuth user consent flow보다 service account 또는 장기 refresh token 기반 인증이 운영하기 편하다.

검토할 선택지:

- Google Drive 개인 계정 폴더를 쓰고 OAuth refresh token을 서버 환경변수로 보관한다.
- Google Cloud service account를 만들고, Drive 폴더를 service account 이메일에 공유한다.

권장:

- 개인용 서버라면 service account + 공유 폴더 방식이 단순하다.
- 단, 일반 Google Drive 개인 계정의 파일 소유권/공유 설정을 확인해야 한다.

### 12.2 Backend DB Layer

선택지:

- SQLAlchemy 2.x + Alembic
- SQLModel + Alembic

권장:

- FastAPI와 타입 모델을 깔끔하게 맞추려면 SQLModel이 편하다.
- 마이그레이션과 관계형 모델 제어를 더 명확히 가져가려면 SQLAlchemy 2.x가 좋다.
- MVP 이후 확장성을 고려하면 SQLAlchemy 2.x + Pydantic schema 분리가 더 견고하다.

### 12.3 File Proxy Strategy

MVP에서는 Backend가 현재 storage backend에서 원본 파일을 가져와 streaming response로 반환한다.

주의사항:

- 목록 그리드에서 원본 이미지를 그대로 많이 불러오면 느려질 수 있다.
- MVP 이후 썸네일 생성과 캐싱이 필요할 가능성이 높다.
- 운영에서는 Google Drive API quota와 응답 지연을 고려해야 한다.

권장:

- API는 `/thumbnail`을 유지하고 Google Drive `thumbnailLink` 기반으로 구현한다.
- 업로드 후 Drive file metadata에서 `thumbnailLink`를 가져와 DB의 `thumbnail_url`에 저장한다.
- Frontend는 Google Drive URL을 직접 쓰지 않고 Backend `/thumbnail` API를 사용한다.
- 저장된 thumbnail URL이 실패하면 Drive metadata를 다시 조회해서 갱신한다.
- 개발 local storage에서는 `/thumbnail`이 원본 파일 proxy를 반환해도 된다.

### 12.4 Tag Input Contract

업로드와 수정 API에서 태그를 어떤 형태로 받을지 정해야 한다.

권장:

- Frontend는 comma-separated text로 태그를 보낸다.
- Backend는 없는 태그를 자동 생성한다.

예시:

```text
tags=retro, typography, 1980s
```

### 12.5 Delete Policy

MVP 기본은 soft delete다.

권장:

- `DELETE /images/{id}`는 `deleted_at`만 기록한다.
- storage backend의 원본 파일은 지우지 않는다.
- 나중에 `delete_file=true` 같은 명시 옵션을 별도로 추가한다.

### 12.6 Local Persistence

운영 환경에서는 원본 이미지를 로컬 디스크에 영구 저장하지 않는다.

허용:

- 업로드 처리 중 임시 파일
- 이미지 width/height 추출을 위한 메모리 또는 임시 파일 처리
- 개발 환경의 `STORAGE_BACKEND=local` 모드

주의:

- 운영 Docker container 안에 원본 이미지 볼륨을 두지 않는다.
- 개발 local storage 디렉터리인 `backend/.dev-storage/`는 git에 커밋하지 않는다.
- PostgreSQL volume만 영구 유지한다.

## 13. Initial Environment Variables

Backend:

```text
DATABASE_URL=postgresql+psycopg://imagevault:imagevault@postgres:5432/imagevault
PORT=4002
STORAGE_BACKEND=local
LOCAL_STORAGE_ROOT=backend/.dev-storage
GOOGLE_DRIVE_FOLDER_NAME=ImageVault
GOOGLE_DRIVE_ORIGINALS_FOLDER_NAME=originals
GOOGLE_SERVICE_ACCOUNT_JSON=/run/secrets/google-service-account.json
BACKEND_CORS_ORIGINS=http://localhost:8002
ADMIN_USERNAME=admin
ADMIN_PASSWORD=Kk16040&
SESSION_SECRET=change-me
```

Frontend:

```text
PORT=8002
NEXT_PUBLIC_API_BASE_URL=http://localhost:4002
```

주의:

- Docker Compose YAML에 `ADMIN_PASSWORD`를 직접 적는 경우 `Kk16040&`는 문자열로 quote 처리한다.
- 개발 환경은 `STORAGE_BACKEND=local`을 사용한다.
- 운영 환경은 `STORAGE_BACKEND=google_drive`를 사용한다.

PostgreSQL:

```text
POSTGRES_DB=imagevault
POSTGRES_USER=imagevault
POSTGRES_PASSWORD=imagevault
```

## 14. Proposed Repository Layout

```text
image-vault/
  spec.md
  .gitignore
  docker-compose.yml
  backend/
    app/
      main.py
      api/
      core/
      db/
      models/
      schemas/
      services/
    alembic/
    pyproject.toml
    Dockerfile
  frontend/
    app/
    components/
    lib/
    public/
    package.json
    Dockerfile
  README.md
```

## 15. Open Questions

- [x] Google Drive 인증은 service account 공유 폴더 방식으로 갈 것인가, OAuth refresh token 방식으로 갈 것인가?
  - 결정: service account + 공유 폴더 방식 사용
- [x] Backend DB layer는 SQLAlchemy 2.x로 갈 것인가, SQLModel로 갈 것인가?
  - 결정: SQLAlchemy 2.x + Alembic + Pydantic schemas 사용
- [x] 상세 뷰어는 별도 route 페이지로 시작할 것인가, grid 위 modal로 시작할 것인가?
  - 결정: grid 위 modal 상세 뷰어 사용
  - 이미지 표시: 원본 크기 또는 가능한 큰 프리뷰 우선
- [x] 컬렉션 삭제 시 이미지의 `collection_id`를 `null`로 만들 것인가, 삭제를 막을 것인가?
  - 결정: 이미지가 연결된 컬렉션 삭제는 허용하지 않음
- [x] 업로드 시 태그는 comma-separated string으로 받을 것인가, JSON 배열로 받을 것인가?
  - 결정: comma-separated text 사용
- [x] MVP에서 `/thumbnail`은 `/file` alias로 구현할 것인가, Google Drive thumbnail URL을 활용할 것인가?
  - 결정: Google Drive `thumbnailLink` 기반으로 Backend `/thumbnail` API 구현
- [x] 단일 관리자 세션은 서버 메모리 방식으로 시작할 것인가, signed cookie 방식으로 시작할 것인가?
  - 결정: HTTP-only signed cookie 방식 사용
  - 쿠키 만료 기간: MVP 기준 30일

## 16. Recommended MVP Decisions

구현 복잡도를 줄이면서 나중에 확장하기 좋은 선택은 다음과 같다.

- Google Drive 인증: service account + 공유 폴더
- Backend DB layer: SQLAlchemy 2.x + Alembic + Pydantic schemas
- Storage adapter: 개발은 `local`, 운영은 `google_drive`
- 상세 뷰어: grid 위 modal 방식, 원본 크기 또는 가능한 큰 프리뷰 우선
- 태그 입력: comma-separated text, 없는 태그는 Backend에서 자동 생성
- 삭제: soft delete only
- 썸네일: Google Drive `thumbnailLink` 기반, Frontend는 Backend `/thumbnail` API 사용
- 접근 통제: 단일 관리자 로그인 + HTTP-only signed cookie
- 서비스 포트: Backend API `4002`, Frontend web `8002`
