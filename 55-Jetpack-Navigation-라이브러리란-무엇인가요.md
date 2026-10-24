<h1>Q55</h1>
<blockquote>
<p>Jetpack Navigation 라이브러리란 무엇인가요?</p>
</blockquote>


---

### 1. Navigation의 위치 — "어디로 갈지"는 선언하고, "어떻게 쌓이는지"는 라이브러리가 관리

Jetpack Navigation은 **화면 간 이동과 백스택 관리를 표준화한 프레임워크**입니다. 핵심 약속은 하나입니다. 개발자는 목적지와 이동 경로를 **선언**하고, 백스택을 쌓고 빼는 일·인자 전달·딥링크·전환 애니메이션은 라이브러리가 **일관되게** 처리합니다.

```
NavGraph (XML 또는 Kotlin DSL) ── "어떤 화면들이 있고 어떻게 연결되는가"
        │
NavHost (NavHostFragment / NavHost composable) ── 현재 목적지를 그리는 컨테이너
        │
NavController ── 백스택(ArrayDeque<NavBackStackEntry>)을 들고 navigate / popBackStack 수행
```

| 구성 요소 | 역할 |
| --- | --- |
| **NavGraph** | 목적지(destination)와 액션(action)의 집합. XML 리소스 또는 Kotlin DSL |
| **NavHost** | 그래프의 컨테이너. Fragment는 `NavHostFragment`, Compose는 `NavHost` composable |
| **NavController** | 백스택 소유자. 모든 이동 명령의 주체. NavHost마다 하나 |
| **Destination / Action** | 화면 하나 / 화면 사이의 이동 규칙(목적지·인자·NavOptions) |
| **Safe Args** | XML `<argument>`에서 타입 안전한 Directions·Args 클래스를 생성하는 Gradle 플러그인 |
| **Deep Link** | `<deepLink app:uri="https://example.com/details/{itemId}"/>`로 외부 진입을 목적지에 매핑 |

```xml
<navigation app:startDestination="@id/homeFragment">
    <fragment android:id="@+id/homeFragment" android:name="com.example.HomeFragment">
        <action android:id="@+id/action_home_to_details" app:destination="@id/detailsFragment" />
    </fragment>
    <fragment android:id="@+id/detailsFragment" android:name="com.example.DetailsFragment">
        <argument android:name="itemId" app:argType="integer" />
    </fragment>
</navigation>
```

```kotlin
val navController = (supportFragmentManager.findFragmentById(R.id.nav_host) as NavHostFragment).navController
navController.navigate(R.id.action_home_to_details)
```

---

### 2. 내부 구조 — 백스택에는 화면이 아니라 NavBackStackEntry가 쌓인다

면접에서 변별력이 생기는 지점은 **백스택에 무엇이 쌓이는가**입니다.

- `NavController`는 내부에 `ArrayDeque<NavBackStackEntry>`를 가집니다. Fragment나 Composable 인스턴스가 쌓이는 것이 아니라 **목적지 + 인자 + 고유 id(UUID)** 를 담은 엔트리가 쌓입니다. 화면에는 맨 위 엔트리 하나만 그려지고, 나머지는 데이터로만 남아 있다가 pop 되면 다시 그려집니다.
- `NavBackStackEntry`는 **`ViewModelStoreOwner`·`LifecycleOwner`·`SavedStateRegistryOwner`를 모두 구현**합니다. 즉 엔트리마다 자기만의 `ViewModelStore`와 저장 상태가 있습니다. `hiltViewModel()`·`navGraphViewModels()`가 "목적지가 백스택에 있는 동안만 사는 ViewModel"을 만들 수 있는 근거입니다 (Q54 §4).
- 중첩 그래프를 쓰면 **그래프 자체도 엔트리로 스택에 들어갑니다.** `checkoutGraph` 엔트리 위에 `address` 엔트리가 올라가는 식이라, 그래프 엔트리를 소유자로 삼으면 흐름 단위 ViewModel 공유가 됩니다.
- **Activity 백스택과는 완전히 별개**입니다. Activity 스택은 OS가 관리하는 태스크이고, Nav 백스택은 한 Activity 안의 `NavController`가 자체 관리합니다.

<aside>
💡

