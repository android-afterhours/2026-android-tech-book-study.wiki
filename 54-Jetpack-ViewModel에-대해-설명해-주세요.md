<h1>Q54</h1>
<blockquote>
<p>Jetpack ViewModel에 대해 설명해 주세요.</p>
</blockquote>


---

### 1. ViewModel의 위치 — 화면보다 오래 사는 UI 상태 홀더

Jetpack ViewModel은 **UI 관련 상태를 생명주기를 인식하며 보관하는 컴포넌트**입니다. 핵심 가치는 하나입니다. Activity/Fragment는 회전 한 번에 파괴·재생성되지만, **ViewModel은 그 사이를 살아남아 같은 인스턴스를 돌려줍니다.**

```
Activity   onCreate ── onStart ── onResume ── 회전 ── onDestroy │ onCreate ── ... ── finish ── onDestroy
                                                             │  (재생성)
ViewModel  ┣━━━━━━━━━━━━━━━━━━━━━━━ 같은 인스턴스 유지 ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┫ onCleared()
```

| 특징 | 내용 |
| --- | --- |
| **생명주기 인식** | `ViewModelStoreOwner`(Activity·Fragment·NavBackStackEntry)에 스코프가 묶이고, 소유자가 영구 소멸될 때 함께 정리 |
| **구성 변경 생존** | 회전·언어 변경·다크모드 전환에도 재생성되지 않아 데이터 재로드 불필요 |
| **관심사 분리** | UI 로직(그리기)과 비즈니스 로직(상태 계산)을 분리. UI는 관찰만 함 |

```kotlin
data class DiceUiState(val first: Int? = null, val second: Int? = null, val rolls: Int = 0)

class DiceRollViewModel : ViewModel() {
    private val _uiState = MutableStateFlow(DiceUiState())
    val uiState: StateFlow<DiceUiState> = _uiState.asStateFlow()

    fun rollDice() = _uiState.update {
        it.copy(first = Random.nextInt(1, 7), second = Random.nextInt(1, 7), rolls = it.rolls + 1)
    }
}

class DiceRollActivity : AppCompatActivity() {
    private val viewModel: DiceRollViewModel by viewModels()   // 재생성된 Activity도 같은 인스턴스를 받음
}
```

---

### 2. 내부 구조 — ViewModel은 어디에 저장되고 어떻게 살아남는가

"구성 변경에도 유지된다"를 한 문장으로 끝내면 변별력이 없습니다. **누가 들고 있다가 누구에게 넘기는지**가 답의 핵심입니다.

**(1) `ViewModelStore` — 키 → ViewModel 맵**

```kotlin
public open class ViewModelStore {
    private val map = mutableMapOf<String, ViewModel>()
    public fun put(key: String, viewModel: ViewModel) {
        map.put(key, viewModel)?.clear()      // 같은 키에 새로 넣으면 이전 것은 정리
    }
    public operator fun get(key: String): ViewModel? = map[key]
    public fun clear() {                      // 소유자 영구 소멸 시
        for (vm in map.values) vm.clear()     // 각 ViewModel의 onCleared() 호출
        map.clear()
    }
}
```

기본 키는 `"androidx.lifecycle.ViewModelProvider.DefaultKey:" + 클래스 canonicalName`입니다. 그래서 **같은 소유자에게 같은 클래스를 요청하면 항상 같은 인스턴스**가 나옵니다. `activityViewModels()`로 두 Fragment가 하나의 ViewModel을 공유하는 것도 이 규칙 때문입니다. 둘 다 Activity의 Store에 같은 키로 조회하므로 같은 인스턴스를 받습니다(실전 ② §4). 반대로 한 소유자 안에 같은 타입의 ViewModel을 두 개 두려면 `ViewModelProvider(owner)["second", VM::class.java]`나 Compose의 `hiltViewModel(key = "second")`처럼 키를 직접 지정해야 합니다.

**(2) `ComponentActivity` — `onRetainNonConfigurationInstance()`로 Store를 통째로 넘긴다**

