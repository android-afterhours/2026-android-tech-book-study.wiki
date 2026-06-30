<html><head></head><body><h1>Q) 19. 화면 회전과 같은 구성 변경이 발생하면 Activity에 어떤 변화가 생기나요?</h1>
<p>구성 변경(화면 회전, 다크/라이트 테마, 글꼴 크기, 언어 등)이 발생하면, 시스템은 새 구성에 맞는 리소스를 적용하기 위해 <strong>기본적으로 현재 Activity를 소멸시키고 다시 생성</strong>한다.</p>
<h2>기본 동작</h2>
<ol>
<li><strong>소멸 → 재생성</strong>: <code>onPause()</code> → <code>onStop()</code> → <code>onDestroy()</code> 순으로 종료된 뒤, <code>onCreate()</code>부터 다시 시작된다.</li>
<li><strong>리소스 재로드</strong>: 새 구성에 맞춰 레이아웃·드로어블·문자열 등 리소스를 다시 로드한다.</li>
<li><strong>데이터 손실 위험</strong>: 재생성 과정에서 메모리상의 UI 상태가 날아갈 수 있어, 별도 보존 수단이 필요하다.</li>
</ol>
<h2>재생성을 유발하는 구성 변경</h2>
<p>화면 회전(가로↔세로), 다크/라이트 테마 전환, 글꼴 크기 변경, 시스템 언어 변경 → 각각 해당 리소스를 다시 로드한다.</p>
<h2>상태 보존 방법</h2>

방법 | 특징
-- | --
onSaveInstanceState() / 복원 | 작은 임시 UI 상태(입력값 등)를 Bundle에 저장. 프로세스 종료에도 일부 대응.
ViewModel | 구성 변경에도 살아남음. 큰/복잡한 데이터에 적합. (단, 프로세스 종료 시엔 사라짐)


<pre><code class="language-kotlin">override fun onSaveInstanceState(outState: Bundle) {
    super.onSaveInstanceState(outState)
    outState.putString("user_input", editText.text.toString())
}

override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)
    setContentView(R.layout.activity_main)
    editText.setText(savedInstanceState?.getString("user_input"))
}
</code></pre>
<h2>재생성 피하기 — <code>android:configChanges</code></h2>
<p>매니페스트에 <code>android:configChanges</code>를 선언하면 시스템이 <strong>소멸·재생성을 생략</strong>하고, 대신 <code>onConfigurationChanged()</code>를 호출한다. 변경 처리 책임이 개발자에게 넘어온다.</p>
<pre><code class="language-xml">&lt;activity
    android:name=".MainActivity"
    android:configChanges="orientation|screenSize|keyboardHidden" /&gt;
</code></pre>
<pre><code class="language-kotlin">override fun onConfigurationChanged(newConfig: Configuration) {
    super.onConfigurationChanged(newConfig)
    when (newConfig.orientation) {
        Configuration.ORIENTATION_LANDSCAPE -&gt; { /* 가로 처리 */ }
        Configuration.ORIENTATION_PORTRAIT  -&gt; { /* 세로 처리 */ }
    }
}
</code></pre>
<blockquote>
<p>주의: 편해 보이지만 리소스 자동 갱신(레이아웃 교체 등)을 잃게 되므로 <strong>남용은 권장되지 않는다.</strong> 직접 처리할 자신이 있는 단순 케이스에만.</p>
</blockquote>
<hr>
<h2>실전 질문</h2>
<p><strong>Q) 구성 변경으로 인한 Activity 재생성 중 데이터 손실을 어떻게 보존·복원하며, UI 상태를 어떻게 복구하나요?</strong></p>
<p>재생성 시 데이터가 날아가지 않게 하려면 <strong>저장 시점과 복원 시점</strong>을 짝지어 처리한다.</p>
<ul>
<li><strong><code>onSaveInstanceState(outState)</code></strong> 에서 임시 UI 상태(입력값, 스크롤 위치, 체크 상태 등)를 Bundle에 담는다.</li>
<li>재생성 후 <strong><code>onCreate(savedInstanceState)</code></strong> 또는 <strong><code>onRestoreInstanceState()</code></strong> 에서 그 Bundle을 꺼내 UI에 다시 반영한다.</li>
<li>이 Bundle은 <strong>작은 임시 데이터용</strong>이며, 큰 데이터나 비즈니스 로직 상태는 <strong>ViewModel</strong>로 관리하는 게 낫다. ViewModel은 구성 변경에도 인스턴스가 유지돼 별도 직렬화 없이 데이터가 보존된다.</li>
</ul>
<p><strong>역할 구분이 핵심</strong>: 화면에 묶인 소량 UI 상태 → <code>onSaveInstanceState()</code>, 화면과 독립적인 데이터 → ViewModel. 둘을 함께 쓰면 구성 변경은 물론(ViewModel), 시스템에 의한 프로세스 종료 상황(SavedInstanceState)까지 폭넓게 대응할 수 있다.</p></body></html><html><head></head><body><h1>Q) 19. 화면 회전과 같은 구성 변경이 발생하면 Activity에 어떤 변화가 생기나요?</h1>
<p>구성 변경(화면 회전, 다크/라이트 테마, 글꼴 크기, 언어 등)이 발생하면, 시스템은 새 구성에 맞는 리소스를 적용하기 위해 <strong>기본적으로 현재 Activity를 소멸시키고 다시 생성</strong>한다.</p>
<h2>기본 동작</h2>
<ol>
<li><strong>소멸 → 재생성</strong>: <code>onPause()</code> → <code>onStop()</code> → <code>onDestroy()</code> 순으로 종료된 뒤, <code>onCreate()</code>부터 다시 시작된다.</li>
<li><strong>리소스 재로드</strong>: 새 구성에 맞춰 레이아웃·드로어블·문자열 등 리소스를 다시 로드한다.</li>
<li><strong>데이터 손실 위험</strong>: 재생성 과정에서 메모리상의 UI 상태가 날아갈 수 있어, 별도 보존 수단이 필요하다.</li>
</ol>
<h2>재생성을 유발하는 구성 변경</h2>
<p>화면 회전(가로↔세로), 다크/라이트 테마 전환, 글꼴 크기 변경, 시스템 언어 변경 → 각각 해당 리소스를 다시 로드한다.</p>
<h2>상태 보존 방법</h2>

