# PetEyes

폰을 IoT 기기(펫의 몸)에 꽂으면 화면에 펫의 두 눈이 뜬다. 전면 카메라로 사용자를 보고, **얼굴을 따라 쳐다보거나 손가락이 가리키는 곳을 본다.**

- 타깃: 1인 가구, 기기에 폰을 꽂아두고 하루 종일 켜두는 상황
- 플랫폼: iOS 26.5+ · SwiftUI · Xcode 26
- 상세 기술 해설: [기술조사 문서](https://claude.ai/code/artifact/f4658811-725c-49c7-b155-61565f08ffe3) · 튜닝 절차: [README](https://github.com/Parkjeong-eun/PetEyes#readme)

---

## 1. 현재 가능한 기능

시선 우선순위: **손가락 가리키기 > 얼굴 > 아이들(혼자 두리번)**

| 분류 | 사용자가 하면 | 눈이 하는 것 | 구현 위치 |
|---|---|---|---|
| 얼굴 추적 | 좌 / 우 / 위 / 아래로 움직임 | 그쪽을 따라 봄 | `GazeTracker` — 얼굴 박스 중심 → `gaze` |
| 얼굴 추적 | 가까이 다가감 | 두 눈이 안쪽으로 모임 (몰림) | 얼굴 박스 폭 → `closeness` → `EyesScreen.converge` |
| 얼굴 추적 | 멀어짐 | 모임이 풀림 | 위와 같음 |
| 얼굴 추적 | 여러 명이 있음 | 가장 가까운(큰) 얼굴만 봄 | `VisionDetector` — 박스 면적 최대 선택 |
| 손 인식 | 검지로 어딘가를 가리킴 | 얼굴보다 우선해서 **가리키는 방향**을 봄 | `PointingGesture` → `GazeTracker.pointReach` |
| 손 인식 | 손을 펴거나 주먹을 쥠 | 가리키기 해제, 얼굴로 복귀 | 8프레임 히스테리시스 |
| 손 인식 | 펫 쪽을 똑바로 가리킴 | 방향을 알 수 없어 무시 → 얼굴을 봄 | 검지 2D 길이 < 손바닥 × 0.5 → 거부 |
| 손 인식 | 여러 손이 가리킴 | 가장 큰(가까운) 손을 따름 | `palmLength` 최대 선택 |
| 자율 동작 | 시야에서 사라짐 (~0.4초) | 1~3초마다 정면 또는 랜덤 방향으로 두리번 | `EyesScreen.idleLoop` |
| 자율 동작 | (항상) | 2.5~6초마다 불규칙하게 깜빡임 | `EyesScreen.blinkLoop` |
| 연출 | (항상) | 흰자·홍채·반사광이 다른 비율로 움직여 입체감 / 옆을 보면 홍채가 납작해짐 | `EyeView` 레이어 패럴락스 |
| 연출 | (항상) | 떨림 없이 부드럽게 (EMA + 스프링) | `smoothing 0.35` + `interpolatingSpring` |
| 연출 | 화면(눈)을 똑바로 봄 | 카메라가 옆에 있어도 눈을 마주침 (거리 비례 시차 보정) | `GazeTracker.cameraOffset` + 얼굴 폭 거리 추정 |
| 시스템 | 홈으로 나감 / 돌아옴 | 카메라 정지 / 재개 | `scenePhase` |
| 시스템 | 오래 켜둠 | 화면 자동 꺼짐 없음, 상태바·홈 인디케이터 숨김 | `isIdleTimerDisabled`, `statusBarHidden` |
| 시스템 | 카메라 권한 거부 / 시뮬레이터 | 카메라 없이 아이들 모드만 동작 | `GazeTracker.start` 조기 리턴 |
| 개발 | 화면 3번 탭 | 디버그 HUD (mode / gaze / 검지 좌표 / closeness / 튜닝값) | `EyesScreen.debugHUD` |

### 아직 못 하는 것
소리 · 표정/감정 · 터치 · 눈 맞춤 인식(얼굴 *위치*만 앎) · 사람 구별 · 시간 맥락("오랜만이다") · 손짓 외 몸짓

---

## 2. 사용한 프레임워크

| 프레임워크 | 용도 | 핵심 API | 선택 이유 |
|---|---|---|---|
| **AVFoundation** | 전면 카메라 프레임 수신 | `AVCaptureSession` · `AVCaptureVideoDataOutput` · `activeVideoMin/MaxFrameDuration` | 640×480 · 20fps로 낮춰 발열 억제. 프레임을 원시 픽셀 버퍼로 받아 Vision에 바로 전달 |
| **Vision** | 얼굴 위치·크기 | `VNDetectFaceRectanglesRequest` · `VNSequenceRequestHandler` | 전 기종, 수 m 거리, 가벼움. 위치만 필요하므로 가장 싼 요청 |
| **Vision** | 손 관절 21개 | `VNDetectHumanHandPoseRequest` · `VNHumanHandPoseObservation` | 얼굴과 같은 프레임·같은 핸들러에서 한 번에 처리 |
| **SwiftUI** | 눈 렌더링·애니메이션·화면 | `Circle`/`Ellipse`/`LinearGradient` · `.offset`/`.scaleEffect`/`.clipShape` · `.interpolatingSpring` · `.task` · `scenePhase` | 이미지 없이 도형만으로 그려 해상도 독립. 층별 이동으로 입체감 |
| **Observation** | 트래커 → 뷰 상태 전달 | `@Observable` · `@State` | iOS 17+. 바뀐 프로퍼티를 읽는 뷰만 갱신 |
| **Swift Concurrency** | 카메라(백그라운드) ↔ UI(메인) 경계 | `@MainActor` · `nonisolated` · `@unchecked Sendable` · `Task { @MainActor in }` | 프로젝트가 기본 MainActor 격리라 카메라 클래스는 `nonisolated`로 명시 |
| **UIKit** (최소) | 화면 방향·화면 꺼짐 방지 | `UIWindowScene.effectiveGeometry` · `isIdleTimerDisabled` | Vision에 넘길 EXIF orientation 계산 |

### 검토 후 제외한 것

| 후보 | 제외 이유 |
|---|---|
| ARKit `ARFaceTrackingConfiguration` | 시선 벡터까지 주지만 TrueDepth/A12+ 필요, ~1 m 근거리 전용, 3D 재구성으로 발열 큼 |
| `AVCaptureMetadataOutput` (하드웨어 얼굴 검출) | 가장 싸지만 검출 거리·품질이 Vision보다 낮음. 발열이 문제되면 재검토 대상 |
| `VNDetectFaceLandmarksRequest` | 눈·입 76점. 지금은 불필요 — 눈 맞춤/표정 기능 때 교체 |
| Vision 신규 Swift API (`DetectFaceRectanglesRequest`, iOS 18+) | 델리게이트 안 동기 호출엔 구 API + `VNSequenceRequestHandler`가 자연스러움. 옮겨도 구조 동일 |

---

## 3. 추후 하고 싶은 기능

우선순위는 논의 필요. 각 항목의 "어디를 건드리나"는 지금 구조 기준.

| 기능 | 설명 | 어디를 건드리나 | 난이도 |
|---|---|---|---|
| **소리 방향 보기** (예정) | 부르거나 말하면 소리 나는 쪽으로 고개(시선)를 돌림 | 마이크 방향 추정 → 같은 `gaze` 좌표계로. `GazeTracker` 우선순위에 "소리" 추가. `EyeView`는 그대로 | 중 |
| 눈 맞춤 인식 | 사용자가 펫을 보고 있는지 감지 → 동공 살짝 확대, 깜빡임 변화 | `VNDetectFaceRectanglesRequest` → `VNDetectFaceLandmarksRequest` 교체. `EyeView.pupilSize` 활용 | 중 |
| 감정 표현 | 기쁨·졸림·놀람 등 눈 모양 변화 (눈꺼풀 높이, 동공 크기, 홍채 색) | `EyeView`에 `mood` 파라미터. 색·비율이 전부 상수라 파라미터화 쉬움 | 중 |
| 표정 읽기 | 사용자가 웃으면 반응 | 랜드마크로 입 모양 판정 → 감정 표현과 연결 | 중~상 |
| 터치 반응 | 탭하면 움찔, 길게 누르면 눈 감기 (쓰다듬기) | `EyesScreen` 제스처. 디버그 HUD 3탭과 순서만 정리 | 하 |
| 시간 맥락 | 오래 안 보이다 나타나면 "반가움", 오래 보고 있으면 "졸림" | `GazeTracker`에 마지막 본 시각 기록 | 하 |
| 손짓 확장 | 손 흔들기 → 눈 크게, 하트 → 감정 | `PointingGesture` 옆에 제스처 분류기 추가 (관절 데이터는 이미 옴) | 중 |
| 사람 구별 | 주인 vs 낯선 사람 | 얼굴 임베딩 필요. 프라이버시·저장 정책 먼저 결정 | 상 |
| 발열 모드 | 온도 올라가면 fps·해상도 자동 하향 | `ProcessInfo.thermalState` 감시 → `VisionDetector.fps` | 하 |
| 원격 설정 | 튜닝값(gain, bias 등)을 앱 안 설정 화면에서 조정 | HUD를 편집 가능한 패널로 확장, `UserDefaults` 저장 | 하 |

---

## 4. 아키텍처 한 장 요약

```
전면 카메라 (AVCaptureVideoDataOutput, 640×480, 20fps)
  → VisionDetector  [videoQueue]  얼굴 박스 + 손 포즈 → 가장 큰 얼굴 / 가리키는 손 → DetectionResult
  → GazeTracker     [MainActor]   가리키기 > 얼굴 순으로 목표점 → gaze(-1…1), closeness(0…1), EMA 스무딩
  → EyesScreen                    목표 있으면 tracker.gaze / 없으면 idleGaze · 몰림 · 깜빡임 · 스프링
  → EyeView ×2                    gaze만 받는 순수 뷰 — 흰자 / 홍채 / 동공 / 반사광 층별 패럴랙스
```

| 파일 | 역할 |
|---|---|
| `VisionDetector.swift` | 카메라 세션 + Vision 요청. 백그라운드 큐 |
| `PointingGesture.swift` | 손 관절 → "검지로 가리키기" 판정 (순수 함수) |
| `GazeTracker.swift` | 목표 선택, 좌표 변환, 히스테리시스, 튜닝값 |
| `EyeView.swift` | 눈 하나. 디자인 스펙(비율)과 패럴랙스 |
| `EyesScreen.swift` | 전체 화면, 아이들/깜빡임 루프, scenePhase, 디버그 HUD |
| `PetEyesApp.swift` | 진입점, 상태바 숨김, 화면 꺼짐 방지 |

좌표 규칙: `gaze`는 **화면 기준 오른쪽 +x, 위쪽 +y, 범위 -1…1**. Vision(원점 좌하단)에서 오고 SwiftUI(원점 좌상단)에 그릴 때 y만 뒤집는다.

---

## 5. 실기기 튜닝값 (요약)

시뮬레이터엔 카메라가 없다. 화면 3번 탭 → HUD를 보면서 맞춘다. 전체 절차는 README.

| 값 | 기본 | 이렇게 보이면 → 이렇게 |
|---|---|---|
| `invertX` | false | 오른쪽으로 갔는데 눈이 왼쪽 → true |
| `cameraOffset` | (-0.065, 0) m | 카메라 렌즈 ↔ 화면 중심 거리. 화면을 똑바로 보는데 눈이 옆을 봄 → 실측값으로. 반대로 꽂으면 부호 반전 |
| `faceWidthMeters` | 0.15 | 거리 추정 기준 얼굴 폭 |
| `bias` | (0, 0) | 거리와 무관하게 남는 쏠림 → 반대 부호로 |
| `gain` | 1.8 | 조금 움직여도 끝까지 감 ↓ / 덜 따라옴 ↑ |
| `smoothing` | 0.35 | 떨림 ↓ / 굼뜸 ↑ |
| `closenessRange` | 0.12…0.32 | HUD `width`: 평소 거리 ≈ 하한, 가장 가까움 ≈ 상한 |
| `convergeStrength` | 0.6 | 몰림 약함 ↑ |
| `pointReach` | 0.35 | 손 위치만 따라옴 ↑ / 끝으로 튐 ↓ |
| `PointingGesture.*Ratio` | 1.15 / 1.0 / 0.5 | 검지 인식 안 됨 ↓ / 편 손을 오인 ↓ / 비스듬한 가리킴 무시 ↓ |

---

## 6. 알려진 제약

- **방향 고정**: `LandscapeRight` 한 방향. 반대로 꽂으려면 Info 키를 `LandscapeLeft`로
- **가로 모드의 카메라 위치**: 화면 중심에서 ~6.5cm 떨어져 있어 사용자가 화면을 봐도 카메라엔 옆에 찍힘. `cameraOffset`으로 거리에 비례해 보정(얼굴 폭으로 거리 추정). 아주 가까우면 `gaze.x`가 ±1로 클램프될 수 있음
- **Vision orientation 매핑**은 Apple 샘플 기준, 실기기 검증 전 (첫 테스트에서 좌우/상하 확인)
- **조명**: 역광·어두운 방에서 검출률 하락 (Vision은 적외선 안 씀)
- **옆얼굴**: 얼굴 박스 검출은 정면~45°까지
- **발열**: 손 포즈 검출이 얼굴보다 무거움. 장시간 테스트 필요. `VisionDetector.fps` 15로 하향 가능
- **iPad**: iOS 26에서 `UIRequiresFullScreen` 폐기 → 방향 고정이 무시될 수 있음. 주 타깃은 iPhone
