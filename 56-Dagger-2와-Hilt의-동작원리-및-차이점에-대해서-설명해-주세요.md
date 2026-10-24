<h1>Q56</h1>
<blockquote>
<p>Dagger 2와 Hilt의 동작원리 및 차이점에 대해서 설명해 주세요.</p>
</blockquote>


---

### 1. 위치 — DI가 푸는 문제, 그리고 두 라이브러리의 관계

의존성 주입(DI)은 **객체를 클래스 안에서 `new` 하지 않고 외부(컨테이너)에서 만들어 넣어 주는 것**입니다. 결합도가 낮아져 구현체 교체·테스트·생명주기별 리소스 관리가 쉬워집니다. SOLID의 DIP("구체가 아니라 추상에 의존하라")를 실천하는 수단입니다.

```
Dagger 2  ── 컴파일 타임 코드 생성 DI (JVM 범용, javax.inject 표준 위에 구축)
   ▲
Hilt      ── Dagger 2 위에 얹은 안드로이드 전용 레이어
             (컴포넌트·스코프를 미리 정의, Activity/Fragment/ViewModel 자동 연결)
```

**Hilt로 할 수 있는 것은 Dagger 2로도 전부 할 수 있습니다.** Hilt는 새로운 DI 엔진이 아니라, Dagger를 안드로이드에서 쓸 때 매번 반복하던 설정을 **표준화해서 생성해 주는 도구**입니다.

| 요소 | 역할 | Dagger 어노테이션 |
| --- | --- | --- |
| **Component** | 인스턴스를 보관·제공하는 컨테이너. 모듈을 모아 그래프를 만들고 주입 대상에 연결 | `@Component`, `@Subcomponent` |
| **Module** | "이 타입은 이렇게 만든다"는 제공 방법의 모음 | `@Module` + `@Provides` / `@Binds` |
| **주입 요청** | 생성자·필드에 "이 타입이 필요하다"고 표시 | `@Inject` (javax.inject) |
| **구분·수명** | 같은 타입의 바인딩 구분 / 인스턴스 수명 지정 | `@Qualifier` / `@Scope`, `@Singleton` (javax.inject) |

```kotlin
// Dagger 2 — 컴포넌트·모듈·주입 호출을 모두 직접 쓴다
@Module class NetworkModule { @Provides fun provideRetrofit(): Retrofit = Retrofit.Builder().baseUrl("https://example.com").build() }

@Component(modules = [NetworkModule::class])
interface AppComponent { fun inject(activity: MainActivity) }

class MainActivity : AppCompatActivity() {
    @Inject lateinit var retrofit: Retrofit
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        DaggerAppComponent.create().inject(this)      // 생성된 구현체로 직접 주입
    }
}
```

---

### 2. 내부 구조 — 컴파일 타임에 무엇이 생성되는가

"리플렉션 없이 빠르다"를 한 문장으로 끝내지 말고, **생성되는 클래스가 무엇인지** 말할 수 있어야 합니다.

**Dagger 2가 생성하는 것**

| 소스 | 생성물 | 역할 |
| --- | --- | --- |
| `@Component interface AppComponent` | `DaggerAppComponent` | 인터페이스 구현체. 모든 바인딩의 `Provider` 필드를 들고 있음 |
| `@Inject constructor` / `@Provides` 메서드 | `Foo_Factory`, `NetworkModule_ProvideRetrofitFactory` | `Factory<T>`(= `Provider<T>`) 구현. `get()`이 `new Foo(dep1, dep2)` 또는 모듈 메서드 호출 |
| `@Inject lateinit var` 필드 | `MainActivity_MembersInjector` | 필드에 값을 대입하는 코드 |

그래프 검증(누락 바인딩, 순환 참조, 스코프 불일치)이 전부 **컴파일 타임**에 끝나므로 런타임에는 생성된 코드가 평범한 메서드 호출로 객체를 조립할 뿐입니다.

**Hilt가 그 위에 추가로 생성하는 것**

