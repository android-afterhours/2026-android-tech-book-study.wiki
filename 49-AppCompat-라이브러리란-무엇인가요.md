# Q49. AppCompat 라이브러리

항목 | 내용
-- | --
정의 | 최신 기능·UI를 하위 안드로이드 버전에서도 쓰게 해주는 Jetpack 하위 호환 라이브러리
원리 | 위젯·기능 코드가 OS가 아닌 APK 안에 포함 → 기기 OS 버전과 무관하게 동일 동작
UI 컴포넌트 | AppCompatActivity로 구버전에서도 ActionBar 등 사용
Material 지원 | AppCompatButton, AppCompatTextView 등이 버전 무관하게 tint·벡터 등 지원
안 쓰면 | 버전마다 UI·기능이 다르거나 크래시 → SDK_INT 분기 직접 구현 필요

## 테마 상속 구조

```
android:Theme.Material          ← OS 내장 (기기마다 다름, AppCompatActivity에서 쓰면 크래시)

Theme.AppCompat                 ← appcompat 라이브러리 (APK 포함)
 │  · colorPrimary 등 공통 속성
 │  · viewInflaterClass = AppCompatViewInflater
 │  · AppCompatActivity가 요구하는 최소 조건
 │
 └─ Theme.MaterialComponents    ← material 라이브러리
     │  · colorSecondary, shapeAppearance 등 추가
     │  · viewInflaterClass = MaterialComponentsViewInflater
     │
     └─ Theme.Material3
           · M3 색상 체계, Dynamic Color
```

- 아래로 갈수록 상속 + 속성 추가 → Material3도 AppCompatActivity와 호환
- 테마가 <Button>을 무엇으로 교체할지 결정

## 실전 질문

Q) AppCompat은 하위 버전에서 Material Design 지원을 어떻게 가능하게 하며, 주요 UI 컴포넌트는?
→ AppCompatActivity가 inflate 시 <Button> 같은 기본 위젯을 OS 코드 대신 앱에 포함된 appcompat 라이브러리의 AppCompatButton 등으로 생성하고 Theme.AppCompat으로 스타일을 통일해 버전 차이를 없애며, 주요 컴포넌트는 AppCompatActivity, AppCompatButton, AppCompatTextView.

## 이슈 

- [AppCompatButton / MaterialButton 내부 변환 동작 문의](https://github.com/android-afterhours/2026-android-tech-book-study/issues/151)