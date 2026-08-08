<h1>Q32</h1>
<blockquote>
<p>안드로이드 애플리케이션의 프로세스란 무엇이며, 안드로이드 운영 체제는 이를 어떻게 관리하나요?</p>
</blockquote>
<hr>
<h3>1. 프로세스 = 앱의 실행 환경</h3>
<p>안드로이드 앱은 각자 <strong>격리된 리눅스 프로세스</strong>에서 실행되며, 프로세스마다 <strong>고유 UID</strong>와 <strong>독립된 ART 인스턴스</strong>를 가집니다. 이 격리가 보안·메모리 관리·내결함성의 토대입니다.</p>
<p><strong>프로세스가 만들어지는 과정 — Zygote fork</strong></p>
<p>교재는 “<code>fork()</code>로 새 프로세스를 만든다”고 설명하지만, 정확히는 <strong>아무 것도 없는 상태에서 새로 만드는 것이 아니라 Zygote를 복제</strong>합니다.</p>
<pre><code>init
 └─ Zygote (부팅 시 생성)
      ├─ 프레임워크 클래스·리소스를 미리 로드해 둔 상태
      │
      ├─ fork() → com.example.app        (앱 A 프로세스)
      ├─ fork() → com.example.other      (앱 B 프로세스)
      └─ fork() → com.example.app:remote (같은 앱의 별도 프로세스)
</code></pre>
<p>Zygote는 부팅 시 안드로이드 프레임워크 클래스와 공용 리소스를 미리 로드해 둡니다. 앱 실행 시 이 Zygote를 fork하면 <strong>copy-on-write</strong> 로 그 메모리를 공유하므로, 프로세스마다 프레임워크를 처음부터 로드할 필요가 없습니다. 앱 시작이 빠른 이유이자, 프로세스를 하나 더 만들어도 “프레임워크 몫”은 중복되지 않는 이유입니다.</p>
<p><strong>보안 경계</strong></p>
<ul>
<li>앱마다 <strong>고유 UID</strong> 할당 → 파일 시스템·권한이 UID 단위로 분리</li>
<li>SELinux 정책이 추가로 프로세스 간 접근을 통제</li>
<li>다른 앱 데이터 접근은 <strong>명시적으로 노출된 통로</strong>(ContentProvider, exported 컴포넌트, 권한)로만 가능</li>
</ul>
<hr>
<h3>2. 프로세스와 스레드는 다른 개념</h3>
<p>공식 문서는 <em>“기본적으로 동일한 애플리케이션의 모든 구성요소는 동일한 프로세스와 스레드(메인 스레드)에서 실행됩니다”</em> 라고 명시합니다. 그리고 곧이어 <em>“시스템은 구성요소 인스턴스마다 별도 스레드를 만들지 않습니다”</em> 라고 못박습니다. (<a href="https://developer.android.com/guide/components/processes-and-threads?hl=ko">프로세스 및 스레드</a>)</p>

구분 | 프로세스 | 스레드
-- | -- | --
메모리 | 완전 분리 (주소 공간 별개) | 공유
객체 공유 | 불가 — 싱글턴·static 필드가 프로세스마다 별개 | 가능
통신 방법 | IPC (Binder, AIDL, Messenger, ContentProvider) | 직접 참조
생성 비용 | 높음 (fork + 초기화) | 낮음


<p>여기서 파생되는 세 가지 공통 성질이 “주요 컴포넌트”라는 지위의 실체입니다.</p>
<ol>
<li><strong>Manifest 등록이 필수</strong> — 시스템이 존재를 알아야 띄울 수 있기 때문</li>
<li><strong><code>android:process</code>로 프로세스를 지정할 수 있음</strong> — 시스템의 프로세스 관리 단위이기 때문</li>
<li><strong>생명주기를 시스템이 호출함</strong> — 앱 코드가 아니라 OS가 진입점을 잡고 콜백을 부름</li>
</ol>
<hr>
<!-- notionvc: c6f04f6e-9b75-4bba-b698-42eaf9924bcb --># Q32

