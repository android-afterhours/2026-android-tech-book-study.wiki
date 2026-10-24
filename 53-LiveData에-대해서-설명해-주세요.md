<h1>Q53</h1>
<blockquote>
<p>LiveData에 대해서 설명해 주세요.</p>
</blockquote>


---

### 1. LiveData의 위치 — 생명주기를 아는 "데이터 홀더"

LiveData는 `androidx.lifecycle`의 **관찰 가능한 데이터 홀더**입니다. 스트림이 아니라 **값 하나를 들고 있다가, 활성 상태인 관찰자에게만 최신 값을 전달하는 상자**입니다.

```
ViewModel                              Activity / Fragment
MutableLiveData ── setValue/postValue ─▶ data.observe(lifecycleOwner) { ... }
                                          ▲ STARTED/RESUMED 일 때만 전달
                                          ▲ DESTROYED 되면 관찰자 자동 제거
```

| 클래스 | 역할 |
| --- | --- |
| `LiveData<T>` | 읽기 전용 노출 타입. `setValue`/`postValue`가 `protected` |
| `MutableLiveData<T>` | 쓰기 가능. ViewModel 안에 `private`으로 두고 `LiveData`로 노출 |
| `MediatorLiveData<T>` | `addSource()`로 여러 LiveData 병합. `map`/`switchMap`의 실제 구현체 |

```kotlin
class MyViewModel : ViewModel() {
    private val _data = MutableLiveData<String>()
    val data: LiveData<String> get() = _data
    fun updateData(v: String) { _data.value = v }
}

// Fragment
viewModel.data.observe(viewLifecycleOwner) { textView.text = it }
```

<aside>
💡

Fragment에서는 `this`가 아니라 **`viewLifecycleOwner`**로 observe 합니다. Fragment는 백스택에 들어가도 살아 있어(`onDestroyView`만 호출) `this`로 등록하면 뷰가 다시 만들어질 때 관찰자가 **중복 등록**됩니다.

</aside>

---

### 2. 내부 구조 — 생명주기 인식은 어떻게 구현되는가

**(1) `observe()`는 관찰자를 Lifecycle의 관찰자로 다시 포장한다**

```java
public void observe(LifecycleOwner owner, Observer<? super T> observer) {
    assertMainThread("observe");
    if (owner.getLifecycle().getCurrentState() == DESTROYED) return;   // ① 죽은 owner는 무시
    LifecycleBoundObserver wrapper = new LifecycleBoundObserver(owner, observer);
    mObservers.putIfAbsent(observer, wrapper);
    owner.getLifecycle().addObserver(wrapper);                          // ② Lifecycle 이벤트 구독
}

class LifecycleBoundObserver extends ObserverWrapper implements LifecycleEventObserver {
    boolean shouldBeActive() { return mOwner.getLifecycle().getCurrentState().isAtLeast(STARTED); }

    public void onStateChanged(LifecycleOwner source, Lifecycle.Event event) {
        if (mOwner.getLifecycle().getCurrentState() == DESTROYED) {
            removeObserver(mObserver);          // ③ DESTROYED → 스스로 해제
            return;
        }
        activeStateChanged(shouldBeActive());   // ④ 활성 ↔ 비활성 전환, 활성 복귀 시 최신 값 즉시 전달
    }
}
```

정리하면 호출 방향은 Lifecycle → LiveData 입니다.

LiveData는 "지금 STARTED인가?"를 스스로 확인하는 코드가 없습니다.
observe()가 관찰자를 LifecycleBoundObserver(LifecycleEventObserver 구현)로 감싸 owner.getLifecycle().addObserver(wrapper)로 Lifecycle에 등록합니다.
Activity가 onStart·onStop·onDestroy를 지날 때마다 Lifecycle이 래퍼의 onStateChanged()를 호출합니다.
래퍼는 그 콜백에서 DESTROYED면 removeObserver()(자동 해제), 아니면 activeStateChanged(shouldBeActive())(활성/비활성 전환)만 수행합니다.
**(2) 버전 메커니즘 — "최신 값만, 한 번만"**

LiveData는 `mVersion`(set 할 때마다 +1), 관찰자 래퍼는 `mLastVersion`(초기값 -1)을 가집니다.

```java
private void considerNotify(ObserverWrapper observer) {
    if (!observer.mActive) return;
    if (!observer.shouldBeActive()) { observer.activeStateChanged(false); return; }  // ⑤ 전달 직전 재확인
    if (observer.mLastVersion >= mVersion) return;
    observer.mLastVersion = mVersion;
    observer.mObserver.onChanged((T) mData);
}
```

