### 1. onCreateView()와 onDestroyView()의 목적

### onCreateView()

Fragment의 **UI(View 계층)를 처음 생성하는 시점**의 콜백입니다.

- LayoutInflater를 사용해 XML 레이아웃을 inflate하여 **루트 View를 반환**
- ViewBinding/DataBinding 인스턴스 초기화
- Fragment 객체는 이미 만들어진 상태이며, **여기서부터 View Lifecycle이 시작**됨

```kotlin
override fun onCreateView(
    inflater: LayoutInflater,
    container: ViewGroup?,
    savedInstanceState: Bundle?
): View {
    _binding = FragmentExampleBinding.inflate(inflater, container, false)
    return binding.root
}
```

### onDestroyView()

Fragment의 **View 계층이 제거되는 시점**의 콜백입니다.

- View가 화면에서 떨어져나가고 곧 소멸됨
- **Fragment 객체는 여전히 살아있을 수 있음** (BackStack에 들어간 경우)
- View와 관련된 모든 리소스를 정리해야 하는 마지막 기회

```kotlin
override fun onDestroyView() {
    super.onDestroyView()
    binding.recyclerView.adapter = null  // Adapter 참조 해제
    _binding = null                      // ViewBinding 참조 해제
}
```

---

### 2. 왜 별도의 콜백이 필요한가 — Fragment ≠ View 생명주기

Fragment의 가장 중요한 특징은 **Fragment 객체의 생명주기와 View의 생명주기가 분리**되어 있다는 점입니다. 공식 문서도 "프래그먼트의 뷰에는 프래그먼트의 Lifecycle과 독립적으로 관리되는 별도의 Lifecycle이 있습니다" 라고 명시합니다. ([[Fragment 생명주기](https://developer.android.com/guide/fragments/lifecycle?hl=ko)])

| 구분 | Fragment Lifecycle | View Lifecycle |
| --- | --- | --- |
| 시작 | `onCreate` | `onCreateView` |
| 종료 | `onDestroy` | `onDestroyView` |
| 길이 | 김 | **상대적으로 짧음** |
| 재생성 빈도 | 적음 | **잦음** (BackStack 복귀 시마다) |

**대표 시나리오 — BackStack에 들어간 Fragment**

```
Fragment A 표시 중 → Fragment B로 이동 (A는 BackStack에)
  ↓
A의 onPause → onStop → onDestroyView 호출
  ↓
A의 View Lifecycle: DESTROYED ❌
A의 Fragment Lifecycle: CREATED ✅ (Fragment 객체는 살아있음)
  ↓
뒤로가기로 A 복귀
  ↓
A의 onCreateView 다시 호출 → View 새로 생성
A의 onCreate는 호출되지 않음 (Fragment 객체 재사용)
```

즉, **하나의 Fragment 객체가 여러 개의 View 인스턴스를 거칠 수 있습니다.**

---

### 3. 뷰 리소스를 올바르게 처리하지 않으면 발생하는 문제

### 문제 1: ViewBinding 참조 누수

```kotlin
// ❌ 잘못된 코드
class MyFragment : Fragment() {
    private lateinit var binding: FragmentMyBinding

    override fun onCreateView(...): View {
        binding = FragmentMyBinding.inflate(inflater, container, false)
        return binding.root
    }
    // onDestroyView에서 정리 안 함 → 누수
}
```

BackStack 복귀 시 새 binding이 생성되지만, **이전 binding이 가리키던 View들은 GC되지 못해 메모리 누수**가 발생합니다.

### 문제 2: Observer가 죽은 View에 접근 → 크래시

```kotlin
// ❌ 잘못된 코드
override fun onCreateView(...) {
    viewModel.data.observe(this) { data ->  // this = Fragment LifecycleOwner
        binding.textView.text = data        // ⚠️ binding은 죽었는데 콜백은 살아있음
    }
}
```

Fragment가 BackStack에 있는 동안에도 Observer가 살아있어, ViewModel에서 데이터가 변경되면 **이미 destroyed된 View에 접근하려다 NPE/IllegalStateException** 발생.

**올바른 방법: viewLifecycleOwner 사용**

```kotlin
// ✅ 올바른 코드
override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
    viewModel.data.observe(viewLifecycleOwner) { data ->
        binding.textView.text = data  // View가 죽으면 자동으로 Observer 해제
    }
}
```

공식 문서는 그 이유를 "뷰의 Lifecycle에 액세스할 수 있으면 수명 주기 인식 구성요소가 프래그먼트의 뷰가 존재하는 동안에만 작업(예: 화면 표시 전용의 LiveData 관찰)해야 하는 상황에 유용"하다고 설명합니다. ([[Fragment 생명주기](https://developer.android.com/guide/fragments/lifecycle?hl=ko)])

### 문제 3: RecyclerView Adapter ↔︎ Fragment 순환 참조

Adapter가 Fragment의 콜백/리스너를 보관하는 경우, View 해제 시 함께 정리하지 않으면 Fragment 자체가 GC되지 않습니다.

```kotlin
override fun onDestroyView() {
    super.onDestroyView()
    binding.recyclerView.adapter = null  // Adapter 해제로 순환 참조 끊기
    _binding = null
}
```

---

### 4. 핵심 체크리스트

`onDestroyView()`에서 반드시 해야 할 일:

- ✅ `_binding = null` (ViewBinding/DataBinding) — 공식 문서: "이때 프래그먼트 뷰의 모든 참조를 삭제해야 합니다. 그래야 프래그먼트의 뷰에서 가비지를 수집할 수 있습니다." ([[Fragment 생명주기](https://developer.android.com/guide/fragments/lifecycle?hl=ko)])
- ✅ `recyclerView.adapter = null` (Adapter ↔︎ Fragment 순환 참조 끊기)
- ✅ Custom Listener·Callback 해제
- ✅ Animation·Animator 취소
- ✅ View에 보관한 Disposable·Job 취소

`Observer 등록 시` 반드시 지켜야 할 것:

- ✅ `LiveData.observe(viewLifecycleOwner)` (Fragment의 `this` 사용 금지) View 가 아닌 Fragment 생명주기이므로 
- ✅ `Flow.collect`는 `viewLifecycleOwner.lifecycleScope` + `repeatOnLifecycle`
- ✅ `onViewCreated`에서 등록 (onCreateView가 아닌)

> 참고: `onCreateView` 오버라이드는 **필수가 아닙니다**. 공식 문서는 대부분의 경우 `Fragment(@LayoutId)` 생성자로 레이아웃을 자동 inflate하고, 뷰 초기화·Observer 등록·어댑터 설정은 `onViewCreated`에서 하도록 권장합니다. ([[Fragment 생명주기](https://developer.android.com/guide/fragments/lifecycle?hl=ko)])
>


## 관련 질문

- [Flow collect 시에 repeatOnLifecycle(STARTED)가 기본인 이유](https://github.com/android-afterhours/2026-android-tech-book-study/issues/90)
- [Fragment와 Fragment 뷰 계층의 생명주기가 다른 부분에 대해서 설명해주세요](https://github.com/android-afterhours/2026-android-tech-book-study/issues/91)