> 안드로이드 애플리케이션의 프로세스란 무엇이며, 안드로이드 운영 체제는 이를 어떻게 관리하나요?
> 

---

### 1. 프로세스 = 앱의 실행 환경

안드로이드 앱은 각자 **격리된 리눅스 프로세스**에서 실행되며, 프로세스마다 **고유 UID**와 **독립된 ART 인스턴스**를 가집니다. 이 격리가 보안·메모리 관리·내결함성의 토대입니다.

**프로세스가 만들어지는 과정 — Zygote fork**

교재는 “`fork()`로 새 프로세스를 만든다”고 설명하지만, 정확히는 **아무 것도 없는 상태에서 새로 만드는 것이 아니라 Zygote를 복제**합니다.

```
init
 └─ Zygote (부팅 시 생성)
      ├─ 프레임워크 클래스·리소스를 미리 로드해 둔 상태
      │
      ├─ fork() → com.example.app        (앱 A 프로세스)
      ├─ fork() → com.example.other      (앱 B 프로세스)
      └─ fork() → com.example.app:remote (같은 앱의 별도 프로세스)
```

Zygote는 부팅 시 안드로이드 프레임워크 클래스와 공용 리소스를 미리 로드해 둡니다. 앱 실행 시 이 Zygote를 fork하면 **copy-on-write** 로 그 메모리를 공유하므로, 프로세스마다 프레임워크를 처음부터 로드할 필요가 없습니다. 앱 시작이 빠른 이유이자, 프로세스를 하나 더 만들어도 “프레임워크 몫”은 중복되지 않는 이유입니다.

**보안 경계**

- 앱마다 **고유 UID** 할당 → 파일 시스템·권한이 UID 단위로 분리
- SELinux 정책이 추가로 프로세스 간 접근을 통제
- 다른 앱 데이터 접근은 **명시적으로 노출된 통로**(ContentProvider, exported 컴포넌트, 권한)로만 가능

---

### 2. 프로세스와 스레드는 다른 개념