| 동작 | 이유 |
| --- | --- |
| 새 관찰자는 등록 즉시 최신 값을 받는다 (**sticky**) | 새 래퍼의 `mLastVersion = -1` |
| 비활성 동안 여러 번 바뀌어도 복귀 시 **마지막 값 하나만** | 값은 `mData` 하나만 보관, 큐 없음 |
| 같은 값을 다시 set 해도 `onChanged`가 또 불린다 | 값 비교가 아니라 버전 비교 → `distinctUntilChanged()` 필요 |

**(3) `onActive()` / `onInactive()`** — 활성 관찰자 수가 0→1, 1→0 될 때 호출. 센서·소켓 같은 외부 리소스의 수명을 "보는 사람이 있는지"에 묶는 훅입니다.

```kotlin
class StockLiveData(symbol: String) : LiveData<BigDecimal>() {
    private val listener = { price: BigDecimal -> value = price }
    override fun onActive()   = stockManager.requestPriceUpdates(listener)
    override fun onInactive() = stockManager.removeUpdates(listener)
}
```

---

## 실전 질문 답변 정리 ①

> LiveData는 생명주기 인식을 어떻게 보장하며, RxJava 또는 EventBus와 같은 전통적인 observable한 객체와 비교하여 어떤 이점을 제공하나요?
> 

---

### 3. 생명주기 인식이 보장되는 세 지점

| 시점 | 장치 (2절 번호) | 효과 |
| --- | --- | --- |
| **등록 시** | ① DESTROYED owner면 등록 무시 | 죽은 화면에 관찰자가 붙지 않음 |
| **상태 변화 시** | ③ DESTROYED → 자동 `removeObserver`<br>④ STARTED 미만이면 비활성 | 해제를 잊어도 누수 없음, 백그라운드 화면은 콜백을 받지 않음 |
| **전달 직전** | ⑤ `shouldBeActive()` 재확인 | Lifecycle 이벤트가 아직 안 온 경계 상황에도 비활성 화면에 전달 안 함 |

### 4. RxJava · EventBus · Flow 와의 비교

| 비교 축 | LiveData | RxJava | EventBus |
| --- | --- | --- | --- |
| **생명주기** | 구독 시 `LifecycleOwner` 결합, 자동 해제 | `CompositeDisposable` + `onStop/onDestroy` 수동 | `register/unregister` 수동 |
| **비활성 화면 보호** | STARTED 미만이면 전달 안 함 | 백그라운드에서도 emit → 파괴된 View 접근 크래시 가능 | 동일 |
| **메인 스레드 전달** | 항상 | `observeOn(mainThread())` 필요 | `ThreadMode` 지정 필요 |
| **최신 값 복원** | 자동 (버전 메커니즘) | `BehaviorSubject`로 직접 구성 | sticky event로 직접 구성 |
| **연산자** | `map`, `switchMap`, `distinctUntilChanged` 뿐 | 수백 개 | 없음 |
| **흐름 추적** | ViewModel → 화면 단방향 | 체인 따라가면 가능 | 전역 발행/구독이라 어려움 |

**Flow / StateFlow** — Flow는 안드로이드와 독립적이라 생명주기를 모릅니다. `repeatOnLifecycle(STARTED)`를 개발자가 매번 올바르게 써야 하고, 빼먹으면 백그라운드에서도 수집합니다. LiveData는 **구독 자체에 생명주기가 결합**되어 있다는 것이 결정적 차이입니다.

<aside>
⚠️

