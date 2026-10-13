## Q52. DataBinding의 동작 원리

### **요약**

| 항목 | 내용 |
|---|---|
| 정의 | XML 레이아웃의 UI를 데이터 소스(ViewModel, LiveData 등)에 직접 바인딩하는 라이브러리 |
| 활성화 | `buildFeatures { dataBinding = true }`. Kotlin은 `kotlin-kapt` 필요 |
| 동작 | `<layout>` XML을 AGP가 전처리하고 kapt가 바인딩 클래스를 생성 → `lifecycleOwner`를 지정하면 LiveData/StateFlow를 구독 → 값이 바뀌면 dirty flag 표시 → 다음 프레임에 `executeBindings()`로 바뀐 뷰만 갱신 |
| 핵심 기능 | 단방향 `@{}`, 양방향 `@={}`, 바인딩 표현식, 이벤트 바인딩, 생명주기 인식 |
| 장점 | 보일러플레이트 감소, 실시간 UI 반영, 부분적인 선언형 UI, UI와 로직 분리 |
| 단점 | ViewBinding보다 런타임 오버헤드가 큼, 작은 프로젝트에는 과한 복잡도, 러닝 커브 (+ 보충: kapt 종속으로 빌드 비용 증가, 디버깅 어려움) |

### **findViewById vs ViewBinding vs DataBinding**

| | findViewById | ViewBinding | DataBinding |
|---|---|---|---|
| 목적 | 뷰 탐색 | 뷰 접근 단순화 | XML에서 데이터 바인딩 (표현식, 양방향) |
| 생성 주체 | 없음 (직접 호출) | AGP가 바로 생성 | AGP 전처리 후 kapt가 생성 |
| 대상 | 아무 id | 모든 레이아웃 (`tools:viewBindingIgnore`로 제외 가능) | `<layout>` 태그로 감싼 레이아웃만 |
| 찾는 시점 | 호출할 때마다 뷰 트리를 탐색 | `bind()` 때 한 번 찾아 필드에 저장 | `bind()` 때 트리를 한 번 순회(`mapBindings`)해 저장 |
| 타입 안전성 | unchecked cast라 런타임에 `ClassCastException` 가능 | 컴파일 타임에 정확한 타입의 필드 생성 | ViewBinding과 같음 |
| Null 안전성 | 다른 레이아웃의 id도 컴파일되고, 런타임에 `null` → NPE | 해당 레이아웃의 id만 필드로 생성, 일부 config에만 있는 뷰는 nullable | ViewBinding과 같음 |
| 생성 내용 | – | 뷰 참조 필드 + `inflate`/`bind` | 뷰 참조 + `executeBindings()`, `BR` 클래스 등 |
| 비용 | 반복 호출 시 탐색 비용 | 가벼움 | 상대적으로 무거움 |

### **부분적인 선언형 UI란?**

| | 명령형 | DataBinding (부분 선언형) | Compose (완전 선언형) |
|---|---|---|---|
| 방식 | `observe { binding.name.text = it }` | `android:text="@{vm.user.name}"` | `Text(user.name)` |
| 선언형 범위 | 없음 | 기존 View의 **속성 값**만 | **UI 트리 전체** (`UI = f(state)`) |
| 구조 변경 (뷰 추가/제거) | 직접 처리 | 여전히 명령형 (visibility 토글, Adapter) | 조건문/반복문으로 그림 |

→ 레이아웃 구조는 고정되어 있고, 그 안의 값만 상태에 묶을 수 있어서 "부분적"입니다.

### **코드 생성 방식 (보충)**

어노테이션 프로세싱은 컴파일할 때 소스 코드를 읽어서 새 코드를 생성하는 단계입니다.

| | ViewBinding | kapt (DataBinding) | KSP | 컴파일러 플러그인 (Compose) |
|---|---|---|---|---|
| 입력 | XML 레이아웃만 | Kotlin 소스 → Java 스텁 | Kotlin 심볼 | Kotlin IR |
| 방식 | AGP Gradle task가 XML을 읽고 Java 클래스를 생성 | Kotlin을 Java 스텁으로 변환한 뒤 javac APT 실행 | Kotlin 컴파일러 API로 심볼을 직접 읽음 | 컴파일 중에 코드 자체를 변환 (`Composer`, `$changed` 주입) |
| 결과 | 새 파일 생성 | 새 파일 생성 | 새 파일 생성 | 기존 함수를 변형 |
| 속도 | 빠름 | 느림 (스텁 생성 + 추가 패스) | kapt 대비 최대 약 2배 빠름 | 컴파일에 포함 |

- ViewBinding이 빠른 이유: 생성에 필요한 정보가 XML 안에 다 있어서 Kotlin 코드를 읽을 필요가 없습니다.
- DataBinding이 kapt를 쓰는 이유: `@{vm.user.name}` 같은 표현식은 `vm`의 타입이나 `@BindingAdapter`를 확인해야 해서 소스 코드를 읽어야 합니다.
- DataBinding은 KSP 지원 계획이 없고, 구글도 신규 사용을 권장하지 않습니다. 그래서 해당 모듈에서는 kapt를 제거할 수 없습니다.
- Compose는 kapt/KSP가 모두 불필요해서, DataBinding을 Compose로 옮기면 kapt를 제거할 수 있습니다. 단, Hilt 등 다른 kapt 의존성도 KSP로 옮겨야 합니다.

### **실전 질문**

| Q | A |
|---|---|
| DataBinding과 ViewBinding의 차이와 선택 기준은? | 핵심 차이는 상태 구독과 UI 갱신을 코드에 둘지, XML에 둘지입니다. XML로 옮기면 코드는 줄지만 빌드 비용(kapt)과 디버깅 난이도가 올라갑니다. |
| MVVM에서 DataBinding의 역할은? | XML이 ViewModel의 상태를 직접 구독하게 연결해서 UI 갱신 코드를 없앱니다. 다만 필수는 아니고, ViewBinding에 코드에서 `observe`/`collect`하는 방식도 흔합니다. |

### **출처**
- [Data Binding](https://developer.android.com/topic/libraries/data-binding)
- [Generated binding classes](https://developer.android.com/topic/libraries/data-binding/generated-binding)
- [View binding](https://developer.android.com/topic/libraries/view-binding)
- [Migrate from kapt to KSP](https://developer.android.com/build/migrate-to-ksp)
- [KSP overview](https://kotlinlang.org/docs/ksp-overview.html)
- [Issue Tracker #173030256](https://issuetracker.google.com/issues/173030256)
- [Compose Compiler Gradle plugin](https://developer.android.com/develop/ui/compose/compiler)