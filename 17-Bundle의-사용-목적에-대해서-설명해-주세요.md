<html><head></head><body><h1>Q) 17. Bundle의 사용 목적에 대해서 설명해 주세요.</h1>
<p><strong>Bundle</strong>은 컴포넌트(Activity·Fragment·Service) 간에 데이터를 전달하는 <strong>키–값 구조</strong>다. 키는 String, 값은 기본 타입 / <code>Serializable</code> / <code>Parcelable</code> / 또 다른 Bundle이 될 수 있다. OS가 직렬화해서 다루기 쉽도록 설계돼 있어, <strong>작은 용량의 데이터</strong> 전달에 적합하다.</p>
<h2>알아둘 점</h2>
<ul>
<li><strong>대용량 데이터는 부적합.</strong> TransactionTooLargeException이 날 수 있어, 큰 데이터는 ID만 넘기고 실제 데이터는 DB/저장소에서 다시 조회하는 식으로 처리한다.</li>
<li><code>Intent.putExtra()</code>, Fragment의 <code>arguments</code>는 내부적으로 모두 <strong>Bundle에 패키징</strong>된다. 즉 우리가 직접 Bundle을 안 만들어도 뒤에서 Bundle이 쓰이고 있다.</li>
<li>객체를 담을 땐 <code>Serializable</code>보다 <strong><code>Parcelable</code>이 안드로이드에 최적화돼 성능상 유리</strong>하다.</li>
</ul>
<h2>주요 사용 사례</h2>

사례 | 방법
-- | --
Activity 간 전달 | Intent의 extra에 담아 전달
Fragment 간 전달 | setArguments() / getArguments()
상태 저장·복원 | onSaveInstanceState() / onRestoreInstanceState() (구성 변경 대응)
Service에 전달 | start/bind 시 데이터 운반


<h2>예제</h2>
<pre><code class="language-kotlin">// Activity 간 전달
val intent = Intent(this, ActivityB::class.java).apply {
    putExtra("user_name", "John Doe")
    putExtra("user_age", 25)
}
startActivity(intent)

// 수신
val name = intent.getStringExtra("user_name")
val age = intent.getIntExtra("user_age", -1)
</code></pre>
<pre><code class="language-kotlin">// Fragment 간 전달
val fragment = MyFragment().apply {
    arguments = Bundle().apply {
        putString("user_name", "Jane Doe")
        putInt("user_age", 30)
    }
}

// 수신
val name = arguments?.getString("user_name")
val age = arguments?.getInt("user_age")
</code></pre>
<pre><code class="language-kotlin">// 상태 저장·복원 (화면 회전 등 구성 변경 대응)
override fun onSaveInstanceState(outState: Bundle) {
    super.onSaveInstanceState(outState)
    outState.putString("user_input", editText.text.toString())
}

override fun onRestoreInstanceState(savedInstanceState: Bundle) {
    super.onRestoreInstanceState(savedInstanceState)
    editText.setText(savedInstanceState.getString("user_input"))
}
</code></pre>
<h2>실전 질문</h2>
<p><strong>Q) 구성 변경 중 <code>onSaveInstanceState()</code>는 UI 상태를 보존하기 위해 Bundle을 어떻게 활용하며, Bundle에 어떤 유형의 데이터를 담을 수 있나요?</strong></p>
<p>화면 회전 같은 <strong>구성 변경 시 Activity가 파괴 후 재생성</strong>되는데, 이때 <code>onSaveInstanceState(outState: Bundle)</code>에서 임시 UI 상태를 outState Bundle에 담아두면 시스템이 보관했다가, 재생성 시 <code>onCreate()</code> 또는 <code>onRestoreInstanceState()</code>로 그 Bundle을 다시 넘겨준다. 여기서 값을 꺼내 UI를 복원한다.</p>
<p>담을 수 있는 데이터 유형:</p>
<ul>
<li><strong>기본 타입</strong> (Int, String, Boolean 등)</li>
<li><strong><code>Serializable</code></strong> 객체</li>
<li><strong><code>Parcelable</code></strong> 객체 (안드로이드 최적화, 권장)</li>
<li><strong>또 다른 Bundle</strong></li>
</ul>
<p>주의: 이 Bundle은 <strong>일시적 UI 상태 보존용</strong>이지 영구 저장 수단이 아니다. 용량도 작아야 하므로, 영속 데이터는 DB나 DataStore 등에 따로 저장한다.</p></body></html>