`NavHost`를 중첩하면 `NavController`도 그만큼 생깁니다. route는 자기가 등록된 NavHost의 NavController만 다룰 수 있으므로, 자식 NavController로 부모 route에 `navigate()`하면 `IllegalArgumentException`이 납니다. 공식 `navigation(route) { }` DSL로 중첩 그래프를 만들면 **NavController 하나**가 모든 엔트리를 평평하게 관리해 이 문제가 없습니다.

</aside>

---

## 실전 질문 답변 정리 ①

> Jetpack Navigation 라이브러리는 백 스택을 어떻게 처리하고, NavController로 어떻게 백스택을 조작할 수 있나요?
> 

---

### 3. 기본 연산

| 연산 | 동작 | 반환 |
| --- | --- | --- |
| `navigate(id / route / directions)` | 엔트리 push. 등록되지 않은 route면 `IllegalArgumentException` | - |
| `popBackStack()` | 맨 위 엔트리 pop | `Boolean` (더 뺄 것이 없으면 false) |
| `popBackStack(destId, inclusive)` | 지정 목적지까지 pop. `inclusive = true`면 그 목적지도 제거 | `Boolean` |
| `navigateUp()` | "위로" 이동. 평소엔 `popBackStack()`과 같지만 **딥링크 진입 시 달라짐** (5절) | `Boolean` |
| `currentBackStackEntry` / `previousBackStackEntry` | 현재·이전 엔트리 조회. `previous == null`이면 "뒤로 갈 곳 없음" | - |

<aside>
⚠️

`popBackStack()`이 false를 돌려줬다는 것은 **마지막 엔트리까지 뺐다**는 뜻이고, 공식 문서대로 "사용자에게 빈 화면만 보입니다." 이 경우 다른 곳으로 `navigate()`하거나 Activity를 `finish()`해야 합니다. 보통 `if (!navController.navigateUp()) finish()` 형태로 처리합니다.

</aside>

### 4. NavOptions — popUpTo · launchSingleTop · saveState · restoreState

```kotlin
navController.navigate(route) {
    popUpTo(navController.graph.startDestinationId) { saveState = true; inclusive = false }
    launchSingleTop = true
    restoreState = true
}
```

| 옵션 | 동작 | 대표 용도 |
| --- | --- | --- |
| **`popUpTo(dest) { inclusive }`** | navigate **직전에** `dest`까지 pop. `inclusive = true`면 `dest`도 제거 | 로그인 완료 후 로그인 화면 제거(`inclusive = true`), BottomNav 루트 유지(`false`) |
| **`launchSingleTop`** | 같은 목적지가 이미 top이면 push하지 않음 | 탭 연타·중복 클릭 방어 |
| **`saveState`** (popUpTo 안) | pop 되는 엔트리들의 상태를 버리지 않고 **보관** | BottomNav 탭 전환 |
| **`restoreState`** | 이동 대상에 보관된 상태가 있으면 **복원** | `saveState`와 반드시 쌍으로 |

**`saveState`가 실제로 살리는 것**은 엔트리 스코프의 **`ViewModelStore`와 `SavedStateRegistry`**(`rememberSaveable`, `SavedStateHandle`, Fragment `onSaveInstanceState`) 두 저장소입니다. `NavController` 내부 `backStackStates` 맵에 엔트리 상태 목록이 보관됩니다. 순수 `remember`나 Fragment 필드는 composition·인스턴스와 함께 사라지므로 대상이 아닙니다.

| 세트 미적용 시 증상 | 원인 |
| --- | --- |
| 탭을 오갈수록 백스택이 무한히 쌓여 뒤로가기로 종료가 안 됨 | `popUpTo` 없음 |
| 같은 탭을 연타하면 같은 화면이 여러 장 쌓임 | `launchSingleTop` 없음 |
| 탭에 돌아오면 스크롤·입력·ViewModel이 초기화되고 네트워크를 다시 호출 | `saveState`/`restoreState` 없음 |

### 5. `popBackStack()` vs `navigateUp()` — 딥링크 진입 시 동작이 다르다

```kotlin
// androidx.navigation.NavController (요약)
public open fun navigateUp(): Boolean =
    if (destinationCountOnBackStack == 1) {          // 스택에 목적지가 하나뿐 = 딥링크로 바로 들어왔을 가능성
        if (intent.extras?.getIntArray(KEY_DEEP_LINK_IDS) != null) tryRelaunchUpToExplicitStack()
        else tryRelaunchUpToGeneratedStack()         // 부모 목적지로 가는 태스크 스택을 새로 만들고 finish()
    } else {
        popBackStack()                                // 평소에는 그냥 pop
    }
```

