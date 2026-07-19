# 런타임 권한

> 사용자가 필요할 때만 권한을 부여하도록 허용하여, 명시적으로 요청하여 사용자 개인 정보 보호를 강화

## 권한 요청 플로우

### 1. 권한 선언 및 확인

앱은 `AndroidManifest.xml`에 해당 권한 선언, 런타임 시에는 사용자가 해당 권한이 필요한 기능과 상호 작용할 때만 권한을 요청해야한다. 
사용자에게 요청하기 전에 `ContextCompat.checkSelfPermission()`을 사용하여 권한이 이미 부여되었는지 확인해야한다. 

### 2. 권한 요청하기

권한 요청에 권장되는 방법은 권한 처리를 단순화 하는 ActivityResultLauncher API 사용

### 3. 권한 요청 근거 제공하기 

`shouldShowRequestPermissionRationale()`을 사용하여 권한을 요청하기 전에 해당 기능을 사용하기 위해 권한이 필요한 근거(rationale)를 표시할 것을 권장한다. 
true인 경우 UI는 해당 권한이 필요한 이유를 설명해야 한다. (이는 사용자 경험을 개선하고 권한 획득 가능성을 높힌다.)

### 4. 권한 거부 처리하기

사용자가 권한을 여러 번 거부하면 안드로이드는 이를 영구 거부로 처리하여 앱이 다시 요청할 수 없게 된다. 
앱은 사용자에게 기능 제한에 대해 알리고 필요한 경우 시스템 설정으로 안내해야 한다.

### 위치 권한 처리하기
위치 권한은 포그라운드(foreground) 및 백그라운드(background) 접근으로 분류된다. 
포그라운드 위치 접근에는 `ACCESS_FINE_LOCATION` 또는 `ACCESS_COARSE_LOCATION`이 필요하며, 백그라운드 접근에는 추가적으로 `ACCESS_BACKGROUND_LOCATION` 권한이 필요하다.

## 실전 질문

Q) 안드로이드의 런타임 권한 시스템은 사용자 개인 정보를 어떻게 보호하며, 민감한 권한을 요청하기 전에 앱은 어떤 시나리오를 고려해야 하나요?

안드로이드의 런타임 권한 시스템은 사용자 개인 정보를 어떻게 보호

- 설치 시 일괄 승인하던 걸, 필요한 순간에 개별 요청하도록 바꾼 게 핵심, 사용자가 맥락을 보고 판단하고, 언제든 설정에서 취소할 수 있다.

민감한 권한을 요청하기 전에 앱은 어떤 시나리오를 고려해야 하나요

- 대안 있는가 → 맥락 맞는가 → 설명했는가 → 거부 대비했는가 → 최소인가"를 점검하고 설계해야 한다.

## 안드로이드 권한별 허용 방식 (Android 8.0+, 전화 권한/신체 권한/다른 앱 위에 그리기 권한/알림 권한) 

| 권한 | 상수 | 유형 | Android 8.0-12L (API 26-32) | Android 13+ (API 33+) |
|---|---|---|---|---|
| 신체(센서) | `BODY_SENSORS` | 위험(dangerous) | 런타임 요청 | 런타임 요청 (백그라운드는 `BODY_SENSORS_BACKGROUND` 별도) |
| 전화 | `CALL_PHONE`, `READ_PHONE_STATE` 등 | 위험(dangerous) | 런타임 요청 | 런타임 요청 |
| 다른 앱 위에 그리기 | `SYSTEM_ALERT_WINDOW` | 특수(special access) | 설정 화면에서 수동 허용 (런타임 팝업 아님) | 설정 화면에서 수동 허용 |
| 알림 | `POST_NOTIFICATIONS` | 위험(dangerous) | 권한 없음 · 알림 기본 허용 | 런타임 요청 (13에서 신설) |

### 메모
- **신체·전화**: 정석 런타임 권한. 런타임 제도(API 23)부터라 8.0에선 이미 런타임 요청 대상. `ContextCompat.checkSelfPermission()`로 확인, `ActivityResultContracts.RequestPermission`로 요청.
- **다른 앱 위에 그리기**: 표준 런타임 권한이 아닌 "특수 앱 접근". 팝업이 아니라 `Settings.ACTION_MANAGE_OVERLAY_PERMISSION`으로 설정 화면 유도, `Settings.canDrawOverlays()`로 확인.
- **알림**: Android 13(API 33)에서 신설. 그 이전엔 권한 자체가 없고 알림이 기본 허용(설정에서 끄기만 가능). `targetSdk < 33`이면 전환 규칙 별도.