- `@HiltAndroidApp class MyApp` → `Hilt_MyApp` 베이스 클래스. Hilt Gradle 플러그인이 **바이트코드 변환**으로 `MyApp`의 부모를 `Hilt_MyApp`으로 바꿔, `onCreate()` 전에 `SingletonComponent`를 만들고 자기 자신을 주입합니다.
- `@AndroidEntryPoint class MainActivity` → `Hilt_MainActivity`. 같은 방식으로 부모가 교체되고, `onCreate()`에서 `ActivityComponent`를 만들어 `inject(this)`를 호출합니다. **개발자가 `DaggerXxx.create().inject(this)`를 쓰지 않는 이유**입니다.
- 모든 `@InstallIn` 모듈을 모아 **단일 컴포넌트 트리(monolithic)** 를 생성합니다. 컴포넌트는 미리 정해진 8개뿐이고 계층도 고정입니다.

```
SingletonComponent
├── ActivityRetainedComponent        (회전 생존, ViewModel 안에 보관)
│   ├── ViewModelComponent           (ViewModel 인스턴스당 1개)
│   └── ActivityComponent            (Activity 인스턴스당 1개)
│       └── FragmentComponent
│           └── ViewWithFragmentComponent
│       └── ViewComponent
└── ServiceComponent
```

자식 컴포넌트는 부모의 바인딩을 볼 수 있고, 반대는 불가능합니다. `@Singleton` 의존성을 `ViewModel`에 넣을 수 있지만 `@ActivityScoped` 의존성을 `ViewModel`에 넣을 수 없는 이유입니다.

---

## 실전 질문 답변 정리 ①

> Dagger 2와 비교하여 Hilt는 의존성 주입을 어떻게 단순화하고, 안드로이드 애플리케이션에서 Hilt를 사용하는 것의 장점은 무엇인가요?
> 

---

### 3. Dagger 대비 Hilt에서 달라지는 것

```kotlin
// Hilt — 컴포넌트 정의·생성·inject 호출이 전부 사라진다
@HiltAndroidApp class MyApp : Application()

@Module @InstallIn(SingletonComponent::class)
object NetworkModule { @Provides @Singleton fun provideRetrofit(): Retrofit = /* ... */ }

@AndroidEntryPoint
class MainActivity : AppCompatActivity() {
    @Inject lateinit var retrofit: Retrofit          // onCreate 전에 이미 주입됨
}

@HiltViewModel
class MainViewModel @Inject constructor(private val repo: UserRepository) : ViewModel()
```

| 축 | Dagger 2 | Hilt |
| --- | --- | --- |
| **컴포넌트** | `@Component`/`@Subcomponent`를 직접 설계 | 8개 표준 컴포넌트가 미리 정의됨. 모듈은 `@InstallIn`으로 설치 위치만 지정 |
| **주입 트리거** | `DaggerXxx.create().inject(this)`를 생명주기 콜백에서 수동 호출 | `@AndroidEntryPoint`가 생성한 베이스 클래스가 자동 호출 |
| **스코프** | `@Scope`로 커스텀 정의, 컴포넌트와 수명을 직접 맞춤 | `@Singleton`, `@ActivityRetainedScoped`, `@ViewModelScoped` 등 생명주기와 1:1 대응 |
| **ViewModel** | `ViewModelProvider.Factory`를 직접 작성하거나 multibinding 맵 구성 | `@HiltViewModel` + `by viewModels()` / `hiltViewModel()` |
| **Context 제공** | 모듈에서 직접 바인딩 | `@ApplicationContext`, `@ActivityContext` 기본 제공 |
| **Jetpack 통합** | 없음 | Navigation(`hiltNavGraphViewModels`), Compose(`hiltViewModel()`), WorkManager(`@HiltWorker`) |
| **테스트** | 테스트용 컴포넌트를 별도 설계 | `@HiltAndroidTest`, `@UninstallModules`, `@BindValue`, `@TestInstallIn` |
| **유연성** | 컴포넌트 수·계층·프로세서 적용 범위 자유 | 고정 계층. 커스텀은 `@DefineComponent`로 제한적 |

