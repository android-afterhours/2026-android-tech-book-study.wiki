# Q) 16. 태스크(tasks)와 백 스택(back stack)이란 무엇인가요?

**태스크**는 사용자가 하나의 목표를 달성하기 위해 상호 작용하는 Activity의 집합이고, **백 스택**은 그 태스크 안에서 Activity의 탐색 기록을 LIFO로 관리하는 구조다. 동작은 **런치 모드**(Manifest, 정적)와 **인텐트 플래그**(런타임, 동적)로 제어한다.

## 알아둘 점

- 태스크는 **앱 경계를 넘을 수 있다.** Intent와 런치 모드 구성에 따라 하나의 태스크가 여러 앱의 Activity를 포함할 수 있다. (예: 앱에서 링크 클릭 → 같은 태스크 안에서 브라우저 열림)
- 그래서 면접에서 갈리는 핵심은 기본 동작이 아니라, **런치 모드와 플래그가 백 스택을 어떻게 바꾸는가**이다.

## 런치 모드

| 모드 | 핵심 |
|---|---|
| **singleTop** | 인스턴스가 **스택 맨 위에 있을 때만** 재사용, `onNewIntent()` 호출. 위에 없으면 새로 생성됨. |
| **singleTask** | 태스크 내 인스턴스 **1개만** 유지. 존재하면 맨 앞으로 + `onNewIntent()`. 진입점 Activity에 적합. |
| **singleInstance** | singleTask + **자기만의 독립 태스크.** 그 태스크엔 다른 Activity가 절대 못 들어옴. |

**singleTask vs singleInstance** (자주 나오는 질문):
- 둘 다 인스턴스는 1개.
- 차이는 **태스크 공유 여부.** singleTask는 같은 태스크에 다른 Activity가 쌓일 수 있지만, singleInstance는 단독 태스크에 격리된다.

## 인텐트 플래그

- **`FLAG_ACTIVITY_NEW_TASK`** — 새 태스크에서 시작 / 이미 있으면 맨 앞으로.
- **`FLAG_ACTIVITY_CLEAR_TOP`** — 백 스택에 이미 있으면, **그 위 Activity 전부 제거** 후 기존 인스턴스가 처리.
- **`FLAG_ACTIVITY_SINGLE_TOP`** — 맨 위에 있으면 새 인스턴스 안 만듦 (보통 다른 플래그와 조합).
- **`FLAG_ACTIVITY_NO_HISTORY`** — 백 스택에 안 쌓임 → 떠나면 사라짐.

## 예제

```kotlin
val intent = Intent(this, SecondActivity::class.java).apply {
    flags = Intent.FLAG_ACTIVITY_NEW_TASK or Intent.FLAG_ACTIVITY_CLEAR_TOP
}
startActivity(intent)
```

`NEW_TASK + CLEAR_TOP` 조합: 스택에 `SecondActivity`가 없으면 새 태스크에서 시작, 있으면 그 위를 전부 비우고 시작.

## 실전 질문

**Q) singleTask와 singleInstance의 차이는 무엇이며, 각각 어떤 시나리오에서 사용해야 하나요?**

둘 다 시스템에 **인스턴스가 하나만** 존재한다는 점은 같다. 차이는 **태스크 공유 여부**다.

- **singleTask** — Activity는 단일 인스턴스지만, **같은 태스크에 다른 Activity가 그 위로 쌓일 수 있다.** 앱의 진입점/허브 역할 Activity(메인 화면 등)에 적합하다. 이미 존재하면 그 위 Activity들이 정리되고 맨 앞으로 오면서 `onNewIntent()`가 호출된다.
- **singleInstance** — Activity가 **자기만의 독립된 태스크**에 격리되고, 그 태스크엔 다른 Activity가 절대 들어올 수 없다. 시스템 전체에서 단 하나로 동작하며 다른 화면과 명확히 분리돼야 하는 경우(예: 전화 수신 화면, 시스템 다이얼로그성 화면, 별도 진입점으로 공유돼야 하는 화면)에 쓴다.

요약하면, **다른 Activity와 함께 흐름을 이어가야 하면 singleTask**, **완전히 독립된 단독 화면이어야 하면 singleInstance**다.

**Q) Activity 런치 모드에는 각각 어떤 타입이 존재하며, 태스크 및 백 스택 동작에 어떤 영향을 미치나요?**

| 모드 | 백 스택 동작 |
|---|---|
| **standard** | 시작될 때마다 **항상 새 인스턴스**를 만들어 현재 태스크에 push. 같은 Activity가 스택에 여러 번 쌓일 수 있다. |
| **singleTop** | 대상이 **스택 맨 위에 있으면** 재사용(`onNewIntent()`), 아니면 새로 생성. 맨 위 중복 생성을 막아 같은 화면 연타 시 스택이 불어나는 걸 방지. |
| **singleTask** | 태스크 내 **인스턴스 1개만** 유지. 존재하면 그 **위의 Activity를 모두 제거**하고 맨 앞으로 + `onNewIntent()`. |
| **singleInstance** | singleTask와 같되, **자기 전용 태스크에 단독**으로 존재. 해당 태스크엔 다른 Activity가 추가되지 않는다. |

핵심 포인트: standard·singleTop은 **현재 태스크 안에서 인스턴스 개수**를 다루는 모드이고, singleTask·singleInstance는 **태스크 자체의 구성과 격리**까지 바꾸는 모드다.