```kotlin
// androidx.activity.ComponentActivity (요약)
final override fun onRetainNonConfigurationInstance(): Any? {
    val nci = NonConfigurationInstances()
    nci.viewModelStore = _viewModelStore ?: (lastNonConfigurationInstance as? NonConfigurationInstances)?.viewModelStore
    return nci                                         // ① 구성 변경 직전, 시스템이 이 객체를 보관
}

private fun ensureViewModelStore() {
    if (_viewModelStore == null) {
        _viewModelStore = (lastNonConfigurationInstance as? NonConfigurationInstances)?.viewModelStore
            ?: ViewModelStore()                        // ② 새 Activity가 이전 Store를 이어받음
    }
}

init {
    lifecycle.addObserver(LifecycleEventObserver { _, event ->
        if (event == Lifecycle.Event.ON_DESTROY && !isChangingConfigurations) {
            viewModelStore.clear()                     // ③ 구성 변경이 아닌 진짜 종료일 때만 정리
        }
    })
}
```

즉 ViewModel이 스스로 살아남는 것이 아니라, **Activity가 파괴되기 직전에 `ViewModelStore`를 프레임워크의 `NonConfigurationInstances`에 실어 보내고, 새 Activity가 그것을 꺼내 쓰는 것**입니다. 이 경로는 `Activity.onRetainNonConfigurationInstance()`라는 오래된 API 위에 얹혀 있고, 직렬화가 전혀 없는 **메모리 내 객체 전달**입니다.

**(3) Fragment — 자기 Store가 아니라 `FragmentManager`에 맡긴다**

```java
// androidx.fragment.app.Fragment
public ViewModelStore getViewModelStore() {
    return mFragmentManager.getViewModelStore(this);   // FragmentManagerViewModel이 mWho(UUID) 키로 보관
}
```

`FragmentManagerViewModel`은 **그 자체가 Activity의 `ViewModelStore`에 저장된 ViewModel**입니다. Fragment별 Store는 그 안의 `HashMap<String, ViewModelStore>`에 들어 있으므로, Fragment의 ViewModel도 결국 Activity의 Store 체인에 매달려 같은 경로로 살아남습니다.

**(4) 정리 순서 — `clear()`와 `viewModelScope`**

`viewModelScope`는 `Dispatchers.Main.immediate + SupervisorJob()`으로 만들어져 ViewModel에 `AutoCloseable`로 등록됩니다. `clear()`는 ① 키 있는 Closeable → ② 생성자로 넘긴 Closeable → ③ 키 없는 Closeable → ④ `onCleared()` 순서로 호출하므로, **`onCleared()`가 불리는 시점에는 코루틴이 이미 취소되어 있습니다.**

---

## 실전 질문 답변 정리 ①

> ViewModel은 구성 변경 시 데이터를 어떻게 유지하며, onSaveInstanceState()를 사용하여 상태를 저장하는 것과 어떻게 다른가요?
> 

---

### 3. 두 경로의 차이 — 메모리 전달 vs 직렬화 보관

| 비교 축 | ViewModel | `onSaveInstanceState()` / `SavedStateHandle` | 영구 저장소 (DB·DataStore) |
| --- | --- | --- | --- |
| **저장 위치** | 앱 프로세스 메모리 (`ViewModelStore`) | `Bundle`로 직렬화 → **시스템 프로세스**가 보관 | 디스크·네트워크 |
| **구성 변경 생존** | ✅ | ✅ | ✅ |
| **시스템 프로세스 종료 생존** | ❌ | ✅ | ✅ |
| **사용자가 `finish()`·완전 종료** | ❌ | ❌ | ✅ |
| **데이터 제한** | 복잡한 객체 OK, 메모리 한도 | 원시 타입·작은 객체만 (Binder 트랜잭션 한도 약 1MB 공유) | 디스크 용량 |
| **읽기/쓰기 비용** | 빠름 (메모리 참조) | 느림 (직렬화·역직렬화) | 느림 (I/O) |