**장점**은 요약하면 네 가지입니다. 
1. 보일러플레이트 제거(컴포넌트·팩토리·inject 호출)
2. 표준화된 컴포넌트·스코프로 팀 간 DI 구조가 같아짐 
3. ViewModel·Compose·Navigation·WorkManager와의 통합
4. Dagger의 **컴파일 타임 검증은 그대로** 유지. 러닝 커브가 Dagger보다 훨씬 낮으면서 안전성은 잃지 않습니다.


그에 반에 한계는 다음과 같습니다.

1. 모듈별로 annotation processor 적용 범위를 제한할 수 없다

Hilt는 모든 Gradle 모듈의 @InstallIn 모듈·@AndroidEntryPoint를 app 모듈에서 하나의 컴포넌트 트리로 합쳐서 생성합니다. 그래서 Hilt 코드가 있는 모든 Gradle 모듈에 Hilt 프로세서(kapt/ksp)를 걸어야 하고, Gradle 플러그인이 그 결과를 전부 모읍니다. 순수 Dagger는 "컴포넌트가 있는 모듈 몇 개에만 프로세서를 걸고 나머지 모듈은 프로세서 없이" 구성할 수 있습니다. 책에 인용된 Block(Square)이 Anvil을 유지한 이유가 이것입니다. 모듈이 수천 개라 프로세서를 몇 곳에만 제한해 빌드 시간을 줄이고 있었는데, Hilt로 가면 그 제한이 불가능해집니다.

2. 컴포넌트 계층이 고정이다

Hilt는 SingletonComponent → ActivityRetainedComponent → ActivityComponent → FragmentComponent … 8개가 정해져 있습니다. "로그인한 동안만 사는 컴포넌트"처럼 Application과 Activity 사이에 수명을 하나 끼워 넣는 설계가 순수 Dagger에서는 서브컴포넌트로 자유롭지만, Hilt에서는 @DefineComponent로 기존 컴포넌트의 자식으로만 추가할 수 있고 Android 클래스에 주입하는 용도로는 못 씁니다.

3. 안드로이드 전용이라 KMP에서 못 쓴다

Hilt가 생성하는 코드는 Application·Activity 같은 Android 클래스에 묶여 있고, Dagger 자체도 Java annotation processor라 JVM에서만 돕니다. iOS 타깃이 있는 Kotlin Multiplatform 공용 모듈에는 넣을 수 없어서 순수 Kotlin인 Koin을 씁니다.

4. 빌드 시간

Hilt도 Dagger처럼 컴파일 때 코드를 생성하므로, 런타임에 해결하는 Koin보다 빌드가 느립니다. Hilt라서 더 느린 게 아니라 Dagger 계열 공통 비용입니다.

<aside>
💡

**Koin과의 비교를 물어보면**: Koin은 어노테이션 처리 없이 Kotlin DSL로 런타임에 의존성을 해결하므로 셋업이 빠르고 빌드가 가볍지만, 바인딩 누락이 **런타임**에 드러납니다. Jake Wharton은 Koin을 "reified 트릭을 동반한 서비스 로케이터"라 비판했고 Koin 팀은 생성자 주입을 권장한다고 답했습니다. 핵심 차이는 **검증 시점(컴파일 vs 런타임)** 과 **바인딩 전파의 자동화** 입니다.

</aside>

---

## 실전 질문 답변 정리 ②

> Dagger와 Hilt에서 @Provides와 @Binds의 차이점은 무엇이고, 각각 언제 사용해야 하나요?
> 

---

### 4. @Provides와 @Binds는 생성되는 코드가 다르다

```kotlin
@Module @InstallIn(SingletonComponent::class)
abstract class RepositoryModule {
    @Binds                                                              // 인터페이스 → 구현체 매핑만
    abstract fun bindUserRepository(impl: UserRepositoryImpl): UserRepository

    companion object {
        @Provides @Singleton                                            // 생성 로직이 필요한 경우
        fun provideDatabase(@ApplicationContext ctx: Context): AppDatabase =
            Room.databaseBuilder(ctx, AppDatabase::class.java, "app.db").build()
    }
}
```