`tryRelaunchUpToGeneratedStack()`은 현재 목적지의 **그래프상 부모**를 찾아 `NavDeepLinkBuilder`로 **합성 백스택(synthetic back stack)** 을 만든 뒤 `startActivities()`하고 현재 Activity를 `finish()`합니다. 알림을 눌러 상세 화면으로 바로 들어온 사용자가 Up 버튼을 눌렀을 때 **앱을 나가는 대신 부모 화면(목록)으로 올라가는** 동작이 여기서 나옵니다.

| 상황 | `popBackStack()` | `navigateUp()` |
| --- | --- | --- |
| 일반 이동 후 | pop | pop (동일) |
| 딥링크로 단독 진입 후 | pop → 스택 비어 false | 부모 목적지로 재시작 (Up 동작) |
| 관용 | 코드에서 프로그래밍적 pop | 툴바 ← 버튼, `AppBarConfiguration` 연동 |

**중첩 NavHost에서의 뒤로가기**: 시스템 뒤로가기는 각 NavHost가 `OnBackPressedDispatcher`에 콜백을 등록하므로 안쪽부터 바깥쪽으로 **자동 폴백**됩니다. 반면 앱 안의 커스텀 ← 버튼은 이 체인에 연결되지 않아, 자식 `navigateUp()`이 false면 부모 NavController로 **직접 위임**해야 합니다. 위임 코드가 없으면 앱이 종료되는 것이 아니라 **그 화면에 갇힙니다.**

---

## 실전 질문 답변 정리 ②

> Safe Arguments란 무엇이며, Jetpack Navigation Component에서 목적 내비게이션 간 데이터를 전달할 때 타입 안전성을 어떻게 보장하나요?
> 

---

### 6. Bundle 전달의 문제와 Safe Args의 해법

Bundle로 직접 넘기면 세 가지가 **런타임에만** 드러납니다. 키 오타(`getString("itemID")` → null), 타입 불일치(`getInt`에 String), 필수 인자 누락.

**Safe Args**는 Gradle 플러그인(`androidx.navigation.safeargs.kotlin`)이 `nav_graph.xml`의 `<argument>` 선언을 읽어 **출발지용 Directions 클래스**와 **도착지용 Args 클래스**를 생성하는 방식으로 이 셋을 **컴파일 타임**으로 옮깁니다.

```xml
<fragment android:id="@+id/detailsFragment" ...>
    <argument android:name="itemId" app:argType="integer" />
    <argument android:name="source" app:argType="string" android:defaultValue="list" app:nullable="true" />
</fragment>
```

```kotlin
// 출발지 — 생성된 Directions: {출발지}Directions.action{출발지}To{도착지}(인자...)
val action = HomeFragmentDirections.actionHomeToDetails(itemId = 42)   // itemId: Int 필수, source: String? 기본값 "list"
findNavController().navigate(action)

// 도착지 — 생성된 Args + navArgs() 델리게이트
class DetailsFragment : Fragment() {
    private val args: DetailsFragmentArgs by navArgs()
    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        val id: Int = args.itemId        // 키·타입·누락 검사는 생성된 fromBundle() 이 수행. 내 코드에는 캐스팅·null 체크가 남지 않음
    }
}
```

| 보장 항목 | XML 선언 | 생성 코드에서의 모습 |
| --- | --- | --- |
| **키** | `android:name="itemId"` | 메서드 파라미터·프로퍼티 **이름** → 오타는 컴파일 에러 |
| **타입** | `app:argType="integer"` (`NavType`) | 파라미터 **타입** `Int` → 다른 타입 전달 불가 |
| **필수 여부** | `defaultValue` 없음 | 기본값 없는 파라미터 → 누락 시 컴파일 에러 |
| **Nullability** | `app:nullable="true"` | `String?` → 컴파일러가 null 처리 강제 |
| **수신** | - | `Args.fromBundle()`이 내부에서 키·타입을 맞춰 꺼냄 |

지원 타입은 `integer`, `long`, `float`, `boolean`, `string`, `reference`와 `Parcelable`, `Serializable`, `Enum`, 그 배열입니다. **한계**는 XML 그래프·Fragment 전용이라 Compose에서는 쓸 수 없고, 코드 생성이라 빌드 시간이 늘어난다는 점입니다.

### 7. Compose·Kotlin DSL — Navigation 2.8 type-safe navigation (`@Serializable` route)

