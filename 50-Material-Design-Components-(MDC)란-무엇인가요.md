Q50. Material Design Components (MDC)

항목 | 내용
-- | --
정의 | Material Design 가이드라인을 구현한 디자인 시스템 라이브러리(MDC-Android)로, 새 위젯과 테마 시스템을 제공
자동 교체 | Material3 테마를 쓰면 커스텀 view inflater가 <Button>, <CheckBox>, <TextView> 등을 각각 MaterialButton 등 Material 버전으로 바꿔줌
Material Theming | 색상·타이포·shape를 전역 또는 컴포넌트 단위로 커스텀
컴포넌트 | 버튼, 카드, 앱 바, 칩, 내비게이션 드로어 등
애니메이션 / 다크 모드 / 접근성 | 전환·리플 효과 내장, DayNight 테마, 터치 영역·semantic 레이블 (교재 기준)
예시 | MaterialButton의 cornerRadius, icon, iconGravity, iconPadding
현재 상태 | Google I/O 2026 Compose-first 발표 이후 Views 기반 MDC-Android는 유지보수 모드로 전환됐고, 신규 기능은 Compose Material 3로만 나옴

## AppCompat과의 차이

  | AppCompat | MDC
-- | -- | --
목적 | 하위 호환 (버전 차이를 메움) | 디자인 시스템 (위젯·테마를 추가)
관계 | 기반 | AppCompat에 의존. AppCompatActivity(또는 AppCompatDelegate)가 필요하고, colorPrimary 같은 기본 속성도 AppCompat에 정의되어 있음

## 실전 질문

Q) MDC의 Material Theming은 앱 전체에서 디자인 일관성을 유지하는 데 어떻게 도움이 되나요?

색상·타이포·shape를 테마 속성으로 한 곳에 정의하면 모든 MDC 컴포넌트가 그 속성을 참조하므로, 테마만 바꿔도 앱 전체에 일관되게 반영되고 필요할 때만 컴포넌트 단위로 오버라이드하면 된다.