방법 | 특징
-- | --
onSaveInstanceState() / 복원 | 작은 임시 UI 상태(입력값 등)를 Bundle에 저장. 프로세스 종료에도 일부 대응.
ViewModel | 구성 변경에도 살아남음. 큰/복잡한 데이터에 적합. (단, 프로세스 종료 시엔 사라짐)


<pre><code class="language-kotlin">override fun onSaveInstanceState(outState: Bundle) {
    super.onSaveInstanceState(outState)
    outState.putString("user_input", editText.text.toString())
}

override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)
    setContentView(R.layout.activity_main)
    editText.setText(savedInstanceState?.getString("user_input"))
}
</code></pre>
<h2>재생성 피하기 — <code>android:configChanges</code></h2>
<p>매니페스트에 <code>android:configChanges</code>를 선언하면 시스템이 <strong>소멸·재생성을 생략</strong>하고, 대신 <code>onConfigurationChanged()</code>를 호출한다. 변경 처리 책임이 개발자에게 넘어온다.</p>
<pre><code class="language-xml">&lt;activity
    android:name=".MainActivity"
    android:configChanges="orientation|screenSize|keyboardHidden" /&gt;
</code></pre>
<pre><code class="language-kotlin">override fun onConfigurationChanged(newConfig: Configuration) {
    super.onConfigurationChanged(newConfig)
    when (newConfig.orientation) {
        Configuration.ORIENTATION_LANDSCAPE -&gt; { /* 가로 처리 */ }
        Configuration.ORIENTATION_PORTRAIT  -&gt; { /* 세로 처리 */ }
    }
}
</code></pre>
<blockquote>
<p>주의: 편해 보이지만 리소스 자동 갱신(레이아웃 교체 등)을 잃게 되므로 <strong>남용은 권장되지 않는다.</strong> 직접 처리할 자신이 있는 단순 케이스에만.</p>
</blockquote>
<hr>
<h2>실전 질문</h2>
<p><strong>Q) 구성 변경으로 인한 Activity 재생성 중 데이터 손실을 어떻게 보존·복원하며, UI 상태를 어떻게 복구하나요?</strong></p>
<p>재생성 시 데이터가 날아가지 않게 하려면 <strong>저장 시점과 복원 시점</strong>을 짝지어 처리한다.</p>
<ul>
<li><strong><code>onSaveInstanceState(outState)</code></strong> 에서 임시 UI 상태(입력값, 스크롤 위치, 체크 상태 등)를 Bundle에 담는다.</li>
<li>재생성 후 <strong><code>onCreate(savedInstanceState)</code></strong> 또는 <strong><code>onRestoreInstanceState()</code></strong> 에서 그 Bundle을 꺼내 UI에 다시 반영한다.</li>
<li>이 Bundle은 <strong>작은 임시 데이터용</strong>이며, 큰 데이터나 비즈니스 로직 상태는 <strong>ViewModel</strong>로 관리하는 게 낫다. ViewModel은 구성 변경에도 인스턴스가 유지돼 별도 직렬화 없이 데이터가 보존된다.</li>
</ul>
<p><strong>역할 구분이 핵심</strong>: 화면에 묶인 소량 UI 상태 → <code>onSaveInstanceState()</code>, 화면과 독립적인 데이터 → ViewModel. 둘을 함께 쓰면 구성 변경은 물론(ViewModel), 시스템에 의한 프로세스 종료 상황(SavedInstanceState)까지 폭넓게 대응할 수 있다.</p></body></html>