([UI 상태 저장 — Android Developers](https://developer.android.com/topic/libraries/architecture/saving-states))

**메커니즘 차이의 본질**

- ViewModel은 2절 (2)처럼 **객체 참조를 그대로 다음 Activity에 넘깁니다.** 직렬화가 없으니 빠르고 어떤 타입이든 담지만, 프로세스가 죽으면 메모리와 함께 사라집니다.
- `onSaveInstanceState()`는 **Bundle을 시스템 서버(ActivityManager)에 보내 둡니다.** 앱 프로세스가 메모리 부족으로 죽어도 시스템이 들고 있다가 `onCreate(savedInstanceState)`로 돌려줍니다. 대신 Parcelable로 직렬화 가능한 작은 데이터만 가능합니다.

**`SavedStateHandle` — ViewModel 안에서 저장 상태(Bundle)에 접근하는 API**

```kotlin
class SearchViewModel(private val savedStateHandle: SavedStateHandle) : ViewModel() {
    val query: StateFlow<String> = savedStateHandle.getStateFlow("query", "")   // 프로세스 종료 후에도 복원
    private val _results = MutableStateFlow<List<Item>>(emptyList())            // 복잡한 결과는 메모리에만

    fun onQueryChanged(q: String) { savedStateHandle["query"] = q }
}
```

`by viewModels()`는 기본 팩토리로 `SavedStateHandle`을 주입합니다. 내부적으로 Activity의 `SavedStateRegistry`에 연결되어, `onSaveInstanceState` 시점에 핸들의 내용이 Bundle에 함께 저장됩니다.

<aside>
⚠️

**"ViewModel을 쓰니까 `onSaveInstanceState`는 필요 없다"는 오답입니다.** 둘은 대체 관계가 아니라 **보완 관계**입니다. 복잡한 객체·리스트는 ViewModel에, 그것을 다시 만들 수 있는 ID·검색어·스크롤 위치 같은 작은 값은 `SavedStateHandle`에 두고, 프로세스 종료 후에는 ID로 다시 로드하는 구조가 정석입니다. 개발자 옵션 "활동 유지 안함(Don't keep activities)"으로 프로세스 종료 시나리오를 재현할 수 있습니다.

</aside>

---

## 실전 질문 답변 정리 ②

> ViewModelStoreOwner의 목적은 무엇이며, 동일한 Activity 내의 여러 Fragment 간에 ViewModel을 어떻게 공유할 수 있나요?
> 

---

### 4. ViewModelStoreOwner — "스코프가 곧 수명"

```kotlin
public interface ViewModelStoreOwner {
    public val viewModelStore: ViewModelStore     // 메서드는 이것 하나
}
```

역할은 **ViewModel의 수명 범위를 정의하는 것**입니다. `ViewModelProvider(owner)[VM::class]`에서 어떤 `owner`를 넘기느냐가 곧 "이 ViewModel이 언제까지 살고, 누구와 인스턴스를 공유하는가"를 결정합니다.

| 소유자 | 수명 | 얻는 방법 |
| --- | --- | --- |
| `ComponentActivity` | Activity가 `finish()`될 때까지 | `by viewModels()` (Activity 안) |
| `Fragment` | Fragment가 영구 제거될 때까지 | `by viewModels()` (Fragment 안) |
| 부모 Fragment | 부모가 제거될 때까지 | `by viewModels({ requireParentFragment() })` |
| Activity (Fragment에서) | Activity와 동일 | `by activityViewModels()` |
| `NavBackStackEntry` (내비게이션 그래프) | 해당 그래프가 백스택에서 빠질 때까지 | `by navGraphViewModels(R.id.checkout_graph)` |
| 커스텀 | 직접 정의 | `ViewModelStoreOwner` 구현 (복원 처리가 까다로워 비권장) |

**Fragment 간 공유 — 같은 소유자에게 같은 키로 요청하면 같은 인스턴스**

```kotlin
class SharedViewModel : ViewModel() {
    private val _selected = MutableStateFlow<Item?>(null)
    val selected: StateFlow<Item?> = _selected.asStateFlow()
    fun select(item: Item) { _selected.value = item }
}

class ListFragment : Fragment() {
    private val shared: SharedViewModel by activityViewModels()      // 소유자 = requireActivity()
    // itemSelector.setOnClickListener { shared.select(it) }
}

class DetailFragment : Fragment() {
    private val shared: SharedViewModel by activityViewModels()      // 같은 소유자·같은 키 → 같은 인스턴스
    // repeatOnLifecycle(STARTED) { shared.selected.collect { render(it) } }
}
```

`activityViewModels()`의 구현은 단순합니다. `ownerProducer`를 `{ requireActivity().viewModelStore }`로 고정한 `viewModels()`입니다. 두 Fragment가 **Activity의 Store에서 같은 기본 키**를 조회하므로 한 인스턴스를 공유하게 됩니다.

| 이 방식의 이점 | 이유 |
| --- | --- |
| Activity가 통신에 관여하지 않음 | Activity는 Store를 제공할 뿐, 어떤 데이터가 오가는지 모름 |
| Fragment끼리 서로를 몰라도 됨 | `SharedViewModel`만 알면 됨. 한쪽이 사라져도 다른 쪽은 정상 동작 |
| 각 Fragment의 생명주기가 독립 | 한 Fragment가 교체돼도 공유 상태는 Activity 수명 동안 유지 |

<aside>
⚠️

**`activityViewModels()` 남용 주의.** Activity 수명 전체 동안 메모리를 점유하고, 화면 흐름이 끝나도 상태가 남아 다음 진입 시 **이전 상태가 그대로 보이는 버그**가 생깁니다. 여러 화면이 하나의 흐름 동안만 상태를 공유해야 한다면 `navGraphViewModels()`로 중첩 그래프에 스코프를 묶습니다. 흐름이 끝나 그래프가 백스택에서 빠지면 자동으로 `onCleared()` 됩니다.

</aside>

---

## 실전 질문 답변 정리 ③

> UI 상태 관리를 위해 ViewModel 내에서 StateFlow 또는 LiveData를 사용하는 것의 장점과 잠재적인 단점은 무엇인가요?
> 

---

### 5. StateFlow vs LiveData — ViewModel 안에서의 선택

두 가지 모두 "UI는 관찰만 하고 ViewModel이 상태를 소유한다"는 구조를 만들고, 구성 변경 후 새 관찰자에게 최신 값을 자동으로 전달합니다. 차이는 **생명주기 책임이 어디에 있는가**와 **Kotlin 친화성**에 있습니다.

| 비교 축 | StateFlow | LiveData |
| --- | --- | --- |
| **생명주기 인식** | ❌ 없음. UI에서 `repeatOnLifecycle(STARTED)` 필수 | ✅ `observe(owner)`에 결합, 자동 해제 |
| **초기값·Null** | 초기값 필수, non-null 보장 | 초기값 없는 상태 존재, `value`가 `T?` |
| **같은 값 재통지** | `equals` 비교로 **억제** (`distinctUntilChanged` 내장) | 버전 비교라 재통지 → 직접 `distinctUntilChanged()` |
| **원자적 갱신** | `update { it.copy(...) }` (CAS) | `value = value?.copy(...)` (메인 스레드 전제) |
| **연산자** | `map`, `combine`, `flatMapLatest`, `debounce` 등 Flow 전체 | `map`, `switchMap`, `distinctUntilChanged` |
| **스레드** | 어느 스레드에서든 `value` 설정 가능 | `setValue`는 메인, 아니면 `postValue` |
| **플랫폼 의존** | 순수 Kotlin. JVM 단위 테스트·KMP 가능 | `androidx.lifecycle`. 테스트에 `InstantTaskExecutorRule` |
| **DataBinding** | 지원 (AGP 7.0+) | 지원 |
| **Java 호출** | 불편 (suspend·Flow) | 자연스러움 |

**StateFlow의 장점**은 non-null 초기값, 값 비교에 의한 불필요한 recomposition·렌더링 억제, 그리고 `combine` 같은 연산자로 여러 소스를 하나의 `UiState`로 합치기 쉽다는 점입니다. **단점**은 UI 쪽에서 생명주기 처리를 매번 올바르게 써야 하고, `stateIn(viewModelScope, WhileSubscribed(5000), initial)` 같은 설정 지식이 필요하며, 같은 값을 무시하므로 **이벤트 용도로는 쓸 수 없다**는 점입니다.

**LiveData의 장점**은 구독 자체가 생명주기에 묶여 **실수할 여지가 적다**는 점과 단순함입니다. **단점**은 메인 스레드 종속, nullable, 빈약한 연산자, 안드로이드 의존으로 domain/data 레이어에 두기 어렵다는 점입니다.

```kotlin
// StateFlow: 여러 소스를 하나의 UiState로 합치는 전형
val uiState: StateFlow<HomeUiState> =
    combine(repository.user, repository.notifications) { user, noti -> HomeUiState(user, noti) }
        .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), HomeUiState())
```

<aside>
💡

**면접 답변 기준**: "새 코드는 StateFlow, 다만 LiveData가 deprecated라서가 아니라 Kotlin 연산자·non-null·테스트 용이성 때문"이라고 답하는 것이 정확합니다. Q53에서 본 것처럼 책 저자는 LiveData deprecated 주장을 명확히 틀렸다고 봅니다. `WhileSubscribed(5000)`의 5초는 `Flow.asLiveData()`의 기본 타임아웃과 같은 값으로, **회전 중 업스트림이 끊기지 않게 하는 목적**이 동일합니다.

</aside>

---

### 6. Jetpack ViewModel vs MVVM의 ViewModel (Pro Tips)

이름이 같아서 자주 혼동되지만 **출발점이 다릅니다.**

| 비교 축 | Jetpack ViewModel | MVVM(Microsoft) ViewModel |
| --- | --- | --- |
| **정의** | 생명주기를 인식하는 **UI 상태 홀더** 클래스 | View와 Model 사이의 **중개자 역할** |
| **핵심 관심사** | 구성 변경 생존, 스코프 관리 | View가 바인딩할 속성·명령 제공, 변경 알림 |
| **바인딩** | 포함하지 않음 | 패턴의 전제 (DataBinding, INotifyPropertyChanged) |
| **그 자체로 MVVM인가** | ❌ 상태 홀더일 뿐 | 패턴의 구성 요소 |

Jetpack ViewModel을 상속했다고 MVVM이 되는 것은 아닙니다. MVVM의 본래 의도(View가 ViewModel의 데이터에 **수동적으로 반응**)를 충족하려면 XML에서는 DataBinding, Compose에서는 State 직접 관찰 같은 **바인딩 메커니즘이 추가로** 필요합니다. 반대로 바인딩 없이 ViewModel의 값을 Activity가 직접 꺼내 쓰면, Jetpack ViewModel을 써도 구조적으로는 MVC에 가깝습니다. ([UI 레이어 상태 홀더 — Android Developers](https://developer.android.com/topic/architecture/ui-layer/stateholders))

<aside>
💡

**ViewModel에서 하지 말아야 할 것 3가지**: ① Activity·View·Context를 필드로 보관하지 않는다 (회전 후 죽은 Activity를 붙잡아 누수. Application이 필요하면 `AndroidViewModel`). ② ViewModel이 다른 ViewModel을 참조하지 않는다. ③ 생성자에 Fragment 인자를 직접 넣지 않고 `SavedStateHandle`로 받는다.

</aside>

---

### 7. ViewModel은 어떻게 만들어지는가 — `ViewModelProvider` · `Factory` · `CreationExtras`

`by viewModels()`는 지연 프로퍼티일 뿐이고, 실제 생성은 **`ViewModelProvider(owner, factory, extras)[key, VM::class]`** 한 줄로 수렴합니다.

```
ViewModelProvider.get(key, modelClass)
   ├─ store[key]가 있으면 → 그대로 반환                          (회전 후 재사용 경로)
   └─ 없으면 → factory.create(modelClass, extras) → store.put(key, vm)
```

| 요소 | 역할 |
| --- | --- |
| **`ViewModelProvider.Factory`** | 생성자 인자를 어떻게 채울지. 기본 팩토리는 인자 없는 생성자, `Application`, `SavedStateHandle` 조합을 처리 |
| **`CreationExtras`** | 팩토리에 넘기는 키-값 묶음. `APPLICATION_KEY`, `SAVED_STATE_REGISTRY_OWNER_KEY`, `VIEW_MODEL_STORE_OWNER_KEY`, `DEFAULT_ARGS_KEY`(Fragment arguments / Intent extras) |
| **`HasDefaultViewModelProviderFactory`** | Activity·Fragment가 구현. 팩토리를 안 넘기면 여기서 기본 팩토리와 기본 extras를 가져옴 |

```kotlin
// 팩토리를 직접 쓰는 경우 — lifecycle 2.5+ DSL
val factory = viewModelFactory {
    initializer {
        DetailViewModel(
            savedStateHandle = createSavedStateHandle(),                    // extras에서 SavedStateHandle 생성
            repo = (this[APPLICATION_KEY] as MyApp).container.repo,
        )
    }
}
private val viewModel: DetailViewModel by viewModels { factory }
```

Hilt는 이 자리를 `HiltViewModelFactory`로 바꿔 끼웁니다. `@AndroidEntryPoint`가 `defaultViewModelProviderFactory`를 오버라이드하므로 `by viewModels()`만 써도 `@HiltViewModel`의 `@Inject constructor`가 채워집니다. **`SavedStateHandle`이 "기본 바인딩"인 이유**도 같은 경로입니다. 팩토리가 `createSavedStateHandle(extras)`로 만들어 넣어 줍니다.

`AndroidViewModel(application)`은 `Application`을 생성자로 받는 변형입니다. 리소스·시스템 서비스가 필요할 때 쓰되, Activity `Context`는 절대 보관하지 않습니다.

---

### 8. ViewModel 안의 작업과 정리 — `viewModelScope` · `onCleared` · 초기 로딩 위치

| 항목 | 내용 |
| --- | --- |
| **`viewModelScope`** | `Dispatchers.Main.immediate + SupervisorJob`. 자식 하나가 실패해도 다른 자식은 계속. `clear()` 시 취소됨 |
| **`onCleared()`** | 소유자가 영구 소멸될 때 1회. 코루틴은 이미 취소된 뒤이므로 여기서는 리스너 해제, DB 커서 닫기 등 **코루틴 외** 리소스만 |
| **`addCloseable()`** | `AutoCloseable`을 등록하면 `onCleared()` 직전에 자동 `close()`. 직접 `onCleared`를 오버라이드하지 않아도 됨 |
| **초기 로딩 위치** | `init { load() }`가 가장 단순하고 회전에도 한 번만 실행됨. 단, 생성 시점에 네트워크를 타므로 테스트·미리보기에서 부작용이 생김. Compose에서는 `LaunchedEffect`보다 `init` 또는 `stateIn(WhileSubscribed)`으로 **구독 시점에** 시작하는 편이 권장 (Q66) |

```kotlin
class HomeViewModel(repo: Repo) : ViewModel() {
    // 구독자가 생길 때 시작하고, 회전은 5초 안에 끝나므로 재시작 없음
    val uiState: StateFlow<HomeUiState> = repo.observeHome()
        .map { HomeUiState.Success(it) }
        .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), HomeUiState.Loading)
}
```

**단위 테스트**는 `Dispatchers.setMain(UnconfinedTestDispatcher())`로 `Main.immediate`를 대체하는 `MainDispatcherRule`이 필요합니다. 안드로이드 의존이 `SavedStateHandle` 정도뿐이라 JVM에서 바로 돌릴 수 있는 것이 ViewModel을 상태 홀더로 유지해야 하는 실질적 이유입니다.

---

### 참고 자료

- [ViewModel 개요 — Android Developers](https://developer.android.com/topic/libraries/architecture/viewmodel)
- [UI 상태 저장 — Android Developers](https://developer.android.com/topic/libraries/architecture/saving-states)
- [ViewModel API 치트 시트](https://developer.android.com/topic/libraries/architecture/viewmodel/viewmodel-cheatsheet)
- [UI 레이어 상태 홀더 — Android Developers](https://developer.android.com/topic/architecture/ui-layer/stateholders)
- [ComponentActivity.kt 소스 — androidx](https://github.com/androidx/androidx/blob/androidx-main/activity/activity/src/main/java/androidx/activity/ComponentActivity.kt)
- [FragmentManagerViewModel.java 소스 — androidx](https://github.com/androidx/androidx/blob/androidx-main/fragment/fragment/src/main/java/androidx/fragment/app/FragmentManagerViewModel.java)
- [ViewModel 팩토리와 CreationExtras — Android Developers](https://developer.android.com/topic/libraries/architecture/viewmodel/viewmodel-factories)

### 관련 질문 

- [[Q54] 비정상 종료에서 ViewModel의 onCleared() 함수](https://github.com/android-afterhours/2026-android-tech-book-study/issues/154)
- [[Q54] onCleared에서 리소스 정리 방식 vs AutoCloseable](https://github.com/android-afterhours/2026-android-tech-book-study/issues/155)
- [[Q54] Dagger 어노테이션에 기존 Java 스펙을 활용한 이유](https://github.com/android-afterhours/2026-android-tech-book-study/issues/157)



