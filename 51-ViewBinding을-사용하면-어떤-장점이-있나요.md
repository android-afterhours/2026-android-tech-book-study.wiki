## Q51. ViewBinding 요약

| 항목 | 내용 |
|---|---|
| 정의 | 레이아웃 XML마다 바인딩 클래스를 생성해 뷰에 직접 접근하게 해주는 기능 |
| 클래스 이름 | `activity_main.xml` → `ActivityMainBinding` (스네이크 → 파스칼 케이스 + `Binding`) |
| 사용 | `ActivityMainBinding.inflate(layoutInflater)` → `setContentView(binding.root)` → `binding.textView` |
| 활성화 | `buildFeatures { viewBinding = true }` |
| 생성 방식 | 빌드 시 AGP가 레이아웃 XML을 보고 바로 생성 (어노테이션 프로세싱 X → 빌드 빠름, DataBinding 비교는 Q52 참고) |
| 타입 안전성 | 각 뷰의 정확한 타입으로 필드를 생성하므로 캐스팅 오류나 잘못된 ID 참조가 불가능 |
| Null 안전성 | 구성별(`layout`, `layout-land` 등) 레이아웃 중 일부에만 있는 뷰는 `@Nullable` 필드로 생성 → `?.` 처리 강제 |
| 기타 장점 | 보일러플레이트 감소, 바인딩 표현식이 없어 런타임 오버헤드가 적음 |
| vs findViewById | 뷰가 없으면 런타임에 null 반환 → 컴파일 단계에서 못 잡아 NPE 발생 가능 |
| 참고 | 이전에는 ButterKnife(어노테이션 프로세싱)를 썼고, 지금은 deprecated |

```kotlin
// layout: title, sideMenu / layout-land: title만
val title: TextView     // 모든 구성에 있음 → non-null
val sideMenu: View?     // 일부 구성에만 있음 → nullable
```

## 실전 질문

**Q. ViewBinding은 findViewById() 대비 타입 안전성과 null 안전성을 어떻게 개선하나요?**

→ 컴파일 타임에 정확한 타입으로 필드를 생성하고, 일부 구성에만 있는 뷰는 nullable로 만들어 캐스팅 오류와 NPE를 런타임이 아닌 컴파일 단계에서 막습니다.

## 기타 질문

| 질문 | 한 줄 답변 |
|---|---|
| Fragment에서 ViewBinding을 쓸 때 주의할 점은? | Fragment는 뷰보다 오래 살기 때문에 `onDestroyView()`에서 `_binding = null`로 해제해야 메모리 누수를 막을 수 있음 |
| 바인딩 클래스는 언제, 어떻게 생성되나? | 빌드 시 AGP가 생성하고, 어노테이션 프로세싱이 없어서 빌드가 빠름 |
| findViewById와 성능 차이는? | ViewBinding은 `inflate` 시점에 한 번만 찾아 필드에 캐싱하므로 반복 탐색 비용이 없음 |

```kotlin
// Fragment 패턴
private var _binding: FragmentMainBinding? = null
private val binding get() = _binding!!

override fun onCreateView(inflater: LayoutInflater, container: ViewGroup?, s: Bundle?): View {
    _binding = FragmentMainBinding.inflate(inflater, container, false)
    return binding.root
}

override fun onDestroyView() {
    super.onDestroyView()
    _binding = null
}
```

출처: [View binding | Android Developers](https://developer.android.com/topic/libraries/view-binding)