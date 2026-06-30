<html><head></head><body><h1>Q) 18. Activity 또는 Fragment 간에 데이터를 어떻게 전달하나요?</h1>
<p>전달 대상과 상황에 따라 방법이 나뉜다. 크게 <strong>Intent</strong>(Activity 간), <strong>Bundle/arguments</strong>(Fragment 간), <strong>Safe Args</strong>(타입 세이프), <strong>Shared ViewModel</strong>(같은 Activity 내 Fragment 공유), <strong>Fragment Result API</strong>(일회성 결과 반환)가 있다.</p>

방법 | 용도 | 핵심
-- | -- | --
Intent + extra | Activity → Activity | putExtra() / getIntent()
Bundle (arguments) | Fragment → Fragment | arguments에 Bundle 담기
Safe Args | Fragment → Fragment | 컴파일 타임 타입 세이프
Shared ViewModel | 같은 Activity 내 Fragment ↔ Fragment | 상태 공유, 결합도 ↓
Fragment Result API | 일회성 결과 (A→B→A) | 직접 참조 없이 결과 전달


<hr>
<h2>1. Activity 간 — Intent</h2>
<pre><code class="language-kotlin">// 전달
val intent = Intent(this, SecondActivity::class.java).apply {
    putExtra("USER_NAME", "John Doe")
    putExtra("USER_AGE", 25)
}
startActivity(intent)

// 수신
val userName = intent.getStringExtra("USER_NAME")
val userAge = intent.getIntExtra("USER_AGE", 0)
</code></pre>
<h2>2. Fragment 간 — Bundle(arguments)</h2>
<pre><code class="language-kotlin">// 전달
val fragment = SecondFragment().apply {
    arguments = Bundle().apply {
        putString("USER_NAME", "John Doe")
        putInt("USER_AGE", 25)
    }
}

// 수신
val userName = arguments?.getString("USER_NAME")
val userAge = arguments?.getInt("USER_AGE")
</code></pre>
<h2>3. Jetpack Navigation + Safe Args (타입 세이프)</h2>
<p>내비게이션 그래프에 <code>&lt;argument&gt;</code>를 정의하면, <strong>컴파일 타임에 Directions/Args 클래스가 자동 생성</strong>된다.</p>
<pre><code class="language-kotlin">// 전달 (FirstFragment)
val action = FirstFragmentDirections
    .actionFirstFragmentToSecondFragment(username = "skydoves")
findNavController().navigate(action)

// 수신 (SecondFragment)
val username = arguments?.let {
    SecondFragmentArgs.fromBundle(it).username
}
</code></pre>
<p><strong>장점</strong>: 인수가 컴파일 타임에 검사돼 런타임 오류가 줄고, 생성된 클래스 덕분에 데이터 핸들링 코드 가독성이 좋아진다.</p>
<h2>4. Shared ViewModel (같은 Activity 내 Fragment 공유)</h2>
<p><code>activityViewModels()</code>로 ViewModel 범위를 <strong>Activity로 지정</strong>하면, 그 Activity의 여러 Fragment가 <strong>같은 인스턴스를 공유</strong>한다. Fragment 간 직접 의존성 없이, 각 Fragment 생명주기에 맞춰 반응형으로 데이터를 받는다. 공식 문서 권장 방식 중 하나.</p>
<pre><code class="language-kotlin">class SharedViewModel : ViewModel() {
    private val _userData = MutableStateFlow&lt;User?&gt;(null)
    val userData: StateFlow&lt;User?&gt; = _userData
    fun setUserData(user: User) { _userData.value = user }
}

// 송신 Fragment
class FirstFragment : Fragment() {
    private val sharedViewModel: SharedViewModel by activityViewModels()
    fun updateUser(user: User) = sharedViewModel.setUserData(user)
}

// 수신 Fragment
class SecondFragment : Fragment() {
    private val sharedViewModel: SharedViewModel by activityViewModels()
    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        viewLifecycleOwner.lifecycleScope.launch {
            viewLifecycleOwner.repeatOnLifecycle(Lifecycle.State.RESUMED) {
                sharedViewModel.userData.collectLatest { user -&gt; /* ... */ }
            }
        }
    }
}
</code></pre>
<hr>
<h2>Pro Tip — Fragment Result API (일회성 결과 전달)</h2>
<p>Fragment 1.3.0+ 에서 각 <code>FragmentManager</code>가 <code>FragmentResultOwner</code>를 구현하여, <strong>Fragment끼리 직접 참조 없이</strong> 결과를 주고받을 수 있다. QR 스캔, 입력 다이얼로그, 폼 제출처럼 <strong>A→B→A</strong> 흐름에 적합하다.</p>
<pre><code class="language-kotlin">// 수신 Fragment A — 리스너 등록
parentFragmentManager.setFragmentResultListener("requestKey", this) { _, bundle -&gt;
    val result = bundle.getString("bundleKey")
    // 결과 처리
}

// 송신 Fragment B — 결과 전달
parentFragmentManager.setFragmentResult("requestKey", bundleOf("bundleKey" to result))
</code></pre>
<p><strong>동작 규칙 (면접 포인트):</strong></p>
<ul>
<li><strong>키–리스너 1:1</strong>: 한 키에 리스너 하나, 결과 하나.</li>
<li><strong>최신값 덮어쓰기</strong>: 리스너 활성화 전 여러 번 설정되면 마지막 값만 남음.</li>
<li><strong>소비 후 삭제</strong>: 수신·처리되면 FragmentManager에서 제거됨.</li>
<li><strong>백 스택의 Fragment는 못 받음</strong>: pop돼서 <code>STARTED</code> 상태여야 수신.</li>
<li><strong>이미 활성이면 즉시 트리거</strong>: B가 결과 설정 시 A가 활성 상태면 즉시 실행.</li>
</ul>
<p>→ 느슨한 결합 + 생명주기 인지 통신을 보장한다.</p>
<hr>
<h2>실전 질문</h2>
<p><strong>Q) 같은 Activity 내 Fragment 간 데이터 전달에 어떤 방법이 효과적이며, ViewModel을 쓰면 Bundle이나 직접 Fragment 트랜잭션 대비 어떤 이점이 있나요?</strong></p>
<p>같은 Activity 내라면 <strong>Shared ViewModel(<code>activityViewModels()</code>)</strong> 이 가장 효과적이다. Bundle/트랜잭션 방식 대비 이점:</p>
<ul>
<li><strong>결합도 분리</strong>: Fragment끼리 서로를 직접 참조하지 않아도 된다. Bundle 전달은 보내는 쪽이 받는 Fragment를 알아야 하지만, ViewModel은 공유 저장소를 거치므로 의존성이 사라진다.</li>
<li><strong>생명주기 안전성</strong>: 구성 변경(화면 회전)에도 ViewModel이 살아남아 데이터가 유지된다. Bundle은 매 전달마다 다시 넘겨야 한다.</li>
<li><strong>반응형</strong>: StateFlow/LiveData로 데이터 변경 시 자동으로 수신 측이 갱신된다. Bundle은 전달 시점의 스냅샷 한 번뿐이다.</li>
<li><strong>양방향·다대다</strong>: 여러 Fragment가 같은 인스턴스를 공유해 자유롭게 읽고 쓴다.</li>
</ul>
<p>단, 일회성 결과 반환만 필요하면 ViewModel보다 <strong>Fragment Result API</strong>가 더 가볍고 적합하다. 상황에 맞게 선택하는 게 핵심이다.</p></body></html>