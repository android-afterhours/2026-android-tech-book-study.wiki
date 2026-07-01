**태스크**는 사용자가 하나의 목표를 달성하기 위해 상호 작용하는 Activity의 집합이고, 
**백 스택**은 그 태스크 안에서 Activity의 탐색 기록을 LIFO로 관리하는 구조입니다. 
동작은 **런치 모드**(Manifest, 정적)와 **인텐트 플래그**(런타임, 동적)로 제어합니다.
 
## 런치 모드
 
| 모드 | 핵심 |
|---|---|
| **standard** | **기본값.** 인텐트가 올 때마다 **무조건 새 Activity 인스턴스 생성.** 같은 태스크에 동일 Activity가 여러 개 쌓일 수 있음. `onNewIntent()` 호출 안 됨. |
| **singleTop** | 해당 Activity 인스턴스가 **스택 맨 위에 있을 때만** 재사용, `onNewIntent()` 호출. 위에 없으면 새 Activity 생성됨. |
| **singleTask** | 태스크 내 그 Activity 인스턴스 **1개만** 유지. 존재하면 **그 위에 쌓인 Activity들을 전부 제거**하고 맨 앞으로 + `onNewIntent()`. 진입점 Activity에 적합. |
| **singleInstance** | singleTask + **자기만의 독립 태스크.** 그 태스크엔 다른 Activity가 절대 못 들어옴. |
 
## 인텐트 플래그
 
인텐트 플래그는 **런타임에 동적으로** 백 스택 동작을 제어합니다. `Intent.setFlags()` / `addFlags()`로 지정하며, 여러 플래그를 `or`로 조합할 수 있습니다. 런치 모드(Manifest, 정적)와 겹치는 효과를 내기도 하지만, 호출하는 쪽에서 상황에 따라 유연하게 바꿀 수 있다는 점이 다릅니다.
 
| 플래그 | 동작 | 대응 런치 모드 |
|---|---|---|
| **`FLAG_ACTIVITY_NEW_TASK`** | 대상 Activity를 **새 태스크에서 시작.** 이미 그 Activity를 담은 태스크가 있으면 새로 만들지 않고 그 태스크를 맨 앞으로. | singleTask와 유사 |
| **`FLAG_ACTIVITY_CLEAR_TOP`** | 백 스택에 대상 인스턴스가 **이미 있으면 그 위 Activity를 전부 제거**하고 기존 인스턴스를 재사용. 단독으로 쓰면 기존 인스턴스가 destroy 후 재생성될 수 있어 보통 `SINGLE_TOP`과 조합. | singleTask의 clear top 동작 |
| **`FLAG_ACTIVITY_SINGLE_TOP`** | 대상이 **스택 맨 위에 있으면** 새로 만들지 않고 `onNewIntent()`로 처리. 위에 없으면 새로 생성. | singleTop |
| **`FLAG_ACTIVITY_NO_HISTORY`** | 백 스택에 **쌓이지 않음.** 화면을 떠나는 순간 인스턴스가 사라져 뒤로가기로 돌아올 수 없음. 로그인/스플래시/OTP 화면 등에 유용. | (없음) |
| **`FLAG_ACTIVITY_CLEAR_TASK`** | (보통 `NEW_TASK`와 함께) 대상 태스크의 **기존 Activity를 전부 비우고** 대상을 루트로 새 시작. 로그아웃 후 로그인 화면 진입 등에 사용. | (없음) |
| **`FLAG_ACTIVITY_REORDER_TO_FRONT`** | 스택 중간에 있던 대상 인스턴스를 **제거·재생성 없이 맨 앞으로만** 끌어올림. 그 사이 Activity들의 순서는 유지. | (없음) |
 
## 예제
 
```kotlin
val intent = Intent(this, SecondActivity::class.java).apply {
    flags = Intent.FLAG_ACTIVITY_NEW_TASK or Intent.FLAG_ACTIVITY_CLEAR_TOP
}
startActivity(intent)
```
 
`NEW_TASK + CLEAR_TOP` 조합: 스택에 `SecondActivity`가 없으면 새 태스크에서 시작, 있으면 그 위를 전부 비우고 시작합니다.
 
## 실전 질문
 
**Q) singleTask와 singleInstance의 차이는 무엇이며, 각각 어떤 시나리오에서 사용해야 하나요?**
 
둘 다 시스템에 **인스턴스가 하나만** 존재한다는 점은 같습니다. 차이는 **태스크 공유 여부**입니다.
 
- **singleTask** — Activity는 단일 인스턴스지만, **같은 태스크에 다른 Activity가 그 위로 쌓일 수 있습니다.** 앱의 진입점/허브 역할 Activity(메인 화면 등)에 적합합니다. 이미 존재하면 그 위 Activity들이 정리되고 맨 앞으로 오면서 `onNewIntent()`가 호출됩니다.
- **singleInstance** — Activity가 **자기만의 독립된 태스크**에 격리되고, 그 태스크엔 다른 Activity가 절대 들어올 수 없습니다. 시스템 전체에서 단 하나로 동작하며 다른 화면과 명확히 분리돼야 하는 경우(예: 전화 수신 화면, 시스템 다이얼로그성 화면, 별도 진입점으로 공유돼야 하는 화면)에 씁니다.
요약하면, **다른 Activity와 함께 흐름을 이어가야 하면 singleTask**, **완전히 독립된 단독 화면이어야 하면 singleInstance**입니다.
 
## 참고자료
 
- [안드로이드 공식 문서 - tasks and back stack](https://developer.android.com/guide/components/activities/tasks-and-back-stack?hl=ko)