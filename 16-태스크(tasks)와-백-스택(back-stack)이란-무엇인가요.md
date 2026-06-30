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


<p>핵심 포인트: standard·singleTop은 <strong>현재 태스크 안에서 인스턴스 개수</strong>를 다루는 모드이고, singleTask·singleInstance는 <strong>태스크 자체의 구성과 격리</strong>까지 바꾸는 모드다.</p></body></html>