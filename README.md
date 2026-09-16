# MotionBase — SporTrack : Baseball

XR 야구 훈련 콘텐츠. 2026 AI·가상융합(XR) 서비스 개발자 경진대회 / 과제6(㈜뉴작) 출품작.

컨트롤러를 배트·글러브로 삼아 스윙과 수비 동작을 실제로 측정하고, **정확도·효율·일관성 3축**으로 채점한다.
세션이 끝나면 약점 분석과 추천 운동을 내고, 그 위에 생성형 AI 코칭 문장을 얹는다.

| | |
|---|---|
| 엔진 | Unreal Engine 5.8 (C++ + Blueprint) |
| XR | OpenXR 플러그인 + HTC VIVE Pro 2 (헤드셋 착용 기반) |
| 저장 | 로컬 SaveGame — 별도 백엔드·DB 없음 |
| AI | Anthropic Messages API 직접 호출 (키는 `Config/Secrets.ini`) |
| 모드 | 타격 · 수비(포구/송구/백업) · AI 코칭 — 그 외 4종은 LiDAR 장비 확인 후 |

> 기획의 최종 목표는 헤드셋을 쓰지 않는 비착용형(Non-HMD) 구동이다. 현재 빌드는 개발 PC의
> VIVE Pro 2 기준으로 동작한다.

---

## 실행 방법

**필요**: Windows · Unreal Engine 5.8 · Visual Studio (C++ 워크로드)

1. `MotionBase.uproject` 우클릭 → **Generate Visual Studio project files**
2. 생성된 솔루션에서 `Development Editor | Win64` 빌드
3. 에디터에서 **VR Preview** 실행 — 시작 화면(모드 선택)부터 시작한다

엔진을 못 찾으면 `.uproject` 우클릭 → *Switch Unreal Engine version* 으로 각자 엔진을 지정한다.
헤드셋 없이도 키보드만으로 타격·수비를 채점까지 돌릴 수 있다.

자세한 환경 설정(SteamVR·해상도·AI 키)은 [SETUP.md](SETUP.md) 참조.

### 흐름

```
시작 화면(모드 선택)
   ├─ 타격   → 난이도(초보/아마추어/프로) → 타석(우타/좌타) → 타격 훈련
   ├─ 수비   → 세부 종목(포구/송구/백업) → 해당 훈련
   └─ AI 코칭 → 저장된 기록 기반 약점·추천 운동 리뷰 (읽기 전용)
```

### 조작

- **VR**: 컨트롤러로 카드를 겨눠 잠시 유지하면 선택. 컨트롤러를 위로 들면 나가기.
  세션이 끝나면 결과 보드에서 *다시 하기 / 메뉴로* 를 고른다.
- **키보드(개발·PC 확인용)**: `↑`/`↓` 이동 · `Enter` 확정 · `M` 시작 화면 복귀 · `R` 세션 재시작.
  타격은 `Space` 스윙, 수비는 종목별 키가 따로 있다 (각 폰의 `SetupPlayerInputComponent` 참조).

---

## 구조

계산 로직을 UE 액터·렌더에서 떼어내, **헤드셋 없이 단위 테스트 가능한 순수 함수**로 유지한다.
계산 버그와 연출 버그를 분리해서 잡기 위한 구조다.

```
[Actor]  ABat / APitchingZone     입력 수집·연출·충돌
   │ 원시 궤적 (FSwingSample[])
[계산]   USwingAnalyzer           속도 미분·컨택 감지·피크      ← UE 비의존
   │ FSwingMetrics
[점수]   UScoringService          3축 가중합 · 종합 100점       ← UE 비의존
   │ FScoreResult
[결과]   UModeManager → SaveGame(로컬 기록) / UAIFeedbackService(코칭 문장)
```

| 경로 | 역할 |
|------|------|
| `Source/MotionBase/Data/` | 계층 간 계약 구조체·열거형 |
| `Source/MotionBase/Analysis/` | 궤적 분석·가상 타구·약점 판별 |
| `Source/MotionBase/Scoring/` | 3축 채점과 종합 점수 (`FScoringConfig` 캘리브레이션 상수) |
| `Source/MotionBase/Input/` | 입력 추상화 (Mock / Vive) |
| `Source/MotionBase/Actors/` | `ABat`, `APitchingZone` |
| `Source/MotionBase/Core/` | 게임 모드·모드 매니저·시작 화면 |
| `Source/MotionBase/Core/Defense/` | 수비 3종목 — `CatchBall` · `Throw` · `Backup` |
| `Source/MotionBase/Save/` | 로컬 세션 기록·기준선 |
| `Source/MotionBase/AI/` | AI 코칭 서비스·추천 운동 카탈로그·코칭 리뷰 화면 |
| `Source/MotionBase/UI/` | Canvas HUD + VR 3D 패널·결과 보드 (UMG 에셋 불필요) |
| `Source/MotionBase/Testing/` | PC/VR 테스트 폰 · Vive 진단 · 자동화 테스트 |

---

## 현재 상태

**플레이 가능**

- **타격** — 투구(직구/변화구) → 타이밍 판정 → 3축 채점. 난이도 동적 조정, 볼카운트, 좌타/우타,
  가상 타구 결과(홈런/안타/파울)까지.
- **수비 3종** — 포구(땅볼/뜬공/라인드라이브), 송구(파워 게이지), 백업(상황을 보고 올바른 위치로 이동).
  백업은 협동 플레이를 지원한다.
- **AI 코칭** — 저장된 기록에서 약점 추세를 뽑아 추천 운동과 코칭 문장을 보여주는 리뷰 화면.

**공통 기능**

- 로컬 저장 — 세션 기록, 모드별 최고/평균/추세
- 종합 점수 100점 — 공격 50 + 수비 50, 종목별 최근 5회 중 최고점 기준
- 생성형 AI 코칭 — 세션 코칭과 백업 플레이 해설. 키가 없으면 AI 문장만 생략되고 나머지는 그대로 동작한다.

**남은 작업**

- **LiDAR 기반 모드**(반응속도·베이스 러닝·신체 인식·기능성 피트니스) — 장비·SDK 확인 후 실장
- 점수 기준 상수는 **실측 캘리브레이션 전의 예시값**이다. 보정 전까지 `bUncalibrated` 가 전파된다.

진행 상황과 다음 작업은 [ROADMAP.md](ROADMAP.md) 참조.

---

## 문서

| 파일 | 내용 |
|------|------|
| [SETUP.md](SETUP.md) | 개발 환경·VR·AI 키 설정 |
| [ROADMAP.md](ROADMAP.md) | Phase별 진행 상황·남은 작업 |
| [CLAUDE.md](CLAUDE.md) | 아키텍처 원칙·개발 규칙 |
| [DEMO_2MIN.md](DEMO_2MIN.md) | 시연 순서 |
| [history/CLAUDE_1.md](history/CLAUDE_1.md) | 정본 브리프 — 기술 결정·측정 방식·점수 체계의 근거 |
