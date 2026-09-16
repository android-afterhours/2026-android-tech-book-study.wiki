<html><head></head><body><h1>Dp와 Sp 개념</h1>
<p>안드로이드 UI를 디자인할 때는 컴포넌트가 다양한 화면 크기와 해상도에 어떻게 적응하는지 고려해야 합니다. 이를 위해 사용하는 단위가 <strong>Dp(Density-independent Pixels)</strong> 와 <strong>Sp(Scale-independent Pixels)</strong> 입니다.</p>
<p><strong>Dp</strong> 는 패딩, 마진, 너비와 같은 UI 요소의 크기 단위로, 화면 밀도가 다른 기기에서 일관된 물리적 크기를 제공합니다. 160 DPI 화면의 물리적 픽셀 1개가 1 Dp에 해당하며, <code>100dp</code>는 mdpi에서 100px, xhdpi에서 200px, xxhdpi에서 300px로 렌더링됩니다.</p>
<p><strong>Sp</strong> 는 텍스트 크기에만 사용됩니다. Dp와 동일하게 화면 밀도를 반영하면서, 추가로 <strong>사용자의 글꼴 크기 환경 설정까지 반영</strong>합니다.</p>
<pre><code class="language-text">px = dp × (기기 DPI / 160) = dp × density

px = sp × density × fontScale
</code></pre>
<h1>Dp와 Sp의 주요 차이점</h1>
<p>두 단위의 차이는 <strong><code>fontScale</code> 하나뿐</strong>입니다. 사용자가 글꼴 크기 설정을 바꾸지 않았다면 <code>fontScale</code>은 1.0이므로 <code>16dp</code>와 <code>16sp</code>는 완전히 동일한 픽셀 값을 갖습니다.</p>
<ul>
<li><strong>목적</strong>: Dp는 View 크기·마진·패딩에, Sp는 텍스트 크기에 사용합니다.</li>
<li><strong>사용자 환경 설정</strong>: Sp는 사용자가 지정한 글꼴 크기를 반영하지만 Dp는 반영하지 않습니다.</li>
<li><strong>밀도 대응</strong>: 둘 다 화면 밀도에 따라 조절되며, Sp에는 접근성 설정이 추가로 적용됩니다.</li>
</ul>
<p>여기서 자주 놓치는 점이 있습니다. <strong>사용자가 조정할 수 있는 설정은 두 가지</strong>입니다.</p>

시스템 설정 | 영향을 주는 값 | 영향 범위
-- | -- | --
글꼴 크기 (Font size) | fontScale | Sp만
화면 크기 (Display size) | densityDpi | Dp와 Sp 모두


