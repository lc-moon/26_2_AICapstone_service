# 인천 에어맵 — CCTV로 읽은 초미세먼지 지도

인천 도로 CCTV 20대의 사진으로 AI가 추정한 초미세먼지(PM2.5)를 **인천 지도 위에 구름처럼** 보여 주는 웹 서비스입니다.
아무 곳이나 누르면 그곳의 추정 농도와, 그 값이 어디서 나왔는지(가까운 CCTV 사진·측정소 실측)를 나란히 보여 줍니다. 20분마다 갱신됩니다.

**[서비스 열기](https://incheon-air.duckdns.org)** · [원리 페이지](https://incheon-air.duckdns.org/web/about.html) · [수집·AI 모델 저장소](https://github.com/lc-moon/26_2_AICapstone)

> 🏆 **2026 인하공업전문대학 캡스톤디자인 경진대회 최우수상**

![인천 지도 위에 CCTV 사진으로 추정한 초미세먼지를 구름처럼 그린 첫 화면](docs/img/map.jpg)
<sub>2026-11-30 17:00 회차. CCTV 20대의 실제 추정값입니다.</sub>

## 기능

**누른 곳의 값과 그 근거** — 추정 농도, 가까운 측정소 실측과의 비교, 그 값을 낸 CCTV 사진을 한 번에 보여 줍니다. 근거가 된 측정소와 CCTV 자리는 지도에 핀으로 찍힙니다.

![송도 부근을 누른 화면. 추정 15, 가까운 측정소 실측 10, 1.3km 떨어진 CCTV 사진](docs/img/panel.jpg)

**모델이 본 사진** — 사진에 마우스를 올리면 크게 보여 주고, 모델이 보는 위쪽 60%와 촬영 시각을 짚어 줍니다. 아래 40%(도로·차)는 번호판 때문에 서버에서 가려서 보냅니다.

![CCTV 사진을 크게 본 화면. 위 60%는 모델이 보는 곳, 아래 40%는 모자이크](docs/img/photo_zoom.jpg)

| 기능 | 설명 |
|---|---|
| **직접 해보기** | 버튼을 누르면 그 CCTV가 **지금** 찍은 사진으로 바로 추정합니다(약 15초) |
| **밤 지도** | 해가 지면 사진으로 추정하지 않고, 측정소 실측으로 같은 지도를 그립니다. 비·고습도로 쓸 수 있는 CCTV가 10대 미만일 때도 같습니다. 화면에 이유를 알립니다 |
| **원리 페이지** | 무엇을 어떻게 만들었고 얼마나 맞는지, 그림으로 설명합니다 |
| **장소 검색** | 장소 이름이나 지번으로 이동(카카오 로컬 검색, 자동완성) |
| **그 밖에** | 2D/3D 건물, 내 위치, 해가 지면 다크 모드, 휴대폰 화면, 전시용 주소(`?expo=1`: 밤에도 그날 마지막 CCTV 회차) |

![원리 페이지 첫 화면. 처음 보는 13일 평균 오차 2.91, 평균만 말할 때보다 45% 감소](docs/img/about.jpg)

## 구성

```mermaid
flowchart LR
  subgraph VM["GCP e2-micro 서버 (1GB, 수집기와 같이 씀)"]
    EST["추정기<br/>(수집·모델 저장소)"] -->|POST /api/ingest/estimates| API["API<br/>FastAPI"]
    API <--> DB[("PostgreSQL")]
    CADDY["Caddy<br/>HTTPS"] --> API
    CADDY --> STATIC["web/ 정적 파일<br/>가린 CCTV 사진 /cam/"]
  end
  AK["에어코리아<br/>측정소 실측"] -->|매시 50분| API
  KAKAO["카카오 로컬"] <-->|검색 중계| API
  USER["브라우저<br/>MapLibre GL JS"] --> CADDY
```

- 추정기가 회차마다 카메라별 값을 보내면, API가 그 회차의 **1km 격자 456칸**을 IDW로 다시 계산해 저장합니다. 한 회차 값이 몇 번에 나눠 와도 올 때마다 다시 계산합니다
- 다른 시각의 값으로 빈칸을 메우지 않습니다. 지도와 패널은 자료 시각을 함께 보여 줍니다
- 원본 CCTV 사진은 서버 밖으로 나가지 않습니다. 화면에는 추정기가 아래 40%를 모자이크한 사진만 씁니다

**기술**: Python · FastAPI · PostgreSQL 16 · psycopg 3 · Caddy · MapLibre GL JS 4.7 · OpenFreeMap · 빌드 없는 ES modules · Pretendard · pytest · node:test

## API

| 주소 | 용도 |
|---|---|
| `GET /api/grid` | 격자 456칸과 경계 (처음 한 번) |
| `GET /api/frames/latest` | 최신 지도 값. 출처(`cctv`/`station`), 지도 상태(`reason`: 정상·밤·비·습도·카메라 부족), 값이 있는 카메라 |
| `GET /api/point?lon=&lat=` | 누른 곳: 추정값, 가까운 측정소 실측, 가까운 CCTV 사진과 좌표. 건너뛴 곳과 이유 |
| `POST /api/infer?camera_id=` | 직접 해보기. 정기 추정 중이면 409 |
| `GET /api/search?q=` | 장소 검색 (카카오 중계, 결과를 저장하지 않음) |
| `GET /api/health` | 마지막 회차, 40분 넘게 값이 안 오면 `stale` |
| `POST /api/ingest/estimates` | 추정기 → API (토큰 인증) |

응답 예시는 [`shared/mock/`](shared/mock/), 필드와 계산 규칙은 [AGENTS.md](AGENTS.md)에 있습니다.

## 로컬에서 실행

```bash
# 화면만 (예시 응답으로)
python -m http.server 8766 --bind 127.0.0.1
# → http://localhost:8766/web/?mode=mock&sample=1

# API까지 (PostgreSQL과 .env의 DATABASE_URL 필요)
cd server && pip install -r requirements.txt && python init_db.py
uvicorn app:app --reload --port 8000
# → http://localhost:8766/web/?api=http://localhost:8000
```

자세한 설치·환경변수·테스트는 [server/README.md](server/README.md), 화면 쪽 시나리오와 구조는 [web/README.md](web/README.md).

## 폴더

```
server/   백엔드 — API, DB 초기화, 에어코리아 매시 수집, 테스트
web/      화면 — 지도, 근거 패널, 직접 해보기, 원리 페이지(about.html)
shared/   공통 자료 — 격자·경계·카메라·측정소, DB 스키마, API 응답 예시
docs/img/ README 그림
```

## 팀

| 이름 | 역할 |
|---|---|
| 임채문 | 팀장 · AI 모델·추정기, 공통 자료와 API 약속, 배포·운영, 화면 리디자인 |
| 김승진 | 백엔드 · 추정값 수신·격자 계산, 에어코리아 수집, 밤 지도, 직접 해보기·검색 API |
| 박금혁 | 프론트엔드 · 지도 화면, 근거 패널, 직접 해보기, 원리 페이지 화면, 검색 |

작업 방식(브랜치·PR)은 [CONTRIBUTING.md](CONTRIBUTING.md), 사람과 AI 도구가 지킬 규칙은 [AGENTS.md](AGENTS.md).

## 출처

- 지도: © OpenStreetMap contributors, OpenMapTiles, OpenFreeMap
- 실측: 한국환경공단 에어코리아 (인증을 받지 않은 실시간 자료)
- 행정경계: 통계청 SGIS ([vuski/admdongkor](https://github.com/vuski/admdongkor), CC BY 4.0)
- CCTV: 인천교통정보센터 · 장소 검색: 카카오
- 지도의 추정값과 격자는 에어코리아 값이 아니라 이 프로젝트가 계산한 값입니다
