전달 대상과 상황에 따라 방법이 나뉩니다. 크게 **Intent**(Activity 간), **Bundle/arguments**(Fragment 간), **Safe Args**(타입 세이프), **Shared ViewModel**(같은 Activity 내 Fragment 공유), **Fragment Result API**(일회성 결과 반환)가 있습니다.
 
| 방법 | 용도 | 핵심 |
|---|---|---|
| Intent + extra | Activity → Activity | `putExtra()` / `getIntent()` |
| Bundle (arguments) | Fragment → Fragment | arguments에 Bundle 담기 |
| Safe Args | Fragment → Fragment | 컴파일 타임 타입 세이프 |
| Shared ViewModel | 같은 Activity 내 Fragment ↔ Fragment | 상태 공유, 결합도 ↓ |
| Fragment Result API | 일회성 결과 (A→B→A) | 직접 참조 없이 결과 전달 |
 
---
 
## 1. Activity 간 — Intent
 
```kotlin
// 전달
startActivity(Intent(this, SecondActivity::class.java).apply {
    putExtra("USER_NAME", "John")
    putExtra("USER_AGE", 25)
})
 
// 수신
val name = intent.getStringExtra("USER_NAME")
val age = intent.getIntExtra("USER_AGE", 0)
```
 
## 2. Fragment 간 — Bundle(arguments)
 
```kotlin
// 전달
val fragment = SecondFragment().apply {
    arguments = bundleOf("USER_NAME" to "John", "USER_AGE" to 25)
}
 
// 수신
val name = arguments?.getString("USER_NAME")
val age = arguments?.getInt("USER_AGE")
```
 
## 3. Jetpack Navigation + Safe Args (타입 세이프)
 
내비게이션 그래프에 `<argument>`를 정의하면 **컴파일 타임에 Directions/Args 클래스가 자동 생성**됩니다.
 
```kotlin
// 전달
val action = FirstFragmentDirections.actionFirstToSecond(username = "skydoves")
findNavController().navigate(action)
 
// 수신
val username = SecondFragmentArgs.fromBundle(requireArguments()).username
```
 
**장점**: 인수가 컴파일 타임에 검사돼 런타임 오류가 줄고, 생성된 클래스 덕분에 데이터 핸들링 코드 가독성이 좋아집니다.
 
## 4. Shared ViewModel (같은 Activity 내 Fragment 공유)
 
`activityViewModels()`로 ViewModel 범위를 **Activity로 지정**하면, 그 Activity의 여러 Fragment가 **같은 인스턴스를 공유**합니다. Fragment 간 직접 의존성 없이, 각 Fragment 생명주기에 맞춰 반응형으로 데이터를 받습니다. 공식 문서가 권장하는 방식 중 하나입니다.
 
```kotlin
class SharedViewModel : ViewModel() {
    private val _user = MutableStateFlow<User?>(null)
    val user: StateFlow<User?> = _user
    fun setUser(user: User) { _user.value = user }
}
 
// 송신 Fragment
private val vm: SharedViewModel by activityViewModels()
vm.setUser(user)
 
// 수신 Fragment
private val vm: SharedViewModel by activityViewModels()
 
viewLifecycleOwner.lifecycleScope.launch {
    viewLifecycleOwner.repeatOnLifecycle(Lifecycle.State.STARTED) {
        vm.user.collect { user -> /* ... */ }
    }
}
```
 
---
 
## Pro Tip — Fragment Result API (일회성 결과 전달)
 
Fragment 1.3.0+ 에서 각 `FragmentManager`가 `FragmentResultOwner`를 구현하여, **Fragment끼리 직접 참조 없이** 결과를 주고받을 수 있습니다. QR 스캔, 입력 다이얼로그, 폼 제출처럼 **A→B→A** 흐름에 적합합니다.
 
```kotlin
// 수신 Fragment A — 리스너 등록
parentFragmentManager.setFragmentResultListener("key", this) { _, bundle ->
    val result = bundle.getString("value")
}
 
// 송신 Fragment B — 결과 전달
parentFragmentManager.setFragmentResult("key", bundleOf("value" to result))
```
 
**동작 규칙 (면접 포인트):**
- **키–리스너 1:1** — 한 키에 리스너 하나, 결과 하나.
- **최신값 덮어쓰기** — 리스너 활성화 전 여러 번 설정되면 마지막 값만 남습니다.
- **소비 후 삭제** — 수신·처리되면 FragmentManager에서 제거됩니다.
- **백 스택의 Fragment는 못 받음** — pop돼서 `STARTED` 상태여야 수신합니다.
- **이미 활성이면 즉시 트리거** — B가 결과 설정 시 A가 활성 상태면 즉시 실행됩니다.
→ 느슨한 결합 + 생명주기 인지 통신을 보장합니다.
 
---
 
## 실전 질문
 
**Q) 같은 Activity 내 Fragment 간 데이터 전달에 어떤 방법이 효과적이며, ViewModel을 쓰면 Bundle이나 직접 Fragment 트랜잭션 대비 어떤 이점이 있나요?**
 
같은 Activity 내라면 **Shared ViewModel(`activityViewModels()`)** 이 가장 효과적입니다. Bundle/트랜잭션 방식 대비 이점은 다음과 같습니다.
 
- **결합도 분리** — Fragment끼리 서로를 직접 참조하지 않아도 됩니다. Bundle 전달은 보내는 쪽이 받는 Fragment를 알아야 하지만, ViewModel은 공유 저장소를 거치므로 의존성이 사라집니다.
- **생명주기 안전성** — 구성 변경(화면 회전)에도 ViewModel이 살아남아 데이터가 유지됩니다. Bundle은 매 전달마다 다시 넘겨야 합니다.
- **반응형** — StateFlow/LiveData로 데이터 변경 시 수신 측이 자동 갱신됩니다. Bundle은 전달 시점의 스냅샷 한 번뿐입니다.
- **양방향·다대다** — 여러 Fragment가 같은 인스턴스를 공유해 자유롭게 읽고 씁니다.
단, 일회성 결과 반환만 필요하면 ViewModel보다 **Fragment Result API**가 더 가볍고 적합합니다. 상황에 맞게 선택하는 것이 핵심입니다.