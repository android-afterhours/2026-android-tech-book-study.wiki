### 1. onPause()와 onStop()의 핵심 차이

두 메서드의 가장 큰 차이는 **“Activity가 사용자에게 보이는가”** 입니다.

| 구분 | `onPause()` | `onStop()` |
| --- | --- | --- |
| **가시성** | 부분적으로 보임 (Partially Visible) | 완전히 보이지 않음 (Invisible) |
| **포커스** | 잃음 | 잃음 |
| **호출 시점** | 다이얼로그·반투명 Activity·멀티윈도우 비활성 | 다른 Activity 진입, 홈 버튼, 앱 백그라운드 |
| **호출 보장** | 거의 항상 호출 (단, 프로세스 강제 종료 시엔 미보장) | 정상 전환에선 호출되지만, 메모리 부족으로 프로세스가 죽으면 onStop·onDestroy는 생략될 수 있음 |
| **실행 시간 제약** | **매우 짧아야 함** (다음 Activity 전환 블로킹) | 비교적 여유 있음 |
| **다음 단계** | `onResume` 또는 `onStop` | `onRestart` 또는 `onDestroy` |

| onPause | onStop |
|----|----|
| <img width="501" height="688" alt="image" src="https://github.com/user-attachments/assets/27c32a4f-ba43-47a1-babc-e9f6b3854311" /> | <img width="460" height="670" alt="image" src="https://github.com/user-attachments/assets/f40109c8-afcd-488a-a511-65b8e467ed3c" /> |


**호출 시나리오 예시**

- `onPause()`만 호출: 다이얼로그가 위에 뜸, 멀티윈도우에서 다른 창이 활성화됨, 반투명 Activity가 위에 올라옴
- `onPause()` → `onStop()` 호출: 다른 Activity로 화면 전환, 홈 버튼 누름, 최근 앱에서 다른 앱 선택

**A → B → A 전환 시 콜백 순서** (공식 문서 기준)

1. **A 실행**: A `onCreate → onStart → onResume`
2. **A → B 이동**: A `onPause` → B `onCreate → onStart → onResume` → (B가 A를 완전히 가리면) A `onStop`
3. **B → A 복귀**: B `onPause` → A `onRestart → onStart → onResume` → B `onStop → onDestroy`

핵심: **다음 Activity의 `onResume`이 이전 Activity의 `onStop`보다 먼저 실행**됩니다. 그래서 `onPause`가 무거우면 화면 전환 전체가 지연됩니다. ([[Activity 생명주기](https://developer.android.com/guide/components/activities/activity-lifecycle?hl=ko)])

---

### 2. 리소스 점유율이 높은 작업의 처리 기준

**판단 기준**: “이 리소스를 **다른 앱이 즉시 사용해야 하는가**?” 와 “이 작업이 **사용자에게 보일 때만 의미 있는가**?”

### onPause()에서 해제해야 하는 것 — “즉시 양보가 필요한 자원”

다른 앱이 같은 리소스를 즉시 사용할 수 있어야 하거나, 사용자가 보지 않는 동안 자원을 낭비하면 안 되는 경우입니다.

- **카메라**: 다른 앱이 카메라를 쓸 수 있도록 즉시 release
- **센서**: 가속도계·자이로스코프·만보기 등 (배터리 직결)
- **위치 추적**: GPS 업데이트 중지
- **미디어 재생**: 음악·동영상 일시 정지
- **진행 중인 애니메이션**: 부분적으로 보일 수도 있으니 신중히

⚠️ **주의**: `onPause()`는 **다음 Activity가 시작되기 전에 완료**되어야 하므로, **무거운 I/O나 DB 쓰기 작업은 절대 금물**입니다. 화면 전환 지연으로 이어집니다.

### onStop()에서 해제해야 하는 것 — “시간 여유 있게 정리할 자원”

화면이 완전히 안 보이는 동안 유지할 필요 없는 자원으로, 약간의 시간이 걸려도 괜찮은 작업입니다.

- **무거운 객체**: Bitmap, 큰 캐시
- **DB 연결**: Cursor 정리, 트랜잭션 커밋
- **네트워크 옵저빙**: WebSocket 연결 해제, 폴링 중단
- **UI 갱신 작업**: ViewModel의 주기적 업데이트 중지
- **백그라운드 작업**: 화면 표시용 비동기 작업 취소

### onDestroy()에서 해제해야 하는 것 — “최종 정리”

- 등록된 콜백·리스너 해제
- ViewBinding 참조 null 처리
- Disposable·Job 취소

⚠️ **주의**: `onDestroy()`는 시스템이 메모리 회수를 위해 프로세스를 죽이는 경우 **호출되지 않을 수 있습니다**. 따라서 **데이터 저장 같은 영속성 작업은 `onDestroy`에 의존하면 안 됩니다.**

---

### 3. 시나리오별 권장 패턴

### 시나리오 A: 카메라 앱

```kotlin
override fun onPause() {
    super.onPause()
    camera?.release()       // 다른 앱이 즉시 쓸 수 있어야 함
    camera = null
}

override fun onResume() {
    super.onResume()
    camera = Camera.open()  // 화면 보일 때만 점유
}
```

### 시나리오 B: 만보기·위치 추적

```kotlin
override fun onPause() {
    super.onPause()
    sensorManager.unregisterListener(this)  // 배터리 절약
    locationClient.removeLocationUpdates(callback)
}
```

### 시나리오 C: 동영상 플레이어

```kotlin
override fun onPause() {
    super.onPause()
    player.pause()          // 화면 안 보이는데 소리만 나면 안 됨
}

override fun onStop() {
    super.onStop()
    player.release()        // 완전히 안 보일 때 자원 회수
}
```

### 시나리오 D: 사용자 입력 데이터 저장

공식 권장은 **영속 저장을 `onStop()`에서** 하는 것입니다. `onPause()`는 너무 짧아 저장·네트워크·DB 트랜잭션이 끝나기 전에 반환될 수 있기 때문입니다.

```kotlin
override fun onStop() {
    super.onStop()
    viewModel.saveDraft()   // 영속 저장은 시간 여유 있는 onStop에서
}
```

> 프로세스가 메모리 부족으로 강제 종료되면 `onStop`조차 호출되지 않습니다. 이 경우까지 살려야 하는 **임시 UI 상태**는 `onSaveInstanceState()`(또는 Compose `rememberSaveable`)로 Bundle에 저장합니다 — `onPause`는 정답이 아닙니다.
> 

> 공식 문서: *"onPause를 사용하여 데이터를 저장하거나 네트워크 호출, DB 트랜잭션을 실행해서는 안 됩니다 … 영구 데이터는 onStop()이 호출되었을 때 저장해야 합니다."* ([[Activity 생명주기](https://developer.android.com/guide/components/activities/activity-lifecycle?hl=ko)])
> 

## 관련 질문

- [투명한 액티비티의 생명주기 변화](https://github.com/android-afterhours/2026-android-tech-book-study/issues/86)
- [Flow collect 시에 repeatOnLifecycle(STARTED)가 기본인 이유](https://github.com/android-afterhours/2026-android-tech-book-study/issues/90)
