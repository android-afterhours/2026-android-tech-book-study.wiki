# View와 ViewGroup의 차이점 

||View|ViewGroup|
|:---:|---|---|
|목적|콘텐츠를 표시하거나 사용자와 상호 작용하도록 설계된 단일 UI 요소|여러 자식 뷰를 구성하고 관리하기 위한 컨테이너|
|계층|UI 계층 구조의 잎 노드 (leaf node), 다른 뷰 포함 불가|여러 자식 뷰 또는 다른 ViewGroup 요소를 포함 가능한 브랜치 노드|
|레이아웃 동작|레이아웃 매개변수에 의해 정의된 자체적인 크기와 위치 보유|LinearLayout, ConstraintLayout과 같이 정의된 레이아웃 규칙을 사용하여 자식 뷰의 크기와 위치 결정|
|상호작용 처리|터치 및 키 이벤트 처리 가능|onInterceptTouchEvent 같은 메서드로 자식 뷰의 이벤트 가로챌 수 있음|
|성능|-|계층 구조로 인해 렌더링 복잡성 증가, 중첩된 ViewGroup을 과도하게 사용하면 렌더링 시간 증가 및 UI 업데이트 지연 같은 성능 문제 발생|

# 실전 질문 

## requestLayout(), invalidate(), postInvalidate() 

>Q) View 생명주기에서 requestLayout(), invalidate(), postInvalidate()가 어떻게 작동하는지 설명하고 각각 언제 사용해야 하나요? 

## View 생명주기와 Activity 생명주기 

>Q) View 생명주기는 Activity 생명주기와 어떻게 다르며, 효율적인 UI 렌더링을 위해 둘다 이해하는 것이 왜 중요한가요? 

# 관련 추가 질문 

- [[Q34] 뷰 렌더링 시간을 증가시키는 요소](https://github.com/android-afterhours/2026-android-tech-book-study/issues/135)
- [[Q34] 뷰 계층 구조 문제 해결 정리 요청](https://github.com/android-afterhours/2026-android-tech-book-study/issues/131)