| 비교 축 | `@Provides` | `@Binds` |
| --- | --- | --- |
| **메서드 형태** | 본문이 있는 일반 메서드 | `abstract`, 파라미터 **정확히 1개**, 파라미터 타입이 반환 타입에 대입 가능 |
| **생성 코드** | `Module_ProvideXFactory` 생성. `get()`이 **메서드 본문을 실행** | 팩토리를 만들지 않음. 구현체(`UserRepositoryImpl_Factory`)를 인터페이스 타입에 **그대로 연결** |
| **모듈 인스턴스** | 인스턴스 메서드면 모듈 객체 필요 (`object` 또는 `@JvmStatic`이면 불필요) | 모듈 인스턴스화 자체가 없음 |
| **할 수 있는 것** | 빌더 호출, 조건 분기, 서드파티 객체 생성, 여러 파라미터 조합 | 타입 매핑만. 로직 불가 |
| **비용** | 메서드 호출 1회 + 팩토리 클래스 1개 | 사실상 0 (Dagger 공식: "generated implementation is likely to be more efficient") |

**선택 기준**

- **`@Binds`**: 인터페이스·추상 클래스에 구현체를 연결할 때. 구현체가 `@Inject constructor`를 가지고 있어야 합니다. "`@Provides`로 파라미터를 그대로 반환하는 메서드"는 전부 `@Binds`로 바꿀 수 있고, 바꾸는 것이 권장됩니다.
- **`@Provides`**: 내가 생성자를 수정할 수 없는 타입(Retrofit, OkHttpClient, Room), 빌더 패턴, 생성 시 설정 로직이 필요한 경우.

**같은 모듈에 섞을 때**는 위처럼 `abstract class` + `companion object`(Dagger 2.26 미만에서는 `@JvmStatic` 필요)로 구성합니다. `@Binds`는 추상 메서드라 모듈이 추상 클래스여야 하고, `@Provides`는 인스턴스 없이 호출되어야 하기 때문입니다.

<aside>
⚠️

`@Binds`도 `@Singleton` 같은 스코프와 `@Qualifier`를 붙일 수 있습니다. 다만 스코프를 `@Binds`에 붙이면 **인터페이스 타입으로 요청할 때만** 캐시되고, 구현체 타입으로 직접 요청하면 새 인스턴스가 나옵니다. 보통은 구현체 클래스 쪽에 스코프를 붙이는 편이 혼란이 없습니다.

</aside>

---

## 실전 질문 답변 정리 ③

> Hilt에서 @Singleton, @ActivityScoped, @ViewModelScoped를 사용하면 내부적으로 스코핑이 어떻게 작동하는지 메커니즘을 설명하고, 해당 스코프가 사용되면 애플리케이션 내 의존성의 수명을 어떻게 관리하는지 설명해 주세요.
> 

---

### 5. 스코프의 동작 원리 — 스코프된 바인딩은 컴포넌트 인스턴스당 한 번만 생성된다

Hilt의 기본은 **unscoped**입니다. 요청할 때마다 `Factory.get()`이 호출되어 **새 인스턴스**가 만들어집니다. 스코프 어노테이션을 붙이면 생성된 컴포넌트 구현체가 그 바인딩의 `Provider`를 **필드로 보관**하고, `DoubleCheck`라는 래퍼로 감싸 첫 호출 결과를 저장해 둡니다. 이후 요청은 저장된 인스턴스를 돌려받습니다.

```java
// dagger.internal.DoubleCheck (요약) — 스코프된 바인딩의 Provider
public final class DoubleCheck<T> implements Provider<T>, Lazy<T> {
    private volatile Provider<T> provider;
    private volatile Object instance = UNINITIALIZED;

    public T get() {
        Object result = instance;
        if (result == UNINITIALIZED) result = getSynchronized();   // 최초 1회만 생성 (double-checked locking)
        return (T) result;
    }
    private synchronized Object getSynchronized() {
        if (instance == UNINITIALIZED) { instance = provider.get(); provider = null; }  // 이후 Factory는 GC 대상
        return instance;
    }
}
```