Compose에서는 오랫동안 `"details/{itemId}"` 같은 **문자열 route**가 유일한 수단이었습니다. 인자가 늘수록 문자열 조립·파싱 코드가 증식하고, 오타는 런타임에만 발견되며, 복합 객체는 JSON 직렬화를 거쳐야 했습니다. Navigation 2.8.0부터 `@Serializable` 객체 자체가 route가 됩니다.

```kotlin
@Serializable object Home
@Serializable data class Details(val itemId: Int, val source: String? = null)

NavHost(navController, startDestination = Home) {
    composable<Home> { HomeScreen(onClick = { navController.navigate(Details(itemId = it)) }) }
    composable<Details> { entry ->
        val route: Details = entry.toRoute()          // 타입 그대로 복원
        DetailsScreen(route.itemId)
    }
}

// ViewModel에서 받기
class DetailsViewModel(savedStateHandle: SavedStateHandle) : ViewModel() {
    private val route = savedStateHandle.toRoute<Details>()
}
```

| 방식 | 적용 범위 | 타입 검증 시점 | 복합 객체 |
| --- | --- | --- | --- |
| **문자열 route + `navArgument`** | Compose / Kotlin DSL | 런타임 | 수동 직렬화 |
| **Safe Args** | XML + Fragment | 컴파일 타임 (코드 생성) | Parcelable/Serializable |
| **`@Serializable` route (2.8+)** | Compose / Kotlin DSL | 컴파일 타임 (타입 자체) | 기본 타입 자동, 그 외 커스텀 `NavType` |

<aside>
💡

**답변 구조**: "Safe Args는 XML 선언을 코드로 생성해 키·타입·필수 여부를 **컴파일러에게 넘기는** 도구다. Compose에서는 같은 목적을 2.8의 `@Serializable` route가 맡는다. 둘 다 본질은 **문자열 키 기반 Bundle을 타입이 있는 객체로 대체**한 것"으로 정리하면 두 세계를 한 번에 설명할 수 있습니다.

</aside>

---

### 8. Navigation 3 — 백스택을 개발자가 직접 소유한다

2026년 9월 1.2.0 안정화된 Navigation 3는 Compose 전용 재설계입니다. Navigation 2가 deprecated 된 것은 아니고 마이그레이션 가이드가 별도로 제공됩니다. 모든 차이는 한 문장에서 나옵니다. **Nav2는 NavController가 숨겨 둔 route 리스트를 메서드로 조작하고, Nav3는 개발자가 직접 소유한 `SnapshotStateList<NavKey>`를 add/remove 한다.**

| Nav2 | Nav3 | 변화 |
| --- | --- | --- |
| `NavHost(controller, start)` | `NavDisplay(backStack, onBack, entryProvider)` | 렌더러만 제공, 상태는 외부 주입 |
| 문자열 route + `navArgument` | `@Serializable` `NavKey` 객체 | 인자가 필드, 컴파일 타임 검증 |
| `popBackStack()` / `navigateUp()` | `backStack.removeLastOrNull()` | 리스트 연산으로 통합 |
| `popUpTo + saveState + restoreState + launchSingleTop` | 탭마다 `NavBackStack`을 하나씩 들고, 선택된 탭의 리스트를 `NavDisplay`에 넘김 (아래 설명) | BottomNav 보일러플레이트 소멸 |
| 중첩 `navigation()` DSL | 없음. 동일 리스트 + `SceneStrategy` | 그래프 개념 제거 |
| 엔트리별 ViewModelStore 자동 | `rememberViewModelStoreNavEntryDecorator()` (기본 포함) | 같은 개념, 조립이 명시적 |

**BottomNav가 왜 단순해지는가**

Nav2의 세트는 "탭을 떠날 때 그 탭의 엔트리들을 pop 하되 상태는 보관했다가, 돌아올 때 복원한다"를 NavController 내부에 부탁하는 옵션들입니다. Nav3에서는 백스택이 개발자가 들고 있는 리스트이므로, **탭을 떠나도 그 탭의 리스트를 버리지 않고 그냥 들고 있으면** 보관·복원이 필요 없습니다.

