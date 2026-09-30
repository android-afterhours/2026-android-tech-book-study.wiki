# Q47. Window란 무엇인가요?

> Activity나 다른 UI 컴포넌트의 모든 뷰를 담는 최상위 컨테이너. 앱 UI와 디스플레이를 잇는 다리 역할로, Activity·Dialog·Toast 모두 Window에 연결됨

## Window의 주요 특징

### 1. DecorView

Window가 포함하는 뷰 계층의 루트. 상태 표시줄·내비게이션 바 영역과 앱 콘텐츠 영역을 포함한다.

### 2. 레이아웃 매개변수

크기, 위치, 가시성 등을 `WindowManager.LayoutParams`로 정의하며 코드로 커스텀 가능.

### 3. 입력 처리

터치·키 이벤트를 받아 적절한 View로 전달한다.

### 4. 애니메이션 및 전환 / 시스템 UI 처리

화면 열기·닫기 전환 애니메이션을 지원하고, 상태 표시줄·내비게이션 바를 표시하거나 숨길 수 있다.

### Window 관리와 사용 사례

시스템 서비스 `WindowManager`가 윈도우 추가·제거·갱신을 담당해 앱 윈도우, 시스템 다이얼로그, 알림 등이 공존하도록 한다.

- Activity Window 커스텀: `getWindow()`로 전체 화면, 배경색 등 변경
- Dialog: 별도 Window 위에 구현되어 다른 UI 위에 뜬다
- 오버레이: `TYPE_APPLICATION_OVERLAY`로 다른 앱 위에 표시
- 멀티 윈도우: 분할 화면, PIP 지원

## Pro Tips for Mastery: WindowManager란 무엇인가요?

- 윈도우의 배치, 크기, z-순서, 포커스, 터치를 관리하는 시스템 서비스. `getSystemService(WINDOW_SERVICE)`로 접근.
- `addView()` / `updateViewLayout()` / `removeView()`로 Activity 밖에 뷰(플로팅 위젯 등)를 직접 띄움
- 오버레이는 8.0+부터 `TYPE_APPLICATION_OVERLAY`, `SYSTEM_ALERT_WINDOW` 특수 권한 필요.

## Pro Tips for Mastery: PopupWindow란 무엇인가요?

- 기존 레이아웃 위 특정 위치에 뜨는 팝업. Dialog와 달리 딤 처리 없이 뒤 UI와 상호작용 가능 → 메뉴, 툴팁에 적합.
- `showAsDropDown(anchor)` / `showAtLocation()`으로 위치 지정, `isOutsideTouchable`로 외부 터치 시 닫기.
- Window를 상속하지 않는 독립 클래스로, 내부에서 WindowManager로 윈도우를 추가·제거한다.

## 실전 질문

Q) 단순한 레이아웃을 가진 Activity가 화면에 표시될 때 몇 개의 Window가 존재하며, 어느 부분에 필요한가요?

- 앱이 가진 윈도우는 1개: Activity 하나당 PhoneWindow 1개
- 화면 전체로는 여러 개: 앱 윈도우 + SystemUI가 소유한 상태 표시줄·내비게이션 바 윈도우 (+ 키보드, 배경화면 등 상황에 따라)

여기서 윈도우가 추가되는 경우

- Dialog: 자체 PhoneWindow + DecorView를 가진 앱 윈도우
- PopupWindow: WindowManager.addView()로 추가되는 서브 윈도우 (TYPE_APPLICATION_PANEL)
- Toast: Android 11+부터 텍스트 토스트는 SystemUI가 그리는 시스템 소유 윈도우               

# 관련 추가 질문

- [[Q47] Window 구조](https://github.com/android-afterhours/2026-android-tech-book-study/issues/146)
