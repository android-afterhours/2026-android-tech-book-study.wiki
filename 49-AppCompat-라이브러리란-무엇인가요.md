## 📘 Q49. AppCompat 라이브러리

| 항목 | 내용 |
|---|---|
| 정의 | 최신 기능·UI를 하위 안드로이드 버전에서도 쓰게 해주는 Jetpack 하위 호환 라이브러리 |
| 원리 | 위젯·기능 코드가 OS가 아닌 **APK 안**에 포함 → 기기 OS 버전과 무관하게 동일 동작 |
| UI 컴포넌트 | `AppCompatActivity`로 구버전에서도 ActionBar 등 사용 |
| Material 지원 | `AppCompatButton`, `AppCompatTextView` 등이 버전 무관하게 tint·벡터 등 지원 |
| 안 쓰면 | 버전마다 UI·기능이 다름 → `SDK_INT` 분기 직접 구현 필요 |

**대표 예시**

① 다크모드 (기능)
```kotlin
// 문제: API 31+ 메서드 → 하위 버전에서 호출 불가
uiModeManager.setApplicationNightMode(UiModeManager.MODE_NIGHT_YES)

// AppCompat: 모든 버전에서 동작
AppCompatDelegate.setDefaultNightMode(AppCompatDelegate.MODE_NIGHT_YES)
```

② 버튼 색 tint (UI)
```xml
<!-- 문제: android:backgroundTint는 API 21+ 속성 -->
<android.widget.Button android:backgroundTint="#FF0000" />

<!-- AppCompat: <Button>이 AppCompatButton으로 교체되고, 위젯이 직접 색을 입힘 -->
<Button app:backgroundTint="#FF0000" />
```

> 공식 목적은 **OS 버전(API 레벨) 대응**

**테마 상속 구조**

```
android:Theme.Material          ← OS 내장 (AppCompatActivity에서 쓰면 크래시)

Theme.AppCompat                 ← appcompat 라이브러리 (APK 포함)
 │  · colorPrimary 등 공통 속성, AppCompatActivity 최소 조건
 │  · viewInflaterClass 미지정 → 기본 AppCompatViewInflater 사용
 │
 └─ Theme.MaterialComponents    ← material 라이브러리
     │  · colorSecondary, shapeAppearance 등 추가
     │  · viewInflaterClass = MaterialComponentsViewInflater 지정
     │
     └─ Theme.Material3
           · M3 색상 체계, Dynamic Color
```

> `viewInflaterClass`: `<Button>` 등을 어떤 클래스로 교체할지 정하는 테마 속성. 지정 안 하면 AppCompat 기본 inflater 사용

**실전 질문**

Q) AppCompat은 하위 버전에서 Material Design 지원을 어떻게 가능하게 하며, 주요 UI 컴포넌트는?
→ `AppCompatActivity`가 inflate 시 `<Button>` 같은 기본 위젯을 OS 코드 대신 앱에 포함된 appcompat 라이브러리의 `AppCompatButton` 등으로 생성하고 `Theme.AppCompat`으로 스타일을 통일해 버전 차이를 없애며, 주요 컴포넌트는 `AppCompatActivity`, `AppCompatButton`, `AppCompatTextView`.

**출처**
- [AppCompat 릴리스](https://developer.android.com/jetpack/androidx/releases/appcompat)
- [AppCompatDelegate](https://developer.android.com/reference/androidx/appcompat/app/AppCompatDelegate)
- [UiModeManager.setApplicationNightMode (API 31)](https://developer.android.com/reference/android/app/UiModeManager#setApplicationNightMode(int))
- [View.setBackgroundTintList (API 21)](https://developer.android.com/reference/android/view/View#setBackgroundTintList(android.content.res.ColorStateList))
- [AppCompatImageView 소스 (backgroundTint 지원 주석)](https://raw.githubusercontent.com/androidx/androidx/androidx-main/appcompat/appcompat/src/main/java/androidx/appcompat/widget/AppCompatImageView.java)
- [Material Components 시작하기](https://material.io/develop/android/docs/getting-started)

## 이슈 

- [AppCompatButton / MaterialButton 내부 변환 동작 문의](https://github.com/android-afterhours/2026-android-tech-book-study/issues/151)