```java
// 생성된 SingletonC 구현체 (개념)
private Provider<Retrofit> provideRetrofitProvider = DoubleCheck.provider(NetworkModule_ProvideRetrofitFactory.create());
```

따라서 스코프 어노테이션은 런타임에 동작하는 장치가 아니라, 컴파일 때 "이 바인딩의 Provider를 어느 컴포넌트 구현체의 필드에 둘지"를 정하는 표시입니다. 인스턴스가 하나로 유지되는 이유는 그 컴포넌트 객체가 살아 있는 동안 같은 필드를 돌려주기 때문이고, 그래서 인스턴스의 수명 = 그 컴포넌트 인스턴스의 수명입니다. 바인딩의 스코프와 모듈의 @InstallIn 컴포넌트가 맞지 않으면 컴파일 에러가 납니다.

### 6. 컴포넌트별 생성·소멸 시점과 스코프 어노테이션

| 컴포넌트 | 스코프 | 생성 | 소멸 |
| --- | --- | --- | --- |
| `SingletonComponent` | `@Singleton` | `Application#onCreate()` | 프로세스 종료 |
| `ActivityRetainedComponent` | `@ActivityRetainedScoped` | 첫 `Activity#onCreate()` | 마지막 `Activity#onDestroy()` (**회전 생존**) |
| `ViewModelComponent` | `@ViewModelScoped` | ViewModel 생성 | ViewModel 소멸 |
| `ActivityComponent` | `@ActivityScoped` | `Activity#onCreate()` | `Activity#onDestroy()` (**회전 시 재생성**) |
| `FragmentComponent` | `@FragmentScoped` | `Fragment#onAttach()` | `Fragment#onDestroy()` |
| `ViewComponent` / `ViewWithFragmentComponent` | `@ViewScoped` | `View#super()` | View 소멸 |
| `ServiceComponent` | `@ServiceScoped` | `Service#onCreate()` | `Service#onDestroy()` |

### 7. @Singleton · @ActivityScoped · @ActivityRetainedScoped · @ViewModelScoped의 수명 관리

| 스코프 | 컴포넌트 인스턴스를 보관하는 곳 | 회전 시 | 다른 Activity와 공유 | 다른 ViewModel과 공유 |
| --- | --- | --- | --- | --- |
| **`@Singleton`** | `Hilt_MyApp`의 필드. 앱에 **단 하나** | 유지 | ✅ | ✅ |
| **`@ActivityScoped`** | `ActivityComponentManager`가 **Activity 인스턴스마다** 생성 | **새 인스턴스** (Activity가 재생성되므로) | ❌ | ❌ (ViewModel은 부모 컴포넌트라 접근 불가) |
| **`@ActivityRetainedScoped`** | `ActivityRetainedComponentViewModel`이라는 **ViewModel 안에** 보관. `onCleared()`에서 정리 | 유지 (ViewModel이 살아남으므로) | ❌ | ✅ (같은 Activity 안) |
| **`@ViewModelScoped`** | `HiltViewModelFactory`가 ViewModel을 만들 때마다 `ViewModelComponentBuilder.savedStateHandle(...)`로 **새 `ViewModelComponent`** 생성 | 유지 (ViewModel 수명) | ❌ | ❌ (ViewModel 인스턴스당 1개) |

```
@Singleton            Application ─────────────────────────────────────────── 프로세스 종료
@ActivityRetainedScoped   Activity 첫 onCreate ═══════ 회전 ═══════ 마지막 onDestroy
@ViewModelScoped          ViewModel 생성 ═════════════ 회전 ═══════ onCleared
@ActivityScoped           onCreate ──── onDestroy │ onCreate ──── onDestroy   (회전마다 새로)
```

실무에서 자주 틀리는 조합:

- "회전해도 유지되는 Activity 단위 캐시"가 필요하면 `@ActivityScoped`가 아니라 **`@ActivityRetainedScoped`** 입니다. `@ActivityScoped`는 Activity와 같이 죽습니다.
- `@ViewModelScoped` 객체를 두 ViewModel이 공유할 것으로 기대하면 안 됩니다. 공유하려면 `@ActivityRetainedScoped` 또는 `@Singleton`으로 올려야 합니다.
- `@HiltViewModel`은 반드시 `ViewModelProvider`(`by viewModels()`, `hiltViewModel()`)를 통해 얻어야 합니다. 다른 클래스에 `@Inject`로 직접 주입하면 ViewModelStore 밖에서 새 인스턴스가 생기므로 Hilt가 컴파일 에러로 막습니다.

<aside>
⚠️

**스코프는 비용입니다.** 공식 가이드: "스코프된 객체는 해당 컴포넌트가 소멸될 때까지 메모리에 남으므로 사용을 최소화하라." 스코프가 정당한 경우는 세 가지뿐입니다. ① 내부 상태가 있어 같은 인스턴스여야 하는 경우, ② 동기화가 필요한 경우, ③ 생성 비용이 비싸다고 **측정된** 경우. "싱글턴이 편하니까"는 이유가 아닙니다.

</aside>

---

### 8. Pro Tips — 수동 DI와 다른 라이브러리

| 선택지 | 특징 | 적합한 상황 |
| --- | --- | --- |
| **수동 DI** (`AppContainer` 클래스) | 프레임워크 없음, 빌드 빠름. 스코핑·정리·순환 참조를 전부 직접 관리 → 서비스 로케이터나 전역 싱글턴으로 변질 위험 | 소규모, 또는 DI 개념 학습 (공식 가이드·Jetcaster 예제) |
| **Koin** | Kotlin DSL, 런타임 해결, 어노테이션 처리 없음 | 소규모·빠른 셋업, **KMP** (Dagger/Hilt 미지원) |
| **Anvil** (Block) | Dagger 컴파일러 플러그인. `@ContributesBinding`/`@ContributesTo`로 모듈·컴포넌트 자동 병합 | 이미 대규모 Dagger 코드베이스, 모듈별 프로세서 범위 제한이 필요한 경우 |
| **Hilt** | 표준 컴포넌트·스코프, Jetpack 통합 | 대부분의 안드로이드 앱 |

---

### 9. 주입 방식 — 생성자 주입을 기본으로

| 방식 | 형태 | 가능한 곳 | 비고 |
| --- | --- | --- | --- |
| **생성자 주입** | `class Repo @Inject constructor(private val api: Api)` | 내가 작성한 클래스 | 불변 필드(`val`), 의존성이 시그니처에 드러남, 테스트에서 직접 `new` 가능 |
| **필드 주입** | `@Inject lateinit var analytics: Analytics` | Activity·Fragment·View·Service 등 **프레임워크가 생성하는 클래스** | `private` 불가, `lateinit` 필요, `@AndroidEntryPoint` 안에서만 |
| **메서드 주입** | `@Inject fun setUp(dep: Dep)` | 드물게. 주입 직후 초기화 훅 | 생성자 주입 뒤 호출됨 |

생성자 주입을 우선하는 이유는 두 가지입니다. ① **의존성이 늘어나면 생성자가 길어져 보이므로** 책임 과다(SRP 위반)가 드러난다. 필드 주입은 너무 쉬워서 조용히 의존성이 쌓인다. ② 필드를 `private val`로 둘 수 있어 **불변성**이 보장된다. 필드 주입은 생성 후 대입이라 `lateinit var`를 피할 수 없다.

생성자 주입이 불가능한 두 경우가 곧 `@Module`이 필요한 경우입니다. 인터페이스·추상 클래스(→ `@Binds`)와 생성자를 고칠 수 없는 서드파티 클래스(→ `@Provides`).

---

### 10. 함께 자주 나오는 Dagger / Hilt 기능

**`@Qualifier` — 같은 타입의 바인딩 구분**

```kotlin
@Qualifier @Retention(AnnotationRetention.BINARY) annotation class AuthClient
@Qualifier @Retention(AnnotationRetention.BINARY) annotation class PublicClient

@Provides @AuthClient   fun provideAuthClient(): OkHttpClient = /* 인터셉터 포함 */
@Provides @PublicClient fun providePublicClient(): OkHttpClient = /* ... */

class Repo @Inject constructor(@AuthClient private val client: OkHttpClient)
```