공식 문서는 *“기본적으로 동일한 애플리케이션의 모든 구성요소는 동일한 프로세스와 스레드(메인 스레드)에서 실행됩니다”* 라고 명시합니다. 그리고 곧이어 *“시스템은 구성요소 인스턴스마다 별도 스레드를 만들지 않습니다”* 라고 못박습니다. ([프로세스 및 스레드](https://developer.android.com/guide/components/processes-and-threads?hl=ko))

| 구분 | 프로세스 | 스레드 |
| --- | --- | --- |
| 메모리 | 완전 분리 (주소 공간 별개) | 공유 |
| 객체 공유 | 불가 — 싱글턴·static 필드가 프로세스마다 별개 | 가능 |
| 통신 방법 | IPC (Binder, AIDL, Messenger, ContentProvider) | 직접 참조 |
| 생성 비용 | 높음 (fork + 초기화) | 낮음 |

<aside>
💡

`android:process`로 Service를 분리하는 것과, Service 안에서 백그라운드 스레드를 쓰는 것은 **전혀 다른 이야기**입니다. 별도 프로세스로 뺐다고 메인 스레드 블로킹이 해결되지 않고(그 프로세스에도 자기 메인 스레드가 있음), 반대로 스레드를 쓴다고 메모리 격리가 되지도 않습니다.

</aside>

---

## 실전 질문 답변 정리 ①

> 서로 다른 컴포넌트를 별도 프로세스에서 실행해야 합니다. AndroidManifest에서 어떻게 구성하며, 여러 프로세스를 사용할 때의 잠재적인 단점은 무엇인가요?
> 

---

### 3. 구성 방법

```xml
<application
    android:name=".MyApplication"
    android:process="com.example.app">   <!-- 앱 전체의 기본 프로세스 지정 (선택) -->

    <!-- (1) 콜론 접두사 — 이 앱 전용(private) 프로세스 -->
    <!--     실제 이름: com.example.app:remote -->
    <service
        android:name=".SyncService"
        android:process=":remote" />

    <!-- (2) 콜론 없는 소문자 이름 — 전역(global) 프로세스 -->
    <!--     같은 UID + 같은 서명 키를 가진 다른 앱과도 공유 가능 -->
    <provider
        android:name=".SharedProvider"
        android:process="com.example.shared" />

    <!-- (3) 크래시가 잦은 서드파티 SDK를 격리 -->
    <activity
        android:name=".ThirdPartyAdActivity"
        android:process=":ads" />
</application>
```

| 표기 | 의미 |
| --- | --- |
| `:name` | **앱 전용 프로세스**. 실제 이름은 `패키지명:name`. 다른 앱과 공유 불가 |
| `com.example.name` (소문자 시작) | **전역 프로세스**. 같은 UID·같은 서명을 가진 앱끼리 공유 가능 |

---

### 4. 멀티 프로세스의 단점

**(1) `Application.onCreate()`가 프로세스마다 실행됨 — 가장 흔한 사고**

`:remote` 프로세스가 뜰 때도 Application이 새로 생성되어 `onCreate()`가 다시 돕니다. 여기서 Firebase·광고 SDK·DB·분석 도구를 무조건 초기화하고 있으면 **초기화가 중복 실행**되고, 이벤트 이중 전송이나 SDK 내부 상태 충돌로 이어집니다. 위 코드처럼 **프로세스 이름으로 분기**하는 것이 정석입니다.

**(2) 싱글턴·static이 공유되지 않음**

```kotlin
object SessionManager {
    var token: String? = null   // :remote 프로세스에서는 항상 null
}
```

메인 프로세스에서 값을 넣어도 다른 프로세스의 `SessionManager`는 **완전히 별개 객체**입니다. 이 사실을 모르고 짠 코드는 “가끔 로그인이 풀린다” 같은 재현 어려운 버그가 됩니다.

**(3) 메모리 오버헤드**

프레임워크는 Zygote CoW로 공유되지만, **앱 클래스 로딩·ART 힙·각종 SDK 인스턴스는 프로세스마다 중복**됩니다. 프로세스를 늘릴수록 전체 메모리 사용량이 늘고, 그만큼 LMK(Low Memory Killer)의 표적이 되기 쉬워집니다.

**(4) 데이터 저장소 일관성 문제**

| 저장소 | 멀티 프로세스에서 |
| --- | --- |
| SharedPreferences | `MODE_MULTI_PROCESS`는 **API 23에서 deprecated**. 프로세스 간 변경이 반영된다는 보장 없음 |
| DataStore | 기본적으로 **단일 프로세스 전제**. 멀티 프로세스는 별도 구성이 필요 |
| Room / SQLite | 접근 자체는 가능하나 **락 경합**과 인메모리 캐시 불일치 발생 |
| 메모리 캐시 | 공유 불가 — IPC나 ContentProvider를 거쳐야 함 |

**(5) IPC 비용과 Binder 제약**

프로세스 간 데이터 전달은 Binder를 거치며 **직렬화·복사 비용**이 듭니다. Binder 트랜잭션 버퍼는 프로세스당 약 1MB이고 진행 중인 모든 트랜잭션이 공유하므로, 큰 Bitmap이나 리스트를 넘기면 `TransactionTooLargeException`이 납니다.

**(6) 운영·디버깅 난이도**

- Android Studio 디버거는 **프로세스별로 따로 붙여야** 합니다
- 크래시·ANR 로그가 프로세스별로 나뉘어 원인 추적이 번거로움
- LeakCanary 같은 도구도 프로세스마다 설정 필요
- **WebView를 두 개 이상의 프로세스에서 쓰면** `WebView.setDataDirectorySuffix()`로 데이터 디렉터리를 분리하지 않는 한 크래시가 납니다 (API 28+)

### 그럼에도 쓸 만한 경우

| 상황 | 이유 |
| --- | --- |
| 크래시가 잦은 서드파티 SDK 격리 | 그 프로세스만 죽고 본체는 살아남음 |
| 대용량 메모리를 쓰는 기능 (지도, 영상 편집, 이미지 처리) | 프로세스별 힙 한도를 개별로 사용, OOM 영향 격리 |
| 장시간 도는 Foreground Service (음악, 위치 추적) | UI 프로세스가 죽어도 서비스는 유지 |
| 보안 민감 로직 | 메모리 공간 자체를 분리 |

<aside>
⚠️

**판단 기준**: 멀티 프로세스는 “성능 최적화”가 아니라 **격리(isolation)** 를 사는 대가로 복잡도를 지불하는 선택입니다. 격리로 얻는 것이 분명하지 않다면 단일 프로세스가 거의 항상 낫습니다.

</aside>

---

## 실전 질문 답변 정리 ②

> 시스템이 프로세스 우선순위를 어떻게 정하는지, 그리고 중요한 프로세스가 종료되는 것을 방지하기 위해 개발자가 따라야 할 전략은 무엇인가요?
> 

---

### 5. 우선순위 계층

시스템은 **프로세스 안에서 활성 상태인 컴포넌트 중 가장 높은 등급**을 기준으로 프로세스를 분류합니다.

| 등급 | 조건 | 종료 가능성 |
| --- | --- | --- |
| **1. Foreground** | `onResume`된 Activity, `onReceive` 실행 중인 Receiver, 콜백 실행 중인 Service | *“메모리가 너무 부족해 이 프로세스들조차 유지할 수 없을 때 최후의 수단으로만 종료”* |
| **2. Visible** | `onPause`된(보이지만 포커스 없는) Activity, `startForeground()` 중인 Service, 입력기·라이브 배경화면 | *“포그라운드 프로세스를 유지하기 위해 필요한 경우가 아니면 종료되지 않음”* |
| **3. Service** | `startService()`로 시작된 Service 보유 | 포그라운드·비저블을 유지할 메모리가 부족할 때 종료 |
| **4. Cached** | `onStop`된 Activity만 보유하는 유휴 프로세스 | **가장 먼저 종료**. 정상적인 시스템에서 자원 회수는 이 계층에서만 일어남 |

([프로세스 및 앱 수명 주기](https://developer.android.com/guide/components/activities/process-lifecycle?hl=ko))

**두 가지 보충 규칙**

- **오래 돈 Service는 강등됨**: 공식 문서는 *“30분 이상처럼 오래 실행된 서비스는 중요도가 낮아져 캐시 목록으로 내려갈 수 있다”* 고 명시합니다. `startService()`만 믿고 장시간 작업을 돌리면 안 되는 이유입니다.
- **의존성으로 등급이 올라감**: A 프로세스가 B 프로세스의 Service에 bind하거나 ContentProvider를 사용 중이면, **B의 등급은 최소한 A만큼**으로 올라갑니다.

### 내부적으로는 어떻게 동작하는가

프레임워크가 정한 등급은 커널 수준의 **`oom_score_adj`** 값으로 변환되어 각 프로세스에 기록됩니다. 메모리가 부족해지면 **lmkd(Low Memory Killer Daemon)** 가 이 점수와 메모리 사용량을 함께 보고 희생자를 고릅니다. 즉 **같은 등급이라면 메모리를 많이 쓰는 프로세스가 먼저 죽습니다** — “우선순위를 올리는 것”만큼 “메모리를 적게 쓰는 것”도 생존 전략입니다.

---

### 6. 종료를 “방지”하는 전략

먼저 전제를 분명히 해야 합니다.

<aside>
🎯

**프로세스 종료는 막을 수 없습니다.** 개발자가 할 수 있는 일은 두 가지입니다 — ① 정당한 근거로 **우선순위를 올려 종료 확률을 낮추는 것**, ② 죽더라도 **사용자가 눈치채지 못하게 복구되도록 설계하는 것**. 면접에서 ①만 답하면 절반입니다. 실무에서 진짜 중요한 것은 ②입니다.

</aside>

### 전략 A — 우선순위를 정당하게 올리기

| 수단 | 효과 | 주의 |
| --- | --- | --- |
| **Foreground Service** | Visible 등급으로 승격 | 알림 필수. **Android 14+는 `foregroundServiceType` 선언 필수**, 미선언 시 `MissingForegroundServiceTypeException` |
| **Service bind** | 클라이언트 등급만큼 승격 | unbind 누락 시 누수 |
| **메모리 사용량 절감** | 같은 등급 내에서 생존 확률 상승 | 가장 저평가된 수단 |
| **`onTrimMemory()` 대응** | 압박 신호에 캐시를 자진 반납해 종료 회피 | `TRIM_MEMORY_RUNNING_LOW` 등 레벨별 처리 |

<aside>
⚠️

배터리 최적화 예외 요청, 빈 Foreground Service 유지, `START_STICKY` 남용처럼 **근거 없이 우선순위를 유지하려는 시도**는 배터리 소모·정책 위반·사용자 이탈로 돌아옵니다. 우선순위는 “사용자가 인지하는 작업”에 대한 보상이지 개발자가 요구할 수 있는 권리가 아닙니다.

</aside>

### 전략 B — 죽어도 복구되게 만들기 (더 중요)

| 지켜야 할 것 | 수단 |
| --- | --- |
| **화면의 일시적 UI 상태** | `onSaveInstanceState()` / `SavedStateHandle` / Compose `rememberSaveable` — 프로세스 사망 후 복원까지 커버 |
| **사용자 입력·작성 중 데이터** | `onStop()`에서 영속 저장 (`onPause`는 너무 짧고, `onDestroy`는 호출 보장 없음) |
| **반드시 끝나야 하는 작업** | **WorkManager** — 프로세스가 죽거나 기기가 재부팅돼도 재개 |
| **진행 중 백그라운드 작업의 재시작 정책** | `onStartCommand` 반환값 (`START_REDELIVER_INTENT` 등) |

<aside>
💡

**ViewModel은 프로세스 사망을 견디지 못합니다.** 구성 변경(화면 회전)은 견디지만 프로세스가 죽으면 함께 사라집니다. 프로세스 사망까지 살아남아야 하는 상태는 `SavedStateHandle`(Bundle 기반, 작은 데이터)이나 디스크 저장소에 두어야 합니다.

</aside>

### 검증 방법

```
# 프로세스 사망 시나리오를 강제로 재현
adb shell am kill com.example.app          # 캐시 상태의 앱을 종료 (사용자가 강제 종료한 것과 다름)

# 개발자 옵션 > "백그라운드 프로세스 제한" = 프로세스 없음
#  → 홈 이동 즉시 프로세스가 죽는 상황을 상시 재현
```

`am force-stop`은 사용자가 설정에서 강제 종료한 것과 같아 **알람·잡까지 취소**되므로, 메모리 부족 시나리오 재현에는 `am kill`이 적합합니다.

---

### 7. Pro Tips — 왜 이 4가지를 “4대 컴포넌트”라 부르는가

흔한 답은 “앱의 기본 구성 요소니까”지만, 정확한 답은 **프로세스 관점**에 있습니다.

> **4대 컴포넌트는 “시스템이 앱 프로세스를 시작시킬 수 있는 진입점”이라는 공통점**을 가집니다. Fragment·View·ViewModel은 앱 내부 구조일 뿐, 시스템이 이들을 이유로 프로세스를 띄우지 않습니다.
> 

| 컴포넌트 | 프로세스를 깨우는 계기 |
| --- | --- |
| **Activity** | 런처 아이콘 탭, 딥링크, 다른 앱의 `startActivity` |
| **Service** | `startService`/`bindService` — 다른 앱·시스템에서의 호출 포함 |
| **BroadcastReceiver** | 시스템 브로드캐스트 수신 — **앱이 실행 중이 아니어도** 프로세스가 기동됨 |
| **ContentProvider** | 다른 앱의 `ContentResolver` 쿼리 — 프로세스가 없으면 시스템이 띄움 |

여기서 파생되는 세 가지 공통 성질이 “주요 컴포넌트”라는 지위의 실체입니다.

1. **Manifest 등록이 필수** — 시스템이 존재를 알아야 띄울 수 있기 때문
2. **`android:process`로 프로세스를 지정할 수 있음** — 시스템의 프로세스 관리 단위이기 때문
3. **생명주기를 시스템이 호출함** — 앱 코드가 아니라 OS가 진입점을 잡고 콜백을 부름

---