**"StateFlow가 나왔으니 LiveData는 deprecated"는 틀린 말**이라고 책 저자가 명시합니다. 해제를 잊어도 안전하다는 점에서 상황에 따라 LiveData가 더 올바른 선택일 수 있고, "안드로이드 의존성 제거"를 위해 Flow로 가는 것도 입증된 이점이 없다고 지적합니다. **복잡한 가공이 필요한 명백한 상황에서 Flow를 택하는 것**이 기준입니다. ([A safer way to collect flows from Android UIs — Manuel Vivo](https://medium.com/androiddevelopers/a-safer-way-to-collect-flows-from-android-uis-23080b1f8bda))

</aside>

---

## 실전 질문 답변 정리 ②

> LiveData에서 setValue()와 postValue()의 차이점은 무엇이며, 각각 언제 사용해야 하나요?
> 

---

### 5. 내부 동작

```java
protected void setValue(T value) {
    assertMainThread("setValue");   // 메인스레드가 아니면 IllegalStateException
    mVersion++;
    mData = value;
    dispatchingValue(null);         // 같은 프레임에서 즉시 전달
}

protected void postValue(T value) {
    boolean postTask;
    synchronized (mDataLock) {
        postTask = mPendingData == NOT_SET;   // 보류 중인 값이 없을 때만 새로 예약
        mPendingData = value;                 // 보류 값은 항상 최신으로 덮어씀
    }
    if (!postTask) return;
    ArchTaskExecutor.getInstance().postToMainThread(mPostValueRunnable);  // 메인 Handler에 post → 결국 setValue()
}
```

| 비교 축 | `setValue()` | `postValue()` |
| --- | --- | --- |
| **호출 스레드** | 메인만 | 모든 스레드 |
| **동기/비동기** | 동기, 반환 시 전달 완료 | 메인 Looper에 예약 |
| **관찰자 호출 시점** | 같은 프레임 | 메인이 큐를 처리한 뒤 (다음 프레임) |
| **연속 호출** | 전부 전달 | 처리 전 호출분은 **마지막 값으로 병합** |
| **적합한 상황** | 클릭·생명주기 콜백 등 이미 메인인 경우 | 백그라운드 스레드에서 결과 전달 |

### 6. 주의할 동작 두 가지

**(1) 순서 역전**

```kotlin
liveData.postValue("a")
liveData.value = "b" // setvalue
// 최종 값 "a" — "b"가 먼저 반영되고, 나중에 큐의 Runnable이 "a"로 덮어씀
```

**(2) 병합으로 중간 상태 유실**

```kotlin
thread {
    _state.postValue(Loading)          // ① 예약
    val r = repository.load()          // 빨리 끝나면
    _state.postValue(Success(r))       // ② 메인이 ①을 처리하기 전 → mPendingData 덮어씀, Loading 유실
}
```

"로딩이 가끔 안 보인다"는 버그의 전형적 원인입니다. 코루틴에서는 `withContext(IO)`로 작업만 보내고 **값 반영은 메인에서 `.value =`** 로 하면 순서와 중간 상태가 모두 보존됩니다.

---

## 실전 질문 답변 정리 ③

> LiveData의 한계는 무엇이며, 구성 변경 시 다시 트리거되지 않고 내비게이션 또는 토스트 메시지 표시와 같은 여러 UI 이벤트를 관찰해야 하는 경우에 어떻게 처리해야 하나요?
> 

---

### 7. 한계

| 한계 | 증상 | 원인 |
| --- | --- | --- |
| **상태 홀더이지 이벤트 채널이 아님** | 회전 후 토스트·네비게이션 재실행 | 새 관찰자 `mLastVersion = -1` → 마지막 값 재전달 |
| **중간 값 유실** | 비활성 중 3번 바뀌면 1번만 받음 | 값 하나만 보관, 큐 없음 |
| **메인 스레드 종속** | `map`/`switchMap` 변환이 메인에서 실행 → 무거우면 jank | 전달 경로가 전부 메인 |
| **연산자 빈약** | combine·debounce는 `MediatorLiveData` 수동 구현 | 설계상 "단순한 홀더" |
| **안드로이드 의존** | domain/data 레이어·JVM 테스트에 부적합 | `Lifecycle`·`ArchTaskExecutor` 의존 |
| **Nullability** | `value`가 `T?`, 초기값 없음 | Java 기반 API |

### 8. 왜 회전하면 토스트가 다시 뜨는가

```
1. _toast.value = "저장됨"         → mVersion = 0, 관찰자 A.mLastVersion = 0
2. 회전 → Activity DESTROYED       → A 자동 제거
3. 새 Activity observe()           → 관찰자 B, mLastVersion = -1
4. onStart → 활성 → considerNotify → -1 < 0 → onChanged("저장됨") 재호출
```

LiveData는 "최신 상태 복원"이라는 설계대로 동작한 것입니다. 문제는 **이벤트를 상태 홀더에 담았다**는 데 있습니다.

### 9. 대응 방법

| 방법 | 동작 | 한계 |
| --- | --- | --- |
| **① 소비 후 리셋** | 처리 후 `viewModel.onToastShown()` → `value = null` | 호출을 잊으면 재실행, null 보일러플레이트 |
| **② SingleLiveEvent** | `AtomicBoolean pending`으로 set 이후 첫 1회만 전달 | **관찰자 1명만** 받음 (누가 받을지 보장 없음) |
| **③ Event 래퍼** | `getContentIfNotHandled()` / `peekContent()` | 래핑 보일러플레이트. 2018년 Google 권장 |
| **④ Channel + `receiveAsFlow()`** | 수신자가 가져가야 소비, 미소비분 버퍼 보관 | 수신자가 끝내 없으면 처리 보장 없음 |
| **⑤ SharedFlow(replay=0)** | 브로드캐스트 | **구독자 없으면 즉시 유실** (회전 중 발행분 사라짐) |
| **⑥ 이벤트를 상태로 환원** | `uiState.userMessage`에 담고 처리 후 `userMessageShown()`으로 제거 | 보일러플레이트. **현재 Google 권장** |

**③ Event 래퍼**

```kotlin
open class Event<out T>(private val content: T) {
    var hasBeenHandled = false; private set
    fun getContentIfNotHandled(): T? = if (hasBeenHandled) null else { hasBeenHandled = true; content }
    fun peekContent(): T = content
}

// ViewModel
private val _navigate = MutableLiveData<Event<Long>>()
fun onItemClick(id: Long) { _navigate.value = Event(id) }

// Activity — 회전 후 재전달돼도 getContentIfNotHandled()가 null
viewModel.navigate.observe(this) { it.getContentIfNotHandled()?.let(::startDetail) }
```

**⑥ 상태로 환원**

```kotlin
data class UiState(val items: List<Item> = emptyList(), val userMessage: String? = null)

// ViewModel
fun save() = viewModelScope.launch { repository.save(); _uiState.update { it.copy(userMessage = "저장됨") } }
fun userMessageShown() { _uiState.update { it.copy(userMessage = null) } }

// UI
state.userMessage?.let { toast(it); viewModel.userMessageShown() }
```

공식 문서의 입장은 *"ViewModel events should always result in a UI state update"* 입니다. Channel·SharedFlow 기반 일회성 이벤트는 **생산자(ViewModel)가 소비자(UI)보다 오래 살 때 전달·처리를 보장하지 못하기** 때문입니다. 상태로 모델링하면 UI가 다시 만들어질 때 상태에서 복원되고, 처리 완료도 ViewModel이 명시적으로 알게 됩니다.

<aside>
💡

**답변 흐름**: 상태 홀더라 sticky(버전 메커니즘) → 이벤트에 쓰면 회전 시 재실행 → SingleLiveEvent·Event 래퍼와 각 한계 → 현재 권장은 이벤트를 상태로 환원.

</aside>

---

### 10. 변환과 병합 — `map` / `switchMap` / `distinctUntilChanged` / `MediatorLiveData`

세 변환 함수는 모두 내부에서 `MediatorLiveData`를 만들어 반환합니다. lifecycle 2.6.0부터 `Transformations.map()` 정적 호출은 deprecated 되고 **확장 함수**로 바뀌었습니다.

| 함수 | 시그니처 | 용도 | 주의 |
| --- | --- | --- | --- |
| `map` | `LiveData<X>.map { x -> Y }` | 값 → 값. 포맷팅, 필드 추출 | 변환 함수가 **메인 스레드**에서 실행. 무거운 연산 금지 |
| `switchMap` | `LiveData<X>.switchMap { x -> LiveData<Y> }` | 값 → **새 LiveData**. 입력이 바뀌면 이전 소스를 자동 해제하고 새 소스를 구독 | Room·Repository가 돌려주는 LiveData를 "입력에 따라 갈아끼울" 때 |
| `distinctUntilChanged` | `LiveData<X>.distinctUntilChanged()` | 같은 값 재통지 차단 (`equals`) | LiveData는 기본이 버전 비교라 필요 |

```kotlin
// map: 사용자 선택이 바뀌면 그 사용자의 일기 목록을 "값으로" 계산 (동기·가벼운 작업만)
val diaries: LiveData<List<Diary>> = selectedPlant.map { repo.cachedDiariesOf(it.id) }

// switchMap: 입력이 바뀔 때마다 DB 쿼리 LiveData 자체를 교체 (Room 연동의 정석)
val diaries: LiveData<List<Diary>> = selectedPlant.switchMap { dao.diariesOf(it.id) }   // dao가 LiveData 반환
```

`map`으로 끝낼 수 있는데 UI에서 "A를 관찰하다가 바뀌면 B를 다시 요청"하는 코드를 쓰면, Activity ↔ ViewModel을 두 번 왕복하는 구조가 됩니다. 변환을 ViewModel 안으로 당겨 오면 Activity는 결과 하나만 관찰합니다.

**`MediatorLiveData` — 여러 소스를 하나로**

```kotlin
val merged = MediatorLiveData<List<Diary>>().apply {
    addSource(localDiaries)  { value = it }       // 둘 중 어느 쪽이 바뀌어도 트리거
    addSource(remoteDiaries) { value = it }
}
```

`addSource(source, observer)`는 `MediatorLiveData`가 **활성일 때만** 소스를 구독하고 비활성이 되면 해제합니다. 즉 병합된 LiveData도 생명주기 인식이 그대로 유지됩니다. `combine`처럼 두 값을 합쳐야 하면 각 소스의 최신 값을 필드에 보관하고 둘 다 준비됐을 때 `value`를 설정하는 식으로 직접 씁니다. 이 보일러플레이트가 Flow의 `combine` 한 줄과 가장 크게 대비되는 지점입니다.

---

### 11. LiveData ↔ Flow 상호 변환

Room·Repository는 Flow를 반환하고 화면은 LiveData로 받는 혼합 구조가 흔합니다. 변환 함수의 **타임아웃 동작**이 면접 포인트입니다.

```kotlin
val user: LiveData<User> = repository.userFlow().asLiveData()   // timeoutInMs 기본 5000
val userFlow: Flow<User> = userLiveData.asFlow()                 // observeForever + callbackFlow
```

| 함수 | 동작 | 포인트 |
| --- | --- | --- |
| `Flow.asLiveData(timeoutInMs = 5000)` | `onActive`에서 수집 시작, `onInactive` 후 **5초 뒤** 수집 취소 | 회전(수백 ms)에는 끊기지 않고, 홈으로 나가면 5초 뒤 정리. `StateFlow`를 변환하면 현재 값을 초기값으로 즉시 set |
| `LiveData.asFlow()` | `observeForever`로 구독, 수집 취소 시 `removeObserver` | **conflated**: 느린 수집자는 중간 값을 건너뛰고 최신 값만 받음 |
| `stateIn(scope, WhileSubscribed(5000), initial)` | Flow 세계에서 `asLiveData`에 해당 | 구독자 0명 후 5초 뒤 업스트림 취소. 숫자가 같은 이유는 **같은 문제(회전 생존)를 푸는 것**이기 때문 |

**코루틴 안에서 값을 반영할 때의 선택**

| 상황 | 선택 | 이유 |
| --- | --- | --- |
| `viewModelScope.launch { }` 본문 | `.value =` | `viewModelScope`는 `Dispatchers.Main.immediate` |
| `withContext(Dispatchers.IO) { }` 안 | `postValue` 또는 IO 블록을 **결과만 반환**하게 두고 밖에서 `.value =` | 후자가 순서·중간 상태를 보존 (§6 병합 함정 회피) |
| `liveData { }` 빌더 | `emit()` | 내부에서 메인 디스패처로 전환해 `setValue` 호출. `emitSource()`로 다른 LiveData를 이어붙일 수 있음 |

---

### 참고 자료

- [LiveData 개요 — Android Developers](https://developer.android.com/topic/libraries/architecture/livedata)
- [LiveData.java 소스 — androidx](https://github.com/androidx/androidx/blob/androidx-main/lifecycle/lifecycle-livedata-core/src/main/java/androidx/lifecycle/LiveData.java)
- [UI 이벤트 — Android Developers](https://developer.android.com/topic/architecture/ui-layer/events)
- [LiveData with SnackBar, Navigation and other events (the SingleLiveEvent case) — Jose Alcérreca](https://medium.com/androiddevelopers/livedata-with-snackbar-navigation-and-other-events-the-singleliveevent-case-ac2622673150)
- [ViewModel: One-off event antipatterns — Manuel Vivo](https://medium.com/androiddevelopers/viewmodel-one-off-event-antipatterns-16a1da869b95)
- [SingleLiveEvent.kt — skydoves gist](https://gist.github.com/skydoves/60f83bf678803e3b65742d541aba935f)
- [Migrating from LiveData to Kotlin's Flow — Jose Alcérreca](https://medium.com/androiddevelopers/migrating-from-livedata-to-kotlins-flow-379292f419fb)
- [LiveData beyond the ViewModel (Transformations · MediatorLiveData) — Jose Alcérreca](https://medium.com/androiddevelopers/livedata-beyond-the-viewmodel-reactive-patterns-using-transformations-and-mediatorlivedata-fda520ba00b7)


### 관련 질문
- [[Q53] Flow와 LiveData 비교](https://github.com/android-afterhours/2026-android-tech-book-study/issues/153)