```kotlin
val homeStack   = rememberNavBackStack(HomeKey)        // 탭마다 리스트 하나씩. rememberSaveable 기반이라 회전·프로세스 종료에도 복원
val myPageStack = rememberNavBackStack(MyPageKey)
var currentTab by rememberSaveable { mutableStateOf(Tab.Home) }
val activeStack = if (currentTab == Tab.Home) homeStack else myPageStack

Scaffold(bottomBar = { BottomBar(currentTab) { currentTab = it } }) { padding ->
    NavDisplay(
        backStack = activeStack,                       // 탭 전환 = 넘기는 리스트를 바꾸는 것
        onBack = { activeStack.removeLastOrNull() },
        entryProvider = entryProvider { /* ... */ },
    )
}
```

| Nav2 옵션 | Nav3에서 대응하는 것 |
| --- | --- |
| `popUpTo(start) { saveState = true }` + `restoreState = true` | 탭별 리스트를 계속 들고 있으므로 불필요. 엔트리별 `ViewModelStore`·`rememberSaveable`은 기본 `NavEntryDecorator`가 엔트리 단위로 유지 |
| `launchSingleTop = true` | `if (backStack.lastOrNull() != key) backStack.add(key)` 한 줄 |
| `popUpTo(x) { inclusive = true }` | 리스트에서 `x` 이후를 직접 제거 (`removeAll` / `subList(...).clear()`) |

대신 "탭 안에서 뒤로가기가 바닥에 닿으면 홈 탭으로 갈지 앱을 종료할지", "같은 탭을 다시 누르면 루트로 돌아갈지" 같은 정책은 Nav2가 옵션으로 흡수하던 것을 **개발자가 리스트 조작으로 직접 정해야** 합니다. 코드는 줄지만 결정은 늘어납니다.

`rememberNavBackStack()`이 내부적으로 `rememberSaveable`을 쓰기 때문에 `NavKey`는 `@Serializable`이어야 프로세스 종료 후 백스택이 복원됩니다. 2.8의 `@Serializable` route 정의는 Nav3의 `NavKey`로 그대로 재사용할 수 있어, **2.8 타입 안전 route 전환이 Nav3 마이그레이션의 첫 단계**가 됩니다.

---

### 9. 딥링크 — 외부 진입을 그래프의 한 지점으로

| 종류 | 정의 위치 | 동작 |
| --- | --- | --- |
| **암시적(implicit)** | `<deepLink app:uri="https://example.com/details/{itemId}"/>` + Manifest `<nav-graph android:value="@navigation/nav_graph"/>` | 빌드 시 `<intent-filter>`가 자동 생성. URI 매칭 시 **태스크를 비우고 합성 백스택**(startDestination → … → 목적지)을 만든 뒤 진입 |
| **명시적(explicit)** | `NavDeepLinkBuilder(context).setGraph(R.navigation.nav_graph).setDestination(R.id.detailsFragment).setArguments(bundle).createPendingIntent()` | 알림·위젯용 `PendingIntent`. 역시 합성 백스택을 만들어 Up/뒤로가기가 자연스럽게 동작 |
| **수동 처리** | `navController.handleDeepLink(intent)` | `onNewIntent()`에서 호출. `NavHostFragment`는 Activity 최초 생성 시 자동 호출 |

```kotlin
val pendingIntent = NavDeepLinkBuilder(context)
    .setGraph(R.navigation.nav_graph)
    .setDestination(R.id.detailsFragment)
    .setArguments(bundleOf("itemId" to 42))
    .createPendingIntent()                     // 알림에 붙이면 상세 → Up → 목록 → 종료 순서가 보장됨
```

5절의 `navigateUp()` 분기가 바로 이 합성 백스택과 짝입니다. 딥링크 진입을 Nav가 처리하면 **`KEY_DEEP_LINK_IDS`** 가 Intent에 남고, Up 버튼은 그 명시적 스택을 따라 올라갑니다. Nav 없이 `startActivity`로 바로 상세를 띄웠다면 Up을 눌렀을 때 앱이 그냥 닫힙니다.

---

### 10. 중첩 그래프와 ViewModel 스코프

```kotlin
// Kotlin DSL (Fragment / Compose 공통 개념)
NavHost(navController, startDestination = Home) {
    composable<Home> { /* ... */ }
    navigation<CheckoutGraph>(startDestination = Address) {        // 그래프 자체가 NavBackStackEntry로 스택에 들어감
        composable<Address> { entry ->
            val parent = remember(entry) { navController.getBackStackEntry<CheckoutGraph>() }
            val vm: CheckoutViewModel = hiltViewModel(parent)            // 그래프 엔트리를 소유자로 지정
            AddressScreen(vm)
        }
        composable<Payment> { /* 같은 방식으로 같은 vm 공유 */ }
    }
}
```