<p>따라서 "Dp를 쓰면 사용자 설정의 영향을 받지 않는다"는 생각은 정확하지 않습니다. 화면 크기 설정을 키우면 Dp도 함께 커집니다. 레이아웃 깨짐을 근본적으로 막으려면 단위를 바꾸는 것이 아니라 <strong>레이아웃을 유연하게 설계</strong>해야 합니다.</p>
<h1>Android 14의 비선형 글꼴 크기 조절</h1>
<p>Android 14(API 34)부터 글꼴 크기 조절 방식이 바뀌었습니다. Android 13까지는 선형이어서 <code>fontScale</code>이 2.0이면 모든 글자가 정확히 2배가 되었지만, Android 14부터는 <strong>글자 크기에 따라 배율이 달라집니다.</strong> 이미 큰 글자는 접근성을 위해 크게 키울 필요가 없다는 점을 반영한 것입니다.</p>
<pre><code class="language-text">[Android 13]  14sp 본문 → 28sp (2배)  /  32sp 제목 → 64sp (2배)
[Android 14]  14sp 본문 → 약 2배      /  32sp 제목 → 약 1.3배
</code></pre>
<p>알아야 할 점은 세 가지입니다.</p>
<ul>
<li><strong>최대 배율이 200%로 확대되었습니다.</strong> 접근성 요구 수준이 이전보다 높아졌습니다.</li>
<li><strong>비선형 보정은 Sp를 사용해야만 적용됩니다.</strong> 텍스트에 Dp를 쓰면 이 개선의 혜택을 전혀 받지 못합니다.</li>
<li><strong>"레이아웃이 깨지니 Dp를 쓰자"는 주장의 근거가 약해졌습니다.</strong> 큰 제목은 더 이상 2배로 커지지 않기 때문입니다.</li>
</ul>
<h1>텍스트에 Dp를 사용하는 것에 대하여</h1>
<p>일부 팀에서는 레이아웃 문제를 피하려고 텍스트 크기에 Sp 대신 Dp를 쓰기도 합니다. 그러나 이는 <strong>접근성 기능을 의도적으로 비활성화하는 선택</strong>에 가깝습니다. 저시력 사용자나 노안이 있는 사용자가 시스템 설정으로 글자를 키워도 해당 앱만 반영되지 않고, Android Lint가 경고를 발생시키며, Android 14의 비선형 스케일링 개선도 적용받지 못합니다.</p>
<p>정당한 예외는 좁습니다. Material Icons처럼 <strong>폰트로 렌더링되는 아이콘</strong>, 그래프 축 라벨처럼 <strong>캔버스 내부에서 픽셀 단위로 고정되어야 하는 텍스트</strong>, 워터마크 같은 장식 요소 정도입니다.</p>
<h1>Sp 사용 시 화면 깨짐 방지 전략</h1>
<p><strong>① 콘텐츠를 적절하게 감싸기</strong></p>
<p><code>wrap_content</code>로 설정하면 텍스트 크기에 따라 컨테이너가 확장되어 잘림을 피할 수 있습니다. 다만 <code>wrap_content</code>는 "내용만큼 커진다"는 의미이지 "다른 뷰와 겹치지 않는다"를 보장하지는 않습니다. 가로로 나란히 배치된 두 텍스트가 모두 <code>wrap_content</code>라면 폰트가 커질 때 서로 침범할 수 있습니다.</p>
<p><strong>② maxLines와 ellipsize는 신중하게 사용하기</strong></p>
<p>텍스트 확장을 제어할 수 있지만, <strong>글자를 키운 사용자에게 말줄임표만 보여주는 것은 접근성 관점에서는 실패</strong>입니다. 잘라내기보다 줄바꿈을 허용하는 방향이 바람직합니다.</p>
<p><strong>③ 중요한 컴포넌트의 크기는 Dp로 지정하기</strong></p>
<p>버튼처럼 일관된 크기가 필요한 컴포넌트는 크기를 Dp로, 내부 텍스트는 Sp로 지정합니다. 터치 영역은 Material 가이드라인에 따라 <code>minWidth</code>/<code>minHeight</code>로 최소 48dp를 확보합니다.</p>
<p><strong>④ 제약 조건으로 공간 분배하기</strong></p>
<p><code>ConstraintLayout</code>에서 텍스트 뷰를 <code>0dp</code>로 두고 체인이나 배리어를 사용하면, 텍스트가 확장되어도 다른 요소를 침범하지 않도록 공간을 나눌 수 있습니다.</p>
<pre><code class="language-xml">&lt;TextView
    android:layout_width="0dp"
    android:layout_height="wrap_content"
    android:textSize="16sp"
    app:layout_constraintStart_toStartOf="parent"
    app:layout_constraintEnd_toEndOf="parent"
    app:layout_constraintTop_toTopOf="parent" /&gt;
</code></pre>
<p><strong>⑤ 극단적인 배율에서는 레이아웃 구조 자체를 전환하기</strong></p>
<pre><code class="language-kotlin">if (LocalDensity.current.fontScale &gt; 1.5f) {
    Column { Label(); Value() }  // 가로 배치를 세로로 전환
} else {
    Row { Label(); Value() }
}
</code></pre>
<p><strong>⑥ 극단적인 글꼴 크기로 테스트하기</strong></p>
<p>가장 큰 시스템 글꼴 크기로 테스트하여 깨지거나 겹치는 컴포넌트를 찾아야 합니다. Compose에서는 <code>@Preview(fontScale = 2.0f)</code>로 미리보기에서 바로 확인할 수 있습니다.</p>
<p><strong>⑦ dimens 리소스로 값 관리하기</strong></p>
<p><code>res/values/dimens.xml</code>에 값을 정의하고 <code>res/values-sw600dp/</code>처럼 화면 크기별 리소스를 분리하면, 별도 분기 없이 적절한 값이 자동 선택됩니다.</p>
