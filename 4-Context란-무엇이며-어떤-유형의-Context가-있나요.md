# Context

## 🎯 실전 질문

> 안드로이드 애플리케이션에서 올바른 유형의 Context를 사용하는 것이 왜 중요하며, Activity Context에 대해 오랜 참조를 유지하는 것은 잠재적으로 어떤 문제를 발생시킬 수 있나요?

#### 핵심 답변

올바른 Context를 골라 쓰는 것이 중요한 이유는 종류마다 **수명과 역할이 다르기 때문**입니다. Application Context는 앱 전체 수명을 가지므로 라이브러리 초기화·싱글톤 같은 장기 작업에 적합하고, Activity Context는 테마·윈도우가 필요한 UI 작업(다이얼로그, 레이아웃 인플레이션 등)에 쓰지만 액티비티 수명에 묶입니다. 잘못 고르면 Application Context로 다이얼로그를 띄우려다 실패하거나, 이미 소멸된 컴포넌트의 Context를 참조해 `WindowLeaked` 같은 예외가 발생할 수 있습니다. 또한 Context는 메인 스레드용으로 설계되어 있어, 백그라운드 스레드에서 UI 관련 작업에 쓰면 크래시·스레딩 문제로 이어집니다.

Activity Context를 오래 참조할 때의 가장 큰 문제는 **메모리 누수**입니다. Activity는 뷰 계층 전체를 끌고 다니는 무거운 객체인데, **static 필드·싱글톤이 보관**하거나, **내부 클래스(Handler, Runnable, 익명 리스너)가 외부 액티비티를 암묵적으로 참조**하거나, **리스너·옵저버를 등록 후 `onDestroy()`에서 해제하지 않으면** GC가 회수하지 못합니다. 화면 회전을 반복할수록 죽은 액티비티 사본이 메모리에 쌓여 결국 `OutOfMemoryError`로 이어질 수 있고, 소멸된 액티비티의 Context로 UI를 갱신하려 하면 런타임 예외가 발생합니다.

---

## 🤔 관련 질문

- [ViewModel에서의 Context 사용](https://github.com/android-afterhours/2026-android-tech-book-study/issues/75)

---

## 📚 답변 보강 자료

### 1. Context 종류 한눈에

| 종류 | 수명 | 적합한 용도 | 부적합한 용도 |
|------|------|-------------|---------------|
| **Application Context** | 앱 전체 | 라이브러리 초기화, 싱글톤, 장기 작업 | 다이얼로그·View 인플레이션 (테마/윈도우 없음) |
| **Activity Context** | 액티비티 수명 | 레이아웃 인플레이션, 다이얼로그, UI 작업 | 장기 보관 (메모리 누수) |
| **Service Context** | 서비스 수명 | 백그라운드 작업 | UI 작업 (윈도우 없음) |
| **BroadcastReceiver Context** | `onReceive` 동안만 | 짧은 처리 | UI 작업, 장기 보관 |
| **ContextWrapper** | wrap된 Context 따름 | Context 동작 위임 / 일부 오버라이드 | (Context 자체가 아닌 도우미 클래스) |

---

### 2. 어떤 Context를 써야 할까?

| 상황 | 권장 Context |
|------|-------------|
| 다이얼로그, 토스트, View 인플레이션 | **Activity Context** |
| 라이브러리 초기화 (Glide, Retrofit 등) | **Application Context** |
| 싱글톤에 보관 | **Application Context** |
| 시스템 서비스 호출 (`ConnectivityManager` 등) | 둘 다 가능 — Application Context 권장 |
| BroadcastReceiver `onReceive` 안 | 받은 Context (UI 작업은 금지) |

> 💡 원칙: **UI/테마가 필요한 일 → Activity Context. 그 외 → Application Context.**

---

### 3. Activity Context 메모리 누수 패턴 (펼쳐보기)

<details>
<summary><b>패턴 1: static 필드 / 싱글톤이 Activity Context 보관</b></summary>

```kotlin
// ❌ 잘못된 코드 — Activity가 싱글톤에 박혀 영원히 GC 안 됨
object MyManager {
    var context: Context? = null
}

class MainActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        MyManager.context = this  // ← 누수
    }
}

// ✅ Application Context를 받도록 수정
object MyManager {
    lateinit var appContext: Context
    fun init(context: Context) {
        appContext = context.applicationContext  // ← 앱 수명과 동일하므로 안전
    }
}
```

</details>

<details>
<summary><b>패턴 2: 내부 클래스 / 익명 객체가 외부 Activity 암묵 참조</b></summary>

```kotlin
// ❌ 잘못된 코드 — 익명 Runnable이 MainActivity를 캡쳐
class MainActivity : AppCompatActivity() {
    private val handler = Handler(Looper.getMainLooper())

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        handler.postDelayed({
            // 60초 사이에 Activity가 죽으면 누수 발생
        }, 60_000)
    }
}

// ✅ onDestroy에서 콜백 명시적으로 제거
class MainActivity : AppCompatActivity() {
    private val handler = Handler(Looper.getMainLooper())
    private val task = Runnable { /* ... */ }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        handler.postDelayed(task, 60_000)
    }

    override fun onDestroy() {
        handler.removeCallbacks(task)  // ← 명시적 해제
        super.onDestroy()
    }
}
```

</details>

<details>
<summary><b>패턴 3: 리스너 / 옵저버 등록 후 해제 누락</b></summary>

```kotlin
// ❌ 잘못된 코드 — SomeManager가 Activity 참조를 계속 들고 있음
class MainActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        SomeManager.registerListener(this)
    }
    // onDestroy에서 unregister 누락 → 누수
}

// ✅ register / unregister 짝 맞추기
class MainActivity : AppCompatActivity() {
    override fun onStart() {
        super.onStart()
        SomeManager.registerListener(this)
    }
    override fun onStop() {
        SomeManager.unregisterListener(this)  // ← 짝 맞추기
        super.onStop()
    }
}
```

</details>

---

### 4. ⚠️ 추가 주의사항

- **스레드**: Context는 메인 스레드용으로 설계됨. 백그라운드 스레드에서 UI 관련 작업에 쓰면 크래시·스레딩 문제 발생.
- **소멸된 컴포넌트**: 이미 `onDestroy`된 Activity의 Context로 UI를 갱신하려 하면 `WindowLeaked` 같은 예외 발생.
- **ViewModel**: ViewModel은 Activity보다 오래 살 수 있으므로 **Activity Context를 절대 보관하면 안 됨**. 필요하면 `AndroidViewModel`로 Application Context를 받기.

---

## 🔗 관련 링크

- [공식 문서 — Context](https://developer.android.com/reference/android/content/Context)
- [공식 문서 — 메모리 관리 개요](https://developer.android.com/topic/performance/memory-overview)