`@Named("auth")`도 같은 역할이지만 문자열이라 오타가 런타임까지 숨습니다. Hilt가 기본 제공하는 `@ApplicationContext`·`@ActivityContext`도 `Context` 타입을 구분하는 Qualifier입니다.

**`@EntryPoint` — Hilt가 생성하지 않는 클래스에서 그래프에 접근**

```kotlin
@EntryPoint @InstallIn(SingletonComponent::class)
interface AnalyticsEntryPoint { fun analytics(): Analytics }

// ContentProvider, 서드파티 콜백 등 @AndroidEntryPoint를 붙일 수 없는 곳에서
val analytics = EntryPointAccessors.fromApplication(context, AnalyticsEntryPoint::class.java).analytics()
```

`ContentProvider`는 `Application.onCreate()`보다 먼저 생성되므로 `@AndroidEntryPoint`가 불가능하고, 이 경로만 열려 있습니다. 서비스 로케이터와 모양이 비슷하므로 **진입점을 좁게** 유지합니다.

**`Lazy<T>` / `Provider<T>` — 생성 시점과 횟수 제어**

| 타입 | `get()` 동작 | 용도 |
| --- | --- | --- |
| `Lazy<T>` | 첫 호출에 생성, 이후 같은 인스턴스 | 무거운 의존성을 **쓸 때까지 미루기** (스코프와 무관하게 Lazy 자체가 캐시) |
| `Provider<T>` | 호출마다 바인딩 규칙대로 (unscoped면 새 인스턴스) | 매번 새 객체가 필요하거나, 순환 참조를 끊을 때 |


**테스트 — 바인딩 교체**

| 도구 | 역할 |
| --- | --- |
| `@HiltAndroidTest` + `HiltAndroidRule` | 테스트용 컴포넌트 생성 |
| `@UninstallModules(NetworkModule::class)` + 테스트 모듈 | 특정 모듈을 빼고 가짜로 교체 |
| `@TestInstallIn(components = [...], replaces = [...])` | 모든 테스트에 공통으로 교체 |
| `@BindValue val fakeRepo: Repo = FakeRepo()` | 테스트 클래스 필드를 그래프에 바인딩 |

---

### 참고 자료

- [Hilt를 사용한 의존성 주입 — Android Developers](https://developer.android.com/training/dependency-injection/hilt-android)
- [Hilt Components — dagger.dev](https://dagger.dev/hilt/components)
- [Hilt ViewModel — dagger.dev](https://dagger.dev/hilt/view-model)
- [@Binds Javadoc — dagger.dev](https://dagger.dev/api/latest/dagger/Binds.html)
- [DoubleCheck.java 소스 — google/dagger](https://github.com/google/dagger/blob/master/dagger-runtime/main/java/dagger/internal/DoubleCheck.java)
- [ActivityRetainedComponentManager.java 소스 — google/dagger](https://github.com/google/dagger/blob/master/hilt-android/main/java/dagger/hilt/android/internal/managers/ActivityRetainedComponentManager.java)
- [수동 의존성 주입 — Android Developers](https://developer.android.com/training/dependency-injection/manual)
- [Hilt 테스트 — Android Developers](https://developer.android.com/training/dependency-injection/hilt-testing)
- [Multibindings — dagger.dev](https://dagger.dev/dev-guide/multibindings)
- [Assisted Injection — dagger.dev](https://dagger.dev/dev-guide/assisted-injection)

### 관련 이슈
- [[Q56] Dagger 성능 추가 설명 요청](https://github.com/android-afterhours/2026-android-tech-book-study/issues/156)
- [[Q54] Dagger 어노테이션에 기존 Java 스펙을 활용한 이유](https://github.com/android-afterhours/2026-android-tech-book-study/issues/157)
- [[Q56] 서비스 로케이터 패턴](https://github.com/android-afterhours/2026-android-tech-book-study/issues/158)