| 방법 | 소유자 | 정리 시점 |
| --- | --- | --- |
| `by viewModels()` (Fragment) / `hiltViewModel()` (Compose) | 현재 목적지 엔트리 | 그 화면이 pop될 때 |
| `by navGraphViewModels(R.id.checkout_graph)` / `hiltNavGraphViewModels(R.id.checkout_graph)` | 그래프 엔트리 | **그래프가 백스택에서 빠질 때** |
| `by activityViewModels()` | Activity | Activity `finish()` |

**화면 여러 개가 순서대로 이어지면서 같은 입력 상태를 공유하고, 흐름을 빠져나가면 그 상태를 버려야 하는 경우**에는 그래프 스코프가 맞습니다. `activityViewModels()`로 올리면 흐름이 끝나도 상태가 남아 다음 진입 때 **이전 입력값이 그대로 보이는** 버그가 됩니다. 같은 클래스라도 **소유자가 다르면 다른 인스턴스**이므로, 공유가 안 될 때는 "어느 소유자에게 요청했는가"부터 확인합니다.

**`NavHostFragment`와 `FragmentManager`**: `FragmentNavigator`는 전환을 `replace(containerId, fragment, entry.id)`로 수행하고 **`addToBackStack(entry.id)`로 Fragment 백스택에도 같은 id로 기록**합니다(Navigation 2.4+). 즉 Nav 백스택과 FragmentManager 백스택이 `NavBackStackEntry.id`로 1:1 대응하며, `saveState`/`restoreState`는 내부적으로 `FragmentManager.saveBackStack(id)` / `restoreBackStack(id)`로 구현됩니다. 뒤로가기 순서는 Nav가 결정하고, Fragment의 뷰 상태 보존은 FragmentManager의 저장 상태 메커니즘을 그대로 씁니다.

---

### 11. Compose 문자열 route의 규칙 — 2.8 이전 코드를 읽을 때

2.8 타입 안전 route 이전 코드는 아직 많습니다. 규칙을 알아야 기존 코드의 크래시 원인을 읽을 수 있습니다.

```kotlin
composable(
    route = "details/{itemId}?source={source}",                        // path 1개 + query 1개
    arguments = listOf(
        navArgument("itemId") { type = NavType.IntType },               // path: 항상 있어야 함
        navArgument("source") { type = NavType.StringType; nullable = true; defaultValue = null },
    ),
) { entry -> DetailsScreen(entry.arguments?.getInt("itemId") ?: return@composable) }

navController.navigate("details/42?source=home")
navController.navigate("details/42")           // query 생략 가능
navController.navigate("details")              // ❌ path 누락 → IllegalArgumentException
```

| 위치 | 문법 | 생략 | `defaultValue` |
| --- | --- | --- | --- |
| **path** `{x}` | `/`로 구분 | ❌ 자리가 없으면 패턴 매칭 실패 | 선언해도 매칭 단계에서는 무시 |
| **query** `?x={x}` | `?key=value&...` | ✅ | 유효. `nullable = true`와 함께 사용 |

복합 객체는 `NavType`을 상속한 커스텀 타입을 만들거나 JSON으로 직렬화해 `StringType`에 담아야 했습니다. 인자가 늘수록 문자열 조립·파싱 코드가 증식하고 오타가 런타임에만 드러나는 이 구조가 **2.8 `@Serializable` route가 해결한 문제**입니다.

---

### 참고 자료

- [Navigation 개요 — Android Developers](https://developer.android.com/guide/navigation)
- [백 스택 — Android Developers](https://developer.android.com/guide/navigation/backstack)
- [Safe Args — Android Developers](https://developer.android.com/guide/navigation/use-graph/safe-args)
- [타입 안전 내비게이션 (Kotlin DSL) — Android Developers](https://developer.android.com/guide/navigation/design/type-safety)
- [Navigation 3 — Android Developers](https://developer.android.com/guide/navigation/navigation-3)
- [NavController.android.kt 소스 — androidx](https://github.com/androidx/androidx/blob/androidx-main/navigation/navigation-runtime/src/androidMain/kotlin/androidx/navigation/NavController.android.kt)
- [딥 링크 만들기 — Android Developers](https://developer.android.com/guide/navigation/design/deep-link)
- [중첩 그래프 — Android Developers](https://developer.android.com/guide/navigation/design/nested-graphs)
