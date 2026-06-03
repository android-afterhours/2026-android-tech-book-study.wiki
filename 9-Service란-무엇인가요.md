## 실전 질문 답변 정리

> 안드로이드에서 Started 서비스와 Bound 서비스의 차이점은 무엇이며, 각각 언제 사용해야 하나요?
> 

---

### 1. Started Service와 Bound Service의 핵심 차이

두 Service는 **시작 방식, 종료 조건, 클라이언트와의 통신 방식**에서 근본적으로 다릅니다. 공식 문서는 Started를 *"startService()를 호출할 때 생성 … stopSelf()를 호출하여 자체적으로 중지"*해야 하는 것으로, Bound를 *"모든 클라이언트의 바인딩이 해제되면 시스템은 서비스를 소멸"*시킨다고 설명합니다. ([[Service 개요](https://developer.android.com/guide/components/services?hl=ko)])

| 구분 | Started Service | Bound Service |
| --- | --- | --- |
| **시작 방법** | `startService(intent)` | `bindService(intent, conn, flag)` |
| **진입 콜백** | `onStartCommand()` | `onBind()` → `IBinder` 반환 |
| **종료 조건** | `stopSelf()` 또는 `stopService()` 호출 | 모든 클라이언트가 `unbindService()` 호출 |
| **종료 직전 콜백** | 없음 | `onUnbind()` |
| **클라이언트 통신** | 단방향 (Intent로 명령 전달) | 양방향 (IBinder 인터페이스로 메서드 호출) |
| **독립성** | 시작한 컴포넌트와 무관하게 실행 | 클라이언트 생명주기에 종속 |
| **재시작 동작** | `START_STICKY` 등으로 제어 가능 | 클라이언트가 다시 bind해야 부활 |

---

### 2. Started Service — 독립 실행

### 동작 방식

- 컴포넌트가 `startService()`로 시작 → Service는 **호출자와 무관하게 독립적으로 실행**
- Activity가 destroy되어도 Service는 계속 살아있음
- **명시적으로 중지**(`stopSelf()` 또는 `stopService()`)할 때까지 실행

### 코드 예시

```kotlin
class DownloadService : Service() {

    override fun onStartCommand(intent: Intent?, flags: Int, startId: Int): Int {
        val url = intent?.getStringExtra("url")
        downloadFile(url) {
            stopSelf()  // 작업 완료 시 스스로 종료
        }
        return START_STICKY  // 시스템이 죽이면 재시작
    }

    override fun onBind(intent: Intent?): IBinder? = null  // Bound 사용 안 함
}

// 호출 측
startService(Intent(this, DownloadService::class.java).apply {
    putExtra("url", "https://...")
})
```

### onStartCommand 반환값

각 반환값의 의미는 공식 문서에 명시되어 있습니다 (예: `START_REDELIVER_INTENT` — "마지막 인텐트로 onStartCommand()를 호출 … 파일 다운로드와 같이 즉시 재개해야 하는 작업에 적합"). ([[Service 개요](https://developer.android.com/guide/components/services?hl=ko)])

| 값 | 의미 |
| --- | --- |
| `START_STICKY` | 시스템 종료 후 재시작 (intent는 null) — 음악 플레이어 |
| `START_NOT_STICKY` | 재시작 안 함 — 일회성 작업 |
| `START_REDELIVER_INTENT` | 재시작 + 마지막 intent 재전달 — 다운로드 |

### 사용 시나리오

- 백그라운드 음악 재생
- 파일 업로드/다운로드
- 만보기, 위치 추적 (Foreground Service로 사용)
- 데이터 동기화

---

### 3. Bound Service — 클라이언트 종속 + 양방향 통신

### 동작 방식

- 컴포넌트가 `bindService()`로 연결 → Service가 `onBind()`에서 **IBinder 인터페이스 반환**
- 클라이언트는 IBinder로 Service의 메서드를 직접 호출 가능
- **모든 클라이언트가 unbind되면 자동 종료**

### 코드 예시

```kotlin
class LocationService : Service() {

    private val binder = LocalBinder()

    inner class LocalBinder : Binder() {
        fun getService(): LocationService = this@LocationService
    }

    override fun onBind(intent: Intent?): IBinder = binder

    fun getCurrentLocation(): Location? {
        return lastKnownLocation
    }
}

// 호출 측 (Activity)
class MyActivity : AppCompatActivity() {

    private var service: LocationService? = null
    private var bound = false

    private val connection = object : ServiceConnection {
        override fun onServiceConnected(name: ComponentName?, binder: IBinder?) {
            val localBinder = binder as LocationService.LocalBinder
            service = localBinder.getService()
            bound = true

            val location = service?.getCurrentLocation()  // 직접 메서드 호출
        }

        override fun onServiceDisconnected(name: ComponentName?) {
            bound = false
        }
    }

    override fun onStart() {
        super.onStart()
        bindService(
            Intent(this, LocationService::class.java),
            connection,
            BIND_AUTO_CREATE
        )
    }

    override fun onStop() {
        super.onStop()
        if (bound) {
            unbindService(connection)
            bound = false
        }
    }
}
```

### 사용 시나리오

- 원격 서버 데이터 가져오기 (UI에서 결과 즉시 표시)
- 블루투스/USB 디바이스 연결 관리
- 음악 플레이어의 재생 상태 조회 (Started + Bound 혼합)

---

### 4. 사용 시점 판단 기준 — Decision Tree

```
질문 1: Service가 호출 컴포넌트(Activity)와 독립적으로 살아야 하는가?
   ├─ Yes → Started Service
   └─ No  → Bound Service

질문 2: 클라이언트와 양방향 통신이 필요한가? (메서드 호출, 결과 반환)
   ├─ Yes → Bound Service (또는 둘 다)
   └─ No  → Started Service

질문 3: 사용자가 인지해야 할 작업인가? (음악, 위치 추적 등)
   └─ Yes → Foreground Service (Started의 특수 형태)

질문 4: 즉시 실행이 필수가 아닌가? (지연 가능)
   └─ Yes → WorkManager 권장 (Service 대신)
```

---

### 5. 두 모드를 동시에 사용하는 패턴

같은 Service가 **Started + Bound 모드를 동시에** 가질 수 있습니다.

```
startService()  → 백그라운드에서 계속 실행 (음악 재생)
   ↓
bindService()   → UI에서 진행률·재생 상태 조회
   ↓
unbindService() → UI 닫힘, 그러나 Started 상태라 계속 실행
   ↓
stopService()   → 비로소 onDestroy
```

**대표 사례**: 음악 플레이어

- Started: 백그라운드 음악 재생
- Bound: Activity에서 재생 상태/진행률 조회

---

### 6. 모던 안드로이드의 권장 사항

| 작업 종류 | 권장 도구 |
| --- | --- |
| 즉시 실행 + 사용자 인지 필요 | **Foreground Service** |
| 백그라운드 일회성 작업 | **WorkManager** (OneTimeWorkRequest) |
| 주기적 백그라운드 작업 | **WorkManager** (PeriodicWorkRequest) |
| 같은 프로세스 내 통신 | **Bound Service** 또는 LiveData/Flow |
| 다른 프로세스와 통신 (IPC) | **AIDL Bound Service** |

⚠️ **주의사항**

- **Android 8+ (API 26)**: 앱이 백그라운드일 때 일반 Service 시작 불가 → Foreground Service 또는 WorkManager 사용. 공식 문서: *"API 수준 26 이상을 타겟팅하는 경우 앱 자체가 포그라운드에 있지 않을 때 … 백그라운드 서비스 실행에 제한을 적용합니다"*, 그리고 *"즉시 실행이 필요없는 작업엔 WorkManager를 사용"*하라고 권장합니다. ([[Service 개요](https://developer.android.com/guide/components/services?hl=ko)])
- **Android 14+ (API 34)**: Foreground Service의 `foregroundServiceType` 선언 필수 — 미선언 시 "startForeground() 호출 시 `MissingForegroundServiceTypeException`을 발생"시킵니다. ([[포그라운드 서비스 유형 선언](https://developer.android.com/develop/background-work/services/fgs/declare?hl=ko)])

## 관련 질문

- [Service의 생명주기에 대해서 알려주세요](https://github.com/android-afterhours/2026-android-tech-book-study/issues/92)
- [Service에게 즉시 실행이 필요하지 않은 백그라운드 작업을 시키지 않는 이유](https://github.com/android-afterhours/2026-android-tech-book-study/issues/88)

