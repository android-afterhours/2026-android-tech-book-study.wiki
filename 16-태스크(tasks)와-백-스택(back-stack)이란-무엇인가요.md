<html><head></head><body><h1>Q) 16. 태스크(tasks)와 백 스택(back stack)이란 무엇인가요?</h1>
<p><strong>태스크</strong>는 사용자가 하나의 목표를 달성하기 위해 상호 작용하는 Activity의 집합이고, <strong>백 스택</strong>은 그 태스크 안에서 Activity의 탐색 기록을 LIFO로 관리하는 구조다. 동작은 <strong>런치 모드</strong>(Manifest, 정적)와 <strong>인텐트 플래그</strong>(런타임, 동적)로 제어한다.</p>
<h2>알아둘 점</h2>
<ul>
<li>태스크는 <strong>앱 경계를 넘을 수 있다.</strong> Intent와 런치 모드 구성에 따라 하나의 태스크가 여러 앱의 Activity를 포함할 수 있다. (예: 앱에서 링크 클릭 → 같은 태스크 안에서 브라우저 열림)</li>
<li>그래서 면접에서 갈리는 핵심은 기본 동작이 아니라, <strong>런치 모드와 플래그가 백 스택을 어떻게 바꾸는가</strong>이다.</li>
</ul>
<hr>
<h2>런치 모드</h2>

모드 | 핵심
-- | --
singleTop | 인스턴스가 스택 맨 위에 있을 때만 재사용, onNewIntent() 호출. 위에 없으면 새로 생성됨.
singleTask | 태스크 내 인스턴스 1개만 유지. 존재하면 맨 앞으로 + onNewIntent(). 진입점 Activity에 적합.
singleInstance | singleTask + 자기만의 독립 태스크. 그 태스크엔 다른 Activity가 절대 못 들어옴.


<p><strong>singleTask vs singleInstance</strong> (자주 나오는 질문):</p>
<ul>
<li>둘 다 인스턴스는 1개.</li>
<li>차이는 <strong>태스크 공유 여부.</strong> singleTask는 같은 태스크에 다른 Activity가 쌓일 수 있지만, singleInstance는 단독 태스크에 격리된다.</li>
</ul>
<hr>
<h2>인텐트 플래그</h2>
<ul>
<li><strong><code>FLAG_ACTIVITY_NEW_TASK</code></strong> — 새 태스크에서 시작 / 이미 있으면 맨 앞으로.</li>
<li><strong><code>FLAG_ACTIVITY_CLEAR_TOP</code></strong> — 백 스택에 이미 있으면, <strong>그 위 Activity 전부 제거</strong> 후 기존 인스턴스가 처리.</li>
<li><strong><code>FLAG_ACTIVITY_SINGLE_TOP</code></strong> — 맨 위에 있으면 새 인스턴스 안 만듦 (보통 다른 플래그와 조합).</li>
<li><strong><code>FLAG_ACTIVITY_NO_HISTORY</code></strong> — 백 스택에 안 쌓임 → 떠나면 사라짐.</li>
</ul>
<hr>
<h2>예제</h2>
<pre><code class="language-kotlin">val intent = Intent(this, SecondActivity::class.java).apply {
    flags = Intent.FLAG_ACTIVITY_NEW_TASK or Intent.FLAG_ACTIVITY_CLEAR_TOP
}
startActivity(intent)
</code></pre>
<p><code>NEW_TASK + CLEAR_TOP</code> 조합: 스택에 <code>SecondActivity</code>가 없으면 새 태스크에서 시작, 있으면 그 위를 전부 비우고 시작.</p>
<hr>
<h2>실전 질문</h2>
<ul>
<li><strong>Q)</strong> singleTask와 singleInstance의 차이 + 각각 언제 쓰나?</li>
<li><strong>Q)</strong> 런치 모드 각 타입이 태스크/백 스택 동작에 미치는 영향은?</li>
</ul></body></html>