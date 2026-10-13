## Q51. ViewBinding 요약

| 항목 | 내용 |
|---|---|
| 정의 | 레이아웃 XML마다 바인딩 클래스를 생성해 뷰에 직접 접근하게 해주는 기능 |
| 클래스 이름 | `activity_main.xml` → `ActivityMainBinding` (스네이크 → 파스칼 케이스 + `Binding`) |
| 사용 | `ActivityMainBinding.inflate(layoutInflater)` → `setContentView(binding.root)` → `binding.textView` |
| 활성화 | `buildFeatures { viewBinding = true }` |
| 타입 안전성 | 각 뷰의 정확한 타입으로 필드를 생성하므로 캐스팅 오류나 잘못된 ID 참조가 불가능 |
| Null 안전성 | 구성별(`layout`, `layout-land` 등) 레이아웃 중 일부에만 있는 뷰는 `@Nullable` 필드로 생성 → `?.` 처리 강제 |
| 기타 장점 | 보일러플레이트 감소, 바인딩 표현식이 없어 런타임 오버헤드가 적음 |
| vs findViewById | 뷰가 없으면 런타임에 null 반환 → 컴파일 단계에서 못 잡아 NPE 발생 가능 |
| vs DataBinding | DataBinding은 표현식과 양방향 바인딩을 지원하지만 무겁다. ViewBinding은 뷰 접근만 하므로 가볍다 |
| 참고 | 이전에는 ButterKnife(어노테이션 프로세싱)를 썼고, 지금은 deprecated |


```kotlin
// layout: title, sideMenu / layout-land: title만
val title: TextView     // 모든 구성에 있음 → non-null
val sideMenu: View?     // 일부 구성에만 있음 → nullable
```

## 실전 질문

**Q. ViewBinding은 findViewById() 대비 타입 안전성과 null 안전성을 어떻게 개선하나요?**

→ 컴파일 타임에 정확한 타입으로 필드를 생성하고, 일부 구성에만 있는 뷰는 nullable로 만들어 캐스팅 오류와 NPE를 런타임이 아닌 컴파일 단계에서 막습니다.

출처: [View binding | Android Developers](https://developer.android.com/topic/libraries/view-binding)